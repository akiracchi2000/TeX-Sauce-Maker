# TeX Sauce Maker

数式画像または入力コードからTeX Sauce形式のコードブロックや解説を生成するWebアプリケーションです。

## バージョン履歴

### v1.14.1
- 初期プリアンブルで、よく使うTikZライブラリ（calc, intersections, angles, quotes, patterns, decorations.*, shapes.* など）をまとめて読み込むように変更。
- v1.14.0の初期プリアンブルを編集せずに使っている場合は、自動で新しい内容に置き換え（編集済みのプリアンブルは変更しない）。

### v1.14.0
- 左パネルに「プリアンブル」欄を追加。複数のプリアンブルを名前付きで保存し、切り替えられるように変更（入力は自動保存）。
- 生成結果の下に「.tex出力」ボタンを追加。選択中のプリアンブルと生成結果のコードブロックを合わせ、`\begin{document}`〜`\end{document}` で囲んだ.texファイルを保存。ファイル名は「ファイル名 (ID)」欄の値を使用。
- 生成結果に `\documentclass` や `\begin{document}` が含まれていても、本文だけを取り出して二重にならないように処理。
- 設定に「.tex出力とVSCode」を追加。保存先フォルダを一度選べば毎回そこへ保存し、同名ファイルがあるときは上書きを確認。
- 保存先フォルダのパスを入力して「.tex出力後にVSCodeで開く」をオンにすると、保存したファイルをVSCodeで開く。
- 保存先フォルダにLaTeX Workshop用の `.vscode/settings.json`（upLaTeX / pLaTeX / LuaLaTeX から選択、latexmk使用）を作成するボタンを追加。既存の設定ファイルは上書きしない。

### v1.13.3
- ブラウザー拡張機能がbody直下に追加した要素により、画面右側が空白になってアプリが縮む問題を修正。

### v1.13.2
- Obsidian書き出しで字下げされたフェンスや閉じフェンスの欠落を補正し、解答の開始フェンスを必ず ` ```latex ` に統一。

### v1.13.1
- 選択できる生成モデルを `gemini-3.1-pro-preview`、`gemini-3.8-flash`、`gemini-3-flash-preview` の3つに整理。
- 保存済みの3.7 Flash設定を3.8 Flashへ移行し、選択肢から外れたモデルは既定の3.1 Pro Previewへ変更。

### v1.13.0
- 難易度を着想・手数・計算量・誘導の4観点（各0〜2点）の合計点で判定し、タグによる底上げを廃止。
- AI用プロンプトに誘導の採点基準と基準問題を追加。手数は本解答のLaTeX改行数から計算し、3行未満の場合はAIの値を使用。
- YAMLに `difficulty_score`、観点別の4キー、`difficulty_rubric: v0.2` を出力。
- 書き出し前に生成結果を正規化し、AIの前置き文・thought行、三連シングルクォートのフェンス、二重の開始フェンスを補正。

### v1.12.2
- Obsidian用Markdownで空のタグ配列を `プロパティ名: []` と同じ行に出力し、frontmatter全体が無効になる問題を修正。

### v1.12.1
- `math_tag_dictionary.json` の `aliases` を使い、既存Markdownの `terms` / `methods` / `primary_*` / `tags` をcanonical表記へ統一する再構築ツールを追加・改善。
- 分類別タグを `tags` へ同期し、正規化後の重複を除去。辞書にないタグは削除せず監査結果へ記録。
- 既存ノートで見つかった安全に同一視できる表記ゆれ8種類を辞書のaliasへ追加。

### v1.12.0
- Obsidian用Markdownに、問題の中心的な用語を示す `primary_terms` と中心的な解法を示す `primary_methods` を追加。
- `primary_terms` / `primary_methods` をタグ辞書の `aliases` で正規化し、`primary_candidates` に含まれる候補へ限定したうえで、対応する `terms` / `methods` の部分集合になるよう補正。

### v1.11.0
- Math_obsidianから生成した `math_tag_dictionary.json` を追加。
- Obsidian用Markdownの書き出し前に、`terms` と `methods` の別名を正規タグへ自動変換。
- 辞書に未登録のタグは削除せず保持し、書き出し時に件数を通知。

### v1.10.0
- 利用可能な生成AIモデルに `gemini-3.7-flash` を追加。

### v1.9.0
- 入力方法を「画像」と「コード」から選べるタブを追加。
- LaTeX、TeX Sauce、Markdownなどのコードを貼り付け、画像なしで解答を生成できるように変更。

### v1.8.10
- 生成結果のコード選択色を鮮やかな青へ変更し、黒背景での視認性を向上。

### v1.8.9
- 生成結果のコードをドラッグ選択した際の背景色を濃くし、選択範囲を判別しやすく改善。

### v1.8.8
- Obsidian用Markdownで、`### 解答` を2回目以降の ` ```latex ` コードブロックの直前へ必ず挿入するように変更。
- Service Workerのキャッシュを更新し、`app.js` のバージョンクエリと更新確認を追加。
- Webアプリが古いJavaScriptを保持し、表示バージョンが更新されない問題を修正。

