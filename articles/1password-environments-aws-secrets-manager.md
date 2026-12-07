---
title: "1Password Environments から AWS Secrets Manager へのシークレット同期を試してみました"
emoji: "🔐"
type: "tech"
topics: ["1password", "aws", "secretsmanager", "security"]
published: false
---

<!-- TODO: 所属に合わせて自己紹介を調整 -->
ソフトウェアエンジニアをしている yhamano0312 です。

AWS 上のワークロードから利用するクレデンシャルを AWS Secrets Manager (以下、Secrets Manager) にどうやって登録・管理するかを考えていたところ、1Password Environments (以下、Environments) から Secrets Manager にシークレットを同期する機能を見つけたので検証がてら試してみました。本記事では Environments と同期の仕組みの概要、設定に必要なこと、試してみて分かった注意点について紹介します。

https://www.1password.dev/environments/aws-secrets-manager

なお、本記事の内容は 2026 年 12 月時点のものです。この機能はベータ版のため、今後仕様が変わる可能性があります。

# クレデンシャルの管理における課題

## ロングタームなクレデンシャルは Secrets Manager が有力

AWS リソース間の認証であれば IAM ロールによる一時的な認証情報を利用するのが基本ですが、外部 SaaS の API キーやトークンのようにどうしても長期間有効なクレデンシャルを持たざるを得ないケースもあります。そういったクレデンシャルを ECS や Lambda 等のワークロードから利用する場合は Secrets Manager が有力な選択肢となります。Secrets Manager を利用することで以下のようなメリットが挙げられます。

- IAM でワークロード毎に読み取り権限を絞ることができる
- KMS で暗号化され、CloudTrail で取得履歴を追うことができる
- ECS のタスク定義や Lambda 拡張機能等の標準的な方法でワークロードから読み込める

## クレデンシャルは生のまま git 管理してはいけない

AWS のリソースは Terraform や CDK 等の IaC で構成管理し、コードは git で管理することが定石です。しかし、クレデンシャルのような機微な情報はたとえ private リポジトリであっても生のまま git 管理してはいけません。GitHub のドキュメントにも以下のように記載されています。

> Don't push unencrypted authentication credentials like tokens or keys to any repository, even if the repository is private.

https://docs.github.com/en/rest/authentication/keeping-your-api-credentials-secure?apiVersion=2026-03-10

ちなみに同じページには、チームでクレデンシャルを共有する必要がある場合は安全な共有システムに保管することが推奨されており、その例として 1Password が挙げられていたりします。

そのため、IaC で管理できるのはシークレットの入れ物までで、シークレットの値自体は IaC の外で登録するといった運用になりがちです。

## 現状の運用

現状私が所属しているチームでは、Secrets Manager へのクレデンシャル登録は CLI やマネジメントコンソールから手動で行う運用としています。手軽ではあるのですが、以下のような点が気になっていました。

- 値の登録や更新を行う作業者に AWS の権限を付与する必要がある
- 発行したクレデンシャルの元の値をどこに保管しておくか、どう受け渡すかが人に依存しがち
- 誰がいつ値を変更したのかを追いづらい

もうちょっと良い方法はないかなと調べていたところ、Environments から Secrets Manager にシークレットを同期する仕組みを見つけたので試してみることにしました。

# 1Password Environments とは

Environments はプロジェクトやステージ (`dev` や `staging` 等) 単位でシークレットを環境変数として管理する 1Password の機能です。通常の 1Password のアイテムとは分けて管理され、1 つの Environment に `DB_HOST` や `API_KEY` のようなキーと値のペアを複数登録できます。

https://www.1password.dev/environments

登録したシークレットは以下のような方法で利用可能です。

- 1Password がマウントするローカルの `.env` ファイル経由でアプリケーションに渡す
- 1Password CLI や SDK (Go / JavaScript / Python) から読み書きする
- MCP サーバー経由で Claude Code や Cursor 等の AI エージェントから利用する
- Secrets Manager に同期する (今回試したもの)

## 組織内の複数メンバーで共有して運用する

Environments は個人で利用するだけでなく、チームやビジネス向けのアカウントで組織内の複数メンバーと共有して運用することが前提となっています。Environment 毎にアクセス可能なメンバーやグループを設定でき、権限も閲覧のみ・編集可・管理可に分けられます。そのため、例えば本番用の Environment は一部のメンバーのみ編集可能にするといった管理を 1Password 側で完結できます。

なお、Environments を利用するには 1Password の Owner または Administrator が管理コンソールで Environments ポリシーを有効化しておく必要があります。また、Environments はデスクトップアプリ (Mac / Windows / Linux) でのみ利用でき、iOS や Android アプリでは利用できません。

# Secrets Manager への同期の仕組み

