# Hello World Hourly Push Notification

GitHub Actions を使って 1 時間に 1 回、スマホのプッシュ通知に "Hello World" を送信するサンプルリポジトリです。

## 仕組み

- `.github/workflows/hourly-hello-world.yml` で 1 時間ごと（毎時 0 分）にワークフローを実行
- [Pushover](https://pushover.net/) を使って iOS / Android 端末にプッシュ通知を送信
- 送信内容は GitHub Secrets に保存した Pushover API トークンとユーザーキーを使って認証

## 必要なもの

- GitHub アカウント
- Pushover アカウント（アプリ購入が必要: iOS/Android 共通でライセンス購入）
- Pushover アプリのインストール済みスマートフォン

## 使い方

### 1. Pushover の設定

1. [Pushover](https://pushover.net/) にログインまたはアカウント作成
2. ダッシュボードから **User Key** を確認（英数字の文字列）
3. [Create an Application/API Token](https://pushover.net/apps/build) から新しいアプリケーションを作成し、**API Token/Key** を取得

### 2. GitHub Secrets に設定

GitHub リポジトリの **Settings** → **Secrets and variables** → **Actions** → **New repository secret** から、以下 2 つを登録：

| Secret 名 | 値 |
| --- | --- |
| `PUSHOVER_APP_TOKEN` | Pushover の Application/API Token |
| `PUSHOVER_USER_KEY` | Pushover の User Key |

### 3. ワークフローを有効化

GitHub リポジトリの **Actions** タブから "Hourly Hello World Pushover" ワークフローを有効化してください。初回は手動実行して動作確認できます。

## ローカルでの開発・プッシュ

```bash
git add -A
git commit -m "Update workflow"
git push origin main
```

## 注意点

- UTC ベースのため、日本時間では毎時 9 分〜数十分ずれることがあります（GitHub Actions の遅延込み）
- 60 日間リポジトリにアクティビティがないと、スケジュール実行が一時停止されます（パブリックリポジトリでも同様）
- Pushover は無料トライアル後、iOS/Android アプリの購入が必要です
- Secrets をソースコードに直接書き込まないように注意してください

## 参考

- [Pushover API](https://pushover.net/api)
- [GitHub Actions ワークフロー構文](https://docs.github.com/ja/actions/writing-workflows/workflow-syntax-for-github-actions)
- [GitHub Encrypted Secrets](https://docs.github.com/ja/actions/security-guides/using-secrets-in-github-actions)
