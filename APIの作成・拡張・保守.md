API の作成、拡張、保守 (レスポンス/リクエストの変換、検証ルールの適用、ステータスコードのオーバーライドなど) 

# 解説その１

### AWS Certified Developer - Associate (DVA-C02) 試験対策: Create, extend, and maintain APIsの解説（2026年最新版）

AWSのexam guideは2025年末にリビジョンされ、DVA-C02のドメイン1（Development with AWS Services）のSkill 1.1.6として「Create, extend, and maintain APIs (for example, response/request transformations, enforcing validation rules, overriding status codes)」が引き続き出題されています。 このガイドのバージョン1.3では、サービス短縮名リストが試験ヘルプに追加されましたが、Skill 1.1.6の内容自体に変更はありません。 試験のウェイトはドメイン1全体で約32%で、このスキルはAPIの作成・拡張・メンテナンスをテストし、Amazon API GatewayやLambdaとの連携が鍵。イベント駆動（Skill 1.1.1）や同期/非同期（Skill 1.1.4）と関連して問われます。 ガイドに詳細説明はないので、AWS Well-Architected FrameworkのOperational Excellence PillarやAPI Gatewayドキュメントを基に、初心者向けにかみ砕いて進めます。 例・ユースケース・応用を加え、試験の重要ポイントも織り交ぜましょう！

#### 1. 基本概念: Create, extend, and maintain APIsとは？
API（Application Programming Interface）とは、アプリ同士がつながる「ドア」のようなもの。このスキルは、APIを作成（create）、拡張（extend: 機能追加）、メンテナンス（maintain: 保守・更新）する能力を指します。例として挙げられたものは、バックエンドとのやり取りをカスタマイズするテクニックです。AWSでは、Amazon API Gatewayが主役で、REST/HTTP/GraphQL APIを簡単に作れます。試験では、これを基にセキュアでスケーラブルなAPI設計を問われます。

- **Create (作成)**: APIをゼロから構築。リソース（パス）、メソッド（GET/POSTなど）、統合（LambdaやEC2とのつなぎ）を設定。  
  - 試験ポイント: OpenAPI定義でインポート可能。2026年現在、API GatewayのHTTP/2サポートが標準で高速化。

- **Extend (拡張)**: 既存APIに機能を追加。例えば、request/response transformations（リクエスト/レスポンスの変換）でデータを整形。  
  - 試験ポイント: Mapping Templates（Velocity Template Language: VTL）でJSON変換。enforcing validation rules（検証ルール適用）で入力チェック（例: JSON Schema）。
  - [API Gateway マニュアル Data transformations for REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/rest-api-data-transformations.html)
  - [[Data transformations for REST APIs in API Gateway]]
- **Maintain (メンテナンス)**: APIを保守・更新。例えば、overriding status codes（ステータスコードの上書き）でエラーをカスタム対応。バージョニングやキャッシュで安定運用。  
  - 試験ポイント: Gateway Responsesでエラーハンドリング。ステージ（dev/prod）で環境分離。

**まとめ表（試験で覚えやすいように）**:

| 項目          | 説明のポイント                           | AWSサービス例                          | 試験関連スキル                         |
|---------------|------------------------------------------|----------------------------------------|----------------------------------------|
| **Create**   | APIの基盤構築                           | API GatewayでREST API作成              | Skill 1.1.1（パターン）と連携          |
| **Extend**   | 機能追加（変換/検証）                   | Mapping Templatesでrequest/response変換 | Skill 1.1.4（同期/非同期）と連携       |
| **Maintain** | 保守/更新（ステータスオーバーライド）   | Gateway Responsesでエラーカスタム      | Skill 1.1.5（耐障害性）と連携          |

この表で、Skill 1.1.6の全体像を押さえましょう。試験では「APIを拡張して検証ルールを適用するには？」と聞かれ、API Gatewayの機能を答える。

#### 2. わかりやすい例え話（初心者向けイメージング）
日常の例で感覚をつかみましょう。試験では、こうしたアナロジーで説明する力が役立ちます。

- **Createの例: レストランのメニュー作成**  
  メニュー（API）を作り、料理（バックエンド）とつなぐ。  
  - AWSリンク: API Gatewayでパス（/menu）を作成、Lambdaで注文処理。

