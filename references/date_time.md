# 日付・時刻・期間関数リファレンス（Date.* / DateTime.* / Time.* / Duration.*）

> 詳細リファレンス。関数名の存在確認は [_index.md](./_index.md) を参照。

## よくある間違い

| NG（存在しない） | OK（正しい書き方） |
|---|---|
| `Date.Now` | `Date.From(DateTime.LocalNow())` |
| `Date.Today` | `Date.From(DateTime.LocalNow())` |
| `DateTime.Now` | `DateTime.LocalNow()` |

**注意:** `DateTime.LocalNow()` は呼び出しごとに値が変わる可能性がある。固定値が必要な場合は `DateTime.FixedLocalNow()` を使う。

---

## Date 関数

### Date.Year
`Date.Year(dateTime as any) as nullable number`
date / datetime / datetimezone 値の年コンポーネントを返す。
```m
Date.Year(#datetime(2011, 12, 31, 9, 15, 36))  // 結果: 2011
```

### Date.Month
`Date.Month(dateTime as any) as nullable number`
date / datetime / datetimezone 値の月コンポーネント（1-12）を返す。
```m
Date.Month(#datetime(2011, 12, 31, 9, 15, 36))  // 結果: 12
```

### Date.Day
`Date.Day(dateTime as any) as nullable number`
date / datetime / datetimezone 値の日コンポーネントを返す。
```m
Date.Day(#datetime(2011, 5, 14, 17, 0, 0))  // 結果: 14
```

### Date.From
`Date.From(value as any, optional culture as nullable text) as nullable date`
指定された値から date 値を返す。datetime, datetimezone, number, text から変換可能。
```m
// datetime から日付部分を取得
Date.From(#datetime(1899, 12, 30, 06, 45, 12))  // #date(1899, 12, 30)

// 数値（OLE オートメーション日付）から変換
Date.From(43910)  // #date(2020, 3, 20)
```

### Date.FromText
`Date.FromText(text as nullable text, optional options as any) as nullable date`
テキストから date 値を作成する。options レコードで Format と Culture を指定可能。
```m
Date.FromText("2010-12-31")  // #date(2010, 12, 31)

Date.FromText("30 Dez 2010", [Format="dd MMM yyyy", Culture="de-DE"])  // #date(2010, 12, 30)
```

### Date.ToText
`Date.ToText(date as nullable date, optional options as any, optional culture as nullable text) as nullable text`
date 値をテキスト表現に変換する。options レコードで Format と Culture を指定可能。
```m
Date.ToText(#date(2010, 12, 31))  // "12/31/2010"（カルチャ依存）

Date.ToText(#date(2010, 12, 31), [Format="dd MMM yyyy", Culture="de-DE"])  // "31 Dez 2010"
```

### Date.AddDays
`Date.AddDays(dateTime as any, numberOfDays as number) as any`
date / datetime / datetimezone 値に指定日数を加算する。
```m
Date.AddDays(#date(2011, 5, 14), 5)  // #date(2011, 5, 19)
```

### Date.AddMonths
`Date.AddMonths(dateTime as any, numberOfMonths as number) as any`
date / datetime / datetimezone 値に指定月数を加算する。
```m
Date.AddMonths(#date(2011, 5, 14), 5)  // #date(2011, 10, 14)

Date.AddMonths(#datetime(2011, 5, 14, 8, 15, 22), 18)  // #datetime(2012, 11, 14, 8, 15, 22)
```

### Date.AddYears
`Date.AddYears(dateTime as any, numberOfYears as number) as any`
date / datetime / datetimezone 値に指定年数を加算する。
```m
Date.AddYears(#date(2011, 5, 14), 4)  // #date(2015, 5, 14)
```

### Date.StartOfMonth
`Date.StartOfMonth(dateTime as any) as any`
指定日を含む月の最初の日を返す。
```m
Date.StartOfMonth(#datetime(2011, 10, 10, 8, 10, 32))  // #datetime(2011, 10, 1, 0, 0, 0)
```

### Date.EndOfMonth
`Date.EndOfMonth(dateTime as any) as any`
指定日を含む月の最終日を返す。
```m
Date.EndOfMonth(#date(2011, 5, 14))  // #date(2011, 5, 31)

Date.EndOfMonth(#datetimezone(2011, 5, 17, 5, 0, 0, -7, 0))
// #datetimezone(2011, 5, 31, 23, 59, 59.9999999, -7, 0)
```

### Date.StartOfYear
`Date.StartOfYear(dateTime as any) as any`
指定日を含む年の最初の日を返す。
```m
Date.StartOfYear(#datetime(2011, 10, 10, 8, 10, 32))  // #datetime(2011, 1, 1, 0, 0, 0)
```

