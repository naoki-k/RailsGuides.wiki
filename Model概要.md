# Active Record の基礎

---

MVCで言うMの部分。
重要な機能は以下の通り。

```
- モデルおよびモデル内のデータを表現する  
- モデル同士の関連付け(アソシエーション)を表現する  
- 関連付けられているモデル間の継承階層を表現する  
- データをデータベースで永続化する前にバリデーション(検証)を行なう
- データベースをオブジェクト指向スタイルで操作する
```

---

##◇ モデルとデータベーステーブルのマッピング
単数形のモデル名を複数形にした名前のデータベーステーブルが対応づけられる。
２語以上のモデル名はアッパーキャメルケースにすると、単語間がアンダースコアで区切られて名前が付けられる。

|モデル/クラス  |テーブル/スキーマ  |
|---|---|
|Post  |Posts  |
|LineItem  |line_items  |

## ◇ 主キー
テーブル内のデータをユニークにするためのキー。
デフォルトではidというカラムが作られる。

## ◇ 外部キー
他のテーブルと関連付けする為のキー。外部キーを繋ぎ目にしてテーブルが結合される。
カラム名はテーブル名の複数形_id

## ◇ 特殊なカラム
```
- created_at: レコード作成時に現在の日付時刻が自動的に設定されます
- updated_at: レコード更新時に現在の日付時刻が自動的に設定されます
- lock_version: モデルにoptimistic lockingを追加します
- type: モデルでSingle Table Inheritanceを使う場合に指定します
- 関連付け名_type: ポリモーフィック関連付けの種類を保存します
- テーブル名_count: 関連付けにおいて、所属しているオブジェクトの数をキャッシュするのに使われます。たとえば、Articleクラスにcomments_countというカラムがあり、そこにCommentのインスタンスが多数あると、ポストごとのコメント数がここにキャッシュされます。
```

## ◇ CRUD

### create
Active Recordのオブジェクトはハッシュやブロックから作成できる。
`user = User.create(name: "David", occupation: "Code Artist")`

createメソッドは新しいレコードが1つ作成し、データベースに保存する。
newメソッドで作成したオブジェクトは保存されない。

```
user = User.new
user.name = "David"
user.occupation = "Code Artist"
```

この場合、user.saveをして初めて保存される。

### read
データベース内のデータにアクセスする。

```
# すべてのユーザーのコレクションを返す
users = User.all
```

```
# 最初のユーザーを返す
user = User.first
```

```
# Davidという名前を持つ最初のユーザーを返す
david = User.find_by(name: 'David')
```

```
# 名前がDavidで、職業がコードアーティストのユーザーをすべて返し、created_atカラムで逆順ソートする
users = User.where(name: 'David', occupation: 'Code Artist').order('created_at DESC')
```

### update
Active Recordオブジェクトを取得すると、オブジェクトの属性を変更してデータベースに保存できる。

```
user = User.find_by(name: 'David')
user.name = 'Dave'
user.save
```

```
# 上に同じ
user = User.find_by(name: 'David')
user.update(name: 'Dave')
```

### delete
Active Recordオブジェクトを取得すると、そのオブジェクトをdestroyしてデータベースから削除できる。

```
user = User.find_by(name: 'David')
user.destroy
```

```
# Davidという名前のユーザーを検索してすべて削除
User.where(name: 'David').destroy_all
 
# 全ユーザーを削除
User.destroy_all
```

## ◇ バリデーション
save、updateメソッドは、バリデーションに失敗するとfalseを返す。

[詳しくはここ](https://railsguides.jp/active_record_validations.html)

## ◇ コールバック

[詳しくはここ](https://railsguides.jp/active_record_callbacks.html)

## ◇ マイグレーション

マイグレーションファイルをもとにデータベーステーブルを作成する。