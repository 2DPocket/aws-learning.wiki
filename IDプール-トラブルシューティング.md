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
- [これも参考になるかも](https://github.com/2DPocket/aws-learning/wiki/%E8%AA%8D%E8%A8%BC%E3%81%A8%E8%AA%8D%E5%8F%AF%E3%80%80%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%84%E3%82%8D%E3%81%84%E3%82%8D%E3%82%B1%E3%83%BC%E3%82%B9#%E3%81%82%E3%81%AA%E3%81%9F%E3%81%AF%E6%95%B0%E7%99%BE%E4%B8%87%E4%BA%BA%E3%81%AE%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%8C%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B%E5%86%99%E7%9C%9F%E5%85%B1%E6%9C%89%E3%82%A2%E3%83%97%E3%83%AA%E3%82%92%E9%96%8B%E7%99%BA%E3%81%97%E3%81%A6%E3%81%84%E3%81%BE%E3%81%99%E5%90%84%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%AFamazon-s3%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E5%86%85%E3%81%AE%E8%87%AA%E5%88%86%E8%87%AA%E8%BA%AB%E3%81%AEid%E3%81%A8%E5%90%8C%E3%81%98%E5%90%8D%E5%89%8D%E3%81%AE%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%81%AB%E3%81%AE%E3%81%BF%E5%86%99%E7%9C%9F%E3%81%AE%E3%82%A2%E3%83%83%E3%83%97%E3%83%AD%E3%83%BC%E3%83%89%E3%81%A8%E9%96%B2%E8%A6%A7%E3%81%8C%E3%81%A7%E3%81%8D%E3%82%8B%E3%82%88%E3%81%86%E3%81%AB%E5%88%B6%E9%99%90%E3%81%99%E3%82%8B%E5%BF%85%E8%A6%81%E3%81%8C%E3%81%82%E3%82%8A%E3%81%BE%E3%81%99)