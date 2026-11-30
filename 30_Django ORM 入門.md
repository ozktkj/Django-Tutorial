# Django ORM 入門（MySQL編）

## この教材について

### 対象
- Pythonの基本文法（クラス、関数、with文、デコレータ）がわかる
- Djangoのプロジェクト作成（`startproject` / `startapp`）を一度やったことがある
- SQLの `SELECT` / `INSERT` / `JOIN` をなんとなく知っている

### 前提環境
| 項目 | 想定 |
|---|---|
| Python | 3.12 以降 |
| Django | 5.2 LTS 以降 |
| DB | MySQL 8.x（使うDjangoバージョンの対応表を公式ドキュメントで確認してください） |
| ドライバ | mysqlclient |

### 題材
全章を通して、次の4つのモデルを持つ「ブログアプリ」を使います。

<img src="images/blog-er.svg" alt="ブログアプリのモデル関係図：Author と Post は1対多（ForeignKey）、Post と Tag は多対多（ManyToMany）、Author と Profile は1対1（OneToOne）" width="440">

オプション章だけは、MySQL公式サンプルDB「sakila」を既存DBとして使います。

### 目次
1. ORMとは
2. MySQL接続設定
3. モデル定義とマイグレーション
4. 基本のCRUD
5. QuerySetの性質
6. 検索条件
7. リレーション
8. 集計
9. トランザクション
10. パフォーマンス入門
11. （オプション）既存DBからモデルを作る
- 付録：生SQL / Django shellでの練習

---

## 第1章 ORMとは

### 1.1 ORMが解決すること
ORM（Object-Relational Mapping）は、**DBのテーブルとプログラムのクラスを対応づける仕組み**です。

| DB側 | Django側 |
|---|---|
| テーブル | モデルクラス |
| カラム | フィールド |
| 1行（レコード） | モデルのインスタンス |
| SELECT文の結果 | QuerySet |

生SQLで書く場合と比べてみます。

```python
# 生SQL
cursor.execute(
    "SELECT id, title FROM blog_post WHERE status = %s ORDER BY published_at DESC LIMIT 10",
    ["published"],
)
rows = cursor.fetchall()  # タプルのリストが返る

# Django ORM
posts = Post.objects.filter(status="published").order_by("-published_at")[:10]
for post in posts:
    print(post.title)     # 属性でアクセスできる
```

ORMを使うメリット:
- SQLインジェクション対策（値のエスケープ）が自動で行われる
- DB製品の方言の違いをある程度吸収してくれる
- Pythonのオブジェクトとして扱えるので、リレーションをたどる処理が書きやすい

注意点:
- 実際にどんなSQLが発行されているかを意識しないと、遅いクエリや大量のクエリを発行してしまう（第10章）
- **ORMを使ってもSQLの知識は必要**です。この教材では、各操作で発行されるSQLを確認しながら進めます。

### 1.2 3つの登場人物
1. **モデル**（`models.py`）: テーブル構造をPythonクラスで定義する
2. **マイグレーション**（`migrations/`）: モデルの変更をDBに反映するための差分ファイル
3. **QuerySet**: DBへの問い合わせを表すオブジェクト。`Post.objects.filter(...)` の戻り値

---

## 第2章 MySQL接続設定

### 2.1 ドライバのインストール
DjangoからMySQLに接続するには、Python用のドライバが必要です。

| ドライバ | 特徴 |
|---|---|
| **mysqlclient** | Django公式の推奨。C拡張で高速。ビルドにMySQLの開発用ライブラリが必要 |
| PyMySQL | Pure Python でインストールが簡単。`pymysql.install_as_MySQLdb()` で代用する |

この教材では mysqlclient を使います。

```bash
# Ubuntu / Debian
sudo apt install python3-dev default-libmysqlclient-dev build-essential pkg-config

# macOS (Homebrew)
brew install mysql-client pkg-config
export PKG_CONFIG_PATH="$(brew --prefix)/opt/mysql-client/lib/pkgconfig"

# 共通
pip install mysqlclient
```

### 2.2 データベースとユーザーの作成
MySQLにログインして、教材用のDBとユーザーを作ります。

```sql
CREATE DATABASE blog
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;

CREATE USER 'blog_user'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON blog.* TO 'blog_user'@'localhost';

-- テスト実行時にDjangoがテスト用DB（test_blog）を作るため
GRANT ALL PRIVILEGES ON test_blog.* TO 'blog_user'@'localhost';
```

- **`utf8mb4`** を必ず使います。MySQLの `utf8`（= `utf8mb3`）は3バイトまでしか扱えず、絵文字や一部の漢字が保存できません。
- **照合順序（COLLATION）** `utf8mb4_0900_ai_ci` は「アクセントを区別しない（ai）・大文字小文字を区別しない（ci）」比較ルールです。これが第6章で検索結果に影響します。

### 2.3 settings.py の設定

```python
# config/settings.py
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        "NAME": "blog",
        "USER": "blog_user",
        "PASSWORD": "password",   # 実運用では環境変数から読み込む
        "HOST": "127.0.0.1",
        "PORT": "3306",
        "OPTIONS": {
            "charset": "utf8mb4",
            # 不正な値を黙って切り詰めず、エラーにする
            "init_command": "SET sql_mode='STRICT_TRANS_TABLES'",
        },
    }
}
```

**strictモードを設定する理由**
strictモードでないMySQLは、`max_length=50` のカラムに100文字を入れようとすると、**エラーにせず50文字に切り詰めて保存**します。データが黙って壊れるのを防ぐため、Djangoもstrictモードの設定を推奨しており、未設定だと `check` コマンドで警告（`mysql.W002`）が出ます。

> **パスワードの扱い**: `settings.py` に直接書くのは学習用だけにしてください。実務では `os.environ["DB_PASSWORD"]` や django-environ などで環境変数から読み込みます。

### 2.4 （補足）タイムゾーン

> **補足：タイムゾーンの設定**
> `settings.py` では、`TIME_ZONE = "Asia/Tokyo"` にして、`USE_TZ = True`（新規プロジェクトのデフォルト）はそのままにしておきます。
>
> このとき、Djangoは日時をUTCに変換してDBに保存し、画面表示などでは日本時間に戻します。そのため `dbshell` などでDBを直接見ると、日本時間より9時間前の値になっています。
>
> また、`published_at__year` のような日付ルックアップ（第6章）や `TruncMonth`（第8章）を使うには、MySQL側にタイムゾーン情報を読み込んでおく必要があります。読み込まれていないと、結果が何もヒットしません。必要なのは `UTC` と `Asia/Tokyo` の2つだけなので、個別に読み込みます。
>
> ```bash
> # MySQLサーバー側で1回だけ実行
> mysql_tzinfo_to_sql /usr/share/zoneinfo/UTC UTC | mysql -u root -p mysql
> mysql_tzinfo_to_sql /usr/share/zoneinfo/Asia/Tokyo Asia/Tokyo | mysql -u root -p mysql
> ```
>
> 読み込めたかどうかは、次のSQLで確認できます。`NULL` ではなく `2026-01-01 09:00:00` が返れば成功です。
>
> ```sql
> SELECT CONVERT_TZ('2026-01-01 00:00:00', 'UTC', 'Asia/Tokyo');
> ```

### 2.5 ストレージエンジン
MySQL 8 のデフォルトは **InnoDB** です。**MyISAM** のテーブルでは、**トランザクションも外部キー制約も効きません**（第9章が成り立たなくなります）。

新しく作るテーブルに使われるエンジンを確認します。`InnoDB` と表示されればOKです。

```sql
SELECT @@default_storage_engine;
```

### 2.6 接続確認

```bash
python manage.py check
python manage.py migrate        # Django標準テーブルが作られればOK
python manage.py dbshell        # mysqlクライアントが起動する
```

`migrate` の後なら、作られたテーブルのエンジンも確認できます（`dbshell` の中で実行）。`migrate` の前に実行すると、テーブルがまだないため `Empty set` になります。

```sql
SELECT TABLE_NAME, ENGINE FROM information_schema.TABLES WHERE TABLE_SCHEMA = 'blog';
```

---

## 第3章 モデル定義とマイグレーション

### 3.1 ブログアプリのモデル

