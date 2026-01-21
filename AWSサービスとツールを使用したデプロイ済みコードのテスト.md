# 解説その１
### AWS Certified Developer - Associate (DVA-C02) 試験対策: Test deployed code by using AWS services and toolsの解説（2026年最新版）

このスキルはデプロイされたコードをAWSサービス/ツールを使ってテストする能力をテストします。deployed codeとは、本番/テスト環境に展開されたコードで、ユニットテストじゃなく統合/負荷/エンドツーエンドテスト。Skill 3.1.4（resources適用）やSkill 3.1.3（repositories使用）と連携して問われます。ガイドに詳細説明はないので、AWS CodeBuild/X-Rayドキュメントを基に、初心者向けにかみ砕いて進めます。例・ユースケース・応用を加え、試験の重要ポイントも織り交ぜましょう！

#### 1. 基本概念: Test deployed code by using AWS services and toolsとは？
deployed code（デプロイされたコード）をtest（テスト）するスキルで、AWSサービス/ツールを使ってパフォーマンス/機能/セキュリティを検証します。ローカルテスト（Skill 1.2.4）じゃなく、デプロイ後（cloud環境）のテスト。ツールで自動化/監視し、バグ発見/最適化。イメージで言うと、コードを「車」にデプロイして「走行テスト」するようなもの、ツールで速度/故障チェック。試験では、ツール選択と実装（テストケース/メトリクス）を説明します。

- **主なAWS Services/Tools**:  
  - **AWS X-Ray**: トレース/パフォーマンステスト（レイテンシ/エラー分析）。  
  - **Amazon CloudWatch**: ログ/メトリクス/アラームでテスト監視。  
  - **AWS CodeBuild**: CI/CDで自動テスト（buildspec.yamlでスクリプト）。  
  - **AWS Fault Injection Simulator (FIS)**: 障害注入テスト（カオスエンジニアリング）。  
  - **その他**: Amazon Inspector (セキュリティテスト), Load Testing Tools (Apache JMeter + CodeBuild)。  
  - 試験ポイント: デプロイ後テスト（統合/負荷）、メトリクス分析。2026年現在、X-Rayの更新でAI Anomaly Detection強化（異常自動検知）。

- **Testの種類**: Unit (ローカル), Integration (サービス間), End-to-End (全体フロー), Load/Stress (負荷), Security (脆弱性)。

**まとめ表（試験で覚えやすいように）**:

| ツール/サービス | 説明のポイント                           | テスト例                               |
|-----------------|------------------------------------------|----------------------------------------|
| **X-Ray**      | トレース/パフォーマンス                  | Latency分析                            |
| **CloudWatch** | ログ/メトリクス                          | Error rate監視                         |
| **CodeBuild**  | 自動ビルド/テスト                        | buildspec.yaml for unit/integration    |
| **FIS**        | 障害注入                                | Chaos test for resilience              |
| **試験関連**   | Skill 3.1.4（resources）と連携           | デプロイ後検証                         |

この表で視覚的に押さえましょう。試験では「deployed codeをtestするには？」と聞かれ、X-Ray + CloudWatchを答える。

#### 2. わかりやすい例え話（初心者向けイメージング）
日常の例で感覚をつかみましょう。試験では、こうしたアナロジーで説明する力が役立ちます。

- **Testの例: 新車の走行テスト**  
  車（deployed code）を組み立て後、道路（AWS環境）でテスト: X-Rayで速度/ルート追跡、CloudWatchでエンジン異常監視、CodeBuildで自動チェックリスト、FISで雨/故障シミュレート。ローカルテスト（組み立て前）じゃなく、走行中テスト。  
  - AWSリンク: Lambdaデプロイ後X-Rayでトレース。

これで「testは走行検証、ツールは計測器」と覚えやすいはず！

#### 3. ユースケース（実際の使い方例）
実務的なシナリオで学びましょう。試験では、ユースケースベースの問題（例: 「このtestを実装するには？」）が多いです。

- **ユースケース: Lambda関数テスト**  
  デプロイ後X-Rayでエンドツーエンドトレース、CloudWatchでエラーログ監視、CodeBuildで統合テスト。  
  - なぜ？ パフォーマンス/バグ発見。

- **ユースケース: ECSアプリ負荷テスト**  
  FISで障害注入（CPU stress）、CloudWatchでメトリクス分析。  
  - なぜ？ 耐障害性検証。

重要ポイント: 2026年現在、X-Rayの更新でActive Tracing強化（自動サンプリング）。FISでカオス実験テンプレート追加。

#### 4. 応用: AWSでどう実装？（合格レベルの深掘り）
基本を応用し、ドメイン3の他のスキル（例: Skill 3.1.4のresources）とつなげましょう。

- **X-Ray/CloudWatchの応用**: X-Ray Annotationsでカスタムメトリクス、CloudWatch SyntheticsでE2Eテスト。例: Resources重アプリ – test + 調整最適化。  
  - 試験例: 「実装フロー？」→ X-Ray enable + CloudWatch alarm。

- **CodeBuild/FISの応用**: buildspecでテストスクリプト、FIS Experiment Templateでシナリオ定義。例: Dependencies + test – ビルド後自動検証 + 冪等性。  
  - 試験例: 「負荷testは？」→ FIS + CloudWatch metrics。

- **全体応用**: CodePipeline統合でCI/CDテスト、Amazon Inspector for security scan。例: Multi-Env – dev test + prod monitor。2026年トレンド: Amazon Qでtestコード生成。耐障害性: FIS Chaos + Recovery Test。

