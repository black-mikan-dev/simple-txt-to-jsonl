# Text to JSONL Converter / テキスト → JSONL 変換ツール

`.txt` / `.md` の会話ログを、学習データ用の JSONL 形式（`user` 始まり）に変換・ダウンロードできるシングルファイルのブラウザツールです。すべての処理はブラウザ内で完結し、サーバーへのデータ送信はありません。

A single-file, client-side web tool that converts `.txt` / `.md` chat logs into training-ready JSONL (starting with `user`). Everything runs locally in your browser with zero server uploads.

---

## 日本語（使い方）

### 主な機能
- `.txt` / `.md` ファイルのドラッグ＆ドロップ、またはテキストの直接貼り付け
- `user` / `assistant` 判定ラベルの自由編集（大文字・小文字区別なし、`**user:**` のような Markdown 形式にも対応）
- ラベルがない場合は「空行区切り」または「1行ごと」で `user` → `assistant` の交互割り当て
- 吹き出しプレビュー上でクリックして `user` ⇄ `assistant` を反転（「以降を反転」・削除にも対応）
- 任意の `system` プロンプト入力（空欄時は出力に含めない）
- 10ターンごとのチャプター表示、要約用プロンプト＋会話ログのワンクリックコピー、要約メモ欄
- 出力形式の切替（1会話を1行 / 1ターンごとに1行 / チャプターごとに1行）
- JSONL のコピー、`dataset.jsonl` ダウンロード
- 日本語 / 英語（JP / EN）切替、ライト / ダークモード自動対応

### 公開・利用方法
- **ローカル利用**: `index.html` をそのままブラウザで開くだけで動作します。
- **GitHub Pages**: このリポジトリの `Settings` → `Pages` から公開ブランチ（例: `main` / `root`）を選ぶだけで公開できます。

---

## English (Usage)

### Features
- Drag & drop `.txt` / `.md` files or paste text directly
- Editable `user` / `assistant` auto-detection labels (case-insensitive; supports Markdown styles like `**user:**`)
- Fallback alternating mode (`Blank line` or `Line by line`) when no labels match
- Click any bubble in the preview to toggle `user` ⇄ `assistant` (plus "Flip from here" and delete actions)
- Optional `system` prompt (omitted from output when left blank)
- 10-turn chapter grouping with one-click copy of a summary prompt + chapter log, plus per-chapter memo fields
- Selectable output format (1 line per conversation / turn / chapter)
- Copy JSONL to clipboard or download as `dataset.jsonl`
- JP / EN language toggle and automatic light / dark mode

### Hosting & Usage
- **Local**: Open `index.html` directly in any modern browser.
- **GitHub Pages**: Enable Pages in repository `Settings` → `Pages` and select the branch containing `index.html` (e.g., `main` / `root`).

---

## License

This project is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)**. See [LICENSE](LICENSE) for details.
