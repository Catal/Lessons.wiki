## createとは
データを作成して保存をしたい場合、Createを用います。<br>
http://sensenote.herokuapp.com/notes/new<br>
上記のベージのように新しいノートを作成したい場合、new・createアクションが必要となってきます。本講義ではこの新しくノートを作成するための実装を行います。<br>

**項目内容**<br>
1. newアクションの実装<br>
2. createアクションの実装<br>
***
まずはターミナルを開いてrailsプロジェクトの`catalengineer2014`ディレクトリに移動しましょう。
```
cd catalengineer2014
```
コントローラによって「新しくノートを作るよ！」と宣言します。以下のコードを入力してください。
```
vim app/controller/notes_controller.rb
```

`notes_controller.rb`内に以下を記述してください。

```ruby
class NotesController < ApplicationController
  def new
    @note = Note.new
  end
end
```
