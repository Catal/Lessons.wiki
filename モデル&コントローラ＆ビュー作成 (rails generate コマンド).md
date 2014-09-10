**項目内容**<br>
1. [モデル作成](https://github.com/CatalEngineer03/Lessons/wiki/%E3%83%A2%E3%83%87%E3%83%AB&%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%EF%BC%86%E3%83%93%E3%83%A5%E3%83%BC%E4%BD%9C%E6%88%90-(rails-generate-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)#%E3%83%A2%E3%83%87%E3%83%AB%E4%BD%9C%E6%88%90)<br>
2. [コントローラ作成](https://github.com/CatalEngineer03/Lessons/wiki/%E3%83%A2%E3%83%87%E3%83%AB&%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%EF%BC%86%E3%83%93%E3%83%A5%E3%83%BC%E4%BD%9C%E6%88%90-(rails-generate-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)#%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%E4%BD%9C%E6%88%90)<br>
3. [ビュー作成](https://github.com/CatalEngineer03/Lessons/wiki/%E3%83%A2%E3%83%87%E3%83%AB&%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%EF%BC%86%E3%83%93%E3%83%A5%E3%83%BC%E4%BD%9C%E6%88%90-(rails-generate-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)#%E3%83%93%E3%83%A5%E3%83%BC%E4%BD%9C%E6%88%90)<br>
***

## モデル作成
では早速モデルを作成してみましょう。<br>
今回は全てを理解することがとても難しいと思うので、コマンドを打って以下の画像と一緒の結果が出ればひとまずOK!です。<br>
まずSenseNoteの醍醐味である、ノートを作成したいですね！その場合にはこのノートのタイトル(title)、入力内容(body)、、日付(date)、が必要になってきます。というわけで、Noteという名前のモデルを作成します。<br>
ターミナルで以下のコードを入力してください。
```ruby
rails generate model Note title:string body:string date:datetime
```

## コントローラ作成

## ビュー作成