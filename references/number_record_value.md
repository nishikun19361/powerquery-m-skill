# 数値・レコード・値・型関数リファレンス

> 詳細リファレンス。関数名の存在確認は [_index.md](./_index.md) を参照。

---

## Number 関数

### Number.From
`Number.From(value as any, optional culture as nullable text) as nullable number`

任意の値を数値に変換する。テキスト、論理値（`true`=1, `false`=0）、日付/時刻に対応。

**例:**
```m
Number.From("4")                                // 4
Number.From("12.3%")                            // 0.123
Number.From(#datetime(2020, 3, 20, 6, 0, 0))    // 43910.25
```

### Number.FromText
`Number.FromText(text as nullable text, optional culture as nullable text) as nullable number`

テキスト値を数値に変換する。"15"、"3,423.10"、"5.0E-10" 等の一般的な数値テキスト形式に対応。

**例:**
```m
Number.FromText("4")          // 4
Number.FromText("5.0e-10")    // 5E-10
```

### Number.ToText
`Number.ToText(number as nullable number, optional format as nullable text, optional culture as nullable text) as nullable text`

数値をテキストに変換する。`format` で書式指定文字列を指定可能（"G", "N", "P", "e" 等）。

**例:**
```m
Number.ToText(4)                // "4"
Number.ToText(4, "e")           // "4.000000e+000"
Number.ToText(-0.1234, "P1")    // "-12.3 %"
```

### Number.Round
`Number.Round(number as nullable number, optional digits as nullable number, optional roundingMode as nullable number) as nullable number`

数値を指定した桁数に丸める。既定は銀行型丸め（`RoundingMode.ToEven`）。
第3引数 `roundingMode` で丸めモードを変更可能。

| RoundingMode | 動作 |
|---|---|
| `RoundingMode.ToEven` | 最も近い偶数に丸め（既定） |
| `RoundingMode.Up` | 切り上げ |
| `RoundingMode.Down` | 切り捨て |
| `RoundingMode.AwayFromZero` | 0から遠い方に丸め |
| `RoundingMode.TowardZero` | 0に近い方に丸め |

**例:**
```m
Number.Round(1.234)                              // 1
Number.Round(1.2345, 2)                          // 1.23
Number.Round(1.2345, 3, RoundingMode.Up)         // 1.235
Number.Round(1.2345, 3, RoundingMode.Down)       // 1.234
```

### Number.RoundDown
`Number.RoundDown(number as nullable number, optional digits as nullable number) as nullable number`

数値を切り捨てる（常に小さい方へ丸める）。Excel の `ROUNDDOWN` に相当。

**例:**
```m
Number.RoundDown(1.999)       // 1
Number.RoundDown(1.999, 2)    // 1.99
```

### Number.RoundUp
`Number.RoundUp(number as nullable number, optional digits as nullable number) as nullable number`

数値を切り上げる（常に大きい方へ丸める）。Excel の `ROUNDUP` に相当。

**例:**
```m
Number.RoundUp(1.234)       // 2
Number.RoundUp(1.234, 2)    // 1.24
```

### Number.Abs
`Number.Abs(number as nullable number) as nullable number`

数値の絶対値を返す。

**例:**
```m
Number.Abs(-3)    // 3
```

### Number.Mod
`Number.Mod(number as nullable number, divisor as nullable number, optional precision as nullable number) as nullable number`

整数除算の剰余（余り）を返す。Excel の `MOD` に相当。第3引数に `Precision.Decimal` で高精度計算が可能。

**例:**
```m
Number.Mod(5, 3)                             // 2
Number.Mod(10.5, 0.2, Precision.Decimal)     // 0.1
```

### Int64.From
`Int64.From(value as any, optional culture as nullable text, optional roundingMode as nullable number) as nullable number`

値を 64 ビット整数に変換する。小数部は丸めモードに従って丸められる（既定: `RoundingMode.ToEven`）。

**例:**
```m
Int64.From("4")                                       // 4
Int64.From("4.5", null, RoundingMode.AwayFromZero)    // 5
```

### Number.Power
`Number.Power(number as nullable number, power as nullable number) as nullable number`

累乗を計算する。Excel の `POWER` に相当。

