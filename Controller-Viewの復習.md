## ControllerとViewを深く探ろう！
皆さん今までの講義からコントローラとビューの関係をどのくらい理解できたでしょうか。多分まだ良く理解できていない所もあると思います。Railsには多くの規則があるのですが、Model(モデルは次回以降で説明します。)とControllerとViewを理解することが出来れば自分でサービスを作ることができます！そして、複雑に見えるかもしれないのですが、「なんだし！」というほど実はとても簡単なんです。この講義は今まで以上に考えながら慎重にやってみてください<br>

**項目内容**<br>
1. [ControllerとViewを深く知ろう！！](https://github.com/CatalEngineer03/Lessons/wiki/Controller-Viewの復習#ControllerとViewを深く知ろう！)<br>
2. [Railsコンソールを使ってみよう!](https://github.com/CatalEngineer03/Lessons/wiki/Controller-Viewの復習#railsコンソールを使ってみよう)<br>
***

###ControllerとViewを深く知ろう！
ControllerとViewを深く知るためにいくつかの重要なポイントを元に実装をしていきましょう。<br>
**その1 GET・POST・DELETE・PUTメソッドについて**<br>
それぞれのコントローラのアクションにはHTTPのメソッド(GET・POST・DELETE・PUT)が組み込まれています。これらのメソッドはどのような処理をするのかを表します。<br>
**リソースを読み込む:** GET<br>
**リソースを作成する:** POST<br>
**リソースを更新する:** PUT<br>
**リソースを削除する:** DELETE<br>
実際に今の実装においてもこれらは指定されています。Railsプロジェクトのディレクトリに移動をし、ターミナル上で以下のコマンドを入力してください。
```ruby
#ルーティングを確認するコマンド
rake routes
```
```ruby
       notes GET    /notes(.:format)             notes#index
             POST   /notes(.:format)             notes#create
    new_note GET    /notes/new(.:format)         notes#new
   edit_note GET    /notes/:id/edit(.:format)    notes#edit
        note GET    /notes/:id(.:format)         notes#show
             PATCH  /notes/:id(.:format)         notes#update
             PUT    /notes/:id(.:format)         notes#update
             DELETE /notes/:id(.:format)         notes#destroy
```
このようにHTTPメソッドがそれぞれ指定されていますね！

**その2　１つのアクション(Getメソッド)に１つのページが存在する**<br>
あるコントローラに新しいアクションを記述すると、それがGetメソッドであればそのアクションに相当するビューのページが存在します。アクションは以下のように記述します。
```ruby
#コントローラ内
def アクション
 処理
end
```
コントローラに記述されているindex, show, edit, newは全てGetメソッドのアクションでありそのページは必ず存在しますね！ちなみにcreate, update, destroyアクションはそれぞれPOST,PUT,DELETEメソッドであるので内部の処理となります。<br>
それでは新しいアクションをNoteコントローラに作成しましょう！新しいアクションの作成は3ステップあります！
ターミナルを開いてRailsプロジェクトのディレクトリに移動をし以下のコマンドを入力してください。*下記の全ての'takeshi'という文字列は自分の名前に置き換えてください！<br>
_Step 1. コントローラにアクションを記述する_<br>
```
vim app/controller/notes_controller.rb
```
```ruby
class NotesController < ApplicationController
  ...
  #自分の名前のアクションにしましょう！
  def takeshi

  end
  ...
end
```
_Step 2.  ルーティングを設定する_<br>
自分の名前のアクションのルーティングを設定しなければならないので、Getメソッドで指定しましょう。
```
vim config/routes.rb
```
```ruby
Rails.application.routes.draw do
  ...
  #get 'URL', to: 'コントローラ名#アクション名'
  get '/notes/takeshi', to: 'notes#takeshi'
  ...
end
```
_Step 3. ビューの作成_
```
vim app/views/notes/takeshi.html.erb
```
```ruby
  Hello, my name is takeshi
```
これで完成です！それではルーティングで設定したURLにアクセスしてみましょう！<br>
```ruby
localhost:3000/notes/takeshi
```
https://github.com/CatalEngineer03/Lessons/blob/master/lesson-sensenoteclone1/:notes:takeshi.png
完成です！
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/lesson-1/images/class_work.png)<br>
**その3　１つのアクションに使われた変数はそのアクションのビューで使用できる***<br>
先ほど作成した自分の名前のアクションはNoteコントローラに記述されていますね。<br>
例えばnoteテーブルの中の情報を全て表示したい時、以下のように記述します。*事前に`localhost:3000/notes/new`で複数のレコードを作成しといてください！
```
vim app/controller/notes_controller.rb
```
```
def takeshi
  @takeshi_notes = Note.all
end
```
ここで`@muto`はオブジェクトと呼び、Noteモデルの全てのレコードをこの変数の中に格納しています。名前はなんでも良いのです！このオブジェクトの中に全ての情報が入っているということで、これらをビューで出力しましょう。ちなみに`@muto`はそのアクションのビュー(takeshi.html.erb)でしか使用することができません！
```
vim app/views/notes/takeshi.html.erb
```
```
<% @takeshi_notes.each do |note| %>
  <%= note.body %><br>
<% end %>
```
> コード解説
```
<% オブジェクト.each do |変数| %>
  ...
<% end %>
```
これはJavascriptでいうfor文と同じ仕組みです。全ての情報がオブジェクトに入っているので、1つずつの要素を抽出して変数として格納し、1つずつ表示するようにしています！

```
localhost:3000/notes/takeshi
```
にアクセスしてみてください！


良く理解できたでしょうか？コントローラとビューは関係性があり、それに沿って作成していかなくてはならないのです。