- **Extendの例: 注文のチェック**  
  注文（request）を変換（例: 単位変換）し、検証（アレルギーチェック）。  
  - AWSリンク: Validation rulesで入力必須チェック、TransformationsでJSON整形。

- **Maintainの例: エラー時の対応**  
  品切れ（エラー）でステータスを上書き（「代替品おすすめ」）。  
  - AWSリンク: Overriding status codesで500エラーを200に変更。

これで「APIはドア、拡張はカスタム、メンテは修理」と覚えやすいはず！

#### 3. ユースケース（実際の使い方例）
実務的なシナリオで学びましょう。試験では、ユースケースベースの問題（例: 「このAPIをメンテナンスするには？」）が多いです。

- **Createのユースケース: シンプルなREST API構築**  
  eコマースの商品検索API。API Gatewayでパス（/products）を作成、Lambda統合。  
  - なぜ？ スケールしやすく、サーバーレス。

- **Extendのユースケース: リクエスト変換と検証**  
  ユーザー登録APIで、入力JSONを変換（例: 日付フォーマット変更）、検証（メール必須）。  
  - なぜ？ バックエンド保護。API GatewayのRequest Validatorでルール適用。

- **Maintainのユースケース: エラー対応**  
  認証失敗でステータスを上書き（401→403）、レスポンスをカスタムメッセージに。  
  - なぜ？ ユーザー体験向上。Gateway Responsesでメンテナンス。

重要ポイント: 2026年現在、API Gatewayの更新で、GraphQLサポートが強化（AWS AppSync連携）。CORSやBinary Media Typesもメンテナンスの鍵。

#### 4. 応用: AWSでどう実装？（合格レベルの深掘り）
基本を応用し、ドメイン1の他のスキル（例: Skill 1.1.5の耐障害性）とつなげましょう。

- **Createの応用**: OpenAPIファイルでインポート、ステージ（dev/test/prod）作成。例: CloudFormationでIaC（Infrastructure as Code）自動化 – 耐障害性向上。  
  - 試験例: 「APIを作成して拡張するには？」→ API Gateway + Mapping Templates。

- **Extendの応用**: VTLでrequest transformations（ヘッダー追加）、JSON Schemaでvalidation rules。例: Lambda Authorizer統合でセキュリティ拡張。冪等性確保でリトライ対応。  
  - 試験例: 「レスポンスを変換するには？」→ Integration Response設定。

- **Maintainの応用**: Overriding status codesでエラーハンドリング、Cachingでパフォーマンス維持。例: AWS WAF統合でセキュリティメンテ、X-Rayでトレース。2026年トレンド: Amazon QでAPIコード生成。

**試験Tips（合格のための重要ポイント）**:
- ガイドのSkill 1.1.6は実践型なので、違いを「Create: 構築、Extend: 機能追加、Maintain: 保守」と説明練習。
- 関連: Well-ArchitectedのPerformance EfficiencyでAPI最適化。2026年更新で、API Gatewayのresponse streamingが拡張例として追加。
- 勉強法: AWS Free Tierでハンズオン（API Gateway + Lambda API作成）。Tutorials Dojoの2026版模擬試験で「変換/検証」問題を解く。
- 注意: 認定有効期間は3年。合格後、Solutions Architect AssociateでAPI設計を深掘り。おさえるべき追加内容: Binaryサポートで画像APIメンテ、CORSでクロスドメイン対応。

# 解説その２
AWS認定資格（DVA-C02：デベロッパーアソシエイト）の合格を目指す学生さん、素晴らしい集中力です！

今回のテーマである **Skill 1.1.6「APIの作成・拡張・保守」** は、Amazon API Gatewayを使いこなすための非常に実践的なスキルです。試験では、単にAPIを作るだけでなく、**「バックエンド（Lambdaなど）に渡す前に、どうやってデータを整えたり、エラーを制御したりするか」**という、API Gatewayの「多機能な玄関番」としての能力が問われます。

講師として、今回も身近な例えを使いながら、入門書のように噛み砕いて解説します。

---

### 1. API Gateway：高機能な「ホテルのコンシェルジュ」

API Gatewayは、ただリクエストを後ろに流すだけの土管ではありません。宿泊客（ユーザー）からの無理な要望を整理したり、言葉を翻訳したり、失礼なリクエストを門前払いしたりする「有能なコンシェルジュ」です。

