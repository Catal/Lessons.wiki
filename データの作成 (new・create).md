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
```Ruby
class NotesController < ApplicationController
  def new
    @note = Note.new
  end
end
```
>### コード解説<br>
新しいアクションを作成する時には以下のように入力します。
```
def アクション名
  処理
end
```
また下記のように記述することによって、モデルオブジェクトを生成する事ができます。つまり、「新しいモデル(ノート)を作るよん！」ってことです。この任意の変数はビューでフォームを作る時に使います。
```
任意の変数 = モデル名.new
```

ではこの変数を用いてビューでフォームを作りましょう！<br>
`vim`で`new.html.erb`を新規作成し、以下のコードを入力してください。
>コントローラのアクション名とビューのファイル名は連携しています。これもRailsの規則の一つです。ビューのファイル名はアクション名.html.erbにしましょう。

```
vim app/views/notes/new.html.erb
```
```css
<%= form_for(@note) do |f| %>
  <h3><%= f.label :date %></h3>
  <%= f.date_field :date %>

  <h3><%= f.label :title %></h3>
  <%= f.text_field :title, class: "form-control"%>

  <h3><%= f.label :body %></h3>
  <%= f.text_area:body %>
<% end %>
```

>### コード解説<br>
コントローラで作成したモデルオブジェクト(@note)を用いて新しく入力フォームを作成するためには以下のように記述します。
```
<%= form_for(モデルオブジェクト) do |f| %>
 ...
<% end %>
```
次にNoteモデル内の各々のカラム(date,title,body)のラベルと入力フィールドを入力しています。
```
<%= f.入力フィールド :カラム名 %>
```
入力フィールドには以下があります。
| 入力フィールド | 内容 |
|:-------------:|:---:|
|  |  |
|  |  |
|  |  |
|  |  |


フォームを生成(form_for/form_tag)
チェックボックス(check_box)
ラジオボックス(radio_button)
テキストエリア(text_area)
パスワード入力ボックス(password_field)
隠しフィールド(hidden_field)
ラベル(label)
テキストボックス(text_field)
ファイル選択ボックス(file_field)
選択ボックス(select)
配列・ハッシュから選択肢を生成(options_for_select)
配列・ハッシュから作成した選択肢をグループ化(grouped_options_for_select)
グループ分けされた選択肢を生成(option_groups_from_collection_for_select)
データベースから動的に選択肢を生成(options_from_collection_for_select)
データベースの情報を元に選択しを生成(collection_select)
選択ボックスをグループ化(grouped_collection_select)
メールアドレス入力ボックス(email_field)
数値入力ボックス(number_field)
範囲選択バー(range_field)
検索ボックス(search_field)
電話番号入力ボックス(telephone_field)
URL入力ボックス(url_field)
サブミットボタン(submit)
日時選択ボックス(datetime_select)
モデルを固定してフォームを生成(fields_for)
フォームの要素をグループ化(field_set_tag)
ボタンを生成(button)
画像サブミットボタン(image_submit_tag)
色の入力欄(color_field)
日付の入力欄(date_field)
日時の入力欄(datetime_field)
ローカル日時の入力欄(datetime_local_field)
月の入力欄(month_field)
時間の入力欄(time_field)
週の入力欄(week_field)
日付選択ボックス(date_select)
時間選択ボックス(time_select)