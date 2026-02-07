# Power Query M言語 関数リファレンス インデックス

> このファイルはAIが関数名の存在確認に使うためのインデックスです。
> 公式リファレンス: https://learn.microsoft.com/ja-jp/powerquery-m/

## 詳細リファレンス

シグネチャ・引数説明・使用例付きの詳細リファレンスは以下を参照:

| ファイル | 内容 |
|---------|------|
| [table.md](./table.md) | テーブル関数（Table.*）— 最重要 |
| [list.md](./list.md) | リスト関数（List.*） |
| [text.md](./text.md) | テキスト関数（Text.*） |
| [date_time.md](./date_time.md) | 日付・時刻・期間関数（Date.* / DateTime.* / Time.* / Duration.*） |
| [number_record_value.md](./number_record_value.md) | 数値・レコード・値・型関数 |
| [data_access.md](./data_access.md) | データアクセス関数（Csv, Excel, Folder, JSON等） |
| [grammar.md](./grammar.md) | M言語の文法リファレンス |
| [powerquery-m.txt](./powerquery-m.txt) | MS公式リファレンス全量（41,000行超・詳細調査用） |

## 凡例
- ✅ = 正式な関数名
- ❌ = 存在しない（AIがよく生成してしまう架空の関数名）

---

## テーブル関数（Table.*）

### 行操作
- ✅ Table.SelectRows — 条件に合う行を選択（= フィルタ）
- ❌ Table.Filter — 存在しない。Table.SelectRows を使う
- ✅ Table.FirstN — 先頭N行を取得
- ✅ Table.LastN — 末尾N行を取得
- ✅ Table.Skip — 先頭N行をスキップ
- ✅ Table.RemoveLastN — 末尾N行を削除
- ✅ Table.Range — 指定範囲の行を取得
- ✅ Table.Distinct — 重複行を除去
- ✅ Table.AlternateRows — 交互の行を選択
- ✅ Table.Repeat — 行を繰り返す
- ✅ Table.InsertRows — 行を挿入
- ✅ Table.RemoveRows — 指定位置の行を削除
- ✅ Table.ReplaceRows — 行を置換
- ✅ Table.ReverseRows — 行の順序を反転
- ✅ Table.SingleRow — 単一行を取得

### 列操作
- ✅ Table.SelectColumns — 指定列を選択
- ✅ Table.RemoveColumns — 指定列を削除
- ✅ Table.RenameColumns — 列名を変更
- ✅ Table.ReorderColumns — 列の順序を変更
- ✅ Table.AddColumn — 計算列を追加
- ✅ Table.DuplicateColumn — 列を複製
- ✅ Table.TransformColumns — 列を変換
- ✅ Table.TransformColumnTypes — 列の型を変換
- ✅ Table.ReplaceValue — 値を置換
- ✅ Table.ExpandTableColumn — ネストされたテーブル列を展開
- ✅ Table.ExpandRecordColumn — ネストされたレコード列を展開
- ✅ Table.ExpandListColumn — ネストされたリスト列を展開
- ✅ Table.UnpivotColumns — ピボット解除（列→行）
- ✅ Table.UnpivotOtherColumns — 指定列以外をピボット解除
- ✅ Table.Pivot — ピボット（行→列）
- ✅ Table.Unpivot — ピボット解除
- ✅ Table.SplitColumn — 列を分割
- ✅ Table.CombineColumns — 列を結合
- ✅ Table.PrefixColumns — 列名にプレフィックスを追加
- ✅ Table.Column — 単一列をリストとして取得
- ✅ Table.ColumnNames — 列名のリストを取得
- ✅ Table.ColumnsOfType — 指定型の列名リスト
- ✅ Table.HasColumns — 列の存在確認
- ❌ Table.AddColumns — 存在しない。Table.AddColumn（単数形）を使う

### ヘッダー操作
- ✅ Table.PromoteHeaders — 1行目をヘッダーに昇格
- ✅ Table.DemoteHeaders — ヘッダーを1行目に降格

### 結合操作
- ✅ Table.NestedJoin — テーブルをネスト結合（VLOOKUP相当）
- ✅ Table.Join — テーブルを結合（フラット）
- ✅ Table.Combine — テーブルを縦に結合（UNION相当）
- ❌ Table.Merge — 存在しない。Table.NestedJoin を使う
- ❌ Table.Union — 存在しない。Table.Combine を使う
- ❌ Table.Append — 存在しない。Table.Combine を使う

