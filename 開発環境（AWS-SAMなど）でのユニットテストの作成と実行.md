# 解説その1
### AWS Certified Developer - Associate (DVA-C02) 試験対策: Write and run unit tests in development environments (for example, using AWS SAM)の解説（2026年最新版）

AWSのexam guideは2025年末にリビジョンされ、DVA-C02のドメイン1（Development with AWS Services）のSkill 1.1.7として「Write and run unit tests in development environments (for example, using AWS SAM)」が引き続き出題されています。 このガイドのバージョン1.3では、サービス短縮名リストが試験ヘルプに追加されましたが、Skill 1.1.7の内容自体に変更はありません。 試験のウェイトはドメイン1全体で約32%で、このスキルはサーバーレスアプリのローカルテスト能力をテストし、AWS SAM（Serverless Application Model）を例にユニットテストを書いて実行する。 ガイドに詳細説明はないので、AWS SAMドキュメントのTestingセクションやPrescriptive Guidanceを基に、初心者向けにかみ砕いて進めます。  例・ユースケース・応用を加え、試験の重要ポイントも織り交ぜましょう！

#### 1. 基本概念: Write and run unit tests in development environmentsとは？
ユニットテストとは、コードの小さな単位（例: 関数やメソッド）を個別にテストするもの。開発環境（ローカルPCやIDE）で書いて実行し、バグを早めに発見します。AWS SAMはサーバーレスアプリ（Lambda, API Gatewayなど）をモデル化するオープンソースツールで、SAM CLIを使ってローカルでテスト可能。試験では、SAMを使ってLambda関数などのユニットテストを実装する能力を問われます。

- **Write unit tests (テストを書く)**: 言語ごとのフレームワーク（例: Pythonのpytest, Node.jsのJest）でテストコードを作成。入力（event）、出力（return値）、エラーケースを検証。モック（mock）でAWSサービス（DynamoDBなど）をシミュレート。  
  - 試験ポイント: Lambdaハンドラーのテスト（event/contextをモック）。2026年現在、SAM CLI v1.112でpytest/Jest統合が強化。

- **Run unit tests (テストを実行)**: SAM CLIのsam local invokeやbuildコマンドでローカル実行。クラウド環境をエミュレート（模倣）。  
  - 試験ポイント: template.yamlでリソース定義、sam buildでビルド後テスト。Skill 1.1.6（APIメンテ）と連携 – APIハンドラーのテストに使う。

**まとめ表（試験で覚えやすいように）**:

| 項目          | 説明のポイント                           | AWSツール例                            |
|---------------|------------------------------------------|----------------------------------------|
| **Write**    | テストコード作成（モック/アサート）     | pytest/JestでLambda検証                |
| **Run**      | ローカル実行（エミュレート）            | sam local invoke / start-api           |
| **Best Practices** | モック/カバレッジ/TDD                   | SAM Accelerateで高速化                 |

この表で、Skill 1.1.7の全体像を押さえましょう。試験では「SAMでユニットテストを実行するには？」と聞かれ、sam localコマンドを答える。

#### 2. わかりやすい例え話（初心者向けイメージング）
日常の例で感覚をつかみましょう。試験では、こうしたアナロジーで説明する力が役立ちます。

- **Writeの例: レシピの材料チェック**  
  料理レシピ（コード）の各ステップ（関数）を個別にテスト（例: 塩の量が正しいか）。  
  - AWSリンク: Lambda関数をpytestでテスト – 入力イベントをモック。

- **Runの例: 自宅キッチンでの試作**  
  ローカルキッチン（開発環境）でレシピを実行して味見。  
  - AWSリンク: sam local invokeでLambdaをローカル実行。

これで「テストはバグ予防、SAMは自宅試作」と覚えやすいはず！

#### 3. ユースケース（実際の使い方例）
実務的なシナリオで学びましょう。試験では、ユースケースベースの問題（例: 「このLambdaをテストするには？」）が多いです。

