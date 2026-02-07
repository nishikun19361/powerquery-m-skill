# リスト関数リファレンス（List.*）

> 詳細リファレンス。関数名の存在確認は [_index.md](./_index.md) を参照。

---

## よくある間違い

| NG（存在しない） | OK（正しい関数名） |
|-----------------|-------------------|
| `List.Filter` | `List.Select` |
| `List.Add` / `List.Append` | `List.Combine` |
| `List.Length` | `List.Count` |
| `List.IndexOf` | `List.PositionOf` |

---

## よく使う関数

### List.Sum
`List.Sum(list as list, optional precision as nullable number) as any`

リスト内の null 以外の値の合計を返す。null 以外の値がない場合は null を返す。

**例:**
```m
List.Sum({1, 2, 3})       // 結果: 6
List.Sum({1, 2, null, 3}) // 結果: 6（null は無視）
```

### List.Average
`List.Average(list as list, optional precision as nullable number) as any`

リスト内の平均値を返す。数値・日付・時刻・datetime・期間で使用可能。空リストは null。

**例:**
```m
List.Average({3, 4, 6})  // 結果: 4.333333333333333
List.Average({#date(2011, 1, 1), #date(2011, 1, 2), #date(2011, 1, 3)})
// 結果: #date(2011, 1, 2)
```

### List.Count
`List.Count(list as list) as number`

リスト内の項目数を返す。

**例:**
```m
List.Count({1, 2, 3})  // 結果: 3

// List.Select と組み合わせて条件付きカウント
List.Count(List.Select({"Red", "Blue", "red", "RED"}, each Text.Lower(_) = "red"))
// 結果: 3
```

### List.Max
`List.Max(list as list, optional default as any, optional comparisonCriteria as any, optional includeNulls as nullable logical) as any`

リスト内の最大値を返す。空リストの場合は既定値を返す。

**例:**
```m
List.Max({1, 4, 7, 3, -2, 5}, 1)  // 結果: 7
List.Max({}, -1)                    // 結果: -1（空リスト）
```

### List.Min
`List.Min(list as list, optional default as any, optional comparisonCriteria as any, optional includeNulls as nullable logical) as any`

リスト内の最小値を返す。空リストの場合は既定値を返す。

**例:**
```m
List.Min({1, 4, 7, 3, -2, 5})  // 結果: -2
List.Min({}, -1)                 // 結果: -1
```

### List.First
`List.First(list as list, optional defaultValue as any) as any`

リストの最初の項目を返す。空リストの場合は既定値（未指定なら null）。

**例:**
```m
List.First({1, 2, 3})  // 結果: 1
List.First({}, -1)      // 結果: -1
```

### List.Last
`List.Last(list as list, optional defaultValue as any) as any`

リストの最後の項目を返す。空リストの場合は既定値（未指定なら null）。

**例:**
```m
List.Last({1, 2, 3})  // 結果: 3
List.Last({}, -1)      // 結果: -1
```

### List.FirstN
`List.FirstN(list as list, countOrCondition as any) as any`

リスト先頭から指定数の項目、または条件を満たす連続した項目を返す。

**例:**
```m
List.FirstN({1, 2, 3, 4, 5}, 3)                    // 結果: {1, 2, 3}
List.FirstN({3, 4, 5, -1, 7, 8, 2}, each _ > 0)    // 結果: {3, 4, 5}
```

### List.LastN
`List.LastN(list as list, optional countOrCondition as any) as any`

リスト末尾から指定数の項目、または条件を満たす連続した項目を返す。

**例:**
```m
List.LastN({3, 4, 5, -1, 7, 8, 2}, 1)              // 結果: {2}
List.LastN({3, 4, 5, -1, 7, 8, 2}, each _ > 0)     // 結果: {7, 8, 2}
```

### List.Skip
`List.Skip(list as list, optional countOrCondition as any) as list`

リスト先頭から指定数または条件を満たす連続項目をスキップしたリストを返す。

