Ruby on Rails最大の特徴でもあるGemの説明を行います。

**項目内容**<br>
1. [Gemパッケージ](https://github.com/CatalEngineer03/Lessons/wiki/Gem%E3%81%A8%E3%81%AF#gem)<br>
2. [Gemfile](https://github.com/CatalEngineer03/Lessons/wiki/Gem%E3%81%A8%E3%81%AF#gemfile)<br>
3. [Bundler](https://github.com/CatalEngineer03/Lessons/wiki/Gem%E3%81%A8%E3%81%AF#bundler)<br>

## Gemパッケージ
Ruby on Railsでの開発においてgemは非常に便利なものです。gemとはRubyで使用されるライブラリやアプリケーションのパッケージです。例えばカレンダーを作成したい、認証機能を追加したい、画像をアップロード・表示させたいなどの要望があった場合にGemを検索してインストールをすれば容易に要望を叶うことができます。これらは[RubyGems](https://rubygems.org/)と呼ばれるパッケージ管理ツールを用いてGemを検索し、ダウンロード、インストールをすることができます。

## Gemfile
現段階において皆さんはすでにたくさんのGemをインストールしています。それでは確認してみましょう。<br>
`catalengineer2014`ディレクトリに移動し、ターミナルを開いて`Gemfile`を開いてください。
```
vim Gemfile
```
```ruby
//実行結果
source 'https://rubygems.org'

# Bundle edge Rails instead: gem 'rails', github: 'rails/rails'
gem 'rails', '4.1.1'
# Use sqlite3 as the database for Active Record
gem 'sqlite3'
# Use SCSS for stylesheets
gem 'sass-rails', '~> 4.0.3'
# Use Uglifier as compressor for JavaScript assets
gem 'uglifier', '>= 1.3.0'
# Use CoffeeScript for .js.coffee assets and views
gem 'coffee-rails', '~> 4.0.0'
# See https://github.com/sstephenson/execjs#readme for more supported runtimes
# gem 'therubyracer',  platforms: :ruby

# Use jquery as the JavaScript library
gem 'jquery-rails'

...
```
このようにGemfileの中にはたくさんのgemパッケージの種類とバージョンが管理されています。新しいRailsプロジェクトを作成するだけでこんなにもたくさんのGemが必要なんですね！これから必要なgemがあればこの`Gemfile`に記述していきます。

## Bundler
Gemfileに記述されたパッケージを実際にインストールするためにはBundlerを用います。Bundlerを用いることによってGemパッケージの種類やバージョンを管理し、それらをインストールしてくれます。それではBundlerを用いてGemfile内のGemパッケージをインストールしましょう！CatalEngineerディレクトリ内で以下のコマンドを実行してください。
```
bundle install
```
```ruby
//実行結果
Using rake 10.3.2
Using i18n 0.6.11
Using json 1.8.1
Using minitest 5.4.1
Using thread_safe 0.3.4
Using tzinfo 1.2.2
Using activesupport 4.1.1

...
Using sdoc 0.4.1
Using spring 1.1.3
Using sqlite3 1.3.9
Using turbolinks 2.3.0
Using uglifier 2.5.3
Your bundle is complete!
Use `bundle show [gemname]` to see where a bundled gem is installed.
```
実はRailsプロジェクトを作成した時(`rails new catalengineer2014`)にBundlerが起動し、全てのパッケージをダウンロードしてくれていたのです。これから新しくGemパッケージをインストールしたい時にはGemfileに記入し、`bundle install`と実行をすればインストール完了です！