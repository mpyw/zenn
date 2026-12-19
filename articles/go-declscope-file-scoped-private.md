---
title: "AI が書く Go コードの品質を劇的に向上させる Linter: “declscope”"
emoji: "✨"
type: "tech"
topics: ["go", "linter", "静的解析", "ai", "oss"]
published: true
publication_name: "yumemi_inc"
---

*旧題: 「Go のフラットなパッケージにファイル単位の private を持ち込む Linter “declscope”」*

# はじめに

## Go は「誰が書いても同じようになる」言語

Go には表現の選択肢が多くありません。三項演算子もなければ例外もなく，メタプログラミングで遊ぶ文化も薄い。 `if err != nil` を延々と書き，`for` を回し，構造体を素直に組み立てる。同じお題を 10 人に渡せば，([samber/lo](https://github.com/samber/lo) でも入れたりしなければ) 10 人ともよく似たコードを書いてくるでしょう。

この素朴さは長らく **記述量の多さ** という代償とセットで語られてきました。他の言語なら 1 行で済むことに 5 行かかる，と。手で書く人間にとって，これは明確な不利でしたね。

例えばユーザー登録の処理は，Go ではこうなります。

```go
// 例外のある言語なら，if err != nil の 3 行ずつがまるごと要らない
func registerUser(ctx context.Context, req *RegisterRequest) error {
    user, err := parseUser(req)
    if err != nil {
        return err
    }
    if err := validateUser(user); err != nil {
        return err
    }
    if err := insertUser(ctx, user); err != nil {
        return err
    }
    if err := sendWelcomeMail(ctx, user); err != nil {
        return err
    }
    return nil
}
```

ところが，コードの大半を AI エージェントが書くようになった今，この代償はほとんど意味を失いました。定型処理の記述コストが実質ゼロに近づいた一方で，**選択肢が少なく，処理が自明で読みやすい** という性質のほうが重要です。生成されたコードが読んで分かる，差分が追える，エージェントが既存コードから書き方を推測しやすい。素朴さは AI 時代に短所から長所に変わったのです。

## では， Go のコード品質は何で決まるのか

細部のコーディングスタイルで大きく差がつかないということは，つまりは **品質の勝負どころが細部にない** ということです。気の利いたショートハンドや言語機能の使いこなしは，そもそも Go には持ち込む余地が小さいですし，あったとしても **AI に任せてしまってよい部分** です。

残るのは大局のほう。すなわち **どの宣言をどこに置くか，何と何の間に境界を設けるか** という，コードベース全体の整理の問題です。ここは AI が判断を見誤ることも多い領域です。むしろエージェントは目の前に見えているものを素直に使って書き進めるので，放っておけば整理は崩れていく一方です。

そして Go において，この「整理」のための言語機能は **パッケージだけ** です。ところがそのパッケージが，他の言語と比べると，大きなコードベースを整理する道具としてはやや非力なのです。

## フラットパッケージという思想

思想の派閥はありますが，その 1 つとして Go には「パッケージは少なく，大きく」という **フラットパッケージ** と呼ばれる作法があります。これに反し，境界を作りたいからといって安易にパッケージを分けると，それなりの代償を払うことになりますよね。

- **循環参照** エラーと，それを解消するためだけに生えてくる依存性逆転のためのインタフェース
- 分割した両者が共有する名前は，すべて Exported にしなければならない。2 つのファイルの間に境界が欲しかっただけなのに，API を公開することになる。露出を絞ろうとすると，**境界を引くたびに `internal/` 階層を挟む** 羽目になる
- 引いた境界が間違っていたときのコストが違う。宣言をファイル間で移動するのは影響が少ないが，パッケージ間で動かすのは破壊的変更になりやすい

多くの Go のコードはフラットなままのほうが健全と言われがちです。ところがフラットにすれば問題が消えるわけではなく，フラットパッケージ思想も諸刃の剣です。Go の可視性には以下の 2 種類しかありません。

| レベル | 到達範囲 |
|:---|:---|
| Exported | **import した全パッケージから** |
| unexported | **パッケージ内の全ファイル** |
| ファイル単位 | **存在しない** |

**unexported は「このファイルだけ」ではありません。** フラットなパッケージでは，どんなに小さなヘルパーもパッケージ全体から見える名前で，どんなフィールドもパッケージ全体から書き換えられます。

> *このヘルパーはこのファイルのものだから，他のファイルから呼ばないでね*

こういった規約自体は有効かもしれませんが，それが存在している場所はパッケージを書いた人間の頭の中だけです。コメントで都度記すこともできますが，結局のところ，その制約はコンパイル時に検査されません。

## AI エージェントは規律を守れるのか？

そして Agentic AI 全盛期の今，この暗黙の了解から綻びが生まれやすくなりました。

- エージェントはスコープに見えている unexported なヘルパー関数を見つけたら，深く考えずに使ってしまう場合がある。
- エージェントは構造体の unexported なフィールドが見えていたら，深く考えずに読み書きを行ってしまう場合がある。

いずれもコンパイルは通り，レビューが雑であれば通過してしまいます。 AI は書くスピードが非常に速いので，負債が積み上がるスピードも段違いです。

| エージェントへの入力 | 届き方 |
|:---|:---|
| `AGENTS.md` やスキル，コメントに書いた自然言語の規約 | 読まれるかどうかは **非決定論的** |
| 同一パッケージ内のシンボル | **必ず見えるし（決定論的），必ずコンパイルが通る** |

だったら，規約のほうを機械的に検査させればいいですよね。パッケージはフラットなまま，境界はその内側に置いたまま，専用の Linter で **決定論的に** チェックする。エージェントが越境したときには「何を越えたのか」と「どう直すのか」が突き付けられ，次のサイクルでそれを読む。このサイクルを回せばいいのです。

というわけで，作りました。

https://github.com/mpyw/declscope

```bash
mise use -g "github:mpyw/declscope"   # go install や go tool でも入ります
declscope ./...
```

# 何が報告されるのか

`database` という 1 つのパッケージに，リポジトリの実装を並べる構成を考えます。こういった例はよくありますよね。

```go:user_repository.go
package database

type UserRepository struct{ db *sql.DB }

func (r *UserRepository) Find(ctx context.Context, id int64) (*domain.User, error) {
    row := r.db.QueryRowContext(ctx, `SELECT id, email FROM users WHERE id = ?`, id)
    return scanUser(row)
}

// 生の結果セットをドメインエンティティに変換する
func scanUser(row *sql.Row) (*domain.User, error) {
    var u domain.User
    var email string
    if err := row.Scan(&u.ID, &email); err != nil {
        return nil, err
    }
    u.Email = normalizeEmail(email)
    return &u, nil
}

func normalizeEmail(s string) string {
    return strings.ToLower(strings.TrimSpace(s))
}
```

```go:order_repository.go
package database

type OrderRepository struct{ db *sql.DB }

func (r *OrderRepository) List(ctx context.Context, userID int64) ([]domain.Order, error) {
    // 略：クエリを投げて rows を得る
    for rows.Next() {
        o, err := scanOrder(rows)
        // 略
    }
    return orders, rows.Err()
}

// 生の結果セットをドメインエンティティに変換する
func scanOrder(rows *sql.Rows) (domain.Order, error) {
    var o domain.Order
    var email string
    if err := rows.Scan(&o.ID, &email); err != nil {
        return domain.Order{}, err
    }
    o.BuyerEmail = normalizeEmail(email)
    return o, nil
}
```

この 2 つのヘルパーは，ドメインが異なるだけで，本質的にやっていることが同じです。生の結果セットをドメインエンティティに詰め替えるだけ。だから本当はどちらも `scan` と名付けたい。

でもフラットなパッケージでは **`scan` は 1 つしか宣言できません。** だから都度 `scanUser` / `scanOrder` と書き分けています。

ここで起きていることをよく見てください。名前に付けた `User` / `Order` は，「これはどちらのリポジトリのものか」という所有の表明です。衝突を避けるために仕方なくやったことが，結果的に規約になっているわけですね。

しかし， **その規約はコンパイル時に検査されません。**

## AI エージェントが起こす越境

`normalizeEmail` は `user_repository.go` に書かれた，`scanUser` のためのヘルパーでした。ところが `scanOrder` がそれを呼んでいます。

```go
o.BuyerEmail = normalizeEmail(email) // ← user_repository.go のもの
```

コンパイラはこれを受け入れます。同じパッケージの unexported な関数を呼んでいるだけですから。レビューでも気付きにくいです。

**declscope はこれを検知します。**

```console
$ declscope ./...
user_repository.go:21:6: func normalizeEmail is private to namespace "userRepository", but is used from namespace "orderRepository"
order_repository.go:21:20:      used here, in namespace "orderRepository"
```

## 越境への対応方法は 2 つ

| 対応 | やり方 |
|:---|:---|
| 境界を守る | 使用箇所や宣言を同一 namespace に移す |
| 意図的に共有する | `//declscope:shared` を書く。 `-fix` が挿入してくれる<br>（テストからしか使われていなければ `//declscope:shared(test)`） |

今回はどちらでしょうか。メールアドレスの正規化は，どちらのリポジトリのものでもありません。となると本当にやりたいのは **第三の場所への切り出し**，つまり `email.go` を作ってそこに移すことのはずです。

ただし，切り出しただけでは `boundary` の報告は消えません。`email.go` に置いたところで，`user` と `order` の両方から使われることに変わりはないからです。切り出したうえで，**共有物だと宣言する** 必要があります。

```go:email.go
package database

//declscope:shared
func normalizeEmail(s string) string {
    return strings.ToLower(strings.TrimSpace(s))
}
```

この 1 行が **「これは共有物である」という宣言** としてソースに残ります。次にこのファイルを開いた人間もエージェントも，それを最初に読みます。

:::message
`//declscope:shared` は `-fix` でも挿入できますが，**今回のケースでは使いません。** `-fix` ができるのは宣言をその場で広げることだけで，ファイルを跨いで動かすことはできないからです。任せると `normalizeEmail` は `user_repository.go` に残ったまま共有物になります。

`boundary` の `-fix` は常に可視性を広げる方向にしか働きません。ツールが機械的に適用できる修正がそれしかないからです。**どこに置くべきかという判断こそ，AI エージェントにやらせたいところ** です。
:::

# 名前空間が論理的構成単位

## ファイル名が namespace

**namespace** は， `private` な宣言を使ってよい範囲の単位です。既定では 1 ファイルが 1 つの namespace で，ファイル名を lowerCamelCase 化した名前が付きます（`user_repository.go` → `userRepository`）。

:::message
`*_test.go` や `*_windows.go` `*_darwin.go` などの Go の慣習に従うサフィックスは除外されます。
:::

1 つの単位が複数ファイルにまたがる場合は，package 節の前にディレクティブを書いて **明示的に命名された namespace** に参加させます。

```go:user_repository.go
//declscope:namespace user

package database
```

### core namespace

もう 1 つ，**名前を持たない namespace** を 1 パッケージにつき 1 つだけ作れます。

```go:client.go
//declscope:core

package transport

func doSomething() int { return 1 }
```

複数のファイルが `//declscope:core` を書いてよく，それらは 1 つの core namespace を共有します。

**`boundary` から見れば，core は単なる 1 つの無名の namespace でしかありません。** 特別扱いは何もなく，core の宣言も既定では core の中だけで private です。core の外から触れば普通に報告されます。

```console
client.go:4:6: func doSomething is private to the core namespace, but is used from namespace "other"
```

意味を持つのは後述の `qualify` のほうです。**core には名前がないので，`qualify` は core の宣言に何も要求しません。** パッケージの主題そのものを書くファイルや，どこからでも使われるユーティリティに，意味のないプレフィックスを強いないための逃げ道です。

:::message
 core に入れたファイル同士は 1 つの namespace を共有するので，互いの private な宣言に触れるようになります。何でも core に放り込むと，そこだけフラットなパッケージに戻るので，濫用にご注意ください。
:::

## scope は `shared` ・ `shared(test)` ・ `private` の 3 つ

| scope | 意味 | Rust での相当物 |
|:---|:---|:---|
| `shared` | パッケージ内のどこからでも使える | `pub(super)` |
| `shared(test)` | 自分の namespace と，パッケージ内の `_test.go` ファイルから使える | `#[cfg(test)]` 下の `pub(super)` に近い |
| `private` | 自分の namespace の中でだけ使える | 修飾子なし |

`shared(test)` は，本番コードでは namespace の中に閉じておきたいけれど，ほかの namespace のテストからは使いたい宣言のためのものです。テスト用のフィクスチャを組み立てる関数や，unexported な型のコンストラクタがその例です。

`public` はありません。Go は既にそれを大文字で綴っていますし，パッケージの外側での使用は declscope の調査対象外です。

既定では Exported なものが `shared`，それ以外が `private` です。

# 境界ルールと命名ルール

| ルール | 何を問うか | 既定 |
|:---|:---|:---|
| **`boundary`** | この namespace から，あの namespace のものを使ってよいか | 既定で ON |
| **`qualify`** | シンボル名のどこかに namespace が含まれているか | **既定で OFF** |
| `surplus` | その共有宣言，本当に必要か | **既定で `strict`** |
| `unused` | そのディレクティブ，何か決めているか | **既定で `strict`** |
| `directive` | そのディレクティブ，正しく書けているか | 常に ON |
| **`overexported`** | その `internal/` 内の宣言，本当に Exported である必要があるか | **別のサブコマンド `declscope shrink` 実行時のみ** |

- `boundary` と `qualify` は後で詳しく説明します。
- `surplus` は共有範囲が必要以上に広い宣言を 1 つずつ報告し，`unused` は現在の設定では書く意味のない (no effect な) ディレクティブを報告します。どちらも既定で `strict` で，`-fix` による修正もできます。
- **`overexported` はモジュール全体を読まないと判定できないため，通常の実行では報告されません。専用の `declscope shrink` サブコマンドだけが報告します（後述）。**

## `boundary` ルール

冒頭の例で見たものです。**`private` な宣言が，自分の namespace の外から使われている** ことを報告します。

対象はパッケージレベルの宣言と，型のメンバ（struct のフィールド，interface のメソッド名）です。そして namespace の決まり方に例外はありません。**その宣言が物理的に書かれているファイル**，それだけです。

- 型のメンバは，その型の宣言の内側に書かれているので，**型があるファイル** のもの
- レシーバを持つメソッドは，型がどこにあろうと **それを書いたファイル** のもの

型のメソッドを複数ファイルに分けて書くのは，Go では普通のことです。同じ `database` パッケージに，簡単なクエリビルダを足してみましょう。

```go:statement.go
package database

// Statement はクエリの組み立て途中の状態を持つ
type Statement struct {
    Table  string
    wheres []string
    args   []any
}

func (s *Statement) Build() (string, []any) {
    q := "SELECT * FROM " + s.Table
    if len(s.wheres) > 0 {
        q += " WHERE " + strings.Join(s.wheres, " AND ")
    }
    return q, s.args
}
```

```go:query.go
package database

// 条件を積む DSL。Statement のメソッドだが，まとめてここに置いている
func (s *Statement) Where(cond string, args ...any) *Statement {
    s.wheres = append(s.wheres, cond)
    s.args = append(s.args, args...)
    return s
}
```

型の宣言を `statement.go` に，条件を積む DSL を `query.go` に置く。有名 OSS にも見られる構成です。

```console
$ declscope ./...
statement.go:6:5: field Statement.wheres is private to namespace "statement", but is used from namespace "query"
query.go:5:5:   used here, in namespace "query"
query.go:5:23:  used here, in namespace "query"
statement.go:7:5: field Statement.args is private to namespace "statement", but is used from namespace "query"
query.go:6:5:   used here, in namespace "query"
query.go:6:21:  used here, in namespace "query"
```

`Where` を `query.go` に置いたこと自体は咎められていません。報告されたのは unexported な `wheres` と `args` を外部名前空間から触っていることです。

この 2 つのファイルは実質的に 1 つのまとまりを 2 つに分けたものなので，名前空間を 1 つに束ねると良いでしょう。

```go:query.go
//declscope:namespace statement

package database
```

これで `query.go` は `statement` namespace に参加し，エラーは消えます。

## `qualify` ルール

既定で OFF ですが，**私は ON にすることを強くおすすめします。** `boundary` が 「この namespace から，あの namespace のものを使ってよいか」 を問うのに対し，`qualify` は **「シンボル名のどこかに namespace が含まれているか」** を問います。パッケージレベルの宣言に要求するのは，これだけです。

:::message
**プレフィックスの強制ではありません。** 診断はまず「属するファイルへ移す」ことを勧め，プレフィックスを付けた名前は候補の 1 つとして示すだけです。 `-fix` も既定ではリネームしません（ `rules.naming.fix: true` を書いたときだけリネームします）。「どこかに含まれていればよい」ので，自然な語順のまま満たせることのほうが多いはずです。
:::

:::message
この命名ルールは `boundary` ルールに対しては何の影響も与えません。
:::

また **構造体フィールドと，同一 namespace 内のメソッドは対象外** です。

さきほどのクエリビルダで，両者が並んでいる様子を見てみましょう。`Build` は型と同じ `statement.go` に，`Where` は `query.go` にあります。

```go:statement.go
type Statement struct {
    Table  string
    wheres []string // 対象外
}

func (s *Statement) Build() (string, []any) { /* ... */ }   // 対象外
```

```go:query.go
func (s *Statement) Where(cond string) *Statement { /* ... */ }   // 対象
```

```console
$ declscope ./...
query.go:4:21: method Where does not carry namespace "query" anywhere in its name;
               move it to the file it belongs to, or give it a name that carries "query"
               (QueryWhere is one candidate, not necessarily the best)
```

`Build` には何も要求されず，`Where` だけが報告されました。同じ型のメソッドなのに扱いが異なります。

分かれ目は **外部メソッド** かどうかです。

- 構造体と同じ namespace にあるメソッドは，構造体の命名規則だけで十分な識別情報を提供しているため，二重にメソッド名にも命名規則を課されることはありません。
- 一方で，構造体とは異なる namespace にメソッドがある場合は **外部メソッド** として扱われ，その namespace の名前を含むことが要求されます。

尤も，候補に挙がった `QueryWhere` が答えでないのは明らかです。以下のどちらかがよいのではないでしょうか。

- 名前空間を `statement` 1 つに束ねてしまう（先ほどの `boundary` の解決策と同じ）
- `query.go` を更に細かいトピックである `where.go` にリネームする

---

もう一つ例を見るため，冒頭の `user_repository.go` の話に戻りましょう。

> ```go:user_repository.go
> package database
> 
> type UserRepository struct{ db *sql.DB }
> 
> func (r *UserRepository) Find(ctx context.Context, id int64) (*domain.User, error) {
>     row := r.db.QueryRowContext(ctx, `SELECT id, email FROM users WHERE id = ?`, id)
>     return scanUser(row)
> }
> 
> // 生の結果セットをドメインエンティティに変換する
> func scanUser(row *sql.Row) (*domain.User, error) {
>     var u domain.User
>     var email string
>     if err := row.Scan(&u.ID, &email); err != nil {
>         return nil, err
>     }
>     u.Email = normalizeEmail(email)
>     return &u, nil
> }
> 
> func normalizeEmail(s string) string {
>     return strings.ToLower(strings.TrimSpace(s))
> }
> ```

このルールを ON にすると，まずこう言われます。関数 `scanUser` が改名対象として引っかかります。 

```console
$ declscope ./...
user_repository.go:11:6: func scanUser does not carry namespace "userRepository" anywhere in its name;
                         move it to the file it belongs to, or give it a name that carries "userRepository"
                         (userRepositoryScanUser is one candidate, not necessarily the best)
```

`userRepositoryScanUser` はさすがにひどいですよね。でも **この指摘自体は正しくて，おかしいのは候補に挙がったリネームのほう** です。

よく考えてください。このファイルが論理的にまとめているものは `userRepository` でしょうか？違いますよね，`user` です。 `Repository` はファイル名に入っているだけで，まとまりを表す語ではありません。

```go:user_repository.go
//declscope:namespace user

package database
```

これで namespace が `user` になり，`scanUser` は `user` を含むので報告されなくなります。`order_repository.go` も同様です。

残るのは `normalizeEmail` です。これは名前に `user` を入れられません。そして **入れられないのは，それが user のものではないから** です。

```go:email.go
package database

//declscope:shared
func normalizeEmail(s string) string {
    return strings.ToLower(strings.TrimSpace(s))
}
```

`email.go` に移せば namespace は `email` になり，`normalizeEmail` はそれを含むのでエラーはなくなります。

これでこのパッケージのエラーはすべて解消されました。**`qualify` が問うているのは「名前を変えろ」ではなく，「その名前と，それが置かれた場所は合っているか」** です。答えは名前を変えることかもしれませんし，namespace を変えることかもしれませんし，ファイルを分けることかもしれません。

### 推奨設定

declscope が自分自身に課しているのと同じ設定です。

```yaml:.declscope.yaml
rules:
  naming:
    qualify: ondemand   # 2 つ目の namespace ができた時点で要求する
    exported: true      # Exported な宣言も対象にする
```

`boundary` は既定で ON，`surplus` と `unused` は既定で `strict` なので，設定は要りません。

`qualify: ondemand` は，namespace が 2 つ以上のパッケージで有効になり，1 つでは無効になります。全部に同じプレフィックスが付いたところで何も区別しないから無意味だ，という考えです。通常はこの設定がよいのではないでしょうか。

`exported: true` は公開 API にも関わるため，必ずしも導入が成功するとは限りませんが， internal 構成がメインのリポジトリであればそれほど大きな影響なく導入できるかもしれません。新規プロジェクトであればぜひ導入したいところです。

:::message
なお **Exported な宣言は， `rules.naming.fix: true` でもリネームされません。** 報告されるだけです。パッケージの外からの使用は declscope に見えないので，書き換えていいか判断できないからです。`-fix` を走らせても公開 API が勝手に変わることはありません。
:::

## `overexported` ルールと `declscope shrink` サブコマンド

Exported な宣言は既定で `shared` スコープなので，`boundary` の対象になりません。つまり **Exported である必要のない名前は，それだけであらゆる検査をすり抜けます。**

*「本当にこの Export いるんだっけ？」*

というのを確認したいときに困りますよね。普通の Linter は，これを判定できません。通常 Linter はそれが書かれた 1 パッケージ単位でしか読まないので，どこか別のパッケージから使われていることを知る術がないからです。

しかし **`internal/` 配下に限定** するならば，Go の import 制限によってインポート元は 1 つのディレクトリツリーに限られます。モジュール全体を読めばインポート元をすべて見られるので，本当に使われていないかどうかを判断することができます。モジュール全体を読む処理はやや重いため， declscope はその処理を `declscope shrink` サブコマンドとして独立させて実現しています。

```go:internal/user/user.go
package user

import "fmt"

func Load(id int) string { return Format(id) }

// Format renders an ID for display.
func Format(id int) string { return fmt.Sprint(id) }
```

他のパッケージは `user.Load` しか呼んでいないとします。

```console
$ declscope shrink ./...
internal/user/user.go:8:6: func Format is exported, but nothing outside example.com/app/internal/user uses it
```

`-fix` で unexport されます。doc コメントの先頭の名前も一緒に書き換わります。

```diff
-func Load(id int) string { return Format(id) }
+func Load(id int) string { return format(id) }

-// Format renders an ID for display.
-func Format(id int) string { return fmt.Sprint(id) }
+// format renders an ID for display.
+func format(id int) string { return fmt.Sprint(id) }
```

unexport された宣言は namespace の `private` になり，ここから `boundary` の検査対象になります。**`shrink` は通常の解析より先に実行してください。** 別の namespace から使われていれば，続く `declscope -fix` がそれを `//declscope:shared` で明示します。CI でもこの順に並べます。

```console
$ declscope shrink -fix ./...
$ declscope -fix ./...
```

**報告と `-fix` は別の基準で判定されます。** `-fix` は使用があり得ないと言い切れる場合だけ付き，疑いが残れば報告だけが残ります。

| ケース | 結果 |
|:---|:---|
| リフレクションで読まれる（`fmt` や `encoding/json` に渡る値，タグ付きの構造体） | 報告しない |
| 他のパッケージから使われている API が返す型・受け取る型 | 報告しない |
| external test からしか使われていない，example 関数やビルドタグで除外されたファイルが名指ししている | 報告するが，`-fix` は付かない |
| unexport した名前が衝突する，`MAX_RETRIES` のように Go らしい unexported の綴りがない | 報告するが，`-fix` は付かない |

`internal/` の外，`package main`，ネストしたモジュールが import し得る `internal/` は判定しません。判定しなかったパッケージは stderr に理由付きで出ます。

:::message
削除まではしません。unexport した結果誰も使っていない宣言は，staticcheck の `unused` や gopls の `unusedfunc` が報告するようになります。
:::

:::message alert
**このルールの報告を抑えたいときは `//declscope:ignore overexported` と書きます。特別扱いされるため，素の `//declscope:ignore` では報告は消えません。**
:::

# 既存のコードベースに入れる

既に大量の越境があるコードベースに対しては， **baseline** を使います。

```console
$ declscope baseline ./...       # .declscope-baseline.yaml を書き出す
```

今ある違反が記録され，以後は **新しく増えたものだけ** が報告されます。エントリのキーはパッケージ・ルール・namespace・宣言名であって位置ではないので，ファイル内でコードが動いても生き残ります。

そして baseline は **抑制はしますが，是認はしません。** ソースには何も書き込まれないので新しい宣言にはルールがそのまま適用されるし，エントリが消えるのは違反が直ったときだけです。片付いた分は `git diff` にそのまま出ます。

## 実際にやってみた

有名なフラットパッケージである [spf13/cobra](https://github.com/spf13/cobra) に declscope をかけて，**指摘がゼロになるまで直しきった** ものを fork 上の PR として置いてあります。コミットを追うと件数が段階的に減っていくので，どの直し方でどれだけ減るのかが分かると思います。

https://github.com/mpyw-forks/spf13-cobra/pull/1

| 項目 | spf13/cobra |
|:---|---:|
| 対象 | 14 ファイル / 6,138 行 |
| 開始時の `boundary` / `qualify` | 35 / 119 |
| 単位を宣言した後 | 21 / 76 |
| 最終 | **0 / 0** |
| 差分 | 25 ファイル +291/-205 |

:::message alert
これは **本家に向けた提案ではありません。** base も head も自分の fork で，クローズ済みです。バグ報告ではなく，「ファイル分割と設計の対応関係を数えるとどう見えるか」の実例です。
:::

### 実例: リネーム漏れの発見

読みどころを 1 つだけ挙げておきます。**cobra には，自分の規約から取り残されたファイルが 1 つありました。**

補完生成器は 5 つあります。zsh も fish も powershell も，そして bash の V2 でさえ，関数名に自分のシェル名が入っています。

```go
genZshComp
genFishComp
genPowerShellComp
genBashComp // V2
```

ところが **最も古いファイルである `bash_completions.go` だけはシェル名が入っておらず**，名前空間を汚染するような汎用的な名前を使っていました。リネームで namespace を明示すると，こうなります。

```diff
- gen
+ genBashCommands
- writeFlag
+ writeBashFlag
- writeCommands
+ writeBashCommands
```

`writeFlag` が bash のものだと誰も書いていない以上，2 つ目の生成器は自分の `writeFlag` を持てません。このように declscope は，実在の OSS でも **フラットなパッケージの問題を検出できました。**

# AI 時代に必要なのは，判断を記録すること

冒頭の動機に戻りましょう。declscope は，**エージェントの編集が検査される場所ならどこでも** 走ります。CI でも，エージェントのビルドループの中でも同じです。

既存のコードベースなら最初に一度 baseline を取っておきます。するとエージェントには自分の編集が越えた境界だけが見えるようになります。

書かれただけの規約との違いは，2 点に集約されます。

| 性質 | エージェントへの効果 |
|:---|:---|
| 診断が越えた namespace を名指しする | なぜその使用が間違いなのかが伝わり，修復が機械的になる |
| ディレクティブが意図の永続的な記録になる | 次のエージェントは，判断を導出し直さずに継承する |

2 つ目が個人的には本命です。「このヘルパーは共有していい」という判断は，これまでレビューのコメント欄か，人間の記憶の中で消えていきました。declscope ではそれが `//declscope:shared` という 1 行でソースに残り，**次にそのファイルを開いたエージェントが最初に読むもの** になります。

## 導入作業の知識も skill として同梱している

README は「declscope が何であるか」を書く場所です。ただ，**既存のリポジトリに入れるときにエージェントがつまずきやすい点** は，README とは別にまとめておきたい知識でした。それを `declscope-adoption` という skill にして同梱しています。 declscope を入れたリポジトリで普段コードを書くときの指針（宣言をどこに置き，どう名付けるか）は， `declscope-authoring` という別の skill にしました。

```bash
declscope skill install   # gh skill install でも OK
```

`declscope-adoption` には，例えばこういうことが書いてあります。

- **件数を数えるのに診断メッセージを grep するな。** メッセージの文言は正確なインタフェースではない。 `declscope survey` と `declscope inspect` の JSON を使え
- **測定のために baseline を退避するな。** `survey` は baseline に吸収された件数を別のテーブル列で出すので，抑制しているものと指摘が残留しているものが一度に見える
- **`qualify` の 0 件は「綺麗」とは限らない。** 既定で OFF なので，設定を確認せずに 0 を見て「問題なし」と報告してはいけない。設定ファイルはパッケージからモジュールのルートまですべて読まれ，近いファイルが書いたキーだけを上書きする。一番近いファイルだけを見て判断するな
- **設定はリポジトリオーナーの決定であって，エージェントが決めることではない。** 設定ファイルを書く前に聞いて，答えを待て

作業の順序も書いてあります。**`declscope shrink` を先に済ませ，次に `boundary` を，それも広げるのではなく境界を動かして片付けろ。そして測り直せ。** `boundary` を潰す過程で 2 つの namespace が 1 つに統合されると `ondemand` の条件から外れるので，`qualify` の指摘が連鎖的に消えることがあるからです。逆順にやると，消えるはずの指摘をリネームして回る羽目になります。

# 限界

declscope は **1 度に 1 パッケージだけを読み，名前が綴られている場所だけを使用として数えます。** したがって以下は見えません。

- struct の値全体に対する操作（コピー・比較・ゼロ化はフィールドを 1 つも名指ししない）
- リフレクション， `//go:linkname` ，生成コード
- **誰も使っていない宣言**。 `boundary` は使用箇所を探すルールなので，未使用コードは何も報告しない

例外は `declscope shrink` で，`internal/` の Exported な宣言に限ってモジュール全体を読んで判定します。

最後の 1 つについては [`deadcode`](https://pkg.go.dev/golang.org/x/tools/cmd/deadcode) などの未使用コード用 Linter と併用してください。パッケージ間の境界を引きたい場合は [`depguard`](https://github.com/OpenPeeDeeP/depguard) です。 `depguard` がパッケージ間の import を，declscope が各パッケージの内側の参照を検査し，`deadcode` がどこからも使われなくなったコードを見つける，という住み分けになります。

![Go のプログラムを入れ子のフレームで描いた図。api パッケージと database パッケージの間では depguard が「このパッケージはあのパッケージを import してよいか」を問い，api から database への緑の矢印と，database から api への赤い矢印に打ち消し線が引かれている。database の内側，user_repository.go と order_repository.go の間では declscope が「このファイルはあの宣言に手を伸ばしてよいか」を問い，scanOrder から normalizeEmail への赤い矢印に打ち消し線が引かれている。プログラムの縁では deadcode が「そもそも到達可能か」を問い，矢印がどこからも入っていない mail パッケージが unreachable と注記されて灰色になっている。](https://raw.githubusercontent.com/mpyw/declscope/main/docs/boundaries.png)

# まとめ

- **Go の可視性は 2 種類しかなく，ファイル単位の private はない。** フラットなパッケージを保つ限り，「このファイルのもの」という規約は人間の頭の中にしか存在しない
- **AI エージェントはその規約を知らないし，人間が書いていた頃より桁違いの速度で違反を犯してくる。** 自然言語の規約は，決定論的に判定できない以上，守られるかどうかがどうしても非決定論的になる
- **declscope は，パッケージをフラットに保ったまま，その規約を決定論的に検査する。** 越境への対応は必ず「境界を守る」か「意図的な共有だと宣言する」かのどちらか
- **`qualify` も ON にするのがおすすめ。** ただしその指摘は「名前を変えろ」ではなく「そのファイルは，それを宣言する場所として妥当か？」を問うている
- **`internal/` の Exported な宣言は `declscope shrink` で絞れる。** 通常の解析より先に実行し，unexport した宣言にも `boundary` を効かせる
- **AI 時代に必要なのは，判断を記録すること。** ディレクティブは人間が下した判断の永続的な記録になり，次のエージェントはそれを導出し直さずに継承する
- **導入手順そのものも skill として同梱した。** エージェントが読む前提の手順書を作者が書いて配れる時代になった

https://github.com/mpyw/declscope

使ってみて「ここが分かりにくい」「このルールは厳しすぎる」などありましたら，是非 Issue やコメント欄で教えてください。
