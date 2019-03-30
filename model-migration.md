## マイグレーションの作成

`rails generate migration クラス名`
クラス名は、行う処理+テーブル名とする
テーブル名は複数形

## テーブルの作成
`$ bin/rails generate migration クラス名 カラム名:データ型` 

**クラス名は"CreateXXX"**

## カラムの追加
`$ bin/rails generate migration クラス名 カラム名:データ型`  

**クラス名は"AddXXXToYYY"や"RemoveXXXFromYYY"**

[例]

```
class AddColumnTitles < ActiveRecord::Migration
  def up
    add_column :titles, :place, :string
  end

  def down
    remove_column :titles, :place, :string
  end
end
```
add_column,remove_columnの引数はテーブル名、追加するカラム名、型。

## referencesを指定
`$ bin/rails generate migration AddUserRefToProducts user:references`

```
class AddUserRefToProducts < ActiveRecord::Migration[5.0]
  def change
    add_reference :products, :user, foreign_key: true
  end
end
```

## テーブルの結合
`$ bin/rails g migration CreateJoinTableCustomerProduct customer product`

```
class CreateJoinTableCustomerProduct < ActiveRecord::Migration[5.0]
  def change
    create_join_table :customers, :products do |t|
      # t.index [:customer_id, :product_id]
      # t.index [:product_id, :customer_id]
    end
  end
end
```

## モデルを生成する
`$ bin/rails generate model Product name:string description:text`

```
class CreateProducts < ActiveRecord::Migration[5.0]
  def change
    create_table :products do |t|
      t.string :name
      t.text :description
 
      t.timestamps
    end
  end
end
```

## 型修飾子を指定

## changeメソッド
ActiveRecordがマイグレーションをロールバックする方法を自動的に理解してくれる。（サポートされているマイグレーションメソッドのみ）

## データベーステーブル周りのメソッド

```
- add_column
- add_foreign_key
- add_index
- add_reference
- add_timestamps
- change_column_default (:fromと:toの指定は省略できない)
- change_column_null
- create_join_table
- create_table
- disable_extension
- drop_join_table
- drop_table （ブロックを渡さなければならない）
- enable_extension
- remove_column（型を指定しなければならない）
- remove_foreign_key（2番目のテーブルを指定しなければならない）
- remove_index
- remove_reference
- remove_timestamps
- rename_column
- rename_index
- rename_table
```

## カラム修飾子
```
- limit: string/text/binary/integerフィールドの最大サイズを設定します。
- precision: decimalフィールドの精度 (precision) を定義します。この精度は、その数字の総桁数で表されます。
- scale: decimalフィールドの精度 (スケール: scale) を指定します。この精度は小数点以下の桁数で表されます。
- polymorphic: belongs_to関連付けで使うtypeカラムを追加します。
- null: カラムでNULL値を許可または禁止します。
- default: カラムでのデフォルト値の設定を許可します。dateなどの動的な値を使う場合は、デフォルト値は最初 (マイグレーションが実行された日付など) にしか計算されないことに注意してください。
- index: カラムにインデックスを追加します。
- comment: カラムにコメントを追加します。
```

## SQL文をそのまま使う
```
Product.connection.execute("UPDATE products SET price = 'free' WHERE 1=1")
```

## reversible
[ここを参考に](https://qiita.com/tbaba/items/3e7b62929894a0bfe4cd)

## up/downメソッド
upメソッドにはスキーマに対する変換方法を記述し、downメソッドにはupメソッドによって行われた変換を逆転する方法を記述する必要があります。

## マイグレーションの実行
あるバージョンまでのマイグレーションは以下のように実行する
```
$ bin/rails db:migrate VERSION=20080906120000
```
バージョンをアップするときは指定したバージョン含む。
バージョンをダウンするときは指定したバージョンを含まない。

## ロールバック
step数を指定したらこうなる。
`$ bin/rails db:rollback STEP=3`

## データベースを設定
`$ bin/rails db:setup`

## データベースをリセット
`$ bin/rails db:reset`

= `$ bin/rails db:drop db:setup`

## 特定のマイグレーションのみを実行
db:migrate:upまたはdb:migrate:downタスクを使う。
`$ bin/rails db:migrate:up VERSION=20080906120000`

## マイグレーションの実行結果の出力を変更
say メソッド　　
say_with_time メソッド

## マイグレーションを修正する
マイグレーションファイルを編集するのは良くない。
revertを使う。

```
require_relative '20121212123456_example_migration'
 
class FixupExampleMigration < ActiveRecord::Migration[5.0]
  def change
    revert ExampleMigration
 
    create_table(:apples) do |t|
      t.string :variety
    end
  end
end
```

ExampleMigrationを修正して、バリデーションを編集したい↓
```
class DontUseConstraintForZipcodeValidationMigration < ActiveRecord::Migration[5.0]
  def change
    revert do
      # ExampleMigrationのコードをコピー＆ペースト
      reversible do |dir|
        dir.up do
          # CHECK制約を追加
          execute <<-SQL
            ALTER TABLE distributors
              ADD CONSTRAINT zipchk
                CHECK (char_length(zipcode) = 5);
          SQL
        end
        dir.down do
          execute <<-SQL
            ALTER TABLE distributors
              DROP CONSTRAINT zipchk
          SQL
        end
      end
 
      # 以後のマイグレーションはOK
    end
  end
end
```

## スキーマ(schema)とダンプ方法
データベースの状態の情報は、スキーマファイルに保存される。
過去の膨大なマイグレーションファイルをマイグレーション時に全て実行するのではなく、スキーマファイルを読み込んでいる。
ダンプ方法は:sqlと:rubyの２つ。
config/application.rbのconfig.active_record.schema_formatで設定できる。
:rubyを指定すると、db/schema.rbに保存される。

## シードデータ
シード機能は、db/seeds.rbにRubyコードを記述してrails db:seedを実行するだけで簡単に使えます。

```
5.times do |i|
  Product.create(name: "Product ##{i}", description: "A product.")
end
```
