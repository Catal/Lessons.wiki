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

**項目内容**<br>
1. [実際に使ってみる](https://github.com/CatalEngineer03/Lessons/wiki/HTML%E5%85%A5%E9%96%80#%E5%AE%9F%E9%9A%9B%E3%81%AB%E4%BD%BF%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%8B)<br>
2. [コード解説](https://github.com/CatalEngineer03/Lessons/wiki/HTML%E5%85%A5%E9%96%80#%E3%82%B3%E3%83%BC%E3%83%89%E8%A7%A3%E8%AA%AC)
***

## 実際に使ってみる
では実際に上のコードを書いてみましょう。<br>
ターミナルを開き
```
vim index.html
```
と入力してindex.htmlというhtmlファイルを作ってみましょう。<br>
そこに上で紹介した基本の構造を入力してみましょう。<br>
入力が終わり、保存をしたら
```
open index.html
```
とターミナルに打ち込み、実際にブラウザでhtmlファイルを開いてみましょう。
![Hello World](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-1/images/html/HTMLHelloWorld.png)
のような画面になっているかと思います。<br>
それではこのコードがどのような意味をもっているのか、パーツごとに見てみましょう。
***

## コード解説
htmlのコードは、基本的に、タグというものに囲まれています。<br>
基本構造の例で出てくるのは、`<html>`、`<head>`、`<title>`、`<body>`というタグです。<br>
それぞれ、`<>`で囲まれていて、`</html>`、`</head>`、`</title>`、`</body>`というように、タグの終点には`/`を含む`<>`が記述されています。<br>
これらのタグで囲むことによって、それぞれのパーツの役割を持たせることが可能になっています。<br>
それぞれの役割は以下のとおりです。
>
#### htmlタグ
`<html>~</html>`で囲まれた範囲は、html文で記述されていることを示しています。<br>
#### headタグ
`<head>~</head>`で囲まれた範囲は、ヘッダと呼ばれ、`<body>`タグよりも先に読み込まれます。<br>
ここに記述されていることは、基本的にはブラウザ上では表示されません。<br>
#### titleタグ
`<title>~</title>`で囲まれた範囲は、ブラウザのツールバーに表示されるタイトルになります。<br>
今回の例の場合は、`This is the title`と記述されているので、表示されているタイトルも同じく`This is the title`と表示されていることがわかります。
このタグはheadタグに必ず含んでください。<br>
#### bodyタグ
`<body>~</body>`で囲まれた範囲は、実際にブラウザで見える部分となります。<br>
今回の例の場合は、`Hello World`と記述されているので、実際のブラウザ上でもHello Worldと表示されているのがわかります。
>
他にも様々なタグというものが存在しているので、気になったものは検索してどういった意味を持っているかを調べると良いと思います。<br><br>

以上でHTML入門は終了です。お疲れ様でした。<br>
webページを作成する上での基本となりますので、基本構造がどうなっているのか等、把握しておきましょう。