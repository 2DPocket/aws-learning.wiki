## あるモバイルアプリで、Cognito Identity Pools（IDプール）を使用してAWSの一時的な認証情報を取得しています。しかし、開発者がSDKを使用してS3バケットにファイルをアップロードしようとすると、AccessDenied エラーが発生しました。

調査の結果、Identity Poolに関連付けられた IAMロールの信頼ポリシー（Trust Policy） に不備がある可能性があることがわかりました。Identity Poolが一時的な認証情報を発行するために、信頼ポリシーの Principal 要素に指定すべき正しい値は?

- `"Federated": "cognito-identity.amazonaws.com"`

"Federated": "cognito-identity.amazonaws.com" は、Amazon Cognito IDプール（Identity Pools）が一時的な認証情報を発行するために、IAMロールを引き受ける（AssumeRole）ことを許可する際の正しい指定方法です 。

IAMロールには「何ができるか」を定義する許可ポリシーと、「誰がこのロールを使えるか」を定義する**信頼ポリシー（Trust Policy）**の2つが必要です 。
- Federated Principal: Amazon Cognito IDプールは「ウェブアイデンティティフェデレーション」という仕組みを利用するため、Service ではなく Federated を使用して、信頼できるエンティティを指定します 。
- 信頼ポリシーの例: 実際のポリシーでは、単にサービス名を指定するだけでなく、以下のように Condition ブロックで「特定のIDプールIDのみ」に制限するのが一般的です 。
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "cognito-identity.amazonaws.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "cognito-identity.amazonaws.com:aud": "us-east-1:xxxx-xxxx-xxxx"
        },
        "ForAnyValue:StringLike": {
          "cognito-identity.amazonaws.com:amr": "authenticated"
        }
      }
    }
  ]
}
```

#### ポイント
- 信頼関係の設定ミス: InvalidIdentityPoolConfigurationException というエラーが発生した場合、この信頼ポリシーの設定ミスが原因であることが試験でもよく問われます 。
- sts:AssumeRoleWithWebIdentity: 信頼ポリシー内で許可すべきアクション名もセットで覚えておきましょう 。

## ある開発者が、Cognitoを使用して認証を実装しました。ユーザーは正常にログインでき、一時的なAWS認証情報も取得できています。しかし、取得した認証情報を使って Amazon DynamoDB のテーブルから特定のアイテムを読み取ろうとすると、AccessDeniedException が発生しました。

IAMポリシーを確認したところ、以下の条件ブロックが含まれていました。 
```json
"Condition": { "ForAllValues:StringEquals": { "dynamodb:LeadingKeys": ["${cognito-identity.amazonaws.com:sub}"] } }
```
このエラーの最も可能性の高い原因は?

- DynamoDBテーブルのパーティションキーの値が、ユーザーの Cognito Identity ID と一致していない 。

これは「ポリシー変数による行レベルのアクセス制御」のトラブルシューティング
- dynamodb:LeadingKeys の役割: この条件キーは、アクセスしようとしているアイテムのパーティションキーが、指定された値（ここでは ${cognito-identity.amazonaws.com:sub}）と一致するかどうかを検証します 。
- エラーの原因: 認証情報（クレデンシャル）自体は有効であっても、DynamoDB上のデータのパーティションキーがユーザーの Identity ID（us-east-1:xxxx...）と一文字でも異なれば、ポリシーの条件を満たさず AccessDenied となります 。
- 開発者の注意点: アプリケーション側でデータを書き込む際に、誤って User Pool の sub（UUID）をキーにしてしまい、読み取り時に Identity Pool の Identity ID で制限をかけようとするミスがよく起こります。これらは別物であることに注意が必要です。