```bash
python manage.py startapp blog
```

`settings.py` の `INSTALLED_APPS` に `"blog"` を追加してから、モデルを書きます。

```python
# blog/models.py
from django.db import models


class Author(models.Model):
    name = models.CharField("名前", max_length=100)
    email = models.EmailField("メール", unique=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ["name"]
        verbose_name = "著者"
        verbose_name_plural = "著者"

    def __str__(self):
        return self.name


class Profile(models.Model):
    author = models.OneToOneField(Author, on_delete=models.CASCADE, related_name="profile")
    bio = models.TextField("自己紹介", blank=True)
    website = models.URLField(blank=True)

    def __str__(self):
        return f"{self.author.name} のプロフィール"


class Tag(models.Model):
    name = models.CharField(max_length=50, unique=True)

    def __str__(self):
        return self.name


class Post(models.Model):
    class Status(models.TextChoices):
        DRAFT = "draft", "下書き"
        PUBLISHED = "published", "公開"

    author = models.ForeignKey(Author, on_delete=models.CASCADE, related_name="posts")
    tags = models.ManyToManyField(Tag, related_name="posts", blank=True)
    title = models.CharField("タイトル", max_length=200)
    slug = models.SlugField(max_length=200, unique=True)
    body = models.TextField("本文")
    status = models.CharField(max_length=10, choices=Status.choices, default=Status.DRAFT)
    views = models.PositiveIntegerField(default=0)
    published_at = models.DateTimeField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-published_at"]
        indexes = [models.Index(fields=["status", "published_at"])]

    def __str__(self):
        return self.title
```

### 3.2 よく使うフィールド型

| フィールド | MySQLの型 | 用途 |
|---|---|---|
| `CharField(max_length=n)` | `varchar(n)` | 短い文字列。`max_length` 必須 |
| `TextField` | `longtext` | 長い文字列 |
| `IntegerField` | `int` | 整数 |
| `PositiveIntegerField` | `int unsigned` | 0以上の整数 |
| `BigAutoField` | `bigint AUTO_INCREMENT` | 主キー（デフォルト） |
| `BooleanField` | `bool`（`tinyint(1)`） | 真偽値 |
| `DecimalField(max_digits, decimal_places)` | `decimal` | 金額など誤差を許さない数値 |
| `DateField` / `DateTimeField` | `date` / `datetime(6)` | 日付 / 日時 |
| `EmailField` / `URLField` / `SlugField` | `varchar` | バリデーション付きの文字列 |
| `JSONField` | `json` | JSONデータ |

主キーを書かない場合は、`settings.DEFAULT_AUTO_FIELD`（新規プロジェクトでは `BigAutoField`）の `id` が自動で付きます。

### 3.3 フィールドオプション

| オプション | 意味 | 影響する場所 |
|---|---|---|
| `null=True` | DBにNULLを許可 | DB |
| `blank=True` | フォームで空欄を許可 | バリデーション |
| `default=値` | 初期値 | Python側 |
| `unique=True` | 重複を禁止 | DB（ユニークインデックス） |
| `db_index=True` | インデックスを作る | DB |
| `choices=...` | 選択肢を限定する | バリデーション・管理画面 |

**`null` と `blank` の使い分け**
- 文字列系（`CharField` / `TextField`）は `null=True` を付けず、空は `""` で表すのがDjangoの慣例です。「NULL」と「空文字」の2種類の"空"ができるのを避けるためです。
- 日時や数値で「未設定」を表したいときは `null=True, blank=True` をセットで使います（例: `published_at`）。

### 3.4 MySQL固有の注意点

**① インデックスを張る文字列の長さ**
InnoDB のインデックスキーには長さの上限があります（MySQL 8 の標準設定で3072バイト）。`utf8mb4` は1文字最大4バイトなので、**ユニーク・インデックス付きの `CharField` は 768文字以下**にしておきます。古いMySQL（行フォーマットがCOMPACTなど）では上限が767バイト、つまり191文字になります。

**② `TextField` にはユニーク制約やインデックスを張れない**
MySQLの `TEXT` / `BLOB` 型は、インデックスに長さ指定が必要なためです。検索や一意性が必要なら `CharField` を使います。

**③ 大文字小文字を区別したいカラム**
照合順序が `_ci` なので、`unique=True` のカラムでは `"Django"` と `"django"` が**重複とみなされます**。区別したい場合はカラム単位で照合順序を指定します。

```python
code = models.CharField(max_length=20, unique=True, db_collation="utf8mb4_bin")
```

### 3.5 マイグレーション

```bash
python manage.py makemigrations blog   # モデルの差分からマイグレーションファイルを作成
python manage.py sqlmigrate blog 0001  # 実際に発行されるSQLを確認（実行はしない）
python manage.py migrate               # DBに反映
python manage.py showmigrations        # 適用状況を確認
```

`sqlmigrate` の出力例（一部）:

```sql
CREATE TABLE `blog_post` (
  `id` bigint AUTO_INCREMENT NOT NULL PRIMARY KEY,
  `title` varchar(200) NOT NULL,
  `slug` varchar(200) NOT NULL UNIQUE,
  ...
  `author_id` bigint NOT NULL
);
ALTER TABLE `blog_post` ADD CONSTRAINT `blog_post_author_id_..._fk_blog_author_id`
  FOREIGN KEY (`author_id`) REFERENCES `blog_author` (`id`);
```

- テーブル名は `アプリ名_モデル名の小文字`（`blog_post`）になります。
- `ForeignKey` は `フィールド名_id` というカラム（`author_id`）になります。
- `ManyToManyField` は中間テーブル `blog_post_tags` が自動で作られます。

> **MySQLとマイグレーションの注意**: MySQLはDDL（`CREATE` / `ALTER`）をトランザクションで囲めません。マイグレーションが途中で失敗すると、**途中までの変更が残ったまま**になります。本番適用前に `sqlmigrate` で内容を確認し、バックアップを取ってから実行しましょう。

### 演習 3
1. `Post` に「おすすめ記事」を表す `is_featured`（真偽値、初期値 False）を追加して、マイグレーションを作成・適用してください。
2. 作られたマイグレーションのSQLを `sqlmigrate` で確認してください。

#### 解答例

```python
is_featured = models.BooleanField(default=False)
```

```bash
python manage.py makemigrations blog
python manage.py sqlmigrate blog 0002
python manage.py migrate
```

---

## 第4章 基本のCRUD

以降の章では Django shell で操作します。

```bash
python manage.py shell
```

```python
from blog.models import Author, Profile, Tag, Post
```

### 4.1 作成（Create）

```python
# 方法1: create() — インスタンス作成とINSERTを一度に行う
alice = Author.objects.create(name="Alice", email="alice@example.com")

# 方法2: インスタンスを作ってから save()
bob = Author(name="Bob", email="bob@example.com")
bob.save()

# 外部キーはインスタンスで渡す
post = Post.objects.create(
    author=alice,
    title="Django ORM入門",
    slug="django-orm-intro",
    body="本文です",
)
print(post.id)  # INSERT後に主キーが入る
```

**get_or_create / update_or_create**

```python
# なければ作る。戻り値は (オブジェクト, 作成したかどうか)
tag, created = Tag.objects.get_or_create(name="Python")

# あれば更新、なければ作成
author, created = Author.objects.update_or_create(
    email="alice@example.com",       # 検索条件
    defaults={"name": "Alice Smith"}, # 更新する値
)
```

### 4.2 取得（Read）

```python
Author.objects.all()                        # 全件
Author.objects.get(pk=1)                    # 1件（主キー）
Author.objects.get(email="bob@example.com") # 1件（条件）
Post.objects.filter(status="published")     # 条件に合うもの
Post.objects.exclude(status="published")    # 条件に合わないもの
```

`get()` は**ちょうど1件**を返すメソッドです。0件・複数件のときは例外になります。

```python
try:
    author = Author.objects.get(email="nobody@example.com")
except Author.DoesNotExist:
    print("見つかりません")
except Author.MultipleObjectsReturned:
    print("複数見つかりました")
```

ビューの中では、見つからないときに404を返す `get_object_or_404` がよく使われます。

```python
from django.shortcuts import get_object_or_404

post = get_object_or_404(Post, slug=slug, status="published")
```

