_sorry japanese only._

設計方針など
============

`twitter4j-v2` は `Twitter API v2` を扱うための `Twitter4J` のアドオンモジュールです。

`Twitter4J` の認証、リクエスト機構などをそのまま利用し、`Kotlin` の `Extension function` 形式で文字通り「拡張」する形で機能を追加しています。

まずは `Twitter API v2` から返ってきた JSON をそのまま独自のクラスにマッピングする形の、薄いラッパーを作ることを目的としています。