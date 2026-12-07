---
title: "1Password Environments から AWS Secrets Manager にシークレットを同期してみた"
emoji: "🔐"
type: "tech"
topics: ["1password", "aws", "secretsmanager", "security", "iac"]
published: false
---

本記事は MIXI DEVELOPERS Advent Calendar 2026 の 21 日目の記事です。

## はじめに
サロンスタッフ予約サービス minimo のソフトウェアエンジニアをしている yhamano0312 です。

AWS 上のワークロードから API キーや外部サービスのトークンなど **長期間有効なクレデンシャル** を使いたいとき、保管先として AWS Secrets Manager はかなり有力な選択肢です。一方で、Secrets Manager にどうやって値を登録・更新するかは別途考慮する必要があります。

本記事では、1Password の **1Password Environments** に登録したシークレットを AWS Secrets Manager に同期する機能（執筆時点でベータ）を試してみたので、その仕組みと設定手順、使ってみて分かった注意点をまとめます。

https://www.1password.dev/environments/aws-secrets-manager

:::message
本記事の内容は 2026 年 12 月時点のものです。この機能はベータ版のため、画面や仕様が変わる可能性があります。最新情報は公式ドキュメントを確認してください。
:::

## 背景：クレデンシャルの「値」をどこで管理するか

### ロングタームなクレデンシャルを AWS 上のワークロードから利用するには Secrets Manager が有力

AWS 上のワークロード（ECS、Lambda、EC2 など）からクレデンシャルを使う場合、AWS Secrets Manager に保存しておけば次のような利点があります。

- IAM でワークロードごとに読み取り権限を絞れる
- KMS で暗号化され、CloudTrail で取得履歴を追える
- ECS のタスク定義や Lambda の拡張機能などから標準的な方法で読み込める

AWS 間の認証であれば IAM ロールで一時クレデンシャルを使うのが基本ですが、外部 SaaS の API キーのように **どうしても長期間有効な値を持たざるを得ないもの** は、Secrets Manager に置くのが定石だと思います。

### IaC で管理したいが、値そのものは git に置けない

AWS のリソースは Terraform などの IaC で構成管理し、コードは git で管理するのが定石です。しかし、クレデンシャルのような機微な情報は **たとえ private リポジトリであっても生のまま git 管理してはいけません**。GitHub のドキュメントにも次のように明記されています。

> Don't push unencrypted authentication credentials like tokens or keys to any repository, even if the repository is private.

https://docs.github.com/en/rest/authentication/keeping-your-api-credentials-secure?apiVersion=2026-03-10

ちなみに同じページには、チームでクレデンシャルを共有する必要がある場合は安全な共有システムに保管すること、その例として 1Password が挙げられています。

そのため、IaC で管理できるのは「シークレットの入れ物（`aws_secretsmanager_secret`）」までで、「値（シークレットバージョン）」は IaC の外で登録する、という運用になりがちです。

### 現状の運用と課題

私が所属しているチームでも、Secrets Manager の値は **CLI やマネジメントコンソールから手動で登録する** 運用にしています。この運用は手軽ですが、次のような点が気になっていました。

- 値を登録・更新するには、作業者に AWS の権限を付与する必要がある
- 元の値（発行した API キーなど）をどこに保管しておくか、どう受け渡すかが人に依存しがち
- 誰がいつ値を変えたのかを、AWS 以外の場所と突き合わせて追いづらい

「もうちょっと良い方法はないかな」と調べていたところ、1Password Environments から AWS Secrets Manager にシークレットを同期する仕組みを見つけたので、検証がてら試してみることにしました。

## 1Password Environments とは

1Password Environments は、**プロジェクトやステージ（`dev`、`staging` など）単位でシークレットを環境変数として管理する** 1Password の機能です。通常の 1Password のアイテム（Vault に保存するログイン情報など）とは分けて管理され、1 つの Environment に `DB_HOST`、`API_KEY` のようなキーと値のペアを複数登録できます。

https://www.1password.dev/environments

登録したシークレットは、次のような方法で利用できます。

| 利用方法 | 概要 |
| --- | --- |
| ローカル `.env` ファイル | 1Password がマウントする `.env` ファイル経由でアプリに渡す。平文がディスクに書き込まれない |
| 1Password CLI / SDK | ターミナルや Go / JavaScript / Python のコードから読み書きする |
| MCP サーバー | Claude Code や Cursor などの AI エージェントから利用する |
| **AWS Secrets Manager** | **Environment の内容を Secrets Manager に同期する（今回の対象）** |