### 4.3 更新（Update）

```python
# 方法1: 1件を取得して save()
post = Post.objects.get(slug="django-orm-intro")
post.title = "Django ORM入門（改訂版）"
post.save()                          # 全カラムをUPDATE
post.save(update_fields=["title"])   # 指定カラムだけUPDATE

# 方法2: QuerySet.update() — まとめて1本のUPDATE文
Post.objects.filter(status="draft").update(status="published")
```

`update()` の注意点:
- モデルの `save()` は**呼ばれません**。`save()` をオーバーライドした処理やシグナル（`pre_save` / `post_save`）は動きません。
- `auto_now=True` のフィールド（`updated_at`）も**自動では更新されません**。必要なら一緒に指定します。

```python
from django.utils import timezone
Post.objects.filter(status="draft").update(status="published", updated_at=timezone.now())
```

### 4.4 削除（Delete）

```python
post = Post.objects.get(slug="django-orm-intro")
post.delete()

# まとめて削除。戻り値は (削除件数, モデルごとの件数)
Post.objects.filter(status="draft").delete()
```

`on_delete=models.CASCADE` のため、`Author` を削除するとその著者の `Post` も一緒に削除されます（第7章）。

### 演習 4
1. 著者「Carol」（carol@example.com）を作成し、記事を2件作ってください。
2. Carol の記事のうち1件を公開状態（`status="published"`、`published_at` は現在時刻）に更新してください。
3. 存在しない slug で `get()` したときの例外を捕まえて、メッセージを表示してください。
4. **第5章以降で使う練習データを登録します。** 次の条件で、著者と記事をまとめて作成してください。
   - 著者「Dave」「Eve」「Frank」の3人を作る（メールアドレスは `名前の小文字@example.com`）
   - 1人につき、次の7つのテーマで記事を1件ずつ作る（合計21件）
     「Django入門」「MySQL入門」「QuerySetの基本」「リレーション」「トランザクション」「集計」「パフォーマンス」
   - タイトルは `テーマ（著者名）`、slug は `著者名の小文字-番号`（例: `dave-1`）
   - 4件に1件は下書き、それ以外は公開にする
   - 公開記事の `published_at` は2025年10月1日から15日ずつずらし、`views` にはばらつきのある値を入れる
   - 5件に1件は `is_featured=True` にする（演習3で追加したフィールド）

#### 解答例

```python
from django.utils import timezone

carol = Author.objects.create(name="Carol", email="carol@example.com")
p1 = Post.objects.create(author=carol, title="記事1", slug="carol-1", body="...")
p2 = Post.objects.create(author=carol, title="記事2", slug="carol-2", body="...")

p1.status = Post.Status.PUBLISHED
p1.published_at = timezone.now()
p1.save()

try:
    Post.objects.get(slug="no-such-post")
except Post.DoesNotExist:
    print("記事が見つかりません")
```

4 の解答例:

```python
from datetime import datetime, timedelta
from django.utils import timezone

topics = ["Django入門", "MySQL入門", "QuerySetの基本", "リレーション",
          "トランザクション", "集計", "パフォーマンス"]
base = timezone.make_aware(datetime(2025, 10, 1))

n = 0  # 通し番号（0〜20）
for name in ["Dave", "Eve", "Frank"]:
    author, _ = Author.objects.get_or_create(
        email=f"{name.lower()}@example.com",
        defaults={"name": name},
    )
    for i, topic in enumerate(topics, start=1):
        published = n % 4 != 0            # 4件に1件は下書き
        Post.objects.create(
            author=author,
            title=f"{topic}（{name}）",
            slug=f"{name.lower()}-{i}",
            body=f"{topic}についての記事です。",
            status=Post.Status.PUBLISHED if published else Post.Status.DRAFT,
            published_at=base + timedelta(days=15 * n) if published else None,
            views=(n * 137) % 2000 if published else 0,
            is_featured=(n % 5 == 0),
        )
        n += 1
```

登録できたか確認します。

```python
Post.objects.filter(slug__regex=r"^(dave|eve|frank)-").count()   # 21
Post.objects.filter(author__name__in=["Dave", "Eve", "Frank"], status="draft").count()  # 6
```

- 公開日は2025年10月〜2026年7月に分かれるので、第6章の `published_at__year` の演習で2025年と2026年の違いを確かめられます。
- slug は `unique=True` なので、**このコードを2回実行すると `IntegrityError` になります。** やり直したいときは、先に `Post.objects.filter(author__name__in=["Dave", "Eve", "Frank"]).delete()` で消してから実行してください。
- `author__name__in` などの書き方は、第6章・第7章で説明します。

---

## 第5章 QuerySetの性質

### 5.1 遅延評価
QuerySetは**作っただけではSQLを発行しません**。中身が本当に必要になった時点で初めてDBに問い合わせます。

```python
qs = Post.objects.filter(status="published")  # まだSQLは発行されない
qs = qs.filter(author__name="Alice")          # まだ
qs = qs.order_by("-published_at")             # まだ

for post in qs:                               # ここで初めてSQLが1回発行される
    print(post.title)
```

SQLが発行されるタイミング:
- `for` で回す
- `list(qs)` / `len(qs)` / `bool(qs)`（`if qs:`）
- `qs[0]` のようにインデックスで1件取り出す
- `get()` / `first()` / `last()` / `count()` / `exists()` / `aggregate()`
- shell で `qs` をそのまま表示する（`repr`）

### 5.2 結果のキャッシュ
一度評価したQuerySetは結果をキャッシュします。

```python
qs = Post.objects.all()
list(qs)  # SQL発行
list(qs)  # キャッシュを使う（SQLなし）

# 毎回新しいQuerySetを作ると、毎回SQLが発行される
list(Post.objects.all())
list(Post.objects.all())
```

### 5.3 メソッドチェーン
`filter()` などは**新しいQuerySetを返す**ので、つなげて書けます。元のQuerySetは変わりません。

```python
published = Post.objects.filter(status="published")
popular = published.filter(views__gte=1000)   # published 自体は変わらない
```

### 5.4 並べ替え・件数制限・存在確認

```python
Post.objects.order_by("-published_at", "title")  # 降順は先頭に "-"
Post.objects.order_by("?")                       # ランダム（大きいテーブルでは遅い）

Post.objects.all()[:10]       # LIMIT 10
Post.objects.all()[10:20]     # LIMIT 10 OFFSET 10（負のインデックスは使えない）

Post.objects.first()          # 先頭1件（なければ None）
Post.objects.filter(status="published").count()   # SELECT COUNT(*)
Post.objects.filter(slug="x").exists()            # 存在確認だけ（速い）
```

「あるかどうか」だけを知りたいときは `exists()`、件数だけが欲しいときは `count()` を使います。`len(qs)` は全件を取得してから数えるので無駄が多くなります。

### 5.5 発行されるSQLを確認する

```python
qs = Post.objects.filter(status="published").order_by("-published_at")[:5]
print(qs.query)
```

```sql
SELECT `blog_post`.`id`, `blog_post`.`author_id`, ... FROM `blog_post`
WHERE `blog_post`.`status` = published
ORDER BY `blog_post`.`published_at` DESC LIMIT 5
```

> `print(qs.query)` の出力は確認用で、値のクォートが省略されることがあります。そのままコピーして実行できるSQLとは限りません。

実行計画を見るには `explain()` を使います。

```python
print(Post.objects.filter(status="published").explain())
```

実際に発行されたSQLの一覧は、`DEBUG = True` のときに `connection.queries` で見られます。

```python
from django.db import connection, reset_queries

reset_queries()
list(Post.objects.all())
print(len(connection.queries))
print(connection.queries[-1]["sql"])
```

### 演習 5
1. 次のコードでSQLは何回発行されるか、予想してから `connection.queries` で確かめてください。

```python
qs = Post.objects.filter(status="published")
if qs:
    for p in qs:
        print(p.title)
print(qs.count())
```

#### 解答

**1回**です。`if qs:` で評価されて結果がキャッシュされ、`for` はキャッシュを使います。評価済みのQuerySetに対する `count()` もキャッシュの件数を返します。
`if qs:` を `if qs.exists():` に変えると、`exists()` で1回、`for` で1回、`count()` で1回の計3回になります（`exists()` は結果をキャッシュしないため）。

