# Firebase

Firebase は Google が提供するモバイル開発用のプラットフォーム。
統計情報利用、認証、サーバレスなデータベースなどを（ある一定まで）無償で利用できる。
開発に便利なAPIなども提供してるし、iOS、Android両対応。使うっきゃない。

## Cloud Firestore
Cloud Firestore は Firebase が提供するDB。クラウドなのでサーバ立てる必要なし。スケーリングとかセキュリティとか通信速度とか
通常 DB を設計する上で欠かせない要素を高水準で満たしてくれるみたい。しかも一定のスペックまで無償。
Google さんすごい。使うっきゃない。

公式のページは全部必読レベルで分かりやすくためになる。しかも日本語だし。
何をするにもまずは公式。

[公式: 概要](https://firebase.google.com/docs/firestore?authuser=4)

[公式: Cloud Firestore データモデル](https://firebase.google.com/docs/firestore/data-model?hl=ja)

[公式: Cloud Firestore を使ってみる](https://firebase.google.com/docs/firestore/quickstart?hl=ja)

[公式: Cloud Firestore にデータを追加する](https://firebase.google.com/docs/firestore/manage-data/add-data)

[公式: Cloud Firestore でデータを取得する](https://firebase.google.com/docs/firestore/query-data/get-data?hl=ja)

[公式: Cloud Firestore でリアルタイム アップデートを入手する](https://firebase.google.com/docs/firestore/query-data/listen?hl=ja)

とはいえ、公式はKotlin + Firestoreだけを想定してるわけではないので、 Kotlinのコードはあんまり詳しく載ってなかったりする。
ということで、下は非公式ながらためになったサイト。

[Qiita: Cloud Firestore のデータ追加、取得サンプル(Kotlin)](https://qiita.com/KIRIN3qiita/items/4457cede4e530b6f15f4)

[Qiita: Firebase Cloud Firestoreの使い方](https://qiita.com/subaru44k/items/a88e638333b8d5cc29f2)

[Medium: Adding data to Cloud Firestore using Kotlin.](https://medium.com/@winision/adding-data-to-cloud-firestore-using-kotlin-d337d841c643)

[Hatena Blog: kotlinとFirebaseDatabaseつかってAndroidチャットアプリ作った](http://mtzack.hatenablog.com/entry/2017/11/07/222556)

## Firebase Authentication

[Firebase Authenticationの概要](https://www.apps-gcp.com/firebase-authentication/)

[0ベースからメール認証部分を実装](https://qiita.com/Natsuki_on_Rails/items/d3b3df974cdfb3c91336)

書いてあるコードはSDK？のバージョンが古かったりで、色々改修する必要あり。
ただ0ベースから実装するなら、googleの公式サイトよりわかりやすい。

[google認証の事前設定](https://qiita.com/Sert/items/1fbdbf68dd087201a57b)

googleでの認証を実装する上で事前に設定する作業があり、その中でも、
フィンガープリントの取得でコマンドがうまく行かず、上記のURLに記載されているコマンドでようやく取得できたのでwikiに残しておく。

[google認証　参照ブログ](https://kazkn.hatenablog.com/entry/2018/09/03/040252)