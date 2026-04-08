# Context-Collapsed Diff Mode with Adjustable Context and Smart Scope Detection

## Overview

Add a new "context-collapsed" view mode (`c` key) that hides unchanged context lines far from any diff hunk, replacing them with "⋯ N unchanged lines" placeholders. `+`/`-` keys expand or shrink context. A `--context-collapsed` flag and `--hunk-context N` flag control startup behavior.

Smart scope detection: when a hunk is inside a recognizable function/class/block and the full scope fits within 2x the context size, the entire function body is shown rather than just the N-line window. This is language-agnostic — uses indentation heuristics to find scope headers (lines at lower indent matching declaration patterns). This is always active when context-collapsed mode is on, providing the most informative view.

This is orthogonal to the existing `v` (collapsed-diff) mode.

## Context

- Files involved:
  - `app/ui/contextcollapsed.go` — new file: visibility helpers, scope detection, render, toggle
  - `app/ui/model.go` — new state fields, ModelConfig
  - `app/ui/diffnav.go` — skip context-hidden lines in cursor/viewport sync
  - `app/keymap/keymap.go` — 3 new actions
  - `app/ui/view.go` — status bar icon
  - `app/main.go` — CLI flags
  - `site/docs.html`, `README.md`, `.claude-plugin/skills/revdiff/references/usage.md` — docs
- Related patterns: `isCollapsedHidden` / `adjustCursorIfHidden` in `collapsed.go`; `cursorViewportY` in `annotate.go`; `statusModeIcons` in `view.go`
- Dependencies: none new

## Development Approach

- **Testing approach**: Regular (code first, then tests)
- Complete each task fully before moving to the next
- **CRITICAL: every task MUST include new/updated tests**
- **CRITICAL: all tests must pass before starting next task**

## Implementation Steps

### Task 1: State fields and keymap actions

**Files:**
- Modify: `app/ui/model.go`
- Modify: `app/keymap/keymap.go`

- [ ] Add `contextCollapsed bool` and `hunkContext int` (default 3) fields to `Model` struct
- [ ] Add `ContextCollapsed bool` and `HunkContext int` to `ModelConfig`; wire into `NewModel` (clamp HunkContext < 1 to 1)
- [ ] Add `ActionToggleContextCollapsed`, `ActionMoreContext`, `ActionLessContext` constants to keymap
- [ ] Add to `validActions`, `defaultDescriptions` (section "View"), and `defaultBindings` (`c` / `+` / `-`)
- [ ] Wire `ActionToggleContextCollapsed` into `handleViewToggle`; wire `ActionMoreContext` / `ActionLessContext` into `handleKey` (separate from handleViewToggle since they re-render without focus gating)
- [ ] Write tests: keymap default bindings, handleKey routing for `+`/`-`/`c`
- [ ] run `make test` — must pass before task 2

### Task 2: Visibility helpers and smart scope detection

**Files:**
- Create: `app/ui/contextcollapsed.go`

- [ ] `buildContextVisibleSet() map[int]bool` — core function; returns set of line indices that should be visible; called once per render pass
  - Mark all changed (add/remove) lines and ChangeDivider lines as visible
  - Expand N lines before and after each changed region (hunkContext window)
  - For each changed region, call `findScopeHeader` to detect enclosing function
  - If scope header found and (lastChangedIdx - scopeHeaderIdx) <= 2*hunkContext: expand visible set to include all lines from scopeHeaderIdx to lastChangedIdx (full function body); scope detection uses DiffLine.Content (no +/- prefix per CLAUDE.md)
