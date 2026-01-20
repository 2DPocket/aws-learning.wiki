# 全体の解説
[AWS のサービスによる開発（ドメイン1）解説](https://docs.google.com/document/d/1D8PoIbGvNvIuUiYF_Kwo1ON6Vv7CNpUU08Z4MRI5SsA/edit?tab=t.0)

# タスク 1: AWS でホストされているアプリケーション用のコードの開発
- [[アーキテクチャパターン]]
    - [[アーキテクチャパターン　その２]]
    - [[べき等性]]
- [[ステートレスとステートフル]]
    - [[ステートレスとステートフル　その２]]
- [[密結合されたコンポーネントと疎結合されたコンポーネントの違い]]
    - [[REL04‐BP02「Implement loosely coupled dependencies」]]
    - [[Loosely Coupled Scenarios]]
    - [[Tightly Coupled Scenarios]]
    - [[AWS Well‐Architected Framework Design Principlesの解説]]
- [[同期パターンと非同期パターンの違い]]
- [[フォールトトレラントな設計パターン]]
- [[APIの作成・拡張・保守]]
- [[開発環境（AWS SAMなど）でのユニットテストの作成と実行]]
- [[AWS のサービスを使用したデータストリーミングの処理]]
- [[API と AWS SDK を使用した AWS のサービスとやり取りするためのコードの 作成]]
- [[メッセージングサービスを使用するためのコードの作成]]
- Use Amazon Q Developer to assist with development
- [[Amazon EventBridge によるイベント駆動型パターンの実装]]
- [[サードパーティサービス連携におけるレジリエンス（回復力）の実装]]

# タスク 2: AWS Lambda 用のコードの開発
- [[LambdaからVPC内のプライベートリソースへのアクセス]]
- [[Lambda関数の詳細設定（環境変数とパラメータ）]]
- [[Lambda のイベントライフサイクルとエラーハンドリング]]
- [[AWSにおけるテストコードの記述と実行]]
- [[Lambda と AWS サービスの統合]]
- [[Lambdaのパフォーマンスを最大化するチューニング術]]
- [[Lambdaによるニアリアルタイムなデータ処理と変換]]

# タスク 3: アプリケーション開発でのデータストアの使用
- [[高カーディナリティなパーティションキーによるアクセスの分散]]
- [[データベースの整合性モデル（結果整合性と強力な整合性）]]
- [[DynamoDB の Query（クエリ）と Scan（スキャン）の違い]]
- [[DynamoDB のキー設計とインデックス（GSI・LSI）]]
- [[データのシリアライズとデシリアライズ：永続化の架け橋]]
- [[データストアの利用・管理・メンテナンス]]
- [[データライフサイクルの管理（Manage data lifecycles）]]
- [[データキャッシングサービス（Data Caching Services）の活用]]
- [[アクセスパターンに基づいた専門的なデータストアの活用]]