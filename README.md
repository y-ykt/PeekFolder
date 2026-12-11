<!-- © 2026 Yasuhiko Yokote -->
# PeekFolder

**Peek into a local folder in a GitHub-style file viewer — one HTML file, no server, no install.**
**ローカルのフォルダを、GitHub のようなファイルビューアでのぞく — HTML ファイル 1 つで、サーバーもインストールも不要。**

[English](#english) · [日本語](#日本語)

> **This is an unofficial project. It is not affiliated with, endorsed by or supported by GitHub.**
> "GitHub" is used only to describe the look of the viewer.
> **非公式のプロジェクトです。GitHub とは関係がなく、GitHub が承認・支援するものでもありません。**
> 「GitHub」という名前は、画面の見た目を説明するためだけに使っています。

---

## English

Open `peek-folder.html` in Chrome or Edge and drop a folder on it.
The file tree appears on the left and the selected file on the right: code with syntax highlighting, Markdown rendered like GitHub (Mermaid diagrams included), images, PDF, and previews of Word, PowerPoint and Excel files.
Everything stays in your browser: files are read locally and are never uploaded anywhere.

### 1. Features

- **Single HTML file**: nothing to install or build; it runs from `file://`
- **Lazy loading**: a folder is read when you open it, a file when you click it, so even large repositories open quickly
- **Code view**: line numbers, highlighting (highlight.js), and "196 lines (180 loc) · 14.9 KB" style statistics
- **Encoding detection**: UTF-8, Shift_JIS, EUC-JP and UTF-16 with a BOM
- **Markdown preview**: GFM (tables, task lists …) and Mermaid; relative images and links to other `.md` files work; `#` links scroll to headings and HTML anchors
- **PDF and Office**: PDF in the browser's own viewer; `.docx`, `.pptx` and `.xlsx` previews
- **Diff against the last commit**: in a Git repository, see what changed since the last commit: a GitHub-style diff for code and text, and a rich diff on the rendered page for Markdown. The `.git` folder is only read, never written, and Git does not need to be installed
- **Go to file**: fuzzy file search with the `T` key
- **Open in a new tab (clone)**: right-click, ⌘/Ctrl+click or middle-click copies the whole viewer into a new tab; a folder becomes the new tab's root
- **Sorting**: by name, modification time, size or type
- **Reload and auto refresh**: re-read the folder by hand or every 1, 15 or 60 minutes
- **Remembers scroll positions** per file, and keeps the open file and line range in the URL hash (`#path:L10-L20`) for back / forward
- **Light and dark themes**, following the OS setting

### 2. Getting started

1. Download `peek-folder.html` from this repository (or clone the repository).
2. Open it in **Chrome or Edge** (double-click it, or `open peek-folder.html` on macOS).
3. Drop a folder anywhere on the page, or click the folder icon and choose a folder in the dialog.

Click the folder name at the top left of the sidebar to open another folder; dropping a folder on the viewer replaces the current one.
Names starting with `.` (`.DS_Store`, `.git/`, `.github/` …) and `node_modules` are hidden until you tick "隠しファイルを表示" (show hidden files) in the sidebar.

The interface text is in Japanese.

### 3. Viewing files

| Type | How it is shown |
|---|---|
| Code / text | Line numbers and highlighting. Click a line number to highlight it, Shift+click for a range |
| Markdown (`.md`) | Preview or Code (source); opens in Preview |
| Images (PNG, JPEG, GIF, WebP …) | The image, with its size in pixels |
| SVG | Preview (image) or Code (source) |
| PDF | The browser's built-in PDF viewer; Raw opens it full-size in a new tab |
| Word (`.docx`) | Page by page, close to Word's layout; external links open in a new tab |
| PowerPoint (`.pptx`) | Slides one under another, numbered; a slide that cannot be drawn is shown in a simple view (its text and pictures) |
| Excel (`.xlsx`) | A table per sheet with tabs, column letters and row numbers (first 2,000 rows and 200 columns) |
| Binary | "バイナリファイルのため表示できません" (binary file, cannot be shown) |

- Files over 5 MB (Office files over 30 MB) are read after you confirm. Files over 512 KB or 20,000 lines are shown without highlighting.
- The scroll position of each file is remembered in the tab (Markdown Preview and Code separately, Excel per sheet; not PDF).
- The bar with Preview / Code, statistics and buttons stays at the top while you scroll.

**Diff** (when the dropped folder contains a `.git` folder): text files get a **Diff** tab that compares the file as it is now with its version in the last commit (HEAD), like `git diff HEAD`.

- Code and text: a unified diff with old and new line numbers, removed lines in red, added lines in green and the changed words marked. Unchanged stretches are folded; click to show them.
- Markdown: a **rich diff** on the rendered page. Changed paragraphs and headings mark the changed words; lists are compared item by item, tables row by row, code blocks line by line; changed Mermaid diagrams are drawn old and new. Switch to the source diff with **Rich / Source** (リッチ / ソース).
- The header names the commit compared against and the number of added / removed lines. A file not in the last commit shows "まだコミットされていないファイルです" (not committed yet).
- Files in a submodule are compared with the submodule's own last commit. Line-ending differences (CRLF / LF) are not counted.
- Reload and auto refresh keep the Diff open and update it after you edit or commit.

### 4. Tree, menus and toolbar

- **Go to file**: press `T` or click "Go to file", type part of a name (`uhelp` → `src/utils/helpers.js`), choose with ↑ ↓ and Enter.
- **Right-click a row** (or Shift+F10): open in a new tab, open raw in a new tab, copy path, download. ⌘/Ctrl+click and middle-click also open a new tab.
- **Toolbar**: copy path, Raw, copy content, download, wrap long lines.
- **Sort button**: name, modification time (newest / oldest first), size, type. Folders always stay on top in name order.
- **Reload button**: click to re-read the folder, keeping open folders, the selection, the highlighted lines and the scroll position. Long-press or right-click it to choose auto refresh (every 1 / 15 / 60 minutes); the tree is refreshed every time, the open file only when it changed.

### 5. Keyboard

| Key | Where | Action |
|---|---|---|
| `T` | anywhere except text fields | Focus "Go to file" |
| ↑ / ↓ | tree | Previous / next row |
| → / ← | tree | Open / close a folder, or move to its first child / its parent |
| Home / End | tree | First / last row |
| Enter / Space | tree | Toggle a folder or open a file |
| Shift+F10 | tree, reload button | Open the menu |
| Esc | Go to file, menus | Close |

### 6. Supported browsers and limitations

**Supported: the latest desktop Chrome and Edge** — the browsers the automated tests run on.
Safari and Firefox are not supported: the page shows a notice there. Much of it may still work, but it is not tested (for example, the folder dialog does not work in Safari, and reload / auto refresh are unavailable).

- Reloading the page loses the opened folder (a browser restriction). Dropping the same folder again restores the position kept in the URL hash.
- Diff compares only with the last commit (HEAD); Git history (log, blame, branches) is not shown. The `.git` folder must be inside the dropped folder (drop the repository's top folder). Repositories using SHA-256 object names, objects missing from partial clones, and worktrees whose `.git` file holds an absolute path are not supported (the Diff tab says why). In the rich diff, images are taken from the current files.
- Office previews are reconstructions in the browser; columns, text boxes, equations, charts, SmartArt or merged cells may look different or be missing. Old formats (`.doc`, `.ppt`, `.xls`) are not supported.
- Libraries are loaded from CDNs, so an internet connection is needed (the first time, and for the libraries loaded on demand).

### 7. Third-party software

The libraries are loaded from CDNs at pinned versions, and every file is checked with **Subresource Integrity (SHA-512)**: if the content does not match, the browser refuses it. Without its sanitizer the page shows Markdown as source instead of rendering it.

| Software | Version | License | Used for |
|---|---|---|---|
| [highlight.js](https://highlightjs.org/) | 11.9.0 | BSD-3-Clause | Syntax highlighting |
| [marked](https://marked.js.org/) | 12.0.2 | MIT | Markdown (GFM) |
| [DOMPurify](https://github.com/cure53/DOMPurify) | 3.5.0 | MPL-2.0 or Apache-2.0 (used under Apache-2.0) | Sanitizing HTML in Markdown |
| [github-markdown-css](https://github.com/sindresorhus/github-markdown-css) | 5.8.1 | MIT | Markdown look |
| [Mermaid](https://mermaid.js.org/) | 11.17.2 | MIT | Diagrams (loaded on demand) |
| [JSZip](https://stuk.github.io/jszip/) | 3.10.1 | MIT or GPL-3.0-or-later (used under MIT) | Reading DOCX / PPTX (on demand) |
| [docx-preview](https://github.com/VolodymyrBaydalka/docxjs) | 0.4.1 | Apache-2.0 | Word preview (on demand) |
| [pptx-preview](https://www.npmjs.com/package/pptx-preview) | 1.0.7 | ISC | PowerPoint preview (on demand) |
| [SheetJS](https://sheetjs.com/) | 0.20.3 | Apache-2.0 | Excel reading (on demand, from the SheetJS CDN) |
| [Primer Octicons](https://github.com/primer/octicons) | 19.42.0 | MIT, Copyright (c) GitHub Inc. | Icons (SVG path data embedded in the page) |

### 8. SBOM

`sbom/peek-folder.cdx.json` is a CycloneDX SBOM of everything above, with each CDN URL and its SHA-512 hash.
`sbom/BOM-CVE-REPORT.md` is the result of checking it against known vulnerabilities (trivy and the GitHub Advisory Database) on the day it was made. To check again: `trivy sbom sbom/peek-folder.cdx.json`.

### 9. License

MIT License. See [`LICENSE`](LICENSE).

---

## 日本語

`peek-folder.html` を Chrome か Edge で開き、フォルダをドロップします。
左にファイルツリー、右に選んだファイルを表示します。コードはシンタックスハイライト付き、Markdown は GitHub と同じ見た目（Mermaid 図を含む）、画像・PDF、Word・PowerPoint・Excel のプレビューに対応します。
ファイルはすべてブラウザの中で読み、どこにも送信しません。

### 1. 特長

- **単一の HTML ファイル**: インストールもビルドも不要で、`file://` で開いて使えます
- **遅延読み込み**: フォルダは開いたとき、ファイルはクリックしたときに読むので、大きなリポジトリでもすぐに開きます
- **コード表示**: 行番号、ハイライト（highlight.js）、「196 lines (180 loc) · 14.9 KB」の形式の行数とサイズ
- **文字コードの自動判定**: UTF-8、Shift_JIS、EUC-JP、BOM 付きの UTF-16
- **Markdown プレビュー**: GFM（表、チェックボックス付きリストなど）と Mermaid に対応。相対パスの画像や別の `.md` へのリンクもたどれ、`#` 付きのリンクは見出しや HTML のアンカーまでスクロールします
- **PDF と Office**: PDF はブラウザ内蔵のビューアで表示。`.docx`・`.pptx`・`.xlsx` はプレビューします
- **最新のコミットとの差分（Diff）**: Git のリポジトリでは、最新のコミットから何が変わったかを表示します。コードとテキストは GitHub と同じ形の差分、Markdown は描画した文書の上で変更を示すリッチ差分です。`.git` フォルダは読むだけで書き込まず、Git のインストールも不要です
- **Go to file**: `T` キーでファイル名のあいまい検索
- **新しいタブで開く（クローン）**: 右クリック、⌘/Ctrl+クリック、中クリックで、ビューア一式を新しいタブに複製します。フォルダを開くと、そのフォルダが新しいタブのルートになります
- **並べ替え**: 名前・更新日時・サイズ・種類
- **再読み込みと自動更新**: 手動、または 1・15・60 分ごとにフォルダを読み直します
- **スクロール位置の記憶**: ファイルごとに覚えます。開いているファイルと行の範囲は URL のハッシュ（`#path:L10-L20`）に残し、戻る・進むで移動できます
- **ライト・ダークのテーマ**: OS の設定に合わせて切り替わります

### 2. 使い始める

1. このリポジトリから `peek-folder.html` をダウンロードします（リポジトリごとクローンしても構いません）。
2. **Chrome か Edge** で開きます（ダブルクリック、または macOS では `open peek-folder.html`）。
3. ページのどこかにフォルダをドロップします。または、フォルダのアイコンをクリックしてダイアログでフォルダを選びます。

サイドバー左上のフォルダ名の欄をクリックすると、別のフォルダを開けます。表示中にフォルダをドロップすると差し替わります。
`.` で始まる名前（`.DS_Store`、`.git/`、`.github/` など）と `node_modules` は、サイドバーの「隠しファイルを表示」にチェックを入れるまで隠しています。

### 3. ファイルの表示

| 種類 | 表示 |
|---|---|
| コード・テキスト | 行番号とハイライト付き。行番号をクリックするとその行を、Shift+クリックで範囲を強調します |
| Markdown（`.md`） | Preview（プレビュー）と Code（ソース）を切り替えられます。最初は Preview です |
| 画像（PNG・JPEG・GIF・WebP など） | 画像と、縦横のピクセル数 |
| SVG | Preview（画像）と Code（ソース）を切り替えられます |
| PDF | ブラウザ内蔵の PDF ビューア。Raw で新しいタブに画面いっぱいで開けます |
| Word（`.docx`） | ページ単位で、Word に近いレイアウト。外部リンクは新しいタブで開きます |
| PowerPoint（`.pptx`） | スライドを縦に並べて番号を付けます。描けなかったスライドは簡易表示（文字と画像の一覧）にします |
| Excel（`.xlsx`） | シートのタブ、列記号・行番号付きの表（先頭 2,000 行・200 列まで） |
| バイナリ | 「バイナリファイルのため表示できません」 |

- 5MB を超えるファイル（Office ファイルは 30MB）は、確認してから読み込みます。512KB または 2 万行を超えるファイルは、ハイライトなしで表示します。
- ファイルごとのスクロール位置は、このタブの中で覚えます（Markdown は Preview と Code を別々に、Excel はシートごと。PDF は対象外）。
- Preview / Code の切替・行数・ボタンのある情報バーは、スクロールしても上端に固定されます。

**Diff**（ドロップしたフォルダに `.git` フォルダがある場合）: テキストファイルに **Diff** タブが出ます。今のファイルと、最新のコミット（HEAD）の時点の内容を比べます（`git diff HEAD` と同じ比べ方です）。

- コード・テキスト: 旧・新の行番号付きの unified 形式で、削除した行を赤、追加した行を緑で示し、変わった単語に印を付けます。変更のない部分は畳み、クリックで開きます。
- Markdown: 描画した文書の上で変更を示す**リッチ差分**です。段落と見出しは変わった単語に印を付け、リストは項目ごと、表は行ごと、コードブロックは行ごとに比べます。Mermaid の図が変わったときは、旧と新の両方を描きます。「リッチ / ソース」でソースの差分に切り替えられます。
- 見出しには、比べた相手のコミットと、追加・削除の行数を出します。最新のコミットにないファイルは「まだコミットされていないファイルです」と表示します。
- サブモジュールの中のファイルは、そのサブモジュール自身の最新のコミットと比べます。改行の形の違い（CRLF と LF）は差分として数えません。
- 再読み込み・自動更新でも Diff の表示を保ち、編集やコミットの後の内容に更新します。

### 4. ツリー・メニュー・ツールバー

- **Go to file**: `T` キーか「Go to file」欄のクリックで、名前の一部を入力します（`uhelp` → `src/utils/helpers.js`）。↑↓ で選び Enter で開きます。
- **行の右クリック**（または Shift+F10）: 新しいタブで開く、Raw を新しいタブで開く、パスをコピー、ダウンロード。⌘/Ctrl+クリックと中クリックでも新しいタブで開きます。
- **ツールバー**: パスのコピー、Raw、内容のコピー、ダウンロード、長い行の折り返し。
- **並べ替えボタン**: 名前、更新日時（新しい順・古い順）、サイズ、種類。フォルダは常に先頭に名前順で並びます。
- **再読み込みボタン**: クリックすると、開いていたフォルダ・選択・強調した行・スクロール位置を保ったまま読み直します。長押しか右クリックで自動更新（1・15・60 分ごと）を選べます。ツリーは毎回、開いているファイルは変わったときだけ描き直します。

### 5. キーボード操作

| キー | 場所 | 動作 |
|---|---|---|
| `T` | 入力欄以外のどこでも | Go to file にフォーカスする |
| ↑ / ↓ | ツリー | 前後の行へ移動する |
| → / ← | ツリー | フォルダを開く・閉じる、または最初の子・親フォルダへ移動する |
| Home / End | ツリー | 先頭・末尾の行へ移動する |
| Enter / Space | ツリー | フォルダを開閉する、またはファイルを開く |
| Shift+F10 | ツリー、再読み込みボタン | メニューを開く |
| Esc | Go to file、メニュー | 閉じる |

### 6. 対応ブラウザと制限事項

**対応ブラウザは、パソコン版の最新の Chrome と Edge です**。自動テストで動作を確かめているのがこの 2 つだけのためです。
Safari と Firefox は対象外で、開くと注意書きが表示されます。動く範囲では動きますが、確認していません（たとえば Safari ではフォルダ選択のダイアログが動かず、再読み込み・自動更新も使えません）。

- ページを再読み込みすると、開いたフォルダの情報は失われます（ブラウザの仕様です）。同じフォルダをもう一度ドロップすると、URL のハッシュに残った位置を復元します。
- Diff は最新のコミット（HEAD）との比較だけで、Git の履歴（ログ、Blame、ブランチ）は表示しません。`.git` フォルダがドロップしたフォルダの中にある必要があります（リポジトリの一番上のフォルダをドロップしてください）。SHA-256 形式のリポジトリ、部分クローンで中身のないオブジェクト、`.git` ファイルに絶対パスが書かれた worktree には対応していません（Diff タブに理由を表示します）。リッチ差分の画像は、今のフォルダのファイルで表示します。
- Office のプレビューはブラウザ上で再現したものです。段組み・テキストボックス・数式・グラフ・SmartArt・結合セルなどは崩れたり表示されなかったりします。古い形式（`.doc`・`.ppt`・`.xls`）には対応していません。
- ライブラリを CDN から読み込むため、インターネット接続が必要です（初回と、必要なときに読み込むライブラリ）。

### 7. 使用しているソフトウェア

ライブラリは版を固定して CDN から読み込み、すべてのファイルを **Subresource Integrity（SHA-512）** で検証します。中身が一致しなければ、ブラウザは読み込みを拒否します。無害化のライブラリがないときは、Markdown を描画せずソースのまま表示します。

| ソフトウェア | 版 | ライセンス | 用途 |
|---|---|---|---|
| [highlight.js](https://highlightjs.org/) | 11.9.0 | BSD-3-Clause | シンタックスハイライト |
| [marked](https://marked.js.org/) | 12.0.2 | MIT | Markdown（GFM） |
| [DOMPurify](https://github.com/cure53/DOMPurify) | 3.5.0 | MPL-2.0 または Apache-2.0（Apache-2.0 で利用） | Markdown 内の HTML の無害化 |
| [github-markdown-css](https://github.com/sindresorhus/github-markdown-css) | 5.8.1 | MIT | Markdown の見た目 |
| [Mermaid](https://mermaid.js.org/) | 11.17.2 | MIT | 図の描画（必要なときだけ読み込む） |
| [JSZip](https://stuk.github.io/jszip/) | 3.10.1 | MIT または GPL-3.0-or-later（MIT で利用） | DOCX・PPTX の展開（同上） |
| [docx-preview](https://github.com/VolodymyrBaydalka/docxjs) | 0.4.1 | Apache-2.0 | Word のプレビュー（同上） |
| [pptx-preview](https://www.npmjs.com/package/pptx-preview) | 1.0.7 | ISC | PowerPoint のプレビュー（同上） |
| [SheetJS](https://sheetjs.com/) | 0.20.3 | Apache-2.0 | Excel の読み込み（同上。SheetJS の公式 CDN から読み込む） |
| [Primer Octicons](https://github.com/primer/octicons) | 19.42.0 | MIT、Copyright (c) GitHub Inc. | アイコン（SVG の図形をページに埋め込み） |

### 8. SBOM

`sbom/peek-folder.cdx.json` は、上のすべてを載せた CycloneDX 形式の SBOM です（CDN の URL と SHA-512 のハッシュ値付き）。
`sbom/BOM-CVE-REPORT.md` は、作成日に既知の脆弱性と照合した結果です（trivy と GitHub Advisory Database）。照合し直すには `trivy sbom sbom/peek-folder.cdx.json` を実行してください。

### 9. ライセンス

MIT ライセンスです。[`LICENSE`](LICENSE) を参照してください。

---

© 2026 Yasuhiko Yokote
