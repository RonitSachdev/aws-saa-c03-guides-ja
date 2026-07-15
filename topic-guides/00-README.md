# SAA-C03 トピックガイド — 学習インデックス

AWS Solutions Architect Associate(SAA-C03)試験のための、それぞれ独立して読める37本のトピックガイドです。各ファイルは同じ構成に従っています:

1. **核心イメージ** — 実世界のたとえ話を使って、サービスをゼロから解説
2. **コアコンセプト** — 試験で問われる事実、数値、表、そして明示的な「⚠️ 罠」の注意書き
3. **問題パターン** — リアルな試験シナリオと答え、そして正解を導く合図キーワード
4. **早見表** — 高速復習用の「キーワード → 答え」の表

## おすすめの読む順番(出題比重でグループ化)

### 🏗️ コアインフラ(最重量級の出題 — ここから着手)
| # | ガイド | 担当する出題テーマ |
|---|---|---|
| 06 | [VPC](06-VPC.md) | サブネット、NAT、SG と NACL の違い、エンドポイント、ピアリング/TGW/PrivateLink |
| 02 | [S3](02-S3.md) | ストレージクラス、暗号化、Object Lock |
| 03 | [EC2](03-EC2.md) | インスタンスファミリー、料金オプション、プレイスメントグループ |
| 04 | [EBS、EFS とインスタンスストア](04-EBS-EFS-InstanceStore.md) | ボリュームタイプ、共有ストレージ、揮発性(ephemeral) |
| 05 | [ELB と Auto Scaling](05-ELB-AutoScaling.md) | ALB/NLB/GLB、スケーリングポリシー |
| 01 | [IAM](01-IAM.md) | ロール、ポリシー、SCP、STS |

### 🗄️ データベース
| # | ガイド | |
|---|---|---|
| 09 | [RDS と Aurora](09-RDS-Aurora.md) | Multi-AZ とリードレプリカの違い(DB 問題の No.1) |
| 10 | [DynamoDB](10-DynamoDB.md) | DAX、Global Tables、Streams、GSI/LSI |
| 11 | [ElastiCache](11-ElastiCache.md) | Redis と Memcached の違い、キャッシュ戦略 |
| 12 | [その他のデータベース](12-Other-Databases.md) | キーワード動物園:Redshift、Athena、Neptune、QLDB… |

### ⚡ サーバーレスとアプリケーション統合
| # | ガイド | |
|---|---|---|
| 13 | [Lambda](13-Lambda.md) | 15分制限、同時実行数、VPC アクセス |
| 14 | [ECS、EKS と Fargate](14-ECS-EKS-Fargate.md) | コンテナ、2つのロール |
| 15 | [Elastic Beanstalk](15-Elastic-Beanstalk.md) | デプロイポリシー |
| 16 | [API Gateway](16-API-Gateway.md) | 認証の3本柱、29秒タイムアウト、スロットリング |
| 17 | [SQS、SNS と Kinesis](17-SQS-SNS-Kinesis.md) | 疎結合化 — 単一テーマとして最大の出題源 |
| 18 | [EventBridge と Step Functions](18-EventBridge-StepFunctions.md) | イベント、ワークフロー |

### 🌍 ネットワーキングとエッジ
| # | ガイド | |
|---|---|---|
| 07 | [Route 53](07-Route53.md) | ルーティングポリシー、Alias と CNAME の違い |
| 08 | [CloudFront と Global Accelerator](08-CloudFront-GlobalAccelerator.md) | CDN とバックボーンの違い |
| 32 | [Direct Connect と VPN](32-DirectConnect-VPN.md) | ハイブリッド接続 |
| 33 | [Transit Gateway](33-Transit-Gateway.md) | ハブ&スポーク |

### 🔐 セキュリティとアイデンティティ
| # | ガイド | |
|---|---|---|
| 20 | [KMS と CloudHSM](20-KMS-CloudHSM.md) | 暗号化キー |
| 21 | [Secrets Manager と Parameter Store](21-SecretsManager-ParameterStore.md) | ローテーション |
| 22 | [WAF、Shield とセキュリティサービス](22-WAF-Shield-SecurityServices.md) | + GuardDuty/Macie/Inspector の動物園 |
| 23 | [Cognito](23-Cognito.md) | User Pools と Identity Pools の違い |
| 24 | [Directory Services](24-Directory-Services.md) | Managed AD / Connector / Simple |

### 📊 モニタリング、管理とガバナンス
| # | ガイド | |
|---|---|---|
| 19 | [CloudWatch、CloudTrail と Config](19-CloudWatch-CloudTrail-Config.md) | 誰が何を監視するか |
| 28 | [CloudFormation](28-CloudFormation.md) | IaC |
| 29 | [Organizations と Control Tower](29-Organizations-ControlTower.md) | SCP、マルチアカウント |
| 30 | [Service Catalog と Trusted Advisor](30-ServiceCatalog-TrustedAdvisor.md) | ガバナンスツール |
| 31 | [コスト管理](31-Cost-Management.md) | Explorer/Budgets/CUR |

### 📦 ハイブリッドストレージと移行
| # | ガイド | |
|---|---|---|
| 25 | [Storage Gateway、DataSync と Transfer Family](25-StorageGateway-DataSync-TransferFamily.md) | ハイブリッドの架け橋 |
| 26 | [FSx ファミリー](26-FSx.md) | Windows/Lustre/ONTAP/OpenZFS |
| 27 | [Snow ファミリー](27-Snow-Family.md) | オフライン転送 |

### 🎯 最終復習(最後に読む。そして試験当日の朝にも)
| # | ガイド | |
|---|---|---|
| 34 | [Well-Architected フレームワーク](34-Well-Architected.md) | 問題の枠組みとしての6本の柱 |
| 35 | [災害復旧(DR)](35-Disaster-Recovery.md) | RPO/RTO、4つの戦略 |
| 37 | [隙間埋めサービス](37-GapFill-Services.md) | MQ、ACM、Textract、SSM… 1問級のサービスたち |
| 36 | [試験の罠と重要パターン](36-Exam-Traps-KeyPatterns.md) | ⭐ 王道の罠リスト + 試験テクニック |

## このガイドの使い方
1. **1周目:** 上のおすすめ順に読み進めましょう — たとえ話が理解の重労働を引き受けてくれます。
2. **2周目:** 早見表の右列を隠して、キーワードだけを見て自分にクイズを出しましょう。
3. **模擬試験の後:** 間違えた問題ごとに、そのトピックの「問題パターン」セクションに戻りましょう — 解説を読めば、どの合図キーワードを見落としたかが分かります。
4. **試験当日の朝:** ガイド36(罠)と各ガイドの早見表だけをざっと流し読み。試験当日に新しいことは学ばないこと。
