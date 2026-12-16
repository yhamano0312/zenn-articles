---
title: "1Password Environments の AWS Secrets Manager 同期を導入検討してみた"
emoji: "🔐"
type: "tech"
topics: ["1password", "aws", "secretsmanager", "security", "iac"]
published: true
published_at: "2026-12-21"
publication_name: "mixi"
---

本記事は [MIXI DEVELOPERS Advent Calendar 2026](https://qiita.com/advent-calendar/2026/mixi) の 21 日目の記事です。

:::message alert
**本記事で紹介する連携機能は廃止が決まりました。**

1Password からの案内によると、スケジュールは次のとおりです。

- **2026 年 12 月 15 日**：新規接続のセットアップが終了。既存の接続は読み取り専用になり、同期は継続
- **2027 年 1 月 13 日**：AWS Secrets Manager への同期が停止

同期停止後も AWS Secrets Manager には最後に同期された値が残りますが、1Password 側で値を編集・ローテーションしても反映されなくなります。

1Password は代替として [AWS IAM integration](https://www.1password.dev/brokered-access/aws-iam) を案内しています。AWS と 1Password を OIDC で連携させ、AWS 上のワークロードから 1Password に保管されているシークレットを直接取得する方式になりそうです。

記事を書いた数日後に廃止のアナウンスを受けました。。
せっかく書いたので、供養としてこのまま公開します。
:::

## はじめに

サロンスタッフ予約サービス minimo のソフトウェアエンジニアをしている [yhamano0312](https://x.com/yhamano0312) です。

AWS 上のワークロードから API キーや外部サービスのトークンなど長期間有効なクレデンシャルを使いたいとき、保管先として AWS Secrets Manager はかなり有力な選択肢です。一方で、Secrets Manager にどうやって値を登録・更新するかは別途考慮する必要があります。

本記事では、1Password の 1Password Environments に登録したシークレットを AWS Secrets Manager に同期する機能（執筆時点でベータ）について、minimo への導入を検討した内容をまとめます。結論から言うと **今回は導入を見送った** のですが、機能の仕組みとあわせて、見送った理由を紹介していきます。

https://www.1password.dev/environments/aws-secrets-manager

:::message
本記事の内容は 2026 年 12 月時点のものです。この機能はベータ版のため、画面や仕様が変わる可能性があります。最新情報は公式ドキュメントを確認してください。
:::

## クレデンシャルの値をどこで管理するか

### 長期間有効なクレデンシャルは AWS Secrets Manager が有力

AWS 上のワークロード（ECS、Lambda、EC2 など）からクレデンシャルを使う場合、AWS Secrets Manager に保存しておけば次のような利点があります。

- IAM でワークロードごとに読み取り権限を絞れる
- KMS で暗号化され、CloudTrail で取得履歴を追える
- ECS のタスク定義から環境変数として注入するなど、AWS のサービスから標準的な方法で読み込める

AWS 間の認証であれば IAM ロールで一時クレデンシャルを使うのが基本ですが、外部 SaaS の API キーのようにどうしても長期間有効な値を持たざるを得ないものは、Secrets Manager に置くことが定石だと思います。

### IaC で管理したいが、値そのものを git 管理させることはアンチパターン

AWS のリソースは Terraform などの IaC（Infrastructure as Code）で構成管理し、コードは git で管理するのが定石です。しかし、クレデンシャルのような機微な情報はたとえ private リポジトリであっても生のまま git 管理してはいけません。GitHub のドキュメントにも次のように明記されています。

> Don't push unencrypted authentication credentials like tokens or keys to any repository, even if the repository is private.

https://docs.github.com/en/rest/authentication/keeping-your-api-credentials-secure

そのため、IaC で管理できるのはシークレットの入れ物までで、シークレット自体は IaC の外で登録する、という運用になりがちです。

### 現状の運用と課題

minimo でも、AWS Secrets Manager の値は CLI やマネジメントコンソールから手動で登録する運用にしています。この運用でも特に問題はないのですが、次のような点が気になっていました。

- 値を登録・更新するには、作業者に AWS の権限を付与する必要がある
- 元の値（発行した API キーなど）をどこに保管しておくか、どう受け渡すかが人に依存しがち
- 誰がいつ値を変えたのかを、AWS 以外の場所と突き合わせて追いづらい

もうちょっと良い方法はないかな〜と調べていたところ、1Password Environments から AWS Secrets Manager にシークレットを同期する仕組みを見つけたので、導入を検討してみることにしました。

なお弊社では全社員に 1Password のアカウントが発行されており、個人や各組織内で使われています。

## 1Password Environments とは

1Password Environments は、プロジェクトや環境ごとにシークレットを環境変数として管理する 1Password の機能です。通常の 1Password のアイテムとは分けて管理され、1 つの Environment にキーと値のペアを複数登録できます。

https://www.1password.dev/environments

Environments は個人で使うだけでなく、組織内の複数メンバーと共有して運用できます。Environment ごとにアクセスできるメンバーやグループを設定でき、権限も管理できます。

## AWS Secrets Manager 同期の仕組み

```mermaid
sequenceDiagram
  actor member as メンバー
  box 1Password
    participant env as Environment
    participant sync as 同期サービス
  end
  box AWS
    participant role as IAM ロール
    participant sm as Secrets Manager
    participant wl as ワークロード
  end

  member->>env: シークレットを編集・保存
  env->>sync: 保存をトリガーに同期
  sync->>role: SAML で AssumeRole
  sync->>sm: シークレットを作成・更新
  wl->>sm: シークレットを取得
```

Environment を保存すると、1Password 側の同期サービスが SAML で IAM ロールを引き受けて Secrets Manager に値を書き込みます。そのため、メンバーは 1Password Environments を操作する権限さえあれば、AWS 側の権限は不要です。ワークロードは通常どおり Secrets Manager から値を取得します。

## 設定の概要

詳細な手順は公式ドキュメントにまとまっているので、そちらを参照してください。

https://www.1password.dev/environments/aws-secrets-manager#set-up-the-aws-secrets-manager-integration

1. 1Password のデスクトップアプリで Environment を作成し、シークレットを登録する
2. AWS 側で、1Password を信頼する SAML プロバイダーと、Secrets Manager に書き込める IAM ロールを作成する
3. Environment の連携設定で IAM ロールや同期先のシークレット名などを指定し、同期を有効にする

これで Secrets Manager にシークレットが作成され、以降は Environment を保存するたびに同期されます。

## 注意点

### 既存シークレットとの衝突

新しくシークレットを同期する分には問題ありませんが、既に Secrets Manager に登録されており、ワークロードからも読み込まれているシークレットをこの仕組みに載せ替えようとすると、移行対応が必要です。

#### 何が起きるのか

この同期は 1Password から AWS への片方向のみで、Secrets Manager に既にある値を 1Password に取り込む機能はありません。そのうえで、**同期先と同じ名前のシークレットが既に存在するとエラーになります**。既存のシークレットを引き継いで上書きする動作はしません。

![同名のシークレットが既に存在する場合のエラー](/images/1password-environments-aws-secrets-manager/05-name-conflict-error.png)

つまり、既存のシークレットを 1Password Environments 管理に移すには、次のどちらかを選ぶしかありません。

- A. 別名で同期する
- B. AWS 側の既存シークレットを削除してから同期する

B は、削除してから同期が完了するまでの間、ワークロードがシークレットを読めなくなります。本番で動いているワークロードがあるなら、現実的には A を選ぶことになります。

#### ワークロードに影響を出さずに移行するには

A の場合、移行の流れはおおよそ次のようになります。

```mermaid
sequenceDiagram
  participant Dev as 作業者
  participant OP as 1Password Environment
  participant SM as Secrets Manager
  participant WL as ワークロード

  Note over SM,WL: 移行前：ワークロードは既存シークレット（old-name）を参照
  Dev->>OP: 1. 既存の値を Environment に登録
  OP->>SM: 2. 別名（new-name）で同期
  Dev->>WL: 3. 参照先を new-name に変更してデプロイ
  Note over SM,WL: ワークロードが new-name を参照していることを確認
  Dev->>SM: 4. 既存シークレット（old-name）を削除
```

手順としてはシンプルですが、別名で登録し直したうえで、ワークロード側の参照先を切り替える作業が地味に大変です。

同名のシークレットが既に存在する場合でもエラーにせず、既存のシークレットを同期先として取り込む import のような機能があれば、シークレット名が変わらないためワークロード側の切り替えも不要になります。今後の対応に期待したいです。

### Environment ごとに同期先の設定が必要

AWS との連携は Environment ごとに設定し、1 つの Environment が Secrets Manager の 1 つのシークレットに紐づきます。

Secrets Manager の IAM 権限はシークレット単位でしか絞れないため、ワークロードごとに読み込めるシークレットを制限したい場合は、シークレットを分けて用意することになります。これを Environments で管理しようとすると、シークレットの数だけ Environment を作り、それぞれで連携設定を行う必要があります。

minimo でも一定規模のシークレットを Secrets Manager に登録しており、それら全てを Environments で管理しようとすると、連携の設定だけでもかなり煩雑になってしまいます。同期先の定義を複数の Environment で共通化できるよう、ぜひ対応してほしいです。

## おわりに

1Password Environments の AWS Secrets Manager 同期は、手動登録の運用で気になっていた点を解消できる魅力的な仕組みだと感じました。ただ、既存シークレットとの衝突や Environment ごとの連携設定を考えると、既に一定規模のシークレットを運用している minimo では移行コストが大きく、今回は導入を見送ることにしました。

既存シークレットの import や連携設定の共通化といった機能が提供されたら、改めて導入を検討してみようと思います。

## 参考

- [Sync secrets from 1Password to AWS Secrets Manager (beta) - 1Password Developer](https://www.1password.dev/environments/aws-secrets-manager)
- [1Password Environments - 1Password Developer](https://www.1password.dev/environments)
- [Keeping your API credentials secure - GitHub Docs](https://docs.github.com/en/rest/authentication/keeping-your-api-credentials-secure)