---

## 第6章 検索条件

### 6.1 フィールドルックアップ
`フィールド名__ルックアップ名=値` の形で条件を書きます。

| ルックアップ | 意味 | 例 |
|---|---|---|
| `exact` | 等しい（省略可） | `title="Django"` |
| `iexact` | 大文字小文字を無視して等しい | `title__iexact="django"` |
| `contains` / `icontains` | 部分一致 | `title__icontains="orm"` |
| `startswith` / `endswith` | 前方・後方一致 | `slug__startswith="django"` |
| `gt` / `gte` / `lt` / `lte` | 大小比較 | `views__gte=100` |
| `in` | いずれかに一致 | `status__in=["draft", "published"]` |
| `range` | 範囲（BETWEEN） | `views__range=(100, 500)` |
| `isnull` | NULLかどうか | `published_at__isnull=True` |
| `date` / `year` / `month` | 日時の一部 | `published_at__year=2026` |
| `regex` | 正規表現 | `slug__regex=r"^django-\d+$"` |

```python
# 2026年に公開された、閲覧数100以上の記事
Post.objects.filter(published_at__year=2026, views__gte=100)
```

`filter()` に複数の条件を書くと **AND** になります。

### 6.2 MySQLの照合順序と検索結果
照合順序が `utf8mb4_0900_ai_ci` のとき、MySQLでのルックアップの挙動は次のとおりです。

| ルックアップ | 発行されるSQL（概略） | 大文字小文字 |
|---|---|---|
| `exact` | `= 'django'` | **区別しない**（照合順序が `_ci` のため） |
| `iexact` | `LIKE 'django'` | 区別しない |
| `contains` | `LIKE BINARY '%django%'` | **区別する** |
| `icontains` | `LIKE '%django%'` | 区別しない |

つまりMySQLでは、

```python
Tag.objects.filter(name="python")   # "Python" もヒットする
Tag.objects.filter(name__contains="python")  # "Python" はヒットしない
```

となります。PostgreSQLなど他のDBとは結果が変わるため、DBを移行するときに問題になりやすいポイントです。また `_ai`（アクセント非区別）のため、`"cafe"` で `"café"` がヒットすることもあります。

### 6.3 Qオブジェクト（OR / NOT）
`Q` を使うと、ORやNOTを含む複雑な条件を書けます。

```python
from django.db.models import Q

# タイトルか本文に "Django" を含む（OR）
Post.objects.filter(Q(title__icontains="django") | Q(body__icontains="django"))

# 下書きではない（NOT）
Post.objects.filter(~Q(status="draft"))

# 組み合わせ: 公開済み AND (閲覧数1000以上 OR おすすめ)
Post.objects.filter(
    Q(status="published") & (Q(views__gte=1000) | Q(is_featured=True))
)
```

`Q` とキーワード引数を混ぜるときは、**`Q` を先に書きます**。

```python
Post.objects.filter(Q(views__gte=1000) | Q(is_featured=True), status="published")
```

### 6.4 Fオブジェクト（フィールド同士の比較・更新）
`F` は「DB上のカラムの値」を表します。

```python
from django.db.models import F

# 作成後に更新された記事（updated_at > created_at）
Post.objects.filter(updated_at__gt=F("created_at"))

# 閲覧数を1増やす（DB側で計算される）
Post.objects.filter(pk=1).update(views=F("views") + 1)
```

**なぜ F を使うのか — 競合状態（レースコンディション）**

```python
# NG: 2人が同時にアクセスすると、片方の加算が消えることがある
post = Post.objects.get(pk=1)   # 2人とも views=10 を読む
post.views += 1                 # 2人とも 11 にする
post.save()                     # 結果は 11（本当は 12 になるべき）

# OK: UPDATE blog_post SET views = views + 1 WHERE id = 1
Post.objects.filter(pk=1).update(views=F("views") + 1)
```

`F` を使うと計算がDBの中で1つのUPDATE文として行われるので、加算が消えません。より複雑な「読んでから書く」処理を安全に行う方法は、第9章の `select_for_update()` で扱います。

### 演習 6
1. タイトルに「入門」を含み、2026年以降に公開された記事を取得してください。
2. 「下書き」または「閲覧数が0」の記事を取得してください。
3. `Tag.objects.filter(name="python")` と `Tag.objects.filter(name__contains="python")` の結果の違いを、`Python` タグを作って確かめてください。

#### 解答例

```python
from datetime import datetime
from django.db.models import Q
from django.utils import timezone

start = timezone.make_aware(datetime(2026, 1, 1))
Post.objects.filter(title__contains="入門", published_at__gte=start)

Post.objects.filter(Q(status="draft") | Q(views=0))

Tag.objects.create(name="Python")
Tag.objects.filter(name="python")            # ヒットする
Tag.objects.filter(name__contains="python")  # ヒットしない
```

---

## 第7章 リレーション

### 7.1 ForeignKey（多対1）

```python
author = models.ForeignKey(Author, on_delete=models.CASCADE, related_name="posts")
```

**on_delete の選び方**（参照先＝Author が削除されたとき、Post をどうするか）

| 値 | 動作 | 使いどころ |
|---|---|---|
| `CASCADE` | 一緒に削除 | 親がないと意味がないデータ（記事のコメントなど） |
| `PROTECT` | 削除を禁止（`ProtectedError`） | 誤削除を防ぎたいマスタ |
| `RESTRICT` | 基本は禁止。別のCASCADEで同時に消える場合だけ許可 | PROTECTより細かく制御したいとき |
| `SET_NULL` | NULLにする（`null=True` が必要） | 親が消えても残したいデータ |
| `SET_DEFAULT` | 初期値にする | 「退会ユーザー」などに付け替えたいとき |
| `DO_NOTHING` | Django側では何もしない | DB側の制約に任せるとき（inspectdbの出力など） |

> Djangoの `CASCADE` は、DBの `ON DELETE CASCADE` ではなく**Django側で関連レコードを探して削除**しています。そのため、`delete()` の前に関連レコードを検索するクエリが発行されます。

**正参照と逆参照**

```python
post = Post.objects.get(pk=1)
post.author          # 正参照: 記事 → 著者（1件）
post.author_id       # 外部キーの値だけ（追加のクエリなし）

alice = Author.objects.get(name="Alice")
alice.posts.all()    # 逆参照: 著者 → 記事（複数）。related_name で決めた名前
alice.posts.filter(status="published")
alice.posts.create(title="新しい記事", slug="new-post", body="...")
```

`related_name` を指定しないと、逆参照の名前は `post_set` になります。わかりやすさのため、教材では常に指定します。

### 7.2 ManyToManyField（多対多）

```python
tags = models.ManyToManyField(Tag, related_name="posts", blank=True)
```

```python
post = Post.objects.get(pk=1)
python, _ = Tag.objects.get_or_create(name="Python")
django, _ = Tag.objects.get_or_create(name="Django")

post.tags.add(python, django)   # 追加
post.tags.remove(python)        # 外す
post.tags.set([python, django]) # 指定したものだけにする
post.tags.clear()               # 全部外す
post.tags.all()

python.posts.all()              # 逆参照: タグ → 記事
```

**中間テーブルに項目を持たせたい場合**は `through` で中間モデルを自分で定義します。

```python
class Post(models.Model):
    ...
    tags = models.ManyToManyField(Tag, through="PostTag", related_name="posts")


class PostTag(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    tag = models.ForeignKey(Tag, on_delete=models.CASCADE)
    added_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["post", "tag"], name="unique_post_tag"),
        ]
```

### 7.3 OneToOneField（1対1）

```python
author = models.OneToOneField(Author, on_delete=models.CASCADE, related_name="profile")
```

```python
alice = Author.objects.get(name="Alice")
Profile.objects.create(author=alice, bio="Djangoが好きです")

alice.profile.bio   # 逆参照は1件なので .all() は不要
```

プロフィールがまだない著者で `alice.profile` にアクセスすると `Profile.DoesNotExist` になります。`hasattr(alice, "profile")` で事前に確認できます。

### 7.4 リレーションをまたいだ検索
`__` でリレーションをたどって条件を書けます。SQLでは `JOIN` になります。

