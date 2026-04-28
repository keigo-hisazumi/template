# AGENTS.md — AI エージェント向け汎用指示書

このリポジトリで作業する **すべての AI エージェント／コーディングアシスタント**（Claude Code / Cursor / GitHub Copilot / Codex / Aider / その他汎用エージェント）は、本書のルールに従ってください。

## 正本ドキュメント

このリポジトリにおける開発ルールの **正本（Source of Truth）は [`CLAUDE.md`](./CLAUDE.md)** です。

各ツール向けの指示書は `CLAUDE.md` を参照する形で構成されています。重複を避け、ルール変更が必要な場合は `CLAUDE.md` を更新してください。

| ツール | ファイル | 役割 |
| --- | --- | --- |
| Claude Code | [`CLAUDE.md`](./CLAUDE.md) | **正本**。すべてのルールはここに集約 |
| 汎用 AI エージェント | [`AGENTS.md`](./AGENTS.md) | 本ファイル。`CLAUDE.md` を参照 |
| Cursor | [`.cursor/rules/project.mdc`](./.cursor/rules/project.mdc) | `CLAUDE.md` を参照 |
| GitHub Copilot | [`.github/copilot-instructions.md`](./.github/copilot-instructions.md) | `CLAUDE.md` を参照 |

## 必ず守る最低限のルール

`CLAUDE.md` の詳細を読む前提のうえで、特に重要な項目を抜粋します。

### 言語

- すべてのコミュニケーション・コメント・ドキュメント・PR・コミットメッセージ本文は **日本語** で記述する
- 変数名・関数名・クラス名・ファイル名・ブランチ名・技術用語・コマンド名・URL は英語のまま

### ブランチ運用

- `main` ブランチへの直接コミット／プッシュは **絶対に禁止**
- 作業ブランチの命名規則: `feature/` / `fix/` / `docs/` / `refactor/` / `test/`

### コミット／PR

- コミットメッセージは Conventional Commits 形式のプレフィックス（`feat:`, `fix:`, `docs:` など）+ 日本語の本文
- PR タイトル・本文ともに日本語。`.github/PULL_REQUEST_TEMPLATE.md` に従う

### やってはいけないこと

- `main` への直 push、force push（特に `main` への force push は厳禁）
- 確認なしの依存関係の追加・破壊的変更
- 機密情報（`.env`、認証情報）のコミット
- ユーザーの明示的な許可なしに `git config` を変更したり、フックをスキップ（`--no-verify` など）したりすること

## 詳細

詳細なルール（コード例・ドキュメント方針・例外事項など）は [`CLAUDE.md`](./CLAUDE.md) を必ず読んでください。
