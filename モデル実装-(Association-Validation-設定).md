## モデル実装(Association Validation 設定)
モデルはMVCの中でデータベースとやりとりをする箇所であると[MVC説明](https://github.com/CatalEngineer03/Lessons/wiki/MVC%E8%AA%AC%E6%98%8E)で紹介しました。本項目では、sensenoteを例に、associationやvalidationを設定することでモデルを実装していきたいと思います。

**項目内容**<br>
1. [Association]()<br>
2. [Validation]()<br>
3. [設定]()
***

## Association
### associationのタイプ
前回の授業では、associationの種類にhasOne, hasMany, HBTMといったものがあると紹介しました。実際にこのような関係性をテーブル同士で持たせるためには、以下の様な文言を各モデルに対して、各関係性ごとに記述する必要があります。
* belongs_to
* has_one
* has_many
* has_many :through
* has_one :through
* has_and_belongs_to_many

まず簡単な一対一の関係を示すhas_oneとbelongs_toを実装してきましょう。sensenoteにはuserとprofileの間にこの関係があることがわかります。userは一つのprofileを持ち、profileは一人のuserに対して割り当てられています。<br>
この関係性を実装するために、まず第六回の講義のscaffoldで作成したプロジェクトをもとに、[第五回講座のDevise導入](https://github.com/CatalEngineer03/Lessons/wiki/%E8%AA%8D%E8%A8%BC%E6%A9%9F%E8%83%BDDevise%E3%81%AE%E5%B0%8E%E5%85%A5)で行ったように、Usersテーブルをdeviseを用いて実装しましょう！<br><br>
実装が終わったら、今現在DBにあるテーブルを確認してみましょう。確認の仕方は、まずプロジェクトのディレクトリの中に自分がいるかどうか確認し
```
rails c
```
と入力してください。以下の様になると思います。
![rails console]()
これはrails consoleというものが起動している状態です。これについては、今回の講義の次の項目で詳しい説明をしたいと思います。<br>
この状態で
```
ActiveRecord::Base.connection.tables
```
と入力してください。以下の様な出力が出てくると思います。
![tables]()
これはそのプロジェクトに存在するテーブルの名前の一覧になります。Usersテーブルができているのが確認できたら、
```
exit
```
と入力し、consoleを閉じましょう。<br>
次にprofileとuserをつなげる外部キーというものを設定します。外部キーとは、前回のデータベースの授業の図でもあった、"関係しているデータベースの名前_id"で表せるカラムのことです。profileとuserがhas_oneの関係である場合、profileテーブルにはuser_idが必要になってきますよね！それでは[Scaffoldコマンド](https://github.com/CatalEngineer03/Lessons/wiki/Scaffold%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)で行ったように、profileテーブルにuser_idカラムをinteger型で追加してみましょう！<br><br>

いよいよprofileとuserのassociationの設定をモデルファイルを編集して行います。<br>
user has one profileを設定したい場合、appディレクトリの下のmodelsディレクトリにあるuser.rbを以下の様に編集します。
![user has one profile]()
```
has_one :profile
```
という文言が追加されたかと思います。associationを設定する場合、このように、上の方でリストアップした関係性を示す文言、半角スペース、:をつけた関係性を持つモデルの名前といったように記述します。<br>
同様に、user belongsTo one profileの場合は、user.rbがある同じディレクトリ内のprofile.rbを以下の様に編集します。
![profile belongsTo one profile]()
こちらも
```
belongs_to :user
```
という様に関係性を記述しました。<br>
これでuserとprofileの間の関係性は実装できました。has_manyの関係性を持つテーブル同士の場合も、設定としてはhas_oneの関係性を持つテーブルとほぼ同様で、モデルに関係性を記述する場合、has_oneではなく、has_manyと記述するだけになります。<br><br>

それでは次は多対多の関係を実装していきたいと思います。<br>
多対多の関係では、中間テーブルというものが必要になってきます。第二回の講義の[モデル&コントローラ＆ビュー作成](https://github.com/CatalEngineer03/Lessons/wiki/%E3%83%A2%E3%83%87%E3%83%AB&%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%EF%BC%86%E3%83%93%E3%83%A5%E3%83%BC%E4%BD%9C%E6%88%90-(rails-generate-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89))で取り扱ったモデル作成を例に、この中間テーブルを作ってみましょう。 


## Validation
掲示板などのサイトやSNSなどを使う場合、テキストボックスに何かしらを入力し、送信ボタン等を押す機会があるかと思います。<br>
このように、ユーザがウェブアプリケーションに対して何かしらのアクションをとる時、その一つの手段として入力フォームというものがあります。<br>
この入力フォームに対して不備がないか、またサイトの機能を脅かしてしまうような入力を監視してくれるのが、このvalidationという機能になります。

* presence
* uniqueness
* length
* format
* numericality
* inclusion
* exclusion

## 設定