- **Writeのユースケース: Lambda関数のユニットテスト**  
  ユーザー登録Lambdaで、入力JSONを検証するテストコードを書く。Jestでassert文を使い、エラーケースをカバー（例: 無効メールで例外）。  
  - なぜ？ デプロイ前に論理エラー発見。

- **Runのユースケース: SAMアプリのローカルテスト**  
  SAM template.yamlでLambda定義、sam buildでビルド後、sam local invokeでテスト実行。イベントJSONを入力して出力確認。  
  - なぜ？ クラウド料金節約、耐障害性確認。

重要ポイント: 2026年現在、SAM CLIの更新でSAM Accelerateが標準（クラウド同期テスト高速化）。motoライブラリでAWSサービスモック。 

#### 4. 応用: AWSでどう実装？（合格レベルの深掘り）
基本を応用し、ドメイン1の他のスキル（例: Skill 1.1.5の耐障害性）とつなげましょう。

- **Writeの応用**: pytest fixtureでモック作成、coverageツールでテストカバレッジ測定。例: 非同期Lambdaでevent loopテスト – 冪等性/エラーハンドリング確認。TDD（Test-Driven Development）でテスト先行開発。  
  - 試験例: 「ユニットテストを書くには？」→ Jest + motoモック。

- **Runの応用**: sam local start-apiでAPIローカルサーバー起動、sam validateでtemplate検証。例: CI/CD（CodeBuild）で自動テスト – 耐障害性向上。2026年トレンド: Amazon Qでテストコード生成。 モックテスト/クラウドテスト/エミュレーションの組み合わせ。

**試験Tips（合格のための重要ポイント）**:
- ガイドのSkill 1.1.7は実践型なので、コマンドを覚え（sam build/invoke）。ベストプラクティス: モックで依存隔離、カバレッジ80%以上、TDD採用。
- 関連: Well-ArchitectedのOperational Excellenceでテスト自動化。2026年更新で、SAM Accelerateのクラウド同期テスト強化。
- 勉強法: AWS Free Tierでハンズオン（SAM CLIインストール、pytest/Jestテスト）。Udemyの2026版コースやTutorials Dojoの練習問題で復習。
- 注意: 認定有効期間3年。合格後、DevOps Engineer Professionalで統合テスト深掘り。おさえるべき追加内容: motoでSQS/SESモック、sam logsでデバッグ。

# 解説その２
AWS認定デベロッパー — アソシエイト（DVA-C02）合格を目指して、一緒に頑張りましょう！私はあなたの講師として、この重要なスキルを「現場で使える知識」と「試験に受かるポイント」の両面から噛み砕いて解説します。

今回のテーマは **Skill 1.1.7: 開発環境（AWS SAMなど）でのユニットテストの作成と実行** です。

---

### 1. ユニットテストとは？（入門編）

まず、「ユニットテスト」を料理に例えてみましょう。
コース料理を出す前に、「ソースの味はちょうどいいか？」「肉の焼き加減は適切か？」と、パーツごとに確認しますよね。これが**ユニットテスト**です。

* **定義:** プログラムの最小単位（関数やメソッド）が、期待通りに動くかを確認するテストです。
* **特徴:** データベースや外部のAPI（S3やDynamoDBなど）には接続せず、その**ロジックだけ**をテストします。

### 2. なぜ AWS SAM を使うのか？

AWSでサーバーレスアプリ（Lambdaなど）を作る際、毎回AWSにアップロード（デプロイ）して動作確認するのは時間がかかります。そこで登場するのが **AWS SAM (Serverless Application Model)** です。

SAMを使うと、**自分のパソコン（ローカル環境）**でAWSとほぼ同じ環境を再現し、素早くテストが実行できます。

---

### 3. 試験に出る！SAMを使ったテスト実行の3大機能

試験では「どのコマンドを使って、どうテストするか」が問われます。

#### ① `sam local invoke`（Lambdaの単体実行）

