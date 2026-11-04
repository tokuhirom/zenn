---
title: "sacloud OSS 2026年10月 ─ .NET SDK 公開、新 CLI skr 登場、VPN ルータ v3 対応"
emoji: "📚"
type: "tech"
topics: ["さくらのクラウド", "OSS", "terraform", "cli"]
publication_name: "sakura_internet"
published: true
---

sacloud の OSS 群、毎月あちこちで活発に開発が進んでいるのですが、各リポジトリの Releases を全部追いかけるのは結構大変です。

ということで、2026 年 10 月のリリースから主要なものをまとめてみました。

今月は .NET SDK (`sacloud-sdk-dotnet`) が登場し、新しい CLI `skr` のリポジトリも公開されました。`terraform-provider-sakura` は VPN ルータ v3 に対応しています。`sacloud-sdk-go` v0.5.0 と `sakumock` v0.13.0 には、アップグレード時に確認しておきたい変更も入っています。

## sacloud-sdk-dotnet

2026 年 10 月 6 日に、さくらのクラウドの [.NET SDK](https://github.com/sacloud/sacloud-sdk-dotnet) のリポジトリが公開されました。.NET Standard 2.0 に対応しているので、C# 7.3 以降から使えます。

サービスごとにパッケージが分かれていて、Addon、API Gateway、AppRun 共用型 / 専有型、CloudHSM、EventBus、IAM、KMS、モニタリングスイート、Networking Suite、オブジェクトストレージ、シークレットマネージャ、SimpleMQ、シンプル通知、ワークフローが対象です。今月は各パッケージのリリースが行われています。

使い方は各サービスの README に書いてあるので、.NET でさくらのクラウドを触りたい方はぜひ試してみてください。

https://github.com/sacloud/sacloud-sdk-dotnet

## skr (新しい CLI)

2026 年 10 月 2 日に、さくらのクラウドの新しい CLI [skr](https://github.com/sacloud/skr) のリポジトリが公開されました。今月は [v0.0.1](https://github.com/sacloud/skr/releases/tag/v0.0.1) から [v0.0.5](https://github.com/sacloud/skr/releases/tag/v0.0.5) まで、5 本のリリースがあります。

README にもあるとおり、現在は開発中のバージョンで、コマンドやオプションは今後変わる可能性があります。`usacloud` との互換性も保証していません。まずは触ってみてフィードバックをもらえたらうれしいな、という段階です。

今月のリリースで、次のような API に対応するコマンドが入ってきました。

- IaaS のサーバ、ディスク、スイッチ、アイコン、各種プラン (サーバ、ディスク、インターネットなど) の検索・参照
- [v0.0.3](https://github.com/sacloud/skr/releases/tag/v0.0.3) で Networking Suite、[v0.0.4](https://github.com/sacloud/skr/releases/tag/v0.0.4) でシンプル通知、[v0.0.5](https://github.com/sacloud/skr/releases/tag/v0.0.5) で IPv6 / IP アドレス関連のコマンド
- EventBus、SimpleMQ、IAM、コンテナレジストリ、GSLB の API コマンド
- 認証付きで任意のリクエストを送れる `skr http` コマンド

バイナリは GitHub Releases から、コンテナイメージは `ghcr.io/sacloud/skr` から入手できます。

https://github.com/sacloud/skr

## terraform-provider-sakura

今月は [v3.14.3](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.14.3) と [v3.14.4](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.14.4) の 2 本のリリースがありました。

### 主要な機能追加

[v3.14.4](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.14.4) で VPN ルータの v3 に対応しました。2026 年 10 月 8 日に API 経由で VPN ルータ v3 が指定できるようになったことを受けた対応です ([お知らせ](https://cloud.sakura.ad.jp/news/2026/10/08/vpn-router-api-v3-release/))。v3 は v2 と同等の機能が使えます。なお、既存の v2 から v3 への移行は現時点では非対応です。存在しないバージョンを指定したときは、apply ではなく plan の段階でエラーになります。

同じ [v3.14.4](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.14.4) では、PostgreSQL 15 のデータベースアプライアンスで、バックアップ v1 でも `connect` 属性を指定できるようになりました。

また、`sakura_internet` の `name` / `description` / `tags` を更新したときに、コントロールパネルではスイッチ側の情報が表示されるため見た目が変わらない、という挙動についての警告が出るようになりました。リソースのドキュメントにも説明を追加しています。

### 主要なバグ修正

[v3.14.3](https://github.com/sacloud/terraform-provider-sakura/releases/tag/v3.14.3) では、`password` 属性に長さのバリデーションが入り、制限に合わないパスワードを plan の段階で検出できるようになりました。あわせて VPN ルータで型変換エラーになる場合があった問題を修正しています。

https://github.com/sacloud/terraform-provider-sakura/releases

## sacloud-sdk-go

[v0.3.1](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.3.1)、[v0.4.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.4.0)、[v0.5.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.5.0) の 3 本がリリースされました。

### 主要な機能追加

[v0.4.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.4.0) で、プロファイルの v1 形式の YAML に対応しました。従来の `Attributes` に加えて、フィールドごとに型を持つ形で扱えます。移行期間中は `config.yaml` と `config.json` が混在する可能性があるため、YAML を優先して読み込みます。

[v0.5.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.5.0) では、いくつかの API 定義が最新になりました。

- シンプル通知: 公式の OpenAPI 定義に追従
- AppRun 専有型: OpenAPI v1.4.0
- NoSQL: OpenAPI v2.1.1 (NoSQL は現在 tk1b でのみ利用できるため、クライアント側でゾーンを固定しています)
- EventBus: OpenAPI v1.1.0
- モニタリングスイート: OpenAPI v1.3.0 (専有プランでの KMS / サービスプリンシパルの設定にも対応)
- ワークフロー: OpenAPI v1.1.0

SDK はまだ 0.x のため、これらの更新には互換性のない変更が含まれています。

- シンプル通知: 公開される生成メソッド・型名と、一部のラッパーの引数・戻り値の型が変わりました。旧名の互換エイリアスは用意していません。`Settings` はレスポンス・作成・更新で別の型になり、リクエストの `Tags` は nullable ではなくなっています
- モニタリングスイート: `List` メソッドの引数が変わっています。主な利用者が Terraform プロバイダーであることを踏まえた判断でした
- NoSQL: クライアント内でゾーンを tk1b に固定する変更が入っています

これらの API を SDK から直接使っている方は、アップグレード時にコンパイルエラーが出ないか確認してみてください。

また、[v0.5.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.5.0) では、他のユーザが所有する秘密鍵ファイルでも、グループに読み取りが許可されている場合 (`-rw-r-----` など) は読み込めるようになりました。OpenSSH の挙動を参考にしています。

### 主要なバグ修正

[v0.5.0](https://github.com/sacloud/sacloud-sdk-go/releases/tag/v0.5.0) では、トレースモードを `error` にしているときにリクエストが失敗すると panic する不具合と、gzip 展開時にレスポンスボディを閉じていなかった問題を修正しました。

https://github.com/sacloud/sacloud-sdk-go/releases

## sakumock

さくらのクラウド API を手元で再現するモックサーバー `sakumock` では、今月 [v0.12.0](https://github.com/sacloud/sakumock/releases/tag/v0.12.0) と [v0.13.0](https://github.com/sacloud/sakumock/releases/tag/v0.13.0) がリリースされました。

[v0.13.0](https://github.com/sacloud/sakumock/releases/tag/v0.13.0) は破壊的変更を含むリリースです。`sakumock all` が、すべてのサービスのコントロールプレーンを 1 つのポート (デフォルトは `127.0.0.1:18000`) で受け付けるようになりました。各サービスは `/kms` のようにパスのプレフィックスで振り分けられます。これまでのようにサービスごとにポートを分けたい場合は `--per-service-ports` を指定してください。

Docker などで 15 個以上のポートを公開する必要がなくなって、手元で動かしやすくなりました。クライアント側の環境変数は `sakumock env` で再生成してください。

[v0.13.0](https://github.com/sacloud/sakumock/releases/tag/v0.13.0) では `--data-plane-latency` も追加されています。モニタリングスイート、AppRun 共用型 / 専有型、API Gateway のデータプレーンに遅延を入れられるので、テレメトリ送信やプロキシ経路が遅いときの挙動も試せます。

https://github.com/sacloud/sakumock/releases/tag/v0.13.0

## sacloud-otel-collector

[v0.8.1](https://github.com/sacloud/sacloud-otel-collector/releases/tag/v0.8.1) では、`span_metrics`、`count`、`routing` コネクタと、`syslog` レシーバー、`load_balancing` エクスポーターがコンポーネントとして追加されました。

[v0.8.2](https://github.com/sacloud/sacloud-otel-collector/releases/tag/v0.8.2) では、v0.8.0 以降で sacloud エクスポーターが設定したエンドポイントにメトリクスを送れていなかった不具合を修正しました。v0.8.0 / v0.8.1 を使っている方は、v0.8.2 へのアップグレードをおすすめします。

https://github.com/sacloud/sacloud-otel-collector/releases/tag/v0.8.2

## その他の sacloud OSS

- [autoscaler v0.20.1](https://github.com/sacloud/autoscaler/releases/tag/v0.20.1): 長いインライン設定を使ったときに不要な警告が出ないようにしました。コントリビュートありがとうございます
- [sakuracloud_exporter 0.20.2](https://github.com/sacloud/sakuracloud_exporter/releases/tag/0.20.2): `sacloud-sdk-go` v0.3.0 に更新しました

## usacloud

[v1.22.9](https://github.com/sacloud/usacloud/releases/tag/v1.22.9) がリリースされました。REST コマンドのヘルプ表示が改善されています。

https://github.com/sacloud/usacloud/releases/tag/v1.22.9

## おわりに

今月は .NET SDK と新しい CLI の `skr` が登場しました。`sakumock` を使っている方は、ポートの構成が変わっているので、アップグレード前に確認してみてください。

気になるものがあれば、ぜひ各リポジトリの Releases を見てみてください。sacloud OSS は GitHub で開発しているので、フィードバックや issue は歓迎です。
