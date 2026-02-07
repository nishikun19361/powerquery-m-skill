# データアクセス関数リファレンス

> 詳細リファレンス。関数名の存在確認は [_index.md](./_index.md) を参照。

---

## よくある間違い

| NG（存在しない） | OK（正しい関数名） |
|-----------------|-------------------|
| `Csv.Read` | `Csv.Document` |
| `Excel.Open` | `Excel.Workbook` |
| `File.Read` | `File.Contents` |

---

## ファイル読み込み

### File.Contents

`File.Contents(path as text, optional options as nullable record) as binary`

指定したパス `path` のファイルの内容をバイナリとして返す。CSV、Excel、JSON など他の関数と組み合わせて使う基本関数。

**例1: CSVファイルの読み込みと組み合わせ**
```m
Csv.Document(
    File.Contents("C:\data\売上.csv"),
    [Delimiter = ",", Encoding = 65001]
)
```

**例2: Excelファイルの読み込みと組み合わせ**
```m
Excel.Workbook(File.Contents("C:\data\マスタ.xlsx"), null, true)
```

---

## Excel

### Excel.Workbook

`Excel.Workbook(workbook as binary, optional useHeaders as any, optional delayTypes as nullable logical) as table`

Excelブックの内容をテーブルとして返す。シート、テーブル、名前付き範囲がすべて含まれる。

**引数の意味:**
| 引数 | 説明 | 推奨値 |
|------|------|--------|
| `workbook` | `File.Contents()` で取得したバイナリ | - |
| `useHeaders` | 最初の行をヘッダーにするか。null / true / false / レコード | `null`（後で `Table.PromoteHeaders` を使う方が安全） |
| `delayTypes` | 型推論を遅延させるか。null / true / false | `true`（パフォーマンス向上） |

> **注意**: `useHeaders` に `true` を指定するとカルチャ依存の動作になるため、`null` にして後から `Table.PromoteHeaders` を使うのが推奨。

`useHeaders` にレコードを指定する場合のフィールド:
- `UseHeaders` : 最初の行をヘッダーにするか（true/false/null）
- `DelayTypes` : 型指定を遅延させるか（true/false/null）
- `InferSheetDimensions` : ワークシートの領域を推論するか（Open XML形式のみ対応）

**例1: 特定シートのデータを取得**
```m
Excel.Workbook(File.Contents("C:\Book1.xlsx"), null, true){[Item = "Sheet1", Kind = "Sheet"]}[Data]
```

**例2: ヘッダー昇格付きで取得（推奨パターン）**
```m
let
    ソース = Excel.Workbook(File.Contents("C:\Book1.xlsx"), null, true),
    Sheet1 = ソース{[Item = "Sheet1", Kind = "Sheet"]}[Data],
    ヘッダー昇格 = Table.PromoteHeaders(Sheet1, [PromoteAllScalars = true])
in
    ヘッダー昇格
```

### Excel.CurrentWorkbook

`Excel.CurrentWorkbook() as table`

現在開いているExcelブックの内容を返す。テーブル、名前付き範囲、動的配列を返す。`Excel.Workbook` とは異なり、シートは返されない。

**例1: 特定のテーブルを取得**
```m
Excel.CurrentWorkbook(){[Name = "売上テーブル"]}[Content]
```

**例2: 名前付き範囲を取得**
```m
Excel.CurrentWorkbook(){[Name = "入力範囲"]}[Content]
```

---

## CSV

### Csv.Document

`Csv.Document(source as any, optional columns as any, optional delimiter as any, optional extraValues as nullable number, optional encoding as nullable number) as table`

CSV形式のテキストまたはバイナリをテーブルとして返す。最もよく使うデータ読み込み関数の一つ。

**引数の説明（位置引数方式）:**
| 引数 | 説明 | 既定値 |
|------|------|--------|
| `source` | CSVのテキストまたはバイナリ（`File.Contents()` の戻り値など） | - |
| `columns` | null / 列数 / 列名リスト / テーブル型 / オプションレコード | null |
| `delimiter` | 区切り文字。1文字 / 文字リスト / `""` (連続空白) | `","` |
| `extraValues` | 余分な列値の処理方法 | - |
| `encoding` | テキストエンコード | 65001 (UTF-8) |

**レコード方式のオプション（`columns` にレコードを指定する場合）:**
| フィールド | 説明 | 既定値 |
|-----------|------|--------|
| `Delimiter` | 区切り文字 | `","` |
| `Columns` | null / 列数 / 列名リスト / テーブル型 | null |
| `Encoding` | テキストエンコード | 65001 (UTF-8) |
| `CsvStyle` | 引用符の処理。`CsvStyle.QuoteAfterDelimiter`（既定）/ `CsvStyle.QuoteAlways` | `CsvStyle.QuoteAfterDelimiter` |
| `QuoteStyle` | 改行の処理。`QuoteStyle.Csv`（既定）/ `QuoteStyle.None` | `QuoteStyle.Csv` |

