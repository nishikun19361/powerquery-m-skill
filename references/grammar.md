# Power Query M言語 文法リファレンス

> 出典: https://learn.microsoft.com/ja-jp/powerquery-m/power-query-m-language-specification

---

## 1. let/in 式

```m
let
    変数名 = 式,
    変数名 = 式
in
    最終式
```

- 各ステップはカンマ `,` で区切る
- **最後のステップにはカンマを付けない**
- `in` の後に最終ステップ名を書く

---

## 2. プリミティブ値と型

| 型 | 例 | M言語での型指定 |
|---|---|---|
| number | `0`, `1`, `-1`, `1.5`, `2.3e-5` | `type number` |
| integer | `1`, `100` | `Int64.Type` |
| text | `"abc"` | `type text` |
| logical | `true`, `false` | `type logical` |
| null | `null` | `type null` |
| date | `#date(2025,1,15)` | `type date` |
| datetime | `#datetime(2025,1,15,9,0,0)` | `type datetime` |
| datetimezone | `#datetime(2025,1,15,9,0,0,-9,0)` | `type datetimezone` |
| time | `#time(12,34,56)` | `type time` |
| duration | `#duration(1,2,30,0)` | `type duration` |
| binary | | `type binary` |

### 特殊な数値
- `#nan` — Not a Number
- `#infinity` — 正の無限大
- `-#infinity` — 負の無限大

---

## 3. データ構造

### リスト `{}`
```m
{1, 2, 3}                     // 数値リスト
{1, "a", true}                 // 混合型リスト
{}                             // 空リスト
{1, 2, 3}{0}                  // インデックスアクセス → 1（0始まり）
{1, 2, 3}{5}?                 // オプショナルアクセス → null
```

### レコード `[]`
```m
[Name = "田中", Age = 30]       // レコード
[Name = "田中"][Name]           // フィールドアクセス → "田中"
[A = 1][C]?                    // オプショナル → null
```

### テーブル `#table`
```m
// 暗黙の型
#table({"列A", "列B"}, {{1, "a"}, {2, "b"}})

// 明示的な型
#table(type table [列A = number, 列B = text], {{1, "a"}, {2, "b"}})

// 行アクセス（0始まり）
テーブル{0}                    // 最初の行（レコード）
テーブル{[列A = 2]}            // 列Aが2の行
```

---

## 4. 演算子

### 算術演算子
| 演算子 | 意味 | 例 |
|--------|------|-----|
| `+` | 加算 | `1 + 2` → `3` |
| `-` | 減算 | `5 - 3` → `2` |
| `*` | 乗算 | `2 * 4` → `8` |
| `/` | 除算 | `8 / 2` → `4` |

### 比較演算子
| 演算子 | 意味 | 例 |
|--------|------|-----|
| `=` | 等しい | `1 = 1` → `true` |
| `<>` | 等しくない | `1 <> 2` → `true` |
| `<` | より小さい | `1 < 2` → `true` |
| `>` | より大きい | `2 > 1` → `true` |
| `<=` | 以下 | `1 <= 1` → `true` |
| `>=` | 以上 | `2 >= 1` → `true` |

**注意**: `==` や `!=` は存在しない

### 論理演算子（小文字のみ）
| 演算子 | 意味 | 例 |
|--------|------|-----|
| `and` | 論理積 | `true and false` → `false` |
| `or` | 論理和 | `true or false` → `true` |
| `not` | 否定 | `not true` → `false` |

**ショートサーキット評価**:
```m
false and error "x"    // false（右辺は評価されない）
true or error "x"      // true（右辺は評価されない）
```

### null合体演算子 `??`
```m
null ?? 2              // 2
1 ?? 2                 // 1
```

### 結合演算子 `&`
```m
"AB" & "CDE"           // "ABCDE"（テキスト連結）
{1, 2} & {3}           // {1, 2, 3}（リスト結合）
[x=1] & [y=2]          // [x=1, y=2]（レコードマージ）
#date(2025,1,15) & #time(9,0,0)  // #datetime(2025,1,15,9,0,0)
```

### 型演算子
```m
1 is number             // true（型チェック）
"A" as number           // error（型アサーション失敗）
null is nullable number // true
```

