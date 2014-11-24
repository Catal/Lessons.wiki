## Scaffoldコマンド
前回、前々回とこれまでRuby on RailsでModelやViewやControllerを一つずつ作成してきました。それぞれのgenerateコマンドの入力や、アクションやビューの実装で時間がかかったかと思います。<br>
しかし、Ruby on Railsにはこれらを一瞬で作成してくれるコマンドあるのです！このコマンドを使うと簡単な掲示板サイトならば、ものの5分で作成することが可能になります！<br>
ぜひこのコマンドを試してみて、Ruby on Railsの力を見てみましょう！

**項目内容**<br>
1. [Scaffoldを使って爆速でMVCを作る]()<br>
2. [bootstrapを一瞬で適用させる]()<br>
3. [テーブルにカラムを追加してみる]()
***

###　Scaffoldを使って爆速でMVCを作る
これまでは一つ一つコマンドを入力してModel、View、Controllerをそれぞれ作ってきました。しかしScaffoldを使うとコマンドを一つ入力することでMVC全てを作ってくれます！<br>
そのためにまず新しいRailsプロジェクトを作成しましょう！今回はsensenotecloneこれまでやってきた通り、自分の名前のディレクトリの中で、`rails new sensenoteclone`
![new project](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-sensenoteclone1/sensenoteclone_new.png)


### bootstrapを一瞬で適用させる
### テーブルにカラムを追加してみる