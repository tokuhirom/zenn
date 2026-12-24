---
title: "sacloud OSS 2026年12月 ─ Terraform v2メンテナンス終了、シンプルAIに対応"
emoji: "📚"
type: "tech"
topics: ["さくらのクラウド", "OSS", "terraform", "cli"]
publication_name: "sakura_internet"
published: true
---

sacloud の OSS 群、毎月あちこちで活発に開発が進んでいるのですが、各リポジトリの Releases を全部追いかけるのは結構大変です。

ということで、2026 年 12 月のリリースから主要なものをまとめてみました。年内最後の告知です。

今月は Terraform プロバイダーがシンプルAIに対応したほか、いよいよ 2026 年 12 月末で v2 のプロバイダー (`terraform-provider-sakuracloud`) のメンテナンスが終了します。また、2027 年 1 月からローカルルータの SecretKey の扱いが変わる予告も出ているので、API を使っている方はあわせて確認してみてください。

## terraform-provider-sakuracloud (v2) は 2026 年 12 月末でメンテナンス終了

まずお知らせから。さくらのクラウド向け Terraform プロバイダーの v2 (`sacloud/sakuracloud`) は、2026 年 12 月末をもってメンテナンスを終了します。2027 年 1 月以降は、新機能追加・不具合修正・既存リソースの改善対応は原則として行われません。

