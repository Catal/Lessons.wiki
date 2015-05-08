**項目内容**<br>
1. [MVCとは](https://github.com/CatalEngineer03/Lessons/wiki/MVC%E8%AA%AC%E6%98%8E#mvc%E3%81%A8%E3%81%AF)<br>
2. [Modelとは](https://github.com/CatalEngineer03/Lessons/wiki/MVC%E8%AA%AC%E6%98%8E#model%E3%81%A8%E3%81%AF)<br>
3. [Viewとは](https://github.com/CatalEngineer03/Lessons/wiki/MVC%E8%AA%AC%E6%98%8E#view%E3%81%A8%E3%81%AF)<br>
4. [Controllerとは](https://github.com/CatalEngineer03/Lessons/wiki/MVC%E8%AA%AC%E6%98%8E#controller%E3%81%A8%E3%81%AF)<br>
***

## MVCとは
MVCはソフトウェア設計モデルの一種です。<br>
Model、View、Controllerというそれぞれ別の役割を持った要素で構成されていて、それぞれの頭文字をとってMVCと呼ばれています。<br>
この3つの要素がそれぞれ独立していることによって、開発作業が楽になり、また個々の要素の仕様変更などが起こった時にそれぞれに影響を与えないような仕組みとなっていて、非常に便利です。<br>

本講座で学習するRuby on RailsというフレームワークはこのMVCというモデルを使って実際にウェブページを作り上げていきます。<br>
ウェブページを作り上げていく過程でこの仕組を理解すると、どのようにユーザがウェブページにアクセスするとデータが得られるのかということがわかりやすくなるかと思います。<br>

ぜひ、覚えましょう！<br>

では、Model、View、Controllerがそれぞれどのような役割を持っているか、個々の役割を見てみます。<br>

## Modelとは
Modelはデータの処理に特化した要素です。<br>
後に学ぶデータベースという、サービスで提供する情報を保存しておく場所とのやりとりをしてくれる要素です。<br>
また、とってきたデータの処理などを行い、Viewへとそのデータを渡す役割を持つ要素でもあります。<br>

## Viewとは
Viewはページの表示に特化した要素です。ウェブのページの見た目はこの要素によって左右されます。<br>
いつもブラウザで見ているページはViewによって見た目が作られています。<br>

## Controllerとは
Controllerはユーザの入力を受け取り、必要に応じてModelやViewにその情報を受け渡すための要素です。<br>
Controllerではデータのやりとりをするための架け橋になるような要素なので、データの書き換え、実際のページの表示などは行いません。

## MVCのイメージ図
![MVCimage](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-2/images/MVCfig.001.jpg)