**例:**
```m
Number.Power(5, 3)    // 125
```

### Number.Sqrt
`Number.Sqrt(number as nullable number) as nullable number`

平方根を返す。Excel の `SQRT` に相当。負の値は `Number.NaN` を返す。

**例:**
```m
Number.Sqrt(625)    // 25
```

### Number.Sign
`Number.Sign(number as nullable number) as nullable number`

数値の符号を返す（正=1, 負=-1, 零=0）。Excel の `SIGN` に相当。

**例:**
```m
Number.Sign(182)     // 1
Number.Sign(-182)    // -1
Number.Sign(0)       // 0
```

### Number.IsNaN
`Number.IsNaN(number as number) as logical`

値が NaN（非数値）かどうかを判定する。

**例:**
```m
Number.IsNaN(0/0)    // true
Number.IsNaN(1/0)    // false
```

### Number.IsEven
`Number.IsEven(number as number) as logical`

値が偶数かどうかを判定する。

**例:**
```m
Number.IsEven(82)    // true
```

### Number.IsOdd
`Number.IsOdd(number as number) as logical`

値が奇数かどうかを判定する。

**例:**
```m
Number.IsOdd(625)    // true
```

---

## Record 関数

### Record.Field
`Record.Field(record as record, field as text) as any`

レコード内の指定フィールドの値を返す。フィールドが見つからない場合はエラー。

**例:**
```m
Record.Field([CustomerID = 1, Name = "Bob", Phone = "123-4567"], "CustomerID")    // 1
```

### Record.FieldNames
`Record.FieldNames(record as record) as list`

レコード内のフィールド名をテキストのリストとして返す。

**例:**
```m
Record.FieldNames([OrderID = 1, CustomerID = 1, Item = "Fishing rod", Price = 100.0])
// {"OrderID", "CustomerID", "Item", "Price"}
```

### Record.FieldValues
`Record.FieldValues(record as record) as list`

レコード内のフィールド値をリストとして返す。

**例:**
```m
Record.FieldValues([CustomerID = 1, Name = "Bob", Phone = "123-4567"])
// {1, "Bob", "123-4567"}
```

### Record.Combine
`Record.Combine(records as list) as record`

リスト内の複数レコードを 1 つに結合する。同名フィールドは後のレコードが優先。

**例:**
```m
Record.Combine({[CustomerID = 1, Name = "Bob"], [Phone = "123-4567"]})
// [CustomerID = 1, Name = "Bob", Phone = "123-4567"]
```

### Record.FromTable
`Record.FromTable(table as table) as record`

`{[Name = name, Value = value]}` 形式のテーブルからレコードを作成する。`Record.ToTable` の逆操作。

**例:**
```m
Record.FromTable(Table.FromRecords({
    [Name = "CustomerID", Value = 1],
    [Name = "Name", Value = "Bob"]
}))
// [CustomerID = 1, Name = "Bob"]
```

### Record.ToTable
`Record.ToTable(record as record) as table`

レコードを `Name` 列と `Value` 列を持つテーブルに変換する。`Record.FromTable` の逆操作。

**例:**
```m
Record.ToTable([OrderID = 1, Item = "Fishing rod", Price = 100.0])
// Name列: "OrderID","Item","Price" / Value列: 1,"Fishing rod",100
```

### Record.HasFields
`Record.HasFields(record as record, fields as any) as logical`

レコードに指定フィールドが存在するかを判定する。リストで複数指定可能（全て存在する場合のみ true）。

**例:**
```m
Record.HasFields([CustomerID = 1, Name = "Bob"], "CustomerID")               // true
Record.HasFields([CustomerID = 1, Name = "Bob"], {"CustomerID", "Address"})  // false
```

### Record.AddField
`Record.AddField(record as record, fieldName as text, value as any, optional delayed as nullable logical) as record`

レコードにフィールドを追加する。

**例:**
```m
Record.AddField([CustomerID = 1, Name = "Bob"], "Phone", "123-4567")
// [CustomerID = 1, Name = "Bob", Phone = "123-4567"]
```

### Record.RemoveFields
`Record.RemoveFields(record as record, fields as any, optional missingField as nullable number) as record`

レコードから指定フィールドを削除する。リストで複数指定可能。

