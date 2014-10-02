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
`vim`で`notes_controller.rb`を開き、以下のコードを入力してください。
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
