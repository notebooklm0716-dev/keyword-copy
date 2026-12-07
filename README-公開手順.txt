キーワードコピー PWA 公開手順
================================


- index.html
- manifest.json
- sw.js
- icon-192.png
- icon-512.png
- icon-maskable-512.png
- screenshot-wide.png
- screenshot-narrow.png
（この README 自体はアップロードしなくて構いません）


1. GitHub で新しいリポジトリを作成（例: keyword-copy）
2. 上のファイルをリポジトリ直下にアップロード
3. リポジトリの Settings → Pages → Branch: main / (root) を選んで Save
4. 数分待って https://<ユーザー名>.github.io/keyword-copy/ を開く
5. ブラウザのメニューから「アプリをインストール」（Chromebook / Android）
またはアドレスバーのインストールアイコンからインストール


- ファイル版（file://）で使っていたデータは、置き場所が変わるため
そのままでは引き継がれません。
- 先にファイル版の一覧画面（フォルダアイコン）から JSON で「保存」し、
公開版を開いて同じフォルダアイコンから「復元」してください。


- アプリ名: キーワードコピー / 短い名前: キーワード
- manifest id:./keyword-copy
- Service Worker キャッシュ名: keyword-copy-v1
- 保存キー（localStorage）: kwRotation.v1（v1〜v6 と共通）
