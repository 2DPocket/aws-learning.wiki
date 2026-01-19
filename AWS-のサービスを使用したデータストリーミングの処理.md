# 解説その１
### AWS Certified Developer - Associate (DVA-C02) 試験対策: Handle streaming data using AWS servicesの解説（2026年最新版）

AWSのexam guideは2025年末にリビジョンされ、DVA-C02のドメイン1（Development with AWS Services）のSkill 1.1.10として「Handle streaming data using AWS services」が引き続き出題されています。 このガイドのバージョン1.3では、サービス短縮名リストが試験ヘルプに追加されましたが、Skill 1.1.10の内容自体に変更はありません。 試験のウェイトはドメイン1全体で約32%で、このスキルはストリーミングデータ（リアルタイムで連続するデータ）をAWSサービスで扱う能力をテストします。主にAmazon KinesisシリーズやMSK（Managed Streaming for Kafka）を使い、データ収集/処理/出力のコードを実装。Skill 1.1.8（メッセージング）やSkill 1.1.4（非同期パターン）と連携して問われます。ガイドに詳細説明はないので、AWS KinesisドキュメントやWell-Architected FrameworkのPerformance Efficiency Pillarを基に、初心者向けにかみ砕いて進めます。 例・ユースケース・応用を加え、試験の重要ポイントも織り交ぜましょう！

#### 1. 基本概念: Handle streaming data using AWS servicesとは？
ストリーミングデータとは、IoTセンサーやログ、クリックストリームなど、リアルタイムで連続的に発生するデータのこと。Handle（扱う）とは、収集（ingest）、処理（process）、出力（output）の流れをAWSサービスで実現するスキルです。イメージで言うと、川の水（データ）をダム（サービス）で管理して発電（分析）するようなもの。試験では、Kinesisなどのサービスを選び、SDKでコードを書いてデータを扱う能力を問われます。

- **主なAWSサービス**:  
  - **Amazon Kinesis Data Streams**: 高スループットでデータを収集/処理。シャード（分割）でスケール。  
  - **Amazon Kinesis Data Firehose**: データ収集後、S3/Redshiftなどに変換/出力。バッファリングで簡単。  
  - **Amazon Kinesis Data Analytics**: SQL/Flinkでリアルタイム分析。  
  - **Amazon Kinesis Video Streams**: ビデオストリーミング。  
  - **Amazon MSK (Managed Streaming for Apache Kafka)**: Kafka互換で大規模ストリーミング。  
  - **その他**: EventBridge (イベントストリーミング)、SQS/SNS (キュー/通知として補助)。  
  - 試験ポイント: コードでPutRecord (データ投入) やGetRecords (データ取得) を実装。2026年現在、Kinesisのサーバーレス容量モードが標準で自動スケーリング強化。

- **Handleのステップ**: 収集（producerコード）、処理（consumerコード）、出力（分析/保存）。SDK（boto3など）で操作。

**まとめ表（試験で覚えやすいように）**:

| サービス                  | 役割のポイント                           | コード例 (Python boto3)                |
|---------------------------|------------------------------------------|----------------------------------------|
| **Kinesis Data Streams** | 収集/処理（シャード管理）                | put_record(StreamName=..., Data=...)    |
| **Kinesis Data Firehose** | 収集/変換/出力（バッファ）               | put_record(DeliveryStreamName=..., Record=...) |
| **Kinesis Data Analytics** | リアルタイム分析（SQL/Flink）            | create_application(Name=..., RuntimeEnvironment=...) |
| **MSK**                  | Kafkaベース大規模ストリーミング          | KafkaProducerでproduce                 |
| **ベストプラクティス**   | スケーリング/エラーハンドリング/暗号化 | ShardIteratorで消費                   |

この表で、Skill 1.1.10の全体像を押さえましょう。試験では「Kinesisでストリーミングデータを扱うコードは？」と聞かれ、PutRecordメソッドを答える。

#### 2. わかりやすい例え話（初心者向けイメージング）
日常の例で感覚をつかみましょう。試験では、こうしたアナロジーで説明する力が役立ちます。

