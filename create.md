## createとは
データを作成して保存をしたい場合、Createアクションを用います。<br>
http://sensenote.herokuapp.com/notes/new<br>
上記のベージのように新しいノートを作成したい場合、Createアクションが必要となってきます。本講義ではこの新しくノートを作成するための実装を行います。<br>

**項目内容**<br>
1. コントローラの実装<br>
コントローラによって「新しくノートを作るよ！」と宣言します。<br>
それではターミナルを開いてrailsプロジェクトのcatalengineer2014ディレクトリに移動しましょう。
```
cd catalengineer2014
```
次にコントローラを編集します。以下のコードを入力してください。
```
vim app/controller/notes_controller.rb
```
```ruby
/*notes_controller内に以下を記述*/
class NotesController < ApplicationController
  def new
    @note = Note.new
  end

  def create
    @note = Note.new(note_params)
    @note.date = DateTime.now
    respond_to do |format|
      if @note.save
        format.html { redirect_to @note, notice: 'ノートが作成されました。' }
        format.json { render :show, status: :created, location: @note }
      else
        format.html { render :new }
        format.json { render json: @note.errors, status: :unprocessable_entity }
      end
    end
  end
```
2. ビューの実装