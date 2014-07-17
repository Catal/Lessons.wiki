## Javascriptとは
Webブラウザ上で動かす事ができるクライアント側のプログラミング言語です。HTMLだけでは動的なWebページの作成を作る事が難しいので、Webページに「動き」を与えたい場合にJavascriptを用います。この説明だけでは良く分からないと思うので、実際にJavascriptを記述して動作を確認してみましょう。

### 1. 文字の表示してみよう
ターミナルを開いて以下を入力してください。<br>
「example1.html」という名前のhtmlファイルを作成しましょう！<br>
```
$ vim example1.html
```
```html
<html>
  <body>
    <script type="text/javascript">
      document.write("こんにちは");
    </script>
  </body>
</html>
```
保存したファイルをWebブラウザで開くと、以下のような画面が表示されます。
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/images/javascript/example1.png)<br>
それでは上記のコードを解説しましょう。<br>
`<script type="text/javascript">`<br>
Javascriptの始めを定義しています。「ここからJavascriptが始まるよー！」ということなので、HTML内でJavascriptを書く時にはこれを記述しなければブラウザは何の言語を入力してるのか分かりません。<br>
`document.write("こんにちは");`<br>
文字列を表示させたい場合はdocument.write()メソッドを使用します。表示させたい文字列は必ず""の間に入力してください。また、プログラムの基礎でもありますが、文の終わりを示すためにセミコロンを忘れないでください。<br>
`</script>`<br>
Javascriptの終わりを定義しています。「ここでJavascriptは終わりだよ−！」とブラウザに知らせています。
### 2. 計算をしてみよう
プログラミング言語を用いれば計算が非常に安易にできます。単純なものから非常に難しいものまで簡単に計算できます。もう電卓なんぞいらん！という気持ちになるでしょう。覚えとくことは以下のみ！<br>

|演算  | 記号 |
|:----:|:----:|
| 加算 | +    |
| 減算 | -    |
| 乗算 | *    |
| 除算 | /    |
| 剰余 | %    | 

