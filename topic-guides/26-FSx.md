# セクション26: FSx ファミリー

## 核心イメージ

EFS はもうご存じですね。Linux 向けの、汎用的で伸縮自在な共有ファイルシステムです。しかし、ワークロードの中には「汎用」では困るものがあります。*特定の*ファイルシステム技術の上で生まれ育ち、それ以外では動こうとしないのです。.NET アプリは Windows のファイル共有を期待します。スーパーコンピューティングのクラスターは Lustre を期待します。NetApp のハードウェアに10年を費やしてきた会社は NetApp を期待します。

FSx はこれに対する AWS の答えです。**有名なサードパーティ製ファイルシステムのフルマネージド版**なのです。フードコートを思い浮かべてください。EFS は毎日通える社員食堂 — 普通の Linux 料理を食べる人なら誰でも満足できます。FSx はその隣に並ぶ専門店街です。Windows 専門の店、ハイパフォーマンスコンピューティング専門の店、NetApp ファン専門の店、ZFS ファン専門の店。店を選ぶ基準は味の好みではありません。**試験問題が技術の名前を挙げてくる**ので、その名前に合わせて選ぶのです。

**重要用語の整理:** SMB = Server Message Block(Windows のファイル共有プロトコル)。NFS = Network File System(Linux 側のプロトコル)。HPC = High-Performance Computing(ハイパフォーマンスコンピューティング)。NTFS = Windows のファイルシステム形式。

## 4つの専門店

| FSx の種類 | トリガーワード | 正体 |
|---|---|---|
| **FSx for Windows File Server** | Windows、SMB、NTFS、Active Directory、.NET、「ユーザーのホームディレクトリ」 | マネージド Windows ファイル共有 |
| **FSx for Lustre** | HPC、ML トレーニング、動画レンダリング、金融シミュレーション、「S3 のデータを高速処理」 | 並列ファイルシステム、数百 GB/s のスループット |
| **FSx for NetApp ONTAP** | NetApp、SnapMirror、マルチプロトコル | マネージド NetApp。NFS + SMB + iSCSI を同時に話せる |
| **FSx for OpenZFS** | ZFS、「Linux NFS ファイルサーバーの移行」 | スナップショット/クローン付きのマネージド ZFS |

### FSx for Windows File Server
- ネイティブの **SMB プロトコルと NTFS** に対応し、**Active Directory** と統合できます(AWS Managed AD でもオンプレミスの AD でも)。
- 高可用性のための **Multi-AZ** デプロイをサポートします。
- ⚠️ 罠: **EFS は Linux 専用 — Windows/SMB クライアントには使えません。**「Windows」という単語を見た瞬間に EFS は選択肢から消えます。

### FSx for Lustre
- 「Lustre」= Linux + cluster。**超並列アクセス**のために作られています。機械学習トレーニング、動画レンダリングファーム、ゲノミクス、金融モデリングなど。**数百 GB/s** と数百万 IOPS までスケールします。
- **唯一無二の超能力: ネイティブの S3 統合。** Lustre を S3 バケットに向けると、オブジェクトがファイルとして見えます。処理結果を S3 に書き戻すこともできます。「*S3 にある*データを高性能ファイルシステムで処理する」→ 毎回 Lustre です。
- 2種類のデプロイタイプ:

| タイプ | 用途 | 耐久性 |
|---|---|---|
| **Scratch** | 短期間の一時的な処理 | レプリケーションなし — 安いが、ハードウェア障害でデータ消失 |
| **Persistent** | 長期保存 | AZ 内でレプリケーション |

### FSx for NetApp ONTAP
- オンプレミスの **NetApp** アプライアンスの移行先です。**SnapMirror** レプリケーションをサポートしているので、オンプレの NetApp をそのまま AWS にミラーリングできます。
- **マルチプロトコル**: 1つのファイルシステムから NFS、SMB、*さらに* iSCSI まで対応 — Linux と Windows のクライアントに同時にサービスできる唯一の FSx です。

### FSx for OpenZFS
- **ZFS ベース**または汎用の NFS Linux ファイルサーバーの移行向けです。ZFS ならではの機能も揃っています: 即時の**スナップショットとクローン**、低レイテンシー性能。

**判定アルゴリズム:** 問題文から技術名を探します。Windows/SMB/AD → FSx for Windows。HPC または「S3 をファイルシステムとして」→ Lustre。NetApp → ONTAP。ZFS → OpenZFS。技術名がなく、単に「Linux の EC2 インスタンス向け共有ストレージ」→ 普通の EFS です。

## 問題パターン

> *「Windows アプリケーションが Active Directory 認証付きの共有ストレージを必要としている」* → **FSx for Windows File Server**(SMB + AD = Windows 用 FSx。EFS は Windows に対応できない)

> *「ML トレーニングジョブが S3 に保存されたデータセットへの高スループットアクセスを必要としている」* → **FSx for Lustre**(S3 を HPC 速度のファイルシステムとしてマウントできるのは Lustre だけ)

> *「オンプレミスの NetApp ストレージを最小限の変更で AWS に移行したい」* → **FSx for NetApp ONTAP**(「NetApp」という単語がそのまま答え)

> *「バッチ処理ジョブ用の、短期間かつコスト最適化された高性能ストレージ」* → **FSx for Lustre Scratch**(一時的 + 安い + レプリケーションなし = Scratch)

> *「Linux(NFS)と Windows(SMB)の両方のクライアントからアクセスされるファイル共有」* → **FSx for NetApp ONTAP**(唯一のマルチプロトコル対応)

> *「.NET アプリケーションがユーザーのホームディレクトリを保存し、AZ 障害に耐える必要がある」* → **FSx for Windows の Multi-AZ**(Windows ワークロード + 高可用性 = Multi-AZ の Windows FSx)

> *「Linux クライアントに NFS を提供しているオンプレの ZFS ファイルサーバーを置き換えたい」* → **FSx for OpenZFS**(ZFS と名指しされたら → OpenZFS)

## 早見表

| キーワード | 答え |
|---|---|
| Windows / SMB / NTFS / AD / .NET | FSx for Windows File Server |
| HPC / ML トレーニング / レンダリング / GB/s | FSx for Lustre |
| S3 のデータをファイルとして処理 | FSx for Lustre(S3 統合) |
| 一時的 + 最安の Lustre | Scratch デプロイ |
| 長期保存用の Lustre | Persistent デプロイ |
| NetApp / SnapMirror | FSx for NetApp ONTAP |
| NFS + SMB + iSCSI を同時に | FSx for NetApp ONTAP |
| ZFS | FSx for OpenZFS |
| 普通の Linux 共有ストレージ | EFS(FSx ではない) |

FSx は専門店ならではの速さでファイルを動かします — しかし、データが大きすぎて回線ではそもそも運べないときは、トラックに載せるしかありません。それこそが次の Snow Family の出番です。
