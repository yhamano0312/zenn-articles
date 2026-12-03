---
title: "1Password Environments から AWS Secrets Manager にシークレットを同期してみた"
emoji: "🔐"
type: "tech"
topics: ["1password", "aws", "secretsmanager", "security", "iac"]
published: false
---

## はじめに

AWS 上のワークロードから API キーや外部サービスのトークンなど **長期間有効なクレデンシャル** を使いたいとき、保管先として AWS Secrets Manager はかなり有力な選択肢です。一方で、Secrets Manager にどうやって値を登録・更新するか、つまり **「シークレットの値そのものをどこで管理するか」** は意外と悩ましい問題です。

本記事では、1Password の **1Password Environments** に登録したシークレットを AWS Secrets Manager に同期する機能（執筆時点でベータ）を試してみたので、その仕組みと設定手順、使ってみて分かった注意点をまとめます。

https://www.1password.dev/environments/aws-secrets-manager

:::message
本記事の内容は 2026 年 12 月時点のものです。この機能はベータ版のため、画面や仕様が変わる可能性があります。最新情報は公式ドキュメントを確認してください。
:::

## 背景：クレデンシャルの「値」をどこで管理するか

### ロングタームなクレデンシャルは Secrets Manager が有力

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

つまり、「このサービスの本番用シークレットは、このチームのメンバーだけが編集できる」といった管理を 1Password 側で完結できます。共有の具体的な手順は後述します。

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

## 前提条件

- 1Password のアカウント（チームで共有する場合はビジネス / チーム向けアカウント）
- 1Password デスクトップアプリ
- Environments ポリシーが有効化されていること
- IAM リソース（SAML プロバイダー、IAM ポリシー、IAM ロール）を作成できる AWS アカウント

## 設定手順

ここからは実際の設定手順です。

:::message alert
この手順では、AWS アカウントに IAM リソースを作成し、Secrets Manager にシークレットを書き込みます。**検証用の AWS アカウント・リージョン** で実施し、同期先のシークレット名が既存のシークレットと重複しないことを事前に確認してください。
:::

### Step 0: Environment を作成してシークレットを登録する

1Password デスクトップアプリのサイドバーから **Developer** > **View Environments** を開き、**New environment** を選択します。

<!-- TODO: スクリーンショット差し替え -->
![Developer > View Environments の画面](/images/1password-environments-aws-secrets-manager/00-view-environments.png)

Environment 名を入力して保存します。今回は検証用に `<Environment 名>` という名前にしました。

<!-- TODO: スクリーンショット差し替え -->
![New environment の作成ダイアログ](/images/1password-environments-aws-secrets-manager/01-new-environment.png)

作成した Environment を開き、**New secret** からシークレットを追加します。既存の `.env` ファイルがある場合は **Import .env file** でまとめて取り込むこともできます。

<!-- TODO: スクリーンショット差し替え -->
![Environment にシークレットを追加した画面](/images/1password-environments-aws-secrets-manager/02-add-secrets.png)