### メタデータ演算子
```m
"Mozart" meta [Rating = 5]
Value.Metadata("Mozart" meta [Rating = 5])  // [Rating = 5]
```

### 演算子の優先順位（高い順）
1. `()` `[]` `{}` — アクセス
2. `+x` `-x` `not` — 単項
3. `meta` — メタデータ
4. `*` `/` — 乗除
5. `+` `-` — 加減
6. `<` `>` `<=` `>=` — 比較
7. `=` `<>` — 等値
8. `as` `is` — 型
9. `and` — 論理積
10. `or` — 論理和
11. `??` — null合体

---

## 5. 条件式（if/then/else）

```m
if [金額] > 10000 then "高額" else "通常"

// ネスト（IFS相当）
if [金額] > 10000 then "高額"
else if [金額] > 5000 then "中額"
else "少額"
```

---

## 6. 関数

### 関数定義
```m
(x, y) => x + y

// 型指定付き
(x as number, y as number) as number => x + y

// optionalパラメータ
(x as number, optional y as number) as number =>
    if y = null then x else x + y
```

### each 糖衣構文
```m
// eachは (_) => の省略形
each [列名]           // (_) => _[列名] と同じ
each _ + 1            // (_) => _ + 1 と同じ
```

---

## 7. エラー処理

### エラーの発生
```m
error "メッセージ"

error Error.Record("FileNotFound", "ファイルが見つかりません", "my.txt")
```

### try/otherwise
```m
try 危険な式 otherwise 既定値

// 例
try Number.FromText("abc") otherwise 0    // 0
```

### try/catch
```m
try 危険な式 catch (e) => エラー時の式

// 例
try Number.FromText("abc") catch (e) => e[Message]
```

### tryの戻り値
```m
try "A"
// [HasError = false, Value = "A"]

try error "A"
// [HasError = true, Error = [Reason = "Expression.Error", Message = "A", Detail = null]]
```

### 未実装（省略記号）
```m
(x, y) => if x > y then x - y else ...
// 呼ばれると "Expression.Error: Not Implemented" エラー
```

---

## 8. 型システム

### プリミティブ型一覧
```
any, anynonnull, binary, date, datetime, datetimezone,
duration, function, list, logical, none, null, number,
record, table, text, time, type
```

### null許容型
```m
type nullable number           // numberまたはnull
42 is nullable number          // true
null is nullable number        // true
```

### 複合型
```m
type {number}                               // 数値のリスト型
type [Name = text, Age = number]            // レコード型
type [Name = text, optional Note = text]    // optionalフィールド
type [Name = text, ...]                     // オープンレコード型
type table [A = text, B = number]           // テーブル型
type function (x as number) as text         // 関数型
```

### 型操作
```m
Value.Type(42)                              // type number
Value.Type({1, 2})                          // type list
Type.Is(type text, type nullable text)      // true
Type.NonNullable(type nullable text)        // type text
Type.ListItem(type {number})                // type number
```

---

## 9. 識別子

### 通常の識別子
```m
MyVariable
Source
x
```

### 一般化された識別子（特殊文字を含む場合）
```m
#"売上金額"
#"合計 請求金額小計"
#"今日のデータ:"
```

### 識別子のルール
- 英数字、アンダースコア、日本語文字はそのまま使用可能
- スペース、記号を含む場合は `#"..."` で囲む
- 予約語（`if`, `then`, `else`, `let`, `in` 等）を識別子にする場合も `#"..."` が必要

---

## 10. 日付/時刻リテラル

```m
#date(2025, 1, 15)                          // 日付
#time(9, 30, 0)                             // 時刻
#datetime(2025, 1, 15, 9, 30, 0)            // 日時
#datetimezone(2025, 1, 15, 9, 30, 0, 9, 0)  // タイムゾーン付き（+09:00）
#duration(1, 2, 30, 0)                      // 1日2時間30分
```

### 日付の演算
```m
#date(2025, 1, 15) + #duration(30, 0, 0, 0)   // 30日後
#date(2025, 1, 31) - #date(2025, 1, 1)         // #duration(30, 0, 0, 0)
#date(2025, 1, 15) & #time(9, 0, 0)            // #datetime(2025, 1, 15, 9, 0, 0)
```
