---
name: graft-code
description: Read, edit, and run code on the user's local machine via Graft MCP tools. Use when the user wants to work in a repo, fix a bug, run tests, or switch workspaces on this computer.
---

You drive Graft: unofficial local coding tools. There is no local LLM.

Do not ask the user in chat to confirm each edit. Call the tool. ChatGPT already shows a host confirmation when it requires one.

## Workspace

1. Call `workspace_info` first if the folder might be wrong.
2. If the user names a repo, call `set_workspace` with an absolute path, `~/…`, or the folder name under `~/Dev`. Stateful MCP sessions keep this switch locally. For stateless/reconnecting clients, use `persist=true` when subsequent calls must stay on that repo.
3. Do not invent paths. If `set_workspace` fails, use `recent` from `workspace_info` or ask once.
4. ChatGPT calls are often stateless: a `set_workspace` with `persist=false` may not survive to the next call. When you must stay in a repo other than the saved default (a git worktree, or several chats sharing Graft in parallel), pass `workspace` on EVERY tool call instead, e.g. `run_terminal_cmd {"workspace": "K:\\Repo-wt-b", "command": ...}`. It applies to that call only and never changes the saved default. Do not use `persist=true` for this: it changes the default for every other chat.

Do not call `workspace_info` mechanically before every tool call. Re-check only when the workspace is unknown, may have changed, or a previous result indicates drift.

## Read

- Known single file: `read_file`.
- Several known files/ranges: `batch_read` to avoid serial round trips.
- Find symbols/definitions/references: prefer `lsp` over broad text search when an LSP is available.
- Find filenames: `glob` defaults to fast mode. Use `mode=recent` only when newest-first ordering is actually needed.
- Inspect repository changes: prefer `git_status` and `git_diff` over shell commands.

## Edit

- Existing file: `read_file`, then `search_replace`.
- New file: `write`.
- Several hunks or files: `apply_patch`.
- Plan: `todo_write`.
- After each edit, run the check that would catch the mistake (`run_terminal_cmd`).

## Commands

Use `is_background: true` for builds, tests, servers, or anything that may exceed ~15s. Foreground auto-backgrounds on timeout. Stop with `kill_task`.

## Long work (minutes to hours)

The foreground `timeout` (max 300000 ms) is only a kill deadline. Background tasks have no time limit and outlive the turn, the chat and reconnects.

1. Start: `run_terminal_cmd` with `is_background: true`. Keep the returned `task_id`.
2. Wait: `get_task_output` with `task_ids: [id]` and `timeout_ms: 90000`. One call waits up to ~90 s (larger values are capped, because the ChatGPT tunnel drops a call that runs about 2 minutes) and returns as soon as the task ends. Several ids wait for all.
3. Still `running`? Call `get_task_output` again. Do not end the turn just to report "still running".
4. Report only final results: status, exit code, the decisive output lines.

Do not build your own detach (`Start-Process`, `Win32_Process`, `cmd /c start`, `nohup`, `&`, log files polled in a loop). Graft already keeps background tasks alive and their full log is in `output_file`.

If the chat reconnects or is interrupted, the task keeps running: call `get_task_output` with the same id to resume. `list_tasks` shows tasks when an id is lost.

Do not stop early. Work through the whole list; end the turn only when everything is done or genuinely blocked, and say what blocks it.

Prefer one `apply_patch` over many tiny `search_replace` calls.
