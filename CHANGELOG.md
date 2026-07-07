# Changelog

このプロジェクトのすべての変更点を記録します。
書式は [Keep a Changelog](https://keepachangelog.com/ja/1.1.0/) に準拠し、
バージョニングは [Semantic Versioning](https://semver.org/lang/ja/) に従います。

## [0.1.2] - 2026-07-07

### Changed

- Claude Code 2.1.202 での動作を検証済み（プラグイン・全スキル・エージェントのロードを確認、互換性問題なし）。

## [0.1.1] - 2026-06-16

### Changed

- 全スキルの `SKILL.md` フロントマターに `name` フィールドを明示的に追加（公式推奨フォーマットに準拠。従来はディレクトリ名へのフォールバックに依存）。Claude Code 2.1.178 での動作を検証済み。

## [0.1.0] - 2026-06-02

### Added

- 初期リリース。[writing-template](https://github.com/KazukiYunoue/writing-template) を Claude Code プラグインとして再構成。
- スキル: `init` / `idea` / `reflect` / `research` / `draft` / `feedback` / `proofread` / `review` / `progress`
- エージェント: `researcher`（バックグラウンド調査）
- マーケットプレイス配布（`outline-driven-writing`）に対応。
