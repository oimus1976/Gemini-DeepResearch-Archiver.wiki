# Gemini-DeepResearch-Archiver（日本語版 Wiki Home）

[English](Home) | 日本語

---

## 📘 Gemini-DeepResearch-Archiver とは？

**Gemini-DeepResearch-Archiver** は、Google Gemini の Deep Research（深層調査）レポートを  
ローカル環境に安全・体系的に保存するための OSS アーカイバです。

Gemini の Deep Research はブラウザの DOM から取得できないため、通常の拡張機能では保存できません。  
本プロジェクトでは **mitmproxy によるネットワーク層のキャプチャ** を利用して  
Deep Research の最終レポートを安定的に抽出します。

その後、抽出されたデータは **Obsidian 向けの Markdown（YAML frontmatter 付き）** として保存されます。

---

## 🚀 主な機能

### ✔ Deep Research の最終レポートを完全抽出
- batchexecute 通信を解析し、wrb.fr ペイロードから最終レポートを抽出
- 中間思考ではなく「最終レポート」だけを抽出
- Markdown の H1 重複除去に対応

### ✔ Obsidian で見やすい Markdown 出力
- YAML frontmatter（タイトル・日付・タグ・出典リンク）
- セクション構造や Markdown レイアウトをそのまま保持

### ✔ チャットセッションとの双方向リンク
- Deep Research ノートからチャットノートへ
- チャットノートから Deep Research ノートへ

### ✔ バッチ処理対応
- mitmproxy ログを captured_data から一括解析
- 日付＋タイトルベースの整ったファイル命名

---

## 📁 ディレクトリ構造（概要）
```
Gemini-DeepResearch-Archiver/
├ addon_raw_logger.py
├ dr_chat_batch_parse.py
├ captured_data/
├ dr_output/
├ chat_output/
├ setup/
├ docs/
├ example/
└ README.md
```

---

## 🛠 導入方法

### 1. Python（3.9〜3.12）をインストール

### 2. 依存ライブラリをインストール
```
pip install mitmproxy
```
### 3. mitmproxy の証明書をインストール
```
mitmproxy
```

ブラウザで http://mitm.it を開き、証明書を OS とブラウザにインストールします。

---

## 🧪 使い方

### Step 1：ログ取得開始

```
mitmweb -s addon_raw_logger.py
```

または  
`setup/start_capture.bat` を実行すると：

- mitmproxy が起動  
- Gemini サイトが自動で開く

### Step 2：Gemini で Deep Research を実行  
→ 通信ログが captured_data/ に自動保存されます。

### Step 3：ログ解析（Markdown 生成）

```
python dr_chat_batch_parse.py
```

- dr_output/ に Deep Research ノート  
- chat_output/ にチャットノート  
が自動生成されます。

---

## 🔒 セキュリティ上の注意

- 本ツールは HTTPS の MITM（中間者方式）を利用しています。
- mitmproxy 証明書インストール後は **すべての HTTPS が復号可能**になるため、
  - 信頼できるローカル環境でのみ使用してください。
  - 公共ネットワーク・共有端末では絶対に使用しないでください。

---

## 📌 今後の予定（Roadmap）

- Chrome 拡張 + ローカルサーバ + mitmproxy による完全自動化
- チャット本文の自動抽出
- RAG 向け JSON/chunk 形式の出力
- Obsidian 自動同期
- GitHub Actions / PyPI 配布

---

## 🤝 コントリビューション

Issue や Pull Request を歓迎します！  
改善案、バグ報告などお気軽にどうぞ。

---

## 📄 ライセンス
本プロジェクトは MIT License のもとで公開されています。

