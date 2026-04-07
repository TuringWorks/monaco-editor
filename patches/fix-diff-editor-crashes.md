# Diff Editor Crash Fixes

Patches for three confirmed bugs in `monaco-editor-core` (vscodeRef `86f5a62f`).
All three affect the diff editor widget and are tracked in:
- https://github.com/microsoft/monaco-editor/issues/4779  (Bug 1 — confirmed crash)
- https://github.com/microsoft/monaco-editor/issues/4659  (related memory leak)

Applied via `patch-package` in consuming projects.
Upstream fix targets: `microsoft/vscode` TypeScript sources listed per bug below.

---

## Bug 1 — Fatal crash when switching from diff view to editor view

**File:** `esm/vs/editor/browser/widget/diffEditor/diffEditorWidget.js`
**VS Code source:** `src/vs/editor/browser/widget/diffEditor/diffEditorWidget.ts`

### Problem A (lines 238-242)
When the caller disposes a `TextModel` before calling `setModel(null)`, the
`onWillDispose` listener fires `BugIndicatingError` which propagates as an
uncaught error and crashes the editor. Exact error from issue #4779:

```
Uncaught Error: TextModel got disposed before DiffEditorWidget model got reset
```

**Fix:** Remove the `BugIndicatingError` — just call `setModel(null)` to recover
gracefully. The error was being thrown before the recovery action anyway.

### Problem B (lines 320-324)
`setTimeout(0)` defers disposal of the old model ref until after all I/O
callbacks, leaving a wider window where a stale ref can be accessed by
in-flight async operations or DOM event handlers.

**Fix:** Replace `setTimeout(0)` with `queueMicrotask()`, which runs before the
next render frame and tightens the cleanup window significantly.

---

## Bug 2 — Crash on large diffs (worker OOM / buffer exhaustion)

### Problem A — `diffProviderFactoryService.js` line 109
**VS Code source:** `src/vs/editor/browser/widget/diffEditor/diffProviderFactoryService.ts`

When the editor web worker returns `null` (OOM, crash, or message timeout —
common with very large files), the code throws:
```
Error: no diff result available
```

**Fix:** Return `{ quitEarly: true, changes: [], identical: false, moves: [] }`
instead of throwing. The editor already handles `quitEarly` gracefully by
showing a partial diff and retrying on the next content change.

### Problem B — `diffEditorViewModel.js` async autorun
**VS Code source:** `src/vs/editor/browser/widget/diffEditor/diffEditorViewModel.ts`

The diff recomputation runs as an `async` callback inside `autorunWithStore`,
which does not await the returned Promise. Any thrown error from `computeDiff`
becomes an **unhandled promise rejection** that crashes the browser tab.

Additionally, when models are disposed mid-flight (user switches away while a
large diff is computing), `isDiffUpToDate` is left `false` permanently, causing
the progress spinner to hang forever.

**Fix:**
- Wrap the entire async body in `try/catch` → errors go to `onUnexpectedError`
  (logged, not fatal). Add missing `import { onUnexpectedError }`.
- When models are disposed mid-flight → reset `_diff` to `undefined` and
  `isDiffUpToDate` to `true` so the editor reaches a stable idle state.

---

## Bug 3 — Out-of-bounds model access on stale diff state

**File:** `esm/vs/editor/browser/widget/diffEditor/components/diffEditorViewZones/diffEditorViewZones.js`
**VS Code source:** `src/vs/editor/browser/widget/diffEditor/components/diffEditorViewZones/diffEditorViewZones.ts`

### Problem
When an edit arrives while a large diff is being rendered, the line ranges in
the cached diff can reference lines that no longer exist in the model. Two
mid-loop early-return guards existed (lines 147-151 and 174-176) but fired
**after** the `origViewZones`/`modViewZones` arrays were partially populated,
leaving the editor in an inconsistent visual state.

In inline mode (`!renderSideBySide`), the partial loop also causes
`lineBreakDataIdx` to desync from the `alignmentsVal` iterator in the second
rendering pass, which can produce wrong line heights or missing view zones.

### Fix
Add a single pre-flight bounds check that validates **all** alignment ranges
before either rendering loop starts. If any range is stale, return immediately
with empty zone arrays so no partial state is committed. The second guard (for
side-by-side mode) is retained but its comment is clarified.