### チームで共有して運用する前提の機能

Environments は個人で使うだけでなく、**チームやビジネス向けアカウントで組織内の複数メンバーと共有して運用する** ことが前提になっています。Environment ごとにアクセスできるメンバーやグループを設定でき、権限も「閲覧のみ」「編集可」「管理可」と分けられます。

つまり、「このサービスの本番用シークレットは、このチームのメンバーだけが編集できる」といった管理を 1Password 側で完結できます。共有の概要は後述します。

:::message
Environments を使うには、1Password の Owner または Administrator が管理コンソールで **Environments ポリシーを有効化** しておく必要があります（Policies > Sharing and permissions > Developer permissions）。また、Environments はデスクトップアプリ（Mac / Windows / Linux）でのみ利用でき、iOS / Android アプリでは使えません。
:::

## AWS Secrets Manager 同期の仕組み

今回の同期機能の全体像は次のとおりです。

```mermaid
flowchart LR
  subgraph op["1Password"]
    member["チームメンバー<br/>（デスクトップアプリ）"]
    env["Environment<br/>KEY=VALUE ..."]
    sync["Secrets Sync<br/>（Confidential Computing /<br/>AWS Nitro Enclaves）"]
    member -- "編集・保存" --> env
    env -- "保存をトリガーに同期" --> sync
  end

  subgraph aws["AWS アカウント"]
    idp["IAM SAML プロバイダー"]
    role["IAM ロール<br/>（SAML:sub で制限）"]
    sm["Secrets Manager<br/>シークレット"]
    wl["ワークロード<br/>（ECS / Lambda など）"]
    idp --- role
    role -- "CreateSecret /<br/>PutSecretValue など" --> sm
    sm -- "GetSecretValue" --> wl
  end

  sync -- "SAML で AssumeRole" --> role
```

ポイントは次のとおりです。

- **1 つの Environment が、Secrets Manager の 1 つのシークレットに同期される**
  - 同期先のシークレット名（Target secret name）は Environment ごとに 1 つ設定します。デフォルトは Environment 名です
- **認証は SAML フェデレーション**
  - AWS 側に 1Password Secrets Sync を SAML プロバイダーとして登録し、そこから引き受けられる IAM ロールを作成します。1Password 側に AWS のアクセスキーを渡す必要はありません
  - IAM ロールの信頼ポリシーで `SAML:sub` を条件にすることで、特定の Environment の連携だけがロールを引き受けられるようにします
- **同期処理は 1Password の Confidential Computing 基盤で動く**
  - AWS Nitro Enclaves を利用した基盤上で常時稼働しており、誰かの端末が起動している必要はありません
- **同期は 1Password → AWS の片方向のみ**
  - Environment を編集して保存すると同期が走ります。AWS 側で値を変更しても 1Password 側には反映されません
- **AWS の権限が必要なのは初期設定のときだけ**
  - 一度連携を設定してしまえば、Environment を編集するメンバーには AWS のクレデンシャルを渡す必要がありません

最後の点が個人的に一番うれしいポイントで、「値の更新は 1Password の権限で管理し、AWS の権限は IaC やインフラ担当に限定する」という分離ができます。

また、後述する IAM ポリシーには `secretsmanager:GetSecretValue` が含まれていないため、**1Password 側は AWS のシークレットを書き込めるが読み取れない** 構成になっている点も安心材料です。

## 設定の概要

詳細な手順は公式ドキュメントにまとまっているので、ここでは「何を準備して、何を設定する必要があるか」の概要だけ紹介します。

https://www.1password.dev/environments/aws-secrets-manager

### 前提条件

- 1Password のアカウント（チームで共有する場合はビジネス / チーム向けアカウント）
- 1Password デスクトップアプリ（Environments の作成や連携の設定はデスクトップアプリから行います）
- 管理者による Environments ポリシーの有効化
- IAM リソース（SAML プロバイダー、IAM ポリシー、IAM ロール）を作成できる AWS アカウント

### 1Password 側で準備すること

1Password デスクトップアプリの **Developer** > **View Environments** から Environment を作成し、同期したいシークレットをキーと値のペアで登録します。既存の `.env` ファイルがあれば、そのまま取り込むこともできます。

Environment の値は入力したとおりの文字列で同期されるため、スペースを含む値はダブルクォートで囲む、特殊文字はエスケープするなど、通常の `.env` ファイルと同じ書き方を意識しておく必要があります。