既存のバージョンが直ちに利用できなくなるわけではないのですが、今後のサービスの変更などの影響を受ける可能性があります。継続的かつ安定した運用のために、まだの方は v3 の [terraform-provider-sakura](https://github.com/sacloud/terraform-provider-sakura) への移行を検討してください。v3 ではプロバイダーの source が `sacloud/sakura` に変わっている点も、あわせて確認しておくといいかと思います。

移行のポイントは、[Terraform Provider v3 正式リリースと移行のポイント](https://knowledge.sakura.ad.jp/51008/) にまとまっています。なお、来月からこのシリーズで追いかけるのは v3 のみになります。

https://cloud.sakura.ad.jp/news/2026/06/23/terraform-provider-v2-end-of-maintenance/

## terraform-provider-sakura

Terraform のさくらのクラウドプロバイダー (v3) です。今月は [v3.16.1](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.16.1) と [v3.17.0](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.17.0) の 2 本のリリースがありました。

### 主要な機能追加

- [v3.17.0](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.17.0) で、シンプルAI に対応しました。`sakura_simple_ai_workspace` リソースと、`sakura_simple_ai_plan` / `sakura_simple_ai_workspace` データソースが追加されています。
  シンプルAI は、プランを選んでワークスペースを作成し、API キーで利用する形のさくらのクラウドの AI サービスです。2026 年 11 月 13 日に提供開始が告知され、2026 年 12 月 10 日に正式サービスとしてリリースされました ([お知らせ](https://cloud.sakura.ad.jp/news/2026/11/13/simpleai-release/))。なお、API キーはワークスペース作成時にしか取得できないため、現状 Terraform で管理するのはワークスペースのみです。
- [v3.16.1](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.16.1) で、Networking Suite のサブネット内にアドレスを確保する `sakura_networking_suite_address` リソースが追加されました。`ip_address` を省略すると、空いているアドレスを自動で割り当ててくれます。

### 主要なバグ修正

- [v3.16.1](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.16.1): サーバーリソースから Networking Suite を利用するときに、リソースに設定したゾーンが無視される問題を修正しました。
- [v3.16.1](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.16.1): `sakura_apprun_shared` で、設定に unknown な値が含まれるときに検証でエラーになる問題を修正しました。

https://github.com/sacloud/terraform-provider-sakura/releases

## sacloud-sdk-go

Go SDK は [v0.9.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.9.0)、[v0.9.1](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.9.1)、[v0.10.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.10.0)、[v0.11.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.11.0) の 4 本がリリースされました。新しいサービスの API 対応が相次いだ月です。

- [v0.10.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.10.0): シンプルAI API に対応しました。プラン、ワークスペース、API キーの操作が Go から行えます。
- [v0.11.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.11.0): データベーススイート for MySQL API に対応しました。データベーススイートは、さくらのクラウド上でデータベースを簡単に構築・運用できるサービスです。2026 年 12 月 22 日に提供開始された CR 版では MySQL が利用できます ([お知らせ](https://cloud.sakura.ad.jp/news/2026/12/22/database-suite-cr-release/))。データベースサービスの作成・削除や設定変更、パスワードの更新などを API から行えます。同じく [v0.11.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.11.0) で、ネットワークスイートの [SEG API](https://manual.sakura.ad.jp/api/cloud/portal/networking-suite-seg-api/index.html) (ゲートウェイ、サービスルート、サブネットアソシエーション) にも対応しています。
- [v0.9.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.9.0): Networking Suite の OpenAPI 仕様が v1.0.0 になり、アドレスの作成・削除が増えました。Terraform のアドレスリソースはこの対応が土台になっています。エンドポイント設定を引き継げる `NewClientFromSaclientWithEndpointConfig` も追加されています。
- [v0.9.1](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.9.1): 認証トークンの取得を明示的に行える `ClientAPI.GetAuth()` が追加されました。API 呼び出しの前にトークンを用意しておきたいときに使えます。

また [v0.11.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.11.0) では、API Gateway の OpenAPI 仕様 v2.2.0 への追従も入っています。operationId が変わっており差分が大きめなので、API Gateway を SDK から使っている方はご確認ください。

## sacloud-otel-collector

さくらのクラウド向けの OpenTelemetry Collector ディストリビューションです。今月は [v0.8.3](https://github.com/sacloud/sacloud-otel-collector/releases/tag/v0.8.3)、[v0.8.4](https://github.com/sacloud/sacloud-otel-collector/releases/tag/v0.8.4)、[v0.9.0](https://github.com/sacloud/sacloud-otel-collector/releases/tag/v0.9.0) の 3 本のリリースがありました。

[v0.9.0](https://github.com/sacloud/sacloud-otel-collector/releases/tag/v0.9.0) は破壊的変更を含むリリースです。ベースの OpenTelemetry Collector を v0.166.0 に更新しています。小さなリクエストでメモリを枯渇させられる脆弱性 (high) など、既知のセキュリティアドバイザリへの対応を含む更新です。

設定によっては変更が必要になります。たとえば、sacloud exporter 自身の内部メトリクスの `exporter` ラベルが、設定上の ID (`sacloud/logs` のような形) に変わるため、Collector 自身のメトリクスをダッシュボードやアラートで見ている場合は更新が必要です。ほかにも HTTP 系コンポーネントの keepalive 関連の古い設定項目が削除されて validate で拒否されるなど、変わる点がいくつかあります。アップデート前に [UPGRADE_v0.8_to_v0.9.md](https://github.com/sacloud/sacloud-otel-collector/blob/v0.9.0/docs/UPGRADE_v0.8_to_v0.9.md) を確認してみてください。

同じ [v0.9.0](https://github.com/sacloud/sacloud-otel-collector/releases/tag/v0.9.0) では、sacloud exporter に `endpoint_domain` オプションが追加されています。[v0.8.3](https://github.com/sacloud/sacloud-otel-collector/releases/tag/v0.8.3) では、sacloud exporter が送信するログにレートリミットをかけられるようになりました。[v0.8.4](https://github.com/sacloud/sacloud-otel-collector/releases/tag/v0.8.4) では、メトリクス exporter の `num_consumers` まわりの警告が出る問題を修正しています。

## おしらせ: 2027 年 1 月 21 日からローカルルータの SecretKey の扱いが変わります

セキュリティ強化の一環で、ローカルルータと AWS 接続オプションの「シークレットキー」の取り扱いが 2027 年 1 月 21 日 (木) に変わります ([お知らせ](https://cloud.sakura.ad.jp/news/2026/12/10/connectivity-settings-change/))。

API では、`GET /commonserviceitem/:id` のレスポンスに `SecretKey` が含まれなくなり、代わりにシークレットキー取得専用のエンドポイント (`POST /commonserviceitem/:id/localrouter/secretkey`、AWS 接続オプションは `.../awsdirectconnect/secretkey`) で取得する形になります。SDK やスクリプトで SecretKey を参照している方は、2027 年 1 月 21 日までに対応をお願いします。

## その他の sacloud OSS

### skr

さくらのクラウドを操作する新しい CLI です (開発中のため、コマンドやオプションは今後変わる可能性があります)。今月は [v0.5.0](https://github.com/sacloud/skr/releases/tag/v0.5.0)、[v0.5.1](https://github.com/sacloud/skr/releases/tag/v0.5.1)、[v0.6.0](https://github.com/sacloud/skr/releases/tag/v0.6.0) の 3 本のリリースがありました。

[v0.5.0](https://github.com/sacloud/skr/releases/tag/v0.5.0) では、SimpleMQ の高レベルコマンド `send` / `receive` が追加されました。メッセージ本文の Base64 エンコード / デコードはコマンドが面倒を見てくれるので、任意の文字列をそのまま送受信できます。同じく [v0.5.0](https://github.com/sacloud/skr/releases/tag/v0.5.0) で、シークレットマネージャーの高レベルコマンド `exec` / `export` も入りました。Vault に保管したシークレットを環境変数としてコマンドに渡せるので、CI でのシークレットの取り回しが楽になりそうです。

[v0.6.0](https://github.com/sacloud/skr/releases/tag/v0.6.0) は内部構造のリファクタが中心のリリースでしたが、利用者から見た変更もあります。`--request` に未知のフィールドを渡すとエラーになるようになったほか、秘密情報を含められる一部のコマンドでは `--request` に JSON を直接指定できなくなりました (ファイルや標準入力で指定します)。コマンドラインの引数やシェルの履歴に秘密情報が残らないようにする、という意図の変更です。

### sakumock

さくらのクラウドの API をローカルで再現するモックサーバ群です。今月は [v0.16.0](https://github.com/sacloud/sakumock/releases/tag/v0.16.0)、[v0.16.1](https://github.com/sacloud/sakumock/releases/tag/v0.16.1)、[v0.17.0](https://github.com/sacloud/sakumock/releases/tag/v0.17.0) の 3 本がリリースされました。

- [v0.17.0](https://github.com/sacloud/sakumock/releases/tag/v0.17.0): Networking Suite のモックを追加しました。
- [v0.16.1](https://github.com/sacloud/sakumock/releases/tag/v0.16.1): `--data-plane-fault` で、モニタリングスイートの ingest などのデータプレーンに障害を注入できるようになりました。
- [v0.16.0](https://github.com/sacloud/sakumock/releases/tag/v0.16.0): モニタリングスイートのデータプレーンに、実製品の ingest 制限を適用するようにしました。

### sacloud-sdk-dotnet

2026 年 12 月 15 日に、5 つのパッケージが同時にリリースされました。

- [AddOn v0.2.0](https://github.com/sacloud/sacloud-sdk-dotnet/releases/tag/Sacloud.Sdk.AddOn-v0.2.0): CDN のキャッシュ削除 (`Purge.PostAsync`) が追加されました。あわせて未使用のモデル型が削除されています。
- [CloudHSM v0.2.1](https://github.com/sacloud/sacloud-sdk-dotnet/releases/tag/Sacloud.Sdk.CloudHSM-v0.2.1): クライアント作成時にゾーンを指定できるようになりました。
- [KMS v0.3.0](https://github.com/sacloud/sacloud-sdk-dotnet/releases/tag/Sacloud.Sdk.KMS-v0.3.0): キーの即時削除操作が削除されました。2026 年 11 月に廃止されたキーの即時削除 API への追従で、即時削除を呼んでいるコードは修正が必要です。
- [SecretManager v0.2.0](https://github.com/sacloud/sacloud-sdk-dotnet/releases/tag/Sacloud.Sdk.SecretManager-v0.2.0): Vault / Secret の一覧取得で取得件数と開始位置を指定できるようになりました。石狩第 3 ゾーン (`Is1c`) も指定できます。
- [Shared v0.1.12](https://github.com/sacloud/sacloud-sdk-dotnet/releases/tag/Sacloud.Sdk.Shared-v0.1.12): プロファイルに対応したリクエストアダプターを型で判定できるようになりました。

### その他

- usacloud は、依存ライブラリの更新のみの [v1.22.13](https://github.com/sacloud/usacloud/releases/tag/v1.22.13) がリリースされました。機能面の変更はありません。
- [packer-plugin-sakuracloud v0.12.5](https://github.com/sacloud/packer-plugin-sakuracloud/releases/tag/v0.12.5) と [sakuracloud_exporter 0.20.3](https://github.com/sacloud/sakuracloud_exporter/releases/tag/0.20.3) も、依存更新中心のメンテナンスリリースでした。

## おわりに

今月はシンプルAI をはじめ、新しいサービスの API 対応が相次いだ月でした。そして年明けからは v3 のプロバイダーに一本化されます。Terraform をお使いの方は、移行を検討してください。

気になるものがあれば、ぜひ各リポジトリの Releases を見てみてください。