* **内容:** 特定のLambda関数を1回だけ実行します。
* **ユースケース:** 「このデータ（イベント）を渡したとき、正しい計算結果が返ってくるか？」を確認したい時。
* **例:** `sam local invoke "MyLambdaFunction" -e event.json`

#### ② `sam local start-api`（APIのテスト）

* **内容:** 自分のPC上に擬似的なAPI Gatewayを立ち上げます。
* **ユースケース:** ブラウザや `curl` コマンドを使って、HTTPリクエスト（GETやPOST）を送ってテストしたい時。

#### ③ `sam local start-lambda`（ローカルエンドポイントの作成）

* **内容:** ローカルでLambdaを常駐させ、AWS SDKから呼び出せるようにします。

---

### 4. 応用：依存関係の切り離し（モック化）

ユニットテストの鉄則は「本物のAWSリソースを使わない」ことです。しかし、Lambdaの中で「DynamoDBにデータを保存する」という処理がある場合、どうすればいいでしょうか？

ここで重要なのが **モック（Mock）** というテクニックです。

* **やり方:** プログラムの中で「DynamoDBに保存するふりをする偽物の部品」に差し替えます。
* **メリット:**
* テストが高速。
* インターネットがなくてもテストできる。
* 本物のデータが汚れない。
* **AWS料金がかからない！**



---

### 5. 実際のユースケース：計算用Lambdaのテスト

**シナリオ:** 入力された2つの数字を足すだけのLambda関数を開発中。

1. **コード作成:** `def add(a, b): return a + b` という関数を書く。
2. **テストコード作成:** `assert add(1, 2) == 3` というテストコードを書く。
3. **SAMで実行:** `sam local invoke` で、入力データ `{ "a": 1, "b": 2 }` を渡して、結果が `3` になるか確認する。
4. **修正:** もし結果が `4` になったら、デプロイする前に自分のPC上でバグに気づけます。

---

### 6. 試験対策！おさえるべき重要ポイント

DVA-C02試験で「テスト」に関する問題が出たら、以下のキーワードを思い出してください。

* **ローカルテストの推奨:** 「デプロイ前にエラーを見つけるにはどうすればよいか？」という問いには、「AWS SAMを使ってローカルで実行・テストする」が正解の有力候補です。
* **ビルドプロセスの一部:** ユニットテストは通常、**CI/CDパイプライン（AWS CodeBuild）**の中で実行されます。`buildspec.yml` というファイルに `python -m pytest`（Pythonの場合）などのテストコマンドを書き込み、テストが失敗したらデプロイを中止するように設定します。
* **環境変数:** `sam local invoke` を使う際、`--env-vars env.json` オプションでローカル用の設定（デバッグモードのON/OFFなど）を渡せることも覚えておきましょう。

---

### 講師からのアドバイス

「ユニットテスト」と聞くと難しく感じるかもしれませんが、要は**「本番環境に持っていく前に、手元で小さく確認して安心を得る作業」**です。

試験では、**「開発の初期段階（左側）でテストを行う（シフトレフト）」**という考え方が非常に重視されます。AWS SAMはそのための最強のツールです。まずは `sam local invoke` というコマンド名だけでもしっかり暗記しておきましょう！

# 参考リンク
[Best practices for testing serverless applications](https://docs.aws.amazon.com/prescriptive-guidance/latest/serverless-application-testing/best-practices.html)
[Automate local integration tests with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-using-automated-tests.html)
[Test your serverless application with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-test-and-debug.html)
[Unit & Integration Testing in Nodejs for AWS SAM(Serverless Application Model) using Jest](https://medium.com/@fibonalabsdigital/unit-integration-testing-in-nodejs-for-aws-sam-serverless-application-model-using-jest-b88b3df241f0)
[Getting Started with Leveraging Test Driven Development for AWS SAM](https://www.antstack.com/blog/getting-started-with-leveraging-test-driven-development-for-aws-sam/)