```python
# 著者名が Alice の記事
Post.objects.filter(author__name="Alice")

# "Django" タグが付いた記事
Post.objects.filter(tags__name="Django")

# 公開済みの記事を持つ著者（重複を除く）
Author.objects.filter(posts__status="published").distinct()

# プロフィールにWebサイトを登録している著者の記事
Post.objects.filter(author__profile__website__gt="")
```

**多対多・逆参照での `distinct()`**
逆参照やM2Mで絞り込むと、JOINの結果として**同じ行が複数回返る**ことがあります。上の例で Alice が公開記事を3件持っていれば、Alice が3回出てきます。重複が困る場合は `distinct()` を付けます。

**filter を分けるかどうかで意味が変わる**

```python
# 「Django タグ」かつ「閲覧数1000以上」を満たす記事を1件でも持つ著者
Author.objects.filter(posts__tags__name="Django", posts__views__gte=1000)

# 「Django タグの記事」を持ち、かつ「閲覧数1000以上の記事」も持つ著者（別の記事でもよい）
Author.objects.filter(posts__tags__name="Django").filter(posts__views__gte=1000)
```

### 演習 7
1. Alice の記事に「Python」「Django」タグを付けてください。
2. 「Django」タグが付いた記事を書いている著者の一覧を、重複なしで取得してください。
3. 著者を削除すると記事がどうなるか、確かめてください。次に `on_delete=models.PROTECT` に変えて、何が起こるか確かめてください。

#### 解答例

```python
alice = Author.objects.get(name="Alice")
python, _ = Tag.objects.get_or_create(name="Python")
django, _ = Tag.objects.get_or_create(name="Django")
for post in alice.posts.all():
    post.tags.add(python, django)

Author.objects.filter(posts__tags__name="Django").distinct()

# CASCADE の場合: 著者の記事も削除される
# PROTECT に変えてマイグレーションした場合:
from django.db.models import ProtectedError
try:
    alice.delete()
except ProtectedError as e:
    print("記事があるので削除できません", e)
```

---

## 第8章 集計

### 8.1 aggregate() — 全体を集計して1つの値にする

```python
from django.db.models import Avg, Count, Max, Min, Sum

Post.objects.aggregate(Sum("views"))
# {'views__sum': 12345}

Post.objects.filter(status="published").aggregate(
    total=Sum("views"),
    average=Avg("views"),
    latest=Max("published_at"),
)
# {'total': 12000, 'average': 400.0, 'latest': datetime(...)}
```

`aggregate()` は QuerySet ではなく**辞書**を返します。対象が0件のとき `Sum` は `None` になるので注意してください（`Coalesce` で0にできます）。

```python
from django.db.models.functions import Coalesce
Post.objects.filter(views__gt=10**9).aggregate(total=Coalesce(Sum("views"), 0))
```

### 8.2 annotate() — 1行ごとに集計値を付ける

```python
# 著者ごとの記事数
authors = Author.objects.annotate(post_count=Count("posts"))
for a in authors:
    print(a.name, a.post_count)

# 付けた値で絞り込み・並べ替えもできる
Author.objects.annotate(post_count=Count("posts")).filter(post_count__gte=3).order_by("-post_count")
```

| | aggregate() | annotate() |
|---|---|---|
| 戻り値 | 辞書 | QuerySet |
| 単位 | 全体で1つ | 1行ごと |
| SQL | `SELECT SUM(...)` | `SELECT ..., COUNT(...) ... GROUP BY` |

### 8.3 条件付き集計

```python
# 著者ごとの「公開記事数」と「下書き数」
Author.objects.annotate(
    published=Count("posts", filter=Q(posts__status="published")),
    drafts=Count("posts", filter=Q(posts__status="draft")),
)
```

### 8.4 values() と組み合わせて GROUP BY

```python
# ステータスごとの記事数
Post.objects.values("status").annotate(count=Count("id")).order_by("status")
# <QuerySet [{'status': 'draft', 'count': 3}, {'status': 'published', 'count': 7}]>

# 月ごとの公開数
from django.db.models.functions import TruncMonth
(
    Post.objects.filter(status="published")
    .annotate(month=TruncMonth("published_at"))
    .values("month")
    .annotate(count=Count("id"))
    .order_by("month")
)
```

`values()` → `annotate()` の順に書くと、`values()` で指定したカラムで GROUP BY されます。順番を逆にすると意味が変わるので注意してください。`TruncMonth` で結果が空になる場合は、第2.4節の補足を確認してください。

### 8.5 複数の集計を同時に行うときの落とし穴

```python
# NG: 記事数とタグ数が掛け算されて大きくなる
Author.objects.annotate(post_count=Count("posts"), tag_count=Count("posts__tags"))

# OK: distinct=True で重複を除く
Author.objects.annotate(
    post_count=Count("posts", distinct=True),
    tag_count=Count("posts__tags", distinct=True),
)
```

複数のJOINが重なると行が増えるためです。`Sum` の場合は `distinct` で解決できないことがあるので、サブクエリ（`Subquery`）を使うか、集計を分けて実行します。

### 演習 8
1. 全記事の閲覧数の合計と平均を求めてください。
2. タグごとの記事数を、多い順に並べてください。
3. 公開記事が1件もない著者を取得してください。

#### 解答例

```python
Post.objects.aggregate(total=Sum("views"), avg=Avg("views"))

Tag.objects.annotate(post_count=Count("posts")).order_by("-post_count")

Author.objects.annotate(
    published=Count("posts", filter=Q(posts__status="published"))
).filter(published=0)
```

---

## 第9章 トランザクション

### 9.1 トランザクションとは
複数のSQLを「**全部成功するか、全部なかったことにするか**」の1つの単位にまとめる仕組みです。

例: 「記事を公開する」と「著者の公開記事数を+1する」は、片方だけ成功すると数が合わなくなります。

```
BEGIN;
UPDATE blog_post SET status='published' WHERE id=1;
UPDATE blog_authorstats SET published_count = published_count + 1 WHERE author_id=1;
COMMIT;   -- 途中でエラーなら ROLLBACK
```

> MySQLでトランザクションが効くのは **InnoDB** テーブルだけです（第2章）。

### 9.2 Djangoのデフォルトはオートコミット
Djangoは特に指定しなければ**オートコミット**モードで動きます。`save()` や `update()` などの1つひとつのSQLが、その場ですぐにコミットされます。

```python
post.status = "published"
post.save()                  # ここでコミット済み
stats.published_count += 1
stats.save()                 # ここでエラーになっても、上の save() は戻らない
```

### 9.3 transaction.atomic
複数の処理をまとめるには `transaction.atomic` を使います。ブロック内で例外が起きると**ロールバック**、正常に抜けると**コミット**されます。

**with文で使う**

```python
from django.db import transaction

def publish(post):
    with transaction.atomic():
        post.status = Post.Status.PUBLISHED
        post.published_at = timezone.now()
        post.save()
        AuthorStats.objects.filter(author=post.author).update(
            published_count=F("published_count") + 1
        )
        # ここで例外が起きれば、上の2つの変更はどちらも取り消される
```

**デコレータで使う**

```python
@transaction.atomic
def publish(post):
    ...
```

**ロールバックされるのはDBの変更だけ**です。ブロック内で変更したPythonのオブジェクト（`post.status` など）は元に戻りません。ロールバック後に同じオブジェクトを使う場合は `post.refresh_from_db()` でDBから読み直します。

### 9.4 リクエスト単位のトランザクション（ATOMIC_REQUESTS）

```python
DATABASES = {
    "default": {
        ...
        "ATOMIC_REQUESTS": True,
    }
}
```

ビューの処理全体が1つのトランザクションになり、ビューが例外を投げるとロールバックされます。手軽ですが、

- 読み取りだけのリクエストにもトランザクションが張られる
- ビューの処理が長いと、その間ロックを持ち続ける

というデメリットがあります。特定のビューだけ外すには `@transaction.non_atomic_requests` を使います。一般的には、**必要な箇所だけ `atomic` で囲む**ほうが挙動を把握しやすくなります。

### 9.5 例外処理とネスト（セーブポイント）
`atomic` はネストできます。内側の `atomic` は**セーブポイント**になり、内側だけを取り消せます。

