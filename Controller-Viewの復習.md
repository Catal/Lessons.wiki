## ControllerとViewの関係を深く探ろう！
皆さん今までの講義からコントローラとビューの関係をどのくらい理解できたでしょうか。多分まだ良く理解できていない所もあると思います。Railsには多くの規則があるのですが、Model(モデルは次回以降で説明します。)とControllerとViewを理解することが出来れば自分でサービスを作ることができます！そして、複雑に見えるかもしれないのですが、「なんだし！」というほど実はとても簡単なんです。この講義は今まで以上に考えながら慎重にやってみてください<br>

**項目内容**<br>
1. [ControllerとViewを深く知ろう！！](https://github.com/CatalEngineer03/Lessons/wiki/Controller-Viewの復習#ControllerとViewを深く知ろう！)<br>
2. [Railsコンソールを使ってみよう!](https://github.com/CatalEngineer03/Lessons/wiki/Controller-Viewの復習#railsコンソールを使ってみよう)<br>
***

###ControllerとViewを深く知ろう！
ControllerとViewを深く知るためにいくつかの重要なポイントを元に実装をしていきましょう。<br>
**その1 GET・POST・DELETE・PUTメソッドについて**
それぞれのコントローラのアクションにはHTTPのメソッドが組み込まれています。これらのメソッドはどのような処理をしたいのかというのを指定します。<br>
**リソースを読み込む:** GET<br>
**リソースを作成する:** POST<br>
**リソースを更新する:** PUT<br>
**リソースを削除する:** DELETE<br>
実際に今の実装においてもこれらは指定されています。Railsプロジェクトのディレクトリに移動をし、ターミナル上で以下のコマンドを入力してください。
```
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
**その2　１つのアクションに１つのページがある**
あるコントローラに新しいアクションを記述すると、そのアクションに相当するビューのページが存在します。アクションとは以下を示します。
```
def アクション
 処理
end
```
コントローラに記述されているindex, show, edit, newは全てアクションでありそのページは必ず存在しますね！ちなみにcreate, update, destroyアクションには
それでは実装していきましょう。既存のNoteモデルのコントローラに新しいアクションを記述しましょう。ターミナルを開いて以下を入力してください。<br>
***
###Railsコンソールを使ってみよう！