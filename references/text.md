# テキスト関数リファレンス（Text.*）

> 詳細リファレンス。関数名の存在確認は [_index.md](./_index.md) を参照。

## よくある間違い

| NG（存在しない） | OK（正しい関数名） |
|-----------------|-------------------|
| `Text.Left` | `Text.Start` |
| `Text.Right` | `Text.End` |
| `Text.Substring` | `Text.Middle` |
| `Text.IndexOf` | `Text.PositionOf` |

> **注意**: `Text.Middle` は **0始まり**。Excel の `MID` は 1始まりなので開始位置を 1 引くこと。
> - Excel: `MID("Hello", 2, 3)` → `"ell"`
> - M言語: `Text.Middle("Hello", 1, 3)` → `"ell"`

---

## よく使う関数

### Text.Contains
`Text.Contains(text as nullable text, substring as text, optional comparer as nullable function) as nullable logical`

テキストに部分文字列が含まれるか判定する。既定では大文字小文字を区別する。

```m
Text.Contains("Hello World", "Hello")                              // true
Text.Contains("Hello World", "hello")                              // false
Text.Contains("Hello World", "hello", Comparer.OrdinalIgnoreCase)  // true
```

### Text.StartsWith
`Text.StartsWith(text as nullable text, substring as text, optional comparer as nullable function) as nullable logical`

テキストが指定した文字列で始まるかを返す。

```m
Text.StartsWith("Hello, World", "Hello")                                // true
Text.StartsWith("Hello, World", "hello", Comparer.OrdinalIgnoreCase)    // true
```

### Text.EndsWith
`Text.EndsWith(text as nullable text, substring as text, optional comparer as nullable function) as nullable logical`

テキストが指定した文字列で終わるかを返す。

```m
Text.EndsWith("Hello, World", "World")  // true
Text.EndsWith("Hello, World", "world")  // false
```

### Text.Split
`Text.Split(text as text, separator as text) as list`

区切り文字列でテキストを分割しリストを返す。区切りは1文字でも複数文字でもよい。

```m
Text.Split("Name|Address|Phone", "|")           // {"Name", "Address", "Phone"}
Text.Split("A, the B, the C", ", the ")          // {"A", "B", "C"}
```

### Text.Combine
`Text.Combine(texts as list, optional separator as nullable text) as text`

テキストのリストを結合する。リスト内の `null` は無視される。

```m
Text.Combine({"Seattle", "WA"}, ", ")            // "Seattle, WA"
Text.Combine({"Seattle", null, "WA"}, ", ")      // "Seattle, WA"
```

### Text.Trim
`Text.Trim(text as nullable text, optional trim as any) as nullable text`

先頭と末尾の空白（または指定文字）を削除する。

```m
Text.Trim("   a b c d   ")           // "a b c d"
Text.Trim("0000056.4200", "0")       // "56.42"
```

### Text.TrimStart
`Text.TrimStart(text as nullable text, optional trim as any) as nullable text`

先頭の空白（または指定文字）を削除する。

```m
Text.TrimStart("   a b c d    ")          // "a b c d    "
Text.TrimStart("0000056.420", "0")        // "56.420"
```

### Text.TrimEnd
`Text.TrimEnd(text as nullable text, optional trim as any) as nullable text`

末尾の空白（または指定文字）を削除する。

```m
Text.TrimEnd("     a b c d    ")          // "     a b c d"
Text.TrimEnd("03.487700000", "0")         // "03.4877"
```

### Text.Replace
`Text.Replace(text as nullable text, old as text, new as text) as nullable text`

テキスト内の `old` をすべて `new` に置換する。大文字小文字を区別する。

```m
Text.Replace("the quick brown fox", "the", "a")  // "a quick brown fox"
```

### Text.From
`Text.From(value as any, optional culture as nullable text) as nullable text`

値をテキストに変換する。number, date, datetime, logical 等が対象。

```m
Text.From(3)                                       // "3"
Text.From(#datetime(2024, 6, 24, 14, 32, 22))     // "6/24/2024 2:32:22 PM"
```

### Text.Length
`Text.Length(text as nullable text) as nullable number`

テキストの文字数を返す。

```m
Text.Length("Hello World")  // 11
```

### Text.Start
`Text.Start(text as nullable text, count as number) as nullable text`

先頭から `count` 文字を返す。Excel の `LEFT` に相当。

```m
Text.Start("Hello, World", 5)  // "Hello"
```

### Text.End
`Text.End(text as nullable text, count as number) as nullable text`

末尾から `count` 文字を返す。Excel の `RIGHT` に相当。

```m
Text.End("Hello, World", 5)  // "World"
```

### Text.Middle
`Text.Middle(text as nullable text, start as number, optional count as nullable number) as nullable text`

インデックス `start`（**0始まり**）から `count` 文字を返す。省略時は末尾まで。Excel の `MID` に相当するが **0始まり**。count が実際の残り文字数を超えてもエラーにならない。

```m
Text.Middle("Hello World", 6, 5)     // "World"
Text.Middle("Hello World", 6, 20)    // "World"（超過分は無視）
Text.Middle("Hello World", 0, 2)     // "He"
```

### Text.Upper
`Text.Upper(text as nullable text, optional culture as nullable text) as nullable text`

全文字を大文字に変換する。

```m
Text.Upper("aBcD")  // "ABCD"
```

### Text.Lower
`Text.Lower(text as nullable text, optional culture as nullable text) as nullable text`

全文字を小文字に変換する。