### Date.EndOfYear
`Date.EndOfYear(dateTime as any) as any`
指定日を含む年の最終日を返す。タイムゾーン情報は保持される。
```m
Date.EndOfYear(#datetime(2011, 5, 14, 17, 0, 0))  // #datetime(2011, 12, 31, 23, 59, 59.9999999)
```

### Date.DayOfWeek
`Date.DayOfWeek(dateTime as any, optional firstDayOfWeek as nullable number) as nullable number`
指定した日付の曜日を 0-6 の数値で返す。第2引数で週の開始曜日を指定する。省略時はカルチャ依存の既定値。
使用可能な値: `Day.Sunday`, `Day.Monday`, `Day.Tuesday`, `Day.Wednesday`, `Day.Thursday`, `Day.Friday`, `Day.Saturday`
```m
// 日曜日始まり: 月曜日=1
Date.DayOfWeek(#date(2011, 02, 21), Day.Sunday)  // 1

// 月曜日始まり: 月曜日=0
Date.DayOfWeek(#date(2011, 02, 21), Day.Monday)  // 0
```

### Date.DaysInMonth
`Date.DaysInMonth(dateTime as any) as nullable number`
指定日を含む月の日数を返す。
```m
Date.DaysInMonth(#date(2011, 12, 01))  // 31
```

### Date.WeekOfYear
`Date.WeekOfYear(dateTime as any, optional firstDayOfWeek as nullable number) as nullable number`
日付が年の何週目かを 1-54 の数値で返す。
```m
Date.WeekOfYear(#date(2011, 03, 27), Day.Monday)  // 13
```

### Date.QuarterOfYear
`Date.QuarterOfYear(dateTime as any) as nullable number`
日付が年の何四半期かを 1-4 の数値で返す。
```m
Date.QuarterOfYear(#date(2011, 12, 31))  // 4
```

### Date.DayOfYear
`Date.DayOfYear(dateTime as any) as nullable number`
日付が年の何日目かを返す。
```m
Date.DayOfYear(#date(2011, 03, 01))  // 60
```

### Date.StartOfWeek
`Date.StartOfWeek(dateTime as any, optional firstDayOfWeek as nullable number) as any`
指定日を含む週の最初の日を返す。既定は日曜日始まり。
```m
Date.StartOfWeek(#datetime(2011, 10, 11, 8, 10, 32), Day.Monday)
// #datetime(2011, 10, 10, 0, 0, 0)
```

### Date.EndOfWeek
`Date.EndOfWeek(dateTime as any, optional firstDayOfWeek as nullable number) as any`
指定日を含む週の最終日を返す。既定は Day.Sunday。
```m
Date.EndOfWeek(#datetimezone(2011, 5, 17, 5, 0, 0, -7, 0), Day.Sunday)
// #datetimezone(2011, 5, 21, 23, 59, 59.9999999, -7, 0)
```

### Date.StartOfQuarter
`Date.StartOfQuarter(dateTime as any) as any`
指定日を含む四半期の最初の日を返す。
```m
Date.StartOfQuarter(#datetime(2011, 10, 10, 8, 0, 0))  // #datetime(2011, 10, 1, 0, 0, 0)
```

### Date.EndOfQuarter
`Date.EndOfQuarter(dateTime as any) as any`
指定日を含む四半期の最終日を返す。タイムゾーン情報は保持される。
```m
Date.EndOfQuarter(#datetime(2011, 10, 10, 8, 0, 0))  // #datetime(2011, 12, 31, 23, 59, 59.9999999)
```

### Date.AddWeeks
`Date.AddWeeks(dateTime as any, numberOfWeeks as number) as any`
date / datetime / datetimezone 値に指定週数を加算する。
```m
Date.AddWeeks(#date(2011, 5, 14), 2)  // #date(2011, 5, 28)
```

### Date.AddQuarters
`Date.AddQuarters(dateTime as any, numberOfQuarters as number) as any`
date / datetime / datetimezone 値に指定四半期数を加算する。
```m
Date.AddQuarters(#date(2011, 5, 14), 1)  // #date(2011, 8, 14)
```

### Date.IsInCurrentMonth
`Date.IsInCurrentMonth(dateTime as any) as nullable logical`
指定日がシステムの現在の月に含まれるかを返す。
```m
Date.IsInCurrentMonth(DateTime.FixedLocalNow())  // true
```