<!-- TODO: スクリーンショット差し替え -->
![シークレットを登録した Environment](/images/1password-environments-aws-secrets-manager/01-environment.png)

### AWS 側で準備すること

AWS 側では、1Password からの同期を受け付けるために次の 3 つの IAM リソースを作成します。

| リソース | 役割 |
| --- | --- |
| SAML プロバイダー | 1Password の設定画面からダウンロードできる SAML メタデータを使い、1Password Secrets Sync を ID プロバイダーとして登録する |
| IAM ポリシー | Secrets Manager のシークレットを作成・更新・削除するための権限（`CreateSecret`、`PutSecretValue`、`UpdateSecret`、`DeleteSecret`、`RestoreSecret`、`DescribeSecret`、`TagResource`） |
| IAM ロール | 上記の SAML プロバイダーを信頼する SAML 2.0 フェデレーションのロール。信頼ポリシーで `SAML:sub` を 1Password の設定画面に表示される値に限定し、特定の連携だけが引き受けられるようにする |

前述のとおり、IAM ポリシーには `GetSecretValue` が含まれていないため、1Password からシークレットの値を読み取ることはできません。

:::message
公式ドキュメントのポリシー例は `"Resource": "*"` になっており、アカウント内のすべてのシークレットを作成・更新・削除できる権限になります。本番利用では、同期先のシークレット名で `Resource` を絞れないか検討したいところです。ただし、接続テストでは一時的なプレースホルダーのシークレットが作成・削除されるため、絞り込みすぎるとテストが失敗する可能性があります。
:::

### 連携を設定する

Environment の **Connect to** 欄から AWS Secrets Manager の設定画面を開き、次の項目を設定して連携を作成します。

| 項目 | 内容 |
| --- | --- |
| SAML provider ARN | AWS 側で作成した SAML プロバイダーの ARN |
| IAM role ARN | AWS 側で作成した IAM ロールの ARN |
| Target region | 同期先のリージョン |
| Target secret name | 同期先のシークレット名。デフォルトは Environment 名で、**リージョン内で一意な名前にする必要がある** |
| KMS key ID（任意） | カスタマーマネージドキーで暗号化したい場合に指定する。IAM ロールに KMS の権限も必要 |

<!-- TODO: スクリーンショット差し替え -->
![AWS Secrets Manager 連携の設定画面](/images/1password-environments-aws-secrets-manager/02-config-page.png)

連携を作成したら **Test connection** で接続を確認し、トグルをオンにすると同期が始まります。Target secret name に指定した名前で Secrets Manager にシークレットが作成されれば完了です。あとは ECS タスク定義の `secrets` や AWS SDK の `GetSecretValue` など、通常の方法でワークロードから読み込めます。

<!-- TODO: スクリーンショット差し替え / 同期後の値の形式（JSON のキー/バリューなど）を追記 -->
![Secrets Manager に同期されたシークレット](/images/1password-environments-aws-secrets-manager/03-synced-secret.png)

以降は、Environment を編集して保存するたびに AWS に同期されます。同期を一時的に止めたい場合は連携を無効化、不要になったら連携を削除できます。

## Environment をチームメンバーに共有する

連携を設定したら、Environment をチームメンバーに共有します。共有されたメンバーは、AWS の権限がなくても 1Password 上で Environment を編集でき、その変更が Secrets Manager に同期されます。

共有は Environment の **Manage access** から 1Password の管理コンソールに移動して行い、メンバーまたはグループ単位で次の権限を付与できます。

| 権限 | できること |
| --- | --- |
| allow viewing | Environment の閲覧 |
| allow editing | シークレットの追加・編集・削除（＝ AWS への同期内容の変更） |
| allow managing | アクセス権の管理などを含む Environment の管理 |

<!-- TODO: スクリーンショット差し替え -->
![管理コンソールの Environment access 画面](/images/1password-environments-aws-secrets-manager/04-environment-access.png)

アクセス権は **Environment ごとに付与する必要がある** ため、例えば `myapp-dev` は開発メンバー全員に編集権限、`myapp-prod` は一部のメンバーのみ編集権限、といった運用ができます。個人ではなくグループ単位で付与しておくと、メンバーの入れ替わりにも対応しやすいと思います。