**例:**
```m
List.Skip({1, 2, 3, 4, 5}, 3)                // 結果: {4, 5}
List.Skip({5, 4, 2, 6, 1}, each _ > 3)       // 結果: {2, 6, 1}
```

### List.Distinct
`List.Distinct(list as list, optional equationCriteria as any) as list`

重複が削除されたリストを返す。equationCriteria で比較方法を指定可能。

**例:**
```m
List.Distinct({1, 1, 2, 3, 3, 3})  // 結果: {1, 2, 3}
List.Distinct({"apple", "Pear", "aPPle"}, Comparer.OrdinalIgnoreCase)
// 結果: {"apple", "Pear"}
```

### List.Sort
`List.Sort(list as list, optional comparisonCriteria as any) as list`

リストを並べ替える。Order.Ascending（昇順）/ Order.Descending（降順）を指定可能。

**例:**
```m
List.Sort({2, 3, 1})                     // 結果: {1, 2, 3}
List.Sort({2, 3, 1}, Order.Descending)   // 結果: {3, 2, 1}
```

### List.Select
`List.Select(list as list, selection as function) as list`

条件に一致する値のリストを返す。**List.Filter は存在しない。必ず List.Select を使うこと。**

**例:**
```m
List.Select({1, -3, 4, 9, -2}, each _ > 0)  // 結果: {1, 4, 9}

// レコードのリストに対する複合条件
List.Select(
    {[Name = "Alice", Active = true, Amount = 150],
     [Name = "Bob", Active = false, Amount = 200]},
    each [Active] = true and [Amount] > 100
)
// 結果: Alice のレコード
```

### List.Transform
`List.Transform(list as list, transform as function) as list`

各要素に変換関数を適用し、新しいリストを返す。

**例:**
```m
List.Transform({1, 2}, each _ + 1)  // 結果: {2, 3}
List.Transform({"hello", "world"}, each Text.Upper(_))  // 結果: {"HELLO", "WORLD"}
```

### List.Accumulate
`List.Accumulate(list as list, seed as any, accumulator as function) as any`

リスト内の項目を順に処理し、アキュムレータ関数で集計値を累積する。seed は初期値。

**例:**
```m
// 合計を計算
List.Accumulate({1, 2, 3, 4, 5}, 0, (sum, n) => sum + n)
// 結果: 15

// 文字列連結
List.Accumulate(
    {"The", "quick", "brown", "fox"}, null,
    (text, part) => Text.Combine({text, part}, " ")
)
// 結果: "The quick brown fox"
```

### List.Combine
`List.Combine(lists as list) as list`

複数のリストを 1 つのリストにマージする。

**例:**
```m
List.Combine({{1, 2}, {3, 4}})       // 結果: {1, 2, 3, 4}
List.Combine({{1, 2}, {3, {4, 5}}})  // 結果: {1, 2, 3, {4, 5}}（フラット化されない）
```

### List.Zip
`List.Zip(lists as list) as list`

複数リストの同じ位置にある項目を組み合わせる。長さが異なる場合は null で補完。

**例:**
```m
List.Zip({{1, 2}, {3, 4}})  // 結果: {{1, 3}, {2, 4}}
List.Zip({{1, 2}, {3}})     // 結果: {{1, 3}, {2, null}}
```

### List.Contains
`List.Contains(list as list, value as any, optional equationCriteria as any) as logical`

リストに指定した値が含まれているかどうかを返す。

**例:**
```m
List.Contains({1, 2, 3, 4, 5}, 3)  // 結果: true
List.Contains({"Pears", "Rhubarb"}, "rhubarb", Comparer.OrdinalIgnoreCase)
// 結果: true
```

### List.ContainsAny
`List.ContainsAny(list as list, values as list, optional equationCriteria as any) as logical`

リストに別のリストのいずれかの値が含まれているかを返す。

**例:**
```m
List.ContainsAny({1, 2, 3, 4, 5}, {3, 9})  // 結果: true
List.ContainsAny({1, 2, 3, 4, 5}, {6, 7})  // 結果: false
```