:::message
Environment の値は入力したとおりの文字列で返されます。値にスペースが含まれる場合はダブルクォートで囲む（`"bar baz"`）、特殊文字は `\` でエスケープする（`\$100`）など、通常の `.env` ファイルと同じ書き方をする必要があります。
:::

### Step 1: AWS Secrets Manager の設定画面を開く

**Developer** > **View Environments** から対象の Environment を開き、**Connect to** の欄にある **AWS Secrets Manager** の **Connect** を選択します。

<!-- TODO: スクリーンショット差し替え -->
![Connect to 欄の AWS Secrets Manager](/images/1password-environments-aws-secrets-manager/03-connect-aws.png)

AWS Secrets Manager の設定画面が開きます。以降はこの画面と AWS マネジメントコンソールを行き来しながら設定していきます。

<!-- TODO: スクリーンショット差し替え -->
![AWS Secrets Manager の設定画面](/images/1password-environments-aws-secrets-manager/04-config-page.png)

### Step 2: SAML プロバイダーを登録する

#### 2.1 SAML メタデータをダウンロードする

1Password の設定画面で **Download SAML metadata** を選択し、`saml-metadata.xml` をダウンロードします。

#### 2.2 AWS に SAML プロバイダーを追加する

IAM コンソールのナビゲーションペインから **ID プロバイダ（Identity providers）** を開き、**プロバイダを追加（Add provider）** を選択します。

| 項目 | 設定値 |
| --- | --- |
| プロバイダのタイプ | SAML |
| プロバイダ名 | 任意（例：`1PasswordSecretsSync`） |
| メタデータドキュメント | ダウンロードした `saml-metadata.xml` |

<!-- TODO: スクリーンショット差し替え -->
![IAM コンソールで SAML プロバイダーを追加する画面](/images/1password-environments-aws-secrets-manager/05-add-saml-provider.png)

#### 2.3 SAML プロバイダーの ARN を 1Password に設定する

作成したプロバイダーの詳細画面を開き、概要（Summary）に表示される ARN をコピーして、1Password の設定画面の **SAML provider ARN** に貼り付けます。

<!-- TODO: スクリーンショット差し替え -->
![SAML provider ARN を入力した 1Password の設定画面](/images/1password-environments-aws-secrets-manager/06-saml-provider-arn.png)

### Step 3: IAM ポリシーを作成する

IAM コンソールの **ポリシー** > **ポリシーの作成** から、JSON エディタで次のポリシーを作成します（公式ドキュメント記載のものそのままです）。ポリシー名は任意で、例えば `1PasswordSecretsSync` とします。

```json:1PasswordSecretsSync
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:DescribeSecret",
        "secretsmanager:RestoreSecret",
        "secretsmanager:PutSecretValue",
        "secretsmanager:CreateSecret",
        "secretsmanager:DeleteSecret",
        "secretsmanager:TagResource",
        "secretsmanager:UpdateSecret"
      ],
      "Resource": "*"
    }
  ]
}
```

<!-- TODO: スクリーンショット差し替え -->
![IAM ポリシーの作成画面](/images/1password-environments-aws-secrets-manager/07-create-policy.png)

:::message
`"Resource": "*"` となっているため、このロールはアカウント内のすべてのシークレットに対して作成・更新・削除ができる権限を持ちます。本番利用では、同期先のシークレット名のプレフィックスなどで `Resource` を絞れないか検討したいところです。ただし、後述の **Test connection** では一時的なプレースホルダーのシークレットが作成・削除されるため、絞り込みすぎるとテストが失敗する可能性があります。
:::

### Step 4: IAM ロールを作成する

#### 4.1 AWS で IAM ロールを作成する

IAM コンソールの **ロール** > **ロールを作成** を選択し、信頼されたエンティティタイプに **SAML 2.0 フェデレーション** を選択します。SAML 2.0 ベースのプロバイダーには Step 2 で作成したプロバイダーを指定します。

<!-- TODO: プログラムによるアクセスのみ / コンソールアクセスも許可 のどちらを選んだか追記 -->

**条件** の欄で **条件を追加** を選択し、次のように設定します。

| 項目 | 設定値 |
| --- | --- |
| キー | `SAML:sub` |
| 条件 | `StringEquals` |
| 値 | 1Password の設定画面で **Copy SAML subject** を選択してコピーした値 |

<!-- TODO: スクリーンショット差し替え -->
![IAM ロールの信頼されたエンティティ設定画面](/images/1password-environments-aws-secrets-manager/08-create-role-trust.png)

次の画面で Step 3 で作成したポリシーのチェックボックスを選択し、ロール名を入力してロールを作成します。

:::message
ポリシーを選択する際は、ポリシー名のリンクではなく **チェックボックス** を選択してください。ポリシー名を選択するとポリシーの詳細画面に遷移してしまいます。
:::

<!-- TODO: スクリーンショット差し替え -->
![IAM ロールに許可ポリシーを追加する画面](/images/1password-environments-aws-secrets-manager/09-create-role-policy.png)

#### 4.2 IAM ロールの ARN を 1Password に設定する

作成したロールの詳細画面から ARN をコピーし、1Password の設定画面の **IAM role ARN** に貼り付けます。

<!-- TODO: スクリーンショット差し替え -->
![IAM role ARN を入力した 1Password の設定画面](/images/1password-environments-aws-secrets-manager/10-iam-role-arn.png)

### Step 5: 同期先のリージョンとシークレット名を設定する

1Password の設定画面で、次の項目を設定します。

| 項目 | 設定値 |
| --- | --- |
| Target region | 同期先のリージョン（例：`ap-northeast-1`） |
| Target secret name | 同期先のシークレット名。デフォルトで Environment 名が入る |
| KMS key ID（任意） | カスタマーマネージドキーを使う場合はキー ID または ARN |

<!-- TODO: スクリーンショット差し替え -->
![Target region と Target secret name の設定画面](/images/1password-environments-aws-secrets-manager/11-target-settings.png)

Secrets Manager は同じ名前のシークレットを作成できないため、**Target secret name はリージョン内で一意な名前にする必要があります**。この制約が後述する「既存シークレットとの衝突」の話につながります。

また、カスタム KMS キーを指定する場合は、IAM ロールに KMS の必要な権限を追加しておく必要があります。

### Step 6: 連携を作成する

設定内容を確認し、**Create integration** を選択します。

<!-- TODO: スクリーンショット差し替え -->
![Create integration を選択する画面](/images/1password-environments-aws-secrets-manager/12-create-integration.png)

### Step 7: 接続テストをして連携を有効化する

**Test connection** を選択して AWS への接続をテストします。このテストでは、Secrets Manager にプレースホルダーのシークレットを作成してすぐに削除することで、必要な権限が付与されているかを確認しています。

テストが成功したら、トグルをオンにして連携を有効化します。

<!-- TODO: スクリーンショット差し替え -->
![Test connection が成功し、連携を有効化した画面](/images/1password-environments-aws-secrets-manager/13-test-connection.png)

### Step 8: 同期されたことを確認する

連携を有効化すると、Environment のシークレットが Secrets Manager に同期されます。マネジメントコンソールで、Target secret name に指定した名前のシークレットが作成されていることを確認します。

<!-- TODO: スクリーンショット差し替え -->
![Secrets Manager に同期されたシークレット](/images/1password-environments-aws-secrets-manager/14-synced-secret.png)

CLI で確認する場合は次のとおりです（`<Target secret name>` は自分の設定値に置き換えてください）。値が出力されるので、実行する端末や画面共有の状況には注意してください。

```bash
aws secretsmanager get-secret-value \
  --region ap-northeast-1 \
  --secret-id <Target secret name> \
  --query SecretString \
  --output text
