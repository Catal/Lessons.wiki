## Javascriptとは
Webブラウザ上で動かす事ができるクライアント側のプログラミング言語です。HTMLだけでは動的なWebページの作成を作る事が難しいので、Webページに「動き」を与えたい場合にJavascriptを用います。この説明だけでは良く分からないと思うので、実際にJavascriptを記述して動作を確認してみましょう。<br><br>
**項目内容**<br>
1. [文字を表示してみよう！](https://github.com/CatalEngineer03/Lessons/wiki/Javascript%E5%85%A5%E9%96%80#1-%E6%96%87%E5%AD%97%E3%81%AE%E8%A1%A8%E7%A4%BA%E3%81%97%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86)<br>
2. [計算をしてみよう！](https://github.com/CatalEngineer03/Lessons/wiki/Javascript%E5%85%A5%E9%96%80#2-%E8%A8%88%E7%AE%97%E3%82%92%E3%81%97%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86)<br>
3. [格好良く計算してみよう！](https://github.com/CatalEngineer03/Lessons/wiki/Javascript%E5%85%A5%E9%96%80#3-%E6%A0%BC%E5%A5%BD%E8%89%AF%E3%81%8F%E8%A8%88%E7%AE%97%E3%81%97%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86)<br>
4. [配列を使ってみよう！](https://github.com/CatalEngineer03/Lessons/wiki/Javascript%E5%85%A5%E9%96%80#4-%E9%85%8D%E5%88%97%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86)<br>
5. [for文 -繰り返し処理- を学ぼう！](https://github.com/CatalEngineer03/Lessons/wiki/Javascript%E5%85%A5%E9%96%80#5-for%E6%96%87--%E7%B9%B0%E3%82%8A%E8%BF%94%E3%81%97%E5%87%A6%E7%90%86--%E3%82%92%E5%AD%A6%E3%81%BC%E3%81%86)<br>
6. [If文 -条件分岐- を学ぼう！](https://github.com/CatalEngineer03/Lessons/wiki/Javascript%E5%85%A5%E9%96%80#6-if%E6%96%87--%E6%9D%A1%E4%BB%B6%E5%88%86%E5%B2%90--%E3%82%92%E5%AD%A6%E3%81%BC%E3%81%86)<br>

***
### 1. 文字を表示してみよう!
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
```
$ open example1.html
```
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/lesson-1/images/javascript/example1.png)<br>

>
#### コード解説
`<script type="text/javascript">`<br>
Javascriptの始めを定義しています。「ここからJavascriptが始まるよー！」ということなので、HTML内でJavascriptを書く時にはこれを記述しなければブラウザは何の言語を入力してるのか分かりません。<br>
`document.write("こんにちは");`<br>
文字列を表示させたい場合はdocument.write()メソッドを使用します。表示させたい文字列は必ず""の間に入力してください。また、プログラムの基礎でもありますが、文の終わりを示すためにセミコロンを忘れないでください。<br>
`</script>`<br>
Javascriptの終わりを定義しています。「ここでJavascriptは終わりだよ−！」とブラウザに知らせています。

さらに変数に文字列を格納してみましょう。<br>
以下のコードを「example1.html」に置き換えて見ましょう！<br>
```html
<html>
  <body>
    <script type="text/javascript">
      var hello = "こんにちは";
      document.write(hello);
    </script>
  </body>
</html>
```
Webブラウザで開くと、先ほどと同じように画面に"こんにちは"と表示されていますね！
>
#### コード解説
`var hello = "こんにちは";`<br>
これはhelloという変数を宣言し、その中に"こんにちは"という文字列を代入しています。変数を定義するには`var`を用います。<br>
`document.write(hello);`<br>
そのため、上記のようにしても`document.write("こんにちは");`と全く同じようになるのです！

### 2. 計算をしてみよう!
プログラミング言語を用いれば計算が非常に安易にできます。単純なものから非常に難しいものまで簡単に計算できます。もう電卓なんぞいらん！という気持ちになるでしょう。以下は覚えてください！<br>

|計算演算子| 記号  | 論理演算子          | 記号   |
|:------------:|:-----:|:-------------------:|:------:|
| 加算　　　　　| +     |　等しい　　　　　　　　　　　| ==     |
| 減算　　　　　| -     |　等しくない　　　　　　　　　| !=     |
| 乗算　　　　　| *     |　より大きい　　　　　　　　　| >      |
| 除算　　　　　| /     |　以上（より大きいか等しい）　| >=     |
| 剰余　　　　　| %     |　より小さい　　　　　　　　　| <      |
| インクリメント| ++    |　以下（より小さいか等しい）　| <=     |
| デクリメント  | --    |　　　　　　　　　　　　　　　| 　     |

上記の演算子の表はJavascriptに限らず、全てのプログラミング言語に適応されるので記憶しましょう。<br>
それではコードを書いて行きましょう。ターミナルを開いて以下を入力してください。<br>
「example2.html」という名前のhtmlファイルを作成しましょう！<br>
```
$ vim example2.html
```
```html
<html>
  <body>
    <script type="text/javascript">
      document.write(2*15);
    </script>
  </body>
</html>
```
```
$ open example2.html
```
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/lesson-1/images/javascript/example2.png)<br>
計算結果が6となりましたか？このように非常に簡単に計算することが出来ます。<br>
>
####難問チャレンジ
**(23+45)÷2×3-12×6**　　答えは**30**となるはず！

###3. 格好良く計算してみよう！
まずはコードを書いてください。<br>
ターミナルを開いて以下を入力してください。<br>
「example3.html」という名前のhtmlファイルを作成しましょう！<br>
```
$ vim example3.html
```
```html
<html>
  <body>
    <script type="text/javascript">
      a=prompt("Aの値を入力してください","");
      b=prompt("Bの値を入力してください","");
      
      a=parseInt(a);
      b=parseInt(b);
     
      c=a+b;
      alert("答えは"+c+"です");
    </script>
  </body>
</html>
```
```
$ open example3.html
```
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/lesson-1/images/javascript/example3-A.png)|
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/lesson-1/images/javascript/example3-B.png)
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/lesson-1/images/javascript/example3-answer.png)
>
#### コード解説
`prompt("説明","初期値");`<br>
文字列入力ダイアログを表示します。<br>
`parseInt("文字列")`<br>
文字列を整数値に変換します。<br>
`alert("文字列")`<br>
アラートダイアログを表示します。<br>
今回は文字列を表示させたいので、`alert("答えは"+c+"です");`としています。文字列の結合を行う場合は**+**を用います。整数値同士の場合は足し算となるのですが、文字列同士では文字列の結合となります。<br>
**参考までに**<br>
"hello" + "world" = "helloworld"<br>
"1" + "2" = "12"<br>
1 + 2 = 3<br>

###4. 配列を使ってみよう！
配列とはなんぞや！と思うかも知れませんが、概念は非常にシンプルです。<br>
例えば５人の身長を表示させたいと思った時のことを考えてみます。
```javascript
var takeshi, hajime, takuya, soma, mai; //変数を一括定義

takeshi = 165; //数値(身長)の代入
hajime = 178;
takuya = 174;
soma =170;
mai = 160;

document.write(takeshi); //身長の表示
document.write(hajime);
document.write(takuya);
document.write(soma);
document.write(mai);
```
5人であれば安易に書けますが、例えば100人の身長を表示させたい時は相当手間がかかってしまいますよね？かなり**面倒くさい**です。<br>
ここで配列を使えば簡単に表示させることが出来ます！早速配列を使ってみましょう！<br>
```javascript
var height = new Array(5); //配列heightの定義
  
height[0] = 165; //数値(身長)の代入
height[1] = 178;
height[2] = 174;
height[3] = 170;
height[4] = 160;
```
ちょっと難しくなりましたね！でもやっていることは単純なので安心してください。<br>
>
###コード解説
`var height = new Array(5);`<br>
変数heightを長さが5(5個の値が入りますよーとのこと)の配列として定義します。<br>
`height[0] = 165;`<br>
配列の0番目に身長の値を代入します。配列はデカい箱のようなものであり、0番目、1番目、2番目...と区切られており、その中に値が入っていると考えて大丈夫です！配列は0番目から始まり、height[0]と示します。なので、height[103]はheight配列の103番目の値となります！

先ほどのコードは以下のようにも記述することが出来ます。
```javascript
var height = [165, 178, 174, 170, 160];
```
それではコードを書いて行きましょう。ターミナルを開いて以下を入力してください。<br>
「example4.html」という名前のhtmlファイルを作成しましょう！<br>
```
$ vim example4.html
```
```html
<html>
  <body>
    <script type="text/javascript">
      var height = [165, 178, 174, 170, 160];
      
      for (var i = 0; i < 5; i++){
        document.write(height[i]+"<br>"); //全ての身長の表示
      }
    </script>
  </body>
</html>
```
```
$ open example4.html
```
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/lesson-1/images/javascript/example4.png)
>
###コード解説
`var height = [165, 178, 174, 170, 160];` <br>
変数heightを配列として定義し、その中に値を代入します。<br>
`for (var i = 0; i < 5; i++){...}`<br>
for文を用いてループします。for文の説明に関しては5章の[for文 -繰り返し処理- を学ぼう！](https://github.com/CatalEngineer03/Lessons/wiki/Javascript%E5%85%A5%E9%96%80#5-for%E6%96%87--%E7%B9%B0%E3%82%8A%E8%BF%94%E3%81%97%E5%87%A6%E7%90%86--%E3%82%92%E5%AD%A6%E3%81%BC%E3%81%86)を参考にしてください！<br>
`document.write(height[i]+"<br>");`<br>
配列内の一つ一つの値を表示させます。*`<br>`は改行をするという意味です。<br>

###5. for文 -繰り返し処理- を学ぼう！
for文は繰り返し処理の１つであり、指定した回数だけ処理を繰り返す時に使われ、以下のように定義されます。<br>
```
for (初期化式; 条件式; 変化式){
  実行する文;
}
```
```javascript
for (var i = 0; i < 3; i++){
  document.write("こんにちは");
}
```
>
###コード解説
上記の例は"こんにちは"を3回出力されるためのコードです。<br>
この動作を順番に説明します。<br>
1. `var i = 0`によって変数iを定義し、0という初期値を与える<br>
2. iの値が条件式の`i < 3`、つまりiは3未満であると条件を満たしていることを確認する - (i=0だからOK!!)<br>
3. `document.write("こんにちは");`により、**"こんにちは"という文字列を表示する**<br>
4. `i++`によりiに1を足してi=1となる<br>
5. iの値が3未満である事を確認する - (i=1だからOK!!)<br>
6. **"こんにちは"という文字列を表示する**<br>
7. `i++`によりiに1を足してi=2となる<br>
8. iの値が3未満である事を確認する - (i=2だからOK!!)<br>
9. **"こんにちは"という文字列を表示する**<br>
10. `i++`によりiに1を足してi=3となる<br>
11. iの値が3未満である事を確認する - (i=3だからNO!!)<br>
12. 終了---!!!!!!!!<br>
これにより、3回"こんにちは"と表示出来ました！

なにも言っているのか分からないと思うので、コードを書いて見ましょう！ターミナルを開いて以下を入力してください。<br>
「example5.html」という名前のhtmlファイルを作成しましょう！<br>
```
$ vim example5.html
```
```html
<html>
  <body>
    <script type="text/javascript">
      for (var i = 0; i < 5; i++){
        document.write("こんにちは" + "<br>");
      }
    </script>
  </body>
</html>
```
```
$ open example5.html
```
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/lesson-1/images/javascript/example5.png)
>
###チャレンジ
1000回"こんにちは"と表示されるようにする