### List.RemoveNulls
`List.RemoveNulls(list as list) as list`

リスト内のすべての null 値を削除する。

**例:**
```m
List.RemoveNulls({1, 2, 3, null, 4, 5, null, 6})  // 結果: {1, 2, 3, 4, 5, 6}
```

---

## たまに使う関数

### List.Generate
`List.Generate(initial as function, condition as function, next as function, optional selector as nullable function) as list`

関数を使用して値のリストを生成する。condition が true の間 next で次の値を生成し続ける。

**例:**
```m
List.Generate(() => 10, each _ > 0, each _ - 1)
// 結果: {10, 9, 8, 7, 6, 5, 4, 3, 2, 1}
```

### List.Repeat
`List.Repeat(list as list, count as number) as list`

元のリストを指定回数繰り返す。

**例:**
```m
List.Repeat({1, 2}, 3)  // 結果: {1, 2, 1, 2, 1, 2}
```

### List.Numbers
`List.Numbers(start as number, count as number, optional increment as nullable number) as list`

指定した初期値・個数・増分で数値リストを生成する。既定の増分は 1。

**例:**
```m
List.Numbers(1, 10, 2)  // 結果: {1, 3, 5, 7, 9, 11, 13, 15, 17, 19}
```

### List.Dates
`List.Dates(start as date, count as number, step as duration) as list`

指定した開始日から期間ごとに増分する日付リストを生成する。

**例:**
```m
List.Dates(#date(2011, 12, 31), 5, #duration(1, 0, 0, 0))
// 結果: {#date(2011, 12, 31), #date(2012, 1, 1), ..., #date(2012, 1, 4)}
```

### List.Range
`List.Range(list as list, offset as number, optional count as nullable number) as list`

リストの指定オフセットからサブセットを返す。

**例:**
```m
List.Range({1..10}, 6, 2)  // 結果: {7, 8}
```

### List.InsertRange
`List.InsertRange(list as list, index as number, values as list) as list`

リストの指定位置に値のリストを挿入する（インデックスは 0 始まり）。

**例:**
```m
List.InsertRange({1, 2, 5}, 2, {3, 4})  // 結果: {1, 2, 3, 4, 5}
```

### List.RemoveRange
`List.RemoveRange(list as list, index as number, optional count as nullable number) as list`

リストの指定位置から count 個の値を削除する。

**例:**
```m
List.RemoveRange({1, 2, 3, 4, -6, -2, -1, 5}, 4, 3)  // 結果: {1, 2, 3, 4, 5}
```

### List.ReplaceRange
`List.ReplaceRange(list as list, index as number, count as number, replaceWith as list) as list`

リストの指定位置から count 個の値を別のリストで置換する。

**例:**
```m
List.ReplaceRange({1, 2, 7, 8, 9, 5}, 2, 3, {3, 4})  // 結果: {1, 2, 3, 4, 5}
```

### List.PositionOf
`List.PositionOf(list as list, value as any, optional occurrence as nullable number, optional equationCriteria as any) as any`

値がリストに出現するオフセット（0始まり）を返す。見つからない場合は -1。Occurrence.All で全位置を取得。

**例:**
```m
List.PositionOf({1, 2, 3}, 3)  // 結果: 2
```

### List.PositionOfAny
`List.PositionOfAny(list as list, values as list, optional occurrence as nullable number, optional equationCriteria as any) as any`

指定した値リストのいずれかが出現するオフセットを返す。

**例:**
```m
List.PositionOfAny({1, 2, 3}, {2, 3})  // 結果: 1
```

### List.Union
`List.Union(lists as list, optional equationCriteria as any) as list`

複数リストの和集合（重複除去）を返す。

**例:**
```m
List.Union({{1..5}, {2..6}, {3..7}})  // 結果: {1, 2, 3, 4, 5, 6, 7}
```

### List.Intersect
`List.Intersect(lists as list, optional equationCriteria as any) as list`

複数リストの積集合（共通要素）を返す。