なお、**editing 権限を持つメンバーは AWS 上のシークレットの値を実質的に変更できる** ことになります。本番用の Environment は、AWS の本番環境に対する権限と同じくらいの慎重さで付与対象を決めたほうがよさそうです。

## 使ってみて分かった注意点：既存シークレットとの衝突

ここまでで新しく同期する分には問題なく使えたのですが、**既に Secrets Manager に登録されていて、ワークロードからも読み込まれているシークレット** をこの仕組みに載せ替えようとすると、少し厄介なことが分かりました。

### 何が起きるのか

この機能には次の 2 つの特徴があります。

1. **同期は 1Password → AWS の片方向のみ**
   - Secrets Manager に既にある値を 1Password に取り込む機能はありません
2. **同期先と同じ名前のシークレットが既に存在するとエラーになる**
   - 既存のシークレットを「引き継いで」上書きする動作はしません

公式ドキュメントのトラブルシューティングにも、同名のシークレットが既に存在する場合は **別のシークレット名を設定するか、AWS 側の既存シークレットを削除する** よう記載されています。

<!-- TODO: 同名シークレットがある状態で同期したときのエラー画面のスクリーンショット -->
![同名のシークレットが既に存在する場合のエラー](/images/1password-environments-aws-secrets-manager/05-name-conflict-error.png)

つまり、既存のシークレットを 1Password Environments 管理に移すには、次のどちらかを選ぶしかありません。

- **A. 別名で同期する**
- **B. AWS 側の既存シークレットを削除してから同期する**

B は、削除してから同期が完了するまでの間、ワークロードがシークレットを読めなくなります。本番で動いているワークロードがあるなら、現実的には A を選ぶことになります。

### ワークロードに影響を出さずに移行するには

A の場合、移行の流れはおおよそ次のようになります。

```mermaid
sequenceDiagram
  participant Dev as 作業者
  participant OP as 1Password Environment
  participant SM as Secrets Manager
  participant WL as ワークロード

  Note over SM,WL: 移行前：WL は既存シークレット（old-name）を参照
  Dev->>OP: 1. 既存の値を Environment に登録
  OP->>SM: 2. 別名（new-name）で同期
  Dev->>WL: 3. 参照先を new-name に変更してデプロイ
  Note over SM,WL: WL が new-name を参照していることを確認
  Dev->>SM: 4. 既存シークレット（old-name）を削除
```

1. 既存シークレットの値を確認し、1Password の Environment に登録する（片方向同期なので手作業になります）
2. 既存とは **別のシークレット名** で同期する
3. ワークロードの参照先（ECS タスク定義の `valueFrom`、IAM ポリシーの `Resource`、アプリの設定など）を新しいシークレットに変更してデプロイする
4. ワークロードが新しいシークレットを参照していることを確認してから、既存のシークレットを削除する

手順としてはシンプルですが、次のような点に気をつける必要があります。

- **ワークロード側の修正が必須になる**
  - シークレット名（ARN）が変わるため、タスク定義や IAM ポリシーなどの修正が必要です。ARN の末尾にはランダムなサフィックスが付くので、IAM ポリシーで ARN を直書きしている場合も見直しが必要です
- **値の形式が変わる可能性がある**
  - 既存シークレットがプレーンテキストだったり、キー名が違う JSON だったりする場合、同期後のシークレットとは形式が一致しない可能性があります。ECS の `valueFrom` で JSON キーを指定している場合などは、キー名も合わせて確認が必要です
- **元の名前に戻したい場合は削除の「復旧期間」に注意**
  - Secrets Manager の `DeleteSecret` はデフォルトで 7〜30 日の復旧期間付きの「削除予定」状態になり、その間は同じ名前でシークレットを作成できません。いずれ元の名前で同期し直したい場合は、この点も考慮が必要です
- **IaC でシークレットの「入れ物」を管理している場合**
  - Terraform などでシークレットリソース自体を作成している場合、同期側も同じ名前でシークレットを作成しようとして衝突します。1Password 連携で作るシークレットは IaC で作成せず、IaC からは `data` ソースで参照するなど、管理の境界を整理する必要があります

正直なところ、このあたりは公式ドキュメントを読んだだけでは分かりづらく、実際に既存シークレットと同じ名前で設定してエラーになって初めて気付きました。

### コミュニティでの議論

同じような課題は 1Password のコミュニティでも挙がっていました。

https://www.1password.community/developers-69/environments-feedback-23444

