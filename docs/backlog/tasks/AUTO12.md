---
id: AUTO12
title: An `mp mcp-serve` whose client died keeps running and spins at 25 to 30% CPU, because nothing makes it exit when its stdio peer goes away
category: Automation
status: new
priority: P2
comment: Filed 2026-12-09 from the owner's "the app hangs a lot" triage: PID 38392, started 2026-11-27 12:07, reparented to launchd (PPID 1), alive 12d 6h and busy-polling kevent at about 25 to 30% CPU the whole time on a Mac already at load 90 with swap full. Scope - exit cleanly when the stdio peer is gone (stdin EOF or the parent's death), pinned by a subprocess test.
---

# AUTO12: An `mp mcp-serve` whose client died keeps running and spins at 25 to 30% CPU, because nothing makes it exit when its stdio peer goes away

Band origin: filed 2026-12-09 (owner triage of daemon hangs, AUTO band since the MCP server is [AUTO3](./AUTO3.md)'s). Status and priority live in this file's header; [INDEX.md](../INDEX.md) lists every task.

## Context

On 2026-12-09 at about 19:00 local the owner reported that MeetingPipe "is hanging a lot" while other apps felt smooth. The Mac was overloaded (load average 82 to 94, swap 14.7 of 15 GB used, 788k pageouts, 15 days uptime), and one of the CPU consumers was ours:

```
  PID  PPID     ELAPSED  %CPU COMMAND
38392     1 12-06:53:28  25.2 .../meeting-pipe/venv/bin/python .../.local/bin/mp mcp-serve
```

- Started `Fri Nov 27 12:07:52 2026` (`ps -o lstart`), so it had run for 12 days. PPID 1: the MCP client that spawned it (a Claude Code or Claude Desktop session) is gone and launchd adopted it.
- `lsof -p 38392` shows fds 0, 1 and 2 as `unix ... ->(none)`: the stdio sockets have no peer.
- `sample 38392 2` puts 960 of 960 main-thread samples under `_PyEval_EvalFrameDefault`, 691 in `select_kqueue_control_impl` -> `kevent` and the rest in GIL hand-off (`take_gil`, `PyEval_SaveThread`). That is an event loop waking continuously, not a blocked read. It is a busy poll on a dead stdio peer, not idle waiting.

At filing there were 17 `mp mcp-serve` processes. **Only 38392 was orphaned**; each of the other 16 had a live parent (`claude` or the Claude desktop `Application` helper) and used 0.0% CPU. So the defect is not "one per session leaks", it is "a server whose client died without a clean close never exits and spins". (A first read in the triage said most of the 17 came from closed sessions; the per-process PPID check corrected that.)

**Why it never exits.** `mcp_serve._run_stdio` runs `anyio.run(_serve)`, where `_serve` is `async with stdio_server() as (read_stream, write_stream): await server.run(...)`. The SDK (`mcp` 1.30.0 per `pipeline/uv.lock`) reads stdin in `stdio_server.stdin_reader` via `async for line in stdin`, with `stdin = anyio.wrap_file(TextIOWrapper(sys.stdin.buffer, ...))`. Clean EOF ends that loop and the server returns. What the orphan shows is the other case: the peer vanished without the read side reaching a clean EOF that the loop acts on, and the server keeps its task group alive, polling. Which of the SDK's reader, `server.run`'s session loop, or `run_sync` worker threads keeps it alive is for the pickup to establish (a `py-spy dump` of a reproduced orphan names it; `sample` only shows the C frames). Nothing in `mcp_serve.py` watches the parent either, so a missed EOF has no second chance.

**Cost.** About a quarter of one core continuously for 12 days, plus a Python process holding the library's embedding index in memory, on a Mac where every core and every page counted. It did not cause the Library stall on its own ([PERF32](./PERF32.md)), but it is the one share of that load the app owns.

## Scope

The smallest change that guarantees a dead client means a dead server:

1. **Exit when the parent dies.** In `mcp_serve._run_stdio`, start a watchdog alongside `server.run` in the same task group: record `os.getppid()` at start and, every few seconds, cancel the task group if it changed (reparented to launchd) or became 1. A plain poll is portable and needs no new dependency; macOS has no `PR_SET_PDEATHSIG`. A kqueue `EVFILT_PROC`/`NOTE_EXIT` watch on the original parent pid is the precise alternative if the pickup prefers it, but the poll is enough.
2. **Exit on stdin EOF or a broken stdio peer.** Make sure a read that returns EOF, or raises on a peerless socket, ends the server instead of leaving the task group alive. If the cause is inside the SDK's `stdio_server`, wrap it rather than patch the SDK: catch the condition in `_serve` and cancel. Record what the reproduction showed in a code comment so the next reader knows which layer it was.
3. **Log the exit.** Emit one `pipeline` event on the way out, `mcp_server_exited` with `reason` in `client_closed | parent_died | stdio_error`, so a future orphan can be told apart from a normal end in `pipeline_events.jsonl`. Add the category/action to the event-log schema docs (`CONVENTIONS.md#event-log-schema`) so `truth_fences.py events` stays green.

## Explicitly not

- Killing stray servers from the daemon or a janitor. The server must own its lifetime; a reaper would hide the bug.
- The 16 non-orphaned servers. They belong to live Claude sessions and were idle at 0.0% CPU; how many sessions a person keeps open is not ours to bound.
- The 16 `npm exec @supabase/mcp-server-supabase` processes seen in the same triage: not this repository.
- Shared index writers and the concurrent first builds ([AI13](./AI13.md), [AUTO6](./AUTO6.md)'s amendment): different defect, same process.

## Acceptance

- New pytest cases in `pipeline/tests/` that run `mp mcp-serve` as a real subprocess (with a fixture library and the `mcp` extra) and assert it exits within a few seconds in each case:
  1. stdin closed after the initialize handshake (clean EOF) -> exits 0, `mcp_server_exited` with `reason=client_closed`;
  2. its parent killed (spawn through an intermediate process that is then SIGKILLed, so the server is reparented) -> exits, `reason=parent_died`;
  3. the stdio peer socket closed abruptly (a `socketpair` as stdin/stdout, the far end closed without a protocol shutdown) -> exits, no busy loop.
  Each case should fail on the code at filing (case 2 at least, which is the observed one); show that red before the fix.
- The parent-watch decision is a pure function (`should_exit(original_ppid, current_ppid) -> bool`) with its own unit test, so the poll loop carries no untested logic.
- `cd pipeline && uv run --extra dev ruff check src tests ../scripts`, `uv run --extra dev --extra mcp pyright` and `uv run --extra dev pytest -q` green; `python3 scripts/truth_fences.py events` green with the new action documented; `bash scripts/ci-local.sh pipeline` green.
- Owner check (confirms, does not gate): after the fix is installed, close a Claude session that used the meeting-pipe MCP server by killing its terminal, then `pgrep -fl 'mp mcp-serve'` and `ps -o ppid=` show no server with PPID 1.
