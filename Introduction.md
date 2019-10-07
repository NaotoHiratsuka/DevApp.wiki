# 導入
ひとまず全員がAndroid Studio をインストールしてリポジトリを共有するとこまでやりたい。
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
