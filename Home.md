## chirimen.org ドメインのサイト一覧

| URL | リポジトリ | 内容 |
|-----|-----------|------|
| **https://www.chirimen.org/** | `chirimen-oh/chirimen-oh.github.io` | apex ドメインのトップページ（チュートリアルへのリンク集等） |
| **https://tutorial.chirimen.org/** | `chirimen-oh/chirimen.org`（このリポジトリ） | チュートリアルサイト本体 |

※ `www.chirimen.org` のソースコードは **このリポジトリには含まれていません**。編集する場合は `chirimen-oh/chirimen-oh.github.io` リポジトリを参照してください。

---

## 提供している主なURL一覧（tutorial.chirimen.org）

| カテゴリ | URL | 内容 |
|---------|-----|------|
| **トップ** | https://tutorial.chirimen.org/ | トップページ |
| **共通ページ** | https://tutorial.chirimen.org/about | CHIRIMEN について |
| | https://tutorial.chirimen.org/partslist | 対応デバイスリスト |
| | https://tutorial.chirimen.org/reference | 資料集 |
| | https://tutorial.chirimen.org/feedback | フィードバック |
| | https://tutorial.chirimen.org/code-of-conduct | 行動規範 |
| **ボード別チュートリアル** | https://tutorial.chirimen.org/raspi/ | Raspberry Pi (Model B) 用 |
| | https://tutorial.chirimen.org/pizero/ | Raspberry Pi Zero 用 |
| | https://tutorial.chirimen.org/microbit/ | micro:bit 用 |
| | https://tutorial.chirimen.org/ty51822r3/ | TY51822r3 用 |
| **その他** | https://tutorial.chirimen.org/js/ | JavaScript 初学者向け資料 |
| | https://tutorial.chirimen.org/chirimenGeneric/ | CHIRIMEN 汎用情報 |
| **多言語** | https://tutorial.chirimen.org/en/ | 英語版（Polyglot） |


---

### ディレクトリ構成の補足

```
chirimen.org/
├── readme.md          → /
├── about.md           → /about
├── partslist.md       → /partslist
├── reference.md       → /reference
├── feedback.md        → /feedback
├── code-of-conduct.md → /code-of-conduct
├── raspi/             → /raspi/
│   └── readme.md      （エントリーポイント）
├── pizero/            → /pizero/（mdbook ビルド → _pages/pizero/）
│   ├── book.toml
│   └── src/
├── microbit/          → /microbit/
│   └── readme.md      （エントリーポイント）
├── ty51822r3/         → /ty51822r3/
│   └── readme.md      （エントリーポイント）
├── js/                → /js/
├── chirimenGeneric/   → /chirimenGeneric/
│   └── readme.md      （permalink: /chirimenGeneric/）
└── _pages/            （mdbook のビルド出力、_redirects で参照）
    └── pizero/
```
