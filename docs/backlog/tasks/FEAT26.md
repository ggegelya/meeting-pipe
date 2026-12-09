---
id: FEAT26
title: Manual meeting tags in the Library, filterable so Smart folders become the one grouping mechanism for hand-picked and dynamic groups
category: Feature
status: new
priority: P2
comment: Filed 2026-12-09 from the owner's idea of folders plus dynamic folders. The dynamic half already shipped as UX24 Smart folders (saved searches); the manual half is filed as many-to-many tags rather than folders, written to the sidecar beside PIPE55's user_title and exposed as a Tag filter chip, so a Smart folder saved on a tag is the manual folder. Swift-only writer, no pipeline reader in scope. Must clear FEAT22's subtraction rule before it adds a surface.
---

# FEAT26: Manual meeting tags in the Library, filterable so Smart folders become the one grouping mechanism for hand-picked and dynamic groups

Band origin: filed 2026-12-09 (owner idea, filed directly; no audit or review band). Status and priority live in this file's header; [INDEX.md](../INDEX.md) lists every task.

## Context

On 2026-12-09 the owner proposed letting the user make folders and dynamic folders and group meetings into them.

**The dynamic half exists.** UX24 shipped Smart folders: with any filter active, the filter bar's folder-plus button saves the search (`SavedSearch`, a name, a base scope and a `MeetingFilter`) as a rail row under SMART FOLDERS (`SavedSearchRail` in `LibrarySidebar.swift`, `SmartFolderNameSheet` in `SavedSearchViews.swift`). [GUIDE.md](../../GUIDE.md) documents it under "Smart folders".

**The manual half is missing, and there is no field to filter on.** `MeetingFilter` carries `query`, `workflow`, `sourceBundleID`, `status` and `dateRange`. Every one of them is something the app records or infers. Nothing the user assigns by hand can scope the list, so a hand-picked group, such as one client's meetings across several workflows and apps, can only be approximated with a free-text query.

**Why automatic grouping is not the answer.** AI5 (done, [q6-final.md](../q6-final.md)) measured automatic meeting-type classification over 193 meetings on 2026-07-23 and returned NO-GO: two independent labellers agreed 45.6% of the time. Grouping that matches what the owner means has to be assigned by the owner.

**Precedent for a user-written sidecar key.** PIPE55 added `user_title` to `<stem>.meta.json`. It is written only by the Library through `UserTitleStore` and `MeetingMetaSidecar.withUserTitle`, it survives re-summarize and Reprocess, and a `meta.json` that exists but cannot be read is never rewritten to add it (SEC25). Tags need the same lifecycle. Backup (`mp backup`) already archives every sidecar in the library, so a sidecar key is covered by backup and restore with no change to either.

## Scope

1. **Sidecar key.** `tags`: an array of strings in `<stem>.meta.json`. Written only by the daemon through a new `MeetingMetaSidecar.withTags(existing:tags:)` beside `withUserTitle`, with the same rules. Trim each tag, drop empty ones, de-duplicate case-insensitively while keeping the first spelling, and remove the key when the list ends up empty. Never rewrite an unreadable `meta.json`. Document the key in the CONVENTIONS.md sidecar table, and state that no Python reader consumes it.
2. **Read.** `MeetingMetaRead` surfaces the tags on `Meeting` so the list and the filter engine see them.
3. **Assign.** In the Library, a tag field on the selected meeting (the inspector or detail header, wherever `user_title` is edited), with completion from the tags already in use across the library. Multi-select applies an add or remove to every selected meeting. No separate tag-management window: renaming or deleting a tag everywhere is out of scope for this task.
4. **Filter.** `MeetingFilter` gains `tag: String?` (nil means any), matched case-insensitively, with a **Tag** chip in `FilterBarView` beside Workflow, Status, App and Date. `isEmpty`, `refining` and `SavedSearchSummary` handle it like the other chips. `MeetingFilter` is `Codable` and persisted inside saved searches, so decode `tag` with `decodeIfPresent`, and existing Smart folders must keep loading unchanged.
5. **No new rail group.** A tag becomes a folder only when the user saves a Smart folder on it. The rail keeps its current groups.
6. **Docs, same commit.** GUIDE.md gets a recipe ("Group meetings by hand") and a glossary entry for Tag. README if its Library section lists the filter chips. The design kit's `SummaryLibrary.jsx` filter bar gets the Tag chip.

## Explicitly not / out of scope

- **Manual folders as containers.** Rejected 2026-12-09. They would be a fourth parallel way to group (alongside workflows, Smart folders and search), they allow only one folder per meeting, and they need filing upkeep that cuts against PRODUCT.md's quiet register.
- **Nested folders and tag hierarchies.** Not filed.
- **Publishing tags to sinks** (Obsidian front-matter `tags:`, Notion multi-select). A natural follow-up, but it adds a Python reader, a `CONSUMED_SIDECAR_KEYS` entry and a golden fixture. File it separately if wanted.
- **Automatic or suggested tags.** AI5's NO-GO applies.
- **Tag colours.** The workflow dots already use the curated tonal set. A second colour channel in the list needs a design decision first.

## Gate: FEAT22

[FEAT22](./FEAT22.md) (EPIC4, subtract before adding) is pruning secondary Library surfaces by measured use. Before building, the pickup session confirms with the owner that this task still stands after FEAT22's day-15 count. A Smart folders surface that FEAT22 marks Experimental or deletes removes the premise of point 5. Ask; do not decide alone.

## Acceptance

- `MeetingMetaSidecar.withTags` tests: add, trim, de-duplicate case-insensitively keeping the first spelling, remove the key when emptied, keep every other key (including `user_title`) untouched, and refuse to rewrite an unreadable sidecar.
- A test that re-summarize and Reprocess leave `tags` in place, mirroring PIPE55's `user_title` pin.
- `MeetingFilterEngine` tests: the tag chip matches case-insensitively, combines with the other chips, and `refining` composes a base tag with a live one (live wins, as for the other chips).
- A decode test: a saved search persisted before this change (no `tag` key) loads, and its filter equals the original.
- A golden sidecar shape with `tags` added under `daemon/Tests/MeetingPipeTests/Fixtures/meta-contract/` and verified by `MetaContractFixtureTests`. `test_workflow_overlay.py` stays green reading it through `apply_overrides`, which shows the Python side ignores the key.
- `bash scripts/ci-local.sh all` green, including `swift test` and `python3 scripts/truth_fences.py`, with the new tests counted in the commit message.
- An owner eyeball (owner-verify, simple): tag two meetings from different workflows "client-x", filter by the Tag chip, save it as a Smart folder, and confirm the rail count is 2.
