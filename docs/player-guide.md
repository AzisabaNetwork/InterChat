# プレイヤー向けガイド

[Wiki トップ](README.md) · [管理者向けガイド](admin-guide.md)

## ギルドを作る・参加する

- `/guild create Sakura` で非公開のギルドを作ります。作成者は **オーナー** になり、そのギルドが選択されます。名前は半角英数字と `_`、`-`、`.`、`+` の2〜32文字で、予約名と使用済みの名前は使えません。作成後は1時間の待ち時間があります。すでにオーナーのギルドがある場合、追加の作成には `interchat.create_more_than_one_guild` が必要です。
- オーナーまたは **モデレーター** は、対象のギルドを選択して `/guild invite Alex` で招待できます。招待は5分間有効です。招待コマンドには30秒の待ち時間があり、`interchat.bypass_guild_invite_cooldown` で免除されます。
- 招待されたプレイヤーは `/guild accept Sakura` で参加し、`/guild reject Sakura` で拒否できます。公開ギルドには `/guild join Sakura` で直接参加できます。参加時は **メンバー** になり、そのギルドが選択されます。
- 自分のギルドを公開するには、オーナーが `/guild open true` を実行します。`/guild open false` で非公開に戻せます。

## ギルドチャットと個別メッセージ

1. `/guild select Sakura` または `/gs Sakura` で、ギルド操作と既定のコマンド送信先に使うギルドを選択します。
2. `/g こんばんは` で選択中のギルドに送ります。`/gs Sakura こんばんは` や `/guild Sakura こんばんは` で宛先を直接指定できます。
3. `/g` を引数なしで実行すると、通常チャットの送信先を選択中のギルドに切り替えます。同じギルドで再実行すると解除します。有効中に `!こんばんは` と入力すると、その発言を通常のサーバーチャットへ送ります。Minecraft 1.19.1 以降でこの切替を使うには、接続先の Spigot 側に InterChat が必要です。コマンドでの送信も利用できます。
4. よく使う宛先は `/guild 1 Sakura` で登録し、`/g1 こんばんは` で送れます。番号は1〜9です。
5. `/guild tell Alex こんばんは` または `/gtell Alex こんばんは` で個別メッセージを送ります。受信したメッセージをクリックすると返信コマンドが入力欄に入ります。自分宛てや、自分をブロックしている相手への送信はできません。

ローマ字のかな変換は既定で有効です。`/guild jp-off` で無効にし、`/guild jp-on` で有効にできます。メッセージの先頭に `#` を付けると、その発言だけ変換を省略します。

## コマンド一覧

以下は Velocity 上でプレイヤーが実行します。すべてに `interchat.guild` が必要です。「追加権限」の各値には `interchat.guild.` を付けます。たとえば `create` は `interchat.guild.create` です。`<…>` は必須、`[…]` は省略可能です。ロールの入力値は `owner`、`moderator`、`member` です。

| 構文・同じ操作を行うコマンド | 追加権限 | 条件と動作 |
| --- | --- | --- |
| `/guild create <名前>` | `create` | ギルドを作成 |
| `/guild select <ギルド>`、`/gs <ギルド>` | `select` | 所属ギルドを選択 |
| `/guild invite <プレイヤー>` | `invite` | 選択中のギルドのモデレーター以上 |
| `/guild accept <ギルド>`、`/guild reject <ギルド>` | `accept`、`reject` | 自分宛ての招待を承認・拒否 |
| `/guild toggleinvites`、`/guild dontinviteme` | `toggleinvites` | 招待の受け取りを切り替え。既定は受け取り可 |
| `/guild open [trueまたはfalse]` | `open` と `open.to_public` または `open.to_private` | オーナーが公開設定を変更。省略時は反転 |
| `/guild join <ギルド>` | `join` | 公開ギルドに参加 |
| `/guild leave` | `leave` | 選択中のギルドから脱退。他のメンバーがいる場合、最後のオーナーには引き継ぎが必要 |
| `/guild chat [本文]`、`/g [本文]` | `chat` | 選択中のギルドに送信。本文を省略すると通常チャットの宛先を切り替え |
| `/guild <ギルド> [本文]` | 本文ありは `chat`、省略時は追加なし | 所属ギルドに送信。本文を省略すると通常チャットの宛先を切り替え |
| `/gs <ギルド> <本文>` | `select` と `chat` | 指定した所属ギルドに送信 |
| `/guild <1〜9> <ギルド>` | `select` | 所属ギルドをプリセットに登録 |
| `/g1`〜`/g9` に `[本文]` を追加 | `chat` | 登録先に送信。本文を省略した場合は案内が表示される |
| `/guild tell <プレイヤー> <本文>`、`/gtell <プレイヤー> <本文>` | `tell` | 個別メッセージ。`/gtell` 単独では選択中のギルドへの通常チャット切替を実行 |
| `/guild block <プレイヤー>`、`/guild unblock <プレイヤー>`、`/guild block-list` | `block`、`unblock`、`block-list` | ブロック、解除、一覧表示 |
| `/guild jp-on`、`/guild jp-off` | `jp-on`、`jp-off` | かな変換の有効化・無効化 |
| `/guild hide-guild` | `hide-guild` | 選択中のギルドチャットの非表示を切り替え |
| `/guild hideall [期間]` | `hideall` | すべてのギルドチャットを非表示。引数なしで30分と解除を切り替え |
| `/guild info [ギルド]` | `info` | 選択中または指定したギルドの情報を表示。未所属のギルドの参照には `interchat.info_any_guild` が必要 |
| `/guild log [ページ]` | `log` | 選択中のギルドの操作ログ。1ページ10件、省略時は最終ページ |
| `/guild nick [名前]` | `nick` | 選択中のギルドで自分のニックネームを変更。省略または `off` で削除 |
| `/guild force-nick <メンバー> [名前]` | `force-nick` | オーナーが他のメンバーのニックネームを変更。省略または `off` で削除 |
| `/guild format <書式>` | `format` | モデレーター以上がチャット書式を変更。例 `/guild format [%gname] %username: %msg` |
| `/guild role <メンバー> <ロール>` | `role` | オーナーがロールを変更。最後のオーナーは降格できない |
| `/guild kick <メンバー> [理由]` | `kick` | モデレーター以上がメンバーを除名 |
| `/guild ban <メンバー> [理由]`、`/guild ban-public <メンバー> [理由]` | `ban` | モデレーター以上がメンバーを除名し再参加を禁止。`ban-public` で理由を指定すると公開 |
| `/guild unban <プレイヤー>`、`/guild pardon <プレイヤー>` | `unban` | モデレーター以上が再参加禁止を解除 |
| `/guild delete` | `delete` | オーナーが選択中のギルドを論理削除 |
| `/guild linkdiscord`、`/guild unlinkdiscord` | `linkdiscord`、`unlinkdiscord` | Discord 連携コードを発行（10分間有効）、または連携を解除。サーバー側の連携環境が必要 |

確認した実装と表示名は [Velocity のコマンド登録](../velocity/src/main/java/net/azisaba/interchat/velocity/VelocityPlugin.java)、[ギルドコマンド](../velocity/src/main/java/net/azisaba/interchat/velocity/command/GuildCommand.java)、[日本語メッセージ定義](../api/src/main/resources/messages_ja.yml) を参照してください。