###6. If文 -条件分岐- を学ぼう！
if文は条件式の評価を行って、その結果に応じて処理を行うために使われ、以下のように定義されます。<br>
```
if (条件){
  処理内容
}
```
```javascript
var number = 4;

if(number < 10){ //numberが10以下であれば下記の処理を行う
  document.write("10以下の数値ですね！");
}
```
この場合numberの値が4なので、"10以下の数値ですね！"と表示されます。<br>
また、条件を満たさない場合の処理を書きたい時は以下のように定義します。
```
if (条件){
  処理内容
} else {
  処理内容
}
```
```javascript
var number = 4;

if(number < 10){ //numberが10以下の場合
  document.write("10以下の数値ですね！");
} else { //numberが10以下でない場合
  document.write("10以上の数値ですね！");
}
```
さらに条件を増やしたい場合は以下のように定義します。
```
if (条件){
  処理内容
} else if (条件){
  処理内容
} else {
  処理内容
}
```
```javascript
var number = 4;

if(number < 10){ //numberが10以下の場合
  document.write("10以下の数値ですね！");
} else if (number == 10){ //numberが10に等しい場合
  document.write("10ですね！");
} else { //numberが10以下でも、10でもない場合
  document.write("10以上の数値ですね！");
}
```
このように多くの条件に合わせて処理を行う事が出来ます。さらに条件がある場合は`else if(条件)`を追加すれば無限に書けます！<br>
それではコードを書いて行きましょう。ターミナルを開いて以下を入力してください。<br>
「example6.html」という名前のhtmlファイルを作成しましょう！<br>
```
$ vim example6.html
```
```html
<html>
  <body>
    <script type="text/javascript">
      number = prompt("数字を入力してください","");
      
      if(number < 10){ //numberが10以下の場合
        document.write("10以下の数値ですね！");
      } else if (number == 10){ //numberが10に等しい場合
        document.write("10ですね！");
      } else { //numberが10以下でも、10でもない場合
        document.write("10以上の数値ですね！");
      }
    </script>
  </body>
</html>
```
```
$ open example6.html
```
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/lesson-1/images/javascript/example6-prompt.png)
![](https://raw.githubusercontent.com/CatalEngineer03/Lessons/master/lesson-1/images/javascript/example6-answer.png)
>
###コード解説
`number = prompt("数字を入力してください","");`<br>
数値を入力するための入力ダイアログが表示されます。<br>
>
入力された数値をif文を用いて判定を行っています。<br>
入力された数値が10以下の場合　→　"10以下の数値ですね！"と表示<br>
入力された数値が10である場合  →  "10ですね！"と表示<br>
入力された数値が10以上の場合  →  "10以上の数値ですね！"と表示<br>

以上でJavascript入門は終わりです！お疲れ様でした！<br>
たくさん学ぶことはありましたが、これらは非常に大事な基礎項目なので覚えましょう！