### 集計
- ✅ Table.Group — グループ集計（SUMIF相当）
- ❌ Table.GroupBy — 存在しない。Table.Group を使う
- ✅ Table.RowCount — 行数を取得
- ✅ Table.Max — 最大行を取得
- ✅ Table.Min — 最小行を取得
- ✅ Table.MaxN — 上位N行を取得
- ✅ Table.MinN — 下位N行を取得

### ソート
- ✅ Table.Sort — テーブルをソート
- ❌ Table.OrderBy — 存在しない。Table.Sort を使う

### テーブル情報
- ✅ Table.Schema — テーブルのスキーマ情報
- ✅ Table.Profile — テーブルのプロファイル情報
- ✅ Table.IsEmpty — テーブルが空かどうか

### テーブル生成
- ✅ Table.FromRecords — レコードのリストからテーブル作成
- ✅ Table.FromRows — 行のリストからテーブル作成
- ✅ Table.FromColumns — 列のリストからテーブル作成
- ✅ Table.FromList — リストからテーブル作成
- ✅ Table.FromValue — 値からテーブル作成
- ✅ Table.ToRecords — テーブルをレコードのリストに変換
- ✅ Table.ToRows — テーブルを行のリストに変換
- ✅ Table.ToColumns — テーブルを列のリストに変換
- ✅ Table.ToList — テーブルをリストに変換

### その他
- ✅ Table.Buffer — テーブルをメモリにバッファリング
- ✅ Table.FuzzyNestedJoin — あいまい結合
- ✅ Table.FuzzyJoin — あいまい結合（フラット）
- ✅ Table.AddIndexColumn — インデックス列を追加
- ✅ Table.AddKey — キー列を追加
- ✅ Table.Keys — テーブルのキー情報
- ✅ Table.FillDown — null値を上の値で埋める
- ✅ Table.FillUp — null値を下の値で埋める
- ✅ Table.FindText — テキスト検索
- ✅ Table.Contains — 行の存在確認
- ✅ Table.ContainsAll — 全行の存在確認
- ✅ Table.ContainsAny — いずれかの行の存在確認
- ✅ Table.PositionOf — 行の位置を取得
- ✅ Table.PositionOfAny — いずれかの行の位置を取得
- ✅ Table.RemoveMatchingRows — 一致行を削除
- ✅ Table.Partition — テーブルを分割
- ✅ Table.View — カスタムビューを作成
- ✅ Table.ViewFunction — ビュー関数
- ✅ Table.StopFolding — クエリフォールディングを停止

---

## List関数

- ✅ List.Sum — 合計
- ✅ List.Average — 平均
- ✅ List.Min — 最小値
- ✅ List.Max — 最大値
- ✅ List.Count — 件数
- ✅ List.NonNullCount — null以外の件数
- ✅ List.Median — 中央値
- ✅ List.Mode — 最頻値
- ✅ List.StandardDeviation — 標準偏差
- ✅ List.Distinct — 重複除去
- ✅ List.Sort — ソート
- ✅ List.Reverse — 逆順
- ✅ List.First — 最初の要素
- ✅ List.Last — 最後の要素
- ✅ List.FirstN — 先頭N個
- ✅ List.LastN — 末尾N個
- ✅ List.Skip — 先頭N個をスキップ
- ✅ List.Range — 範囲取得
- ✅ List.Select — 条件フィルタ
- ✅ List.RemoveNulls — null除去
- ✅ List.RemoveItems — 指定要素を除去
- ✅ List.RemoveMatchingItems — 一致要素を除去
- ✅ List.ReplaceValue — 値を置換
- ✅ List.Transform — 各要素を変換
- ✅ List.TransformMany — 各要素を複数に変換
- ✅ List.Accumulate — 畳み込み（reduce相当）
- ✅ List.Generate — シーケンス生成
- ✅ List.Repeat — 繰り返し
- ✅ List.Combine — リスト結合
- ✅ List.Union — 和集合
- ✅ List.Intersect — 積集合
- ✅ List.Difference — 差集合
- ✅ List.Contains — 要素の存在確認
- ✅ List.ContainsAll — 全要素の存在確認
- ✅ List.ContainsAny — いずれかの要素の存在確認
- ✅ List.PositionOf — 要素の位置
- ✅ List.PositionOfAny — いずれかの要素の位置
- ✅ List.InsertRange — 範囲挿入
- ✅ List.RemoveRange — 範囲削除
- ✅ List.ReplaceRange — 範囲置換
- ✅ List.Numbers — 数値リスト生成
- ✅ List.Dates — 日付リスト生成
- ✅ List.DateTimes — 日時リスト生成
- ✅ List.DateTimeZones — タイムゾーン付き日時リスト
- ✅ List.Durations — 期間リスト
- ✅ List.IsEmpty — 空かどうか
- ✅ List.Zip — 複数リストを組み合わせ
- ✅ List.Buffer — メモリバッファ
- ✅ List.Random — ランダムリスト
- ❌ List.Filter — 存在しない。List.Select を使う

