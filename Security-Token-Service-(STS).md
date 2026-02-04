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