- [ ] `findScopeHeader(lines []diff.DiffLine, hunkStart int) (headerIdx int, found bool)` — scans backward from hunkStart; finds the nearest line whose content has strictly less leading whitespace than the average indent of the hunk and that matches a declaration pattern (line ends with `{` or `:`, or contains common keywords: `func `, `def `, `function `, `class `, `fn `, `pub `, `private `, `protected `, `async `); stops at a ChangeDivider or file start
- [ ] `isContextHidden(idx int, visible map[int]bool) bool` — returns true when contextCollapsed and idx not in visible set
- [ ] `contextHiddenSpans(before int, visible map[int]bool) int` — counts contiguous hidden spans before index (each span renders as 1 placeholder row)
- [ ] `adjustCursorIfContextHidden(visible map[int]bool)` — moves cursor to nearest visible non-divider line when mode is toggled on
- [ ] `toggleContextCollapsedMode()` — flips contextCollapsed, adjusts cursor, re-renders viewport
- [ ] `adjustHunkContext(delta int)` — increments/decrements hunkContext (clamped 0–50), re-renders viewport
- [ ] Write tests: `buildContextVisibleSet` edge cases (hunk at file start/end, adjacent hunks, zero context, scope fits vs. doesn't fit); `findScopeHeader` for Go/Python/JS-style signatures and no-match cases
- [ ] run `make test` — must pass before task 3

### Task 3: Render function

**Files:**
- Modify: `app/ui/contextcollapsed.go`
- Modify: `app/ui/diffview.go`

- [ ] `renderContextCollapsedDiff() string` — walks diffLines using `buildContextVisibleSet()`; for each contiguous span of hidden lines emits one `⋯ N unchanged lines` placeholder (divider style, muted text); for visible lines dispatches to `renderDiffLine`; also respects `m.collapsed.enabled` to skip removed lines (reuses `isCollapsedHidden`) so both modes can compose
- [ ] The placeholder line is not a cursor stop (skip in cursor movement)
- [ ] Update `renderDiff()` dispatch: when `m.contextCollapsed`, call `renderContextCollapsedDiff()` (before the `m.collapsed.enabled` branch)
- [ ] Write tests: render output contains `⋯` placeholder; correct visible line count; scope-expanded function visible; adjacent hunks with shared context handled correctly; `--no-colors` mode placeholder still visible
- [ ] run `make test` — must pass before task 4

### Task 4: Navigation and viewport sync

**Files:**
- Modify: `app/ui/diffnav.go`
- Modify: `app/ui/annotate.go` (cursorViewportY)

- [ ] Update `moveDiffCursorDown` / `moveDiffCursorUp` / `moveDiffCursorToEnd` to also skip lines where `isContextHidden(i, visible)` is true (pass precomputed visible set alongside the existing `isCollapsedHidden` check)
- [ ] Update `cursorViewportY` to count each contiguous hidden span as 1 row (placeholder) instead of counting individual hidden lines; use `contextHiddenSpans` helper
- [ ] Update `realignSearchCursor` to skip context-hidden lines
- [ ] Wire `adjustCursorIfContextHidden` in `toggleContextCollapsedMode`
- [ ] Write tests: cursor skips hidden lines on j/k; hunk nav `[`/`]` lands on visible lines in context-collapsed mode; page up/down accounts for collapsed spans
- [ ] run `make test` — must pass before task 5

### Task 5: Status bar icon and help text

**Files:**
- Modify: `app/ui/view.go`

- [ ] Add `{"≡", m.contextCollapsed}` entry to the indicators slice in `statusModeIcons()` (active = StatusFg, inactive = Muted, raw ANSI, consistent with other icons)
- [ ] When context-collapsed is active, append context count inline: `≡3` (raw ANSI sequences, no lipgloss inline)
- [ ] Write tests: `statusModeIcons` includes `≡` when contextCollapsed true; includes count digit; uses correct color codes
- [ ] run `make test` — must pass before task 6

### Task 6: CLI flags and config

**Files:**
- Modify: `app/main.go`

- [ ] Add `ContextCollapsed bool` flag (`--context-collapsed`, ini-name `context-collapsed`, env `REVDIFF_CONTEXT_COLLAPSED`)
- [ ] Add `HunkContext int` flag (`--hunk-context`, ini-name `hunk-context`, env `REVDIFF_HUNK_CONTEXT`, default `3`)
- [ ] Pass both to `ModelConfig` in `run()`
- [ ] Write tests: flag parsing correctly sets ContextCollapsed and HunkContext in ModelConfig
- [ ] run `make test` — must pass before task 7

### Task 7: Verify acceptance criteria

- [ ] `make test` — full test suite passes
- [ ] `make lint` — no lint errors
- [ ] `make build` — binary builds

### Task 8: Update documentation

- [ ] Update `README.md` — add `--context-collapsed` / `--hunk-context` flags, `c` / `+` / `-` keybindings, and a note about smart scope detection
- [ ] Update `site/docs.html` — same additions (keep in sync with README per CLAUDE.md)
- [ ] Update `.claude-plugin/skills/revdiff/references/usage.md` — add keybindings and flags
- [ ] Move this plan to `docs/plans/completed/`
