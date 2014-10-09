## CSSとは
CSS(Cascading Style Sheet)とは、HTMLが表示するページを装飾するための言語です。<br>
HTMLとは別々にすることによって、文章とデザインを分けるために作られました。<br>

**項目内容**<br>
1. [HTMLがCSSを読み取れるようにする](https://github.com/CatalEngineer03/Lessons/wiki/CSS%E5%85%A5%E9%96%80#html%E3%81%8Ccss%E3%82%92%E8%AA%AD%E3%81%BF%E5%8F%96%E3%82%8C%E3%82%8B%E3%82%88%E3%81%86%E3%81%AB%E3%81%99%E3%82%8B)<br>
2. [CSSを書いてみる](https://github.com/CatalEngineer03/Lessons/wiki/CSS%E5%85%A5%E9%96%80#css%E3%82%92%E6%9B%B8%E3%81%84%E3%81%A6%E3%81%BF%E3%82%8B)<br>
3. [CSSコード解説](https://github.com/CatalEngineer03/Lessons/wiki/CSS%E5%85%A5%E9%96%80#css%E3%82%B3%E3%83%BC%E3%83%89%E8%A7%A3%E8%AA%AC)<br>
4. [Twitter Bootstrapを導入する](https://github.com/CatalEngineer03/Lessons/wiki/CSS%E5%85%A5%E9%96%80#twitter-bootstrap%E3%82%92%E5%B0%8E%E5%85%A5%E3%81%99%E3%82%8B)<br>
5. [Twitter Bootstrapを使ってみる](https://github.com/CatalEngineer03/Lessons/wiki/CSS%E5%85%A5%E9%96%80#twitter-bootstrap%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%8B)<br>
6. [ドロップダウンボタンを追加する](https://github.com/CatalEngineer03/Lessons/wiki/CSS%E5%85%A5%E9%96%80#%E3%83%89%E3%83%AD%E3%83%83%E3%83%97%E3%83%80%E3%82%A6%E3%83%B3%E3%83%9C%E3%82%BF%E3%83%B3%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B)<br>
7. [ドロップダウンを実装する](https://github.com/CatalEngineer03/Lessons/wiki/CSS%E5%85%A5%E9%96%80#%E3%83%89%E3%83%AD%E3%83%83%E3%83%97%E3%83%80%E3%82%A6%E3%83%B3%E3%82%92%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B)<br>
8. [ドロップダウンボタンのスタイル変化させる](https://github.com/CatalEngineer03/Lessons/wiki/CSS%E5%85%A5%E9%96%80#%E3%83%89%E3%83%AD%E3%83%83%E3%83%97%E3%83%80%E3%82%A6%E3%83%B3%E3%83%9C%E3%82%BF%E3%83%B3%E3%81%AE%E3%82%B9%E3%82%BF%E3%82%A4%E3%83%AB%E5%A4%89%E5%8C%96%E3%81%95%E3%81%9B%E3%82%8B)
***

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

***

### CSSを書いてみる
HTMLのチュートリアルターミナルを開いて
```
vim main.css
```
と打ち込み、CSSファイルを作成し、以下のCSSの基本構造の例を打ち込んでください。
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

![CSS Demo](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-1/images/css/htmlwithcss.png)

***

### CSSコード解説
実際に書いたCSSのコードを見て行きましょう。
```css
body {
  color: red;
}
h1 {
  border-left: 10px solid #2EA7E0;
  padding-left: 10px;
}
```
まず`body{}`と書いてある箇所から見ていきます。
```css
body {
  color: red;
}
```
まず、どの箇所にスタイルを適用するかというのを指定します。今回の場合は、`body{}`と書いてあるので、htmlファイルで記述した`<html></html>`で囲んだ箇所についてスタイルを適用するということがわかります。<br><br>
次に、`{}`の中には`color: red;`と書かれています。これは、テキストやボーダーラインの色を赤色に指定する、という意味です。<br><br>
つまり、bodyのタグに囲まれている箇所のテキストやボーダーラインを赤に指定するということです。今回はテキストしかないので、`Hello World!`が赤色になっているのがわかると思います。<br><br>
残りの部分も見てみましょう。
```css
h1 {
  border-left: 10px solid #2EA7E0;
  padding-left: 10px;
}
```
今回は`h1{}`で囲まれているので、htmlファイルのh1タグで囲まれている箇所がスタイルの適用範囲であることがわかります。<br><br>
この適用範囲には、`border-left: 10px solid #2EA7E0;`と`padding-left: 10px`というスタイルが指定されています。<br><br>
`border-left`は指定された箇所の左側のボーダーラインを指定します。その後に続く`10px`は10ピクセルで、ボーダーラインの太さを指定しています。`solid`は実践でボーダーラインを描くように指示をしている箇所です。`#2EA7E0`はブラウザ上で見えるHello World!の横にあるボーダーラインの青みがかった色を指定しています。<br><br>

ここで注目したいのは、htmlファイル上でh1タグが、bodyタグの中に入っていることです。<br>
bodyタグに囲まれているので、CSSファイル上ボーダーラインは赤で描画されるように見えますが、CSSファイルのh1タグのスタイル指定の箇所で、その色を`#2EA7E0`と指定するように書かれているので、スタイルは上書きされ、結果的にボーダーラインは青みがかった色になることがわかります。<br><br>

実際に以下のようにmain.cssを書き換えると
```css
h1 {
  border-left: 10px solid;
  padding-left: 10px;
}
```
bodyの方でredと指定しているので、ボーダーラインはこのような表示になることがわかります。
![without border-left color](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-1/images/css/htmlwithcss2.png)

***

## Twitter Bootstrap
最後に、Twitter Bootstrapというものを使ってみましょう。
### Twitter Bootstrapを導入する
[Twitter Bootstrap](http://getbootstrap.com/2.3.2/)から以下のページに飛んでください。
![Twitter Bootstrap Home](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-1/images/css/bootstraphome.png)
このページにあるDownload Bootstrapと書かれているボタンをクリックし、zipファイルをダウンロードしてください。<br>
ダウンロードが完了したら、zipファイルを解凍し、解凍されたbootstrapという名前のフォルダをindex.htmlと同じ場所に移動してください。<br><br>

Twitter Bootstrapとは、自分のウェブサイトを簡単にかっこよくするためのキットのようなものです。<br>
これを用いることによって、先ほどのページの下の方で紹介されているページを、比較的簡単に作ることができるようになります。<br><br>

では実際にTwitter Bootstrapを導入してみましょう。<br>
いままで作ってきたindex.htmlファイルを開いて、以下のように編集してみましょう。
```html
<html>
  <head>
    <title>This is the title</title>
    <link rel="stylesheet" href="./bootstrap/css/bootstrap/bootstrap.min.css" type="text/css">
  </head>
  <body>
    <h1>Hello World!</h1>
  </body>
</html>
```
headタグの中の、`<link rel="stylesheet" href="main.css" type="text/css">`の箇所が`<link rel="stylesheet" href="./bootstrap/css/bootstrap/bootstrap.min.css">`に変わっているのがわかります。<br><br>

これは、このページにアクセスする際に、`bootstrap.min.css`というCSSファイルにアクセスし、これを使うという処理が書かれています。これでTwitter Bootstrapが使えるようになりました。<br><br>

### Twitter Bootstrapを使ってみる
では実際にインストールしたTwitter Bootstrapを使ってみましょう。<br>
今回は例としてドロップダウンボタンを追加してみましょう。下の画面が完成品となります。<br>
![Completed Page](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-1/images/css/TwitterBootstrapDemoCompletedPage.png)

### ドロップダウンボタンを追加する
まずドロップダウンボタンというものを追加してみましょう。[Twitter Bootstrap](http://getbootstrap.com/2.3.2/)のサイトの上のほうにあるメニューバーからComponentsをクリックしてコンポーネントを紹介しているページに飛んでください。<br>
次に左側にナビバーメニューがあると思うので、Button dropdownsというところをクリックして、ドロップダウンボタンを紹介している箇所に飛んでください。以下のようなページが見られると思います。
![Button Dropdowns](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-1/images/css/TwitterBootstrapDemoButtonDropdowns.png)
ここでは、どのようなものが実際に実装できるのか、そしてその下にはどのように記述すれば実装できるのかというのが書かれています。<br>
では実際にそのページに書かれているように、今まで作ってきたindex.htmlファイルのbodyの中に書いてみましょう。`<h1>Hello</h1>`の下に書いていくと以下のページのようになると思います。
![Dropdown button has been added!](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-1/images/css/TwitterBootstrapDropdownButtonDemo1.png)<br>
今のままではボタンをクリックしても、なんの変化も起こらないと思います。次はボタンをクリックした時に、ドロップダウンメニューが現れるという動きを実装してみましょう。
### ドロップダウンを実装する
ドロップダウンを実装するには、まずTwitter Bootstrapが提供しているjavascriptを使う必要があります。<br>
これを今扱っているindex.htmlファイルで読み込むように設定するには、以下のように変更する必要があります。<br>
```html
<html>
    <head>
      <title>This is the title</title>
      <link rel="stylesheet" href="./bootstrap/css/bootstrap.min.css">
    </head>
    <body>
      <script src="http://code.jquery.com/jquery.js"></script>
      <script src="./bootstrap/js/bootstrap.min.js"></script>
      <h1>Hello World!</h1>
      <div class="btn-group">
        <a class="btn dropdown-toggle" data-toggle="dropdown" href="#">
          Action
          <span class="caret"></span>
        </a>
        <ul class="dropdown-menu">
          <!-- dropdown menu links -->
        </ul>
      </div>
    </body>
</html>
```
bodyに入ってすぐに以下の2行を追加しました。
```
<script src="http://code.jquery.com/jquery.js"></script>
<script src="./bootstrap/js/bootstrap.min.js"></script>
```
この２つを追加することによって、ドロップダウンボタンをクリックすると、メニューが展開する、という動きができるようになります。<br><br>

しかしこれだけではまだメニューの設定をしていないので、表示するものがありません。<br>
では実際にメニューの設定をしてみましょう。<br>


次に先ほどのTwitter Bootstrapのページのcomponentsにある左側のメニューからDropdownsを選択してみましょう。以下のページが見えると思います。
![DropDownDemo](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-1/images/css/DropdownDemo.png)
ここのページに従って、htmlファイルを以下のように書き換えてみましょう。
```
<html>
    <head>
      <title>This is the title</title>
      <link rel="stylesheet" href="./bootstrap/css/bootstrap.min.css">
    </head>
    <body>
      <script src="http://code.jquery.com/jquery.js"></script>
      <script src="./bootstrap/js/bootstrap.min.js" ></script>
      <h1>Hello World!</h1>
      <div class="btn-group">
        <a class="btn dropdown-toggle" data-toggle="dropdown" href="#">
          Action
          <span class="caret"></span>
        </a>
        <ul class="dropdown-menu" role="menu" aria-labelledby="dLabel">
          <li><a>Action</a></li>
          <li><a>Another Action</a></li>
          <li><a>Some Other Action</a></li>
          <li class="divider"></li>
          <li><a>Separated</a></li>
        </ul>
      </div>
    </body>
</html>
```
`<!-- dropdown menu links -->`のところに
```
<li><a>Action</a></li>
<li><a>Another Action</a></li>
<li><a>Some Other Action</a></li>
<li class="divider"></li>
<li><a>Separated</a></li>
```
が追加されているのがわかると思います。<br>
`<li>`タグはリストを表すタグで、`<a>`はアンカータグといって、挟んでいるものがリンクであることを表すタグです。<br><br>

これを追加したあとにhtmlファイルをブラウザで
```
open index.html
```
と打ち込んで、ブラウザでhtmlファイルを見てみましょう。<br>
ボタンをクリックすると、ドロップダウンでメニューが表示されていると思います。

### ドロップダウンボタンのスタイル変化させる
次はドロップダウンのボタンの色を変化させてみましょう。<br>
Twitter Bootstrapの上のメニューのBase CSSをクリックし、飛んだページの左メニューからButtonsをクリックして以下のページに飛びましょう。
![Button Vars](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-1/images/css/TwitterBootstrapDemoButtons.png)
ここのページでは、様々な色のボタンの実装の方法を紹介しています。<br>
このページによると、btnクラスが適用された箇所に追加すれば実装できるように書いてあることがわかります。<br>
btnクラスが適用された箇所とは、これまで書いてきたhtmlファイルのなかの
```
<a class="btn dropdown-toggle" data-toggle="dropdown" href="#">
```
という箇所です。<br>
`<a>`に対して`class="btn dropdown-toggle"`と書くことによって、btnクラスとdropdown-toggleクラスが適用されていることを示しています。もしボタンの色を青色に変更したい場合は、`btn-primary`というものをclassの箇所に追加し、下のようにすることで、
```
<a class="btn btn-primary dropdown-toggle" data-toggle="dropdown" href="#">
```
青色のボタンを実装することができます。<br><br>
新しいボタンを更に追加して、ボタンのスタイルをそれぞれ変更してみましょう。
![Completed!](https://github.com/CatalEngineer03/Lessons/raw/master/lesson-1/images/css/TwitterBootstrapDemoCompletedPage.png)
以上で終了です。おつかれさまでした！