2025 年 11 月に投稿された Environments のフィードバックで、投稿者は **AWS Secrets Manager で 200 以上のシークレットを管理していて、その移行先として Environments を試した** という、まさに今回と同じ状況です。その中で、優先度 P1 の課題として次のことが挙げられています。

- AWS 連携は、**シークレットが既に存在するとエラーになる**
- インフラを Pulumi で管理しているが、Pulumi でシークレットを「作成」できず、回避策を取らざるを得なかった
- これは、1Password 用の AWS ロールにドキュメントのようなワイルドカードのポリシーではなく、**管理対象のシークレットだけに絞った厳密な権限を与えたい場合にも重要になる**

あわせて、Environment の「設定部分だけ」（変数の値ではなく）を Pulumi で管理できるプロバイダーがほしい、という要望も書かれていました。執筆時点で、このスレッドには返信が付いていません。

また、AWS 連携のリリース告知スレッドにも、関連する要望が寄せられています。

https://www.1password.community/announcements-52/new-1password-environments-and-secrets-syncing-integration-with-aws-secrets-manager-22213

こちらには「100 以上（将来的には 1000 程度）の Environment を作りたいが、Environment ごとに AWS の同期先を設定するのが大変なので、同期先をグローバルに 1 回だけ定義して使い回したい」という声がありました。連携は Environment ごとに設定する仕組みなので、シークレットを細かく分けたい場合はこの設定コストも考慮が必要そうです。

IaC でシークレットの入れ物まで管理したい、権限は最小限にしたい、という需要はよくあるものだと思います。既存シークレットを引き継ぐ（あるいは入れ物だけ IaC で作って値だけ同期する）ような動作がサポートされるとうれしいですね。

## その他の制約

既存シークレットとの衝突以外にも、公式ドキュメントには次のような制約が記載されています。

- **片方向同期**
  - AWS 側で値を直接変更しても 1Password 側には反映されません。値の正は 1Password 側に置き、AWS 側では直接編集しない運用ルールが必要です
- **自動ローテーションが必要なシークレットは対象外にする**
  - Secrets Manager の自動ローテーションを使っているシークレットは、引き続き AWS 側で管理することが推奨されています。1Password と AWS で値が食い違ってしまうためです
- **サイズ上限は 64 KB**
  - Environment 単位で 64 KB の上限があります。大きなモノリスの環境変数をまとめて入れると上限に達する可能性があるため、その場合は Environment を分割し、それぞれに連携を設定します
- **シークレットの正本は 1 か所に**
  - 同じシークレットを 1Password のアイテムと Environment の両方に持つなど、コピーを複数作ると値がずれる原因になります
- **ベータ版である**
  - 仕様変更の可能性があるので、本番の重要なシークレットに適用する前に十分検証したほうがよさそうです

## まとめ

1Password Environments の AWS Secrets Manager 同期を試してみました。

- シークレットの **値の管理を 1Password に寄せ、Secrets Manager にはそのコピーを同期する** 構成にできる
- 連携の設定後は、Environment を共有されたメンバーが **AWS の権限なしで** 値を更新できる
- 認証は SAML フェデレーションで、1Password 側に AWS のアクセスキーを渡す必要がない

一方で、**同期は片方向で、同名のシークレットが既にあるとエラーになる** ため、既に Secrets Manager に登録されていてワークロードから参照されているクレデンシャルを移行するには、別名で同期 → ワークロードの参照先を変更 → 既存シークレットを削除、という手順を踏む必要があります。

そのため、既存のクレデンシャルを一気に移行するのはそれなりに手間がかかりますが、**これから新しく追加するクレデンシャルについては、最初からこの仕組みで管理する価値は十分ありそう** だと感じました。手動登録の運用から少しずつ置き換えていくところから検討してみようと思います。

## 参考

- [Sync secrets from 1Password to AWS Secrets Manager (beta) - 1Password Developer](https://www.1password.dev/environments/aws-secrets-manager)
- [1Password Environments - 1Password Developer](https://www.1password.dev/environments)
- [Keeping your API credentials secure - GitHub Docs](https://docs.github.com/en/rest/authentication/keeping-your-api-credentials-secure?apiVersion=2026-03-10)
- [Environments: Feedback - 1Password Community](https://www.1password.community/developers-69/environments-feedback-23444)
- [NEW! 1Password environments and Secrets syncing integration with AWS Secrets Manager - 1Password Community](https://www.1password.community/announcements-52/new-1password-environments-and-secrets-syncing-integration-with-aws-secrets-manager-22213)
