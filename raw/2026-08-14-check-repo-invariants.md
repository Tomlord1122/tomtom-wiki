---
title: scripts/check-repo-invariants.mjs
source_url: file://scripts/check-repo-invariants.mjs
captured: 2026-08-14
type: source
---

# scripts/check-repo-invariants.mjs

Read from the live checkout on 2026-08-14. 139 lines. Header: mechanical checks that used to live only as prose in AGENTS.md. Each check fails the process when the invariant drifts.

This file is a Node script, not a document for agents to read. It exits 1 and prints `Repo invariant checks failed:` when any check fails. Success prints `Repo invariant checks passed.`

Walk skips `node_modules`, `dist`, `.git`, and `vendor`.

## Checks in this file

1. `checkNoGoWork`: `go.work` at the repo root fails. Message: Go commands must run from `comet-sdk/` or `cometmind/`. Absent is the invariant.
2. `checkGeneratedHeaders`: `cometmind/internal/apigen` `*.gen.go`, and `cometmind/internal/db` `*.sql.go`, `db.go`, and `models.go`, must include `DO NOT EDIT` in the first 400 bytes. Files under `internal/db/` must also have `sqlc` on the first line.
3. `checkIpcStringLiterals`: TypeScript under `cometline/electron/src`, excluding `*.test.ts` and `ipc-channels.ts`, must not contain a `cometline:[a-z0-9-]+` string literal outside comment lines. Failure says to use `ipc-channels.ts`.
4. `checkReducerHandlesStreamTypes`: parses `StreamEvent` kinds from `cometline/src/lib/generated/cometmind-api/types.gen.ts`. If fewer than 10 kinds parse, it fails and returns. Otherwise each kind must appear as a quoted identifier in at least one of `cometline/src/lib/reducers/chat.ts`, `cometline/src/routes/+layout.svelte`, or `cometline/src/lib/sessions/session-runtime-events.ts`.
5. `checkMigrationNumber`: any `.md` matching `through` plus four digits fails. Comment says a hardcoded ceiling restates `internal/db/migrations` and goes stale. Schema equivalence is `TestMigrationsFromV1MatchFreshSchema`, not a sentence.

## What this read did not show

The script does not name `make check` or a CI job. Those were stated in the parent answer and are not in this file.