---

## テキスト関数（Text.*）

- ✅ Text.Length — 文字数
- ✅ Text.Start — 先頭N文字
- ✅ Text.End — 末尾N文字
- ✅ Text.Middle — 中間の文字列
- ✅ Text.Range — 範囲取得
- ✅ Text.At — 指定位置の文字
- ✅ Text.Contains — 含むか判定
- ✅ Text.StartsWith — 先頭一致
- ✅ Text.EndsWith — 末尾一致
- ✅ Text.PositionOf — 検索
- ✅ Text.PositionOfAny — いずれかの文字の位置
- ✅ Text.Replace — 置換
- ✅ Text.Remove — 指定文字を除去
- ✅ Text.RemoveRange — 範囲除去
- ✅ Text.Insert — 挿入
- ✅ Text.ReplaceRange — 範囲置換
- ✅ Text.Trim — 前後の空白除去
- ✅ Text.TrimStart — 先頭の空白除去
- ✅ Text.TrimEnd — 末尾の空白除去
- ✅ Text.Clean — 制御文字を除去
- ✅ Text.Proper — 先頭大文字化
- ✅ Text.Upper — 大文字化
- ✅ Text.Lower — 小文字化
- ✅ Text.PadStart — 先頭パディング
- ✅ Text.PadEnd — 末尾パディング
- ✅ Text.Repeat — 繰り返し
- ✅ Text.Split — 分割
- ✅ Text.Combine — 結合
- ✅ Text.BeforeDelimiter — 区切り文字の前
- ✅ Text.AfterDelimiter — 区切り文字の後
- ✅ Text.BetweenDelimiters — 2つの区切り文字の間
- ✅ Text.From — 値をテキストに変換
- ✅ Text.ToList — 文字のリストに変換
- ✅ Text.FromBinary — バイナリからテキスト
- ✅ Text.ToBinary — テキストからバイナリ
- ✅ Text.NewGuid — GUID生成
- ✅ Text.Select — 指定文字のみ抽出
- ❌ Text.Left — 存在しない。Text.Start を使う
- ❌ Text.Right — 存在しない。Text.End を使う
- ❌ Text.Substring — 存在しない。Text.Middle を使う
- ❌ Text.IndexOf — 存在しない。Text.PositionOf を使う
- ❌ Text.Format — 存在しない。Text.Combine + Text.From で代替

---

## 日付・時刻関数

### Date.*
- ✅ Date.Year — 年
- ✅ Date.Month — 月
- ✅ Date.Day — 日
- ✅ Date.DayOfWeek — 曜日番号
- ✅ Date.DayOfYear — 年内の日番号
- ✅ Date.DaysInMonth — 月の日数
- ✅ Date.WeekOfYear — 年内の週番号
- ✅ Date.WeekOfMonth — 月内の週番号
- ✅ Date.QuarterOfYear — 四半期
- ✅ Date.StartOfDay — 日の開始
- ✅ Date.StartOfWeek — 週の開始
- ✅ Date.StartOfMonth — 月の開始
- ✅ Date.StartOfQuarter — 四半期の開始
- ✅ Date.StartOfYear — 年の開始
- ✅ Date.EndOfDay — 日の終了
- ✅ Date.EndOfWeek — 週の終了
- ✅ Date.EndOfMonth — 月の終了
- ✅ Date.EndOfQuarter — 四半期の終了
- ✅ Date.EndOfYear — 年の終了
- ✅ Date.AddDays — 日を加算
- ✅ Date.AddWeeks — 週を加算
- ✅ Date.AddMonths — 月を加算
- ✅ Date.AddQuarters — 四半期を加算
- ✅ Date.AddYears — 年を加算
- ✅ Date.From — 値をdateに変換
- ✅ Date.FromText — テキストからdateに変換
- ✅ Date.ToText — dateをテキストに変換
- ✅ Date.ToRecord — dateをレコードに変換
- ✅ Date.IsInCurrentDay — 今日か
- ✅ Date.IsInCurrentWeek — 今週か
- ✅ Date.IsInCurrentMonth — 今月か
- ✅ Date.IsInCurrentQuarter — 今四半期か
- ✅ Date.IsInCurrentYear — 今年か
- ✅ Date.IsInPreviousDay — 昨日か
- ✅ Date.IsInPreviousWeek — 先週か
- ✅ Date.IsInPreviousMonth — 先月か
- ✅ Date.IsInNextDay — 明日か
- ✅ Date.IsInNextWeek — 来週か
- ✅ Date.IsInNextMonth — 来月か
- ❌ Date.Now — 存在しない。DateTime.LocalNow() を使い Date.From() で変換
- ❌ Date.Today — 存在しない。Date.From(DateTime.LocalNow()) を使う

