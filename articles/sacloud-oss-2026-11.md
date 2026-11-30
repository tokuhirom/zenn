---
title: "sacloud OSS 2026年11月 ─ Terraform が Networking Suite サブネット対応、skr が急進化"
emoji: "📚"
type: "tech"
topics: ["さくらのクラウド", "OSS", "terraform", "cli"]
publication_name: "sakura_internet"
published: false
---

sacloud の OSS 群、毎月あちこちで活発に開発が進んでいるのですが、各リポジトリの Releases を全部追いかけるのは結構大変です。

ということで、2026 年 11 月のリリースから主要なものをまとめてみました。

今月は `terraform-provider-sakura` が Networking Suite のサブネットに対応したほか、先月公開されたばかりの新 CLI `skr` が 8 本ものリリースで急速に機能を増やしています。2026 年 11 月 19 日に廃止された KMS キーの即時削除 API への対応も、`sacloud-sdk-go` と Terraform の両方に入っています。

## terraform-provider-sakura

Terraform のさくらのクラウドプロバイダーです。今月は [v3.15.0](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.15.0) から [v3.16.0](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.16.0) まで 4 本のリリースがありました。

### 主要な機能追加

- [v3.15.0](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.15.0) で KMS キーの削除方式に対応しました。KMS キーの即時削除 API は 2026 年 11 月 19 日に廃止 ([10 月のお知らせ](https://cloud.sakura.ad.jp/news/2026/10/29/abolition-kms-instant-delete-api/)) され、今後は削除予約 API に統一されます。これにあわせて `kms` リソースに `schedule_destruction_days` (削除までの猶予日数、デフォルト 7 日) を追加しています。Terraform で KMS キーを削除している方は v3.15.0 以降へのアップデートをお願いします。
- [v3.16.0](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.16.0) で、サーバーリソースの `network_interface` が Networking Suite のサブネットに対応しました。`upstream = "networking_suite_subnet"` として `subnet_srn` を指定します。モニタリングスイートの専有モードでも KMS を利用できるようになっています。

### 主要なバグ修正

- [v3.15.0](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.15.0): エンハンスドロードバランサの `origin_guard.token` が平文で state に残っていたのを、write-only な値として扱うように修正しました。`local_router` データソースのスキーマ不一致も直しています。
- [v3.15.1](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.15.1): プロファイルディレクトリのオーバーライド設定が service クライアントまで反映されるようになりました。
- [v3.15.2](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.15.2): シンプル通知の `tags` まわりの不具合を修正しました。
- [v3.16.0](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.16.0): `enhanced_lb_acme` の設定変更がモニタリングスイートの設定を壊してしまう問題を修正しました。

https://github.com/sacloud/terraform-provider-sakura/releases

## usacloud

CLI の usacloud は、パッチリリース 3 本でした。

### 主要なバグ修正

- [v1.22.10](https://github.com/sacloud/usacloud/releases/tag/v1.22.10): `--wait-until-shutdown` を指定したときに、シャットダウンの待ち合わせではなく起動待ちになってしまう不具合を修正しました。server / database / loadbalancer / mobilegateway / nfs / vpc_router に同じミスがあったため、まとめて直しています。REST メソッドのヘルプ表示も整えています。
- [v1.22.11](https://github.com/sacloud/usacloud/releases/tag/v1.22.11): Homebrew の cask 生成を新しい形式に修正しました。macOS の Homebrew ユーザーは cask が新しくなってもそのままアップデートできます。

https://github.com/sacloud/usacloud/releases

## その他の sacloud OSS

### sacloud-sdk-go

Go SDK の sacloud-sdk-go は、[v0.6.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.6.0) から [v0.8.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.8.0) まで 4 本のリリースがありました。

- [v0.6.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.6.0): KMS の即時削除 API 廃止対応です。KMS キーの削除に猶予期間が必須になりました。データベースのバックアップ設定 (Backupv2) まわりで曜日指定が正しく検証されない問題も直しています。
- [v0.7.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.7.0): クライアント CA 証明書のサポート、読み取り専用ファイルシステムでも認証トークンを再利用できる仕組みの改善、Networking Suite のインターフェース接続情報の追加など。
- [v0.7.1](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.7.1): シンプル通知の `Tags` フィールドが nil を許容するように修正しました。
- [v0.8.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.8.0): Security Control の OpenAPI 仕様 v1.0.0 を反映しました。オブジェクトストレージと SEG (Service Endpoint Gateway) の API 仕様の更新も入っています。

### skr

先月公開されたばかりの、さくらのクラウドを操作する新しい CLI です。今月は [v0.0.6](https://github.com/sacloud/skr/releases/tag/v0.0.6) から [v0.4.0](https://github.com/sacloud/skr/releases/tag/v0.4.0) まで 8 本のリリースがあり、開発がかなり進んでいます。

今月入った主なコマンドは次のとおりです。

- Security Control、プロキシ LB、KMS、シークレットマネージャ、SEG、ローカルルータ、モニタリングスイート、NFS、DNS のコマンド群
- ワークフローの API コマンド (21 操作)
- AppRun 専有型向けの高レベルコマンド (`init` / `deploy` / `diff` / `rollback` など)
- レスポンスの JSON 全体をそのまま出力する `--query-raw`

ゾーンが必須の操作で `--zone` を指定し忘れたときに案内メッセージを出す、といった配慮も入っています。まだ開発中なのでコマンドやオプションは今後変わる可能性がありますが、触ってみてフィードバックをもらえたらうれしいです。

https://github.com/sacloud/skr

### sakumock

sakumock は、さくらのクラウドの API をローカルで再現するモックサーバ群です (16 サービス、Beta)。CI やローカルでの動作確認に使えます。今月は [v0.14.0](https://github.com/sacloud/sakumock/releases/tag/v0.14.0) から [v0.15.1](https://github.com/sacloud/sakumock/releases/tag/v0.15.1) まで 3 本のリリースがありました。

- [v0.14.0](https://github.com/sacloud/sakumock/releases/tag/v0.14.0): `/_sakumock/health` エンドポイントとヘルスチェック機能を追加しました。Security Control API のモックも入っています。
- [v0.15.0](https://github.com/sacloud/sakumock/releases/tag/v0.15.0): 未実装の操作に 501 を返すようにしました。`--state-dir` での状態永続化、`--profile-dir` での SDK プロファイル書き出し、`--tls-auto` での HTTPS 化など、使い勝手が大きく向上しています。AppRun 専有型の予約環境変数にも対応しました。
- [v0.15.1](https://github.com/sacloud/sakumock/releases/tag/v0.15.1): `--data-plane-rate-limit` を追加しました。

### その他

- sacloud-sdk-dotnet: APIGateway、KMS、Shared パッケージのリリースがありました ([v0.2.0](https://github.com/sacloud/sacloud-sdk-dotnet/releases/tag/Sacloud.Sdk.APIGateway-v0.2.0) など)。
- packer-plugin-sakuracloud: 依存更新のみのリリースだったので詳細は割愛します。

---

ということで、2026 年 11 月のリリースまとめでした。

気になる変更があれば、各リポジトリの Releases や issue を見てみてください。バグ報告・機能要望・Pull Request はいつでも歓迎です。
