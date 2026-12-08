キッチン管理 Ver.5 試用版
1. 旧GitHubファイルとFirestoreデータ・ルールをバックアップ。営業中の切替は避ける。
2. Firebase kitchen-app-version2 の Authentication > Users で既存ユーザーのUIDを確認。
3. Firestoreで users コレクションを作成。ドキュメントIDはUID。文字列フィールド role = admin (管理者) または staff、storeId = legacy (既存店舗)。全利用者分作成する。新店舗は storeId に別のIDを設定し、管理者がコースを新規登録する。
4. firestore.rules の内容を既存ルールと確認・統合して公開する。他アプリが同じDBを使う場合は丸ごと置換しない。旧版との同時運用は避ける。
5. HTML、JS、CSSをGitHub Pagesの同じフォルダに配置。login.htmlを開く。
6. テスト用コースで登録、2端末で提供、復元、追加料理、L.O.、予約、管理者/スタッフ権限を確認。
既存のトップレベル courses/orders/completedOrders は legacy 店舗として利用し、自動削除や移行はしない。旧注文の日付は createdAt の日付と time から推定するので深夜注文は編集で修正する。追加料理は人数分と仮定して集計する。警告音は画面上で有効化し、L.O.到達時のみ鳴る。バックグラウンド通知なし。履歴は全件購読するため大量データではページングが必要。ホールと厨房の違いは画面上の操作制限のみで、スタッフのDB権限は共通。実機・本番Firebaseで未検証。旧iOSの動作保証なし。
