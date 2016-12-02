## キャタルエンジニア講座4回目：Ruby on Rails データの更新・削除
### 自宅学習
* [データの更新(edit・update)](https://github.com/Catal/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%9B%B4%E6%96%B0(edit%E3%83%BBupdate))
* [データの削除(destroy)](https://github.com/Catal/Lessons/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%89%8A%E9%99%A4(destroy))

### この講座の目的
- edit, update, destroyメソッドの追加ができるようになる
- MVCでどのようにデータが連携しているか把握する（編集、削除について）

### 講座課題
Group,Profileモデルのedit, update, destroyを自宅学習で実装したNoteモデルのedit, update, destroyを参考にして作成してください。<br>


### 補講

第3回、第4回と実際にゼロから、コントローラー、ビュー、ルーティングを作成をしてきましたが、これらの作成を自動で行ってくれるコマンドもrailsは用意してくれています。もし時間があるようであれば、新しく```rails new rails-controler-sample```などとして、新しくこのコマンドを試してみても良いでしょう。

#### モデルの作成（復習）

```ruby
rails generate model Note title:string body:string date:datetime
```
モデルを作ったらrake db:migrateでデータベースを作成しましょう。
```ruby
rake db:migrate
```

#### コントローラ&ビュー作成
```ruby
rails generate controller Notes
```
```ruby
/*出力結果*/
create  app/controllers/notes_controller.rb
invoke  erb
create  app/views/notes
invoke  test_unit
create  test/controllers/notes_controller_test.rb
invoke  helper
create  app/helpers/notes_helper.rb
invoke  test_unit
create  test/helpers/notes_helper_test.rb
invoke  assets
invoke  coffee
create  app/assets/javascripts/notes.js.coffee
invoke  scss
create  app/assets/stylesheets/notes.css.scss
```
> 
### コード解説
```
rails generate controller 名前
```
モデルを作成する時は単数系でしたが、コントローラーを作成する時はNotes(*複数形)とすることを注意してください。コントローラを作成する時は必ずモデル名の複数形にしてください。これはRailsの規則の一つです。<br>
このコマンドを実行することで、<br>
app/controllers/notes_controller.rb    :コントローラ<br>
app/views/notes                        :ビューのディレクトリ<br>
app/assets/javascripts/notes.js.coffee :Javascriptファイル<br>
app/assets/stylesheets/notes.css.scss  :Stylesheeetファイル<br>
を作成してくれます。
