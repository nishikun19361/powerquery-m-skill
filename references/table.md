# テーブル関数リファレンス（Table.*）

> 詳細リファレンス。関数名の存在確認は [_index.md](./_index.md) を参照。

## よくある間違い

| NG（存在しない） | OK（正しい関数名） |
|-----------------|-------------------|
| `Table.Filter` | `Table.SelectRows` |
| `Table.GroupBy` | `Table.Group` |
| `Table.Merge` | `Table.NestedJoin` |
| `Table.Union` / `Table.Append` | `Table.Combine` |
| `Table.OrderBy` | `Table.Sort` |
| `Table.AddColumns`（複数形） | `Table.AddColumn`（単数形） |
| `JoinKind.Left` | `JoinKind.LeftOuter` |
| `JoinKind.Right` | `JoinKind.RightOuter` |

---

## よく使う関数

### Table.SelectRows
`Table.SelectRows(table as table, condition as function) as table`

条件に一致する行のみを含むテーブルを返す。Excel の FILTER 関数に相当。

> **よくある間違い:** `Table.Filter` は存在しない。必ず `Table.SelectRows` を使うこと。

**例1:** CustomerID が 2 より大きい行を選択
```m
Table.SelectRows(ソース, each [CustomerID] > 2)
```
**例2:** 名前に "B" が含まれない行を選択
```m
Table.SelectRows(ソース, each not Text.Contains([Name], "B"))
```

### Table.AddColumn
`Table.AddColumn(table as table, newColumnName as text, columnGenerator as function, optional columnType as nullable type) as table`

テーブルに新しい列を追加する。各行の値は `columnGenerator` 関数で計算される。

> **よくある間違い:** `Table.AddColumns`（複数形）は存在しない。単数形の `Table.AddColumn` を使うこと。

**例:** Price と Shipping の合計列を追加
```m
Table.AddColumn(ソース, "TotalPrice", each [Price] + [Shipping], type number)
```

### Table.SelectColumns
`Table.SelectColumns(table as table, columns as any, optional missingField as nullable number) as table`

指定した列のみを含むテーブルを返す。列の順序は `columns` の指定順になる。

**例1:** `Table.SelectColumns(ソース, "Name")`
**例2:** `Table.SelectColumns(ソース, {"CustomerID", "Name"})`

### Table.RemoveColumns
`Table.RemoveColumns(table as table, columns as any, optional missingField as nullable number) as table`

指定した列を削除したテーブルを返す。

**例:**
```m
Table.RemoveColumns(ソース, "Phone")
// 複数列: Table.RemoveColumns(ソース, {"Phone", "Fax"})
```

### Table.RenameColumns
`Table.RenameColumns(table as table, renames as list, optional missingField as nullable number) as table`

列名を変更する。`renames` は `{"旧名", "新名"}` またはリストのリスト。

**例1:** `Table.RenameColumns(ソース, {"CustomerNum", "CustomerID"})`
**例2:** 複数列の名前変更
```m
Table.RenameColumns(ソース, {{"CustomerNum", "CustomerID"}, {"PhoneNum", "Phone"}})
```

### Table.TransformColumnTypes
`Table.TransformColumnTypes(table as table, typeTransformations as list, optional culture as nullable text) as table`

指定した列の型を変換する。Power Query で最も頻繁に使う関数の一つ。

**例1:** 単一列 `Table.TransformColumnTypes(ソース, {"a", type text})`
**例2:** 複数列の型変換
```m
Table.TransformColumnTypes(ソース, {
    {"日付", type date}, {"金額", Int64.Type}, {"名前", type text}
})
```

### Table.ReplaceValue
`Table.ReplaceValue(table as table, oldValue as any, newValue as any, replacer as function, columnsToSearch as list) as table`

テーブルの指定した列の値を新しい値に置き換える。
- `Replacer.ReplaceValue` -- 値全体を置換（null → 0 等）
- `Replacer.ReplaceText` -- テキストの部分一致で置換

**例1:** 値全体の置換
```m
Table.ReplaceValue(ソース, "goodbye", "world", Replacer.ReplaceValue, {"B"})
```
**例2:** テキスト部分置換
```m
Table.ReplaceValue(ソース, "ur", "or", Replacer.ReplaceText, {"B"})
```

### Table.TransformColumns
`Table.TransformColumns(table as table, transformOperations as list, optional defaultTransformation as nullable function, optional missingField as nullable number) as table`

1つ以上の列の値を変換する。`transformOperations` は `{列名, 変換関数}` または `{列名, 変換関数, 新しい型}` のリスト。

