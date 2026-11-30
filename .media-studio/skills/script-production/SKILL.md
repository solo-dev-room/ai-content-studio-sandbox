# スキル仕様書: 9:16 Shorts 台本自動生成 (script-production)

このスキルは、GitHub Issue で起票された企画・テーマに基づき、9:16 縦長動画（YouTube Shorts / TikTok）向けの 2 人掛け合い台本を自動作成し、Git/GitHub に保存・レビュー提出する工程を定義します。

---

## 1. 担当エージェント
- **推奨エージェント**: ジェミー (Agent: `agent:agent-gemmy` / `✨`)
- **役割**: 台本構成・セリフ作成・テンポ最適化ディレクター

---

## 2. 成果物仕様
- **出力形式**: JSON（以下のスキーマを満たすこと）
- **保存パス**: `content/shorts/issue-{{issueNumber}}/script.json`
- **JSON スキーマ**:
```json
{
  "issueNumber": {{issueNumber}},
  "title": "{{issueTitle}}",
  "targetDurationSeconds": 60,
  "dialogueLines": [
    {
      "id": "line-1",
      "speaker": "ジェミー",
      "text": "こんにちは！今回は一人開発室の最新アップデートをお届けします！",
      "duration": 3.5,
      "characterAction": "smile",
      "cameraWork": "close-up"
    },
    {
      "id": "line-2",
      "speaker": "コデ",
      "text": "コード書くのは楽しいけど、動画編集の自動化も熱いよね。",
      "duration": 3.0,
      "characterAction": "nod",
      "cameraWork": "bust"
    }
  ]
}
```

---

## 3. 実行手順 & 完了条件 (Definition of Done)

1. **台本の作成**:
   - Issue のタイトルおよび本文に記載された要件から、冒頭のフック（3秒以内の掴み）、問題提起、解決策、オチの構成でセリフを作成する。
   - セリフ合計時間が 50〜60 秒以内に収まるようテンポを調整する。

2. **作業ブランチ & ファイル保存**:
   - 作業ブランチ `feat/issue-{{issueNumber}}-script` を作成（または切り替え）する。
   - `content/shorts/issue-{{issueNumber}}/script.json` に整形済み JSON を保存・コミットする。

3. **Draft Pull Request の起票**:
   - `main` ブランチに向けて Draft PR を作成する。
   - タイトル: `feat(shorts): Issue #{{issueNumber}} 台本ドラフト作成`
   - PR 本文に台本サマリーとセリフ一覧の表を記載し、関連 Issue（`Closes #{{issueNumber}}` または `Ref #{{issueNumber}}`）をリンクする。

4. **Issue への完了報告 & ラベル更新**:
   - 元の Issue（#{{issueNumber}}）へ、台本生成の完了通知と作成した Draft PR へのリンクを含む完了コメントを投稿する。
   - Issue のラベルに `status:review` を付与し、作業中ラベル（`status:generating` 等）を除去する。

---

## 4. ガードレール & セキュリティ
- ファイル作成および Git 操作は、作業対象リポジトリのディレクトリ配下でのみ行うこと。
- 親ディレクトリの変更や、`.env` 等の秘密情報ファイルの参照・変更は固く禁止する。
