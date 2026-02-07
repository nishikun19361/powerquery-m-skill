---
name: powerquery-m
description: Power Query M言語のコードを生成・レビューする。M言語を書くとき、Power Queryの関数を使うとき、Excel関数をM言語に変換するとき、CSVやExcelの読み込みクエリを作るときに使う。
---

# Power Query M言語 生成スキル

M言語コードを生成する際は、本スキルのルールに従い、references/ 内のリファレンスを参照すること。

---

## 基本文法ルール

### let/in 構文
```m
let
    ステップ1 = ...,    // カンマで区切る
    ステップ2 = ...,    // 最後のステップにはカンマなし
    ステップ3 = ...
in
    ステップ3
```

### カンマ規則
- 各ステップの末尾にカンマ `,` を付ける
- **最後のステップ（in の直前）にはカンマを付けない**

### リテラル規則

| 要素 | 正しい書き方 | NG |
|------|-------------|-----|
| 文字列 | `"ダブルクォート"` | `'シングルクォート'` |
| 比較（等しい） | `=` | `==` |
| 比較（等しくない） | `<>` | `!=` |
| 論理演算 | `and` `or` `not`（小文字） | `AND` `OR` `NOT` |
| null | `null`（小文字） | `NULL` `Null` |
| 真偽値 | `true` `false`（小文字） | `True` `False` |
| リスト | `{1, 2, 3}` | `[1, 2, 3]` |
| レコード | `[Name = "A", Age = 30]` | `{Name: "A"}` |

### 日本語列名
- スペースなし → `"列名"` でOK（`#` 不要）
- スペースあり → `#"列 名"` 形式が必要

### each と _
- `each` は `(_) =>` の糖衣構文
- `each [列名]` は `each _[列名]` と同じ

### 型の指定

| 型 | 書き方 |
|------|--------|
| テキスト | `type text` |
| 整数 | `Int64.Type` |
| 小数 | `type number` |
| 日付 | `type date` |
| 日時 | `type datetime` |
| 論理 | `type logical` |
| 通貨 | `Currency.Type` |

---

## よくある間違い（存在しない関数名）

| NG（存在しない） | OK（正しい関数名） |
|-----------------|-------------------|
| `Table.Filter` | `Table.SelectRows` |
| `Table.GroupBy` | `Table.Group` |
| `Table.Merge` | `Table.NestedJoin` |
| `Table.Union` / `Table.Append` | `Table.Combine` |
| `Table.OrderBy` | `Table.Sort` |
| `Table.AddColumns`（複数形） | `Table.AddColumn`（単数形） |
| `List.Filter` | `List.Select` |
| `Text.Left` / `Text.Right` | `Text.Start` / `Text.End` |
| `Text.Substring` | `Text.Middle` |
| `Text.IndexOf` | `Text.PositionOf` |
| `Csv.Read` | `Csv.Document` |
| `Excel.Open` | `Excel.Workbook` |
| `File.Read` | `File.Contents` |
| `Date.Now` / `Date.Today` | `Date.From(DateTime.LocalNow())` |
| `DateTime.Now` | `DateTime.LocalNow` |
| `JoinKind.Left` | `JoinKind.LeftOuter` |
| `JoinKind.Right` | `JoinKind.RightOuter` |

**関数名に迷ったら [references/_index.md](references/_index.md) を確認すること。**

---

## 主要関数の引数順

### Table.NestedJoin（6引数）
```m
Table.NestedJoin(
    左テーブル,           // 第1: 左テーブル
    {"左キー列"},         // 第2: 左キー（リスト）
    右テーブル,           // 第3: 右テーブル
    {"右キー列"},         // 第4: 右キー（リスト）
    "新列名",            // 第5: ネスト列名
    JoinKind.LeftOuter   // 第6: 結合種類
)
```

### Table.Group
```m
Table.Group(テーブル, {"グループキー"}, {
    {"合計", each List.Sum([金額]), Int64.Type},
    {"件数", each Table.RowCount(_), Int64.Type}
})
```

### Table.Sort
```m
Table.Sort(テーブル, {{"金額", Order.Descending}, {"日付", Order.Ascending}})
// "asc"/"desc" は使えない。Order.Ascending / Order.Descending を使う
```

### Table.ReplaceValue
```m
Table.ReplaceValue(テーブル, null, 0, Replacer.ReplaceValue, {"列1", "列2"})
// Replacer.ReplaceValue — 値全体を置換
// Replacer.ReplaceText — テキスト部分一致で置換
```

---

## JoinKind の有効な値

| OK | NG（存在しない） |
|----|-----------------|
| `JoinKind.LeftOuter` | `JoinKind.Left` |
| `JoinKind.RightOuter` | `JoinKind.Right` |
| `JoinKind.Inner` | `JoinKind.Cross` |
| `JoinKind.FullOuter` | `JoinKind.Outer` |
| `JoinKind.LeftAnti` | |
| `JoinKind.RightAnti` | |

---

## Excel関数 → M言語 変換

| Excel関数 | M言語 |
|-----------|-------|
| VLOOKUP / XLOOKUP | `Table.NestedJoin` + `Table.ExpandTableColumn` |
| SUMIF / SUMIFS | `Table.Group` + `List.Sum` |
| COUNTIF | `Table.Group` + `Table.RowCount` |
| IF | `if [条件] then [真] else [偽]` |
| LEFT(A1, 3) | `Text.Start([列名], 3)` |
| RIGHT(A1, 3) | `Text.End([列名], 3)` |
| MID(A1, 2, 3) | `Text.Middle([列名], 1, 3)` ※0始まり |
| TRIM | `Text.Trim([列名])` |
| SUBSTITUTE | `Text.Replace([列名], "旧", "新")` |
| CONCATENATE | `Text.Combine({[列A], [列B]}, "-")` |
| FILTER | `Table.SelectRows(テーブル, each [条件])` |
| SORT | `Table.Sort(テーブル, {{"列名", Order.Ascending}})` |
| UNIQUE | `Table.Distinct(テーブル)` |

---

## 命名規則

- ステップ名は**日本語で意味が分かる名前**: `ソース`, `ヘッダー昇格`, `型変換`, `空白行除去`
- インデント: **4スペース**
- コメント: `//` で行コメント

---

## 詳細リファレンス

シグネチャ・引数説明・使用例の詳細は以下を参照:

| ファイル | 内容 |
|---------|------|
| [references/_index.md](references/_index.md) | 関数名の存在確認インデックス（✅/❌形式） |
| [references/table.md](references/table.md) | テーブル関数（最重要） |
| [references/list.md](references/list.md) | リスト関数 |
| [references/text.md](references/text.md) | テキスト関数 |
| [references/date_time.md](references/date_time.md) | 日付・時刻・期間関数 |
| [references/number_record_value.md](references/number_record_value.md) | 数値・レコード・値・型関数 |
| [references/data_access.md](references/data_access.md) | データアクセス関数 |
| [references/grammar.md](references/grammar.md) | M言語の文法 |
| [references/powerquery-m.txt](references/powerquery-m.txt) | MS公式リファレンス全量（詳細調査用） |
