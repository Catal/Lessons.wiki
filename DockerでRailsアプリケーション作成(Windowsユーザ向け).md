DockerでRailsアプリケーションを作成するためには、以下の３ステップに沿って作業をしてください。

1. コマンドプロンプトを起動
2. ダウンロードしてきた`catalengineer2015_windows`のディレクトリの中に入る
3. 設定コマンドを実行する


***


### コマンドプロンプトを起動
```
Windowsキー + R
```
でファイル名を指定して実行を起動。名前欄に`cmd`と入力し、`OK`をクリック。
***


### ダウンロードしてきた`catalengineer2015_windows`のディレクトリの中に入る
`catalengineer2015_windows`フォルダを開き、その時のアドレスバーに書いてあるアドレスをコピー。
コピーしたものを以下のようにcdの後に入力してエンターキーを入力する。
```sh
cd [コピーしてきたアドレス]
```

***

### 設定コマンドを実行する
そのままコマンドプロンプト内で
```
docker-compose run web rails new . --force --skip-bundle
```
と入力してエンターキーを入力。これが終わったら同じフォルダ内の`Gemfile`をメモ帳で開き、以下の箇所の頭にある`＃`を消してファイルを保存。
```ruby
# gem 'therubyracer', platforms: :ruby
```
再度コマンドプロンプト内で
```
docker-compose build
```
を入力し、エンターキーを入力。次に以下のコマンドを実行してサーバが立ち上がった状態になります。
```
docker-compose up -d
```
ブラウザで`localhost:3000`にアクセスし、動作の確認をする。
![rails new top](https://github.com/Catal/Lessons/raw/master/lesson-0/images/rails_new_top.png)

## 【重要】これ以降の手順について
`docker-compose`で環境を構築した場合、`rails`や`rake`などのコマンドを実行するには`catalengineer2015_windows`内で以下のコマンドを実行し、コマンドが実行可能な環境に入る必要があります。
```
docker-compose exec web bash
```
![docker exec bash](https://github.com/Catal/Lessons/raw/master/lesson-0/images/docker-compose_exec_web_bash.png)