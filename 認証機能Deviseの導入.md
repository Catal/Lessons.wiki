サービスやアプリケーションを利用する時には認証機能があり、必ずメールアドレスとパスワードを入力してログインしますね。Ruby on Railsにはユーザ登録、認証などのログイン機能を簡単に実装できるDeviseというGemパッケージがあります。Deviseを使用して我々が作成しているSenseNoteに認証機能を作成しましょう！
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-5/images/login.jpg)

**項目内容**<br>
1. [Deviseのインストール](https://github.com/CatalEngineer03/Lessons/wiki/%E8%AA%8D%E8%A8%BC%E6%A9%9F%E8%83%BDDevise%E3%81%AE%E5%B0%8E%E5%85%A5#devise%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)<br>
2. [ユーザモデルの作成と連携](https://github.com/CatalEngineer03/Lessons/wiki/%E8%AA%8D%E8%A8%BC%E6%A9%9F%E8%83%BDDevise%E3%81%AE%E5%B0%8E%E5%85%A5#%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%A2%E3%83%87%E3%83%AB%E3%81%AE%E4%BD%9C%E6%88%90%E3%81%A8%E9%80%A3%E6%90%BA)<br>
3. [Deviseのセットアップ](https://github.com/CatalEngineer03/Lessons/wiki/%E8%AA%8D%E8%A8%BC%E6%A9%9F%E8%83%BDDevise%E3%81%AE%E5%B0%8E%E5%85%A5#devise%E3%81%AE%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)<br>
4. [ヘルパーメソッド](https://github.com/CatalEngineer03/Lessons/wiki/%E8%AA%8D%E8%A8%BC%E6%A9%9F%E8%83%BDDevise%E3%81%AE%E5%B0%8E%E5%85%A5#%E3%83%98%E3%83%AB%E3%83%91%E3%83%BC%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89)<br>

## Deviseのインストール
まずはDeviseのGemを入れましょう。`catalengineer2014`ディレクトリに移動をしGemfileに記述しましょう。
```
vim Gemfile
```
```ruby
source 'https://rubygems.org'
  #下記を追記
  gem `devise`
  ...
```
次にBundlerを用いてこのGemをインストールします。
```
bundle install
```
```ruby
#実行結果
...
Using devise 3.4.0
...
Your bundle is complete!
Use `bundle show [gemname]` to see where a bundled gem is installed.
```
さらにジェネレータを実行して、deviseのインストールを行いましょう。
```
rails g devise:install
```
```
#実行結果
      create  config/initializers/devise.rb
      create  config/locales/devise.en.yml
===============================================================================

Some setup you must do manually if you haven't yet:

  1. Ensure you have defined default url options in your environments files. Here
     is an example of default_url_options appropriate for a development environment
     in config/environments/development.rb:

       config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }

     In production, :host should be set to the actual host of your application.

  2. Ensure you have defined root_url to *something* in your config/routes.rb.
     For example:

       root to: "home#index"

  3. Ensure you have flash messages in app/views/layouts/application.html.erb.
     For example:

       <p class="notice"><%= notice %></p>
       <p class="alert"><%= alert %></p>

  4. If you are deploying on Heroku with Rails 3.2 only, you may want to set:

       config.assets.initialize_on_precompile = false

     On config/application.rb forcing your application to not access the DB
     or load models when precompiling your assets.

  5. You can copy Devise views (for customization) to your app by running:

       rails g devise:views

===============================================================================
```
このように手動でセットアップしてくださいとのメッセージが表示されました。一つずつのセットアップを行なっていきます！<br><br>

## ユーザモデルの作成と連携
セットアップを行う前にログイン画面を作っちゃいましょう！　まずログインに必要なのはUserの情報ですね。メールアドレスやパスワードなどが必須となってきます。実はDeviseはものすごく便利でUserモデルと連携することによってメールアドレス・パスワードなどのカラムの追加、ログイン画面の作成、その他たくさんの設定を全て自動的に行ってくれます。ユーザモデルを作成してDeviseと連携させます。
```
rails generate devise User
```
```ruby
#実行結果
  invoke  active_record
  create  db/migrate/20141023045109_devise_create_users.rb
  create  app/models/user.rb
  invoke  test_unit
  create  test/models/user_test.rb
  create  test/fixtures/users.yml
  insert  app/models/user.rb
  route   devise_for :users
```
Userモデルの作成、マイグレーションファイルの作成、ルーティングの登録などを行ってくれていますね！これのマイグレーションファイルを実行してデータベースにテーブルを作成しましょう。
```
rake db:migrate
```
```ruby
#実行結果
== 20141023045109 DeviseCreateUsers: migrating ================================
-- create_table(:users)
   -> 0.0126s
-- add_index(:users, :email, {:unique=>true})
   -> 0.0027s
-- add_index(:users, :reset_password_token, {:unique=>true})
   -> 0.0017s
== 20141023045109 DeviseCreateUsers: migrated (0.0177s) =======================
```
Userテーブルの中を見てみると、たくさんのカラムが自動作成してくれています！
```
rails console
irb(main):001:0> User
```
```ruby
#実行結果
User(id: integer, email: string, encrypted_password: string, reset_password_token: string, reset_password_sent_at: datetime, remember_created_at: datetime, sign_in_count: integer, current_sign_in_at: datetime, last_sign_in_at: datetime, current_sign_in_ip: string, last_sign_in_ip: string, created_at: datetime, updated_at: datetime)
```
さらにルーティングを見てみると、たくさんのページへのルーティングが設定されています！
```
rake routes
```
```ruby
#実行結果
                  Prefix Verb   URI Pattern                    Controller#Action
        new_user_session GET    /users/sign_in(.:format)       devise/sessions#new
            user_session POST   /users/sign_in(.:format)       devise/sessions#create
    destroy_user_session DELETE /users/sign_out(.:format)      devise/sessions#destroy
           user_password POST   /users/password(.:format)      devise/passwords#create
       new_user_password GET    /users/password/new(.:format)  devise/passwords#new
      edit_user_password GET    /users/password/edit(.:format) devise/passwords#edit
                         PATCH  /users/password(.:format)      devise/passwords#update
                         PUT    /users/password(.:format)      devise/passwords#update
cancel_user_registration GET    /users/cancel(.:format)        devise/registrations#cancel
       user_registration POST   /users(.:format)               devise/registrations#create
   new_user_registration GET    /users/sign_up(.:format)       devise/registrations#new
  edit_user_registration GET    /users/edit(.:format)          devise/registrations#edit
                         PATCH  /users(.:format)               devise/registrations#update
                         PUT    /users(.:format)               devise/registrations#update
                         DELETE /users(.:format)               devise/registrations#destroy
                    root GET    /                              notes#index
                   notes GET    /notes(.:format)               notes#index
                         POST   /notes(.:format)               notes#create
                new_note GET    /notes/new(.:format)           notes#new
               edit_note GET    /notes/:id/edit(.:format)      notes#edit
                    note GET    /notes/:id(.:format)           notes#show
                         PATCH  /notes/:id(.:format)           notes#update
                         PUT    /notes/:id(.:format)           notes#update
                         DELETE /notes/:id(.:format)           notes#destroy
```
これで完了です！それではログイン画面を見てみましょう！<br>
`rails s`でRailsサーバーを起動して`http://localhost:3000/users/sign_in`にアクセスしてください。
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-5/images/users_sign_in.jpg)

できた！
##Deviseのセットアップ
`catalengineer2014`ディレクトリに移動してください。<br>

###1. RailsプロジェクトのデフォルトのURLを指定しましょう。###
```
vim config/environments/development.rb
```
```ruby
Rails.application.configure do
  #下記を追記
  config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
...
end
```

###2. Rails起動時のルートURLを指定しましょう。###
今現段階で`rails server`コマンドによりRailsプロジェクトを起動し、`http://localhost:3000`にアクセスすると下記の画面になると思います。
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-5/images/root_rails_page.jpg)<br>
これはRailsのデフォルトページですね。`http://localhost:3000`にアクセスしたら自分のサービスのページを表示して欲しいですよね。その設定を行いましょう。
```
vim config/routes.rb
```
```ruby
Rails.application.routes.draw do
  #下記を追記
  root :to => "notes#index"
  ...
end
```
`rails server`コマンドでRailsサーバーを起動して`http://localhost:3000`にアクセスしてみてください。
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-5/images/root_note_index.jpg)<br>
Noteモデルの一覧ページ(index)が表示されるようになりましたね！<br>

###3. Notice, Alertメッセージを表示させよう。###
Userがパスワードの入力を誤った時などAlertメッセージを出したいですね。さらにログインした時にNoticeメッセージを表示させたいですね。<br>
**Alertの一例**<br>
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-5/images/alert.jpg)<br>
**Noticeの一例**<br>
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-5/images/notice.jpg)<br>