**例1:** 列Aをテキスト→数値、列Bを数値→テキストに変換
```m
Table.TransformColumns(ソース, {{"A", Number.FromText}, {"B", Text.From}})
```
**例2:** 特定列を変換し、残りの列にもデフォルト変換を適用
```m
Table.TransformColumns(ソース, {"B", each Text.From(_ + 1), type text}, Number.FromText)
```

### Table.Group
`Table.Group(table as table, key as any, aggregatedColumns as list, optional groupKind as nullable number, optional comparer as nullable function) as table`

キー列でグループ化し、集計列を追加する。Excel の SUMIF / COUNTIF に相当。

> **よくある間違い:** `Table.GroupBy` は存在しない。必ず `Table.Group` を使うこと。

`aggregatedColumns` の各要素は `{新列名, 集計式}` または `{新列名, 集計式, 型}` の形式。

**例1:** 単一キー・単一集計
```m
Table.Group(ソース, "CustomerID", {"total", each List.Sum([price])})
```
**例2:** 複数キー・複数集計
```m
Table.Group(ソース, {"部門", "年度"}, {
    {"合計", each List.Sum([金額]), Int64.Type},
    {"件数", each Table.RowCount(_), Int64.Type}
})
```

### Table.Sort
`Table.Sort(table as table, comparisonCriteria as any) as table`

テーブルを並べ替える。

> **よくある間違い:**
> - `Table.OrderBy` は存在しない。`Table.Sort` を使うこと。
> - `"asc"` / `"desc"` は使えない。`Order.Ascending` / `Order.Descending` を使うこと。

**例1:** 昇順 `Table.Sort(ソース, {"OrderID"})`
**例2:** 降順 `Table.Sort(ソース, {"OrderID", Order.Descending})`
**例3:** 複数列ソート
```m
Table.Sort(ソース, {{"CustomerID", Order.Ascending}, {"OrderID", Order.Descending}})
```

### Table.NestedJoin
`Table.NestedJoin(table1 as table, key1 as any, table2 as any, key2 as any, newColumnName as text, optional joinKind as nullable number, optional keyEqualityComparers as nullable list) as table`

2つのテーブルをキー列で結合し、結果をネストされたテーブル列として追加する。XLOOKUP / VLOOKUP に相当。通常 `Table.ExpandTableColumn` とセットで使う。

> **よくある間違い:**
> - `Table.Merge` は存在しない。`Table.NestedJoin` を使うこと。
> - `JoinKind.Left` は存在しない。`JoinKind.LeftOuter` を使うこと。
> - `joinKind` 省略時は `JoinKind.LeftOuter`（左外部結合）。

**JoinKind の有効な値:** `JoinKind.Inner`, `JoinKind.LeftOuter`, `JoinKind.RightOuter`, `JoinKind.FullOuter`, `JoinKind.LeftAnti`, `JoinKind.RightAnti`

**例:**
```m
Table.NestedJoin(左テーブル, {"キー列"}, 右テーブル, {"キー列"}, "結合先", JoinKind.LeftOuter)
```

### Table.ExpandTableColumn
`Table.ExpandTableColumn(table as table, column as text, columnNames as list, optional newColumnNames as nullable list) as table`

ネストされたテーブル列を複数の列に展開する。`Table.NestedJoin` の後に使用する。

**例:**
```m
Table.ExpandTableColumn(結合済み, "結合先", {"Name", "Phone"}, {"顧客名", "電話番号"})
```

### Table.Combine
`Table.Combine(tables as list, optional columns as any) as table`

複数のテーブルを縦方向に結合する。Excel の UNION / テーブル追加に相当。

> **よくある間違い:** `Table.Union` / `Table.Append` は存在しない。`Table.Combine` を使うこと。

**例1:** `Table.Combine({テーブル1, テーブル2, テーブル3})`
**例2:** 異なる構造のテーブルを結合（不足列はnull補完）
```m
Table.Combine({
    Table.FromRecords({[Name = "Bob", Phone = "123"]}),
    Table.FromRecords({[Fax = "987", Phone = "838"]})
})
```

### Table.PromoteHeaders
`Table.PromoteHeaders(table as table, optional options as nullable record) as table`

最初の行を列ヘッダー（列名）として昇格する。CSVやExcelの読み込み後によく使う。

**例:** `Table.PromoteHeaders(ソース)`
```m
// オプション付き:
Table.PromoteHeaders(ソース, [PromoteAllScalars = true, Culture = "ja-JP"])
```

### Table.DemoteHeaders
`Table.DemoteHeaders(table as table) as table`

列ヘッダーを値の最初の行に降格する。列名は Column1, Column2, ... になる。

**例:** `Table.DemoteHeaders(ソース)`

