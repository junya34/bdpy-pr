# CLAUDE.md

## PR の出し方（方針）

このリポジトリは `KamitaniLab/bdpy` の fork（`origin` = `junya34/bdpy-pr`、`upstream` = `KamitaniLab/bdpy`）。

本家 bdpy に PR を出す前に、次の順で進める。

1. `upstream/dev` からトピックブランチを切って修正し、**まず自分の fork（`junya34/bdpy-pr`）の中で、`dev` 宛てに PR を出す**（fork の `dev` は `upstream/dev` と同期させておく。fork の `main` は古い版のままで差分が大きくなるため、PR の宛先にしない）。
2. その fork 内の PR で Copilot レビューを受け、指摘への修正を繰り返す。
3. 指摘が収まってから、本家 `KamitaniLab/bdpy` の **`dev`** 宛てに PR を出す（`main` 宛てにしない）。

- すでに本家へ PR を出している変更には適用しない（例: issue #125 の修正は、本家 PR #147 を先に出したため対象外）。
- 本家 PR の前提は従来どおり: 1 PR 1 話題、ブランチ名は `fix/…` などの接頭辞、ローカルで `pytest` / `ruff` / `mypy` を確認してから出す。
