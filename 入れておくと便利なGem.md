## 開発する時に便利なGem

```
vim Gemfile
```
```ruby
  #下記を追記
  group :development do
    gem 'awesome_print'
    gem 'better_errors'
    gem 'binding_of_caller'
    gem 'pry-rails'
  end
```
次にBundlerを用いてこのGemをインストールします。
```
bundle install
```
