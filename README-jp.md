# MCXboxBroadcastAutomaticUpdates
Geyser の `MCXboxBroadcastExtension` を自動的にアップデートするプラグインです。Spigot、Paper、BungeeCord、Velocity に対応しています。

## 対応サーバーおよびプロキシ
Spigot、Paper、BungeeCord、Velocity  
動作を確認できているサーバーおよびプロキシを対象としています。

---
> ⚠️ **【重要なお知らせ】**
> このコードは私自身の環境（個人用）に合わせて作成・テストしたものです。今後のアップデートや不具合報告・バグ修正への対応については、気が向いたら対応するかもしれません（基本は未定です）。もしバグ報告や質問等があればGitHubのIssueにご連絡いただければと思いますが、対応は気が向いた際になる点をご了承ください。あくまで「メモ・バックアップ」または「同様の機能を探している方向け」の現状渡しとしての公開となりますので、あらかじめご了承ください。
---
## 🤖 開発に関する注記
本プラグインのコード作成にあたっては、AI（Gemini）のサポートを受けています。私自身に簡単なプログラミングの知識はあるものの、ゼロからのコーディングは困難なため、AIの協力に感謝しています。

---
## config.yml（ja_jp）
```yaml
# ==============================================================================
# MCXboxBroadcastAutoUpdate 設定ファイル
# 開発者: RedCatKnights
# ==============================================================================

auto-update:
  # サーバー起動時に自動でアップデートチェックを行うか (true: 有効 / false: 無効)
  check-on-startup: true

  # 定期アップデートチェックの間隔（時間単位）
  # デフォルト 5時間に1回チェック
  check-interval-hours: 5

  # Modrinth のプロジェクト API URL
  # 対象プラグイン/拡張機能のバージョン一覧情報を取得するエンドポイントです。
  modrinth-api-url: "https://api.modrinth.com/v2/project/mcxboxbroadcast/version"

  # 動作プラットフォームの指定 ("Automatic", "Geyser-Spigot", "Geyser-Velocity", "Geyser-Bungeecord")
  # "Automatic" の場合、実行中のサーバープラットフォームに応じて自動判別されます。
  platform: "Automatic"

  # アップデート対象となる JAR ファイルのパス
  # %automatic% は上記 platform 設定（または自動判別結果）のフォルダー名に置換されます。
  target-jar-path: "plugins/%automatic%/extensions/MCXboxBroadcastExtension.jar"

restart-settings:
  # アップデートダウンロード完了後に自動でサーバーの再起動/停止処理を行うか (true: 有効 / false: 無効)
  auto-restart: true

  # サーバー停止カウントダウン時のアナウンス通知タイミング（秒単位のリスト）
  # 設定された秒数になるとゲーム内・コンソールに警告メッセージが配信されます。
  # 0 を含めるか空のリスト [] にするとカウントダウンなしで即時停止します。
  announcements: [120, 60, 30, 10, 5, 4, 3, 2, 1]

  # カスタム停止コマンドを使用するか (true: カスタムコマンドを使用 / false: 標準停止処理を実行)
  use-custom-shutdown-command: false

  # use-custom-shutdown-command が true の場合に実行されるコンソールコマンド
  # 例: 外部再起動スクリプト連携用のコマンドなどを設定可能です
  custom-shutdown-command: "stop"
```
---
## language.yml（ja_jp）
```yaml
prefix: "§8[§bMCXboxBroadcastAutoUpdate§8] "

messages:
  checking: "%prefix%§7アップデートを確認しています..."
  latest-version: "%prefix%§a対象のプラグインは最新版です。"
  update-found: "%prefix%§e新しいバージョンが見つかりました (v%remote_version%)。ダウンロードを開始します..."
  download-success: "%prefix%§a最新版のダウンロードが完了しました。アップデートを適用するため再起動を開始します。"
  download-success-manual: "%prefix%§a最新版のダウンロードが完了しました。アップデートを適用するにはサーバーを手動で再起動してください。"
  download-failed: "%prefix%§cアップデートファイルのダウンロードに失敗しました。"
  announcement: "%prefix%§eアップデート適用のため、サーバーは %seconds% 秒後に再起動します。"
  stopping: "%prefix%§cサーバーを停止/再起動しています..."
  target-jar-missing: "%prefix%§e対象の Jar ファイルが見つかりません。初回ダウンロードを開始します: %path%"
  fetch-latest-failed: "%prefix%§c最新バージョンの取得に失敗しました。"
  initial-download-failed-remote: "%prefix%§c初回ダウンロードに失敗しました (リモートバージョン取得失敗)。"
  initial-download-success: "%prefix%§a初回 Jar ファイルのダウンロードが完了しました: %file%"
  initial-download-failed: "%prefix%§c初回 Jar ファイルのダウンロードに失敗しました。"
  config-load-failed: "%prefix%§cconfig.yml の読み込みに失敗しました: %error%"
  lang-load-failed: "%prefix%§clanguage.yml の読み込みに失敗しました: %error%"
  default-copy-failed: "%prefix%§cデフォルトファイルのコピーに失敗しました: %resource%"
```
---
