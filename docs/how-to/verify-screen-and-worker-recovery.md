# Verify screen reads and browser REPL recovery

Use these focused checks when a pane shows a discarded prompt or the first
`browser_repl` call after an idle exit fails. Both fixes are in upstream
[`e68608dba`](https://github.com/openwong2kim/wmux/commit/e68608dbaf33239ad152009c8e042918e678d0db),
the source revision for this fork's December 13, 2026 checkpoint. The earlier
[`v4.19.0` release](https://github.com/openwong2kim/wmux/releases/tag/v4.19.0)
predates both fixes.

## Run the focused checks

Use PowerShell at the repository root with dependencies installed. Start in
a fresh shell with no terminal core override. Run the files serially so
other runners do not compete with the worker recovery test.

```powershell
$readers = @(
  'src/daemon/__tests__/AwaitingScreenVerifier.test.ts'
  'src/daemon/__tests__/queuedSessionText.test.ts'
  'src/daemon/__tests__/queuedSessionText.floodHold.test.ts'
)
node node_modules/vitest/vitest.mjs run --maxWorkers=1 @readers src/mcp/browser-repl/__tests__/browserRepl.idleExit.test.ts
node node_modules/vitest/vitest.mjs run --maxWorkers=1 src/mcp/browser-repl/__tests__/browserRepl.runner.os.test.ts -t 'recovers from a worker that died between runs'
```

To exercise the same screen reads with the Rust core, build it from this
checkout. After a successful build, point the tests at the new loader in
the same shell.

```powershell
npm run build:terminal-core
$env:WMUX_TERMINAL_CORE_MODULE = (Resolve-Path 'core/wmux-term/dist/native-core/index.cjs').Path
try {
  node node_modules/vitest/vitest.mjs run --maxWorkers=1 @readers
} finally {
  Remove-Item Env:WMUX_TERMINAL_CORE_MODULE
}
```

## Interpret the results

Check the backend as well as the pass count. A `using node backend` warning
is expected when the native module is absent. If it appears after setting
the override, verify the loader path before counting that run as Rust coverage.

- **Screen reads** ([#3764](https://github.com/openwong2kim/wmux/pull/3764)).
  Shrinking a pane and growing it back can scroll a prompt away without
  changing the final dimensions or byte count. A pane frame must reflect
  that resize history. Queued text reads use the current size and may still
  reuse the result. Clearing the ring invalidates both kinds of reads,
  including a held Fleet preview.
- **Worker recovery** ([#3788](https://github.com/openwong2kim/wmux/pull/3788)).
  An exit report can arrive while the runner still holds its slot. The
  controlled tests hold the slot open and check that only the replacement
  receives the next snippet, exactly once. The OS test uses a real child
  process and checks both `freshRuntime` and the previous exit code of 3.
  If the runner never closes, the session waits for the shorter of the run
  timeout and 10 seconds. In that case `This run did not start` means the
  snippet was never sent. The session does not replay dispatched snippets.

On Windows with Node 22.12.0, the first command passed 70 tests (66 reader
tests and four worker tests). The second passed the selected OS test and
filtered out 20 others. All 66 reader tests also passed with the rebuilt
Rust core. The [maintainer's Windows 11 check](https://github.com/openwong2kim/wmux/pull/3788#issuecomment-7657880164)
confirmed that the next run consistently started a fresh runtime.

These results cover the focused checks only. The [PR test plan](https://github.com/openwong2kim/wmux/pull/3788)
records the separate Git page failures and timeouts from the wider Windows run.