- **Kinesis Data Streamsの例: 高速道路**  
  車（データ）が連続で流れる。シャード（車線）で分けて処理。  
  - AWSリンク: Producerコードで車を投入（put_records）。

- **Kinesis Data Firehoseの例: 排水管**  
  水（データ）を集めて変換し、下水（S3）に流す。  
  - AWSリンク: put_recordで水を流す。

- **MSKの例: 郵便局の仕分け**  
  手紙（メッセージ）をKafkaトピックで分類/配信。  
  - AWSリンク: Kafkaクライアントでproduce/consume。

これで「ストリーミングは川の流れ、サービスはダム」と覚えやすいはず！

#### 3. ユースケース（実際の使い方例）
実務的なシナリオで学びましょう。試験では、ユースケースベースの問題（例: 「このストリーミングデータを扱うサービスは？」）が多いです。

- **Kinesis Data Streamsのユースケース: リアルタイムログ監視**  
  アプリログをStreamsに投入、Lambdaで消費して異常検知。コード: boto3でclient.put_record(StreamName=..., Data=json.dumps(log))。  
  - なぜ？ 高スループットでスケール。

- **Kinesis Data Firehoseのユースケース: IoTデータ収集**  
  センサーデータをFirehoseに送り、変換後S3保存。コード: put_record_batchでバッチ投入。  
  - なぜ？ 簡単出力/変換。

- **MSKのユースケース: 大規模イベント処理**  
  Kafkaトピックでクリックストリームを扱い、消費者で分析。コード: KafkaProducer.send(topic=..., value=data)。  
  - なぜ？ Kafkaエコシステム互換。

重要ポイント: 2026年現在、Kinesisの更新でFan-Out強化（複数消費者）。ビデオストリーミングでHLSサポート追加。

#### 4. 応用: AWSでどう実装？（合格レベルの深掘り）
基本を応用し、ドメイン1の他のスキル（例: Skill 1.1.5の耐障害性）とつなげましょう。

- **Kinesis Data Streamsの応用**: シャード自動スケーリング、KCL（Kinesis Client Library）で消費者管理。コード: get_shard_iteratorで消費開始、get_recordsでループ。例: Lambdaトリガー – 冪等性確保。  
  - 試験例: 「ストリーミング収集コードは？」→ put_records + ShardCount。

- **Kinesis Data Firehoseの応用**: 変換Lambda統合、バッファサイズ調整。コード: put_record with TransformationEnabled。例: Elasticsearch出力 – 非同期処理。  
  - 試験例: 「変換付き出力コードは？」→ Firehose + Lambda。

- **MSKの応用**: Kafka Connectでコネクタ、Zookeeper不要のマネージド。コード: KafkaConsumer.poll()。例: CI/CDでストリーミングパイプライン – 耐障害性向上。2026年トレンド: Amazon Qでストリーミングコード生成。

**試験Tips（合格のための重要ポイント）**:
- ガイドのSkill 1.1.10はコード実践型なので、SDKメソッドを覚え（put_record/get_records）。ベストプラクティス: シャード計算（スループットベース）、エラーハンドリング（ProvisionedThroughputExceeded）。  
- 関連: Well-ArchitectedのPerformanceでストリーミング最適化。2026年更新で、Kinesisサーバーレスモードのコスト効率強化。  
- 勉強法: AWS Free Tierでハンズオン（boto3でKinesisコード）。Udemyの2026版コースやTutorials Dojoの練習問題で復習。  
- 注意: 認定有効期間3年。合格後、Data Analytics Specialtyでストリーミング深掘り。おさえるべき追加内容: Kinesis Videoでメディア処理、MSK Serverlessで簡単運用。

# 解説その２
AWS Certified Developer - Associate (DVA-C02) において、**ストリーミングデータ（Streaming Data）**は非常に配点が高く、かつ「実務でも必須」の知識です。

---

## 1. 「ストリーミング」とは何か？（入門編）

まずはイメージから入りましょう。

* **バッチ処理（Batch）:** 溜まった「洗濯物」を週末にまとめて洗うこと。
* **ストリーミング処理（Streaming）:** 絶え間なく流れてくる「川の水」を、流れている間にリアルタイムで分析したり処理したりすること。