**よく使うEncoding値:**
| コード | エンコーディング |
|--------|----------------|
| `65001` | UTF-8 |
| `932` | Shift_JIS（日本語Windows標準） |
| `51932` | EUC-JP |

**例1: UTF-8のCSVを読み込み（レコード方式・推奨）**
```m
let
    ソース = Csv.Document(
        File.Contents("C:\data\売上.csv"),
        [Delimiter = ",", Columns = 5, Encoding = 65001, QuoteStyle = QuoteStyle.None]
    ),
    ヘッダー昇格 = Table.PromoteHeaders(ソース, [PromoteAllScalars = true])
in
    ヘッダー昇格
```

**例2: Shift_JISのCSVをタブ区切りで読み込み**
```m
let
    ソース = Csv.Document(
        File.Contents("C:\data\出力.tsv"),
        [Delimiter = "#(tab)", Encoding = 932]
    ),
    ヘッダー昇格 = Table.PromoteHeaders(ソース, [PromoteAllScalars = true])
in
    ヘッダー昇格
```

---

## フォルダ

### Folder.Files

`Folder.Files(path as text, optional options as nullable record) as table`

指定フォルダとすべてのサブフォルダ内の各ファイルの行を含むテーブルを返す。返されるテーブルには `Name`, `Content`, `Extension` などのファイルプロパティ列が含まれる。

**例1: フォルダ内の全ファイルを一覧**
```m
Folder.Files("C:\data\csv_folder")
```

**例2: フォルダ内のCSVを一括読み込み（実用パターン）**
```m
let
    ソース = Folder.Files("C:\data\csv_folder"),
    CSVのみ = Table.SelectRows(ソース, each Text.EndsWith([Name], ".csv")),
    読み込み = Table.AddColumn(CSVのみ, "データ", each
        Csv.Document([Content], [Delimiter = ",", Encoding = 65001])
    ),
    展開 = Table.ExpandTableColumn(読み込み, "データ", {"Column1", "Column2", "Column3"})
in
    展開
```

### Folder.Contents

`Folder.Contents(path as text, optional options as nullable record) as table`

指定フォルダ直下のフォルダとファイルの行を含むテーブルを返す。`Folder.Files` と異なり、サブフォルダの中身は再帰的に取得しない。

**例:**
```m
Folder.Contents("C:\data")
```

---

## JSON / XML

### Json.Document

`Json.Document(jsonText as any, optional encoding as nullable number) as any`

JSONドキュメントの内容をM言語の値（レコード、リスト、プリミティブ値）として返す。

- `jsonText` : JSONテキスト、または `File.Contents` / `Web.Contents` が返すバイナリ値
- `encoding` : エンコード。省略時はUTF-8

**例1: JSONテキストを直接パース**
```m
Json.Document("{""name"": ""太郎"", ""age"": 30}")
// 結果: [name = "太郎", age = 30]
```

**例2: JSONファイルを読み込み**
```m
Json.Document(File.Contents("C:\data\config.json"))
```

### Xml.Document

`Xml.Document(contents as any, optional encoding as nullable number) as table`

XMLドキュメントの内容を階層テーブルとして返す。

**例:**
```m
Xml.Document(File.Contents("C:\data\setting.xml"))
```

### Xml.Tables

`Xml.Tables(contents as any, optional options as nullable record, optional encoding as nullable number) as table`

XMLドキュメントの内容を、フラット化されたテーブルの入れ子コレクションとして返す。`Xml.Document` より扱いやすい形式で返る。

**例:**
```m
Xml.Tables(File.Contents("C:\data\invoices.xml"))
```

---

## Web / API

### Web.Contents

`Web.Contents(url as text, optional options as nullable record) as binary`

指定URLからダウンロードした内容をバイナリとして返す。REST API呼び出しに使う。

**主なオプション（`options` レコードのフィールド）:**
| フィールド | 説明 |
|-----------|------|
| `Query` | クエリパラメーターをレコードで指定（URLエンコード自動） |
| `Headers` | HTTPヘッダーをレコードで指定 |
| `Content` | 指定するとPOSTリクエストになる |
| `RelativePath` | ベースURLに追加するパス |
| `Timeout` | タイムアウト期間（既定: 100秒） |
| `IsRetry` | true でキャッシュを無視 |
| `ManualStatusHandling` | 手動処理するHTTPステータスコードのリスト |

**例:**
```m
let
    ソース = Web.Contents(
        "https://api.example.com",
        [
            RelativePath = "v1/data",
            Headers = [#"Content-Type" = "application/json"],
            Query = [page = "1", limit = "100"]
        ]
    ),
    結果 = Json.Document(ソース)
in
    結果
```

### Web.Page

`Web.Page(html as any) as table`

HTMLドキュメントの内容を構造化テーブルとして返す。Webページ内のテーブルを抽出する際に使う。