### DateTime.*
- ✅ DateTime.LocalNow — 現在の日時
- ✅ DateTime.From — 値をdatetimeに変換
- ✅ DateTime.FromText — テキストからdatetimeに変換
- ✅ DateTime.ToText — datetimeをテキストに変換
- ✅ DateTime.ToRecord — datetimeをレコードに変換
- ✅ DateTime.Date — datetimeからdate部分を取得
- ✅ DateTime.Time — datetimeからtime部分を取得
- ✅ DateTime.IsInCurrentHour — 現在の時間か
- ✅ DateTime.FixedLocalNow — 固定ローカル日時
- ❌ DateTime.Now — 存在しない。DateTime.LocalNow を使う

### Time.*
- ✅ Time.Hour — 時
- ✅ Time.Minute — 分
- ✅ Time.Second — 秒
- ✅ Time.From — 値をtimeに変換
- ✅ Time.FromText — テキストからtimeに変換
- ✅ Time.ToText — timeをテキストに変換
- ✅ Time.ToRecord — timeをレコードに変換

### Duration.*
- ✅ Duration.Days — 日数
- ✅ Duration.Hours — 時間数
- ✅ Duration.Minutes — 分数
- ✅ Duration.Seconds — 秒数
- ✅ Duration.TotalDays — 合計日数
- ✅ Duration.TotalHours — 合計時間数
- ✅ Duration.TotalMinutes — 合計分数
- ✅ Duration.TotalSeconds — 合計秒数
- ✅ Duration.From — 値をdurationに変換
- ✅ Duration.FromText — テキストからdurationに変換
- ✅ Duration.ToText — durationをテキストに変換
- ✅ Duration.ToRecord — durationをレコードに変換

---

## データアクセス関数

### ファイル系
- ✅ Csv.Document — CSVテキストからテーブル
- ✅ File.Contents — ファイルをバイナリとして読み込み
- ✅ Excel.Workbook — Excelファイルからテーブル
- ✅ Excel.CurrentWorkbook — 現在のExcelブックのテーブル
- ✅ Folder.Files — フォルダ内のファイル一覧
- ✅ Folder.Contents — フォルダ内容（サブフォルダ含む）
- ✅ Json.Document — JSONからテーブル/レコード
- ✅ Xml.Document — XMLからテーブル
- ✅ Xml.Tables — XMLからテーブル（簡易版）
- ✅ Lines.FromBinary — バイナリからテキスト行のリスト
- ✅ Lines.FromText — テキストから行のリスト
- ✅ Lines.ToBinary — テキスト行をバイナリに
- ✅ Lines.ToText — テキスト行を結合
- ✅ Binary.FromText — テキストからバイナリ
- ✅ Binary.ToText — バイナリからテキスト
- ❌ Csv.Read — 存在しない。Csv.Document を使う
- ❌ Excel.Open — 存在しない。Excel.Workbook を使う
- ❌ File.Read — 存在しない。File.Contents を使う

### データベース系
- ✅ Sql.Database — SQL Serverデータベース
- ✅ Sql.Databases — SQL Serverデータベース一覧
- ✅ Odbc.DataSource — ODBCデータソース
- ✅ Odbc.Query — ODBCクエリ
- ✅ OleDb.DataSource — OLE DBデータソース
- ✅ OleDb.Query — OLE DBクエリ
- ✅ Access.Database — Accessデータベース
- ✅ Oracle.Database — Oracleデータベース

