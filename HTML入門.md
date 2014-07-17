# HTML入門
## HTMLとは
HTML(Hyper Text Markup Language)とは、ウェブページ上の文章を記述するための言語です。<br>
基本の構造として
```html
<html>
  <head>
    <title>This is the title</title>
  </head>
  <body>
    Hello World!
  </body>
</html>
```
という形をとります。<br>
## 実際に使ってみる
では実際に上のコードを書いてみましょう。<br>
ターミナルを開き
`vim index.html`
と入力してindex.htmlというhtmlファイルを作ってみましょう。<br>
そこに上で紹介した基本の構造を入力してみましょう。<br>
入力が終わり、保存をしたら
`open index.html`
とターミナルに打ち込み、実際にブラウザでhtmlファイルを開いてみましょう。
![Hello World](https://github.com/CatalEngineer03/Lessons/raw/master/images/html/HTMLHelloWorld.png)
のような画面になっているかと思います。<br>
それではこのコードがどのような意味をもっているのか、パーツごとに見てみましょう。
#### コード解説
htmlのコードは、基本的に、タグというものに囲まれています。<br>
基本構造の例で出てくるのは、`<html>`、`<head>`、`<title>`、`<body>`というタグです。<br>
それぞれ、`<>`で囲まれていて、`</html>`、`</head>`、`</title>`、`</body>`というように、タグの終点には`/`を含む`<>`が記述されています。<br>
これらのタグで囲むことによって、それぞれのパーツの役割を持たせることが可能になっています。<br>
それぞれの役割は以下のとおりです。
>
#### htmlタグ
`<html>~</html>`で囲まれた範囲は、html文で記述されていることを示しています。<br>
#### headタグ
`<head>~</head>`で囲まれた範囲は、`<body>`タグよりも先に読み込まれます。
#### titleタグ
`<title>~</title>`で囲まれた範囲は、``
#### bodyタグ
`<body>~</body>`
>