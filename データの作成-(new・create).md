## データの作成とは？

前回、Scaffoldコマンドを使ってMVCを一気に作成しました。Scaffoldコマンドは大変便利なのですが、処理の多くが自動化されているので、それぞれの処理がどのように実行されているのか分かりにくくなっています。

そこで、今回以降、Scaffoldで作成されるプログラムを、MVCそれぞれに、分解しながら実行することで理解を深めていきます。まずはデータを作成することから始めます。

https://sensenote.herokuapp.com/notes/new

上記のベージのように新しいノートを作成したい場合、new・createアクションが必要となってきます。本講義ではこの新しくノートを作成するための実装を行います。

**項目内容**

1. [ルーティングの追加](https://github.com/Catal/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%9C%E6%88%90-(new%E3%83%BBcreate)#%E3%83%AB%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%AE%E8%BF%BD%E5%8A%A0)
2. [モデルの作成](https://github.com/Catal/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%9C%E6%88%90-(new%E3%83%BBcreate)#%E3%83%A2%E3%83%87%E3%83%AB%E3%81%AE%E4%BD%9C%E6%88%90)
3. [newアクションの実装](https://github.com/Catal/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%9C%E6%88%90-(new%E3%83%BBcreate)#new%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A3%85)<br>
4. [createアクションの実装](https://github.com/Catal/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%9C%E6%88%90-(new%E3%83%BBcreate)#create%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A3%85)<br>

***
前回作成したアプリケーションとは別に新しく作成をします。デスクトップに移動してrailsプロジェクトの`catalengineer2016`を作成して、ディレクトリに移動しましょう。

* もし、何を書いていいのかがわからなくなったら、前回作成したcatalengineer2014を参考にしてみるのも良いでしょう。

```
cd ~/Desktop/
```

```ruby
rails new catalengineer2016
```


```
cd catalengineer2014
```
### ルーティングの追加
まずは、ルーティングの追加をします。ルーティングとはlocalhost:3000/notesなどにアクセスした時に、呼び出されるプログラムを設定することです。localhost:3000/notesにアクセスした場合、notesコントローラーを呼ばれるようにします。

まずは設定ファイルをvimで開きます。
```
vim config/routes.rb
```

そしたら、resources :notes　を追加してください。
```ruby
Rails.application.routes.draw do
  resources :notes
  # For details on the DSL available within this file, see http://guides.rubyonrails.org/routing.html
end
```

これで設定が完了です。rake routesコマンドを使ってうまく設定できるか確認してみましょう。
```
rake routes
```

下記のような表示が出ればOKです。
```ruby
   Prefix Verb   URI Pattern               Controller#Action
    notes GET    /notes(.:format)          notes#index
          POST   /notes(.:format)          notes#create
 new_note GET    /notes/new(.:format)      notes#new
edit_note GET    /notes/:id/edit(.:format) notes#edit
     note GET    /notes/:id(.:format)      notes#show
          PATCH  /notes/:id(.:format)      notes#update
          PUT    /notes/:id(.:format)      notes#update
          DELETE /notes/:id(.:format)      notes#destroy
```
localhost:3000/notesにアクセスした時、notesコントローラーのindexメソッドが呼ばれるようになりました。同じく、localhost:3000/notes/newにアクセスすると、notesコントローラーのnewメソッドが呼ばれます。

このresourcesという表記で８個のURLのルーティングが設定できたことになります。URLに入力をすることでアクセスできる、ルーティングは限られてますので、今の段階ではすべては確認できません。

メソッド、ルーティング、など専門用語が出てきてますが、ここでは完全に理解する必要はありません。繰り返し学んでいくことで、だんだんと理解できてくると思います。rake routesを入力して、正しい表示ができれば、今はOKです。


### モデルの作成
それでは、railsコマンドを使ってmodelを作ってみましょう

```ruby
rails generate model Note title:string body:string date:datetime
```

>#### コードの解説
```
rails generate model モデルの名前 [カラム名:型]
```
Scaffoldコマンドの時とほぼほぼ同じです。モデルの名前を指定してあげ、その後、追加したいカラムとその型を書きます。

モデルを作ったらrake db:migrateでデータベースを作成しましょう。
```ruby
rake db:migrate
```

### newアクションの実装
newアクションによって新しくノートを作成するための宣言、またフォームを作る事ができます。まずは、コントローラによって「新しくノートを作るよ！」と宣言します。<br>
`vim`で`notes_controller.rb`を開き、以下のコードを入力してください。
```
vim app/controllers/notes_controller.rb
```
```Ruby
class NotesController < ApplicationController
  def new
    @note = Note.new
  end
end
```
>### コード解説<br>
新しいアクションを作成する時には以下のように入力します。
```
def アクション名
  処理
end
```
また下記のように記述することによって、モデルオブジェクトを生成する事ができます。つまり、「新しいモデル(ノート)を作るよん！」ってことです。この任意の変数はビューでフォームを作る時に使います。
```
任意の変数 = モデル名.new
```

ではこの変数を用いてビューでフォームを作りましょう！<br>
`vim`で`new.html.erb`を新規作成し、以下のコードを入力してください。
```
vim app/views/notes/new.html.erb
```
>コントローラのアクション名とビューのファイル名は連携しています。これもRailsの規則の一つです。ビューのファイル名はアクション名.html.erbにしましょう。

```css
<h1>New Note</h1>

<%= form_for(@note) do |f| %>
  <h3><%= f.label :date %></h3>
  <%= f.date_select :date %>

  <h3><%= f.label :title %></h3>
  <%= f.text_field :title, class: "form-control"%>

  <h3><%= f.label :body %></h3>
  <%= f.text_area :body %>

  <br>
  <%= f.submit "作成" %>
<% end %>
```

>### コード解説<br>
コントローラで作成したモデルオブジェクト(@note)を用いて新しく入力フォームを作成するためには以下のように記述します。
```
<%= form_for(モデルオブジェクト) do |f| %>
 ...
<% end %>
```
次にNoteモデル内の各々のカラム(date,title,body)のラベルと入力フィールドを入力しています。
```
<%= f.入力フィールド :カラム名 %>
```
入力フィールドの一覧は以下の表を参照してください。<br>
```
<%= f.submit "作成" %>
```
これによって新しいボタンを作成し、ノートを登録することができるようになります。

| 入力フィールド | 内容 | 入力フィールド | 内容 |
|:--------------|:----|:--------------|:----|
| check_box | チェックボックス | select | 選択ボックス |
| radio_button | ラジオボックス | email_field | メールアドレス入力ボックス |
| text_area | テキストエリア | number_field | 数値入力ボックス |
| password_field | パスワード入力ボックス | telephone_field | 電話番号入力ボックス |
| hidden_field | 隠しフィールド | URL入力ボックス | url_field |
| label | ラベル |日時選択ボックス | datetime_select |
| text_field | テキストボックス | date_select | 日付選択ボックス |
| file_field | ファイル選択ボックス | time_select | 時間選択ボックス |


それではこのフォームを確認してみましょう！
ターミナル上で以下のコードを入力し、Railsサーバーを起動しましょう。
*catalengineer2014ディレクトリ内にいること
```
rails s
```
その後にブラウザを開いて以下のURLを入力してください。
```
http://0.0.0.0:3000/notes/new
```

![](https://github.com/Catal/Lessons/blob/master/lesson-3/images/routing_error.jpg)
ここでルーティングエラーが... これは/notes/newってどこにあるの？と戸惑っています。なので、ルーティングをして場所を教えて上げましょう。`routes.rb`ファイルを編集します。
```
vim config/routes.rb
```
```ruby
Rails.application.routes.draw do
  /*以下の一行を追加*/
  resources :notes
  ....
```
簡単ですね！それでは実際にルーティングを確認してみましょう。ターミナル上で以下のコマンドを入力してください。
```
rake routes
```
>実行結果
```
   Prefix Verb   URI Pattern               Controller#Action
    notes GET    /notes(.:format)          notes#index
          POST   /notes(.:format)          notes#create
 new_note GET    /notes/new(.:format)      notes#new
edit_note GET    /notes/:id/edit(.:format) notes#edit
     note GET    /notes/:id(.:format)      notes#show
          PATCH  /notes/:id(.:format)      notes#update
          PUT    /notes/:id(.:format)      notes#update
          DELETE /notes/:id(.:format)      notes#destroy
```
`routes.rb`に一行を加えるだけで全てのアクションのルーティングをおこなってくれます！便利ですね。<br>
それでは再度`http://0.0.0.0:3000/notes/new`にアクセスしてみると....
![](https://github.com/Catal/Lessons/blob/master/lesson-3/images/new_html.jpg)
フォームができました！

### createアクションの実装
上記のフォームで`作成`を押すと、createアクションがない！と怒られてしまいますね。これはフォームに記述した内容をデータベースに保存する(create)アクションを作成してないからです。
![](https://github.com/Catal/Lessons/blob/master/lesson-3/images/new_error.jpg)
それではcreate アクションを作成しましょう。`vim`で`notes_controller.rb`を開き、以下のコードを入力してください。
```
vim app/controllers/notes_controller.rb
```
```Ruby
class NotesController < ApplicationController
  def new
    @note = Note.new
  end

  /*以下を追加*/
  def create
    @note = Note.new(note_params)
    if @note.save
      redirect_to @note
    else
      render :new
    end
  end

  def note_params
    params.require(:note).permit(:title, :body, :date)
  end

end
```
>### コード解説<br>
createアクションによりデータベースに保存する場合にはstrong_parameterを設定しなければなりません。strong_parametersとは簡単に言えば、"このモデル(note)のこれらのカラム(title, body, date)はデータベースに保存してください！"というような命令です。
```
def create
  @note = Note.new(note_params)
  ...
end
>
/*Strong Parameterの設定*/
def note_params
  params.require(:note).permit(:title, :body, :date)
end
```
@noteの保存が成功したら入力内容を表示する、保存に失敗したらnewアクションのフォームを表示するというコードを書いています。
```
def create
 ...
 if @note.save
   redirect_to @note
 else
   render :new
 end
end
```

それではRailsサーバーを起動しましょう！
```
rails s
```
その後にブラウザを開いて以下のURLを入力してください。
```
http://0.0.0.0:3000/notes/new
```
適当に各項目を入力して`作成`ボタンを押すと...
![](https://github.com/Catal/Lessons/blob/master/lesson-3/images/insert.jpg)
![](https://github.com/Catal/Lessons/blob/master/lesson-3/images/create_error.jpg)
エラーが出ましたね！showアクションがないと怒られました。でもこれはオッケーです。先ほどcreateアクションを作成した時に、保存に成功したら入力内容を表示するとコードを書きましたね！そこで、"保存できたけど、表示できないですよ！"と表示するアクション(show)がないと言っているのです！これは次のindex/show講義で行います！<br><br>

お疲れ様でした！