### Web/API系
- ✅ Web.Contents — WebリクエストでバイナリMIME取得
- ✅ Web.BrowserContents — ブラウザレンダリング結果
- ✅ Web.Page — Webページを表示テーブルに変換

### SharePoint系
- ✅ SharePoint.Files — SharePointファイル一覧
- ✅ SharePoint.Contents — SharePointフォルダ内容
- ✅ SharePoint.Tables — SharePointリスト

---

## 型変換（Type）

### よく使う型指定
- `type text` — テキスト型
- `type number` — 数値型（小数）
- `Int64.Type` — 整数型（64ビット）
- `type date` — 日付型
- `type datetime` — 日時型
- `type datetimezone` — タイムゾーン付き日時型
- `type time` — 時刻型
- `type duration` — 期間型
- `type logical` — 論理型（true/false）
- `type binary` — バイナリ型
- `type any` — 任意の型
- `type null` — null型
- `Currency.Type` — 通貨型
- `Percentage.Type` — パーセント型

### 型変換関数
- ✅ Number.From — 値を数値に変換
- ✅ Number.FromText — テキストから数値に変換
- ✅ Number.ToText — 数値をテキストに変換
- ✅ Int64.From — 値を整数に変換
- ✅ Logical.From — 値を論理値に変換
- ✅ Logical.FromText — テキストから論理値に変換
- ✅ Logical.ToText — 論理値をテキストに変換

---

## その他のよく使う関数

### Record関数
- ✅ Record.Field — フィールド値を取得
- ✅ Record.FieldNames — フィールド名のリスト
- ✅ Record.FieldValues — フィールド値のリスト
- ✅ Record.HasFields — フィールドの存在確認
- ✅ Record.AddField — フィールドを追加
- ✅ Record.RemoveFields — フィールドを削除
- ✅ Record.RenameFields — フィールド名を変更
- ✅ Record.TransformFields — フィールドを変換
- ✅ Record.Combine — レコードを結合
- ✅ Record.FromTable — テーブルからレコードを作成
- ✅ Record.ToTable — レコードをテーブルに変換
- ✅ Record.FromList — リストからレコードを作成

### Number関数
- ✅ Number.Round — 四捨五入
- ✅ Number.RoundDown — 切り捨て
- ✅ Number.RoundUp — 切り上げ
- ✅ Number.Abs — 絶対値
- ✅ Number.Sign — 符号
- ✅ Number.Mod — 剰余
- ✅ Number.Power — べき乗
- ✅ Number.Sqrt — 平方根
- ✅ Number.IsNaN — NaNかどうか
- ✅ Number.IsEven — 偶数かどうか
- ✅ Number.IsOdd — 奇数かどうか

### Replacer（Table.ReplaceValueの第4引数で使用）
- ✅ Replacer.ReplaceValue — 値全体を置換
- ✅ Replacer.ReplaceText — テキストの部分一致で置換

### Comparer（ソート・比較で使用）
- ✅ Comparer.Ordinal — バイナリ比較（大文字小文字区別）
- ✅ Comparer.OrdinalIgnoreCase — 大文字小文字無視
- ✅ Comparer.FromCulture — カルチャ指定の比較

### Order（ソートで使用）
- ✅ Order.Ascending — 昇順
- ✅ Order.Descending — 降順

### JoinKind（結合種類）
- ✅ JoinKind.LeftOuter — 左外部結合
- ✅ JoinKind.RightOuter — 右外部結合
- ✅ JoinKind.Inner — 内部結合
- ✅ JoinKind.FullOuter — 完全外部結合
- ✅ JoinKind.LeftAnti — 左反結合
- ✅ JoinKind.RightAnti — 右反結合
- ❌ JoinKind.Left — 存在しない
- ❌ JoinKind.Right — 存在しない
- ❌ JoinKind.Outer — 存在しない
- ❌ JoinKind.Cross — 存在しない

### QuoteStyle（CSV読み込みで使用）
- ✅ QuoteStyle.None — 引用符なし
- ✅ QuoteStyle.Csv — CSV標準の引用符処理

### MissingField（欠損フィールドの扱い）
- ✅ MissingField.Error — エラーを発生
- ✅ MissingField.Ignore — 無視
- ✅ MissingField.UseNull — nullを使用

### ExtraValues（余分な値の扱い）
- ✅ ExtraValues.Error — エラーを発生
- ✅ ExtraValues.Ignore — 無視
- ✅ ExtraValues.List — リストとして保持