```python
from django.db import IntegrityError, transaction

with transaction.atomic():                # 外側: トランザクション開始
    post = Post.objects.create(...)
    try:
        with transaction.atomic():        # 内側: セーブポイント
            Tag.objects.create(name="Django")   # 重複でIntegrityError
    except IntegrityError:
        pass                              # タグ作成だけ取り消し、記事作成は生きている
    post.tags.add(Tag.objects.get(name="Django"))
```

**やってはいけない書き方**: `atomic` の中でDBエラーを捕まえて、そのまま処理を続けること。

```python
# NG
with transaction.atomic():
    try:
        Tag.objects.create(name="Django")   # IntegrityError
    except IntegrityError:
        pass
    Post.objects.create(...)   # TransactionManagementError になる
```

DBエラーが起きたトランザクションは「壊れた」状態になるので、エラーが起きうる処理は**内側の `atomic` で囲んでから** `try` で捕まえます。

### 9.6 コミット後に実行する（on_commit）
メール送信や外部APIの呼び出しは、DBのようにロールバックできません。「コミットが成功したら実行する」ように予約します。

```python
from django.db import transaction

with transaction.atomic():
    post.status = Post.Status.PUBLISHED
    post.save()
    transaction.on_commit(lambda: send_notification_email(post.id))
    # ロールバックされた場合、メールは送られない
```

Celery などのタスクキューに投げる場合も、`on_commit` の中で投げるのが定番です。コミット前にタスクが動き出すと、タスク側からはまだ変更が見えないためです。

### 9.7 行ロック（select_for_update）
「読んでから計算して書く」処理を同時に実行されると、第6章の閲覧数の例と同じ問題が起こります。`F` で書けない複雑な処理では、**読んだ行をロック**します。

例: 在庫を減らす（ブログとは別の例）

```python
from django.db import transaction

def purchase(product_id, quantity):
    with transaction.atomic():
        # SELECT ... FOR UPDATE — この行を他のトランザクションが更新できなくなる
        product = Product.objects.select_for_update().get(pk=product_id)
        if product.stock < quantity:
            raise ValueError("在庫が足りません")
        product.stock -= quantity
        product.save(update_fields=["stock"])
    # ブロックを抜けてコミットした時点でロックが外れる
```

- `select_for_update()` は**必ず `atomic` の中**で使います。外で評価すると `TransactionManagementError` になります。
- ロックしたい行の取得だけに使い、ブロック内の処理は短くします。
- MySQL 8 では次のオプションも使えます。

```python
Product.objects.select_for_update(nowait=True)       # ロック中ならすぐエラー
Product.objects.select_for_update(skip_locked=True)  # ロック中の行は飛ばす（ジョブキュー向け）
Product.objects.select_related("category").select_for_update(of=("self",))  # ロック対象のテーブルを限定
```

**デッドロック**: 2つのトランザクションが互いの持つロックを待ち合うと、MySQLは片方を強制的にロールバックします（`OperationalError`、エラーコード 1213）。複数の行をロックするときは、**常に同じ順番（例: 主キーの昇順）でロックする**と起きにくくなります。

### 9.8 分離レベル
分離レベルは「他のトランザクションの変更がいつ見えるか」の設定です。

| 分離レベル | 他トランザクションのコミット済み変更 |
|---|---|
| READ UNCOMMITTED | コミット前の変更まで見える |
| **READ COMMITTED** | クエリのたびに最新のコミット済みデータが見える |
| REPEATABLE READ | トランザクション開始後、最初に読んだ時点のデータが見え続ける |
| SERIALIZABLE | 最も厳密。並行実行時にロック待ちが増える |

- MySQL本体のデフォルトは **REPEATABLE READ** です。
- しかしDjangoは、MySQLに接続するとき**デフォルトで READ COMMITTED を設定**します。REPEATABLE READ だと、`get_or_create()` などで「さっき無かったのに作ろうとすると重複エラー」のような分かりにくい挙動が起きるためです。

変更したい場合は `OPTIONS` で指定します。

```python
"OPTIONS": {
    "isolation_level": "repeatable read",
}
```

特別な理由がなければ、Djangoのデフォルト（READ COMMITTED）のままにします。

### 9.9 テストとトランザクション
Djangoの `TestCase` は、**テストごとにトランザクションを張って最後にロールバック**することでDBを元に戻しています。そのため `on_commit` のコールバックはそのままでは実行されません。確かめたい場合は `captureOnCommitCallbacks` を使います。

```python
from django.test import TestCase

class PublishTest(TestCase):
    def test_sends_email_on_commit(self):
        with self.captureOnCommitCallbacks(execute=True) as callbacks:
            publish(self.post)
        self.assertEqual(len(callbacks), 1)
```

### 演習 9
1. 「記事の作成」と「タグの付与」を1つのトランザクションにまとめた関数 `create_post_with_tags(author, title, slug, tag_names)` を作ってください。途中で例外を起こして、記事が作られていないことを確認してください。
2. 演習1の関数に、コミット後に `print("作成完了:", post.id)` を実行する処理を追加してください。
3. Django shell を2つ開き、片方で `select_for_update()` で行をロックしたまま（`with` ブロックの中で `input()` で止める）、もう片方から同じ行を更新するとどうなるか確かめてください。

#### 解答例

```python
from django.db import transaction

def create_post_with_tags(author, title, slug, tag_names):
    with transaction.atomic():
        post = Post.objects.create(author=author, title=title, slug=slug, body="...")
        for name in tag_names:
            tag, _ = Tag.objects.get_or_create(name=name)
            post.tags.add(tag)
        transaction.on_commit(lambda: print("作成完了:", post.id))
        return post

# 例外で確認
try:
    with transaction.atomic():
        create_post_with_tags(alice, "テスト", "tx-test", ["A"])
        raise RuntimeError("わざと失敗")
except RuntimeError:
    pass
Post.objects.filter(slug="tx-test").exists()   # False
```

3 は、もう片方の更新がロック解放（コミット）まで待たされます。MySQLの `innodb_lock_wait_timeout`（デフォルト50秒）を過ぎるとエラーになります。

---

## 第10章 パフォーマンス入門

### 10.1 N+1問題
次のコードは何回SQLを発行するでしょうか。

```python
posts = Post.objects.all()[:20]
for post in posts:
    print(post.title, post.author.name)
```

答えは **21回** です。記事一覧で1回、`post.author` にアクセスするたびに著者を取得するSQLが1回ずつ（20回）発行されます。これを **N+1問題** と呼びます。一覧画面が遅くなる原因の代表例です。

**クエリ数の確かめ方**

```python
from django.db import connection
from django.test.utils import CaptureQueriesContext

with CaptureQueriesContext(connection) as ctx:
    for post in Post.objects.all()[:20]:
        print(post.author.name)
print(len(ctx.captured_queries))
```

開発中は **django-debug-toolbar** を入れると、ページごとのSQLの本数と内容がブラウザで確認できます。

```bash
pip install django-debug-toolbar
```

### 10.2 select_related（FK / OneToOne）
**JOIN** を使って、関連するオブジェクトを1回のSQLで一緒に取得します。

```python
posts = Post.objects.select_related("author")[:20]
for post in posts:
    print(post.title, post.author.name)   # 合計1回
```

```python
# 2段階たどる
Post.objects.select_related("author__profile")
```

使えるのは、たどった先が**1件に決まる**リレーション（ForeignKey の正参照、OneToOne）だけです。

### 10.3 prefetch_related（M2M / 逆参照）
**別のSQLで関連データをまとめて取得**し、Python側で組み合わせます。

```python
posts = Post.objects.prefetch_related("tags")[:20]
for post in posts:
    print(post.title, [t.name for t in post.tags.all()])   # 合計2回
```

発行されるSQL:

```sql
SELECT ... FROM blog_post LIMIT 20;
SELECT ... FROM blog_tag INNER JOIN blog_post_tags ... WHERE blog_post_tags.post_id IN (1, 2, ..., 20);
```

組み合わせることもできます。

```python
Author.objects.select_related("profile").prefetch_related("posts__tags")
```

**Prefetch で絞り込む**

