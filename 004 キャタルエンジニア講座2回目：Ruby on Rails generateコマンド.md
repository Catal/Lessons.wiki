## キャタルエンジニア講座2回目：Ruby on Rails/generateコマンド

### 自宅学習
* [SenseNote](https://github.com/CatalEngineer03/Lessons/wiki/SenseNote)
* [MVC説明](https://github.com/CatalEngineer03/Lessons/wiki/MVC%E8%AA%AC%E6%98%8E)
* [モデル&コントローラ＆ビュー作成 (rails generate コマンド)](https://github.com/CatalEngineer03/Lessons/wiki/%E3%83%A2%E3%83%87%E3%83%AB&%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%EF%BC%86%E3%83%93%E3%83%A5%E3%83%BC%E4%BD%9C%E6%88%90-(rails-generate-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89))

### 講座課題
* GroupとProfileのモデル・コントローラ・ビューの実装
SenseNoteにはグループでノートを共有する機能とユーザのプロフィールを作成できる機能があります。そのため、GroupとProfileのモデル・コントローラ・ビューが必要となってきます。以下の表を参考にして作成してください。

| テーブル名 | カラム名(型) | カラム名(型) | カラム名(型) |
|:---------:|:-------:|--------:|-------:|
| Group     | name (文字列) |||
| Profile   | name (文字列) | avatar (文字列) | user_id (整数)|

* rake db:migrate