### v1.8.0〜v1.8.7（復元記録）

この期間は版ごとの変更記録が残っていないため、現存するソースコードから確認できる追加・変更点をまとめて保管しています。各項目を個別の版番号へ割り当てることはしていません。

- 生成結果を直接編集できるCodeMirrorベースのLaTeXエディターを追加。
- PDFの1ページ目を画像として読み込む機能を追加。
- Clear Maker 2から画像とTikZコードを受け取る連携機能を追加。
- 受信したTikZコードを生成時の指示へ組み込む処理を追加。
- 画像のクリップボード貼り付けと複数画像の取り扱いに対応。
- 追加指示を与えて再生成する機能を追加。
- 既定の生成モデルを `gemini-3.1-pro-preview` に更新。
- Obsidian用Markdownに問題・解答のLaTeXコードブロックとPDF埋め込みを出力する処理を追加・改善。
- コードフェンスの一部が欠けた生成結果を補正し、問題と解答を分離する処理を追加。
- 難易度判定で解答内容、タグ、場合分け、計算量、論証の長さ、発想の必要性を参照するよう改善。

### v1.7.9
- Obsidianエクスポート時の `tags` から重複タグを除外し、プロパティUIで無効表示になりにくく変更。

### v1.7.8
- Obsidianエクスポート時のタグ系プロパティで引用符を付けず、貼り付け時のエラーを避けるように変更。
- タグ値内の余計な改行や空白を整形して出力。

### v1.7.7
- Obsidianエクスポート時のタグ系プロパティをクォートして、貼り付け時のYAMLエラーを起こしにくく変更。
- 空のタグ系プロパティは `[]` として出力するように変更。

### v1.7.6
- Obsidianエクスポート時の `difficulty` 判定で、生成済みの解答・解説内容も参照するように変更。

### v1.7.5
- Obsidianエクスポート時に `terms` / `methods` / `fields` を分類別プロパティとして出力。
- 従来通り `tags` には全タグをまとめて出力。

### v1.7.4
- Obsidianエクスポート時の `difficulty` 判定で、生成したタグも参照するように変更。
- タグ内容に応じて難易度を1〜5の範囲で補正する処理を追加。

### v1.7.3
- Obsidianエクスポート時に重複していたファイル名見出しを削除。
- Obsidianエクスポートのセクション構成を整理。

### v1.7.2
- Obsidianエクスポート時の `unit` プロパティを空欄（手動設定用）に変更。

### v1.7.1
- Obsidianエクスポート時のファイル名を任意に設定できる機能を追加。
- Obsidianプロパティ表示のためのMarkdownフォーマット修正。

### v1.7.0
- Obsidian用 .md エクスポート機能を追加。
- メタデータ解析に `gemini-3-flash-preview` を採用。
- Chrome/Edge での「名前を付けて保存」ダイアログに対応。

### v1.6.3
- 利用可能な生成AIモデルに `gemini-3-flash-preview` を追加。

## 既存Markdownタグの再構築

`tools/rebuild_primary_tags.js` は既定でドライランします。`--write` 使用時は `--backup` が必須で、変更前の全ファイルを復元可能なJSONとして先に保存します。

```powershell
node .\tools\rebuild_primary_tags.js --target "C:\path\to\vault" --dictionary .\math_tag_dictionary.json
node .\tools\rebuild_primary_tags.js --target "C:\path\to\vault" --dictionary .\math_tag_dictionary.json --write --backup .\tag-backup.json
```

## VSCodeでコンパイルする

1. PCにTeX Live（またはW32TeX等）とVSCode、拡張機能「LaTeX Workshop」を入れておきます。
2. アプリの設定で「.tex出力とVSCode」の保存先フォルダを選び、エクスプローラーのアドレス欄からコピーしたフォルダのパスを貼り付けます。
3. コンパイル方式を選び、「保存先にVSCodeのコンパイル設定を作成」を押します（初回のみ）。
4. 「.tex出力後にVSCodeで開く」をオンにして「.tex出力」を押すと、ファイルがVSCodeで開きます。初回はブラウザーが「Visual Studio Codeを開きますか？」と確認するので許可してください。
5. VSCodeで保存（Ctrl+S）するか、Ctrl+Alt+Bでコンパイルします。PDFはVSCodeのタブに表示されます。

VSCodeでは保存先フォルダを「フォルダーを開く」で開いておくと、`.vscode/settings.json` の設定が確実に使われます。