### Table.Skip
`Table.Skip(table as table, optional countOrCondition as any) as table`

テーブルの先頭から指定した行数をスキップする。ヘッダー前の不要行を除去する場合に使う。

**例1:** `Table.Skip(ソース, 1)`
**例2:** 条件を満たす間スキップ `Table.Skip(ソース, each [Price] > 25)`

### Table.FillDown
`Table.FillDown(table as table, columns as list) as table`

指定列の null セルに、直上の非 null 値を下方向へ伝播する。

**例:** `Table.FillDown(ソース, {"Place"})`

### Table.ColumnNames
`Table.ColumnNames(table as table) as list`

テーブルの列名をテキストのリストとして返す。

**例:** `Table.ColumnNames(ソース)` -- 結果: `{"CustomerID", "Name", "Phone"}`

### Table.RowCount
`Table.RowCount(table as table) as number`

テーブルの行数を返す。

**例:** `Table.RowCount(ソース)` -- 結果: `3`

---

## たまに使う関数

### Table.Distinct
`Table.Distinct(table as table, optional equationCriteria as any) as table`

重複行を削除する。`equationCriteria` で比較対象列を指定可能。

**例:** `Table.Distinct(ソース)` / 特定列のみ: `Table.Distinct(ソース, "b")`

### Table.AddIndexColumn
`Table.AddIndexColumn(table as table, newColumnName as text, optional initialValue as nullable number, optional increment as nullable number, optional columnType as nullable type) as table`

連番のインデックス列を追加する。既定では 0 始まり、1 ずつ増加。

**例:** `Table.AddIndexColumn(ソース, "Index", 1, 1)`

### Table.ReorderColumns
`Table.ReorderColumns(table as table, columnOrder as list, optional missingField as nullable number) as table`

列の表示順序を変更する。

**例:** `Table.ReorderColumns(ソース, {"Name", "Phone"})`

### Table.SplitColumn
`Table.SplitColumn(table as table, sourceColumn as text, splitter as function, optional columnNamesOrNumber as any, optional default as any, optional extraColumns as any) as table`

1つの列を区切り文字等で複数列に分割する。

**例:**
```m
Table.SplitColumn(ソース, "Name", Splitter.SplitTextByDelimiter(" "), {"FirstName", "LastName"})
```

### Table.CombineColumns
`Table.CombineColumns(table as table, sourceColumns as list, combiner as function, column as text) as table`

複数列を1つの列に結合する。`Table.SplitColumn` の逆操作。

**例:**
```m
Table.CombineColumns(ソース, {"LastName", "FirstName"}, Combiner.CombineTextByDelimiter(",", QuoteStyle.None), "FullName")
```

### Table.UnpivotColumns
`Table.UnpivotColumns(table as table, unpivotColumns as list, attributeColumn as text, valueColumn as text) as table`

指定列をピボット解除（列を行に変換）する。`Table.Unpivot` はエイリアス。

**例:** `Table.UnpivotColumns(ソース, {"a", "b", "c"}, "attribute", "value")`

### Table.UnpivotOtherColumns
`Table.UnpivotOtherColumns(table as table, pivotColumns as list, attributeColumn as text, valueColumn as text) as table`

指定列以外のすべてをピボット解除する。列が動的に増減する場合に便利。

**例:** `Table.UnpivotOtherColumns(ソース, {"key"}, "column1", "column2")`

### Table.Pivot
`Table.Pivot(table as table, pivotValues as list, attributeColumn as text, valueColumn as text, optional aggregationFunction as nullable function) as table`

行を列に変換する（ピボット）。`Table.Unpivot` の逆操作。

**例:** `Table.Pivot(ソース, {"a", "b", "c"}, "attribute", "value")`

### Table.Transpose
`Table.Transpose(table as table, optional columns as any) as table`

行と列を入れ替える（転置）。

**例:** `Table.Transpose(ソース)`

### Table.ExpandRecordColumn
`Table.ExpandRecordColumn(table as table, column as text, fieldNames as list, optional newColumnNames as nullable list) as table`

レコード型の列を複数列に展開する。

**例:** `Table.ExpandRecordColumn(ソース, "a", {"aa", "bb", "cc"})`

### Table.ExpandListColumn
`Table.ExpandListColumn(table as table, column as text) as table`

リスト型の列を複数行に展開する。

**例:** `Table.ExpandListColumn(ソース, "Name")`

### Table.Buffer
`Table.Buffer(table as table, optional options as nullable record) as table`

テーブルをメモリにバッファリングし、評価中に外部変更から分離する。パフォーマンスチューニングで使用。

**例:** `Table.Buffer(ソース)`

### Table.FillUp
`Table.FillUp(table as table, columns as list) as table`

