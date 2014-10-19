## データの更新とは？
http://sensenote.herokuapp.com/notes<br>
上のページに表示される前回作成したノートの内容を編集したい場合、edit・updateアクションが必要となってきます。本講義では作成したノートを更新するための機能実装を行います。<br>

**項目内容**<br>
1. [editアクションの実装](https://github.com/CatalEngineer03/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%9B%B4%E6%96%B0(edit%E3%83%BBupdate)#edit%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A3%85)<br>
2. [index画面からedit画面に飛ぶ](https://github.com/CatalEngineer03/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%9B%B4%E6%96%B0(edit%E3%83%BBupdate)#index%E7%94%BB%E9%9D%A2%E3%81%8B%E3%82%89edit%E7%94%BB%E9%9D%A2%E3%81%AB%E9%A3%9B%E3%81%B6)<br>
3. [updateアクションの実装](https://github.com/CatalEngineer03/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%9B%B4%E6%96%B0(edit%E3%83%BBupdate)#update%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A3%85)<br>

***

今回もターミナルを開いてrailsプロジェクトの`catalengineer2014`ディレクトリに移動しましょう。
```
cd ~/Desktop/catalengineer2014
```
### editアクションの実装
editアクションによって作成したノートの内容を編集するためのフォームを作る事ができます。まずはコントローラの設定から見ていきます。<br>

`vim`で前回作成した`notes_controller.rb`を開き、以下のコードを追記してください。
```
vim app/controller/notes_controller.rb
```
```Ruby
def edit
  @note = Note.find(params[:id])
end

```
>### コード解説<br>
今回は保存されたノートの情報を編集するので、findを使って編集したいノートのidから情報を取得します。
idはパラメータで渡されているので、以下の様に書かれます。
```
任意の変数 = モデル名.find(params[:id])
```

ではこの変数を用いてビューでフォームを作りましょう！<br>
`vim`で`edit.html.erb`を新規作成し、以下のコードを入力してください。
```
vim app/views/notes/edit.html.erb
```

```css
<h1>New Note</h1>

<%= form_for(@note) do |f| %>
  <h3><%= f.label :date %></h3>
  <%# DateTime.now.strftime('%Y-%m-%d') %>
  <%= f.date_select :date %>

  <h3><%= f.label :title %></h3>
  <%= f.text_field :title, class: "form-control"%>

  <h3><%= f.label :body %></h3>
  <%= f.text_area :body %>

  <br>
  <%= f.submit "更新" %>
<% end %>
```

>### コード解説<br>
データの作成の時に作った入力フォームとほぼ同じになってます。<br>
データを編集する場合には、同じような方法で、今回はコントローラで取得したモデルオブジェクト(@note)を用いて入力フォームを作成します。<br>
```
<%= form_for(モデルオブジェクト) do |f| %>
 ...
<% end %>
```
次にNoteモデル内の各々のカラム(date,title,body)のラベルと入力フィールドを入力しています。
```
<%= f.入力フィールド :カラム名 %>
```
また、新しいボタンを作成し、ノートを更新できるようにします。
```
<%= f.submit "更新" %>
```

### index画面からedit画面に飛ぶ
今のままではedit画面を実装しただけなので、どのノートを編集するのか、という導線がまだ作られていません。<br>
一つの実装方法として、indexはノート一覧なので、ここからそれぞれのノートを編集できるようになると便利だと思います。<br>
そのためには、前回も使った`link_to`を使って、indexのページにそれぞれのノートを編集するページに飛べるようなリンクを作ってあげましょう！<br><br>

indexのページでリンクを表示させるようにするので、index.html.erbを編集しましょう！<br>
データの表示をするためのリンクを表示させるための行
```Ruby
  <td><%= link_to 'Show', note %></td>
```
というのがあると思うので、その下に以下の様に追記してみましょう！
```Ruby
  <td><%= link_to 'Edit', edit_note_path(note) %></td>
```
>### コード解説<br>
前回の講義で
```Ruby
  <td><%= link_to 'Show', note_path(note.id) %></td>
```
という様に表示の際にリンクを実装したと思います。<br>
その際に、`note_path`のパラメータとして`note.id`と書く事によって、idを指定したかと思います。<br>
この`link_to`のパスを指定する際のパラメータは、モデルオブジェクトを指定すると、主キーであるidを自動で利用してくれるという機能があります。どちらの方法でも書けるので、参考程度に覚えておきましょう！<br>
idカラムを使うことを明示しない場合の書き方
```Ruby
  edit_note_path(note)
```

それではこのフォームを確認してみましょう！
ターミナル上で以下のコードを入力し、Railsサーバーを起動しましょう。
*catalengineer2014ディレクトリ内にいること
```
rails s
```
その後にブラウザを開いて以下のURLを入力してください。
```
http://0.0.0.0:3000/notes
```
それぞれのノートのShowの横にEditというのが追加されていて、これをクリックすると、更新用のフォームページに飛ぶのが確認できるかと思います。<br>
しかしまだノートの変更内容を記録するためのアクションが追加されていないので、更新ボタンをクリックしても、<br>
The action 'update' could not be found for NotesController<br>
というエラーが出てきてしまう様になっています。<br>
エラーを解消して、ノートを更新するために、次はupdateアクションを実装しましょう。

### updateアクションの実装
全体的なノート更新の流れとしては、editで作ったフォームで更新情報を入力して、更新ボタンをクリックしたらupdateアクションを実行してノートの更新を行う、という様になるので、次はupdateアクションを実装しましょう。<br>
`notes_controller.rb`を開いて以下のアクションを追加しましょう！

```Ruby
def update
  @note = Note.find(params[:id])
  if @note.update(note_params)
    redirect_to @note
  else
    render :edit
  end
end
```
>### コード解説<br>
createアクションを作った時と少し似ていることに気づくかと思います。<br>
違いとしては、まず
```Ruby
  @note = Note.find(params[:id])
```
が`Note.new(note_params)`ではなく、`Note.find(params[:id])`になっているということがわかります。<br>
新しくデータを作る場合はnewを使って新たなデータを持ったモデルオブジェクトを作成することが必要となりますが、今回は元々存在するデータの更新となるので、findを使って、既存のデータを持ったモデルオブジェクトを呼び出しています。<br>
`Note.find(params[:id])`とすることによって、Noteのあるidを持ったデータを使ってオブジェクトを呼び出すという処理になります。<br>
次に下の箇所が異なっていることが分かるかと思います。
```Ruby
  @note.update(note_params)
```
新たにデータを作成する場合は、`@note.save`となっていましたが、データの更新の際は`@note.update(note_params)`という様に書きます。<br>
`note_params`は前回の授業で出てきたものと同じで、更新するカラムの指定を行います。<br>
ここまで来たら無事edit・updateアクションの実装が完了したことになります。<br>

それではRailsサーバーを起動しましょう！
```
rails s
```
その後にブラウザを開いて以下のURLを入力してください。
```
http://0.0.0.0:3000/notes
```
それぞれのノートのEditリンクをクリックすると、編集用フォームに飛ぶと思います。<br>
そこで更新内容を記入し、更新のボタンをクリックすると、編集後の表示画面へと飛びます。<br><br>

これで自由にノートの編集が行えるような環境が整いました！<br>
次はデータの削除のアクションを実装してみたいと思います！お疲れ様でした！