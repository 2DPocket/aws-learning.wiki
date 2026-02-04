# STS API 比較表
API名 | 認証ソース | 主なユースケース
-- | -- | --
AssumeRole | AWS認証情報 | クロスアカウントアクセス
AssumeRoleWithWebIdentity | OIDCトークン (JWT) | モバイルアプリでのソーシャルログイン（Cognitoを使わない場合）
AssumeRoleWithSAML | SAMLアサーション | 企業内SSO（Active Directory連携）
GetFederationToken | AWS認証情報 | カスタムIDブローカーの構築
GetSessionToken | AWS認証情報 | MFA認証が必要な場合のトークン取得

- クロスアカウントアクセス: ある AWS アカウントのユーザーやリソースが、別のアカウントのリソースへアクセスすることを許可する
- OIDCトークン: OIDC (Google, Facebook など) といった外部の ID プロバイダーで認証されたユーザー

### GetFederationToken  
ケース： あなたは、AWSリソースに直接アクセスするのではなく、**独自のカスタム認証システム（既存のDBなど）**をフロントエンドに持っており、そこからAWSのS3バケットへの一時的なアクセス権をユーザーに渡したいと考えています。

GetFederationTokenは、
- Amazon Cognitoを使用せず、AWS STS APIを直接呼び出して「AWS外で認証されたユーザー」に一時的な認証情報を発行する場合、最も適切なAPI
- 独自の認証システム（カスタムIDブローカー）を構築し、そこからAWSリソースへのアクセスを許可する際に使用する最適なAPI

用途: カスタムIDブローカーの構築 。

仕組み: アプリケーション側で独自の認証（例：自前DBでのユーザー名/パスワード検証）を行った後、そのサーバーがIAMユーザーの権限を使用してこのAPIを呼び出し、一時的な認証情報を発行してクライアントへ渡します 。

特徴: IAMユーザーを外部に公開することなく、安全にAWSへのアクセスを委任できます 。