指定列の null セルに、直下の非 null 値を上方向へ伝播する。`Table.FillDown` の逆方向版。

**例:** `Table.FillUp(ソース, {"Column2"})`

### Table.Schema
`Table.Schema(table as table) as table`

テーブルの列情報（名前、位置、型名、NULL許容等）を記述するテーブルを返す。デバッグ時に便利。

**例:** `Table.Schema(ソース)` -- 列: Name, Position, TypeName, Kind, IsNullable, ...

### Table.FromRecords
`Table.FromRecords(records as list, optional columns as any, optional missingField as nullable number) as table`

レコードのリストからテーブルを作成する。

**例:** `Table.FromRecords({[CustomerID = 1, Name = "Bob"], [CustomerID = 2, Name = "Jim"]})`

### Table.ToRecords
`Table.ToRecords(table as table) as list`

テーブルをレコードのリストに変換する。

**例:** `Table.ToRecords(ソース)`

### Table.FromRows
`Table.FromRows(rows as list, optional columns as any) as table`

行リストのリストからテーブルを作成する。

**例:** `Table.FromRows({{1, "Bob"}, {2, "Jim"}}, {"CustomerID", "Name"})`

### Table.FromColumns
`Table.FromColumns(lists as list, optional columns as any) as table`

列リストのリストからテーブルを作成する。

**例:** `Table.FromColumns({{1, 2}, {"Bob", "Jim"}}, {"CustomerID", "Name"})`

### Table.FirstN
`Table.FirstN(table as table, countOrCondition as any) as table`

テーブルの先頭から指定行数を返す。条件指定も可能。

**例:** `Table.FirstN(ソース, 2)` / 条件付き: `Table.FirstN(ソース, each [a] > 0)`

### Table.LastN
`Table.LastN(table as table, countOrCondition as any) as table`

テーブルの末尾から指定行数を返す。

**例:** `Table.LastN(ソース, 2)`

### Table.Range
`Table.Range(table as table, offset as number, optional count as nullable number) as table`

指定オフセット（0始まり）から指定行数を返す。

**例:** `Table.Range(ソース, 1, 2)` -- offset=1 から 2行を取得

### Table.Join
`Table.Join(table1 as table, key1 as any, table2 as table, key2 as any, optional joinKind as nullable number, optional joinAlgorithm as nullable number, optional keyEqualityComparers as nullable list) as table`

2つのテーブルを結合し、結果をフラットなテーブルとして返す。`Table.NestedJoin` と異なりネストしない。既定は内部結合。

**例:** `Table.Join(顧客, "CustomerID", 注文, "CustomerID", JoinKind.LeftOuter)`

### Table.FuzzyNestedJoin
`Table.FuzzyNestedJoin(table1 as table, key1 as any, table2 as table, key2 as any, newColumnName as text, optional joinKind as nullable number, optional joinOptions as nullable record) as table`

あいまい一致（テキストの類似性ベース）でテーブルを結合する。`joinOptions` で閾値等を制御。

**例:**
```m
Table.FuzzyNestedJoin(左, {"Name1"}, 右, {"Name2"}, "Result", JoinKind.LeftOuter, [IgnoreCase = true, Threshold = 0.80])
```

### Table.Max / Table.Min
`Table.Max(table as table, comparisonCriteria as any, optional default as any) as any`
`Table.Min(table as table, comparisonCriteria as any, optional default as any) as any`

指定列で最大/最小値を持つ行（レコード）を返す。

**例:** `Table.Max(ソース, "a")` -- 結果: `[a = 6, b = 8]`

### Table.MaxN / Table.MinN
`Table.MaxN(table as table, comparisonCriteria as any, countOrCondition as any) as table`
`Table.MinN(table as table, comparisonCriteria as any, countOrCondition as any) as table`

指定列で上位/下位N行を返す。

**例:** `Table.MaxN(ソース, "a", each [a] > 0)` / `Table.MinN(ソース, "a", each [a] < 3)`

### Table.Contains
`Table.Contains(table as table, row as record, optional equationCriteria as any) as logical`

テーブルに指定レコードが行として含まれているかどうかを返す。

**例:** `Table.Contains(ソース, [Name = "Bob"])` -- 結果: `true`

### Table.FindText
`Table.FindText(table as table, text as text) as table`

指定テキストを含む行を返す。全列を対象にテキスト検索する。

**例:** `Table.FindText(ソース, "Bob")`

### Table.Partition
`Table.Partition(table as table, column as text, groups as number, hash as function) as list`

ハッシュ関数に基づいてテーブルを指定数のテーブルに分割する。

**例:** `Table.Partition(ソース, "a", 2, each _)`
