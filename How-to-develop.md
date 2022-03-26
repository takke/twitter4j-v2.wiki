# 開発方法

@takke が開発する際の作業メモ。

- `IntelliJ IDEA 2021.2` で開発する => (2021.11.11) なぜか `Kotlin not configured` になるので `Android Studio` を使う
- 新しい API を実装する
- その API を呼び出す Kotlin の example やテストを実装し、実行して動作確認する
  - IDEA でファイル名の右クリックメニューから Run するのが簡単(Ctrl+Shift+F10)
- 問題なければ、`README.md` の `Supported APIs` と `CHANGELOG.md` を更新する

## OAuth 2.0 PKCE のテスト

- Space 系、Bookmark 系は OAuth 2.0 が必須なのでテストがちょっと面倒くさい。
- 特に Bookmark 系は OAuth 2.0 PKCE が必須なので(アプリの設定にもよるが)アクセストークンの寿命が7200秒しかなく、開発のたびに作り直しになる。
- 下記の手順で作る
  - `twitter4j.properties` の `oauth2.accessToken`, `oauth2.client_id`, `oauth2.redirect_uri` を設定する。
  - `OAuth2TokenProviderTest.createAuthorizeUrl` を実行し、認証URLを作り、ブラウザでそのURLにアクセスし、認可する。
  - リダイレクト後の URL から code を抽出し、`OAuth2TokenProviderTest.getAccessToken` にそれを記入し、実行する。
  - 実行結果から `accessToken` を見つけ、`twitter4j.properties` の `oauth2.accessToken` に設定する。
- 以下、普通にテストを実行する。めんどくさい。
