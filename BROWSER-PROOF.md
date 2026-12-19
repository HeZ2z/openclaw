# Browser proof — #227584 fallback divider reason

## Revisions

- **Before**: `5a1bfc4820` (main without the fix; the Control UI divider behavior matches v2026.12.15). Worktree `.worktrees/proof-227584-before`.
- **After**: `2aec2fea0f488e7154db638650650b71a3783fdb` (PR #227584 head, includes the divider reasonLabel and channel-notice carry-through). Worktree `.worktrees/proof-227584`.

## Setup (both sides identical except the code revision)

- Real OpenClaw Gateway built/run from source with an isolated state dir, config path, workspace, HOME/XDG and loopback ports;
  real `GET /health` waited before use.
- Primary model `acp-opencode/opencode/deepseek-v4.1-flash-free` on the real built-in `acpx` harness
  (OpenCode CLI v2.0.24 installed; catalog discovered over ACP). Chat tool policy denies `exec` for the primary:
  `tools.byProvider["acp-opencode/opencode/deepseek-v4.1-flash-free"].deny = ["exec"]`.
  The harness tool-policy preflight refuses before any ACP turn child/model call.
- Backup model `proofbackup/backup-model` served by a deterministic loopback OpenAI-compatible endpoint (fake key),
  answering `Backup model answered this message.`.
- Turn ingress: `POST /hooks/wake` on the Gateway's real agent ingress with the isolated hook token, into the main
  session (`agent:main:main`). The same session is then opened in the Control UI in headless Chromium
  (`C:\Users\56385\AppData\Local\ms-playwright\chromium-1248\chrome-win64\chrome.exe`,
  isolated `browser-profile` under the proof run dir; `http://127.0.0.1:<port>/chat/main`), screenshot taken,
  page reloaded, screenshot taken again.
- Limitation (disclosed): the turn was not typed in the Control UI composer because Control UI-originated sends to
  an unconsented `acp-opencode` session are intercepted by the native-runtime restriction/consent flow before model
  fallback; the fallback path is reached via the Gateway's own hook ingress and observed in the Control UI for the
  same main session.

## Observed results

| | Before `5a1bfc4820` | After `2aec2fea0f` |
|---|---|---|
| Backup answer visible | `Backup model answered this message.` | same |
| Divider count | 1 | 1 |
| Divider text | `… → PROOFBACKUP/BACKUP-MODEL` / `Reason: unknown` | `… → PROOFBACKUP/BACKUP-MODEL` / `Reason: the harness cannot enforce this chat's tool restrictions` |
| Composer model selector | `opencode/deepseek-v4.1-flash-free · ACP Primary (OpenCode)` | same (primary retained, backup not selected) |
| After page reload | same single divider with `Reason: unknown` | same single divider with fixed reason |
| Raw internal diagnostic text in UI/transcript | none | none |
| Saved fallback notices in transcript | 1 | 1 |
| Transcript fallback reason | `unknown` | `the harness cannot enforce this chat's tool restrictions` |
| Gateway log | preflight refusal + fallback decision recorded, backup provider called | same |

Screenshots inspected visually:

- Before reloaded Control UI: `final/before/before-02-reloaded.png` and detail `final/before/before-03-detail.png` —
  shows the backup reply, the divider with `Reason: unknown`, and the primary model still selected in the composer.
- After first view: `final/after/after-01-session.png` — shows the backup reply, the divider with
  `Reason: the harness cannot enforce this chat's tool restrictions`, and the primary model still selected in the composer.
- After page reload: `final/after/after-02-reloaded.png` — same divider reason and primary selection after reload.

Note on the capture script's boolean summary: `run-proof-capture.mjs` emitted `allPassed: false` on the before run
only because its first page load raced the UI asset preparation (`before-01-session.png` captured
"Web app assets are being prepared. Try again shortly."); the reloaded state and the actual before/after screenshots
above are the proof. Its `modelSelectionShowsPrimary`/`backupNotSelectedInComposer` heuristic is also wrong for both
runs because it matched the full `composerAreaText` (which includes the transcript divider mentioning
`PROOFBACKUP`) and expected a selector-specific label string; direct inspection of the composer footer in all valid
screenshots shows the primary `opencode/deepseek-v4.1-flash-free · ACP Primary (OpenCode)` is still selected.

Raw evidence: `final/before/before-evidence.json`, `final/before/before-transcript-evidence.json`,
`final/after/after-evidence.json`, `final/after/after-transcript-evidence.json`, plus
`final/{before,after}/run/gateway.log`, `final/{before,after}/*-gateway-decision-lines.txt` and the fake API logs.
