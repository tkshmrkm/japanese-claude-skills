# japanese-claude-skills

日本語の文書を作るための Claude Code のスキル集です。

| スキル | 使う場面 |
|---|---|
| `japanese-writing` | 日本語の文章を書く・直すときの文体と表記のルール。AIらしい言い回しを避け、仕事の資料として箇条書きでシンプルに書く |
| `report` | 長めの日本語レポートを1ファイルのHTMLで作る。冒頭の結論、番号付きの目次、行長と行間、前提・留保・未確認の書き分け、出典、表示の確認。雛形 `templates/report-base.html` と参照資料 `references/` を含む |
| `manual-writing` | 操作マニュアル・導入ガイド・作業手順書の構成と見せ方。手本のHTMLを含む |

`report` と `manual-writing` は、文体について `japanese-writing` と一緒に使う前提です。

## 入れ方

使いたいスキルのフォルダを、次のどちらかにコピーします。

- そのリポジトリだけで使う: `<リポジトリ>/.claude/skills/`
- 自分のすべてのプロジェクトで使う: `~/.claude/skills/`

```
git clone https://github.com/tkshmrkm/japanese-claude-skills.git
cp -r japanese-claude-skills/skills/japanese-writing ~/.claude/skills/
```

スキルはセッションの始めに読み込まれます。コピーしたあとに新しく始めたセッションから使えます。

## 注意

- 作者の作業環境に合わせたルールが一部に残っています(日付・金額の書き方など)。自分の環境に合わせて直してください。
- `japanese-writing` の第7節(日付・金額・時刻の表記)は、作者の環境での決まりです。

## ライセンス

スキルごとに違います。元にした資料があるスキルは、そのライセンスに合わせています。全文は各スキルのフォルダの `LICENSE.txt` にあり、フォルダだけをコピーしても付いていきます。

| スキル | ライセンス | 理由 |
|---|---|---|
| `japanese-writing` | Unlicense | 元にした k16shikano 氏の japanese-tech-writing が Unlicense |
| `report` | Apache-2.0 | 元にした dogum/html-artifacts が Apache-2.0。元にした資料は `NOTICE.txt` |
| `manual-writing` | MIT | 元にした資料はない |

README など、スキルの外のファイルは MIT License(`LICENSE`)です。元にした資料の一覧は `THIRD_PARTY_NOTICES.md` にもまとめています。
