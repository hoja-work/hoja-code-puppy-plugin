# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [0.3.0] - 2026-12-02

### Changed

- Requires `pydantic-ai-hoja>=0.4.0` (runtime bundle hoja-claude-plugin 0.10.0, Trebol `a2a445ea`), which files a
  task and its completion comment with a brief the Hoja app lays out, and retries without it on a server that does
  not accept one.

## [0.2.1] - 2026-12-01

### Fixed

- Requires `pydantic-ai-hoja>=0.3.1` (runtime bundle hoja-claude-plugin 0.9.3, Trebol `1bc00640`), which sends only
  the ADR-007 P8 `taskId` names and never the temporary `issueId` compatibility aliases: comments, trace attachment,
  upload completion, and hosted tool calls (a model-sent `issueId` is forwarded as `taskId`).

## [0.2.0] - 2026-12-01

### Fixed

- Works against Hoja after the ADR-007 deploy, which deleted the `issue*` GraphQL names and `hoja_issue*` MCP tools
  and renamed initiatives to goals. Requires `pydantic-ai-hoja>=0.3.0` (runtime bundle hoja-claude-plugin 0.9.2,
  Trebol `fbb4c585`): publication uses `tasks`/`task`/`taskCreate`/`taskUpdate`, and the gate exempts the hosted
  `hoja_task*`/`hoja_goal*` read tools.

## [0.1.0] - 2026-11-23

### Added

- Code Puppy plugin, loaded through the `code_puppy.plugins` entry point: TaskManage and the Hoja tools on every agent,
  session instructions via `load_prompt`, the task gate on `pre_tool_call`, results via `post_tool_call`, the turn's
  reminders on the next model request via `transform_model_messages`, and gate auto-continue via `agent_run_result`.
- `/hoja` (task board), `/hoja on|off|status`, `/hoja trace [upload ISSUE|path]`, `/hoja setup`, `/tasks`.
- A `Hoja` section in `/set`; `puppy.cfg` keys `hoja_*`, overridden by `HOJA_*` environment variables.
- Fails open: without Node.js the plugin disables itself with one warning and Code Puppy runs as before.
- Built on `pydantic-ai-hoja` 0.1.0 (runtime bundle `hoja-work/hoja-claude-plugin@fea6d15`). Tested with Code Puppy
  0.0.971 (pydantic-ai-slim 2.64).
