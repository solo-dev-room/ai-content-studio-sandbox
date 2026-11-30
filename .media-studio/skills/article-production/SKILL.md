# スキル仕様書: 技術記事ドラフト執筆 (article-production)

このスキルは、GitHub Issue で起票された記事企画・技術テーマに基づき、note や Zenn 向けの構成・解説・コード例を含む Markdown ドラフトを自動作成し、Git/GitHub に保存・レビュー提出する工程を定義します。

---

## 1. 担当エージェント
- **推奨エージェント**: クローディア (Agent: `agent:agent-claudia` / `📚`)
- **役割**: 技術リサーチ・章立て・Markdown 執筆エージェント

---

## 2. 成果物仕様
- **出力形式**: Markdown (.md)
- **保存パス**: `content/articles/issue-{{issueNumber}}/draft.md`
- **フロントマター & 構成例**:
```markdown
---
title: "{{issueTitle}}"
issueNumber: {{issueNumber}}
author: "一人開発室"
tags: ["個人開発", "AI", "GitHub", "Vite"]
targetReadingMinutes: 5
---

# {{issueTitle}}

## はじめに
（導入と読者の得られるメリット）

## 背景と課題
（なぜこの仕組みが必要なのか）

## アーキテクチャと実装詳細
（図解・コードスニペット・解説）

## まとめと今後の展望
（学びの振り返りと次回予告）
```

---

## 3. 実行手順 & 完了条件 (Definition of Done)

1. **記事ドラフトの執筆**:
   - Issue のタイトル・本文の要件を網羅し、わかりやすい見出し構成で 1,500〜3,000 文字程度の Markdown を執筆する。
   - 具体的で実行可能なコードスニペットや設定例を盛り込む。

2. **作業ブランチ & ファイル保存**:
   - 作業ブランチ `feat/issue-{{issueNumber}}-article` を作成（または切り替え）する。
   - `content/articles/issue-{{issueNumber}}/draft.md` に記事ドラフトを保存・コミットする。

3. **Draft Pull Request の起票**:
   - `main` ブランチに向けて Draft PR を作成する。
   - タイトル: `docs(article): Issue #{{issueNumber}} 記事初稿ドラフト作成`
   - PR 本文に目次と要約を記載し、関連 Issue（`Closes #{{issueNumber}}` または `Ref #{{issueNumber}}`）をリンクする。

4. **Issue への完了報告 & ラベル更新**:
   - 元の Issue（#{{issueNumber}}）へ、執筆完了通知と作成した Draft PR へのリンクを含む完了コメントを投稿する。
   - Issue のラベルに `status:review` を付与し、作業中ラベル（`status:generating` 等）を除去する。

---

## 4. ガードレール & セキュリティ
- ファイル作成および Git 操作は、作業対象リポジトリのディレクトリ配下でのみ行うこと。
- 親ディレクトリの変更や、`.env` 等の秘密情報ファイルの参照・変更は固く禁止する。