AWSの世界では、**「絶え間なく、リアルタイムに発生する大量のデータ」**を扱うことを指します。

---

## 2. 覚えておくべき3つの主要サービス

試験で「ストリーミング」と出たら、まずはこの3つを思い浮かべてください。

### ① Amazon Kinesis Data Streams (KDS)

* **役割:** データを「一時的に貯める」バッファ（クッション）のような役割。
* **特徴:** 非常に高速で、自分で「シャード（Shard）」という単位で通り道を設計します。
* **ユースケース:** 株価のリアルタイム変動、ゲームのログ、サーバーのリアルタイム監視。

### ② Amazon Kinesis Data Firehose

* **役割:** データを「どこかに流し込む（捨てる）」ためのホース。
* **特徴:** ほぼ設定いらず（マネージド）。S3やRedshift、OpenSearchへ自動で転送します。
* **ユースケース:** 「とりあえず後で分析するためにS3にログを保存しておきたい」とき。

### ③ DynamoDB Streams

* **役割:** データベースの「変更履歴」を流す。
* **特徴:** 「データが追加・更新された」という情報をトリガーに、Lambdaなどを動かせます。

---

## 3. 【試験に出る！】Kinesis Data Streams の仕組み

試験で最も問われるのがここです。図解イメージを持ちましょう。

### 重要なキーワード

1. **シャード (Shard):** データの通り道の単位。1シャードあたりの性能（1MB/秒の書き込みなど）が決まっています。
2. **プロデューサー (Producer):** データを送る側（EC2上のアプリ、SDKなど）。
3. **コンシューマー (Consumer):** データを受け取って処理する側（Lambda、KCLを使用したアプリなど）。
4. **パーティションキー (Partition Key):** データをどのシャードに入れるかを決める「仕分け札」。これの使い方が悪いと、特定のシャードにデータが集中してエラー（**ProvisionedThroughputExceededException**）が起きます。

---

## 4. 試験対策：エンジニアとして押さえるべき重要ポイント

### ① Lambda との組み合わせ（最重要！）

Lambdaを使ってKinesisのデータを処理する場合、**「バッチサイズ（Batch Size）」**が重要です。

* 「1件ずつ処理」ではなく「100件まとめて処理」するように設定することで、効率を上げられます。

### ② エラーハンドリングとリトライ

ストリーミングデータは次から次へと来るので、1つのデータでエラーが起きて止まってしまうと、後続のデータが詰まってしまいます。

* **対策:** 失敗したデータを「デッドレターキュー (DLQ)」に逃がしたり、リトライ回数を制限したりする設計が必要です。

### ③ 保持期間 (Retention Period)

* KDSに貯めておける時間はデフォルトで **24時間** です。最大 **365日** まで延長可能ですが、試験では「いつまでデータが残っているか」が問われることがあります。

---

## 5. ユースケースと応用

### 例：ログ分析システムの構築

「何万台ものサーバーから出るログを、リアルタイムに検索できるようにしたい」

1. **プロデューサー:** 各サーバーが Kinesis SDK を使って **Kinesis Data Streams** にログを送る。
2. **コンシューマー:** **AWS Lambda** がストリームを読み取り、データを整形。
3. **保存:** 整形したデータを **Amazon OpenSearch Service** に書き込み、可視化する。

### 応用：リシャーディング（Resharding）

データ量が予想より増えてしまった場合、シャードを増やして（Split）、通り道を広げることができます。逆に減った場合は減らす（Merge）ことも可能です。これを「リシャーディング」と呼びます。

---

## 講師からの重要アドバイス

> **重要：**
> 試験では、**「Kinesis Data Streams」と「Kinesis Data Firehose」の使い分け**がよく問われます。
> * 「リアルタイムで **処理・分析** が必要（ミリ秒単位）」なら **Streams**。
> * 「コードを書かずに **簡単にどこかへ保存** したい（分単位）」なら **Firehose**。
> この違いを明確にしておきましょう。
> 
> 



