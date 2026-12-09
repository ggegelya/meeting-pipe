---
id: PERF32
title: A cold Library open under memory pressure froze the main thread for about 50 seconds, and the stall rows cannot say what it was doing
category: Performance
status: new
priority: P2
comment: Filed 2026-12-09 from the owner's "the app hangs a lot, trying to open library": the 17:00:08Z cold open logged main_thread_stall 27704 ms then 22112 ms before window_opened (ms_to_key null), on a Mac at load ~90 with 14.7 of 15 GB swap used. Scope - attribute the main-thread time of a cold open first (stack, not guess), then move what is found off main; the store scan is already off main.
---

# PERF32: A cold Library open under memory pressure froze the main thread for about 50 seconds, and the stall rows cannot say what it was doing

Band origin: filed 2026-12-09 (owner triage of daemon hangs). Status and priority live in this file's header; [INDEX.md](../INDEX.md) lists every task.

## Context

The owner reported on 2026-12-09 that MeetingPipe "is hanging a lot" when opening the Library, while other apps felt smooth, and asked whether it is the app or the Mac. `~/Library/Logs/MeetingPipe/events.jsonl` (all times UTC):

```
17:00:08.374Z ui_action        name=open_window surface=library seq=65
17:00:35.294Z main_thread_stall duration_ms=27704 over_budget=true last_ui_seq=65 since_ui_action_ms=26920
17:00:57.678Z window_opened    window=library cold=true ms_to_key=null seq=65
17:00:57.681Z main_thread_stall duration_ms=22112 over_budget=true last_ui_seq=65 since_ui_action_ms=49305
```

So about 49 seconds of a blocked main thread between the click and the window being usable. `ms_to_key` is null because `UILatency.windowOpened`'s key timeout fired before `didBecomeKeyNotification` was delivered; both are main-queue work and the timeout simply won the race out of the stall. It was the only Library open recorded across the three retained event-log generations (2026-11-24 onwards), so there is no earlier cold open to compare against.

**The Mac was the larger cause.** At 19:01 local: load average 81.95 / 92.15 / 94.39, `vm.swapusage` 14742 of 15360 MB used, 787675 pageouts, 15 days uptime, 768 processes; the Docker/Virtualization VM at 264% CPU and 3 GB, a `node` at 138%, `dotnet` at 67%; and one orphaned `mp mcp-serve` at about 25% for 12 days ([AUTO12](./AUTO12.md)). The daemon's resident size was 59 MB, so most of its pages were in swap: a menu-bar agent idles in the background and is what the pager evicts first, and a cold open has to fault its SwiftUI and model state back in. Small stalls follow the same load. Per-day `main_thread_stall` counts track weekday workload, not app changes: 610 on 2026-12-03, 1056 on 2026-12-04, 32 and 37 over the 2026-12-05/06 weekend, 635 on 2026-12-09 up to 19:01 local.

**What the app still owns.** Load explains why everything was slow, not why the Library's first open put about 49 seconds of work on *main* while the rest of the app was idle. In the code at filing:

- `MeetingStore.refresh()` scans on `scanQueue` and lands on main with `DispatchQueue.main.async`. The directory scan is already off main.
- `LibraryWindow.show()` builds `LibraryRootView` inside an `NSHostingController` synchronously on the cold path (`let host = NSHostingController(rootView: MPControlAccent(view))`), and the root view's `.onAppear` runs `meetingStore.start()` (which also calls `attachWatcher()` on main), `recomputeCounts()`, `reloadFacts()`, `applyPendingRequest()` and `resolveTranscriptJump()`. `LibraryListView`'s `.onAppear` runs `recomputeDerived()` and `resolveSearch(debounced: false)`. The `revision` that lands after the first scan runs `recomputeCounts()`, `reloadFacts()` and `recomputeDerived()` again on main.
- Earlier tasks already moved named pieces of this off main ([PERF13](./PERF13.md) rails, [PERF20](./PERF20.md) search index, [PERF22](./PERF22.md) first scan, [PERF23](./PERF23.md) Facts/People/Meeting time, [PERF9](./PERF9.md) list rows). Which part of what remains dominated this stall is **not known**: `MainThreadStallWatchdog` records the duration and the last UI action, not a stack, and no one ran `sample` during it. Guessing is how a fix lands on the wrong code.

## Scope

1. **Attribute first.** Get a main-thread stack for a slow cold Library open. Either is acceptable; the pickup picks one and records why:
   - (a) a reproduction: quit and relaunch the daemon, induce memory pressure (for example `memory_pressure -S -l critical` from another terminal, or a test allocator), open the Library, and run `sample MeetingPipe 10 -file ...` during the stall; or
   - (b) teach `MainThreadStallWatchdog` to capture its own evidence: when a ping has been outstanding past a high bar (seconds, not the 100 ms log threshold), spawn `/usr/bin/sample <own pid> 1` once from the watchdog's utility queue, rate-limited to one per launch or per hour, written beside the logs, and add `sample_path` to the stall row. Main is blocked, so this runs from the watchdog thread; the row stays written after the stall ends, as today. Captured text holds symbol names only, never titles or transcript text (the OBS6 rule).
   Put the stack's dominant frames, with counts, into this file before changing anything else.
2. **Move what the stack names off main**, following the existing pattern (compute on a background queue, publish the result on main, latest-wins). If the dominant cost turns out to be page-ins of the hosting view hierarchy itself rather than any one function, say so here with the evidence, and shrink the cold path instead: show the window with a lightweight shell first and build the heavy columns on the next run-loop turn, so the window becomes key and responsive before they land.
3. Leave `ms_to_key` semantics alone, but note in `UILatency`'s doc that a null after a long stall means the key timeout raced the stall, not that the window never became key.

## Explicitly not

- The Mac's own load (Docker VM, swap, uptime). Not the app's to fix; the triage told the owner.
- The orphaned MCP server: [AUTO12](./AUTO12.md).
- A general "make every window cold-open fast" sweep: Preferences and Guide are [PERF29](./PERF29.md)'s. This task is the Library's cold path and what its stack shows.
- Raising the stall watchdog's sampling for every stall: one capture on a seconds-long stall is the point, and anything more costs CPU on the very Mac that is already starved.

## Acceptance

- This file carries the captured stack's dominant main-thread frames (counts and symbols) from step 1, with the date and how it was induced.
- Each function moved off main gets a test that its result is published through the background path (the model's state is unchanged synchronously after the call and correct after the main queue drains), in the style of the PERF13 and PERF23 tests; state the count added, never a suite total.
- If option (b) is built: a pure decision test for when the watchdog samples (below the bar: no; above: yes once; inside the rate limit: no), and the `main_thread_stall` row gains `sample_path` documented in `CONVENTIONS.md#event-log-schema` (`python3 scripts/truth_fences.py events` green).
- `cd daemon && swift build` and `swift test` green (CI runs it); `bash scripts/ci-local.sh daemon` and `bash scripts/ci-local.sh design-tokens` green.
- Owner check (confirms, does not gate): after install, under ordinary load, quit and relaunch MeetingPipe, open the Library, and `events.jsonl` shows the cold `window_opened` with a non-null `ms_to_key` and no `main_thread_stall` above 1000 ms between it and its `ui_action`.
