# Android Studio 導入
ひとまず全員が Android Studio をインストールしてリポジトリを共有するとこまでやりたい。
## Android Studio のインストール
[ここ](https://developer.android.com/studio/install?hl=ja) から最新バージョンをインストールできる。

多分迷うことは特にないはず。つまずいたらggる。
## git のインストール
MAC の人はデフォで入ってるから不要。コマンドプロンプトで
`git`って打ってコマンドの説明が出なければインストールする必要あり。

[git-for-windows](https://gitforwindows.org/) からインストールする。詳しいやり方はggる。
## GitHub からAndroid Studio にリポジトリを check out する
1. Android Studio を起動する
1. Home 画面から Check out project from Version Control より Git を選択
1. URL に https://github.com/NaotoHiratsuka/DevApp.git を指定してClone

これで自分の Android Studio 上にこのリポジトリにあるソースを持ってこれる。

## Android Emulator 上でアプリを動かす
1. Android Studio 上部にある Tab Tools -> SDK Manager より SDKマネージャを開く。
1. Android SDK タブで、いずれかのバージョンのAndroid を選択し Applyを押す。

※あまり新しすぎると対応するAndroid がなさすぎるしかといって古すぎると最新のAPI とか使えなくて不便なので、
ほどほどのやつを。Android 8.1 (Oreo) あたり。

3. Tools -> AVD Manager を選択して、AVD マネージャ を開く。
1. +Create Virtual Device... を選択。 Device は Pixel 2 を選択。（別に他のでもいいけど）
1. AVD もそのままでいい。 Finish を選択。
1. 緑色の再生アイコンをクリックすると、エミュレータが起動する。スペックにもよるけど多分結構時間かかる。特に初回起動。あと音声デバイスがないとかめっちゃ警告出るけど全部無視。
1. Hello World! と真ん中に表示されるアプリが起動したら成功。ここまでであまりにも重かったら、 Device を小さいやつに変えたり、SDK を昔のバージョンにするのもあり。

[参考：android 公式 Android Emulator 上でアプリを実行する](https://developer.android.com/studio/run/emulator.html?hl=ja)

## 実機で動かす
基本的には端末側を開発モードにする設定をして Android Studio にUSBのドライバを入れれば動く。
データ転送用じゃなくて充電用のUSBケーブル使っててハマった。
詳しいやり方は以下。

[参考：Androidアプリ開発 Android Studioで開発したアプリを実機でテストする方法【初心者向け】](https://techacademy.jp/magazine/2433)