同期の全体像は以下のとおりです。

```mermaid
flowchart LR
  subgraph op["1Password"]
    member["チームメンバー<br/>(デスクトップアプリ)"]
    env["Environment<br/>KEY=VALUE ..."]
    sync["Secrets Sync<br/>(Confidential Computing /<br/>AWS Nitro Enclaves)"]
    member -- "編集・保存" --> env
    env -- "保存をトリガーに同期" --> sync
  end

  subgraph aws["AWS アカウント"]
    idp["IAM SAML プロバイダー"]
    role["IAM ロール<br/>(SAML:sub で制限)"]
    sm["Secrets Manager<br/>シークレット"]
    wl["ワークロード<br/>(ECS / Lambda 等)"]
    idp --- role
    role -- "CreateSecret /<br/>PutSecretValue 等" --> sm
    sm -- "GetSecretValue" --> wl
  end

  sync -- "SAML で AssumeRole" --> role
```

ポイントを挙げると以下のようになります。

- 1 つの Environment が Secrets Manager の 1 つのシークレットとして同期される
  - 同期先のシークレット名は Environment 毎に設定し、デフォルトでは Environment 名が入ります
- AWS への認証は SAML フェデレーションで行う
  - AWS 側に 1Password Secrets Sync を SAML プロバイダーとして登録し、そこから引き受け可能な IAM ロールを作成します。1Password 側に AWS のアクセスキーを渡す必要はありません
  - IAM ロールの信頼ポリシーで `SAML:sub` を条件に指定することで、特定の Environment の連携のみがロールを引き受けられるようにします
- 同期処理は 1Password の Confidential Computing 基盤で動く
  - AWS Nitro Enclaves を利用した基盤上で動いており、誰かの端末が起動している必要はありません
- 同期は 1Password から AWS への片方向のみ
  - Environment を編集して保存すると同期されます。AWS 側で値を変更しても 1Password 側には反映されません
- AWS の権限が必要なのは初期設定時のみ
  - 一度連携を設定してしまえば、Environment を編集するメンバーに AWS の権限を付与する必要はありません

個人的には最後の点が一番嬉しいポイントで、値の更新は 1Password 側の権限で管理し、AWS の権限は IaC やインフラ担当に限定するといった分離ができます。また、同期用の IAM ロールに付与する権限には `secretsmanager:GetSecretValue` が含まれていないため、1Password 側からは AWS のシークレットを書き込めるが読み取れない構成になっている点も安心材料です。

# 設定に必要なこと

詳細な設定手順は公式ドキュメントにまとまっているので、ここでは何を準備して何を設定する必要があるかの概要のみ紹介します。

## 前提条件

- 1Password のアカウント (チームで共有する場合はビジネスやチーム向けのアカウント)
- 1Password のデスクトップアプリ
- 管理者による Environments ポリシーの有効化
- IAM リソースを作成できる AWS アカウント

## 1Password 側での準備

1Password デスクトップアプリから Environment を作成し、同期したいシークレットをキーと値のペアで登録します。既存の `.env` ファイルがあればそのままインポートすることもできます。

Environment の値は入力したとおりの文字列で返されるため、スペースを含む値はダブルクォートで囲む、特殊文字はエスケープするといった通常の `.env` ファイルと同じ書き方をする必要がある点に注意してください。

<!-- TODO: スクリーンショット差し替え -->
![シークレットを登録した Environment](/images/1password-environments-aws-secrets-manager/01-environment.png)

## AWS 側での準備

AWS 側では 1Password からの同期を受け付けるために以下の 3 つの IAM リソースを作成します。

- SAML プロバイダー
  - 1Password の設定画面からダウンロードできる SAML メタデータを使って、1Password Secrets Sync を ID プロバイダーとして登録します
- IAM ポリシー
  - Secrets Manager のシークレットを作成・更新・削除するための権限です。具体的には `CreateSecret`、`PutSecretValue`、`UpdateSecret`、`DeleteSecret`、`RestoreSecret`、`DescribeSecret`、`TagResource` が必要となります
- IAM ロール
  - 上記の SAML プロバイダーを信頼する SAML 2.0 フェデレーションのロールです。信頼ポリシーの `SAML:sub` に 1Password の設定画面に表示される値を指定します

公式ドキュメントの IAM ポリシーの例は `"Resource": "*"` となっており、アカウント内の全てのシークレットを作成・更新・削除できる権限になっています。本番で利用する場合は同期先のシークレットに `Resource` を絞れないか検討したいところですが、後述する接続テストでは一時的なシークレットが作成・削除されるため、絞りすぎるとテストが失敗する可能性がある点には注意が必要そうです。

## 連携の設定