**例:**
```m
Record.RemoveFields([CustomerID = 1, Item = "Fishing rod", Price = 18.00], {"Price", "Item"})
// [CustomerID = 1]
```

### Record.RenameFields
`Record.RenameFields(record as record, renames as list, optional missingField as nullable number) as record`

レコードのフィールド名を変更する。複数変更は `{ {"旧名1", "新名1"}, {"旧名2", "新名2"} }` 形式。

**例:**
```m
Record.RenameFields(
    [OrderNum = 1, UnitPrice = 100.0],
    {{"UnitPrice", "Price"}, {"OrderNum", "OrderID"}}
)
// [OrderID = 1, Price = 100.0]
```

### Record.TransformFields
`Record.TransformFields(record as record, transformOperations as list, optional missingField as nullable number) as record`

レコードの指定フィールドに変換関数を適用する。
単一: `{"フィールド名", 関数}`、複数: `{ {"フィールド名1", 関数1}, {"フィールド名2", 関数2} }`。

**例:**
```m
Record.TransformFields(
    [OrderID = "1", Price = "100.0"],
    {{"OrderID", Number.FromText}, {"Price", Number.FromText}}
)
// [OrderID = 1, Price = 100]
```

### Record.FromList
`Record.FromList(list as list, fields as any) as record`

値のリストとフィールド名のリスト（またはレコード型）からレコードを作成する。

**例:**
```m
Record.FromList({1, "Bob", "123-4567"}, {"CustomerID", "Name", "Phone"})
// [CustomerID = 1, Name = "Bob", Phone = "123-4567"]
```

---

## Value 関数

### Value.Type
`Value.Type(value as any) as type`

指定した値の型を返す。

**例:**
```m
Value.Type(243.448)                         // type number
Value.Type(#datetime(2010, 12, 31))         // type date
Value.Type([a = 1, b = 2])                  // type record
```

### Value.Is
`Value.Is(value as any, type as type) as logical`

値が指定した型と互換性があるかを判定する。M言語の `is` 演算子と同等だが、`Number.Type` 等の識別子型参照も受け入れる。

**例:**
```m
Value.Is(123, Number.Type)    // true （= 123 is number）
```

### Value.As
`Value.As(value as any, type as type) as any`

値が指定した型と互換性がある場合にその値を返す（型キャスト）。互換性がない場合はエラー。

**例:**
```m
Value.As(123, Number.Type)       // 123
Value.As("abc", type number)     // エラー
```

### Value.ReplaceType
`Value.ReplaceType(value as any, type as type) as any`

値の型をより具体的な型に置き換える。テーブルやレコードにカスタム型を割り当てる際に使用。

**例:**
```m
Value.ReplaceType([Column1 = 123], type [Column1 = number])
```

---

## Type 関数

### Type.Is
`Type.Is(type1 as type, type2 as type) as logical`

`type1` の値が常に `type2` と互換性があるかを判定する。

**例:**
```m
Type.Is(type number, type any)    // true（numberはanyと互換性あり）
Type.Is(type any, type number)    // false（anyは常にnumberとは限らない）
```

### Type.IsNullable
`Type.IsNullable(type as type) as logical`

型が nullable（null 許容）かどうかを判定する。

**例:**
```m
Type.IsNullable(type number)              // false
Type.IsNullable(type nullable number)     // true
```

### Type.NonNullable
`Type.NonNullable(type as type) as type`

型から nullable を除去した非 null 許容型を返す。

**例:**
```m
Type.NonNullable(type nullable number)    // type number
```

### Type.TableRow
`Type.TableRow(table as type) as type`

テーブル型から行のレコード型を返す。

**例:**
```m
let
    tableRowType = Type.TableRow(Value.Type(#table({"Column1"}, {})))
in
    Type.RecordFields(tableRowType)
// [Column1 = [Type = type any, Optional = false]]
```

### Type.RecordFields
`Type.RecordFields(type as type) as record`

レコード型の各フィールドについて `[Type = type, Optional = logical]` 形式のレコードを返す。

**例:**
```m
Type.RecordFields(type [A = number, optional B = any])
// [A = [Type = type number, Optional = false], B = [Type = type any, Optional = true]]
```
