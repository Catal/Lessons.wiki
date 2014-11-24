## Scaffoldコマンド
前回、前々回とこれまでRuby on RailsでModelやViewやControllerを一つずつ作成してきました。それぞれのgenerateコマンドの入力や、アクションやビューの実装で時間がかかったかと思います。<br>
しかし、Ruby on Railsにはこれらを一瞬で作成してくれるコマンドあるのです！このコマンドを使うと簡単な掲示板サイトならば、ものの5分で作成することが可能になります！<br>
ぜひこのコマンドを試してみて、Ruby on Railsの力を見てみましょう！

**項目内容**<br>
1. [Scaffoldを使って爆速でMVCを作る]()<br>
2. [bootstrapを適用させる]()<br>
3. [テーブルにカラムを追加してみる]()
***

### Scaffoldを使って爆速でMVCを作る
これまでは一つ一つコマンドを入力してModel、View、Controllerをそれぞれ作ってきました。しかしScaffoldを使うとコマンドを一つ入力することでMVC全てを作ってくれます！<br>
そのためにまず新しいRailsプロジェクトを作成しましょう！今回はsensenotecloneこれまでやってきた通り、自分の名前のディレクトリの中で、`rails new sensenoteclone`とコマンドを入力してください。
![new project](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-sensenoteclone1/sensenoteclone_new.png)
出力はこのようになるかと思います。
![new project output](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-sensenoteclone1/sensenoteclone_new_output.png)
完了したらさっそくScaffoldコマンドを使っていきましょう！<br>
さっそくNoteのMVCを一気にScaffoldコマンドを使って作ってみます！下のようにコマンドを入力してみてください。
![note scaffold](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-sensenoteclone1/scaffold_note.png)
出力はこのようになると思います。
![note scaffold output](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-sensenoteclone1/note_scaffold_output.png)
これだけでNotesのMVCが完成しました！これまでやっていた作業と比べると本当に比べ物にならないぐらい爆速で実装できることができたかと思います。それぞれのファイルが正しくできているかファイルをvimで開いて確認すると良いかと思います。<br>
続けてGroupやProfileのMVCも作成していきましょう！<br>
コマンドと出力はそれぞれ以下のようになります！<br>
**Group Scaffold**
![group scaffold](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-sensenoteclone1/scaffold_group.png)
**Group Scaffold出力**
![group scaffold output](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-sensenoteclone1/group_scaffold_output.png)
**Profile Scaffold**
![profile scaffold](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-sensenoteclone1/scaffold_profile.png)
**Profile Scaffold出力**
![profile scaffold output](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-sensenoteclone1/profile_scaffold_output.png)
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

次にbootswatchのジェネレータを使ってテーマを適用するために必要なファイルを生成しましょう。


### テーブルにカラムを追加してみる