Environment の画面から Secrets Manager の設定画面を開き、以下の項目を設定して連携を作成します。

- SAML プロバイダーの ARN
- IAM ロールの ARN
- 同期先のリージョン
- 同期先のシークレット名
  - デフォルトで Environment 名が入ります。Secrets Manager は同じ名前のシークレットを作成できないため、一意な名前にする必要があります
- KMS キー (任意)
  - カスタマーマネージドキーで暗号化したい場合に指定します。この場合は IAM ロールに KMS の権限も必要です

<!-- TODO: スクリーンショット差し替え -->
![Secrets Manager 連携の設定画面](/images/1password-environments-aws-secrets-manager/02-config-page.png)

連携を作成したら接続テストを行い、問題なければ連携を有効化すると同期が開始されます。指定した名前で Secrets Manager にシークレットが作成されていれば完了です。あとは ECS タスク定義の `secrets` や AWS SDK の `GetSecretValue` 等、通常の方法でワークロードから読み込めます。

<!-- TODO: スクリーンショット差し替え / 同期後の値の形式 (JSON のキー/バリュー等) を追記 -->
![Secrets Manager に同期されたシークレット](/images/1password-environments-aws-secrets-manager/03-synced-secret.png)

以降は Environment を編集して保存する度に Secrets Manager に同期されます。同期を一時的に止めたい場合は連携を無効化し、不要になったら連携を削除します。

# Environment を他メンバーに共有する

連携を設定したら Environment を他のメンバーに共有します。共有されたメンバーは AWS の権限が無くても 1Password 上で Environment を編集でき、その変更が Secrets Manager に同期されます。

共有は Environment の画面から 1Password の管理コンソールに移動して行い、メンバーまたはグループ単位で以下の権限を付与できます。

- allow viewing: Environment の閲覧
- allow editing: シークレットの追加・編集・削除
- allow managing: アクセス権の管理を含む Environment の管理

<!-- TODO: スクリーンショット差し替え -->
![管理コンソールの Environment access 画面](/images/1password-environments-aws-secrets-manager/04-environment-access.png)

アクセス権は Environment 毎に付与する必要があるため、例えば `myapp-dev` は開発メンバー全員に編集権限を付与し、`myapp-prod` は一部のメンバーのみ編集権限を付与するといった運用が可能です。個人ではなくグループ単位で付与しておくとメンバーの入れ替わりにも対応しやすいと思います。

ただし、編集権限を持つメンバーは Secrets Manager 上のシークレットの値を実質的に変更できることになります。本番用の Environment については、AWS の本番環境に対する権限と同じくらい慎重に付与対象を決めた方が良さそうです。

# 試してみて分かった注意点

新しくシークレットを同期する分には問題なく利用できたのですが、既に Secrets Manager に登録されていてワークロードからも読み込まれているシークレットを Environments の管理に移行しようとすると少し厄介なことが分かりました。

## 同名のシークレットが既に存在するとエラーになる

この機能には以下の 2 つの特徴があります。

- 同期は 1Password から AWS への片方向のみで、Secrets Manager に既にある値を 1Password に取り込む機能は無い
- 同期先と同じ名前のシークレットが既に存在するとエラーになり、既存のシークレットを引き継いで上書きするような動作はしない

公式ドキュメントのトラブルシューティングにも、同名のシークレットが既に存在する場合は別のシークレット名を設定するか、AWS 側の既存シークレットを削除するよう記載されています。

<!-- TODO: 同名シークレットがある状態で同期したときのエラー画面のスクリーンショット -->
![同名のシークレットが既に存在する場合のエラー](/images/1password-environments-aws-secrets-manager/05-name-conflict-error.png)

つまり、既存のシークレットを Environments の管理に移行するには、別名で同期するか既存のシークレットを削除してから同期するかのどちらかを選ぶ必要があります。後者は削除してから同期が完了するまでの間ワークロードがシークレットを読めなくなるため、本番で稼働しているワークロードがある場合は現実的には別名で同期することになります。

## ワークロードに影響を出さずに移行するには

別名で同期する場合、移行の流れはおおよそ以下のようになります。

1. 既存シークレットの値を確認して Environment に登録する (片方向同期なので手作業になります)
2. 既存とは別のシークレット名で同期する
3. ワークロードの参照先 (ECS タスク定義の `valueFrom`、IAM ポリシーの `Resource`、アプリケーションの設定等) を新しいシークレットに変更してデプロイする
4. ワークロードが新しいシークレットを参照していることを確認してから既存のシークレットを削除する

手順自体はシンプルですが、以下のような点に気をつける必要があります。

- ワークロード側の修正が必須となる
  - シークレット名が変わるため、タスク定義や IAM ポリシー等の修正が必要です。シークレットの ARN の末尾にはランダムな文字列が付くので、IAM ポリシーで ARN を直接指定している場合は見直しが必要です
