## データの表示とは？
データの表示には２通りあります。今まで作成したデータを全て表示する(index), または1つずつ表示していく(show)。今回は以下のページのようなものを作成して行きます。

http://sensenote.herokuapp.com/notes/7 (show) <br>
http://sensenote.herokuapp.com/notes (index)

**項目内容**<br>
1. [showアクションの実装]()<br>
2. [indexアクションの実装]()<br>
***
まずはターミナルを開いてrailsプロジェクトの`catalengineer2014`ディレクトリに移動しましょう。
```
cd ~/Desktop/catalengineer2014
```
### showアクションの実装
showアクションによって１つのノートの詳細(入力した内容)が見れるようになります。
`vim`で`notes_controller.rb`を開き、以下のコードを追加入力してください。
```
vim app/controller/notes_controller.rb
```
```Ruby
class NotesController < ApplicationController
  ...
  def show
    @note = Note.find(params[:id])
  end
end
```
>### コード解説<br>
データベースに保存されたものを検索するときには`find`を用います。そして`params[:id]`は渡されたidを示しています。データベースに保存する時には必ずidが入っており、そのidを指定することによってそのテーブルの内容を表示させることが出来るのです。つまり今@noteにはdate,title,そしてbodyが

Notesテーブル

| id | date | title | body |
|:--------------|:----|:---|:---|
| 1 | 2014/10/2 | こんにちは | やっほーーー！ |
| 2 | 2014/10/6 | 思い出 | 伊豆、超楽しかったー！ |
| 3 | 2014/10/22 | 宿題 | やばい、終わらない |

それではこれらを表示させるビューを作成しましょう。ターミナル上でshow.html.erbを作成して以下を記述してください。
```
vim app/views/notes/show.html.erb
```
```css
<h3>Title</h3>
<%= @note.title %>

<h3>Date</h3>
<%= @note.date %>

<h3>Body</h3>
<%= @note.body.html_safe %>

<br>
<%= link_to 'Back', notes_path %>
```