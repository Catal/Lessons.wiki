## モデル実装(Association Validation)
モデルはMVCの中でデータベースとやりとりをする箇所であると[MVC説明](https://github.com/Catal/Lessons/wiki/MVC%E8%AA%AC%E6%98%8E)で紹介しました。本項目では、sensenoteを例に、associationやvalidationを設定することでモデルを実装していきたいと思います。

**項目内容**<br>
1. [Association](https://github.com/Catal/Lessons/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E5%AE%9F%E8%A3%85-(Association-Validation)#association)<br>
2. [Validation](https://github.com/Catal/Lessons/wiki/%E3%83%A2%E3%83%87%E3%83%AB%E5%AE%9F%E8%A3%85-(Association-Validation)#validation)<br>
***

## Association
### associationのタイプ
前回の授業では、associationの種類にhasOne, hasMany, HABTMといったものがあると紹介しました。実際にこのような関係性をテーブル同士で持たせるためには、以下の様な文言を各モデルに対して、各関係性ごとに記述する必要があります。
* belongs_to
* has_one
* has_many
* has_many :through
* has_one :through
* has_and_belongs_to_many

まず簡単な一対一の関係を示すhas_oneとbelongs_toを実装してきましょう。sensenoteにはuserとprofileの間にこの関係があることがわかります。userは一つのprofileを持ち、profileは一人のuserに対して割り当てられています。<br>


この関係性を実装するために、まず第六回の講義のscaffoldで作成したプロジェクトをもとに、[第五回講座のDevise導入](https://github.com/Catal/Lessons/wiki/%E8%AA%8D%E8%A8%BC%E6%A9%9F%E8%83%BDDevise%E3%81%AE%E5%B0%8E%E5%85%A5)で行ったように、Usersテーブルをdeviseを用いて実装しましょう！<br><br>


実装が終わったら、今現在DBにあるテーブルを確認してみましょう。確認の仕方は、まずプロジェクトのディレクトリの中に自分がいるかどうか確認し
```
rails c
```
と入力してください。以下の様になると思います。
![rails console](https://github.com/Catal/Lessons/raw/master/lesson-8/rails_console.png)
これはrails consoleというものが起動している状態です。これについては、今回の講義の次の項目で詳しい説明をしたいと思います。<br>
この状態で
```
ActiveRecord::Base.connection.tables
```
と入力してください。以下の様な出力が出てくると思います。
![tables](https://github.com/Catal/Lessons/raw/master/lesson-8/tables.png)
これはそのプロジェクトに存在するテーブルの名前の一覧になります。Usersテーブルができているのが確認できたら、
```
exit
```
と入力し、consoleを閉じましょう。<br>
次にprofileとuserをつなげる外部キーというものを設定します。外部キーとは、前回のデータベースの授業の図でもあった、"関係しているデータベースの名前_id"で表せるカラムのことです。profileとuserがhas_oneの関係である場合、profileテーブルにはuser_idが必要になってきますよね！それでは[Scaffoldコマンド](https://github.com/Catal/Lessons/wiki/Scaffold%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89)で行ったように、profileテーブルにuser_idカラムをinteger型で追加してみましょう！<br><br>

いよいよprofileとuserのassociationの設定をモデルファイルを編集して行います。<br>
user has one profileを設定したい場合、appディレクトリの下のmodelsディレクトリにあるuser.rbを以下の様に編集します。
![user has one profile](https://github.com/Catal/Lessons/raw/master/lesson-8/user_has_one_profile.png)
```
has_one :profile
```
という文言が追加されたかと思います。associationを設定する場合、このように、上の方でリストアップした関係性を示す文言、半角スペース、:をつけた関係性を持つモデルの名前の単数系といったように記述します。<br>
同様に、user belongsTo one profileの場合は、user.rbがある同じディレクトリ内のprofile.rbを以下の様に編集します。
![profile belongsTo one profile](https://github.com/Catal/Lessons/raw/master/lesson-8/profile_belongs_to_user.png)
こちらも
```
belongs_to :user
```
という様に関係性を記述しました。<br>
これでuserとprofileの間の関係性は実装できました。has_manyの関係性を持つテーブル同士の場合も、設定としてはhas_oneの関係性を持つテーブルとほぼ同様で、モデルに関係性を記述する場合、has_oneではなく、has_manyと記述し、テーブルの名前を複数形にするだけになります。<br><br>

## Userデータの作成
ここまで `user` と `profile` の関係性を実装しましたが、そもそもデータがないと、実際の **どのユーザ**　に　**どのようなプロフィール** が関連しているのかという具体的に定義できません。
そこでまず `user` のデータをコンソールで作成することをやってみましょう。プロジェクト内で、 `rails c` と入力し、コンソールを立ち上げてください。
そこで 
```
User.create(email: "example@mail.com", password: "password")
```
と入力することで、 `email: example@mail.com` `password: password` のユーザができます。
同じ画面で
```
User.last
```
と入力して、データが作成されていることを確認してください。これで **どのユーザ** の部分ができました。

## Profileのフォームを編集
**どのユーザ** ができたら次は **どのようなプロフィール** のデータを作成するために、今度はフォームを実装して、先ほど作成したユーザに対してフォームからプロフィールを結びつけてみましょう。
まずプロフィール用のフォームを編集するために、 `app/views/profiles/_form.html.erb` をvimで開き、ファイル内に記述されている他のフォームを参考に、ユーザを選択するためのセレクトボックスを実装してみましょう。最低限各項目としては、以下のようになるかと思います。
```
<%= f.label :user %><br>
<%= f.select :user_id, User.all.map{|u| [u.email, u.id]} %>
```
これを記述することにより、登録されているユーザのemailで、プロフィールを紐付けるユーザを選択できるフォームが実装できるかと思います。今現在ユーザは先ほど作成した、emailが `example@mail.com` しかないはずなので、選択肢としてはそれが表示されます。 `rails c` でサーバを立ち上げた後、ブラウザで `localhost:3000/profiles/new` にアクセスして、新規プロフィール作成用フォームにアクセスし、実際に確認してみてください。


ビジュアル的にはこれでフォームが作れました。しかし、これだけではフォームに入力してもデータが保存されないはずです。それは、railsが悪意あるユーザから投稿される内容をフィルタリングしてくれているからです。(詳しくは、 `rails strong parameter` などでググるか、 [ここ](https://www.transnet.ne.jp/2016/05/18/rails%E5%88%9D%E5%AD%A6%E8%80%85%E3%82%B9%E3%83%88%E3%83%AD%E3%83%B3%E3%82%B0%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%83%BCcolnr/) などを見てみてください) この設定があるために、今回設定したユーザのデータはブロックされてしまっています。そこでこのデータは安全であるということをrailsに知らせてあげるために、 `strong parameter` の設定をしてみたいと思います。


`app/controllers/profiles_controller.rb` をvimで開き、下の方にある、 `def profile_params` というメソッドを見てください。
このメソッドには ```params.fetch(:profile, {})``` などといった行があるかと思います。この行を ```params.fetch(:profile, {}).permit(:user_id, :name, :avatar)``` と書き変えてください。これで `strong parameter` の設定が完了しました。

このように、新しくmodelに対してカラムを追加し、フォームから入力する形にしたい場合は、

1. そのデータを投稿するためのフォームの要素を追加する
2. strong parameterを設定する

とする設定を入れれば、新しいカラムに対応できるようになります。

## 多対多の関係の実装
それでは次は多対多(HABTM)の関係を実装していきたいと思います。<br>
多対多の関係では、中間テーブルというものが必要になってきます。今回はgroupとuserの関係を例に、この２つの間にあるassociationを実装していきます。第二回の講義の[モデル&コントローラ＆ビュー作成](https://github.com/Catal/Lessons/wiki/%E3%83%A2%E3%83%87%E3%83%AB&%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%EF%BC%86%E3%83%93%E3%83%A5%E3%83%BC%E4%BD%9C%E6%88%90-(rails-generate-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89))で取り扱ったモデル作成を例に、この中間テーブルを作ってみましょう。 groupとuserの間に存在する中間テーブルには、規約として、2つのテーブル名をつなげたものが推奨されています。また、group_idとuser_idが必要になります。よってこの中間テーブルと、それを管理するモデルを作成するためには
```
rails g model GroupUser group_id:integer user_id:integer
```
という様なコマンドを入力する必要があります。これを実際に入力し、中間テーブルのモデルを作成しつつ`rake db:migrate`を入力することでデータベースに中間テーブルを作成しましょう。<br>
この中間テーブルを作成しただけではまだassociationは実装できてはいません。それぞれのモデルに対して、このassociationを設定するための文言を記述してあげる必要があります。<br>
これらの文言はそれぞれ<br>
group.rbに
![HABTM group](https://github.com/Catal/Lessons/raw/master/lesson-8/HABTM_group.png)
user.rbに
![HABTM user](https://github.com/Catal/Lessons/raw/master/lesson-8/HABTM_user.png)
group_user.rbに
![HABTM group_user](https://github.com/Catal/Lessons/raw/master/lesson-8/HABTM_group_user.png)
の様に記述してあげれば実装できることになります。<br>
多対多はHABTMのはずなのに、has_manyとthroughという記述になっていることに気づいたと思います。Ruby on Railsでは、このように記述することによって、HABTM関係が示せる、という決まりがあります。なので、多対多を表現したい場合には、中間テーブルのモデルファイルにbelongs_to、半角スペース、:中間となっているテーブルの名前の単数系、の様な文言をテーブル毎に書いてあげる必要があります。<br>
また、中間テーブルによって結びつけられたテーブルは、has_many、半角スペース、:中間テーブルの名前の複数形と、has_many、半角スペース、:HABTMの関係を持つテーブルの複数形、コンマ、半角スペース、:through =>、半角スペース、:中間テーブルの名前の複数形といったように記述してあげる必要があります。これを記述すると、それらのテーブルはHABTMの関係になっている、という様に見なされるようになります！<br>

課題学習ではnoteとgroupのassociationを実装してみましょう！<br>


<br><br><br>

（補足情報）

ここではモデルの関係性の定義までを実施しています。モデルの関係性を定義すると、User.find(1).groupsのように関連するデータを.（ドット）でつないで取得できるようになります。しかしながら、今回の課題の中で関連したデータを登録するところはやっていません。現時点では実際に登録されたデータがないため、データを取得することはできません。

例えば、UserとProfileを関連付けるには、profilesテーブルにuser_idが保存されるようにしなくてはいけません。ただし、このデータ登録の部分は少し複雑になってくるので、実際に第二部で自分のアプリを作る際に学んでいくことを想定しています。


## Validation
掲示板などのサイトやSNSなどを使う場合、テキストボックスに何かしらを入力し、送信ボタン等を押す、という一連の動作をする機会があるかと思います。このように、ユーザがウェブアプリケーションに対して何かしらのアクションをとる時、その一つの手段として入力フォームというものがあります。<br>
この入力フォームに対して不備がないか、またサイトの機能を脅かしてしまうような入力の有無を監視してくれるのが、このvalidationという機能になります。<br>
validationはモデルファイルに決まった文言を書くことによって実装されます。以下のリストはそのvalidationで使える文言の一部です。
* presence
* uniqueness
* length
* format
* numericality
* inclusion
* exclusion

今回は例として、presenceについて取り扱っていきたいと思います。presenceはフォーム等でその項目が入力されているかどうかをチェックしてくれるvalidationの機能です。例えば、新規にnoteを作成する場合、titleは絶対何かしらを登録しておいて欲しいとします。その場合には、以下の様に記述してあげることによって、登録する時にtitleが存在しているかしていないかのチェックをし、存在しなければそれをエラーとして返してくれるようになります。
![validate presence](https://github.com/Catal/Lessons/raw/master/lesson-8/validate_presence.png)

この他にも他の登録されているデータと被りがないかチェックをしてくれるuniquenessや、入力の長さを指定できるlengthなど、様々なvalidationの種類があるのでチェックして見ましょう！
> 詳しくは[公式ドキュメント](http://guides.rubyonrails.org/active_record_validations.html)
