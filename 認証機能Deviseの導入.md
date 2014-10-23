サービスやアプリケーションを利用する時には認証機能があり、必ずメールアドレスとパスワードを入力してログインしますね。Ruby on Railsにはユーザ登録、認証などのログイン機能を簡単に実装できるDeviseというGemパッケージがあります。Deviseを使用して我々が作成しているSenseNoteに認証機能を作成しましょう！
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-5/images/login.jpg)

**項目内容**<br>
1. [Deviseのインストール+セットアップ]()<br>
2. [Userモデルの作成と連携]()<br>
3. [ヘルパーメソッド]()<br>

## Deviseのインストール
まずはDeviseのGemを入れましょう。`catalengineer2014`ディレクトリに移動をしGemfileに記述しましょう。
```
vim Gemfile
```
```
source 'https://rubygems.org'
//下記を追記
gem 'devise`
...
```
次にBundlerを用いてこのGemをインストールします。
```
bundle install
```
```ruby
#実行結果
...
Using devise 3.4.0
...
Your bundle is complete!
Use `bundle show [gemname]` to see where a bundled gem is installed.
```
さらにジェネレータを実行して、deviseのインストールを行いましょう。
```
rails g devise:install
```
