# 読書通帳

読み終えた本を、銀行の通帳のように1行ずつ記帳していくWebアプリです。年間の読了冊数と支払合計を数えます。

- 「記帳する」を押すとカメラが起動します。
  1. 表紙を撮影する
  2. 裏表紙のバーコードを写す（自動で読み取ります）
- 上段のバーコード（ISBN）から書名と著者を調べ、下段のバーコード（192…）から本体価格を読み取ります。
- 記録は、使っている端末のブラウザの中に保存されます。機種変更の前などには「バックアップ保存」をしてください。

## GitHub Pages での公開手順

1. GitHub で新しいリポジトリ（例：`dokusho-tsucho`）を作る。公開設定は Public にする。
2. このフォルダのファイル（index.html, manifest.json, icon.svg, icon.png, README.md）をアップロードする。
   「Add file」→「Upload files」→ドラッグ＆ドロップ →「Commit changes」
3. 「Settings」→「Pages」を開き、「Branch」で `main` と `/ (root)` を選んで「Save」を押す。
4. 1〜2分後に `https://<ユーザー名>.github.io/dokusho-tsucho/` で開けるようになります。

スマホでURLを開いたら、「ホーム画面に追加」でアプリのように使えます。
カメラは https のページでしか使えないため、GitHub Pages のURLから開いてください。

## 書誌情報の取得先
- openBD（https://openbd.jp/）
- Google Books API（openBD に無いときに使います）
