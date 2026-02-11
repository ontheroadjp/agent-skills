# Project Overview

## Purpose
このリポジトリは Codex skill を格納する構成で、現時点で確認できる実体は `issue/SKILL.md` と `task/SKILL.md` の2ファイルです。

根拠:
- `issue/SKILL.md:2`
- `task/SKILL.md:2`
- `task/SKILL.md:3`

## Current Top-Level Structure
- `issue/`: issue 起票フローを定義する skill
- `task/`: ソースコード/ドキュメント変更フローを定義する skill

根拠:
- `issue/SKILL.md:2`
- `issue/SKILL.md:3`
- `task/SKILL.md:2`
- `task/SKILL.md:3`

## Technology and Runtime Signals
- 実装言語/ランタイムを確定できる設定ファイル（`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml` など）は未検出。
- そのため package manager は `unknown` とする。

根拠:
- リポジトリ走査結果（設定ファイル未検出）
- `repo.profile.json:3`

## Entry Points
- 実行エントリポイント（`main.*`, `app/*`, `server.*`）は未検出。

根拠:
- リポジトリ走査結果（該当ファイル未検出）