```

<!-- TODO: 実際にどのような形式（JSON のキー/バリューなど）で格納されたかを追記 -->

あとは、ECS タスク定義の `secrets`、Lambda の AWS Parameters and Secrets Lambda Extension、AWS SDK の `GetSecretValue` など、AWS が提供する通常の方法でワークロードから読み込めます。

### シークレットを更新する

シークレットを追加・更新・削除したい場合は、1Password の Environment で **Edit** を選択して編集し、保存します。保存をトリガーに再度 AWS に同期されます。

<!-- TODO: スクリーンショット差し替え -->
![Environment を編集して保存する画面](/images/1password-environments-aws-secrets-manager/15-edit-environment.png)

同期を一時的に止めたい場合は、Environment の AWS Secrets Manager カードのトグルを **Disabled** に、連携自体を削除したい場合は縦三点リーダー > **Delete integration** を選択します。

## Environment をチームメンバーに共有する

連携を設定したら、Environment をチームメンバーに共有します。共有されたメンバーは、AWS の権限がなくても 1Password 上で Environment を編集でき、その変更が Secrets Manager に同期されます。

1. 1Password デスクトップアプリで **Developer** > **View Environments** を開く
2. 共有したい Environment を選択し、**Manage environment** > **Manage access** を選択する（1Password の管理コンソールに遷移します）
3. **Manage** を選択し、追加したいメンバーまたはグループを検索して選択する
4. 「Environment access」画面の **People** または **Groups** タブで、メンバー / グループ名の横の三点リーダーから権限を選択する
   - **allow viewing**：閲覧のみ
   - **allow editing**：編集可
   - **allow managing**：管理可

<!-- TODO: スクリーンショット差し替え -->
![Manage environment > Manage access](/images/1password-environments-aws-secrets-manager/16-manage-access.png)

<!-- TODO: スクリーンショット差し替え -->
![管理コンソールの Environment access 画面](/images/1password-environments-aws-secrets-manager/17-environment-access.png)

アクセス権は **Environment ごとに付与する必要がある** ため、例えば `myapp-dev` は開発メンバー全員に編集権限、`myapp-prod` は一部のメンバーのみ編集権限、といった運用ができます。個人ではなくグループ単位で付与しておくと、メンバーの入れ替わりにも対応しやすいと思います。

メンバーのアクセスを外す場合は、同じ画面で三点リーダーから **Remove Access** を選択します。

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
![同名のシークレットが既に存在する場合のエラー](/images/1password-environments-aws-secrets-manager/18-name-conflict-error.png)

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