**例:**
```m
let
    ソース = Web.Page(Web.Contents("https://example.com/table-page")),
    テーブル1 = ソース{0}[Data]
in
    テーブル1
```

---

## データベース

### Sql.Database

`Sql.Database(server as text, database as text, optional options as nullable record) as table`

SQL Serverデータベースからテーブル、ビュー、ストアド関数のテーブルを返す。

**主なオプション:**
| フィールド | 説明 | 既定値 |
|-----------|------|--------|
| `Query` | ネイティブSQLクエリ | - |
| `CommandTimeout` | クエリタイムアウト | 10分 |
| `ConnectionTimeout` | 接続タイムアウト | ドライバー依存 |

**例:**
```m
Sql.Database("myserver.database.windows.net", "mydb", [Query = "SELECT * FROM dbo.Sales"])
```

### Sql.Databases

`Sql.Databases(server as text, optional options as nullable record) as table`

指定したSQL Server上のデータベース一覧をテーブルとして返す。SQLクエリの実行はサポートされず、クエリ実行には `Sql.Database` を使う。

**例:**
```m
Sql.Databases("myserver.database.windows.net")
```

---

## SharePoint

### SharePoint.Files

`SharePoint.Files(url as text, optional options as nullable record) as table`

指定したSharePointサイトとサブフォルダで検出された各ドキュメントの行を含むテーブルを返す。

**オプション:**
- `ApiVersion` : SharePoint APIバージョン（14 / 15 / "Auto"）。英語以外のサイトは15以上が必要。

**例:**
```m
SharePoint.Files("https://contoso.sharepoint.com/sites/mysite")
```

### SharePoint.Tables

`SharePoint.Tables(url as text, optional options as nullable record) as table`

指定したSharePointリストの各リスト項目の行を含むテーブルを返す。

**例:**
```m
SharePoint.Tables("https://contoso.sharepoint.com/sites/mysite", [ApiVersion = 15])
```

### SharePoint.Contents

`SharePoint.Contents(url as text, optional options as nullable record) as table`

指定したSharePointサイトの各フォルダとドキュメントの行を含むテーブルを返す。

**例:**
```m
SharePoint.Contents("https://contoso.sharepoint.com/sites/mysite")
```

---

## バイナリ / テキスト行

### Lines.FromBinary

`Lines.FromBinary(binary as binary, optional quoteStyle as any, optional includeLineSeparators as nullable logical, optional encoding as nullable number) as list`

バイナリ値を改行で分割したテキスト値のリストに変換する。

- `quoteStyle` : 改行の処理方法。既定は `QuoteStyle.None`
- `includeLineSeparators` : 改行文字をテキストに含めるか。既定は false
- `encoding` : テキストエンコード。既定は 65001（UTF-8）

**例:**
```m
Lines.FromBinary(File.Contents("C:\data\log.txt"), null, null, 65001)
```

### Lines.FromText

`Lines.FromText(text as text, optional quoteStyle as any, optional includeLineSeparators as nullable logical) as list`

テキスト値を改行で分割したテキスト値のリストに変換する。

**例:**
```m
Lines.FromText("行1#(cr)#(lf)行2#(cr)#(lf)行3")
// 結果: {"行1", "行2", "行3"}
```

### Lines.ToBinary

`Lines.ToBinary(lines as list, optional lineSeparator as nullable text, optional encoding as nullable number, optional includeByteOrderMark as nullable logical) as binary`

テキストのリストをバイナリ値に変換する。各行に `lineSeparator` を追加する。指定しない場合はCR+LFが使用される。

**例:**
```m
Lines.ToBinary({"行1", "行2", "行3"}, "#(cr)#(lf)", 65001)
```

### Lines.ToText

`Lines.ToText(lines as list, optional lineSeparator as nullable text) as text`

テキストのリストを1つのテキストに結合する。各行に `lineSeparator` を追加する。指定しない場合はCR+LFが使用される。

**例:**
```m
Lines.ToText({"行1", "行2", "行3"})
// 結果: "行1#(cr)#(lf)行2#(cr)#(lf)行3"
```

### Binary.FromText

`Binary.FromText(text as nullable text, optional encoding as nullable number) as nullable binary`

テキスト値をバイナリに変換する。`encoding` に `BinaryEncoding.Base64`（Base64）または `BinaryEncoding.Hex`（16進数）を指定可能。

**例:**
```m
Binary.FromText("AQID", BinaryEncoding.Base64)
```

### Binary.ToText

`Binary.ToText(binary as nullable binary, optional encoding as nullable number) as nullable text`

バイナリ値をテキストに変換する。`encoding` に `BinaryEncoding.Base64` または `BinaryEncoding.Hex` を指定可能。

**例:**
```m
Binary.ToText(File.Contents("C:\data\image.png"), BinaryEncoding.Base64)
```