**試験Tips（合格のための重要ポイント）**:
- ガイドのSkill 3.2.1は実践型なので、違いを「X-Ray: トレース、CloudWatch: 監視、CodeBuild: 自動、FIS: 障害」と簡潔に。  
- 関連: Well-ArchitectedのReliabilityでtest推奨。2026年更新で、X-RayのAI Insights強化。  
- 勉強法: AWS Free Tierでハンズオン（X-Ray付きLambda test）。Udemyの2026版コースやTutorials Dojoの練習問題で復習。  
- 注意: 認定有効期間3年。合格後、DevOps Engineerで深掘り。おさえるべき追加内容: Test Types (Unit/Integration/Load), X-Ray Sampling Rules。

# 解説その２
**Skill 3.2.1「AWSサービスとツールを使用したデプロイ済みコードのテスト」** をマスターしましょう。

これまでは「デプロイ（配備）する準備」について学びましたが、今回は**「配備したものが、実際の環境で本当に正しく動いているか確認する」**工程です。

---

### 1. 「デプロイ済みコードのテスト」とは？

料理に例えると、これまでのテストは「味見（ユニットテスト）」でした。今回のテストは、**「完成した料理をお客様のテーブルに運び、最適な温度で、注文通りに提供されているか確認する（受入・動作確認）」**作業です。

コードがローカルPCで動いても、AWS環境（ネットワーク、権限、データベース接続など）で動くとは限りません。だからこそ、「デプロイ後」のテストが不可欠なのです。

---

### 2. 試験に出る！テストを支えるAWSサービスとツール

試験では、**「どのタイミングで、どのツールを使ってテストするか」**が問われます。

#### ① AWS CodeBuild（ビルド・テストの自動化）

* **役割**: `buildspec.yml` にテストコマンドを書き込み、デプロイ直前や直後に実行します。
* **ポイント**: ユニットテストだけでなく、デプロイ後の環境に対してAPIを叩く「統合テスト」もここで実行可能です。

#### ② AWS CodeDeploy の「フック (Hooks)」（超重要！）

デプロイの進行中に、特定のタイミングでテストコード（Lambdaなど）を割り込ませる仕組みです。

* **Lambdaデプロイの場合**: `BeforeAllowTraffic`（トラフィックを流す前）や `AfterAllowTraffic`（流した後）にテスト用Lambdaを動かし、失敗したら自動でロールバックさせます。
* **EC2デプロイの場合**: `ValidateService` というフックで、サービスが正常に立ち上がったかを確認します。

#### ③ Amazon CloudWatch Synthetics (Canaries)

* **役割**: 24時間365日、ユーザーのふりをしてAPIやウェブサイトにアクセスし続ける「カナリア（炭鉱の鳥）」のようなツールです。
* **ポイント**: デプロイした直後だけでなく、その後もずっと正常に動いているかをテストし続けます。

#### ④ Amazon X-Ray（分散トレーシング）

* **役割**: 「テストでエラーが出たが、どこで止まったかわからない」という時に使います。
* **ポイント**: 複数のサービス（Lambda → DynamoDBなど）をまたぐ処理のどこで時間がかかっているか、どこでエラーが起きているかを可視化します。

---

### 3. 具体的なユースケース：青緑（Blue/Green）デプロイでのテスト

**シナリオ：新機能を追加した注文APIのリリース**

1. **新しい環境（Green）**にコードをデプロイします。まだユーザーはアクセスしていません。
2. **CodeDeploy の `BeforeAllowTraffic` フック**が発動し、テスト用のLambda関数が実行されます。
3. テストLambdaが Green環境のAPIに「テスト注文」を送り、データベースに正しく書き込まれるか確認します。
4. **テスト合格**: ユーザーのトラフィックを Greenに切り替えます。
5. **テスト不合格**: 即座にデプロイを中止し、古い環境（Blue）を維持します。これを**「自動ロールバック」**と呼びます。

---

### 4. 応用編：モック (Mock) と実リソースの使い分け

テスト時には、本物のサービスを叩かずに「偽物（モック）」を使うこともあります。

* **API Gateway の「Mock統合」**: バックエンド（Lambdaなど）が未完成でも、API Gateway単体で固定のレスポンスを返させて、フロントエンドのテストができます。
* **ローカルテストツール (AWS SAM CLI / LocalStack)**: AWSにデプロイする「前」に、自分のPC上でAWS環境を模倣してテストすることで、デプロイ回数を減らし開発効率を上げます。

---

### 5. 試験合格のためのおさえるべき重要内容

DVA-C02の試験で「デプロイ後のテスト」に関する問題が出たら、以下のキーワードをチェックしてください。

| 状況・悩み | 正解に繋がるキーワード |
| --- | --- |
| **デプロイ中にテストして、ダメなら戻したい** | **CodeDeploy Hooks** (`BeforeAllowTraffic` など) |
| **APIが常に生きているか24時間監視したい** | **CloudWatch Synthetics (Canaries)** |
| **分散したサービス間のエラー箇所を特定したい** | **Amazon X-Ray** |
| **特定のユーザーだけに新機能を試したい** | **CloudWatch Evidently** (A/Bテスト用サービス) |
| **Lambda関数をコンソールから手軽に叩きたい** | **Test Events** (JSON形式の入力データ) |

---

### 講師からのアドバイス

試験では特に **「CodeDeploy の AppSpec.yml でどのフックを使うべきか？」** がよく問われます。

* **「トラフィックを切り替える前」**にテストしたいなら → `BeforeAllowTraffic`
* **「切り替えが完了した後の最終確認」**なら → `AfterAllowTraffic`

この違いを明確にイメージしておきましょう。デプロイは「一か八か」ではなく、こうした「ガードレール（テスト）」があるからこそ安全に行えるのです。
