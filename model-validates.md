## バリデーションを通すメソッド
```
- create
- create!
- save
- save!
- update
- update!
```

## バリデーションをスキップするメソッド
```
- decrement!
- decrement_counter
- increment!
- increment_counter
- toggle!
- touch
- update_all
- update_attribute
- update_column
- update_columns
- update_counters
```

## バリデーションメソッド
valid?     エラーがなければtrue  
invalid?   エラーを含んでいるとtrue  
errors.messages 発生したエラーにアクセスできる
(newしたオブジェクトに対しては無効)

errors[:attribute]  オブジェクトの指定された属性が有効かを確認できる
errors.details[:attribute]  :errorがキーで、失敗したバイデーターのシンボルが値のハッシュを返す

## バリデーションヘルパー

## acceptance
フォームが送信された時にUI上のチェックボックスがオンになっているかを検証する。

```
class Person < ApplicationRecord
  validates :terms_of_service, acceptance: true
end
```

:message オプションあり

```
class Person < ApplicationRecord
  validates :terms_of_service, acceptance: { message: 'must be abided' }
end
```

## validates_associated
このヘルパーは、モデルが他のモデルに関連付けられていて、両方のモデルに対してバリデーションを実行する必要がある場合に使う。
ただし、両方に定義すると無限ループになる。

```
class Library < ApplicationRecord
  has_many :books
  validates_associated :books
end
```

## confirmation
2つのテキストフィールドで受け取る内容が完全に一致する必要がある場合に使う。

```
class Person < ApplicationRecord
  validates :email, confirmation: true
end
```
属性の名前は、確認したい属性名に「_confirmation」を追加したものになる。

```
<%= text_field :person, :email %>
<%= text_field :person, :email_confirmation %>
```

_confimationがnilの場合は行われないので、確認を必須にするには存在チェックする

```
class Person < ApplicationRecord  
  validates :email, confirmation: true  
  validates :email_confirmation, presence: true  
end
```

:case_sensitiveオプションは、大文字小文字の制約を変更できる。
デフォルトはtrue

```
class Person < ApplicationRecord
  validates :email, confirmation: { case_sensitive: false }
end
```

## inclusion
与えられた集合に属性の値が含まれていることを検証する。
```
class Coffee < ApplicationRecord
  validates :size, inclusion: { in: %w(small medium large),
message: "%{value} のサイズは無効です" }
end
```

## exclusion
与えられた集合に属性の値が含まれていないことを検証する。

```
class Account < ApplicationRecord
  validates :subdomain, exclusion: { in: %w(www us ca jp),
    message: "%{value}は予約済みです" }
end
```

## format
withオプションで与えられた正規表現と属性の値がマッチするかを検証する。

```
class Coffee < ApplicationRecord
  validates :size, inclusion: { in: %w(small medium large),
message: "%{value} のサイズは無効です" }
end
```

## length
属性の値の長さを検証する。

```
class Person < ApplicationRecord
  validates :name, length: { minimum: 2 }
  validates :bio, length: { maximum: 500 }
  validates :password, length: { in: 6..20 }
  validates :registration_number, length: { is: 6 }
end
```

:minimum この値より小さい値を却下する
:maximum この値より大きい値を却下する
:in 区間内でなければ却下する
:is 長さが与えられた値と等しくなければ却下する

デフォルトメッセージのカスタマイズは、:wrong_length、:too_long、:too_shortオプションを使う。

```
class Person < ApplicationRecord
  validates :bio, length: { maximum: 1000,
    too_long: "最大%{count}文字まで使えます" }
end
```

## numericality
属性に数値のみが使われていることを検証する。
整数のみにマッチさせたい場合は　`:only_integer`オプションをtrueにする。
通常は値をFloatで数値に変換する。

数値の検証はオプションで大体できる。
オプションは以下

```
:greater_than: 指定された値よりも大きくなければならないことを指定します。デフォルトのエラーメッセージは「must be greater than %{count}」です。
:greater_than_or_equal_to: 指定された値と等しいか、それよりも大きくなければならないことを指定します。デフォルトのエラーメッセージは「must be greater than or equal to %{count}」です。
:equal_to: 指定された値と等しくなければならないことを示します。デフォルトのエラーメッセージは「must be equal to %{count}」です。
:less_than: 指定された値よりも小さくなければならないことを指定します。デフォルトのエラーメッセージは「must be less than %{count}」です。
:less_than_or_equal_to: 指定された値と等しいか、それよりも小さくなければならないことを指定します。デフォルトのエラーメッセージは「must be less than or equal to %{count}」です。
:other_than: 渡した値以外の値でなければならないことを指定します。デフォルトのエラーメッセージは「must be other than %{count}」です。
:odd: trueの場合は奇数でなければなりません。デフォルトのエラーメッセージは「must be odd」です。
:even: trueの場合は偶数でなければなりません。デフォルトのエラーメッセージは「must be even」です。
allow_nil: trueオプションでnil値を許可できます。
```

## presence
属性が空でないことを確認する。

```
class Person < ApplicationRecord
  validates :name, :login, :email, presence: true
end
```

関連付けが存在するかを確認する

```
class LineItem < ApplicationRecord
  belongs_to :order
  validates :order, presence: true
end
```

関連づけられたレコードの存在が必須の場合は:inverse_ofオプションを使う

```
class Order < ApplicationRecord
  has_many :line_items, inverse_of: :order
end
```

真偽値の存在をチェックする場合

```
validates :boolean_field_name, inclusion: { in: [true, false] }
validates :boolean_field_name, exclusion: { in: [nil] }
```

## absence
属性が空であることを確認する。
https://railsguides.jp/active_record_validations.html#absence

## uniqueness
属性の値が一意で重複がないことを検証する。
https://railsguides.jp/active_record_validations.html#uniqueness

## validates_with
バリデーション専用の別クラスにレコードを渡す

```
class GoodnessValidator < ActiveModel::Validator
  def validate(record)
    if record.first_name == "Evil"
      record.errors[:base] << "これは悪人だ"
    end
  end
end
 
class Person < ApplicationRecord
  validates_with GoodnessValidator
end
```

ここ見とく
https://railsguides.jp/active_record_validations.html#validates_with

## validates_each
ブロックに対して検証をする

```
class Person < ApplicationRecord
  validates_each :name, :surname do |record, attr, value|
    record.errors.add(attr, 'must start with upper case') if value =~ /\A[a-z]/
  end
end
```

## 共通のオプション
:allow_nil
:allow_blank
:message
:on (validateのタイミング指定)

## ActiveModel::StrictValidationFailed

## 条件付きバリデーション
特定の条件を満たす場合にのみバリデーションを実行したい場合
https://railsguides.jp/active_record_validations.html#条件付きバリデーション

## カスタムバリデーション

## バリデーションエラーに対応する
errorsメソッド
ActiveModel::Errorsクラスのインスタンスを1つ返す。キーは属性名、値はすべてのエラー文字列の配列。

errors[]メソッド
特定の属性についてエラーメッセージをチェックしたい場合。

errors.add （ '<<' を使ってもいい ） エラーメッセージを追加する。
errors.full_messageメソッドは、ユーザーが読みやすいようにエラーメッセージごとに先頭に属性名を追加する。

その他確認しておく
https://railsguides.jp/active_record_validations.html#バリデーションエラーに対応する