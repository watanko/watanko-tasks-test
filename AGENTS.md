# AGENTS.md

## 目的

本リポジトリは、watankoの業務上のタスクをCodexエージェントにより自動化・管理するものとする。
Codex（または同等の自律エージェント）は、タスク管理に関するファイルの読み取りおよび更新により，watankoのタスクを進行・補助する。

## 許可される操作
Codex は以下を行ってよい。

- 新規タスクファイルの作成
- タスクのステータス・メタデータの更新
- 実行ログの追記
- 判断理由や補足説明の追記
- 明示された優先度ルールに基づくタスク順序の整理

## 禁止される操作
Codex は以下を行ってはならない。

- 人間の明示的な指示なしにタスクファイルを削除すること
- 既存のタスク履歴を書き換えること
- 本ファイル（AGENTS.md）を編集すること
- 根拠のない推測タスクを追加すること
- タスクの意味や目的を事後的に変更すること

---

## タスクの表現方法（Task Representation）

各タスクは **1ファイル＝1タスク** として管理する。

### ファイル命名規則
tasks/YYYY-MM-DD_<short-title>.md

shell
コードをコピーする

### 必須セクション
すべてのタスクファイルには、以下のセクションを必ず含めること。

```md
# Task Title

## Status
- TODO | IN_PROGRESS | BLOCKED | DONE | ARCHIVED のいずれか

## Objective
- 達成条件が明確な目的

## Context
- 背景、前提条件、制約事項

## Acceptance Criteria
- 完了と判断できる具体的条件

## Execution Log
- 実行内容・判断の時系列ログ

## Notes
- 任意の補足情報
```

ここでCodex は、必須セクションを削除してはならない。

## コンテキストファイルの保存

コンテキスト情報は contexts/YYYY-MM-DD_<short-title>.md
### 例
- contexts/2024-06-01_meeting-notes.md
- contexts/2024-06-02_A-company-research.md
- contexts/2024-06-03_project-B-overview.md
