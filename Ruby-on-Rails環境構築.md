# Ruby on Rails
ここでは、本講座で使っていくRuby on Railsを使うためのセットアップを行います。<br><br>
Ruby on Railsとは、Webアプリケーションプラットフォームです。簡単に言うと、SNSやECサイトなどといったWebアプリケーションを簡単に作るためのツールが揃っている環境です。<br><br>
[こちら](http://pb-times.jp/P_529d87c5b28d6)のサイトに紹介してあるように、日本ではクックパッドやWantedlyなどといった有名なサービスがこのRuby on Railsを採用しています。<br><br>
Ruby on Railsをマスターすればこのようなサービスを自分で作れるようになるので、まずは自分のパソコンで使えるようにセッティングを行ってみましょう！

* [Macユーザ](https://github.com/CatalEngineer03/Lessons/wiki/Ruby-on-Rails%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89#mac%E3%83%A6%E3%83%BC%E3%82%B6)<br>
* [Windowsユーザ](https://github.com/CatalEngineer03/Lessons/wiki/Ruby-on-Rails%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89#windows%E3%83%A6%E3%83%BC%E3%82%B6)<br>

***


#Macユーザ
## Rubyのバージョン確認
ターミナルを開き<br>
```
$ ruby -v
```
と打ち込んでリターンキーで現在使用しているRubyのバージョンを確認してみましょう。<br>
本講座では、Ruby2.0.0(ruby 2.0.0p247等)を推奨しているので、現在のバージョンがこれでない場合、次の項目を参考にしてください。<br><br>

***

## Rubyのバージョンを管理する
<p>前項目で確認したRubyのバージョンが推奨されているもの以外だった場合、以下に従ってRubyを導入してください。</p>

### 1. Xcodeをインストールする
App Storeを開き、Xcodeと検索をし、インストールを行ってください。
### 2. XcodeコマンドラインツールとHomebrewをインストールする
ターミナルで
```
$ ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```
と入力すると、XcodeコマンドラインツールとHomebrewのインストールが始まります。終了したら、
```
$ brew doctor
```
と入力し、インストールに問題があったかどうか確認してください。エラーがあった場合は、<br>
エラーの内容をコピーして、facebookのグループにシェアしてください。<br>
### 3. rbenvをインストールする
ターミナルで
```
$ brew update
$ brew install rbenv ruby-build
```
と入力してrbenvをインストールしてください。<br>
その後、ターミナルで
```
$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
```
と入力し、rbenvの設定を行い、再度ターミナルを起動して`echo $PATH`と入力し、下記の様な出力があるか確認しましょう。
```
$ echo $PATH
/Users/****/.rbenv/shims:/usr/local/bin:/usr/bin:/bin
```
***は設定している自分のユーザ名

### 4. Rubyをインストールする
ターミナルで
```
$ RUBY_CONFIGURE_OPTS="--with-readline-dir=$(brew --prefix readline) --with-openssl-dir=$(brew --prefix openssl)" rbenv install 2.0.0
```
と入力し、rbenvを使ってRubyをインストールしましょう。次に
```
$ rbenv global 2.0.0-p247 
```
と入力してrbenvを用いて使用するRubyのバージョンを2.0.0にします。<br>
最後にRubyのバージョンを確認し、2.0.0であることを確認した後、`rbenv rehash`でRubyの設定は終了です。
```
$ ruby -v
$ rbenv rehash
```
<br>

***

##Ruby on Railsをインストールする
###インストール
ターミナルで
```
$ gem install rails
```
と入力してRuby on Railsをインストールしてください。
###動作確認
ターミナルで
```
$ rails new myTestApp
```
と入力し、処理が終了するまで少し待ってください。終了したら、そのまま
```
$ cd myTestApp
$ rails s
```
と入力してください。<br>
この状態でブラウザを開き、`http://localhost:3000/`にアクセスしてください。<br>
Welcome aboard You’re riding Ruby on Rails!というページが表示がされれば完了です。

***

#Windowsユーザ
下記のリンクに従って環境設定を行ってください。<br>
[Ubuntu 14.04 LTS にRails4をインストールする](http://qiita.com/saito400/items/c7e83db54f2fdc9d145a)

###動作確認
ターミナルで
```
$ rails new myTestApp
```
と入力し、処理が終了するまで少し待ってください。終了したら、そのまま
```
$ cd myTestApp
$ rails s
```
と入力してください。<br>
この状態でブラウザを開き、`http://localhost:3000/`にアクセスしてください。<br>
Welcome aboard You’re riding Ruby on Rails!というページが表示がされれば完了です。