```python
from django.db.models import Prefetch

authors = Author.objects.prefetch_related(
    Prefetch(
        "posts",
        queryset=Post.objects.filter(status="published").order_by("-published_at"),
        to_attr="published_posts",
    )
)
for a in authors:
    print(a.name, len(a.published_posts))
```

> `prefetch_related` した後に `post.tags.filter(...)` と書くと、プリフェッチ結果が使われず**新しいSQLが発行**されます。絞り込みが必要なら上の `Prefetch` を使います。

| | select_related | prefetch_related |
|---|---|---|
| 対象 | FK正参照、OneToOne | M2M、逆参照（FKも可） |
| 方法 | JOIN（SQL 1本） | 別のSQL（IN句）で取得してPythonで結合 |

### 10.4 必要なカラムだけ取る

```python
# 一覧表示にbody（本文）は要らない
Post.objects.only("id", "title", "published_at")
Post.objects.defer("body")

# モデルのインスタンスが要らないなら、辞書やタプルで取る
Post.objects.values("id", "title")             # [{'id': 1, 'title': '...'}, ...]
Post.objects.values_list("title", flat=True)   # ['...', '...']
```

`only()` / `defer()` で外したフィールドに後からアクセスすると、**その場で追加のSQLが発行**されます。N+1の原因にならないよう、実際に使うフィールドを確認してから使いましょう。

### 10.5 まとめて登録・更新する

```python
# 1件ずつ save() → INSERTが1000回
for i in range(1000):
    Tag.objects.create(name=f"tag{i}")

# bulk_create → INSERTがまとめて発行される
Tag.objects.bulk_create([Tag(name=f"tag{i}") for i in range(1000)], batch_size=500)

# bulk_update
posts = list(Post.objects.filter(status="draft"))
for p in posts:
    p.views = 0
Post.objects.bulk_update(posts, ["views"], batch_size=500)
```

`bulk_create` / `bulk_update` の注意点:
- `save()` もシグナルも呼ばれません。
- **MySQLでは、`bulk_create` で作ったオブジェクトに主キー（`id`）がセットされません**（MySQLに `RETURNING` 句がないため）。作成後に `id` が必要なら、取得し直します。
- 重複時に更新する（`ON DUPLICATE KEY UPDATE`）には `update_conflicts=True, update_fields=[...]` を指定します。MySQLでは `unique_fields` は指定しません。

```python
Tag.objects.bulk_create(
    [Tag(name="Python"), Tag(name="Django")],
    ignore_conflicts=True,   # 重複したものは無視
)
```

### 10.6 大量のデータを回す

```python
# 全件をメモリに載せずに少しずつ取得する
for post in Post.objects.all().iterator(chunk_size=2000):
    process(post)
```

### 演習 10
1. 記事一覧（タイトル、著者名、タグ名一覧）を表示するコードを書き、`CaptureQueriesContext` でクエリ数を測ってください。
2. `select_related` / `prefetch_related` を使ってクエリ数を減らし、もう一度測ってください。

#### 解答例

```python
def show():
    for post in qs:
        print(post.title, post.author.name, [t.name for t in post.tags.all()])

qs = Post.objects.all()
with CaptureQueriesContext(connection) as ctx:
    show()
print(len(ctx.captured_queries))   # 1 + 記事数 × 2

qs = Post.objects.select_related("author").prefetch_related("tags")
with CaptureQueriesContext(connection) as ctx:
    show()
print(len(ctx.captured_queries))   # 2
```

---

## 第11章（オプション）既存DBからモデルを作る

すでに運用中のMySQLデータベースがあり、それをDjangoから扱いたい場合があります。例えば、

- PHPで作られた既存システムのDBを、Djangoの管理画面やAPIから参照したい
- 既存システムをDjangoに段階的に移行したい

このようなときは `inspectdb` コマンドで、**既存のテーブル定義からモデルのコードを生成**できます。

### 11.1 練習用DB（sakila）の準備
MySQL公式のサンプルDB「sakila」（DVDレンタル店のデータ）を使います。MySQL公式サイトの「Example Databases」ページからダウンロードできます。

```bash
mysql -u root -p < sakila-schema.sql
mysql -u root -p < sakila-data.sql
```

```sql
GRANT ALL PRIVILEGES ON sakila.* TO 'blog_user'@'localhost';
```

ブログ用DBとは別の接続として登録します。

```python
DATABASES = {
    "default": { ... },     # blog
    "legacy": {
        "ENGINE": "django.db.backends.mysql",
        "NAME": "sakila",
        "USER": "blog_user",
        "PASSWORD": "password",
        "HOST": "127.0.0.1",
        "PORT": "3306",
        "OPTIONS": {"charset": "utf8mb4"},
    },
}
```

### 11.2 inspectdb を実行する

```bash
python manage.py startapp legacy

# 全テーブル
python manage.py inspectdb --database legacy > legacy/models.py

# テーブルを指定
python manage.py inspectdb --database legacy actor film film_actor > legacy/models.py

# ビュー（VIEW）も含める
python manage.py inspectdb --database legacy --include-views > legacy/models.py
```

生成されたファイルの冒頭には、次のような注意書きが入っています（要約）。

- モデルの並び順を整理すること
- 各モデルに主キーが1つあることを確認すること
- `on_delete` が意図どおりか確認すること
- `managed = False` を外すとDjangoがテーブルを変更するようになること

**生成結果は「たたき台」です。そのまま使わず、必ず手直しします。**

### 11.3 生成されたコードを読む
`actor` テーブルの生成例:

```python
class Actor(models.Model):
    actor_id = models.SmallAutoField(primary_key=True)
    first_name = models.CharField(max_length=45)
    last_name = models.CharField(max_length=45)
    last_update = models.DateTimeField()

    class Meta:
        managed = False
        db_table = 'actor'
```

| 項目 | 意味 |
|---|---|
| `managed = False` | Djangoはこのテーブルを**作成・変更・削除しない**。マイグレーションの対象外 |
| `db_table = 'actor'` | 既存のテーブル名を指定（指定しないと `legacy_actor` を探してしまう） |
| `primary_key=True` | 既存の主キーカラムをそのまま主キーにする |

### 11.4 手直しのポイント

**① クラス名・フィールド名を整える**
カラム名がPythonの命名に合わない場合、フィールド名を変えて `db_column` で元のカラム名を指定します。

```python
# 生成結果（カラム名が FirstName などの場合）
firstname = models.CharField(db_column='FirstName', max_length=45)

# 手直し後
first_name = models.CharField("名", db_column="FirstName", max_length=45)
```

**② ForeignKey の on_delete と related_name**
inspectdb は外部キーを `on_delete=models.DO_NOTHING` で出力します。既存DBの制約に任せるならそのままでもかまいませんが、Django側の削除の挙動を決めたい場合は変更します。

また、同じテーブルを2回参照するFKがあると逆参照の名前が衝突するため、inspectdb は `related_name` を自動生成します。わかりやすい名前に変えておきましょう。

```python
class Film(models.Model):
    film_id = models.SmallAutoField(primary_key=True)
    title = models.CharField(max_length=128)
    language = models.ForeignKey('Language', models.DO_NOTHING)
    original_language = models.ForeignKey(
        'Language', models.DO_NOTHING,
        related_name='film_original_language_set',   # 自動生成された名前
        blank=True, null=True,
    )
    ...
```

```python
    original_language = models.ForeignKey(
        "Language", models.DO_NOTHING,
        related_name="original_films",               # 手直し後
        blank=True, null=True,
    )
```

**③ モデルの定義順**
文字列でモデルを参照（`'Language'`）していれば順番は問題になりませんが、読みやすいように関連の強いモデルを近くに並べます。

**④ 型の確認**
MySQL固有の型（`ENUM`、`SET`、`YEAR` など）は、近い型の `CharField` や `TextField` などで出力されます。`ENUM` なら `choices` を付け足すと、Django側でも値のチェックができます。

```python
# sakila の film.rating は ENUM('G','PG','PG-13','R','NC-17')
rating = models.CharField(max_length=5, blank=True, null=True,
                          choices=[("G", "G"), ("PG", "PG"), ("PG-13", "PG-13"),
                                   ("R", "R"), ("NC-17", "NC-17")])
```

### 11.5 主キーの問題