### Date.IsInCurrentYear
`Date.IsInCurrentYear(dateTime as any) as nullable logical`
指定日がシステムの現在の年に含まれるかを返す。
```m
Date.IsInCurrentYear(DateTime.FixedLocalNow())  // true
```

### Date.IsInPreviousMonth
`Date.IsInPreviousMonth(dateTime as any) as nullable logical`
指定日が前月に含まれるかを返す。現在の月内の値を渡すと false を返す。
```m
Date.IsInPreviousMonth(Date.AddMonths(DateTime.FixedLocalNow(), -1))  // true
```

---

## DateTime 関数

### DateTime.LocalNow
`DateTime.LocalNow() as datetime`
システムの現在の日付と時刻を返す。呼び出しごとに値が変わる可能性がある。
Power Query Desktop ではローカル時刻、Power Query Online では UTC 時刻が返される。
```m
DateTime.LocalNow()  // 現在のローカル日時

// よくあるパターン: 今日の日付を取得
Date.From(DateTime.LocalNow())
```

### DateTime.From
`DateTime.From(value as any, optional culture as nullable text) as nullable datetime`
指定された値から datetime 値を返す。date, time, datetimezone, number, text から変換可能。
```m
DateTime.From(#time(06, 45, 12))  // #datetime(1899, 12, 30, 06, 45, 12)

DateTime.From(#date(1975, 4, 4))  // #datetime(1975, 4, 4, 0, 0, 0)
```

### DateTime.FromText
`DateTime.FromText(text as nullable text, optional options as any) as nullable datetime`
テキストから datetime 値を作成する。options レコードで Format と Culture を指定可能。
```m
DateTime.FromText("2010-12-31T01:30:25")  // #datetime(2010, 12, 31, 1, 30, 25)

DateTime.FromText("30 Dez 2010 02:04:50.369730",
    [Format="dd MMM yyyy HH:mm:ss.ffffff", Culture="de-DE"])
// #datetime(2010, 12, 30, 2, 4, 50.36973)
```

### DateTime.Date
`DateTime.Date(dateTime as any) as nullable date`
datetime / datetimezone 値の日付コンポーネントを返す。
```m
DateTime.Date(#datetime(2010, 12, 31, 11, 56, 02))  // #date(2010, 12, 31)
```

### DateTime.Time
`DateTime.Time(dateTime as any) as nullable time`
datetime 値の時刻コンポーネントを返す。
```m
DateTime.Time(#datetime(2010, 12, 31, 11, 56, 02))  // #time(11, 56, 2)
```

### DateTime.ToText
`DateTime.ToText(dateTime as nullable datetime, optional options as any, optional culture as nullable text) as nullable text`
datetime 値をテキスト表現に変換する。
```m
DateTime.ToText(#datetime(2010, 12, 31, 01, 30, 25),
    [Format="yyyy-MM-dd'T'HH:mm:ss'Z'", Culture="en-US"])
// "2010-12-31T01:30:25Z"
```

### DateTime.ToRecord
`DateTime.ToRecord(dateTime as datetime) as record`
datetime 値を Year, Month, Day, Hour, Minute, Second フィールドを持つレコードに変換する。
```m
DateTime.ToRecord(#datetime(2011, 12, 31, 11, 56, 2))
// [Year = 2011, Month = 12, Day = 31, Hour = 11, Minute = 56, Second = 2]
```

---

## Time 関数

### Time.Hour
`Time.Hour(dateTime as any) as nullable number`
time / datetime / datetimezone 値の時間コンポーネント（0-23）を返す。
```m
Time.Hour(#datetime(2011, 12, 31, 9, 15, 36))  // 9
```

### Time.Minute
`Time.Minute(dateTime as any) as nullable number`
time / datetime / datetimezone 値の分コンポーネント（0-59）を返す。
```m
Time.Minute(#datetime(2011, 12, 31, 9, 15, 36))  // 15
```

### Time.Second
`Time.Second(dateTime as any) as nullable number`
time / datetime / datetimezone 値の秒コンポーネントを返す。小数部分も含む。
```m
Time.Second(#datetime(2011, 12, 31, 9, 15, 36.5))  // 36.5
```

### Time.From
`Time.From(value as any, optional culture as nullable text) as nullable time`
指定された値から time 値を返す。datetime, datetimezone, number, text から変換可能。
```m
Time.From(#datetime(1899, 12, 30, 06, 45, 12))  // #time(06, 45, 12)
```

### Time.FromText
`Time.FromText(text as nullable text, optional options as any) as nullable time`
テキストから time 値を作成する。options レコードで Format と Culture を指定可能。
```m
Time.FromText("10:12:31am")  // #time(10, 12, 31)
```

---

## Duration 関数

