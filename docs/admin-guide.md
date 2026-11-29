# 管理者向けガイド

[Wiki トップ](README.md) · [プレイヤー向けガイド](player-guide.md)

## 導入

1. Redis と MariaDB を準備し、InterChat 用のデータベースを作成します。Velocity と Spigot に同じ Redis とデータベースへの接続情報を設定します。起動時に各プラグインが必要なテーブルを作成するため、接続ユーザーにはテーブル作成とデータの読み書きの権限が必要です。
2. Velocity 用 JAR をプロキシの `plugins/` に配置します。起動前にプラグインのデータディレクトリ（通常は `plugins/interchat/`）へ [Velocity 用 config.yml](../velocity/src/main/resources/config.yml) を配置し、接続先と認証情報を設定します。Velocity は起動時にこのファイルを直接読み込みます。
3. Spigot 用 JAR を対象のバックエンドの `plugins/` に配置します。同じサーバーに必須依存の ViaVersion を導入します。設定は `plugins/InterChat/config.yml` に置きます。初回起動時には [Spigot 用 config.yml](../spigot/src/main/resources/config.yml) が保存されます。初回起動から外部サービスへ接続する場合は事前に設定ファイルを配置してください。

ソースから配布用 JAR を作る場合は、ルートで `./gradlew :velocity:shadowJar :spigot:shadowJar` を実行します。出力先は各モジュールの `build/libs/` です。Gradle の Java ツールチェーンは Velocity が17、Spigot と共通 API が8です。

| コンポーネント | 役割と依存関係 |
| --- | --- |
| Velocity | ギルドと個別メッセージのコマンドを登録し、ギルドの更新やオンラインプレイヤーへの配信を処理します。LuckPerms は任意依存で、チャットの接頭辞・接尾辞などに使います。 |
| Spigot | バックエンドに通常チャットを転送する構成で、ギルドチャットへの切替を処理し、Redis 経由で発言を渡します。ViaVersion を使ってクライアントのプロトコルを判定します。 |

Redis の Pub/Sub（発行されたメッセージを購読中のプラグインへ配信する仕組み）ではギルドチャット、個別メッセージ、招待・参加などのイベントを交換します。SQL データベースにはギルド、メンバー、プレイヤー設定などを保存します。通常チャットの転送可否は Spigot から Velocity へのプラグインメッセージで通知されます。Minecraft 1.19.1 以降の通常チャット切替を使うバックエンドには Spigot 版を導入してください。

## 設定キーと既定値

「同梱値」は配布元の設定ファイルに記載されている値です。運用環境の接続情報に置き換えてください。

| キー | 読み込む側 | 同梱値と用途 |
| --- | --- | --- |
| `redis.hostname` | 両方 | `localhost`。Redis ホスト。省略時も同じ |
| `redis.port` | 両方 | `6379`。Redis ポート。省略時も同じ |
| `redis.username`、`redis.password` | 両方 | どちらも `redis`。Redis の認証情報。省略時は未指定 |
| `database.driver` | 両方 | コメントアウト。通常は同梱 MariaDB ドライバーを使用。明示する場合のクラス名は `net.azisaba.interchat.libs.org.mariadb.jdbc.Driver` |
| `database.scheme` | 両方 | `jdbc:mariadb`。JDBC URL のスキーム。必須。同梱設定では MySQL 用に `jdbc:mysql` を案内 |
| `database.hostname` | 両方 | `localhost`。DB ホスト。必須 |
| `database.port` | 両方 | `3306`。DB ポート。省略時も同じ |
| `database.name` | 両方 | `interchat`。DB 名。必須 |
| `database.username`、`database.password` | 両方 | どちらも `interchat`。DB の認証情報。省略時は未指定 |
| `database.properties` | 両方 | 下記の JDBC 接続プロパティ。省略時は空 |
| `database.guildChatDiscordName` | Velocity | `guildchatdiscord`。省略時も同じ。Discord 連携コマンドが同じ接続上のこのデータベースの `users` テーブルを操作 |
| `no-workers` | 両方 | Velocity の同梱値は `false`。Spigot の同梱ファイルには項目がなく、両方とも省略時は `false`。LuckPerms が利用可能な場合、`false` で Azisaba Network の外部サービスから追加の接頭辞・接尾辞を取得。`true` で外部取得を無効化 |
| `server-alias` | Velocity | チャットに表示するサーバー名の対応表。同梱設定は `liferesource`、`lifepve`、`lifepve1`、`lifepve2`、`lifepve3`、`lifeevent`、`lifetravel`、`lifeafk` を `life` と表示。省略時は空 |

両方の設定ファイルに同梱される `database.properties` の内容です。`socketTimeout` の単位はミリ秒です。

```yaml
database:
  properties:
    useSSL: false
    verifyServerCertificate: true
    prepStmtCacheSize: 250
    prepStmtCacheSqlLimit: 2048
    cachePrepStmts: true
    useServerPrepStmts: true
    socketTimeout: 30000
    useLocalSessionState: true
    rewriteBatchedStatements: true
    maintainTimeStats: false
```

Discord 連携を利用する場合は、連携側で用意した `users` テーブルへの書き込み権限を Velocity の接続ユーザーに付与します。

## 管理コマンド

`/guildadmin` 系には `interchat.guildadmin` が必要です。`/guildadmin guild` 以下には `interchat.guildadmin.guild` も必要です。操作ごとの追加権限は、表の `user-data` と `clear-cache` には `interchat.guildadmin.` を、それ以外の記載がある操作には `interchat.guildadmin.guild.` を付けたものです。ギルド内のロールによる管理権限は [プレイヤー向けコマンド一覧](player-guide.md#コマンド一覧) を参照してください。

| 構文 | 追加権限の末尾 | 動作 |
| --- | --- | --- |
| `/guildadmin user-data` | `user-data` | 実行したプレイヤー自身のユーザーデータを表示 |
| `/guildadmin clear-cache` | `clear-cache` | Velocity 側のキャッシュをクリア |
| `/guildadmin guild <ギルド> info` | なし | ギルド情報を表示。プレイヤーから実行し、所属外の参照には `interchat.info_any_guild` が必要 |
| `/guildadmin guild <ギルド> log [ページ]` | なし | 操作ログを表示。プレイヤーから実行し、省略または0で最終ページ |
| `/guildadmin guild <ギルド> role <UUID> <ロール>` | `role` | ロールを設定 |
| `/guildadmin guild <ギルド> rename <名前>` | `rename` | ギルド名を変更 |
| `/guildadmin guild <ギルド> capacity <定員>` | `capacity` | 定員の設定値を変更。0以上の整数 |
| `/guildadmin guild <ギルド> soft-delete` | `soft-delete` | ギルドのデータを残したまま利用できない状態にする |
| `/guildadmin guild <ギルド> restore` | `restore` | 削除扱いにしたギルドを再び利用できる状態に戻す |
| `/guildadmin guild <ギルド> hard-delete [確認ハッシュ]` | `hard-delete` | ハッシュを省略して確認値を表示し、その値を指定して完全削除 |

たとえば `/guildadmin guild Sakura log` で Sakura の操作ログの最終ページを表示します。

実装は [Velocity の起動処理](../velocity/src/main/java/net/azisaba/interchat/velocity/VelocityPlugin.java)、[Spigot の起動処理](../spigot/src/main/java/net/azisaba/interchat/spigot/SpigotPlugin.java)、[管理コマンド](../velocity/src/main/java/net/azisaba/interchat/velocity/command/GuildAdminCommand.java) を参照してください。