```m
Text.Lower("AbCd")  // "abcd"
```

### Text.PositionOf
`Text.PositionOf(text as text, substring as text, optional occurrence as nullable number, optional comparer as nullable function) as any`

部分文字列の位置（0始まり）を返す。見つからない場合は `-1`。

```m
Text.PositionOf("Hello, World! Hello, World!", "World")                    // 7
Text.PositionOf("Hello, World! Hello, World!", "World", Occurrence.Last)   // 21
```

---

## たまに使う関数

### Text.BeforeDelimiter
`Text.BeforeDelimiter(text as nullable text, delimiter as text, optional index as any) as any`

区切り文字の前の部分を返す。`index` で何番目の区切りかを指定（0始まり）。

```m
Text.BeforeDelimiter("111-222-333", "-")       // "111"
Text.BeforeDelimiter("111-222-333", "-", 1)    // "111-222"
```

### Text.AfterDelimiter
`Text.AfterDelimiter(text as nullable text, delimiter as text, optional index as any) as any`

区切り文字の後の部分を返す。

```m
Text.AfterDelimiter("111-222-333", "-")        // "222-333"
Text.AfterDelimiter("111-222-333", "-", 1)     // "333"
```

### Text.BetweenDelimiters
`Text.BetweenDelimiters(text as nullable text, startDelimiter as text, endDelimiter as text, optional startIndex as any, optional endIndex as any) as any`

2つの区切り文字の間のテキストを返す。

```m
Text.BetweenDelimiters("111 (222) 333 (444)", "(", ")")  // "222"
```

### Text.Clean
`Text.Clean(text as nullable text) as nullable text`

制御文字（改行、タブ等）をすべて削除する。

```m
Text.Clean("ABC#(lf)D")  // "ABCD"
```

### Text.Proper
`Text.Proper(text as nullable text, optional culture as nullable text) as nullable text`

各単語の先頭を大文字、残りを小文字にする（タイトルケース）。

```m
Text.Proper("hello world")  // "Hello World"
```

### Text.Select
`Text.Select(text as nullable text, selectChars as any) as nullable text`

指定した文字だけを残し、それ以外を削除する。

```m
Text.Select("a,b;c", {"a".."z"})  // "abc"
```

### Text.Remove
`Text.Remove(text as nullable text, removeChars as any) as nullable text`

指定した文字をすべて削除する。

```m
Text.Remove("a,b;c", {",", ";"})  // "abc"
```

### Text.PadStart
`Text.PadStart(text as nullable text, count as number, optional character as nullable text) as nullable text`

先頭を指定文字で埋めて合計 `count` 文字にする。既定は空白。

```m
Text.PadStart("123", 6, "0")  // "000123"
```

### Text.PadEnd
`Text.PadEnd(text as nullable text, count as number, optional character as nullable text) as nullable text`

末尾を指定文字で埋めて合計 `count` 文字にする。既定は空白。

```m
Text.PadEnd("123", 6, "0")  // "123000"
```

### Text.Repeat
`Text.Repeat(text as nullable text, count as number) as nullable text`

テキストを `count` 回繰り返す。

```m
Text.Repeat("a", 5)  // "aaaaa"
```

### Text.At
`Text.At(text as nullable text, index as number) as nullable text`

指定位置（0始まり）の1文字を返す。

```m
Text.At("Hello, World", 4)  // "o"
```

### Text.Range
`Text.Range(text as nullable text, offset as number, optional count as nullable number) as nullable text`

オフセット位置から部分文字列を返す。`Text.Middle` と似ているが、文字数不足時にエラーになる。

```m
Text.Range("Hello World", 6, 5)  // "World"
```

### Text.ToList
`Text.ToList(text as text) as list`

テキストを1文字ずつ分解してリストにする。

```m
Text.ToList("Hello")  // {"H", "e", "l", "l", "o"}
```

### Text.Insert
`Text.Insert(text as nullable text, offset as number, newText as text) as nullable text`

指定位置（0始まり）に新しいテキストを挿入する。

```m
Text.Insert("ABD", 2, "C")  // "ABCD"
```

### Text.ReplaceRange
`Text.ReplaceRange(text as nullable text, offset as number, count as number, newText as text) as nullable text`

指定位置から `count` 文字を削除し `newText` を挿入する。

```m
Text.ReplaceRange("ABGF", 2, 1, "CDE")  // "ABCDEF"
```

### Text.RemoveRange
`Text.RemoveRange(text as nullable text, offset as number, optional count as nullable number) as nullable text`

指定位置から `count` 文字を削除する（既定は1文字）。

```m
Text.RemoveRange("ABEFC", 2, 2)  // "ABC"
```

### Text.FromBinary
`Text.FromBinary(binary as nullable binary, optional encoding as nullable number) as nullable text`

バイナリ値をテキストにデコードする。既定は UTF-8。

```m
Text.FromBinary(Text.ToBinary("Hello"))  // "Hello"
```

### Text.ToBinary
`Text.ToBinary(text as nullable text, optional encoding as nullable number, optional includeByteOrderMark as nullable logical) as nullable binary`

テキストをバイナリにエンコードする。既定は UTF-8。

```m
Text.ToBinary("Hello")  // バイナリデータ（UTF-8）
```

### Text.NewGuid
`Text.NewGuid() as text`

ランダムな GUID をテキストとして生成する。

```m
Text.NewGuid()  // "e7e15b2f-c7a4-4c8f-..." （毎回異なる）
```
