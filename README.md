# powerquery-m skill for Claude Code

Power Query M言語をAIに正確に書かせるための Claude Code スキルです。

## 何ができるか

- M言語コード生成時のハルシネーション防止（存在しない関数名、引数順の間違い等）
- Excel関数からM言語への変換
- CSV/Excel読み込みクエリの生成
- MS公式リファレンスに基づくシグネチャ・使用例の参照

## インストール

```bash
# スキルディレクトリにクローン
git clone https://github.com/nishikun19361/powerquery-m-skill.git ~/.claude/skills/powerquery-m
```

## 使い方

Claude Code で M言語に関する依頼をすると自動的にスキルが発動します。

```
M言語でCSVを読み込んで、日付列でフィルタして、部門ごとに金額を集計するクエリを書いて
```

明示的に呼び出す場合:

```
/powerquery-m CSVを読み込んで売上集計するクエリを書いて
```

## 含まれるリファレンス

| ファイル | 内容 |
|---------|------|
| `references/_index.md` | 関数名の存在確認インデックス |
| `references/table.md` | テーブル関数（最重要） |
| `references/list.md` | リスト関数 |
| `references/text.md` | テキスト関数 |
| `references/date_time.md` | 日付・時刻・期間関数 |
| `references/number_record_value.md` | 数値・レコード・値・型関数 |
| `references/data_access.md` | データアクセス関数 |
| `references/grammar.md` | M言語の文法 |
| `references/powerquery-m.txt` | MS公式リファレンス全量（詳細調査用） |

## ライセンス

MIT
