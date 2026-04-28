# Template

このリポジトリは新しいプロジェクト用のテンプレートです。最小限の Issue / PR テンプレートと VSCode ワークスペース推奨設定、AI アシスタント向けの指示書を含みます。

## AI アシスタント運用方針

このテンプレートは **Claude をメインの AI アシスタント** として利用し、**GitHub Copilot をサブツール** として併用するワークフローを想定しています。

- `CLAUDE.md` — Claude 向けのメイン指示書（言語設定・PR・コミット・ブランチ運用などのルールを集約）
- `.github/copilot-instructions.md` — Copilot 向けの補助的な指示書（`CLAUDE.md` を参照）

## 含まれるもの
- CLAUDE.md — Claude 向けメイン指示書
- .github/copilot-instructions.md — Copilot 向け指示書（サブ）
- .github/ISSUE_TEMPLATE/* — バグ報告・機能要望・質問のテンプレート
- .github/PULL_REQUEST_TEMPLATE.md — Pull Request のテンプレート
- .github/copilot-setup-steps.yml — GitHub Copilot Coding Agent のビルド環境設定（日本語フォント含む）
- .vscode/extensions.json, .vscode/settings.json — VSCode 推奨拡張とワークスペース設定
- LICENSE — MIT ライセンス

## 使い方
1. このテンプレートをクローンまたはフォークしてください。
2. README の "置き換え" が必要な箇所（プロジェクト名や説明）を編集してください。
3. 必要に応じてサンプルの starter ファイル (package.json / pyproject.toml 等) を追加してください。

## VSCode 環境
このテンプレートは VSCode をエディタとして使うワークフローを想定しています。.vscode/extensions.json に記載された拡張をおすすめします。

## ライセンス
MIT