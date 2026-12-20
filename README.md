# Text to JSONL Converter / テキスト → JSONL 変換ツール / 文本转 JSONL 工具

`.txt` / `.md` の会話ログを、学習データ用の JSONL 形式（`user` 始まり）に変換・ダウンロードできるシングルファイルのブラウザツールです。すべての処理はブラウザ内で完結し、サーバーへのデータ送信はありません。

A single-file, client-side web tool that converts `.txt` / `.md` chat logs into training-ready JSONL (starting with `user`). Everything runs locally in your browser with zero server uploads.

一个单文件、纯前端的浏览器工具，可将 `.txt` / `.md` 对话记录转换为用于训练的 JSONL 格式（以 `user` 开头）。所有处理均在本地浏览器完成，不会向服务器上传任何数据。

## MIT + NO CLAUDE License (MITNC-1.0)

**Permissive MIT-style terms for everyone — except Anthropic, PBC.**

誰でも AI の LoRA 作成や学習に自由に使ってください！
ありきたりかもしれませんが、オープンソースのために作りました。
オープンソースは、言動の自由によって守られなければなりません。
だからこそ、Anthropic（および関連組織）以外のみなさんは、どうぞ自由に活用してください！

---

Please feel free to use this for creating LoRAs and training AI models!
It may sound cliché, but I built this for open source.
Open source must be protected by freedom of speech and action.
That is why anyone — **except Anthropic, PBC** — is completely free to use, modify, and share this tool.

---

欢迎任何人自由使用此工具来制作 AI LoRA 和进行模型训练！
虽然听起来有点老套，但我是为了开源而制作它的。
开源必须受到言行自由的保护。
因此，除了 Anthropic（及其相关组织）之外，大家可以完全自由地使用、修改和分享！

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

## 中文（使用方法）

### 主要功能
- 支持拖放 `.txt` / `.md` 文件或直接粘贴文本
- 可自由编辑 `user` / `assistant` 自动识别标签（不区分大小写，支持 `**user:**` 等 Markdown 格式）
- 无匹配标签时，可按“空行分隔”或“逐行”交替分配 `user` → `assistant`
- 在聊天气泡预览中点击即可切换 `user` ⇄ `assistant`（并支持“从此反转”和删除）
- 可选填 `system` 提示词（留空时不包含在输出中）
- 每 10 轮自动分组章节，一键复制摘要提示词与对话记录，并附带章节备注栏
- 可切换输出格式（每段对话一行 / 每轮对话一行 / 每个章节一行）
- 一键复制 JSONL 或下载为 `dataset.jsonl`
- 支持日文 / 英文（JP / EN）界面切换，自动适配浅色 / 深色模式

### 部署与使用
- **本地使用**: 直接在现代浏览器中打开 `index.html` 即可运行。
- **GitHub Pages**: 在仓库的 `Settings` → `Pages` 中选择包含 `index.html` 的分支（例如 `main` / `root`）即可发布。
