## データの作成とは？
http://sensenote.herokuapp.com/notes/new<br>
上記のベージのように新しいノートを作成したい場合、new・createアクションが必要となってきます。本講義ではこの新しくノートを作成するための実装を行います。<br>

**項目内容**<br>
1. [newアクションの実装](https://github.com/CatalEngineer03/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%9C%E6%88%90-(new%E3%83%BBcreate)#new%E3%82%A2%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A3%85)<br>
2. [createアクションの実装]()<br>
***
まずはターミナルを開いてrailsプロジェクトの`catalengineer2014`ディレクトリに移動しましょう。
```
cd catalengineer2014
```
### newアクションの実装
newアクションによって新しくノートを作成するための宣言、またフォームを作る事ができます。まずは、コントローラによって「新しくノートを作るよ！」と宣言します。<br>
`vim`で`notes_controller.rb`を開き、以下のコードを入力してください。
```
vim app/controller/notes_controller.rb
```
```ruby
class NotesController < ApplicationController
  def new
    @note = Note.new
  end
end
```
>##コード解説<br>
新しいアクションを作成する時には以下のように入力します。
```
def アクション名
  処理
end
```

