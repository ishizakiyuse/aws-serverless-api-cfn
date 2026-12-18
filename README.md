<img width="1737" height="735" alt="FireShot Capture 669 - 項目 - Amazon DynamoDB Management Console - DynamoDB - New Project_ -  562984408789-qirshxud ap-northeast-1 console aws amazon com" src="https://github.com/user-attachments/assets/9832c722-c708-4035-8ab3-5cdc8283d26c" /># AWS 完全サーバーレス Web API 基盤構築（API Gateway / AWS Lambda / DynamoDB）

## 1. プロジェクト概要
常時稼働サーバー（EC2等）のアイドルタイムによる無駄なコストやOS管理負荷をゼロにするため、リクエスト駆動で処理を実行する完全サーバーレス構成のWeb API基盤を CloudFormation（YAML）で一気通貫でコード化（IaC）しました。

---

## 2. システム構成図

```mermaid
flowchart LR
    User([クライアント / ブラウザ]) -->|HTTPS GET /| APIGW[Amazon API Gateway<br>HTTP API]
    APIGW -->|イベントトリガー| Lambda[AWS Lambda<br>Python 3.12]
    Lambda -->|PutItem / Scan<br>最小権限IAMロール| DDB[(Amazon DynamoDB<br>NoSQLテーブル)]
```

---

## 3. 使用技術・AWSサービス一覧

| カテゴリ | サービス / 技術 | 用途・設計意図 |
| :--- | :--- | :--- |
| **API公開・ルーティング** | Amazon API Gateway (HTTP API) | HTTPSによるセキュアなエンドポイント公開およびLambdaプロキシ統合 |
| **コンピューティング** | AWS Lambda (Python 3.12 / boto3) | サーバー管理不要のイベント駆動処理（UUID生成・タイムスタンプ記録・DB操作） |
| **データベース** | Amazon DynamoDB | オンデマンド課金モード（PAY_PER_REQUEST）を採用したフルマネージドNoSQLデータベース |
| **セキュリティ・権限** | IAM Role (最小権限ポリシー) | 対象DynamoDBテーブルの `PutItem` と `Scan` のみを許可する厳格なアクセス制御 |
| **IaC（自動化）** | AWS CloudFormation (YAML) | API Gateway・Lambda関数コード・DynamoDB・IAMロールの全自動デプロイと一括削除 |

---

## 4. 工夫したポイント（実務視点の設計意図）

1. **最小権限の原則（Least Privilege）に基づくIAM設計**
   * Lambda関数に付与するIAMロールにおいて、AWS管理ポリシーの広範な権限（`AmazonDynamoDBFullAccess` など）は使用せず、特定のDynamoDBテーブルARNに対して `dynamodb:PutItem` と `dynamodb:Scan` の2アクションのみを許可するインラインポリシーを定義しました。
2. **完全従量課金によるコスト最適化アーキテクチャ**
   * API Gateway・Lambda・DynamoDB（オンデマンドモード）を組み合わせることで、アクセスがない時間帯のランニングコストを完全にゼロに抑えつつ、急激なトラフィック増加にも自動でスケールできるクラウドネイティブ設計としました。
3. **インフラとアプリケーションコードの一元管理（IaC化）**
   * CloudFormationの `ZipFile` 機能を活用し、インフラリソースの定義とPythonによるAPI処理コードを単一のYAMLテンプレート内に統合しました。これにより、環境構築からアプリケーションデプロイまでをワンクリックで再現可能です。

---

## 5. 動作確認エビデンス
<img width="1737" height="735" alt="FireShot Capture 667 -  -  cvgaixt4h3 execute-api ap-northeast-1 amazonaws com" src="https://github.com/user-attachments/assets/abd6dad0-bfa3-4160-aba1-de783ee3ed04" />
<img width="1737" height="735" alt="FireShot Capture 668 -  -  cvgaixt4h3 execute-api ap-northeast-1 amazonaws com" src="https://github.com/user-attachments/assets/f38a7cb7-51db-42c7-bc9f-b3a6e86ecf62" />
<img width="1737" height="735" alt="FireShot Capture 669 - 項目 - Amazon DynamoDB Management Console - DynamoDB - New Project_ -  562984408789-qirshxud ap-northeast-1 console aws amazon com" src="https://github.com/user-attachments/assets/0604e36f-e780-4a2e-8901-9e52ff44245b" />