それでは設定を行いましょう。
```
vim app/views/layouts/application.html.erb
```
```css
...
<body>
  /*下記の２行を追記*/
  <p class="notice"><%= notice %></p>
  <p class="alert"><%= alert %></p>
  
  <%= yield %>

</body>
...
```
これでオッケーです！<br>
**Alert**<br>
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-5/images/alert_local.jpg)<br>
**Notice**<br>
![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-5/images/notice_local.jpg)<br>

###4. Viewを編集できるようにしよう。###
これらのログイン画面やサインアップ画面はCSSなど適用されていないので地味ですね。これらを編集するためにViewをカスタマイズするためにDeviseのViewを作成しましょう！
```
rails g devise:views
```
```ruby
#実行結果
      invoke  Devise::Generators::SharedViewsGenerator
      create    app/views/devise/shared
      create    app/views/devise/shared/_links.html.erb
      invoke    form_for
      create    app/views/devise/confirmations
      create    app/views/devise/confirmations/new.html.erb
      create    app/views/devise/passwords
      create    app/views/devise/passwords/edit.html.erb
      create    app/views/devise/passwords/new.html.erb
      create    app/views/devise/registrations
      create    app/views/devise/registrations/edit.html.erb
      create    app/views/devise/registrations/new.html.erb
      create    app/views/devise/sessions
      create    app/views/devise/sessions/new.html.erb
      create    app/views/devise/unlocks
      create    app/views/devise/unlocks/new.html.erb
      invoke    erb
      create    app/views/devise/mailer
      create    app/views/devise/mailer/confirmation_instructions.html.erb
      create    app/views/devise/mailer/reset_password_instructions.html.erb
      create    app/views/devise/mailer/unlock_instructions.html.erb
```
たくさんのViewが作成されました！これららのViewを編集することでカスタマイズができます。
###5. ログインユーザの認証 + Sign Outリンクの追加###
ログインしたユーザのみ自分が作成したページにアクセスできるようにするためには`application_controller.rb`で以下の設定を行います。`application_controller.rb`に記述することによって全てのコントローラで適用されるようになります。
```
vim app/controllers/application_controller.rb
```
```ruby
class ApplicationController < ActionController::Base
  #下記の1行を追記
  before_action :authenticate_user!
  
  ...
end
```
<br>
次にログインした後、全てのページにSign Outのリンクが表示させるように設定しましょう。
```
vim app/views/layouts/application.html.erb 
```
```css
</body>
  /*以下の3行を追記*/
  <% if user_signed_in? %>
    Signed in as <%= current_user.email %>. <%= link_to "Sign out", destroy_user_session_path, :method => :delete %>
  <% end %>

</html>
```

>###コード解説
ユーザがサインインしたかどうかを判断し、サインインしていたらそのユーザのemailアドレスを表示し、Sign outボタンを押すことによってサインアウトできるようにしています。サインアウトの際は`link_to`メソッドを使用してページ遷移しています。
```css
<%= link_to リンクを設定する文字列, リンク先のURL、オプション %>
```
`user_signed_in?`, `current_user`はヘルパーメソッドを参照<br>

![](https://github.com/CatalEngineer03/Lessons/blob/master/lesson-5/images/sign_out.jpg)<br>
できました！

##ヘルパーメソッド
上記のコードでも使用しましたが、Deviseにはたくさんの便利なヘルパーメソッドがあります。下記が一覧です。
```ruby
#ユーザのログイン認証
before_filter :authenticate_user!
```
```ruby
#ユーザがサインインしているか判断
user_signed_in?
```
```ruby
#現在サインインしているユーザの情報を取得
current_user
```
```ruby
#ユーザーのセッション情報
user_session
```
```ruby
#サインインした後のリダイレクト先
after_sign_in_path_for
```
```ruby
#サインアウトした後のリダイレクト先
after_sign_out_path_for
```
これらは非常に便利ですので、これからたくさん使っていきます！<br><br>

お疲れ様でした！