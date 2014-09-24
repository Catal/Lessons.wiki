## Linuxコマンドとは
今現在皆さんがパソコンでファイルやフォルダ(ディレクトリ)の作成・表示・削除をする時、またパソコン全体の作業はGUI(Graphical User Interface)で行っています。フォルダ(ディレクトリ)の新規作成は「新規作成」ボタンを押して名前を入力すればできますよね！これはパソコンのユーザが操作しやすい様に作られています。文字だけでなくアイコンなどの絵も表示できて操作できる対象物が明確な点や、マウスで比較的簡単に操作できますね！実はフォルダの「新規作成」ボタンを押す時には裏でパソコン内で処理が行われているのです！これをCUI(Character User Interface)と言います。皆さんにはこれからCUIを用いてパソコンを操作してもらいます！CUIで操作するためにはLinuxのコマンドを覚える必要があります。以下が良く使うコマンドの一覧です。<br>

| コマンド | 内容 |
|:--------:|:-------------:|
| ls | ファイルやディレクトリ情報の表示 |
| cd | ディレクトリに移動 |
| cp | ファイルのコピー |
| pwd | カレント・ディレクトリの表示 |
| rm  | ファイルやディレクトリを削除する|
| vim | テキストファイルを編集する |
| mkdir | ディレクトリの作成 |

**項目内容**<br>
1. [ディレクトリに移動してみよう](https://github.com/CatalEngineer03/Lessons/wiki/Linux%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AB%E7%A7%BB%E5%8B%95%E3%81%97%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86)<br>
2. [ディレクトリを作成してみよう](https://github.com/CatalEngineer03/Lessons/wiki/Linux%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%82%92%E4%BD%9C%E6%88%90%E3%81%97%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86)


***
## ディレクトリに移動してみよう！
**ディレクトリの移動とは？**<br>
例えば下記の図において、ゼミ資料のディレクトリの中を見たいとします！
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-0/images/1.jpg)
この時にはこのフォルダのアイコンをダブルクリックすれば中身が見えますよね！
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-0/images/2.jpg)
これをダブルクリックではなく、Linuxコマンドを用いて行います^ ^<br><br>
**Linuxコマンドを使う**<br>
ディレクトリに移動するためには`cd`コマンドを用います。
```
cd ディレクトリ名
```
また、ファイルやディレクトリ情報の表示は`ls`コマンドを用います。
それではやってみましょう！まずはターミナルを開いて
```
ls
```
とコマンドを入力してください。一人一人の結果は違うはずですが、下記のようにディレクトリやフォルダが沢山表示されます。
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-0/images/3.jpg)
Desktopのディレクトリが見えますね！それではデスクトップのディレクトリに移動してみましょう。
```
cd Desktop
```
と入力することでデスクトップのディレクトリに移動できました！また`ls`とコマンドを打つとこのディレクトリの中の情報を表示してくれます。中にはHomework, Memories, Moviesという名のディレクトリとhello.textという名のテキストファイルがあります！ 
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-0/images/4.jpg)
これはデスクトップのディレクトリなので、実際のデスクトップの画面を見てみると...
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-0/images/5.jpg)
同じディレクトリやファイルが表示されていますね^ ^　理解できましたでしょうか？今までマウスを使って行っていた事をLinuxコマンドを用いて操作しているのです！

## ディレクトリを作成してみよう！
次にディレクトリを作成してみましょう！<br>
ディレクトリを作成するためには`mkdir`コマンドを使います。
```
mkdir ディレクトリ名
```
それではターミナル上で自分の名前のディレクトリを作成してみましょう！デスクトップ上に作成したいので、デスクトップのディレクトリに移動しているか確認しましょう。確認方法は`pwd`コマンドでできます。
```
pwd
```
ちゃんとDesktopディレクトリにいる事が確認できました！もしそのディレクトリにいない場合は`cd`を用いて移動してください。
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-0/images/6.jpg)
それではディレクトリを作成しましょう！
```
mkdir takeshi
```
ここで`ls`コマンドを打ってみると...
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-0/images/7.jpg)
takeshiディレクトリがありますね！これを実際のデスクトップで確認してみると作成されていることが分かります。
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-0/images/8.jpg)
<br>

今回は４つのコマンドしか使っていないのですが、まだまだ沢山あります。
[Linuxコマンド一覧](http://www.k4.dion.ne.jp/~mms/unix/linux_com/index_gen.html)<br>
Linxuコマンドを使ってPCのシャットダウンや、動画の圧縮なども可能です。<br>
サービス開発においてはCUIで操作することが必須となってくるので、たくさんのコマンドを試してみて、慣れてください。