# CSS入門
## CSSとは
CSS(Cascading Style Sheet)とは、HTMLが表示するページを装飾するための言語です。<br>
HTMLとは別々にすることによって、文章とデザインを分けるために作られました。<br>

## 実際に使ってみる
### HTMLがCSSを読み取れるようにする
CSSを実際に使うためには、HTMLにこれを読み取るように指示してあげなければいけません。<br>
HTML入門で作成したhtmlファイルを以下のように変更しましょう。<br>
```html
<html>
  <head>
    <title>This is the title</title>
    <link rel="stylesheet" href="main.css" type="text/css">
  </head>
  <body>
    <h1>Hello World!</h1>
  </body>
</html>
```
追加されたのは`<link rel="stylesheet" href="main.css" type="text/css">`と、という一行です。
これを追加することによってCSSが読み込めるようになりました。<br>
また、bodyにあるHello World!も`<h1></h1>`で囲まれました。これは、これで囲まれたところが見出しであるということを指定するタグです。項目のまとまりを見やすくするために使えます。

### CSSを書いてみる
HTMLのチュートリアルターミナルを開いて
```
vim main.css
```
と打ち込み、cssファイルを作成し、以下のcssの基本構造を打ち込んでください。
```css
body {
  color: red;
}
h1 {
  border-left: 10px solid #2EA7E0;
  padding-left: 10px;
}
```
この入力が終わったら、一度ファイルを保存し
```
open index.html
```
と打ち込んで、ブラウザでindex.htmlを開いてみましょう。
下の画像と同じ表示がされているか確認して下さい。

![CSS Demo](https://github.com/CatalEngineer03/Lessons/raw/master/images/css/htmlwithcss.png)

### コードの説明

### Twitter Bootstrapを使ってみる