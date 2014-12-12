## モデル実装(Association Validation 設定)


**項目内容**<br>
1. [Association]()<br>
2. [Validation]()<br>
3. [設定]()
***

## Association
### associationのタイプ
前回の授業では、associationの種類にhasOne, hasMany, HBTMといったものがあると紹介しました。実際にこのような関係性をテーブル同士で持たせるためには、以下の様な文言を各モデルに対して、関係性ごとに記述する必要があります。
* belongs_to
* has_one
* has_many
* has_many :through
* has_one :through
* has_and_belongs_to_many
まず、sensenoteでassociationを持つUserテーブルを実装します。[第五回講座のDevise導入](https://github.com/CatalEngineer03/Lessons/wiki/%E8%AA%8D%E8%A8%BC%E6%A9%9F%E8%83%BDDevise%E3%81%AE%E5%B0%8E%E5%85%A5)で行ったように、Userテーブルをdeviseを用いて実装してみましょう！<br>


## Validation
掲示板などのサイトやSNSなどを使う場合、テキストボックスに何かしらを入力し、送信ボタン等を押す機会があるかと思います。<br>
このように、ユーザがウェブアプリケーションに対して何かしらのアクションをとる時、その一つの手段として入力フォームというものがあります。<br>
この入力フォームに対して不備がないか、またサイトの機能を脅かしてしまうような入力を監視してくれるのが、このvalidationという機能になります。

* presence
* uniqueness
* length
* format
* numericality
* inclusion
* exclusion

## 設定
