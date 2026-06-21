# Hello World Hourly Push Notification

GitHub Actions を使って 1 時間に 1 回、プッシュ通知に "Hello World" を送信するサンプルリポジトリです。

## 仕組み

- `.github/workflows/hourly-hello-world.yml` で 1 時間ごと（毎時 0 分）にワークフローを実行
- [ntfy.sh](https://ntfy.sh/) を使って無料でプッシュ通知を送信
- スマホに ntfy アプリをインストールしてトピックを購読すれば、毎時通知が届きます

## 使い方

### 1. トピック名を変更する

`.github/workflows/hourly-hello-world.yml` 内の `NTFY_TOPIC` を、自分だけの一意な名前に変更してください。

```yaml
env:
  NTFY_TOPIC: your-unique-topic-name
```

トピック名が他人と重なると、相手の通知が流れてきたり、自分の通知が相手に届いたりする可能性があります。ランダムな文字列を使うことをおすすめします。

### 2. ntfy アプリで購読する

- Android / iOS 用の ntfy アプリをインストール
- アプリ内で上記のトピック名を購読

### 3. ワークフローを有効化する

GitHub リポジトリの **Actions** タブから "Hourly Hello World Push" ワークフローを有効化してください。初回は手動実行して動作確認できます。

## セキュリティに関する注意

ntfy.sh の無料版はトピック名だけで保護されます。プライベートな通知が必要な場合は、以下のいずれかを検討してください。

- ntfy.sh の有料プランでアクセス制御を設定
- Pushover、Pushbullet、Telegram Bot などを利用
- GitHub Secrets にトークンを保存して認証付きサービスを利用

## 参考

- [ntfy.sh](https://ntfy.sh/)
- [GitHub Actions ワークフロー構文](https://docs.github.com/ja/actions/writing-workflows/workflow-syntax-for-github-actions)
