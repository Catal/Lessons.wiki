### 自宅学習
1.  [Linux環境設定（Windowsユーザのみ）](https://github.com/Catal/Lessons/wiki/Linux%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A(Windows%E3%83%A6%E3%83%BC%E3%82%B6%E3%81%AE%E3%81%BF))（所要時間：40分）<br>
2. [ターミナル起動方法紹介動画（Macユーザ）](http://youtu.be/GEp3pJa6Pr0)（所要時間：10秒）<br>
3. [ターミナル起動方法紹介動画（Windowsユーザ）](http://youtu.be/anKJT59Al3U)（所要時間：10秒）<br>
4. [Linuxコマンド](https://github.com/Catal/Lessons/wiki/Linux%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)<br>
5. [viの使い方](https://github.com/Catal/Lessons/wiki/vi%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)<br>
6. [Ruby on Rails 環境設定](https://github.com/Catal/Lessons/wiki/Ruby-on-Rails%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)（所要時間：20分）<br>
7. [課題提出のための環境設定](https://github.com/Catal/Lessons/wiki/%E8%AA%B2%E9%A1%8C%E6%8F%90%E5%87%BA%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)（所要時間：5分）<br>

### この講座の目的
- RubyOnRailsでの開発ができる環境を整備すること
- Linuxの基本的なコマンドをマスターすること
- viの基本的なコマンドをマスターすること
- 他の人に課題を提出したり、確認してもらえる環境をGithubでつくること


### 講座課題
### Macユーザ手順

＊この課題では[ここ](https://github.com/Catal/Lessons/wiki/git%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)でインストールしたgithub for macを使います＊<br>

課題はそれぞれ、自分専用のrepositoryを作って提出してもらいます。repositoryのつくりかたは[こちら](https://help.github.com/articles/create-a-repo/)を参考にしてください。

![Clone Repo](https://github.com/Catal/Lessons/raw/master/lesson-0/images/clone-howto.jpg)
repositoryができたら上記の赤枠をクリックして課題提出用のフォルダをデスクトップにとってきます。保存先をデスクトップにしてください。<br>

次にターミナルを起動し、デスクトップにある課題提出用のフォルダに移動します。ディレクトリの名前（catalengineer_homeworkの部分）はつくったディレクトリによって変わります。
```
cd ~/Desktop/catalengineer_homework 
```

ここで以下の手順に従って作業をしてください<br>

***

```
1. 自分の名前のディレクトリを作成
2. 自分の名前のディレクトリ内にAboutMeディレクトリを作成
3. そのディレクトリの中にhobby.txtを作成
4. hobby.txt内に自分の趣味を記載する ex. My hobby is to play golf.
5. hobby.txtを保存する
6. hobby.txtをhobby_copy.txtとしてコピーする
7. hobby_copy.txtを編集して This is a copy. と追記する
8. hobby_copy.txtを保存する
9. AboutMeディレクトリをAboutMe_copyディレクトリとしてコピーする
10. AboutMeディレクトリを削除する
11. 自分の名前のディレクトリ内にhello.txtを作成する
12. hello.txtに20回"Hello World"と入力する(viコマンドを用いてコピー)
13. hello.txtを保存する
```

*全てターミナル上で行うこと<br>
*Linuxコマンド一覧、viコマンド一覧を参考にしてください。

**hobby.txt**
![](https://github.com/Catal/Lessons/blob/master/lesson-0/images/homework_hobby_txt.jpg)
**hobby_copy.txt**
![](https://github.com/Catal/Lessons/blob/master/lesson-0/images/homework_hobby_copy_txt.jpg)
**AboutMe・AboutMe_copyディレクトリ**
![](https://github.com/Catal/Lessons/blob/master/lesson-0/images/homework_directory.jpg)
**hello.txt**
![](https://github.com/Catal/Lessons/blob/master/lesson-0/images/homework_hellotxt.jpg)

以上の作業が終わったら、次は課題の提出作業になります。<br><br>

github for macを見ると
![initial commit](https://github.com/Catal/Lessons/raw/master/lesson-0/images/gitformac_initial.png)
となっていると思います。<br>
このウィンドウの中の、Summaryと書かれているところにfirst commitと書き、commitボタンをクリックしてください。<br>
![committed](https://github.com/Catal/Lessons/raw/master/lesson-0/images/gitformac_committed.png)
このようになるかと思います。ここで下の方のUnsynced Commitsと書かれている箇所のSyncボタンをクリックしてください。<br>
これで課題提出が完了です。お疲れ様でした！


***

### Windowsユーザ手順

課題はそれぞれ、自分専用のrepositoryを作って提出してもらいます。repositoryのつくりかたは[こちら](https://help.github.com/articles/create-a-repo/)を参考にしてください。

![Clone Repo](https://github.com/Catal/Lessons/raw/master/lesson-0/images/clone-howto.jpg)
repositoryができたら上記の赤枠をクリックして課題提出用のフォルダをデスクトップにとってきます。保存先をデスクトップにしてください。<br>

ターミナルを起動し、デスクトップにある課題提出用のフォルダに移動します。ディレクトリの名前（catalengineer_homeworkの部分）はつくったディレクトリによって変わります。
```
cd ~/Desktop/catalengineer_homework 
```

ここで以下の手順に従って作業をしてください<br>

***

```
1. 自分の名前のディレクトリを作成
2. 自分の名前のディレクトリ内にAboutMeディレクトリを作成
3. そのディレクトリの中にhobby.txtを作成
4. hobby.txt内に自分の趣味を記載する ex. My hobby is to play golf.
5. hobby.txtを保存する
6. hobby.txtをhobby_copy.txtとしてコピーする
7. hobby_copy.txtを編集して This is a copy. と追記する
8. hobby_copy.txtを保存する
9. AboutMeディレクトリをAboutMe_copyディレクトリとしてコピーする
10. AboutMeディレクトリを削除する
11. 自分の名前のディレクトリ内にhello.txtを作成する
12. hello.txtに20回"Hello World"と入力する(viコマンドを用いてコピー)
13. hello.txtを保存する
```

*全てターミナル上で行うこと<br>
*Linuxコマンド一覧、viコマンド一覧を参考にしてください。


以下の手順をとってアップロードを行ってください
```
1. 自分の名前のディレクトリに移動する
2. ターミナルでgit pull origin masterと入力し、アップロード先のファイルと自分のファイルの同期作業を行う
3. git add . をターミナルで入力する
4. git commit -m "message" をターミナルで入力する(messageは自分のアップロードに対するコメント)
5. git push origin master でアップロードを行う
```