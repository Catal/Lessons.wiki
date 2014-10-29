## TwitterBootstrapをRailsに導入する

講座第一回目のフロントエンド基礎のCSS入門でBootstrapというCSSフレームワークを導入しました。<br>
その時はわざわざBootstrapのサイトにとび、そこでフレームワークをダウンロードしてきて、配置して、HTMLファイルの中にそれを読み込ませるようなコードを書いていました。<br><br>
Ruby on Railsのgemを使えば、この手間のかかる作業は、何回かのコマンド入力と設定ファイルの編集だけでCSSフレームワークのかっこいいデザインが導入できるようになります。<br>
それではTwitterBootstrapの導入方法を見ていきましょう！<br>

## twitter-bootstrap-railsのインストール
Ruby on RailsでTwitterBootstrapを導入するために、便利なgemを[twitter-bootstrap-rails](https://github.com/seyhunak/twitter-bootstrap-rails)から導入しましょう。<br>
Installing the Gemの項目にとび、指示にしたがって自分のプロジェクト直下にあるGemfileに以下のように書き込みましょう。source 'https://rubygems.org'と書いてある箇所の下などに書くと良いでしょう。<br>
```
gem "therubyracer" 
gem "less-rails"
gem "twitter-bootstrap-rails"
```
終わったらGemfileを保存して閉じ、ターミナルで
```
bundle install
```
と入力してgemをインストールしましょう。その後は
'''
rails generate bootstrap:install less
'''
と入力しましょう。これでTwitterBootstrapを導入する際のコマンド入力は終了です！<br>
TwitterBootstrapのページにとんで、ダウンロードしてきて、配置して、という作業と比べるとかなり楽になっているのがわかるかと思います！

## twitter-bootstrap-railsを読み込む
インストールができたら、次はtwitter-bootstrap-railsを読み込むように設定する必要があります。まずはCSSの読み込みから遣って行きましょう。<br>
Using stylesheets with Lessの項目に従って、catalengineer2014/app/assets/stylesheetsの中のapplication.cssに下記の様に追記しましょう。<br>
```
*= require bootstrap_and_overrides
```
これでCSSの読み込みは完了です。<br>
次はドロップダウンボタン等の動きのある要素を実装するために、TwitterBootstrapが提供しているjavascriptを読み込むように設定していきます。<br>
Using Javascriptの項目を参考にして、catalengineer2014/app/assets/javascriptsの中のapplication.jsに下記の様に追記しましょう。<br>
```
//= require twitter/bootstrap
```
これでjavascriptの読み込み設定も終わりです。<br>
これでTwitterBootstrapがRuby on Railsで読み込めるようになりました。あとは[TwitterBootstrap](http://getbootstrap.com/2.3.2/)のページから、どのようにすればCSSを適用すれば良いのかを見ていって色々と試してみましょう。

## 実装の例
ここでは実際にTwitterBootstrapのデザインをRuby on Railsで読み込む方法を紹介します。<br>
多くの場合、デザインを入れるためには、各要素に指定のclassを設定する必要になってきます。例えば新しいノートの作成をする時のボタンにデザインを入れたい場合、Notesのviewであるnew.html.erbでは作成ボタンを作成するのに
```CSS
<%= f.submit "作成" %>
```
と書いていたかと思います。これに対してPrimaryというタイプの青いボタンのスタイルを適用したい場合、以下の様に書いてあげる必要があります。<br>
```CSS
<%= f.submit "作成", :class => "btn btn-primary"%>
```
このように`, :class=> "***"`の様に付け加えてあげるとクラスを指定することができるので、ページの色々な場所に対して使ってみましょう！