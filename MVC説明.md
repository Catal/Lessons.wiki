**項目内容**<br>
1. [MVCとは](https://github.com/CatalEngineer03/Lessons/wiki/MVC%E8%AA%AC%E6%98%8E#mvc%E3%81%A8%E3%81%AF)<br>
2. [Modelとは](https://github.com/CatalEngineer03/Lessons/wiki/MVC%E8%AA%AC%E6%98%8E#model%E3%81%A8%E3%81%AF)<br>
3. [Viewとは](https://github.com/CatalEngineer03/Lessons/wiki/MVC%E8%AA%AC%E6%98%8E#view%E3%81%A8%E3%81%AF)<br>
4. [Controllerとは](https://github.com/CatalEngineer03/Lessons/wiki/MVC%E8%AA%AC%E6%98%8E#controller%E3%81%A8%E3%81%AF)<br>
***

## MVCとは
MVCはソフトウェア設計モデルの一種です。<br>
Model、View、Controllerというそれぞれ別の役割を持った要素で構成されていて、<br>
それぞれの頭文字をとってMVCと呼ばれています。<br>
この3つの要素がそれぞれ独立していることによって、開発作業が楽になり、また個々の要素の仕様変更<br>
などが起こった時にそれぞれに影響を与えないような仕組みとなっていて、非常に便利です。<br>

本講座で学習するRuby on RailsというフレームワークはこのMVCというモデルを使って実際に<br>
ウェブページを作り上げていきます。<br>
また、この仕組を理解すると、どのようにユーザがウェブページにアクセスするとデータが得られるのかということ<br>
がわかりやすくなるかと思います。<br>

ぜひ、覚えましょう！<br>

では、Model、View、Controllerがそれぞれどのような役割を持っているか、個々の役割を見てみます。<br>

## Modelとは
Modelはデータの処理に特化した要素です。<br>
データの処理というと、

## Viewとは
Viewはページの表示に特化した要素です。ウェブのページの見た目はこの要素によって左右されます。<br>
いつもブラウザで見ているページはViewによって作られています。<br>

## Controllerとは
Controllerはユーザの入力を受け取り、必要に応じてModelやViewにその情報を受け渡すための要素です。<br>