### Duration.From
`Duration.From(value as any) as nullable duration`
指定された値から duration 値を返す。number（日数）または text（"d.h:m:s" 形式）から変換可能。
```m
Duration.From(2.525)               // #duration(2, 12, 36, 0)
Duration.From("2.05:55:20.34567")  // #duration(2, 5, 55, 20.3456700)
```

### Duration.TotalDays
`Duration.TotalDays(duration as nullable duration) as nullable number`
期間の合計日数を小数で返す。
```m
Duration.TotalDays(#duration(5, 4, 3, 2))  // 5.168773...

// よくあるパターン: 2つの日付の差を日数で取得
Duration.TotalDays(#date(2024, 3, 31) - #date(2024, 3, 1))  // 30
```

### Duration.Days
`Duration.Days(duration as nullable duration) as nullable number`
期間の日数部分（整数）を返す。`Duration.TotalDays` と異なり、日の部分のみ取得する。
```m
Duration.Days(#date(2022, 3, 4) - #date(2022, 2, 25))  // 7
```

### Duration.Hours
`Duration.Hours(duration as nullable duration) as nullable number`
期間の時間部分（0-23）を返す。
```m
Duration.Hours(#duration(5, 4, 3, 2))  // 4
```

### Duration.Minutes
`Duration.Minutes(duration as nullable duration) as nullable number`
期間の分部分（0-59）を返す。
```m
Duration.Minutes(#duration(5, 4, 3, 2))  // 3
```

### Duration.TotalHours
`Duration.TotalHours(duration as nullable duration) as nullable number`
期間の合計時間数を小数で返す。
```m
Duration.TotalHours(#duration(5, 4, 3, 2))  // 124.050555...
```

### Duration.TotalMinutes
`Duration.TotalMinutes(duration as nullable duration) as nullable number`
期間の合計分数を小数で返す。
```m
Duration.TotalMinutes(#duration(5, 4, 3, 2))  // 7443.033333...
```

### Duration.FromText
`Duration.FromText(text as nullable text) as nullable duration`
テキスト形式 `(-)ddd.hh:mm:ss.ff` または `(-)hh:mm:ss.ff` から duration 値を返す。
```m
Duration.FromText("2.05:55:20")  // #duration(2, 5, 55, 20)
```

### Duration.ToText
`Duration.ToText(duration as nullable duration, optional format as nullable text) as nullable text`
duration 値を `"d.hh:mm:ss"` 形式のテキストに変換する。
```m
Duration.ToText(#duration(2, 5, 55, 20))  // "2.05:55:20"
```

### Duration.ToRecord
`Duration.ToRecord(duration as duration) as record`
duration 値を Days, Hours, Minutes, Seconds フィールドを持つレコードに変換する。
```m
Duration.ToRecord(#duration(2, 5, 55, 20))
// [Days = 2, Hours = 5, Minutes = 55, Seconds = 20]
```

---

## 日付リテラルの作り方

| 型 | 構文 | 例 |
|---|---|---|
| date | `#date(year, month, day)` | `#date(2024, 1, 15)` |
| datetime | `#datetime(year, month, day, hour, min, sec)` | `#datetime(2024, 1, 15, 9, 30, 0)` |
| time | `#time(hour, min, sec)` | `#time(14, 30, 0)` |
| duration | `#duration(days, hours, mins, secs)` | `#duration(1, 12, 0, 0)` |

---

## 実用パターン集

### 今日の日付を取得
```m
Date.From(DateTime.LocalNow())
```

### 当月の初日と末日
```m
let
    今日 = Date.From(DateTime.LocalNow()),
    月初 = Date.StartOfMonth(今日),
    月末 = Date.EndOfMonth(今日)
in
    [月初 = 月初, 月末 = 月末]
```

### 2つの日付の差（日数）
```m
Duration.TotalDays(終了日 - 開始日)
```

### 年齢計算
```m
let
    今日 = Date.From(DateTime.LocalNow()),
    生年月日 = #date(1990, 5, 15),
    年齢 = Date.Year(今日) - Date.Year(生年月日)
        - (if Date.Month(今日) < Date.Month(生年月日)
            or (Date.Month(今日) = Date.Month(生年月日) and Date.Day(今日) < Date.Day(生年月日))
           then 1 else 0)
in
    年齢
```

### 曜日でフィルタ（月曜日のみ）
```m
Table.SelectRows(テーブル, each Date.DayOfWeek([日付], Day.Monday) = 0)
```

### 日付をテキスト形式に変換（yyyy/MM/dd）
```m
Date.ToText([日付], [Format="yyyy/MM/dd"])
```
