## Javascriptとは
Webブラウザ上で動かす事ができるクライアント側のプログラミング言語です。HTMLだけでは動的なWebページの作成を作る事が難しいので、Webページに「動き」を与えたい場合にJavascriptを用います。この説明だけでは良く分からないと思うので、実際にJavascriptを記述して動作を確認してみましょう。

### 1. 文字の表示、計算を行ってみよう
ターミナルを開いて以下を入力してください。<br>
example1.htmlという名前のhtmlファイルを作成しましょう！<br>
```
vim example1.html
```
```
#example1.html
<html>
  <body>
    <script type="text/javascript">
      document.write("こんにちは");
    </script>
  </body>
</html>
```
