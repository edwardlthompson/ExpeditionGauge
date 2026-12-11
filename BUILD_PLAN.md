# Build Plan

<!-- remaining-tally -->
**Remaining:** (tally on next sync)
<!-- /remaining-tally -->

Live board. Canonical shape: agent-project-bootstrap `BUILD_PLAN_TEMPLATE.md`.
Finished work: [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md).

**Who:** `AGENT` code · `HUMAN` person · `ADB` device · `AUTO` CI/scripts
**Venue (AGENT only):** `[LOCAL]` This Computer · `[CLOUD]` Cursor Cloud
**State:** 🔲 open · ✅ done · ❌ blocked

Format: `🔲 [AGENT][LOCAL] Short task — scope: path/prefix`.

### Open PRs (synced)

> Auto-managed. Do not hand-edit inside the markers.

<!-- open-prs-sync:begin -->
_No open Dependabot or Release Please PRs._
<!-- open-prs-sync:end -->

### Template gaps (synced)

> Auto-managed. Do not hand-edit inside the markers.

<!-- template-gaps-sync:begin -->
_No template gaps._
<!-- template-gaps-sync:end -->

### Local agent (This Computer)

Standing queue for This Computer. Rows: `🔲 [AGENT][LOCAL] … — scope: path`.

<!-- local-agent-lane:begin -->
_No local agent items._
<!-- local-agent-lane:end -->

### Cloud agent (Cursor Cloud)

Standing queue for Cursor Cloud. Rows: `🔲 [AGENT][CLOUD] … — scope: path`.

<!-- cloud-agent-lane:begin -->
_No cloud agent items._
<!-- cloud-agent-lane:end -->

## Child Repo Playbook

### Sprint News — News Bot follow-ups

<!-- parallel_exception: independent news follow-ups; run sequentially -->

1. 🔲 [AGENT] Bump Compose BOM 2026.06.01 → 2026.11.01 (Compose 1.13 / Material3 1.5.0; needs Kotlin 2.2+ and compileSdk 37.1, check AGP) and fix Slider/RangeSlider call sites (`onValueChange` now required); fix 4 Slider/RangeSlider file(s) — scope: examples/android/ (news P2, 2026-11-19) https://developer.android.com/blog/posts/jetpack-compose-november-2026-release
2. 🔲 [AGENT] Bump the Gradle wrapper 9.6.1 → 9.9.2 and commit the regenerated wrapper jar and distributionSha256Sum (4 High security fixes: SFTP host keys, snapshot dependency verification, TestKit temp dir, daemon registry, also gets the 9.9.1 Critical version-catalog fix) — scope: examples/android/gradle/wrapper/ (news P2, 2026-11-20) https://docs.gradle.org/9.9.2/release-notes.html
3. 🔲 [AGENT] Bump the Gradle wrapper 9.9.3 → 9.9.4 and commit the regenerated wrapper jar and distributionSha256Sum (Critical Kotlin DSL plugin-accessor code injection, High includeModule regex filter; supersedes the open 9.9.2/8.14.8 wrapper row) — scope: examples/android (news P1, 2026-12-11) https://docs.gradle.org/9.9.4/release-notes.html


## Archive

Older sprints: [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md).

## Preserved source board

Quoted so no prior task is lost. Prefer the lanes above; do not invent work.

<details>
<summary>Previous board</summary>

# ExpeditionGauge — BUILD_PLAN

**Agent rule:** Finish all [AGENT] **Sequential** rows before **Parallel** dispatch. Shared schema/types stay Sequential-only. Details: [`docs/PARALLEL_AGENT_SCOPES.md`](docs/PARALLEL_AGENT_SCOPES.md), `scripts/plan-parallel-dispatch.sh`.

## Current state

- Android app: [`examples/android/`](examples/android/) · `dev.foss.expeditiongauge` · **v2.19.0** (2026-08-29).
- **Shipped:** through **v2.19.0** (privacy backup, Relive, offline maps). Audit 2026-07-29 archived.
- **Next:** no open BUILD_PLAN `[AGENT]`/`[ADB]` rows. AA Customize launcher confirm stays in `HUMAN_BACKLOG.md` (not a plan row).
- **Audit 2026-07-29:** gates green; Dependabot zero open Critical/High; CodeQL/CI/Security green on main; AGP/Kotlin automerge held (KB-026).
- **Dev device:** OnePlus 13 · serial `8bf09993` (primary); OP12 `b5214fc6` alternate — [`docs/DEV_DEVICE.md`](docs/DEV_DEVICE.md).

---

## Plan persistence