- 値の形式が変わる可能性がある
  - 既存シークレットがプレーンテキストだったりキー名が異なる JSON だったりする場合、同期後のシークレットと形式が一致しない可能性があります。ECS の `valueFrom` で JSON のキーを指定している場合等はキー名も合わせて確認が必要です
- 元の名前で同期し直したい場合は削除時の復旧期間に注意する
  - Secrets Manager のシークレットは削除するとデフォルトで 7〜30 日の復旧期間付きの削除予定状態となり、その間は同じ名前のシークレットを作成できません
- IaC でシークレットの入れ物を管理している場合は管理の境界を整理する
  - Terraform 等でシークレット自体を作成していると、同期側も同じ名前のシークレットを作成しようとして衝突します。同期で作成されるシークレットは IaC で作成せず、IaC からは data source で参照する等の整理が必要です

正直なところ、このあたりは公式ドキュメントを読んだだけでは分かりづらく、実際に試してみて初めて気づきました。

## コミュニティでの議論

同じような課題は 1Password のコミュニティでも挙がっていました。

https://www.1password.community/developers-69/environments-feedback-23444

2025 年 11 月に投稿された Environments へのフィードバックで、投稿者は Secrets Manager で 200 以上のシークレットを管理していてその移行先として Environments を試したとのことで、まさに今回と同じような状況です。その中で優先度 P1 の課題として以下が挙げられていました。

- シークレットが既に存在すると AWS 連携がエラーになる
- インフラを Pulumi で管理しているが、Pulumi でシークレットを作成できず回避策を取らざるを得なかった
- 1Password 用の IAM ロールにドキュメントのようなワイルドカードではなく、管理対象のシークレットのみに絞った権限を付与したい場合にも重要になる

また、Environment の設定部分のみ (変数の値ではなく) を Pulumi で管理できるプロバイダーが欲しいという要望も書かれていました。執筆時点ではこの投稿に返信は付いていませんでした。

AWS 連携のリリース告知の投稿にも関連する要望が寄せられています。

https://www.1password.community/announcements-52/new-1password-environments-and-secrets-syncing-integration-with-aws-secrets-manager-22213

こちらでは 100 以上 (将来的には 1000 程度) の Environment を作成したいが、Environment 毎に AWS の同期先を設定するのが大変なので同期先を 1 回だけ定義して使い回したいという声がありました。連携は Environment 毎に設定する仕組みなので、シークレットを細かく分けたい場合はこの設定の手間も考慮が必要そうです。

IaC でシークレットの入れ物まで管理したい、権限は最小限にしたいという需要はよくあるものだと思うので、既存のシークレットを引き継ぐような動作がサポートされると嬉しいですね。

## その他の制約

既存シークレットとの衝突以外にも、公式ドキュメントには以下のような制約が記載されています。

- 同期は片方向のみ
  - AWS 側で値を直接変更しても 1Password 側には反映されません。値の正は 1Password 側に置き、AWS 側では直接編集しないといった運用ルールが必要です
- 自動ローテーションが必要なシークレットは対象外にする
  - Secrets Manager の自動ローテーションを利用しているシークレットは、1Password と AWS で値が食い違ってしまうため引き続き AWS 側で管理することが推奨されています
- サイズ上限は 64 KB
  - Environment 単位で 64 KB の上限があります。上限に達する場合は Environment を分割してそれぞれに連携を設定します
- シークレットの正本は 1 箇所にする
  - 同じシークレットを 1Password のアイテムと Environment の両方に持つ等、コピーを複数作ると値がずれる原因になります

# まとめ

Environments から Secrets Manager へのシークレット同期を試してみました。シークレットの値の管理を 1Password に寄せて Secrets Manager にはそのコピーを同期する構成にでき、連携の設定後は Environment を共有されたメンバーが AWS の権限無しで値を更新できるようになります。また、認証は SAML フェデレーションで行われるため、1Password 側に AWS のアクセスキーを渡す必要もありません。

一方で、同期は片方向かつ同名のシークレットが既に存在するとエラーになるため、既に Secrets Manager に登録されていてワークロードから参照されているクレデンシャルを移行するには、別名で同期してワークロードの参照先を変更し、既存のシークレットを削除するといった手順を踏む必要があります。

既存のクレデンシャルを一気に移行するのはそれなりに手間がかかりますが、これから新しく追加するクレデンシャルについては最初からこの仕組みで管理する価値は十分ありそうだと感じました。まずは新規のクレデンシャルから導入を検討してみようと思います。

Secrets Manager のクレデンシャル管理に悩んでいる方の参考になれば幸いです。