**例:**
```m
List.Intersect({{1..5}, {2..6}, {3..7}})  // 結果: {3, 4, 5}
```

### List.Difference
`List.Difference(list1 as list, list2 as list, optional equationCriteria as any) as list`

list1 のうち list2 に含まれない項目を返す（差集合）。

**例:**
```m
List.Difference({1, 2, 3, 4, 5}, {4, 5, 3})  // 結果: {1, 2}
```

### List.ReplaceValue
`List.ReplaceValue(list as list, oldValue as any, newValue as any, replacer as function) as list`

リスト内の oldValue を newValue に置換する。replacer に Replacer.ReplaceText / Replacer.ReplaceValue を指定。

**例:**
```m
List.ReplaceValue({"a", "B", "a", "a"}, "a", "A", Replacer.ReplaceText)
// 結果: {"A", "B", "A", "A"}
```

### List.RemoveItems
`List.RemoveItems(list1 as list, list2 as list) as list`

list1 から list2 に含まれる値の全出現を削除する。

**例:**
```m
List.RemoveItems({1, 2, 3, 4, 2, 5, 5}, {2, 4, 6})  // 結果: {1, 3, 5, 5}
```

### List.RemoveMatchingItems
`List.RemoveMatchingItems(list1 as list, list2 as list, optional equationCriteria as any) as list`

list1 から list2 に含まれる値の全出現を削除する。equationCriteria で等値テストを制御可能。

**例:**
```m
List.RemoveMatchingItems({1, 2, 3, 4, 5, 5}, {1, 5})  // 結果: {2, 3, 4}
```

### List.TransformMany
`List.TransformMany(list as list, collectionTransform as function, resultTransform as function) as list`

入力リストから要素を展開・投影する。collectionTransform で中間リストに変換し、resultTransform で最終結果を構築。

**例:**
```m
List.TransformMany(
    {[Name = "Alice", Pets = {"Scruffy", "Sam"}], [Name = "Bob", Pets = {"Walker"}]},
    each [Pets],
    (person, pet) => [Name = person[Name], Pet = pet]
)
// 結果: {[Name="Alice", Pet="Scruffy"], [Name="Alice", Pet="Sam"], [Name="Bob", Pet="Walker"]}
```

### List.Buffer
`List.Buffer(list as list) as list`

リストをメモリにバッファーする。再評価されない安定したリストになる。パフォーマンス最適化用。

**例:**
```m
List.Buffer({1..10})  // 結果: {1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
```

### List.NonNullCount
`List.NonNullCount(list as list) as number`

リスト内の null 以外の項目数を返す。

**例:**
```m
List.NonNullCount({1, 2, null, 3, null})  // 結果: 3
```

### List.Median
`List.Median(list as list, optional comparisonCriteria as any) as any`

リストの中央値を返す。偶数個の場合、数値・日時・期間は 2 つの中央値の平均、それ以外は小さい方。

**例:**
```m
List.Median({5, 3, 1, 7, 9})  // 結果: 5
```

### List.Mode
`List.Mode(list as list, optional equationCriteria as any) as any`

リスト内の最頻値を返す。複数ある場合は最後の項目。

**例:**
```m
List.Mode({"A", 1, 2, 3, 3, 4, 5})  // 結果: 3
```

### List.StandardDeviation
`List.StandardDeviation(numbersList as list) as nullable number`

リスト内の値の標準偏差（標本ベース）を返す。

**例:**
```m
List.StandardDeviation({1..5})  // 結果: 1.5811388300841898
```

### List.IsEmpty
`List.IsEmpty(list as list) as logical`

リストが空（長さ 0）かどうかを返す。

**例:**
```m
List.IsEmpty({})      // 結果: true
List.IsEmpty({1, 2})  // 結果: false
```

### List.Random
`List.Random(count as number, optional seed as nullable number) as list`

0 から 1 の範囲の乱数リストを生成する。seed 指定で再現可能。

**例:**
```m
List.Random(3, 2)  // 結果: {0.883002, 0.245344, 0.723212}
```