| File | Purpose |
|------|---------|
| [`BUILD_PLAN.md`](BUILD_PLAN.md) | Active board — **edit here only** |
| [`project.config.json`](project.config.json) | Sprint toggles, release repo |
| [`docs/START_HERE.md`](docs/START_HERE.md) | Agent cold-start |
After Cursor reopen: `pwsh scripts/expedition/resume-agent.ps1`. CI: `verify-plan-persisted.ps1`.

---

## Automation-first: zero `[HUMAN]` rows

Numbered rows use `[AGENT]`, `[AUTO]`, or `[ADB]` only. Human gates (gh auth, physical AA head unit) are **blockers**, not plan rows — see `ensure-gh-auth.ps1`, `adb-wait-device.ps1`, [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md).

Script catalog: [`scripts/expedition/`](scripts/expedition/) · toggles: `project.config.json` → `sprints.*` (all waves through 27 enabled).

---

## Sprint 0 — Template Customization + Plan Materialization

<!-- parallel_exception: archived -->
> Archived @ 2026-06-30 → [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md).

## Sprint 1 — Foundation + ADR

<!-- parallel_exception: archived -->
> Archived @ 2026-06-30 → [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md).

---

## Architecture decision (ADR-0001)

**Accepted ADRs:** 0001–0013 (incl. 0010 AA grid, 0011 offline tiles, **0013 screen-stable IMU remap**).

| Layer | Choice |
|-------|--------|
| UI | Jetpack Compose + Canvas; MapLibre playback map (`maplibre-compose:0.13.1` pinned) |
| State | ViewModels + DataStore; Room sessions |
| Sensors | `TelemetryBus` — single fusion pipeline |
| BLE | `BleConnectionBudget` caps concurrent GATT |
| Privacy | Local default; live telemetry opt-in P2P; `allowBackup=false` |
| FOSS | No Play Services / Firebase in APK |
Deep dives: [`docs/design/`](docs/design/) · [`docs/adr/`](docs/adr/) · [`docs/features/`](docs/features/).

---

## Archived sprints

| Range | Version | Archive |
|-------|---------|---------|
| 0–8 | v1 core | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| 9–17b | v1.1–v1.2 polish | same |
| 18–19 | v2.0–v2.1 live | same |
| 19b–21 | v2.1.1–v2.3 insets / orientation / AA | same |
| 22–27 | v2.4–v2.9 Relive wave | same |
| Audit 2026-06-30 | post v2.9.0 hardening | same |
| Audit 2026-06-30 | v2.12 readiness (M-001–M-002) | same |
| Audit 2026-06-30 | v2.13 risks sprint (B-001–B-003) | same |
| Audit 2026-07-04 | post v2.13.0 hardening (A-001–A-002) | same — archived @ pending push |
| Audit 2026-07-09 | tooling + Dependabot lockfile (A-001–A-003) | same |
| Audit 2026-07-09 evening | inclinometer landscape ADR-0013 (A-001–A-004) | same |
| Audit 2026-07-12 | MSYS paths + multi-strict + stack sync (A-001–A-004) | same |
| Dashboard HUD v2 | v2.10.0 G-trail, drawer, storage loop | same |
| AA HU UX + ADB trim | v2.17.0 Surface HUD + DHU M-003; M-004 dropped | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| Audit 2026-07-19 | post v2.17 docs/release hygiene (A-001–A-005) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| Bootstrap alignment 0.15.1 | template tooling (S0–S4 + R2 N/A) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| Sprint 28–30 / v2.18.0 | Sensor links, TPMS QR, alert TTS, AA mute, OBD DTC footer | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| Audit 2026-07-29 | post v2.18.0 hygiene + DTC rescan (A-001–A-005) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| Hotfix v2.18.11 | AA HDG GNSS course (H-001–H-003) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| Hotfix v2.18.12 | OBD DTC scan on connect (H-001–H-003) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| Sprint 31 | Golden Path catch-up (template v1.0.0) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| Sprint 32 AGENT/AUTO | `/allideas` product backlog (116 AGENT rows) | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
| Sprint 32 ADB leftover | DHU / crash-review / HUD / inclinometer landscape | [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md) |
---

## Active board

> **v2.19.0** folded from `[Unreleased]` @ `/push` (2026-08-29).
> **Hotfix v2.18.12** archived in COMPLETED_TASKS.md @ `/ship`.
> **Sprint 31** archived in COMPLETED_TASKS.md @ `/build`.
> **Sprint 32** AGENT/AUTO archived in COMPLETED_TASKS.md @ `/cleanup`.
> **Sprint 32** leftover ADB archived in COMPLETED_TASKS.md @ OP13 (`8bf09993`).

