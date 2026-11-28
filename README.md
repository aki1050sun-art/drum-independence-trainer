# ドラム独立練習トレーナー（PWA）

自宅でのエアドラムとスタジオ練習用。HTML / CSS / JavaScriptのみで動作し、外部音源・外部サービス・API料金は不要です。

## 公開
1. GitHubで新しい **Public** リポジトリ `drum-independence-trainer` を作る。
2. このZIPを展開し、中の `index.html`, `manifest.webmanifest`, `service-worker.js`, `icons/` をリポジトリの **ルート** にアップロード。
3. Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)` → Save。
4. 公開された `https://<ユーザー名>.github.io/drum-independence-trainer/` をAndroid Chromeで開き、メニュー → アプリをインストール。

## オフラインの確認
オンラインでPWAを一度起動した後、機内モードで再起動して音が鳴ることを確認する。初回インストールは通信が必要。

## 更新
新機能追加時は `index.html` 等を更新し、キャッシュ更新が必要なときは `service-worker.js` の `CACHE` を `drum-trainer-v2` などに変更する。更新後、再度オンラインで開いて読み込み直す。

## 注意
PWAのService WorkerはHTTPSの公開URLで動作します。ダウンロードしたローカルHTMLファイルではPWAインストール／オフラインキャッシュは動作しません。音声再生にはユーザーのタップが必要です。Bluetoothでは遅延が発生することがあります。
