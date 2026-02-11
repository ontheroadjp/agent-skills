# Development

## Confirmed Commands
現時点でリポジトリ内に実行定義（scripts, Makefile, CI 実行ステップ）が確認できないため、共通コマンドは未定義です。

根拠:
- `repo.profile.json:9`
- `.github/workflows/` 配下ファイル未検出
- `package.json` 未検出

## Docs Contract
- 設計ドキュメントのルートは次の3つを契約として保持する。
  - `docs/L1_project`
  - `docs/L2_development`
  - `docs/L3_implementation`

根拠:
- `repo.profile.json:4`
- `repo.profile.json:5`
- `repo.profile.json:6`
- `repo.profile.json:7`

## Update Policy
- 新しい実行コマンドが追加された場合は `repo.profile.json` の `commands` を更新する。
- CI が追加された場合は CI 設定を最優先事実として docs を更新する。

根拠:
- `repo.profile.json:9`
- `task/SKILL.md:173`
- `task/SKILL.md:175`
