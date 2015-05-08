## データの削除とは？
[http://sensenote.herokuapp.com/notes](http://sensenote.herokuapp.com/notes)<br>
上のページに表示される作成したノートを削除したい場合、deleteアクションというものが必要になってきます。本講義では作成したノートを削除するための機能実装を行います。

**項目内容**<br>
1. [destroyアクションの実装](https://github.com/CatalEngineer03/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%89%8A%E9%99%A4(destroy)#destroy%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A3%85)<br>
2. [index画面からdestroyを実行する](https://github.com/CatalEngineer03/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%89%8A%E9%99%A4(destroy)#index%E7%94%BB%E9%9D%A2%E3%81%8B%E3%82%89delete%E3%82%92%E5%AE%9F%E8%A1%8C%E3%81%99%E3%82%8B)<br>
***

今回もまずターミナルを開いてrailsプロジェクトのcatalengineer2014ディレクトリに移動しましょう。
```
cd ~/Desktop/catalengineer2014
```
## destroyアクションの実装
deleteアクションによってノート削除をするための仕組みを作ることができます。今回もまずはコントローラから見ていきましょう。<br>
vimで前回編集した`notes_controller.rb`を開き、以下のコードを追記してください。
```
vim app/controller/notes_controller.rb
```
```Ruby
def destroy
  @note = Note.find(params[:id])
  @note.destroy
  redirect_to notes_path
end
```
> ## コード解説
> 今回は保存されているノートの情報を1つ削除するので、前回と同様に、まずfindを使って削除するノートのオブジェクトをNoteモデルのidで検索します。<br>
> 次に`@note.destroy`で取得したモデルオブジェクトの`destroy`を使うことによって、モデルオブジェクトを作るために使ったデータを削除することができます。<br>
> 最後に`redirect_to notes_path`を使うことによって、一覧のページに削除後自動的に飛び、更新された一覧を表示させることができりょうになりました。<br>

これだけでノートを削除することができます。簡単ですね！<br>
次は作ったこの仕組みを実行できるように、ノート一覧の画面からできるように実装してみましょう！

## index画面からdeleteを実行する
今のままではdeleteアクションを実装しただけなので、これをノート一覧から実行できるようにindexビューを編集してみましょう。<br>
index.html.erbのeditアクションのためのリンクを作成した下の行に
```Ruby
<td><%= link_to 'Destroy', note, method: :delete, data:{ confirm:'本当に削除していいですか？'} %></td>
```
と追記すると、Destroyと書かれたリンクがノート一覧に現れると思います。<br>
それではコードを見ていきましょう。<br>
> ## コード解説
> link_to 'Destroy', noteまではeditの時にコードを解説をしました。<br>
> method: :deleteの箇所は、HTTPメソッドという情報をやりとりする時に使うメソッドのdeleteというものを呼び出しています。<br>
> ターミナルでrake routesと打つと出てくる文字列の左側にある'GET'とか'PUT'と同じで、DELETE /notes/:id(.:format)      notes#destroyというのが今回該当しています。これを呼ぶことによって、右側に書かれている、notesのdestroyアクションが実行されるという流れになっています。<br>
> 最後のdata:{ confirm:'本当に削除していいですか？'}はリンククリック時に注意文としてポップアップを出すといった処理になります。confirm:''の''の間に好きな注意文を書いてみましょう。<br>

これでdestroyアクションの実装ができました。実際にいくつかデータを作成し、それを削除するといった流れを体験してみましょう。<br>
これでウェブアプリケーションの基本であるCRUDという仕組みが完成しました！次回はrailsの強みであるgemの使い方について学んでいきます！おつかれさまでした！