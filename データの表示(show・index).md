## データの表示とは？
データの表示には２通りあります。今まで作成したデータを全て表示する(index), または1つずつ表示していく(show)。今回は以下のページのようなものを作成して行きます。

http://sensenote.herokuapp.com/notes/7 (show) <br>
http://sensenote.herokuapp.com/notes (index)

**項目内容**<br>
1. [showアクションの実装](https://github.com/Catal/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E8%A1%A8%E7%A4%BA(show%E3%83%BBindex)#show%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A3%85)<br>
2. [indexアクションの実装](https://github.com/Catal/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E8%A1%A8%E7%A4%BA%28show%E3%83%BBindex%29/_edit#index%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A3%85)<br>
***
まずはターミナルを開いてrailsプロジェクトの`catalengineer2014`ディレクトリに移動しましょう。
```
cd ~/Desktop/catalengineer2014
```
### showアクションの実装
showアクションによって１つのノートの詳細(入力した内容)が見れるようになります。
`vim`で`notes_controller.rb`を開き、以下のコードを追加入力してください。
```
vim app/controllers/notes_controller.rb
```
```Ruby
class NotesController < ApplicationController
  def show
    @note = Note.find(params[:id])
  end

  ...

end
```
>### コード解説<br>
データベースに保存されたものを検索するときには`find`を用います。そして`params[:id]`は渡されたidを示しています。データベースに保存する時には必ずidが入っており、そのidを指定することによってそのテーブルの内容を表示させることが出来るのです。つまり今@noteにはdate,title,そしてbodyが格納されています。

Notesテーブル

| id | date | title | body |
|:--------------|:----|:---|:---|
| 1 | 2014/10/2 | こんにちは | やっほーーー！ |
| 2 | 2014/10/6 | 思い出 | 伊豆、超楽しかったー！ |
| 3 | 2014/10/22 | 宿題 | やばい、終わらない |

そんな@noteを表示させるビューを作成しましょう。ターミナル上でshow.html.erbを作成して以下を記述してください。
```
vim app/views/notes/show.html.erb
```
```css
<h3>Title</h3>
<%= @note.title %>

<h3>Date</h3>
<%= @note.date.strftime('%Y-%m-%d') %>

<h3>Body</h3>
<%= @note.body.html_safe %>

<br>
```

>コード解説
以下のようにNoteモデルのカラム名を指定する事によって、各々のカラムの内容が表示されます。
```
<%= @note.カラム名 %>
```
@note.body.html_safeの`html_safe`はHTML特殊文字のエスケープを行わない場合に使います。詳細は[HTML特殊文字のエスケープ](http://www.rubylife.jp/rails/template/index7.html)<br>
@note.date.strftime('%Y-%m-%d')の`strftime('%Y-%m-%d')`は年-月-日のみを表示させるために用いています。*これを書かなければ、時間も表示されてしまう。ex. `2014-10-14 00:00:00 UTC`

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
![](https://github.com/Catal/Lessons/blob/master/lesson-3/images/show_html.jpg)
表示されましたね！これは正しくデータベースに保存され、その内容が表示できたということです。<br>
ちなみにURLを見てみると、
````
http://0.0.0.0:3000/notes/1
```
と書いてありますね。この`1`がidです！ようするに、コントローラでは以下のように定義しています。
```
@note = Note.find(params[:id])  =>  @note = Note.find(1)
```

### indexアクションの実装
最後にindexを追加しましょう！indexはあるテーブルの全てのデータベースの内容を一覧表示するためのアクションです。<br>
早速コードを書いて行きましょう。
`vim`で`notes_controller.rb`を開き、以下のコードを追加入力してください。
```
vim app/controllers/notes_controller.rb
```
```Ruby
class NotesController < ApplicationController
  def index
    @notes = Note.all
  end

  ...

end
```
>### コード解説 <br>
あるモデルのデータベースの全てのデータを取り出したい場合は以下のように定義します。
```
任意の変数 = モデル.all
```
つまり@notesにはNoteデータベースの全ての情報が配列として格納されています。

それではこれらを全て表示させるビューを作成しましょう。ターミナル上でindex.html.erbを作成して以下を記述してください。
```
vim app/views/notes/index.html.erb
```
```css
<h1>Listing Notes</h1>

<table>
  <thead>
    <tr>
      <th>Id</th>
      <th>date</th>
      <th>title</th>
      <th>body</th>
      <th></th>
    </tr>
  </thead>

  <tbody>
    <% @notes.each do |note| %>
      <tr>
        <td><%= note.id %></td>
        <td><%= note.date.strftime('%Y-%m-%d') %></td>
        <td><%= note.title %></td>
        <td><%= note.body.html_safe %></td>
        <td><%= link_to 'Show', note_path(note.id) %></td>
      </tr>
    <% end %>
  </tbody>
</table>

<%= link_to 'New', new_note_path %>
```

>###コード解説
今回はテーブルを作成して一覧表示してみました。下記のように記述することによって、`@notes`の全ての情報の配列を要素ごとに`note`として取り出し、各々のカラムに入っているデータを表示しているのです。for文と同じメカニズムですね。
```
<% @notes.each do |note| %>
...
<% end %>
```
次にこれはなんぞやと思うかもしれませんが、これはリンク先を貼っているだけです。
```
<%= link_to 'Show', note_path(note.id) %>
<%= link_to 'New', new_note_path %>
```
`rake routes`の結果を見てみると...
```
  note GET    /notes/:id(.:format)      notes#show
  new_note GET    /notes/new(.:format)      notes#new
```
とのルーティングとなっているので、左の`パス名_path`でリンクを貼る事が出来ます。showは`id`を必要としているので、`note_path(note.id)`のように`id`も入れます。

それではRailsサーバーを起動しましょう！
```
rails s
```
その後にブラウザを開いて以下のURLを入力してください。
```
http://0.0.0.0:3000/notes
```
![](https://github.com/Catal/Lessons/blob/master/lesson-3/images/index-html.jpg)
一覧表示が表として表示できましたね！<br><br>


お疲れ様です！
