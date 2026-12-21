My読書ログ（PWA版） 公開手順（GitHub Pagesの例）

1. GitHubでリポジトリを新規作成（例：reading-log）
2. このフォルダーの6ファイルをすべてアップロード
   index.html / manifest.webmanifest / sw.js / icon-192.png / icon-512.png / icon-maskable-512.png
3. Settings > Pages > Branch を main / (root) にして Save
4. 表示された https://<ユーザー名>.github.io/reading-log/ をAndroidのChromeで開く
5. メニュー（︙）>「ホーム画面に追加」または「アプリをインストール」

※アプリ本体のみを公開します。読書記録はスマホ内にのみ保存され、サーバーには送られません。
※アプリを更新したら sw.js の CACHE 名（reading-log-v1）の番号を上げてください。
