**項目内容**<br>
1. [Railsアプリケーション作成](https://github.com/Catal/Lessons/wiki/%E3%83%A2%E3%83%87%E3%83%AB&%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%EF%BC%86%E3%83%93%E3%83%A5%E3%83%BC%E4%BD%9C%E6%88%90-(rails-generate-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)#rails%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E4%BD%9C%E6%88%90)<br>
2. [ScaffoldコマンドでM(=モデル)、V(=ビュー)、C(=コントローラ)を作成する](https://github.com/Catal/Lessons/wiki/%E3%83%A2%E3%83%87%E3%83%AB&%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%EF%BC%86%E3%83%93%E3%83%A5%E3%83%BC%E4%BD%9C%E6%88%90-(rails-Scaffold%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)#scaffold%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%A7m%E3%83%A2%E3%83%87%E3%83%ABv%E3%83%93%E3%83%A5%E3%83%BCc%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B)<br>


***
## Railsアプリケーション作成
Railsで何かを作る際はプロジェクトが一つ必要となってきます。デスクトップ上にRailsのプロジェクトを作成しましょう。<br>
ターミナルで以下のコードを入力してください。
```
cd ~/Desktop/
```
```ruby
rails new catalengineer2014
```
```ruby
出力結果
create  README.rdoc
create  Rakefile
create  config.ru
create  .gitignore
create  Gemfile
...
```
>
### コード解説
```
rails new アプリケーション名
```
を実行することによって、Railsアプリケーションに必要不可欠なフォルダやファイルを生成してくれます。


## ScaffoldコマンドでM(=モデル)、V(=ビュー)、C(=コントローラ)を作成する
Railsアプリケーションを作成したあとは、MVCを作成してみましょう。

今回はScaffoldというコマンドを使って、MVCを一気に作成します。このScaffoldコマンドについては、後々もう一度復習します。
現時点ではコマンドを打って出力された結果が正しければひとまずOK!です。<br>

まずSenseNoteの醍醐味である、ノートを作成したいですね！<br>
[ノートの新規作成](https://sensenote.herokuapp.com/notes/new)<br>
このページを作る場合にはこのノートのタイトル(title)、入力内容(body)、日付(date)、が必要になってきます。というわけで、Noteという名前でMVCを作成します。<br>
`cd catalengineer2014`によりディレクトリに移動して、ターミナルで以下のコードを入力してください。
```ruby
rails generate scaffold Note title:string body:string date:datetime
```

### コード解説
```
rails generate scaffold 名前 [カラム名:型]
```
名前は任意のモデル名で今回はNoteという名前にしています。<br>
このノートというモデル（テーブル）の中に文字列型のtitle, 文字列型のbody, 日時型のdateという3つのカラムを作成しています。型に関しては以下を参考にしてください。<br>

| 型   | 内容           |
|:--------:|:-------------:|
| string   | 文字列 |
| text     | 長い文字列 |
| integer  | 整数 |
| float    | 浮動少数|
| decimal  | 精度の高い小数|
| datetime | 日時|
| timestamp| より細かい日時|
| time     | 時間|
| date     | 日付|
| binary   | バイナリデータ|
| boolean  | Boolean型|

お疲れ様でした！