このセクションで学ぶのは、そのコンシェルジュの「3つの特殊技能」です。

---

### 2. リクエストの検証（Enforcing validation rules）

**「変なリクエストは、バックエンド（Lambda）に届く前に追い返す」** 技能です。

* **イメージ：入国審査**
* パスポートがない人や、書類に不備がある人を審査官（API Gateway）がその場で追い返します。奥のオフィス（Lambda）まで行かせる必要はありません。


* **具体的な仕組み：**
* **JSON Schema** というルールブックを使って、「名前は必須」「年齢は数値で0以上」といったルールを定義します。


* **試験ポイント（メリット）：**
* **コスト削減：** Lambdaが起動する前にエラーを返せるため、計算コスト（お金）がかかりません。
* **コードの簡素化：** Lambdaの中でわざわざ「データが揃っているか」のチェックコードを書かなくて済みます。



---

### 3. リクエストとレスポンスの変換（Transformations）

**「相手に合わせた形式にデータを書き換える」** 技能です。

* **イメージ：同時通訳**
* お客さんが「日本語（古いデータ形式）」で話しかけてきても、奥のシェフ（Lambda）が「フランス語（JSON形式）」しか分からなければ、コンシェルジュがその場で翻訳します。


* **具体的な技術：マッピングテンプレート (VTL)**
* **Velocity Mapping Template (VTL)** という専用の言語を使って、データの形を自由自在に変えられます。


* **ユースケース：**
* スマホアプリからは「短いデータ」を送らせ、バックエンドには「詳細なデータ形式」に膨らませて渡す。
* 古いシステムのXML形式を、現代的なJSON形式に変換する。



---

### 4. ステータスコードの書き換え（Overriding status codes）

**「適切なエラー番号を返して、相手に正しく状況を伝える」** 技能です。

* **イメージ：丁寧な断り方**
* 奥のシェフが「材料がない（内部的なエラー）」と言ってきても、コンシェルジュはそのまま伝えず、お客さんには「申し訳ありません、本日は完売です（404 Not Found）」と分かりやすい番号に直して伝えます。


* **具体的な仕組み：**
* **統合レスポンス (Integration Response)：** Lambdaが返してきたエラーメッセージを、API Gatewayが読み取って「これは400番のエラーにしよう」とマッピング（紐付け）します。


* **試験ポイント：**
* 「Lambdaが200 OKを返していても、中身にエラーが含まれていたらAPI Gatewayで500エラーに変換する」といった設定が問われます。



---

### 5. 【応用】直接的な統合（AWS Service Integration）

試験で高得点を狙うためにおさえておくべき、少し高度な内容です。

実は、API Gatewayは **Lambdaを介さずに、直接他のAWSサービスと話す** ことができます。

* **例：** API Gatewayに届いたデータを、そのまま **Amazon SQS** に入れたり、**Amazon S3** に保存したりできます。
* **メリット：** Lambdaを1つ減らせるため、**「低レイテンシー（爆速）」かつ「低コスト」** になります。この場合、マッピングテンプレート（VTL）が変換の主役になります。

---

### 6. 試験合格のためにおさえるべき「重要キーワード」

1. **JSON Schema:** リクエスト検証のルールを書くためのフォーマット。
2. **VTL (Velocity Mapping Template):** データの形を変換するための言語。
3. **モデル (Models):** API Gatewayでデータの構造を定義するテンプレート。
4. **Gateway Responses:** 認証エラーなど、API Gateway自身が発生させるエラー（403 Unauthorizedなど）のカスタマイズ。

---

### 講師からの合格アドバイス

API Gatewayの問題を解くときは、**「その仕事、本当にLambdaでやる必要がある？」**と自分に問いかけてみてください。

* 「データの検証（Validation）」
* 「簡単なデータの変換（Transformation）」
* 「認証・認可」
* 「エラーコードの整理」

これらはすべて **API Gateway側で設定（設定ベースの解決）** するのがAWSのベストプラクティスです。試験でも「コードを書かずに、設定で解決する選択肢」が正解になることが非常に多いですよ。

次は、APIのセキュリティを守る **「APIキー、IAM認証、Cognitoオーソライザーの使い分け」** について解説しましょうか？それとも別のトピックに進みますか？