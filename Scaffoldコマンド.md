## Scaffoldコマンド
前回、前々回とこれまでRuby on RailsでModelやViewやControllerを一つずつ作成してきました。それぞれのgenerateコマンドの入力や、アクションやビューの実装で時間がかかったかと思います。<br>
しかし、Ruby on Railsにはこれらを一瞬で作成してくれるコマンドあるのです！このコマンドを使うと簡単な掲示板サイトならば、ものの5分で作成することが可能になります！<br>
ぜひこのコマンドを試してみて、Ruby on Railsの力を見てみましょう！

**項目内容**<br>
1. [Scaffoldを使って爆速でMVCを作る](https://github.com/Catal/Lessons/wiki/Scaffold%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89#scaffold%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E7%88%86%E9%80%9F%E3%81%A7mvc%E3%82%92%E4%BD%9C%E3%82%8B)<br>
2. [bootswatchを適用させる](https://github.com/Catal/Lessons/wiki/Scaffold%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89#bootswatch%E3%82%92%E9%81%A9%E7%94%A8%E3%81%95%E3%81%9B%E3%82%8B)<br>
3. [テーブルにカラムを追加してみる](https://github.com/Catal/Lessons/wiki/Scaffold%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89#%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E3%81%AB%E3%82%AB%E3%83%A9%E3%83%A0%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%97%E3%81%A6%E3%81%BF%E3%82%8B)
***

### Scaffoldを使って爆速でMVCを作る
これまでは一つ一つコマンドを入力してModel、View、Controllerをそれぞれ作ってきました。しかしScaffoldを使うとコマンドを一つ入力することでMVC全てを作ってくれます！<br>
そのためにまず新しいRailsプロジェクトを作成しましょう！今回はsensenotecloneこれまでやってきた通り、ホームディレクトリで、`rails new sensenoteclone`とコマンドを入力してください。
![new project](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/sensenoteclone_new.png)
出力はこのようになるかと思います。
![new project output](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/sensenoteclone_new_output.png)
完了したら
```
cd sensenoteclone
```

でプロジェクトのディレクトリに移動し、Scaffoldコマンドを使っていきましょう！<br>
さっそくNoteのMVCを一気にScaffoldコマンドを使って作ってみます！下のようにコマンドを入力してみてください。
![note scaffold](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/scaffold_note.png)
出力はこのようになると思います。
![note scaffold output](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/note_scaffold_output.png)
これだけでNotesのMVCが完成しました！これまでやっていた作業と比べると本当に比べ物にならないぐらい爆速で実装できることができたかと思います。それぞれのファイルが正しくできているかファイルをvimで開いて確認すると良いかと思います。<br>
続けてGroupやProfileのMVCも作成していきましょう！<br>
コマンドと出力はそれぞれ以下のようになります！<br>
**Group Scaffold**
![group scaffold](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/scaffold_group.png)
**Group Scaffold出力**
![group scaffold output](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/group_scaffold_output.png)
**Profile Scaffold**
![profile scaffold](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/scaffold_profile.png)
**Profile Scaffold出力**
![profile scaffold output](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/profile_scaffold_output.png)
次に`rake db:migrate`コマンドを使ってgenerateコマンドから作成したmigrationファイルを用いてデータベースに反映させましょう！以下は実行したあとの出力です。
![rake migration file](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/migrate.png)
最後にconfigの中のroutes.rbに`root 'notes#index'`と以下のように追記します。
![routeconfig](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/routeconfig_root.png)

これでNote、Group、ProfileのMVCが実装できました！<br>
このようにRuby on Railsには便利なコマンドがたくさんあるので、調べてみると自分がやりたいことのショートカットが見つかるかもしれません！

### bootswatchを適用させる
今回はこの新しく作ったプロジェクトにbootswatchというデザインを一瞬で適用させてみたいと思います！<br>
[bootswatch](http://bootswatch.com/)は様々なデザインのセットを提供しており、どのようなデザインのサイトを作りたいかによってデザインのテンプレートを選べるような形式になっています。今回はsensenoteでも使われているlumenというデザインを使って説明していきたいと思いますが、自分が気に入ったデザインがあればこれから先のコマンドやコードでlumenというのが出てきた場合、そこを自分が気に入ったデザインの名前に置き換えれば実装できます！<br>
<br>
まずbootswatchを導入しましょう！Gemfileを編集し、
```
gem 'twitter-bootswatch-rails', '~> 3.1.1'
gem 'twitter-bootswatch-rails-helpers'
gem 'less-rails'
gem 'therubyracer', platforms: :ruby
```
を追記して`bundle install`コマンドを入力してください！<br>
> もし`variable @zindex-modal-background is undefined`のようなエラーが出た場合、`app/assets/stylesheets/lumen`の中の`variable.less`に以下の画像の様に`@zindex-modal:`の下に追記してください。

![@zindex-modal-background](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/%40zindex-modal-background.png)

> もしundefined method `register_preprocessor' for nil:NilClass (NoMethodError)のエラーが出た場合は、Gemfileに下記を追加してbundle updateを実行してください。

```
gem 'sprockets-rails', '2.3.3'
```

次にbootswatchのジェネレータを使ってテーマを適用するために必要なファイルを生成しましょう。
```
rails g bootswatch:install lumen
rails g bootswatch:import lumen
rails g bootswatch:layout lumen
```
> 実行中に上書きをするかどうか聞かれる場合もありますが、上書きするようにしてください。
次にapp/assets/stylesheetsのapplication.cssを以下のように

![application.css](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/application.css.png)

app/assets/javascriptsのapplication.jsを以下のように追記してください。

![application.js](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/application.js.png)

これでbootswatchが使えるようになりました！<br>
あとは[bootswatch](http://bootswatch.com/)のサイトに従ってデザインを導入してみてください！

### テーブルにカラムを追加してみる
これまでModelをgenerateコマンドで作成した場合、migrationファイルというものができて、それを用いることによってデータベースにテーブルを作成するといった手順を踏んできたと思います。<br>
開発をしていると、そのテーブルにさらに情報を盛り込みたくなる時が出てくるかもしれません。その場合、どうすれば既存のテーブルにカラムを追加できるのでしょうか。今回はgenerateコマンドを使って、テーブルにカラムを追加するmigrationファイルを作成し、それをデータベースに反映させる方法を見ていきたいと思います。<br>
今回は例として、自分の名前カラムをNoteモデルに追加してみたいと思います。例ではindigolainという名前のカラムを追加していきたいと思いますので、それぞれ自分の名前に置き換えて実装してみてください！<br>
まずgenerateコマンドでmigrationファイルを作ります。
![generate migration file](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/generatemigrationfile.png)
出力はこのようになります。
![generate migration file output](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/generatemigrationfile_output.png)
ここで`rake db:migrate`を行うことによってデータベースに反映させます。
![myname rake output](https://github.com/Catal/Lessons/raw/master/lesson-sensenoteclone1/my_name_migration_output.png)
これでNoteテーブルへとカラムが追加されました！<br><br>

以上でScaffoldの項目は終わりです！その他にも様々な便利で、開発をスピードアップしてくれるコマンドがあるので、検索して試してみると良いでしょう！おつかれさまでした！