**主キーのないテーブル**
Djangoのモデルには主キーが必要です。既存テーブルに主キーがない場合は、

1. 可能ならDB側に主キーを追加する（一番確実）
2. 一意な値を持つカラムを `primary_key=True` にする（実際に一意であることが前提）

のどちらかで対応します。

**複合主キーのテーブル**
sakila の `film_actor` は `(actor_id, film_id)` の複合主キーです。

- **Django 5.2 以降**: `CompositePrimaryKey` で表現できます。

```python
class FilmActor(models.Model):
    pk = models.CompositePrimaryKey("actor_id", "film_id")
    actor = models.ForeignKey(Actor, models.DO_NOTHING)
    film = models.ForeignKey(Film, models.DO_NOTHING)
    last_update = models.DateTimeField()

    class Meta:
        managed = False
        db_table = "film_actor"
```

```python
FilmActor.objects.get(pk=(1, 1))
```

  ただし、複合主キーのモデルは管理画面や一部の機能でまだ制限があります（使うDjangoバージョンのドキュメントで確認してください）。

- **Django 5.1 以前**: inspectdb は片方のカラムを `primary_key=True` にし、`unique_together` を付けて出力します。主キーとしては不完全なので、**読み取り専用**として使うのが安全です。

inspectdb の出力はDjangoのバージョンによって違うので、生成結果を必ず確認してください。

### 11.6 複数DBを使うときのルーティング
`default` 以外のDBにあるモデルは、`using()` で接続先を指定します。

```python
Actor.objects.using("legacy").filter(last_name="GUINESS")
```

毎回書くのは大変なので、**DBルーター**で「legacy アプリのモデルは legacy DBへ」と自動で振り分けます。

```python
# config/db_routers.py
class LegacyRouter:
    app_label = "legacy"

    def db_for_read(self, model, **hints):
        if model._meta.app_label == self.app_label:
            return "legacy"
        return None

    def db_for_write(self, model, **hints):
        if model._meta.app_label == self.app_label:
            return "legacy"
        return None

    def allow_relation(self, obj1, obj2, **hints):
        # 同じDB内のリレーションだけ許可
        if obj1._meta.app_label == self.app_label or obj2._meta.app_label == self.app_label:
            return obj1._meta.app_label == obj2._meta.app_label
        return None

    def allow_migrate(self, db, app_label, model_name=None, **hints):
        if app_label == self.app_label:
            return False          # 既存DBにはマイグレーションしない
        if db == "legacy":
            return False
        return None
```

```python
# settings.py
DATABASE_ROUTERS = ["config.db_routers.LegacyRouter"]
```

> **DBをまたいだリレーションは張れません。** blog DBの `Post` から sakila DBの `Film` へ ForeignKey を張ることはできません。また、`transaction.atomic()` も接続ごとなので、両方のDBを更新する場合は `atomic(using="legacy")` を別に張る必要があり、2つのDBの更新を同時に確定することはできません。

### 11.7 ビュー（VIEW）をモデルにする
`--include-views` で出力したビューも、`managed = False` のモデルとして読み取りに使えます。

```python
class ActorInfo(models.Model):
    actor_id = models.PositiveSmallIntegerField(primary_key=True)  # 一意な列を主キーに指定
    first_name = models.CharField(max_length=45)
    last_name = models.CharField(max_length=45)
    film_info = models.TextField(blank=True, null=True)

    class Meta:
        managed = False
        db_table = "actor_info"
```

ビューには主キーがないので、一意になるカラムを自分で `primary_key=True` にします。ビューへの書き込みはしない前提で使います。

### 11.8 既存テーブルをDjangoの管理下に移す
既存システムを完全にDjangoへ移行し、今後はマイグレーションでテーブルを管理したい場合の手順です。

1. **バックアップを取る**
2. モデルの `managed = False` を削除する（または `True` にする）
3. マイグレーションを作る

```bash
python manage.py makemigrations legacy
```

4. 「テーブルはもうある」ので、作成のSQLは実行せず、**適用済みとして記録だけ**する

```bash
python manage.py migrate legacy --fake-initial
```

`--fake-initial` は、初回のマイグレーションで作ろうとするテーブルがすべて既に存在する場合に、そのマイグレーションを実行せずに適用済みとして扱います。

5. 以降はモデルを変更して `makemigrations` → `migrate` の通常の流れで運用する

**注意**: モデルと実際のテーブル定義（型、NULL可否、インデックスなど）が食い違っていても、`--fake-initial` は検出しません。食い違ったまま次のマイグレーションを作ると、予期しない `ALTER TABLE` が発行されることがあります。`sqlmigrate` で出力を確認し、モデルを実際のテーブルに合わせてから管理下に移しましょう。

### 演習 11
1. sakila の `actor` / `film` / `film_actor` / `language` を inspectdb でモデル化し、手直ししてください。
2. 俳優「PENELOPE GUINESS」が出演している映画のタイトル一覧を取得してください。
3. 映画ごとの出演者数を求め、多い順に10件表示してください。

#### 解答例

```python
# 2（FilmActor モデル経由）
titles = (
    Film.objects.using("legacy")
    .filter(filmactor__actor__first_name="PENELOPE", filmactor__actor__last_name="GUINESS")
    .values_list("title", flat=True)
)

# 3
from django.db.models import Count
(
    Film.objects.using("legacy")
    .annotate(actor_count=Count("filmactor"))
    .order_by("-actor_count")
    .values("title", "actor_count")[:10]
)
```

※ 逆参照名（`filmactor`）は、手直しで付けた `related_name` によって変わります。ルーターを設定していれば `using("legacy")` は省略できます。

---

## 付録

### A. 生SQLを使う
ORMで書きにくい複雑なクエリや、MySQL固有の機能を使いたいときの手段です。

**raw() — 結果をモデルのインスタンスとして受け取る**

```python
posts = Post.objects.raw(
    "SELECT * FROM blog_post WHERE MATCH(title, body) AGAINST (%s IN BOOLEAN MODE)",
    ["Django"],
)
```

**connection.cursor() — モデルと関係ない処理**

```python
from django.db import connection

with connection.cursor() as cursor:
    cursor.execute("SELECT status, COUNT(*) FROM blog_post GROUP BY status")
    rows = cursor.fetchall()
```

**値は必ずパラメータで渡します。** 文字列連結やf-stringでSQLに値を埋め込むと、SQLインジェクションの原因になります。

```python
# NG
cursor.execute(f"SELECT * FROM blog_post WHERE slug = '{slug}'")
# OK
cursor.execute("SELECT * FROM blog_post WHERE slug = %s", [slug])
```

### B. Django shell での練習

```bash
python manage.py shell
```

- Django 5.2 以降の shell は、プロジェクトのモデルを**自動でインポート**します（`import` を書かずに `Post` が使えます）。
- 発行されるSQLを毎回見たい場合は、`django-extensions` の `shell_plus --print-sql` が便利です。

```bash
pip install django-extensions
python manage.py shell_plus --print-sql
```

**練習用データの投入スクリプト**

```python
# blog/management/commands/seed.py
import random
from django.core.management.base import BaseCommand
from django.db import transaction
from django.utils import timezone
from blog.models import Author, Post, Tag


class Command(BaseCommand):
    help = "練習用データを投入する"

    @transaction.atomic
    def handle(self, *args, **options):
        tags = [Tag.objects.get_or_create(name=n)[0] for n in ["Python", "Django", "MySQL", "React"]]
        for i in range(5):
            author, _ = Author.objects.get_or_create(
                email=f"user{i}@example.com", defaults={"name": f"User{i}"}
            )
            for j in range(10):
                published = random.random() < 0.7
                post = Post.objects.create(
                    author=author,
                    title=f"{author.name} の記事 {j}",
                    slug=f"user{i}-post-{j}",
                    body="本文" * 50,
                    status=Post.Status.PUBLISHED if published else Post.Status.DRAFT,
                    published_at=timezone.now() - timezone.timedelta(days=random.randint(0, 365))
                    if published else None,
                    views=random.randint(0, 5000),
                )
                post.tags.set(random.sample(tags, k=random.randint(1, 3)))
        self.stdout.write(self.style.SUCCESS("投入しました"))
```

```bash
python manage.py seed
```