## Child Repo Playbook

### Sprint 31 — Golden Path catch-up (template v1.0.0)

<!-- parallel_exception: archived -->
> Archived @ 2026-08-29 → [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md).

### Sprint 32 — Product backlog (`/allideas`)

<!-- parallel_exception: archived -->
> Archived @ 2026-08-29 → [`COMPLETED_TASKS.md`](COMPLETED_TASKS.md).

Do **not** copy template `examples/` over the app.

---

## Key paths

| Area | Path |
|------|------|
| Entry | `MainActivity.kt`, `ui/ExpeditionGaugeApp.kt` |
| Fusion / recording | `fusion/`, `recording/`, `playback/` |
| Relive (22–27) | `media/`, `export/`, `flyover/`, `share/` |
| Layout | `ui/layout/InsetAwareScaffold.kt` |
| ADB smokes | `scripts/expedition/adb-smoke.ps1`, `adb-scenarios/relive.ps1`, `adb-scenarios/aa-inclinometer.ps1`, `adb-scenarios/sprint32-quality.ps1` |
---

### Critique

**Strengths:** Single `TelemetryBus`; opt-in sprint toggles; Relive wave sequenced media → elevation → export → 3D → share.

**Risks (mitigated):**

| Risk | Mitigation |
|------|------------|
| MapLibre API drift | Pin `maplibre-compose:0.13.1`; [`docs/design/maplibre-3d-terrain.md`](docs/design/maplibre-3d-terrain.md) |
| AGP/Kotlin Dependabot | Automerge skips `com.android.*` / `org.jetbrains.kotlin.*` (KB-026) |
| Multi-BLE OEM variance | `BleConnectionBudget`; reconnect backoff in `ble/` |
| 3D flyover thermal | WorkManager + `FlyoverThermalGuard.kt`; clip/frame caps |
| Nav inset double-padding | `InsetAwareScaffold.kt` — one scaffold owner per route |
| Session backup leakage | `allowBackup=false`; local-only default |
| AGP Netty CVE noise | `.trivyignore` scoped to lockfile; revisit on AGP bump |
| AGP BouncyCastle lockfile pins | `testImplementation` bcprov 1.85 + `.trivyignore` AGP 1.79 CVEs (KB-015); do not global `force` |
| Large uncommitted feature drift | Commit after ADB; split inclinometer vs cursor infra commits |
| Hooks broken mid-migration | `.py` hooks + `hooks.json` committed together; smoke via `check-cursor-hooks --smoke` |
| Agent doc drift reintroduces `.sh` | `check_cursor_integrations` gate on `.cursor/` agent surfaces |
| Inclinometer AA alert audio routing | Red frame on AA tile; phone audio may not route — [`ANDROID_AUTO.md`](docs/help/ANDROID_AUTO.md) |
| Inclinometer landscape after portrait Zero | ADR-0013 `SensorAxisRemap` before Madgwick; Activity `Display.rotation` authoritative — [`.cursor/rules/inclinometer-rotation.mdc`](.cursor/rules/inclinometer-rotation.mdc) |
| 2006 Expedition `0111` is plate, not APP | Discover `0149`/`014A`/`014B` then Ford Mode 22; logcat `throttlePid=` (KB-035) |
| DHU “Waiting for phone…” after sideload | Keep `adb root` until HU server is up; do not unroot then force-stop AA (KB-036) |
| JAVA_HOME unset / WSL bash (F-001) | Prefer Git Bash in `agent-run.py`; set `JAVA_HOME` to JDK 17 — [`DEV_DEVICE.md`](docs/DEV_DEVICE.md) |
| Dependabot gradle without lockfile (F-002) | Regenerate `app/gradle.lockfile` on bump PRs; see SECURITY_TRIAGE |
| weekly-health red on every push | Push stub job; full health on schedule/dispatch only |
**Boarded:** Custom Canvas AA, AAOS APK, live record graphs, and offline tile cache shipped in Sprint 32 / v2.19.0. Non-plan leftover: [`HUMAN_BACKLOG.md`](HUMAN_BACKLOG.md).

---

## Approval gate (automated)

Bootstrap complete (2026-06-30). All `project.config.json` sprint toggles through `v2_sharing_polish` are **on** and shipped.

After new rows: Agent Mode + `python3 scripts/agent-run.py watch-agent-gates --once --autofix` per [AGENT] step; `resume-agent.ps1` after Cursor reopen.

</details>
