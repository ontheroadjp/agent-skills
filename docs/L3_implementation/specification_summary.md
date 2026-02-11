# Specification Summary

## Implemented Scope (Current)
- `issue` skill: Issue 起票を実行可能な作業単位に正規化するワークフローを保持。
- `task` skill: 実装変更と docs 整合のフェーズ型ワークフローを保持。

根拠:
- `issue/SKILL.md:6`
- `issue/SKILL.md:12`
- `task/SKILL.md:6`
- `task/SKILL.md:13`

## Non-Implemented / Not Present
- アプリケーションコード（`src/`, `app/`, `server/` など）は未検出。
- テスト定義（`tests/`, test runner 設定）は未検出。
- CI ワークフロー（`.github/workflows/*.yml`）は未検出。

根拠:
- リポジトリ走査結果（該当パス未検出）

## Consistency Notes
- docs 内で参照するコマンドは `repo.profile.json` に存在するものに限定する。
- 現在 `commands` は空のため、docs はコマンド断定を行わない。

根拠:
- `repo.profile.json:9`
