## かっこいいプログレスバーを実装しよう！
ページをロードする時に何も無い真っ白な状態でロードしていると、ユーザーからしたらちゃんとページに飛べてるのかどうか不安になりますよね！そんな不安を解消するために、ちゃんと目的のページに飛べてるけど、ロードしている状態であることを示すために、プログレスバーというものがあります。<br>
今回はyoutubeで使われている様なプログレスバーをものすごく簡単にgemで実装していきましょう！

**項目内容**<br>
1. [nprogress-railsを導入する](https://github.com/CatalEngineer03/Lessons/wiki/youtube%E3%81%AE%E6%A7%98%E3%81%AA%E3%83%97%E3%83%AD%E3%82%B0%E3%83%AC%E3%82%B9%E3%83%90%E3%83%BC%E3%81%AE%E5%AE%9F%E8%A3%85#nprogress-rails%E3%82%92%E5%B0%8E%E5%85%A5%E3%81%99%E3%82%8B)<br>
2. [nprogress-railsを読み込むように設定する](https://github.com/CatalEngineer03/Lessons/wiki/youtube%E3%81%AE%E6%A7%98%E3%81%AA%E3%83%97%E3%83%AD%E3%82%B0%E3%83%AC%E3%82%B9%E3%83%90%E3%83%BC%E3%81%AE%E5%AE%9F%E8%A3%85#nprogress-rails%E3%82%92%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%82%80%E3%82%88%E3%81%86%E3%81%AB%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B)<br>

***

### nprogress-railsを導入する
いつも通りGemfileに編集してgemを導入しましょう。今回使うgemは[nprogress-rails](https://github.com/caarlos0/nprogress-rails)です。Gemfileに以下のように追記してください。
```
gem 'nprogress-rails'
```
編集し終わったら保存して、`bundle install`してください。これでgemの導入が終了しました。次の項目で実際に読み込むように設定しましょう。

### nprogress-railsを読み込むように設定する
app/assets/javascriptsにあるapplication.jsにgithubページのinstallationの項目に従って以下の様に追記し
```
//= require nprogress
//= require nprogress-turbolinks
```
app/assets/stylesheetsにあるapplication.cssに以下の様に追記することによってnprogress-railsが機能し始めます！
```
*= require nprogress
*= require nprogress-bootstrap
```
これだけでもう実装が完了しました！<br>
こういった凝った機能もgem一つ導入するだけで実装できてしまうのがRuby on Railsの魅力の一つですね！