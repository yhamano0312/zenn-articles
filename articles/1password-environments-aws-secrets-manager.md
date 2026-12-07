---
title: "1Password Environments から AWS Secrets Manager にシークレットを同期してみた"
emoji: "🔐"
type: "tech"
topics: ["1password", "aws", "secretsmanager", "security", "iac"]
published: false
---

本記事は MIXI DEVELOPERS Advent Calendar 2026 の 21 日目の記事です。

## はじめに
サロンスタッフ予約サービス minimo のソフトウェアエンジニアをしている [yhamano0312](https://x.com/yhamano0312) です。

AWS 上のワークロードから API キーや外部サービスのトークンなど **長期間有効なクレデンシャル** を使いたいとき、保管先として AWS Secrets Manager はかなり有力な選択肢です。一方で、Secrets Manager にどうやって値を登録・更新するかは別途考慮する必要があります。

本記事では、1Password の **1Password Environments** に登録したシークレットを AWS Secrets Manager に同期する機能（執筆時点でベータ）について、minimo への導入を検討した内容をまとめます。結論から言うと今回は導入を見送ったのですが、機能の仕組みとあわせて、見送った理由を紹介していきます。

https://www.1password.dev/environments/aws-secrets-manager

:::message
本記事の内容は 2026 年 12 月時点のものです。この機能はベータ版のため、画面や仕様が変わる可能性があります。最新情報は公式ドキュメントを確認してください。
:::

## 背景：クレデンシャルの「値」をどこで管理するか

### ロングタームなクレデンシャルを AWS 上のワークロードから利用するには Secrets Manager が有力

AWS 上のワークロード（ECS、Lambda、EC2 など）からクレデンシャルを使う場合、AWS Secrets Manager に保存しておけば次のような利点があります。

- IAM でワークロードごとに読み取り権限を絞れる
- KMS で暗号化され、CloudTrail で取得履歴を追える
- ECS のタスク定義から環境変数として注入するなど、AWS のサービスから標準的な方法で読み込める

AWS 間の認証であれば IAM ロールで一時クレデンシャルを使うのが基本ですが、外部 SaaS の API キーのように **どうしても長期間有効な値を持たざるを得ないもの** は、Secrets Manager に置くことが定石だと思います。

### IaC で管理したいが、値そのものを git 管理させることはアンチパターン

AWS のリソースは Terraform などの IaC で構成管理し、コードは git で管理するのが定石です。しかし、クレデンシャルのような機微な情報は **たとえ private リポジトリであっても生のまま git 管理してはいけません**。GitHub のドキュメントにも次のように明記されています。

> Don't push unencrypted authentication credentials like tokens or keys to any repository, even if the repository is private.

https://docs.github.com/en/rest/authentication/keeping-your-api-credentials-secure

そのため、IaC で管理できるのはシークレットの入れ物までで、シークレット自体は IaC の外で登録する、という運用になりがちです。

### 現状の運用と課題

minimo でも、Secrets Manager の値は **CLI やマネジメントコンソールから手動で登録する** 運用にしています。この運用でも特段問題無いのですが、次のような点が気になっていました。

- 値を登録・更新するには、作業者に AWS の権限を付与する必要がある
- 元の値（発行した API キーなど）をどこに保管しておくか、どう受け渡すかが人に依存しがち
- 誰がいつ値を変えたのかを、AWS 以外の場所と突き合わせて追いづらい

もうちょっと良い方法はないかな〜と調べていたところ、1Password Environments から AWS Secrets Manager にシークレットを同期する仕組みを見つけたので、導入を検討してみることにしました。

なお弊社では全社員に 1Password のアカウントが発行されており、個人や各組織内で活用されています。

## 1Password Environments とは

1Password Environments は、**プロジェクトや環境ごとにシークレットを環境変数として管理する** 1Password の機能です。通常の 1Password のアイテムとは分けて管理され、1 つの Environment にキーと値のペアを複数登録できます。

https://www.1password.dev/environments

### チームで共有して運用する前提の機能

Environments は個人で使うだけでなく、**組織内の複数メンバーと共有して運用する** ことが可能です。Environment ごとにアクセスできるメンバーやグループを設定でき、権限も管理できます。

## AWS Secrets Manager 同期の仕組み

全体像は次のとおりです。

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

Environment を保存すると、1Password 側の同期サービスが SAML で IAM ロールを引き受けて Secrets Manager に値を書き込みます。そのため メンバーも 1Password Environments を操作する権限さえあれば、AWS 側の権限は不要です。ワークロードは通常どおり Secrets Manager から値を取得します。

## 設定の概要

詳細な手順は公式ドキュメントにまとまっているので、参照ください。

https://www.1password.dev/environments/aws-secrets-manager

1. 1Password のデスクトップアプリで Environment を作成し、シークレットを登録する
2. AWS 側で、1Password を信頼する SAML プロバイダーと、Secrets Manager に書き込める IAM ロールを作成する
3. Environment の連携設定で IAM ロールや同期先のシークレット名などを指定し、同期を有効にする

これで Secrets Manager にシークレットが作成され、以降は Environment を保存するたびに同期されます。

## 注意点

### 既存シークレットとの衝突

新しくシークレットを同期する分には問題ありませんが、**既に Secrets Manager に登録されており、ワークロードからも読み込まれているシークレット** をこの仕組みに載せ替えようとすると、移行対応が必要です。

#### 何が起きるのか

1password Environments 経由での AWS Secrets Manager 同期機能には次の 2 つの特徴があります。

1. **同期は 1Password → AWS の片方向のみ**
   - Secrets Manager に既にある値を 1Password に取り込む機能はありません
2. **同期先と同じ名前のシークレットが既に存在するとエラーになる**
   - 既存のシークレットを「引き継いで」上書きする動作はしません

公式ドキュメントのトラブルシューティングにも、同名のシークレットが既に存在する場合は **別のシークレット名を設定するか、AWS 側の既存シークレットを削除する** よう記載されています。

![同名のシークレットが既に存在する場合のエラー](/images/1password-environments-aws-secrets-manager/05-name-conflict-error.png)

つまり、既存のシークレットを 1Password Environments 管理に移すには、次のどちらかを選ぶしかありません。

- **A. 別名で同期する**
- **B. AWS 側の既存シークレットを削除してから同期する**

B は、削除してから同期が完了するまでの間、ワークロードがシークレットを読めなくなります。本番で動いているワークロードがあるなら、現実的には A を選ぶことになります。

#### ワークロードに影響を出さずに移行するには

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

1. 既存シークレットの値を確認し、1Password の Environment に登録する
2. 既存とは **別のシークレット名** で同期する
3. ワークロードの参照先を新しいシークレットに変更してデプロイする
4. ワークロードが新しいシークレットを参照していることを確認してから、既存のシークレットを削除する

手順としてはシンプルですが、別名で登録し直したうえで、ワークロード側の参照先を切り替える作業が地味に大変です。

同名のシークレットが既に存在する場合でもエラーにせず、既存のシークレットを同期先として取り込む import のような機能があれば、シークレット名が変わらないためワークロード側の切り替えも不要になります。ぜひ対応してほしいです。

### Environment ごとに同期先の設定が必要

AWS との連携は Environment ごとに設定する仕組みなので、Environment を増やすたびに、IAM ロールや同期先のシークレット名などの連携設定を行う必要があります。

minimo でも一定規模のシークレットを Secrets Manager に登録しており、それら全てを Environments で管理しようとすると、連携の設定だけでもかなり煩雑になってしまいます。同期先の定義を複数の Environment で共通化できるよう、ぜひ対応してほしいです。

## まとめ

1Password Environments から AWS Secrets Manager にシークレットを同期する機能について、minimo への導入を検討した内容を紹介しました。

この機能を使うと、シークレットの値を 1Password で管理し、Environment を操作する権限さえあれば AWS 側の権限なしで Secrets Manager の値を更新できます。手動登録の運用で気になっていた点を解消できる、魅力的な仕組みだと感じました。

一方で、既存のシークレットと同名だとエラーになるため移行時にワークロード側の切り替えが必要になること、連携設定を Environment ごとに行う必要があることから、既に一定規模のシークレットを運用している minimo では、今回は導入を見送ることにしました。

既存シークレットの import や連携設定の共通化といった機能が提供されたら、改めて導入を検討してみようと思います。

## 参考

- [Sync secrets from 1Password to AWS Secrets Manager (beta) - 1Password Developer](https://www.1password.dev/environments/aws-secrets-manager)
- [1Password Environments - 1Password Developer](https://www.1password.dev/environments)
- [Keeping your API credentials secure - GitHub Docs](https://docs.github.com/en/rest/authentication/keeping-your-api-credentials-secure?apiVersion=2026-03-10)
