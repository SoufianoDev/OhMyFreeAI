# Task Plan: OhMyFreeAI Foundation

## Goal

Establish the verified architectural, repository, developer-tooling, and application foundations for OhMyFreeAI while preserving the free-only Colab + llama.cpp + local Gateway + OpenCode proof path.

## Next Step

**Latest verified repository checkpoint — 2026-12-01 14:32 UTC:**

- Requested historical Root CI [#42419106009](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42419106009) is `completed/success` on `foundation/bootstrap`, exact commit `f5396ee592b9b9756779f67aeabd6d7167520c40`. Ubuntu `128543483467` and Windows `128543483323` passed all 18 returned step objects; complete logs (32,250 and 33,346 characters) were inspected without failure markers.
- Latest exact-head Root CI is [#46668060682, run 498](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/46668060682) on `a06de8472d551faa8b908684a0b13807adbdf6a9`. Ubuntu `142715371765` and Windows `142715371267` both completed successfully, 2/2. Python passed 27/27 on both; Ubuntu race detection passed; Windows skipped only the Linux-specific race step; the 48-file Markdown link check passed on both. Full logs (38,123 and 36,878 characters) were inspected with no failure markers.
- Previous code/test Root CI [#45413656706, run 497](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/45413656706) remains green on `8b498f4`. No application source or tests changed between that code/test head and the planning checkpoint.
- Latest Wails proof [#43975095477](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43975095477) passed 2/2 on `f009035`: Linux native build/CLI/Xvfb WebView bridge/database reopen passed; Windows native build/CLI passed but Windows GUI/WebView2 was not launched. Linux distro matrix [#43975095377](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43975095377) passed 8/8 in containers/Xvfb; SQLite driver evaluation [#43975095316](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43975095316) passed 4/4.
- CI does not certify the WebKit sandbox: `DESKTOP_BUILD.md` documents that the Xvfb CI child process disables it because hosted/container runners cannot create the required network namespace. Real-host Linux sandbox and Windows WebView2 qualification remain open.
- Branch HEAD at the tested checkpoint was `a06de8472d551faa8b908684a0b13807adbdf6a9`. Compare from `8b498f4` reports 12 commits ahead / 0 behind; only `progress.md` and `task_plan.md` changed. Compare from Wails/distro code head `f009035` to `8b498f4` reports only workflow, planning/architecture docs, developer scripts and documentation/host-runbook tests; no runtime source changed. Compare with `main`: 1002 ahead / 0 behind.
- Re-reviewed StoreController and all 16 tests, Wails composition root, AppService, config, backup and archive-publication drain test. The requested Controller integration is complete; no duplicate implementation is needed.
- No local test or real-host test was run in this connector-only execution. No desktop host, self-hosted runner or live Google Colab Free runtime is attached.

**Next release gate — real-host qualification:**

1. Run the Linux procedure in a normal logged-in GNOME/Wayland session with the WebKit sandbox enabled; capture actual WebKit process namespaces and Seccomp evidence.
2. Run Restore/Journal/NoReplace tests on the actual application-state filesystem and preserve artifacts on failure/interruption.
3. Run Windows qualification as a normal user with WebView2, fixed local NTFS, persistent ACLs, two GUI launches and actual state-volume tests.
4. Only after both host/provider gates pass, continue packaging/upgrade/uninstall safety, bounded-ledger export/retention before the 256-record / 1 MiB cap, and live Google Colab Free/model/SSE policy revalidation.

The procedures are in [`DESKTOP_BUILD.md`](../../docs/architecture/DESKTOP_BUILD.md). This execution has no attached logged-in Linux or Windows desktop, self-hosted runner or live Google Colab Free runtime. No real-host, WebKit sandbox, WebView2, actual filesystem-provider or live Colab/model/SSE test was run or claimed. GitHub Actions/Xvfb/container checks do not certify these properties.

**Safety status:** Existing Restore journal/transaction/recovery components remain isolated and unwired. No new Durable Restore Journal integration, startup recovery, Wails/GUI/CLI Restore entry point or Restore UI was started. Restore remains disabled until both host/provider gates pass. Do not infer release readiness from green CI or proceed past the host/provider gate. Do not merge the development branch wholesale into `main`.

## 2026-11-20 scheduled follow-up — historical CI and StoreController recheck

- Rechecked historical Root CI `42419106009` on `f5396ee`: Ubuntu and Windows both completed successfully; all 18 steps per job passed and both logs were inspected.
- Confirmed the previously pending run `44548049922` later completed successfully on Ubuntu and Windows.
- Verified exact branch-head Root CI `44688671452` on `3fbe081`: 2/2 jobs passed; Python 27/27 on both; Ubuntu race passed; Windows skipped only the Linux-specific race step. Both full logs and job step lists were inspected.
- Re-reviewed StoreController and all 16 tests, Wails composition root, AppService, configuration repository, backup lease and archive-publication drain test. The requested integration stage is complete; no duplicate implementation was added.
- No application source changed. Current branch is 979 ahead / 0 behind `main`; no open PRs or active Actions runs were present at the check.
- Real Linux WebKit sandbox and Windows WebView2/NTFS/ACL host qualification remains blocked because no desktop hosts are attached. No live Colab Free runtime is attached either. No result is inferred from GitHub CI.
- Restore remains disabled and unwired to Wails, GUI, CLI and startup recovery. No merge, force-push or main modification occurred.

### 2026-11-20 scheduled follow-up — host runbook safety correction verified

- Corrected the Linux EXIT handler and Windows `finally` cleanup so failed/interrupted host qualification preserves the disposable directory and any remaining journal/rollback/quarantine evidence.
- Added an explicit Windows `$LASTEXITCODE` check after the native Go filesystem tests, preventing GUI launch from proceeding after a failed test command.
- Added four static regression tests in `tests/test_host_qualification.py` for failure preservation, explicit Linux evidence acknowledgement, and Windows native exit-code handling.
- Exact-head CI [44687796181](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/44687796181) completed successfully on `47ae9ce`: Ubuntu and Windows **2/2**; Python **27/27** on both; Ubuntu race detector passed; Windows skipped only the Linux-only race step. Both full job logs and step lists were inspected.
- The subsequent documentation-only planning checkpoint `c74ebe3` also passed exact-head Root CI [44688176145](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/44688176145): Ubuntu job `136127408311` and Windows job `136127408635` both succeeded (2/2). Python passed 27/27 on each; Ubuntu race detection passed; Windows skipped only the Linux-specific race step. Both full logs were inspected.
- The runbook fix is verified by CI only. No real desktop host is attached, so Linux WebKit sandbox, Windows WebView2, actual state-filesystem/provider and host Restore results remain outstanding.
- Next action is to run the corrected Linux host procedure, then Windows host qualification. Restore remains disabled/unwired; no merge or main modification occurred.

### 2026-11-19 scheduled follow-up — exact branch-head CI and StoreController review

- Rechecked the requested historical workflow and inspected both Ubuntu/Windows job logs and step summaries.
- Rechecked the current branch ref, main ref, latest Root CI runs, active workflow statuses, and open pull requests.
- Diagnosed the three failed documentation-tooling CI runs and confirmed their fixes on three subsequent successful exact-head runs.
- Re-read StoreController, all 16 controller tests, Wails composition root, AppService, configuration repository, backup implementation and archive publication/drain test.
- Confirmed the only remaining immediate blocker is real Linux/Windows host qualification. No host result is inferred from GitHub CI.
- No production code changed; Restore remains disabled/unwired; no merge, force-push or main modification occurred.

Older dated sections below are historical checkpoints. This current status supersedes earlier statements that StoreController integration or the transaction/recovery executors were still missing.

### 2026-11-17 scheduled follow-up

- Rechecked the requested historical Root CI [#42419106009](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42419106009) on `f5396ee592b9b9756779f67aeabd6d7167520c40`: Ubuntu and Windows both completed successfully, with all 18 reported steps successful in each job.
- Rechecked the current docs/tooling head `0a542ec3511d3c722b4b51ef449873e0f0ad177a`: Root CI [#44036490984](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/44036490984) passed Ubuntu and Windows 2/2. The full 16-job production-code matrix remains attributed to parent code/test head `f0090357767bfad20ffa452ba1289e9d47556dfa`, as listed above.
- Re-reviewed StoreController, its 16 tests, Wails composition root, AppService, CLI backup composition and archive publication lease test. This integration stage is complete; no duplicate code was added.
- The next gate is real-host qualification (Linux WebKit sandbox enabled, Windows WebView2, actual state-directory filesystem/provider), plus packaging/uninstall and bounded-ledger export/retention. This GitHub-only execution has no attached desktop host or live Colab Free runtime, so those checks remain open and are not inferred from CI.
- No production code changed and no CI was launched in this follow-up. Restore remains disabled and unwired; `main` remains untouched.

### 2026-11-18 scheduled follow-up

- Re-read the active plan pointer, full task plan/progress, Restore lifecycle/executor architecture, desktop build contract, transaction/recovery executors, Wails composition root, AppService, CI workflow definitions and current branch tree.
- Current branch tip is `a8aa38899d01f7f7b057964f1e5bd646e419e7f2`; comparing it with the previous recorded tip `82b8251efcac05297e293814b308b773113b1f0b` shows only two documentation commits touching `task_plan.md` and `progress.md`. No production-code change followed `f009035`.
- `main` remains `a1b12fbe5dd854c4619463eb1c7cccc0bd951941`; the current comparison is 965 commits ahead, 0 behind. There are no open PRs and no active Actions jobs.
- Latest Root CI run [44036490984](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/44036490984) targets `0a542ec` and completed 2/2. Inspected both job summaries and logs: Ubuntu passed Go vet/tests/race/build, Python 22/22, frontend syntax, architecture and 48-file local Markdown link checks; Windows passed the same except the Linux-only race step was skipped.
- Inspected the failed Windows job in [44036002961](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/44036002961). Its only failing step was Python tests: the temp root used an 8.3 path while discovered files used the resolved long path, and one diagnostic assertion expected POSIX separators. The fix is present in `0a542ec`; the exact-head rerun passed on both OSes. No failure is being hidden.
- Re-fetched the production-code matrix on `f009035`: Root CI 2/2 [43975095320](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43975095320), SQLite drivers 4/4 [43975095316](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43975095316), Wails 2/2 [43975095477](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43975095477), Linux distributions 8/8 [43975095377](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43975095377). All 16 actual jobs are completed successfully. This matrix is attributed to `f009035`, not the later documentation-only commits.
- Confirmed Restore remains isolated: `desktop-src/main.go.tmpl` opens the ordinary Store and registers AppService; it does not instantiate or register Restore transaction/recovery services. No Restore GUI, CLI or startup hook is present.
- Added reproducible manual host-qualification procedures to `DESKTOP_BUILD.md`. They use a disposable profile under the real application-state directory, run the native bridge twice in a normal desktop session, and direct the Restore/no-replace Go tests' temp files onto the actual state-directory filesystem. The Linux procedure explicitly removes the dangerous WebKit sandbox-disable variable from the child process and collects WebKit namespace/seccomp evidence. A Windows procedure checks local NTFS and captures the inherited ACL before exercising WebView2 and the filesystem tests.
- Updated Root CI path filters to include Markdown files. The local-link checker previously ran only when code/tooling paths changed, so ordinary documentation edits could bypass the new check.
- No real desktop host is attached to this GitHub-only execution. Therefore no Linux WebKit sandbox or Windows WebView2 host result is claimed. The new procedures prepare the next run; they do not substitute for it.
- Restore remains disabled/unwired, and `main` remains untouched. The 2026-11-16 target was missed; release readiness is still blocked on real-host/provider evidence, packaging/uninstall, bounded-ledger export/retention and live Colab/model/SSE policy revalidation.

### Host-qualification preparation commit and CI result

- Committed the reproducible Linux/Windows host-qualification runbook and the Markdown workflow path filter in [`549006b`](https://github.com/SoufianoDev/OhMyFreeAI/commit/549006b758465d59f9673ab59562406f62fd7f3f).
- Exact commit CI [44252184579](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/44252184579) completed successfully: Ubuntu and Windows 2/2.
- Inspected both complete job step lists and logs. Both platforms passed Go vet/tests/build, Python 22/22, frontend syntax, architecture checks and the 48-file local Markdown link check. Ubuntu passed the race detector; Windows skipped only that Linux-specific step.
- The workflow run is complete and no active Actions jobs remain. No production source was changed by this commit.
- The manual host commands are not host-test results. Linux sandbox/namespace evidence and Windows WebView2/NTFS/ACL evidence remain outstanding.

### Historical CI evidence

The latest production-code head `1cde3c` passed all four workflow families:

- Root CI [43168230481](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43168230481): 2/2 Ubuntu/Windows.
- SQLite driver evaluation [43168230549](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43168230549): 4/4 modernc/ncruces × Ubuntu/Windows.
- Wails platform proof [43168230458](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43168230458): 2/2 Ubuntu/Windows; Ubuntu native CLI, WebView-to-Go bridge and two-launch database-reopen smoke passed.
- Linux distribution compatibility [43168230439](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43168230439): 8/8, including Ubuntu 22.04 legacy GTK3/WebKit41.

A subsequent Root CI regression on `590a67d` failed on both platforms in `go vet`: `restore_journal_publish_test.go` called `publishRestoreJournalNoReplace` with an expected identity before the implementation signature accepted it. Commit `1cde3c` corrected the helper to accept the expected identity and call `moveRestoreFileNoReplaceVerified`. The exact code head then passed Root CI and all other workflow families above.

The previous test-only head `01913ec` passed:
- Root CI [43170647066](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43170647066): 2/2. Ubuntu passed Go vet/tests, race detector, build, Python tests, frontend syntax and architecture checks; Windows passed the corresponding checks and skipped only the Linux-only race detector.
- SQLite driver evaluation [43170647220](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43170647220): 4/4. All new PERSIST lifecycle and abrupt-process-death tests passed for modernc and ncruces on Ubuntu and Windows.

Wails and Linux-distro workflows were not triggered by the test-only changes under `tests/sqlite-driver-eval`; their latest exact production-code evidence remains the successful `1cde3c` runs above. Do not describe the 16/16 result as having run on `01913ec`.

The latest test-only head `5f679e5` passed:
- Root CI [43237308026](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43237308026): 2/2 Ubuntu/Windows. Ubuntu logs confirm vet, Go tests, race detector and build; Windows logs confirm vet, Go tests and build.
- SQLite driver evaluation [43237307833](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43237307833): 4/4 modernc/ncruces × Ubuntu/Windows. Logs confirm the existing-only open probe, PERSIST lifecycle, missing-artifact behavior and abrupt-process-death recovery all passed.
- The explicitly requested historical Root CI [42419106009](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42419106009) on `f5396ee` is complete: Ubuntu and Windows both succeeded (2/2).

The test-only path needed three corrections before the final green head: missing Go imports, the ncruces Windows VFS rejecting an absolute drive-letter URI, and a relative-URI/test-fixture mismatch. The final test uses URI `mode=rw` for modernc on both platforms and ncruces on Linux; ncruces v0.37.0 on Windows uses its direct `OpenFlags(OPEN_READWRITE)` API because its pinned Windows VFS mishandles the absolute URI path. Do not present that driver-specific Windows path as a successful ncruces `database/sql` URI test.

### StoreController integration review

The coordinated Store lifecycle stage is complete and present in the current tree:

- Wails composition root creates one application-lifetime StoreController and closes it with a bounded shutdown context.
- AppService and configuration repository use the controller rather than retaining a raw Store.
- Configuration Load/Save operations hold shared leases for their complete calls.
- Wails and CLI backup export hold a shared lease until the archive is fully verified and published.
- Exclusive operations drain active readers and block new readers while a writer waits; cancellation does not strand the controller.
- Close drains active operations and rejects later operations. Failed exclusive replacement publishes only a supplied verified replacement; unknown state fails closed.
- The StoreController suite contains 16 tests, including concurrency/stress, cancellation, replacement, panic, config Load/Save drain and shutdown behavior. Backup has a separate archive-publication drain test.

The prerequisite is satisfied. The retained journal ledger, recovery planner, no-replace moves, no-follow identity verification and staging-only candidate builder remain infrastructure-only. None is connected to startup, GUI or CLI Restore.

### Immediate gate — executor safety matrix before application wiring

The retained JSON ledger is the selected production journal. SQLite PERSIST is rejected for the pinned modernc driver because the Windows sidecar symlink probe showed it following the PERSIST sidecar symlink and modifying its external target. The JSON ledger is bounded to 256 records / 1 MiB, retains terminal history, rejects malformed or concurrent active transaction state, and uses platform-specific publication. Linux uses parent-directory sync; Windows uses the handle-bound write-through rename path under the fixed-local-NTFS policy, with the hardware/controller flush caveat retained.

The first in-process transaction executor slice now exists. It holds one journal lease and the StoreController exclusive lease across candidate construction and transaction moves, persists phase intents, verifies moved identities before SQLite open, retains rollback, and attempts journaled quarantine/rollback when candidate reopen fails. Its archive-to-candidate boundary is a callback so the backup layer can validate/extract the actual archive without an import cycle.

The remaining gate is not journal selection. It is deterministic failure-injection and abrupt-process-death/restart coverage for every executor transition on Linux and Windows, followed by a startup recovery coordinator that runs before opening the canonical Store. Do not wire the executor to Wails, CLI or startup yet.

### SQLite PERSIST evaluation — rejected for production

The isolated evaluation module now verifies modernc v1.62.0 and ncruces v0.37.0 independently on Ubuntu 24.04 and Windows:

- Both drivers accept `PRAGMA journal_mode=PERSIST` and `PRAGMA synchronous=FULL`.
- A committed transaction leaves a regular rollback-journal sidecar with a zeroed header.
- The sidecar remains present after close/reopen. `journal_mode` reverts to DELETE on a new connection, so every connection must explicitly set and verify PERSIST before writing. Reapplying PERSIST and committing another transaction reuses the same sidecar file identity on all four driver/OS combinations.
- A subprocess test writes an uncommitted transaction large enough to spill pages, confirms a live rollback-journal header, then exits via `os.Exit` without SQLite cleanup. Reopening recovers exactly the committed baseline, excludes all uncommitted rows, and passes `PRAGMA integrity_check` on all four combinations.
- Normal SQLite open/use silently creates a missing database file and recreates a missing PERSIST sidecar. SQLite itself therefore does **not** provide the required fail-closed behavior. A production candidate must no-follow preflight both pre-provisioned artifacts and open existing files only before any restore phase can be written.
- The new `TestSQLiteExistingOnlyOpenRequiresExistingDatabase` probe passes in all four driver/OS combinations. It proves that the main DB can be opened without CREATE (URI `mode=rw` where the pinned driver/VFS supports the URI, and native `OPEN_READWRITE` for ncruces on Windows) and that a missing main DB is not created.
- The existing `TestSQLiteSilentlyRecreatesMissingRestoreControlArtifacts` still passes in all four combinations: a missing PERSIST sidecar is recreated when a later journaled write occurs. Existing-only main-database open is therefore insufficient. The sidecar needs its own no-follow preflight and identity revalidation before any journal write.
- This probe does not establish a race-free DB/sidecar preflight, durable pre-provisioning, concurrent-process serialization, or power-loss safety. PERSIST is rejected for the pinned production driver; retain the JSON ledger.

This evidence is process-death and driver-behavior evidence only. It is not power-loss certification and does not prove durable initial DB/sidecar provisioning.

### Additional journal boundary review — 2026-11-12 14:36Z

- The requested historical Root CI [42419106009](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42419106009) on `f5396ee` is complete: Ubuntu and Windows both succeeded (2/2); every listed step completed successfully.
- The latest test-only head `5f679e5` remains green on Root CI [43237308026](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43237308026) (Ubuntu + Windows, 2/2) and SQLite driver evaluation [43237307833](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43237307833) (modernc/ncruces × Ubuntu/Windows, 4/4). Retrieved job logs explicitly show `TestPersistentJournalRecoversAfterAbruptProcessDeath`, `TestPersistentRollbackJournalLifecycle`, `TestSQLiteSilentlyRecreatesMissingRestoreControlArtifacts`, and `TestSQLiteExistingOnlyOpenRequiresExistingDatabase` passing in all four driver/OS combinations.
- Rechecked the exact production-code CI head `1cde3c`: Wails platform proof [43168230458](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43168230458) is 2/2, and Linux distribution compatibility [43168230439](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43168230439) is 8/8. These are separate exact-head evidence; do not combine them into a claim that all 16 jobs ran on `5f679e5`.
- Re-reviewed the 16 `StoreController` tests, `config.Service`, Wails `main.go.tmpl`/`AppService`, and `Manager.CreateWithStoreController`. The integration gate is satisfied: config delegates through the controller-backed repository, backup holds `WithShared` through complete archive publication, and Wails shutdown calls controller `Close`. No duplicate implementation is needed.
- SQLite's official [`sqlite3_open_v2` contract](https://sqlite.org/c3ref/open.html) documents `SQLITE_OPEN_NOFOLLOW` as rejecting a symbolic link in the database filename and `mode=rw` as read-write without creating a missing database. Neither statement establishes a no-follow/open-existing guarantee for the separate PERSIST `-journal` sidecar. The evaluation test already proves SQLite can silently recreate a missing sidecar. Do not treat main-DB `mode=rw` or `SQLITE_OPEN_NOFOLLOW` alone as a sidecar safety boundary.
- The production JSON ledger remains a viable alternative only after its read-modify-publish sequence is serialized across processes. `WriteRestoreJournal` currently reads the ledger, validates it, then publishes a replacement without an explicit inter-process lock. Two cooperating processes could race that sequence; this must be addressed and tested before selecting JSON as the final protocol.
- The Windows namespace-durability contract for journal publication remains unresolved. Linux parent-directory sync is implemented; Windows handle-bound write-through rename must not be described as power-loss certified.
- No production code changed in this review. Restore remains disabled; no executor, startup recovery, GUI/CLI Restore, or main merge.
### Remaining journal qualification work

1. Prototype a fail-closed preflight/open-existing boundary for the separate restore-control database. Missing, malformed, symlink/reparse, non-regular, or identity-unverified DB/sidecar artifacts must stop before the live Store is touched.
2. Prove durable pre-provisioning of both DB and PERSIST sidecar using the existing Linux directory-FD sync contract and the Windows fixed-local-NTFS handle-bound write-through contract. SQLite's own file creation is not sufficient evidence for the Windows directory-entry barrier.
3. Extend process-death tests to the relevant commit and reopen boundaries, preserving transaction history. Do not infer power-loss safety from process termination.
4. Compare the complete PERSIST design against the retained JSON ledger, including concurrent-process serialization, recovery, migration and operational complexity. Adopt PERSIST only if evidence is strictly stronger and migration is lossless. Otherwise explicitly retain JSON and finish qualifying its update/locking protocol.

### Executor safety matrix and application-wiring gate

The initial executor slice is implemented in `internal/infrastructure/sqlite/restore_executor.go`. It is infrastructure-only and has no production call site. Its current tests cover successful publication with rollback retention, candidate-reopen rollback/quarantine, unexpected rollback collision preservation, sidecar-collision rejection before journal creation, and holding the journal plus exclusive StoreController leases through candidate construction.

Remaining required work:
1. Add failure injection around every journal write and no-replace move boundary, including uncertain post-rename directory-sync outcomes.
2. Add subprocess termination/restart tests for every durable intent phase and each side of every move. Restart must inspect the journal and all artifacts before opening SQLite; ambiguous combinations preserve every artifact and keep Store unavailable.
3. Verify rollback and candidate reopen failures on both Linux and Windows, including sidecar/reparse/collision cases and no-replace destination races.
4. Integrate the backup manager's archive inspect/extract/candidate builder through the executor callback, then add an integration test using a real `.omfaibackup` container.
5. Only after the full matrix passes, add a startup recovery coordinator that runs before the canonical Store is opened. GUI/CLI Restore remains a later, separately gated step.

The JSON ledger remains bounded to 256 records / 1 MiB; automatic pruning/deletion is unsupported. Linux source-leaf selection remains name-based at the final rename call, so post-move identity verification is mandatory and does not eliminate every same-user race. Windows write-through behavior is qualified only for fixed local NTFS and is not hardware-independent power-loss certification.

Do not add startup recovery, GUI/CLI Restore, or enable Restore until the complete journal, executor, rollback and process-death matrix passes on both platforms.

**Delivery warning:** at the verified code/test head `8f2999cc`, `foundation/bootstrap` is 894 commits ahead of `main` and 0 behind. The commits since the prior journal-qualification checkpoint include the isolated executor and its tests; they are not ready for selective delivery. Do not merge the branch wholesale. When the first genuinely testable build is ready, curate only the runtime/build files and essential user documentation; no merge is authorized by this plan update.

## Current Phase

Phase 4

## Phases

### Phase 1: Requirements & Discovery

- [x] Recover the agreed v3.3 architecture and project constraints from conversation context
- [x] Inspect the target repository and confirm its starting state
- [x] Inspect required Material Design and Kotlin Compose Kit skill repositories
- [x] Inspect the supplied prototype archives and Python scripts before adopting any behavior
- [x] Record findings and source boundaries
**Status:** complete

### Phase 2: Planning & Structure

- [x] Establish architecture documentation and repository conventions
- [x] Vendor Planning with Files v3.28.1, Material 3 v1.1.1, and Compose component-design guidance under .agents/skills/
- [x] Define module boundaries, ports/adapters, runtime lifecycle, and state contracts
- [x] Define compatibility layers including Colab resource fit and verification levels
- [x] Define omfaibackup format and backward-compatibility policy
**Status:** complete

### Phase 3: Implementation

- [x] Add the framework-independent Go domain foundation and standard-library developer toolkit
- [x] Add validated versioned configuration defaults, repository port and application service
- [x] Add SQLite initial/up and development-only down migrations with schema integrity tests
- [x] Add Linux/Windows GitHub Actions validation workflow
- [x] Add a pinned Wails v3.0.0 official vanilla-js starter build proof to GitHub Actions
- [x] Extend the Wails proof to generate and assert the starter's Go-to-JavaScript GreetService binding on both native runners
- [x] Select Wails v3.0.0 after official and application-specific builds passed on Ubuntu 24.04 and Windows
- [x] Add the actual Wails AppService with GetSnapshot and SaveConfig methods; generate and verify the JavaScript binding
- [x] Add a reproducible Python build script that generates the official Wails template in a temporary workspace and builds the real application
- [x] Select modernc.org/sqlite v1.62.0 after the Linux/Windows driver matrix and production migration SQL passed
- [x] Implement the production SQLite Store, per-connection PRAGMAs, transactional migration runner and validated config repository
- [x] Pin modernc dependency graph in go.mod/go.sum and verify tidy does not change committed lockfiles
- [x] Add an isolated SQLite driver evaluation module and Ubuntu/Windows matrix for modernc and ncruces; keep experimental dependencies out of the production module
- [x] Establish the initial bilingual Material 3 web shell using the repository's Material Design skill
- [x] Preserve historical Colab scripts and launcher behavior unchanged; keep remote-inference activation policy-gated
**Status:** complete

### Phase 4: Testing & Verification

- [x] Run repository Go vet/tests/build, Python tests, frontend syntax and architecture checks on Ubuntu and Windows via GitHub Actions
- [x] Vendor Hush and Deslop Code hygiene skills and make their scoped cleanup rules mandatory in AGENTS.md and Planning with Files
- [x] Evaluate modernc and ncruces on Ubuntu and Windows, including the production initial migration SQL
- [x] Test the production SQLite adapter, migration rollback/idempotence, version-gap and corrupt-history rejection, config round-trip, file permissions and per-connection PRAGMAs on Ubuntu and Windows
- [x] Build the complete Wails application on Ubuntu and Windows; generate 1 service, 2 methods and 7 models, produce the Vite production bundle and verify the native executable
- [x] Pin and verify Go dependency lockfiles in CI
- [x] Upgrade GitHub Actions to Node 24-compatible releases; latest core, SQLite and Wails workflows pass without the Node 20 deprecation warning
- [x] Add and run repository-local Markdown link validation on Ubuntu and Windows CI across 48 Markdown files (external URLs and heading fragments are intentionally not checked)
- [ ] Complete full source review and selective delivery audit
- [x] Perform a read-only static audit of the supplied prototype archives and Python patch/monitor scripts; record hashes, preserved invariants and risks in docs/architecture/PROTOTYPE_AUDIT.md
- [ ] Revalidate current Colab /props and /v1/models behavior, model-specific Q8_0/262144 compatibility and the live SSE path before enabling remote inference
- [ ] Reassess the Colab Free policy gate against the official MCP runtime API; distinguish notebook/runtime management from authorization to serve model inference to OpenCode. Keep remote inference disabled until the exact flow is confirmed permitted.
- [x] Add SQLite online backup/restore primitives with integrity, foreign-key, migration-history, cancellation, no-overwrite, target-safety and rollback tests on Ubuntu and Windows
- [x] Implement strict .omfaibackup snapshot archive with manifest, SHA-256, fixed entries, size limits and path-traversal protections; round-trip, rollback, checksum, overwrite and cancellation tests pass on Linux/Windows
- [x] Implement read-only Manager.Inspect with isolated temporary extraction, full manifest/checksum/schema validation and cleanup tests
- [x] Wire backup export/inspect into the Wails service using native file dialogs and bilingual settings UI
- [x] Add CLI backup export/inspect commands using the shared archive manager and existing-only SQLite open
- [x] Specify crash-safe restore lifecycle, durable journal, startup recovery and failure-injection requirements in RESTORE_LIFECYCLE.md
- [ ] Complete coordinated Store lifecycle and Restore safety gates before enabling Restore
  - [x] Complete StoreController TDD and green Ubuntu/Windows root CI
  - [x] Route Wails configuration and backup export through controller leases; remove long-lived raw Store references
  - [x] Route CLI backup export through controller leases
  - [x] Add StoreController shutdown drain and closed-controller rejection tests
  - [x] Publish a verified rollback Store after failed exclusive replacement, or fail closed
  - [x] Add concurrent configuration Load/Save and backup-export drain tests covering complete operations
  - [x] Add concurrent StoreController lease stress test and canceled-shutdown regression test
  - [x] Run the Go race detector in Linux CI; the Windows workflow skips the race step
  - [x] Add failure-injection coverage across Restore publication, reopen, journal commit and rollback
  - [x] Add strict durable Restore journal v3 storage with bounded decoding, path confinement and paired content identities (low-level only)
  - [x] Evaluate SQLite PERSIST mode, synchronous FULL, sidecar reuse and explicit mode reapplication for modernc/ncruces on Linux/Windows
  - [x] Verify one abrupt-process-death rollback/reopen case for both SQLite drivers on Linux/Windows; this is not the full executor crash matrix
  - [x] Reject SQLite PERSIST for production after the pinned driver sidecar-symlink tests; retain the JSON ledger
  - [x] Add retained journal ledger v1 with bounded history, one-active-transaction enforcement, legacy v3 migration and terminal-record retention
  - [x] Add Linux/Windows sequential-transaction and orphan-temporary-journal regression tests
  - [x] Add a staging-only archive candidate builder that never mutates the live database

  - [x] Record explicit previous-database state and paired candidate/previous content identities in journal v3
  - [x] Add an identity-aware pure recovery planner, intent-phase truth tables and fail-closed ambiguity tests
  - [x] Add Linux/Windows no-replace move primitives; common behavioral tests now run on both platforms
  - [x] Replace Windows path-based MoveFileExW with native NtSetInformationFile(FileRenameInformationEx=65), rooted directory handle and opened source handle
  - [x] Add Windows source-handle substitution and no-replace collision tests; observe RED then GREEN on Windows CI
  - [x] Open Windows source leaf relative to the already-pinned directory handle with NtCreateFile; verify directory-path substitution test on Windows CI
  - [x] Open Windows destination directory component-by-component from the drive root; reject reparse/device/non-directory components and verify pinned-parent behavior on Windows CI
  - [x] Verify canonical state-directory owner and private DACL; fail closed on broad write access (Windows Root CI 42643886765)
  - [x] Qualify the actual volume type and filesystem for the no-replace move; reject unsupported remote/mapped or filesystem types (fixed local NTFS only; Windows Root CI 42643886765)
  - [x] Add Linux/Windows no-follow content identity readers and post-move SHA-256/size verification that preserves mismatched destinations
  - [x] Verify content-identity and post-move verification tests on Ubuntu and Windows CI (Root CI 42772101619)
  - [x] Establish and document the Windows NTFS write-through metadata barrier for the retained-handle no-replace rename (Microsoft NtCreateFile/CreateFile contracts; Windows Root CI 42772101619)
  - [x] Add Linux parent-directory fsync after every durable no-replace namespace mutation (Ubuntu Root CI 42772101619)
  - [x] Extend restoring-previous planning to preserve a candidate still at staging before restoring rollback
  - [x] Implement the isolated collision-safe filesystem transaction executor (no startup/app wiring)
  - [x] Integrate journal phases with staged candidate publication, post-move identity checks, verified reopen and rollback
  - [x] Complete the Linux/Windows failure-injection and abrupt-process-death/restart coverage
  - [ ] Add the startup recovery coordinator before canonical Store open only after the executor test matrix passes
  - [ ] Qualify no-replace behavior on the actual Linux application-state filesystem and a real Windows fixed-local-NTFS host
  - [ ] Verify WebKit sandbox operation on a real Linux desktop and WebView2 operation on a real Windows desktop
  - [ ] Define and test installer, upgrade, and clean-uninstall behavior while preserving user data
  - [ ] Define explicit safe journal export/retention before the bounded ledger reaches its cap
- [x] Previous native Ubuntu 24.04 WebView-to-Go and two-launch DB reopen smoke passed (Wails run 42404058636)
- [x] Revalidate the refactored two-stage bridge bootstrap on native Ubuntu; run 42405729902 passed with two GetSnapshot calls per launch and DB reopen
- [x] Complete the same WebView-to-Go and two-launch DB reopen smoke on all eight Linux distro jobs (run 42405827037)
- [x] Diagnose GitHub runner WebKit bubblewrap namespace restriction and keep WEBKIT_DISABLE_SANDBOX_THIS_IS_DANGEROUS=1 confined to the smoke-test subprocess only
- [ ] Validate WebKit's production sandbox on a real Linux host; container CI explicitly does not certify sandbox behavior
- [x] Define explicit Linux distribution targets and add GTK4/WebKitGTK 6.0 plus legacy GTK3/WebKit2GTK 4.1 build/runtime smoke matrix (Ubuntu 24.04, Debian 13, Fedora 44, Arch, openSUSE Tumbleweed, Ubuntu 22.04, Debian 12, Fedora 44 legacy)
- [x] Verify all eight Linux distro jobs pass in run 42405827037; distinguish container userland coverage from bare-metal certification
- [x] Implement framework-independent GUI-default CLI parser with typed unknown-command/extra-argument errors and unit tests
- [x] Verify the built native executable handles `--help`, `--version`, `doctor`, unknown commands and read-only doctor behavior on Ubuntu 24.04 and Windows (Wails run 42409974970)
- [x] Verify native CLI smoke on all eight Linux distro lanes (run 42410214638)
- [x] Add subprocess process-death/restart tests for nine recovery boundaries on Linux and Windows (Root CI 43692619191)
- [x] Diagnose Windows 8.3/long-path mismatch in journal round-trip and normalize canonical paths
- [x] Replace fixed Xvfb display :97 with dynamically allocated display numbers in the Linux WebView smoke helper
- [x] Record exact pass/fail results; do not equate compilation with runtime certification
**Status:** in_progress

### Phase 5: Delivery

- [ ] Review branch diff and ensure no unrelated/destructive changes
- [ ] Summarize implemented foundation, verification, and remaining blockers
- [ ] Provide the branch and next concrete engineering step
**Status:** pending

## Key Questions

1. What files and implementation already exist in the repository beyond the README?
2. Which exact Material Design 3 skill assets and Kotlin Compose Kit guidance are available?
3. Which parts of the historical Colab prototype are reproducible and safe to preserve?
4. Which Wails/Go/Colab combinations can be verified without introducing paid dependencies?

Historical status snapshot (2026-11-12; superseded by the 2026-11-14 checkpoint below): branch head `5f679e5645a4893e22b5fc6ff1e2e6e9900e70cc` contains the isolated existing-only database-open probe; latest production-code head remains `1cde3c316fbf11271fe427c9c03e6ea67c380f47`. The production-code head passed Root CI 2/2, SQLite 4/4, Wails 2/2 and Linux distribution compatibility 8/8. The latest test-only head passed Root CI 2/2 and SQLite 4/4. Both modernc and ncruces pass the PERSIST lifecycle and abrupt-process-death tests on Ubuntu and Windows; the new existing-only DB-open probe also passes 4/4, with ncruces Windows using its native `OPEN_READWRITE` API because of its URI-path limitation. SQLite still recreates a missing PERSIST sidecar on write, so a fail-closed no-follow preflight and durable pre-provisioning boundary remain mandatory. The retained JSON ledger remains production. Code inspection also found no explicit cross-process lock around the JSON ledger read-modify-publish path; this serialization contract must be qualified before the executor. The staging-only candidate builder, filesystem transaction executor, automatic rollback/reopen orchestration, full process-death recovery matrix, startup coordinator and Restore UI/CLI remain incomplete; Restore stays disabled. The branch comparison is 861 commits ahead of main and 0 behind. No merge is authorized. Real-host WebKit sandbox validation, long-duration stress/performance, dependency license inventory, current Colab/model/SSE revalidation, packaging/uninstall and full source review remain open. Remote inference remains policy-gated.
## Decisions Made

| Decision | Rationale |
|----------|-----------|
| Work on foundation/bootstrap | Isolates the initial foundation from the default branch and avoids rewriting main prematurely |
| Free-only remains a hard constraint | Explicit project requirement; no paid services or alternative hosting suggestions |
| Preserve the Colab + llama.cpp + Gateway + OpenCode path until audited | It is the only proven direction in the existing project history |
| Backup extension/name is omfaibackup | Explicit user decision |
| Use Planning with Files structure under .planning | Persistent task state, isolated from future tasks |
| Use native Ubuntu/Windows CI plus distro-container compatibility lanes | Ubuntu 24.04, Debian 13, Fedora 44, Arch rolling and openSUSE Tumbleweed exercise GTK4/WebKitGTK 6.0; Ubuntu 22.04, Debian 12 and Fedora 44 legacy exercise the Wails v3.0.x GTK3/WebKit2GTK 4.1 path. Container results are not bare-metal certification |
| Select Wails v3.0.0 as the desktop shell | The actual OhMyFreeAI app, AppService binding and Vite production bundle build on Ubuntu 24.04 and Windows; live WebView invocation and packaging remain unverified |
| Select modernc.org/sqlite v1.62.0 for the SQLite adapter | Both CGO-free candidates passed Linux/Windows smoke tests and the initial migration; modernc avoids the WASM VFS and documented per-connection memory overhead of ncruces |
| Do not claim the skill is installed in the agent runtime | The available environment has no writable agent-home mount; repository vendoring is the durable project-level route |
| Keep Wails confined to the desktop adapter | Core domain/application packages remain Wails-independent; the desktop build is generated from the pinned official vanilla-js template in a temporary workspace |
| Keep the historical Colab monitor read-only | Preserve the busy-session guard and SSE framing invariant, but do not port Linux-only Wails v2 UI/process code into the cross-platform product |
| Mandatory Ponytail Ultra engineering mode | Challenge unjustified scope before implementation; prefer the smallest complete change while preserving security, validation, data-loss protections, user constraints and required tests |

## Errors Encountered

| Error | Attempt | Resolution |
|-------|---------|------------|
| Git clone failed: DNS resolution for github.com unavailable in the container | 1 | Use the connected GitHub integration for repository reads/writes; do not repeat the network clone |
| Code Mode tool-call limit exceeded during bulk skill vendoring | 1 | Reconcile partial writes and split into smaller batches |
| GitHub create-file returned HTTP 422 because a path already existed | 1 | Fetch the existing file SHA and use update_file |
| Policy-gate Go test failed after adding required policy revision | 1 | Add the missing revision to the test fixture and rerun the full Go suite |
| Browser blocked file:// and localhost navigation | 1 | Use Playwright page.set_content() with inline local assets |
| Playwright locator matched both nav and quick-access buttons | 1 | Target unique data-page selectors and rerun successfully |
| Planning phase status markers initially included a list bullet | 1 | Corrected to the upstream **Status:** value format and manually revalidated all five phases |
| Initial Wails build script passed the project folder as the CLI destination parent | 1 | Read the Wails init output, pass a workspace parent to -d, and rebuild the real app successfully on both OSes |
| Go test source contained a literal newline inside a quoted format string | 1 | Escaped the newline and reran Go vet/tests/build on Ubuntu and Windows |
| SQL splitter source template emitted malformed quote/newline rune literals | 1 | Replaced ambiguous escaped byte literals with numeric byte constants and reran the full Go matrix |
| Wails smoke run 42399602513 failed its Ubuntu WebView readiness assertion after 12 seconds; output only showed a DRI3/EGL warning | 1 | Do not assume the warning is causal. Replace stdout grep with an explicit opt-in marker written by GetSnapshot, force software rendering under Xvfb, and wait for the actual JS-to-Go invocation |
| Windows Wails build printed a non-fatal "-VThe system cannot find the file specified." line | 1 | Native executable and binding generation still succeeded; source of the message is not yet identified and remains a tracked warning |

## Notes

- Repository source of truth: https://github.com/SoufianoDev/OhMyFreeAI
- Planning skill source: https://github.com/OthmanAdi/planning-with-files
- The exact Planning with Files initializer could not be executed in this container because GitHub DNS/network access is unavailable and connector files are not mounted into the shell. Preserve the shipped template structure and use the permitted manual fallback; validate the format with the available validator source when possible.


## Continuation — platform no-replace restore move primitive

- Added a test-first contract for moveRestoreFileNoReplace: regular-file move, destination collision preserving both files, symlink/non-regular source rejection, same-directory restriction, and concurrent destination collision (exactly one winner).
- Confirmed RED on test-only commit 61a19ea5932bbda9ef722e8789c5af42cabe4c45: Root Go CI run 42438137306, Ubuntu job 128601331157, failed at go vet with the expected undefined symbol.
- Implemented shared validation plus Linux renameat2(RENAME_NOREPLACE), Windows MoveFileEx(MOVEFILE_WRITE_THROUGH) without replacement/copy flags, and an explicit unsupported-platform fail-closed implementation.
- Declared existing golang.org/x/sys v0.49.0 as a direct dependency; no new module version was introduced.
- Latest code commit: d717eac7096d98c3b59b1b9ebd39aa1cff6e2d93.
- Root Go CI 42438368020: Ubuntu + Windows passed; Linux race detector passed. SQLite driver matrix 42438368022: 4/4 passed. Wails 42438368038 and distro matrix 42438368003 are pending; Ubuntu 22.04 from the previous matrix is being retried separately.
- Next: close the pending Wails/distro checks, then implement the durable executor around these primitives with intent-before-mutation journaling, identity revalidation, directory sync, process-death tests and idempotent recovery. Do not wire startup recovery or enable Restore until all safety gates pass.


### CI update after no-replace primitive

- Root Go CI 42438368020 passed Ubuntu + Windows; Linux race detector passed.
- SQLite driver evaluation 42438368022 passed 4/4.
- Wails native platform proof 42438368038 passed 2/2, including Ubuntu WebView-to-Go and SQLite reopen.
- Previous distro matrix 42437541325 reached 8/8 after rerunning only its failed Ubuntu 22.04 GTK3 lane; that targeted retry passed without a code change.
- Current code-revision distro matrix 42438368003 remains pending and must be checked separately.


## Continuation — platform-specific journal namespace barriers

- Removed the false Windows success path from the shared directory-sync helper.
- Non-Windows journal publication now owns its complete sequence: rename then parent-directory sync.
- Windows journal publication now uses same-directory MoveFileExW with REPLACE_EXISTING + WRITE_THROUGH after syncing the temporary file.
- Windows journal deletion fails closed and preserves the journal; no production caller currently depends on removal.
- Tests were added first in commits f876c42 and db2eddd, but their workflow attempts were cancelled before test execution. No RED evidence is claimed.
- Implementation commits: a51e958, 45c5329, cbccd640, a68bba1, 1cfd080, 673782c, 48bc940.
- Latest code CI is pending: Ubuntu root job queued, Windows root job cancelled; Wails and distro jobs queued. Do not claim pass.
- Next: close current CI, then design and implement the executor only after the platform durability boundary is explicit. Windows remains unqualified for full power-loss Restore until NTFS-specific process-death/restart evidence exists.


### Verification closure — journal namespace barriers

- Code revision 6b582b3f1ee5537fb4f5c15c209e8fe02a75bc68 passed Root Go CI run 42439943545: Ubuntu SUCCESS and Windows SUCCESS.
- Ubuntu passed go vet, go test, go test -race, build, Python compile/tests, frontend syntax and architecture checks.
- Windows passed go vet, go test, build, Python compile/tests, frontend syntax and architecture checks; Linux-only race step was skipped as expected.
- Eight-distro matrix run 42439943571 remained queued when recorded; no distro-matrix success is claimed for this revision.
- Test-first commits for journal namespace changes were cancelled before test execution. No RED evidence is claimed for that subtask.


## Continuation — Windows handle-bound no-replace rename — 2026-11-08

- Reviewed Microsoft's MS-FSCC FileRenameInformationEx specification and the Win32 SetFileInformationByHandle contract, plus the exact pinned x/sys v0.49.0 API surface.
- Added a Windows-only test for the critical identity property: after opening the candidate handle, rename its old path away and create a replacement at that path; the operation must publish the already-opened original, not the replacement.
- Added a Windows-only destination-collision test that verifies both source and destination bytes remain unchanged.
- Observed RED on test-only commit b398c546a3737f689d0ce7be9204f20b97e4b627: Root CI run 42496137044, Windows job 128778788124, failed at go vet with the expected undefined renameRestoreHandleNoReplace symbol.
- Implemented Windows FileRenameInfoEx class 22 through SetFileInformationByHandle. The source is opened with DELETE and FILE_FLAG_OPEN_REPARSE_POINT; source and destination directory handles are retained; reparse points and non-regular sources are rejected; RootDirectory is the destination directory handle; replacement flag is zero; the variable UTF-16 buffer uses the documented 20-byte fixed header and 24-byte minimum structure size.
- Implementation commit: 18aa3a3455857d5a68cd80afeb92a674ca6d1eca. Root CI 42496232166, Wails 42496232229, SQLite driver evaluation 42496232217 and distro matrix 42496232194 are pending at the time of this note; no GREEN result is claimed yet.
- The handle-bound rename helper is a low-level primitive only. The path-based source open still depends on the future executor's private-state-directory and path-confinement guarantees; Windows parent-component reparse traversal is not yet independently pinned through a relative NT open.
- No volume capability probe or filesystem qualification gate is wired yet. GitHub Windows runner success, if achieved, is a test result on that runner's volume, not general NTFS/ReFS/SMB certification.
- Restore remains disabled. No executor, journal orchestration, directory durability, process-death recovery, startup recovery, or app-level Restore service has been added.


## Correction — Windows rooted rename requires the native NT API — 2026-11-08

- The first handle-bound implementation used SetFileInformationByHandle(FileRenameInfoEx=22) with a non-null RootDirectory. Windows Root CI run 42496232166 passed Ubuntu but failed Windows: the regular move, collision and concurrent-collision tests all returned ERROR_INVALID_PARAMETER ("The parameter is incorrect").
- This was not a buffer-size or compilation failure. Microsoft's Win32 SetFileInformationByHandle documentation's supported-class table lists FileRenameInfo (3), not FileRenameInfoEx. A source-handle rename using a rooted relative destination is supported at the native NtSetInformationFile layer.
- Exa research verified Microsoft's FILE_INFORMATION_CLASS table: FileRenameInformationEx is native class 65, available starting with Windows 10 version 1709. Microsoft's NtSetInformationFile documentation describes the native operation and its information-class buffer. A practitioner source-code case also documents that passing non-null RootDirectory through SetFileInformationByHandle is rejected with ERROR_INVALID_PARAMETER.
- Corrected the adapter to call x/sys/windows.NtSetInformationFile with native class 65, the existing source handle, retained destination directory handle, and the MS-FSCC 24-byte-minimum FILE_RENAME_INFORMATION_EX payload. No replacement flag is set. STATUS_OBJECT_NAME_COLLISION maps to os.ErrExist.
- Corrected implementation commit: d6f6bb54c9f72cfcd118087e4468e7d425e83251.
- Current validation runs for this corrected commit: Root CI 42496496153, Wails 42496496135, SQLite driver evaluation 42496496199, and Linux distro matrix 42496496136. They were pending at the time of this note; no GREEN claim.
- No legacy FileRenameInformation fallback is added. NTFS is the initial target; filesystems that reject class 65 remain unsupported. The source path is still opened by pathname and parent-component reparse traversal is not pinned; the future executor must enforce a private canonical state directory. Restore remains disabled.


## CI closure — Windows handle-bound move — 2026-11-08

- Root CI run 42496659593 passed Ubuntu and Windows. Ubuntu passed go vet, go test, go test -race, build, Python compile/tests, frontend syntax and architecture checks. Windows passed go vet, go test, build, Python compile/tests, frontend syntax and architecture checks; race is Linux-only.
- SQLite driver evaluation run 42496659645 passed 4/4: modernc and ncruces on Ubuntu 24.04 and Windows.
- Wails platform proof run 42496659732 passed 2/2. Ubuntu passed native build, CLI smoke, executable verification, two-launch WebView-to-Go bridge and database reopen; Windows passed native build and executable verification.
- Linux distribution matrix run 42496659764: Arch Linux, Fedora 44 GTK4, Ubuntu 24.04 GTK4 and Debian 13 GTK4 passed. openSUSE Tumbleweed, Ubuntu 22.04 GTK3, Fedora 44 legacy GTK3 and Debian 12 GTK3 were still running at this update. Do not claim 8/8 yet.
- Current code/test commit: c85c3350d6dd9c0557805be62a6761f1a8110129. The Windows handle-bound implementation itself is in d6f6bb54c9f72cfcd118087e4468e7d425e83251.
- Restore remains disabled. The move primitive still opens the destination directory by path and the source by pathname; next close the source-open race by using NtCreateFile with RootDirectory set to the already-opened directory handle. The future executor must also enforce a private canonical state directory and journal/recovery invariants.


## Final CI closure — Windows handle-bound move — 2026-11-08

- Linux distribution matrix 42496659764 completed SUCCESS, 8/8: Arch rolling, Fedora 44 GTK4, Ubuntu 24.04 GTK4, Debian 13 GTK4, openSUSE Tumbleweed, Ubuntu 22.04 GTK3, Fedora 44 legacy GTK3 and Debian 12 GTK3.
- The full code/test revision c85c3350 is green across Root CI, Wails, SQLite driver evaluation and the eight-lane Linux matrix:
  - Root CI 42496659593: Ubuntu + Windows SUCCESS; Linux race detector SUCCESS.
  - Wails 42496659732: Ubuntu + Windows SUCCESS; Ubuntu WebView-to-Go and DB reopen passed.
  - SQLite drivers 42496659645: 4/4 SUCCESS.
  - Linux distributions 42496659764: 8/8 SUCCESS.
- The current branch also contains the separately committed Wails v3.1 compatibility ADR index update and this Restore CI record. No production code changed after c85c3350.


## Windows relative source open — 2026-11-08

- Added a Windows-only test that opens the state-directory handle, renames that directory to a different path, creates a replacement directory at the old path, then requires the source open and rename to operate inside the original pinned directory.
- Observed RED on test-only commit 3f1110029423cdf5893732f086af8d385dd02b8d: Root CI run 42497376480 / Windows job 128782981057 failed at go vet with the expected undefined openRestoreSourceRelative symbol.
- Implemented source opening through x/sys/windows.NtCreateFile with OBJECT_ATTRIBUTES.RootDirectory set to the retained destination directory handle. It opens one validated leaf component with FILE_OPEN_REPARSE_POINT | FILE_NON_DIRECTORY_FILE | FILE_SYNCHRONOUS_IO_NONALERT and requests SYNCHRONIZE, DELETE and FILE_READ_ATTRIBUTES. This prevents re-resolving the source parent path after the destination directory handle has been opened.
- The first implementation attempt passed nil for NtCreateFile's uintptr EA-buffer argument and failed go vet. Corrected to zero in commit c89d532a3ba04d43c7d2ccbed1675319c6f90ee8.
- Root CI run 42497620421 passed Ubuntu and Windows; Ubuntu race detector passed. SQLite driver evaluation 42497620420 passed 4/4.
- Wails run 42497620429 was still in progress and Linux distribution matrix 42497620422 was queued at this update.
- Remaining boundary: the destination directory itself is still opened by a full path with CreateFile. OPEN_REPARSE_POINT protects its final component, not every ancestor. Next, open the canonical state path component-by-component from a trusted volume root, reject reparse points at each step, and verify private directory permissions/ACL. The executor must still hash and revalidate identity from the opened source handle before mutation.
- Restore remains disabled.


## Current code revision verification — c89d532a — 2026-11-08

- Root CI 42497620421 passed Ubuntu and Windows; Ubuntu race detector passed. The new Windows relative-source-open regression test ran as part of the Windows Go package suite.
- SQLite driver evaluation 42497620420 passed 4/4.
- Wails platform proof 42497620429 passed 2/2, including Linux WebView-to-Go/database reopen and Windows native executable verification.
- Linux distribution matrix 42497620422 was in progress with 4/8 jobs passed at this update. Do not claim full matrix green for c89d532a yet.
- Code commit: c89d532a3ba04d43c7d2ccbed1675319c6f90ee8. Current branch also includes docs-only follow-up commits.
- Remaining Windows path boundary: destination directory path is opened by CreateFile; OPEN_REPARSE_POINT protects its final component only. Next implement component-by-component directory opening from a trusted volume root and verify private ACL/permissions before the executor.


## 2026-11-09 CI gate update

- Root CI `42642834055` failed only on Windows Go package tests; Ubuntu completed successfully. Windows failed because the restore-directory owner check compared the filesystem owner exclusively to TokenUser.
- Wails `42642834036` passed on Ubuntu and Windows, including native build/CLI checks and Ubuntu WebView bridge/database reopen.
- Corrected the Windows identity check to accept only TokenUser or the current token's explicit TokenOwner (the documented default owner for newly created objects). The broad-writable DACL rejection and fixed-local-NTFS gate remain unchanged.
- Fix commit: `8cb7b7fd3d987fbb2e2fb0484ad67e2e3733baf5`; planning update commit: `c1d9063b90283a40a5668b85f252f9bf37ac64b9`.
- **Next mandatory gate:** rerun Root CI on this revision and inspect both platform results. Do not treat the fix as verified until Windows tests pass. Keep Restore disabled; do not start executor/journal/recovery/UI before the platform safety gate is green.


### CI closure — Windows Restore directory security gate — 2026-11-09

- Root CI [42643886765](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42643886765) passed on commit `8cb7b7fd3d987fbb2e2fb0484ad67e2e3733baf5`: Ubuntu and Windows SUCCESS.
- Ubuntu passed Go vet/tests, race detector, build, Python compile/tests, frontend syntax and architecture boundaries. Windows passed Go vet/tests/build, Python compile/tests, frontend syntax and architecture boundaries; the Linux-only race step was skipped as designed.
- This verifies the Windows TokenUser/TokenOwner owner comparison correction, private DACL checks, broad-principal write rejection, and fixed-local-NTFS/persistent-ACL volume qualification on the Windows CI runner. It does not qualify other Windows filesystem providers or power-loss behavior.
- Wails [42642834036](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42642834036) passed Ubuntu and Windows native build/smoke checks.
- Code fix: `8cb7b7fd3d987fbb2e2fb0484ad67e2e3733baf5`. No changes were made to `main`; Restore remains disabled.


## Latest CI status — verified-move tests — 2026-11-09 18:15Z

- [ ] Root CI run [42671657858](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42671657858) did not provide a test result: run conclusion is FAILURE, but the jobs endpoint returned zero jobs and the Actions page said “Waiting for pending jobs”. No code-level failure is established.
- [ ] Identity helper tests remain unverified on both platforms. The SQLite driver workflow's only created job (Windows modernc) passed, but it does not run the main Restore package; the overall run reports FAILURE with expected matrix cells absent.
- [ ] Wails Windows native build/CLI smoke passed, but the overall workflow reports FAILURE with the Ubuntu lane absent. Linux distribution compatibility remained in progress on Debian 12 native build.
- [ ] Re-run/obtain actual Ubuntu and Windows Root CI Go test results for the identity reader and verified-move tests. Do not infer success from the Windows-only ancillary workflows.
- [ ] Resolve the workflow-level pending-job/scheduling state before another code push; avoid superseding the active Linux distribution run with a no-op commit.
- [ ] Linux parent-directory fsync and the documented Windows namespace durability barrier remain blocking prerequisites for executor work.
- Restore remains disabled; no executor, startup recovery, app-level Restore service, CLI/GUI Restore entry point, or merge to main.


## CI closure — verified-move revision — 2026-11-09 18:16Z

- [ ] Root CI [42671657858](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42671657858) remains unverified: run failed before any jobs were returned; no Go tests ran.
- [ ] Verified-move identity tests remain unverified on Linux and Windows.
- [x] Partial platform evidence: Windows Wails native build/CLI smoke passed in run [42671658474](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42671658474), but the Ubuntu matrix lane was not created and the workflow summary is FAILURE.
- [x] Partial Linux evidence: Debian 12 legacy GTK3/WebKit2GTK 4.1 native build, CLI smoke, WebView bridge, and database reopen passed in run [42671658275](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42671658275). Only 1/8 matrix lanes ran; overall workflow is FAILURE.
- [x] Partial SQLite evidence: Windows modernc migration/driver tests passed in run [42671658166]; the other expected matrix cells were absent and the overall workflow is FAILURE. This is not evidence for the main Restore package.
- [ ] Resolve the missing GitHub Actions matrix jobs and obtain a real Ubuntu + Windows Root CI run before marking the new tests verified.
- [ ] Implement and test Linux parent-directory fsync; establish a documented Windows namespace durability barrier or keep Windows Restore unavailable.
- Restore remains disabled. No executor, startup recovery, app-level Restore service, CLI/GUI Restore, or main merge.


## Continuation — Linux no-replace directory durability barrier — 2026-11-09

- [x] Add parent-directory `fsync` after Linux `renameat2(RENAME_NOREPLACE)`, using the already-pinned `openat2` directory descriptor rather than reopening a path.
- [x] Add Linux tests for successful directory-descriptor sync and invalid-descriptor error propagation.
- [ ] Verify the Linux move + fsync and verified-identity tests in a real Ubuntu Root CI job, including race detection.
- [ ] Verify the cross-platform identity/verified-move tests in a real Windows Root CI job.
- [ ] Establish a documented Windows namespace durability barrier with equivalent no-replace and handle-binding guarantees, or keep Windows Restore unavailable.
- The Linux implementation is present but not CI-verified. A sync error occurs after the rename may have changed the namespace; the move returns an error and preserves the destination for journal/recovery inspection.
- Restore remains disabled. Do not start the filesystem executor, startup recovery, or GUI/CLI Restore, and do not merge to main.


## Continuation — CI audit and Linux regression-test restoration — 2026-11-09

- [x] Restore the Linux regression test rejecting a symlinked containing directory while retaining the directory-fsync tests.
- [x] Audit actual completed Root, SQLite-driver, Linux distro, and Wails workflow jobs for commit `6bb79ce73ea558bb07b2d24e889ea0c85f2013fc`.
- [ ] Obtain a new Root CI run where both Ubuntu and Windows matrix jobs are actually materialized and complete.
- [ ] Run the restored symlink-parent regression and Linux directory-sync tests in Ubuntu CI.
- [ ] Establish a documented Windows namespace durability barrier with equivalent no-replace and handle-binding guarantees, or keep Windows Restore unavailable.
- Root CI's only materialized Ubuntu job passed all steps, but the run reports failure and no Windows job was created. SQLite driver evaluation's three materialized jobs passed, including two Windows jobs, but they do not exercise Restore filesystem code. All seven materialized Linux distro jobs passed. Wails workflow failed with zero jobs.
- Restore remains disabled. Do not start the executor, startup recovery, GUI/CLI Restore, or merge to main.


## CI verification — restored Linux regression and cross-platform Restore tests — 2026-11-09

- [x] Run restored Linux symlink-parent regression and Linux directory-sync tests in Ubuntu Root CI; package passed in `go test ./...` and `go test -race ./...`.
- [x] Run Root CI on both Ubuntu and Windows; both jobs completed successfully, including `go test ./...`. Windows SQLite package tests passed.
- [x] Verify all four SQLite driver-evaluation jobs (modernc/ncruces on Ubuntu/Windows); all passed.
- [ ] Complete Wails v3 native build proof on Ubuntu and Windows (run #42682591267 was still in progress at last check).
- [ ] Complete Linux distribution compatibility matrix (run #42682591212 was still in progress at last check).
- [ ] Establish a documented Windows namespace durability barrier with equivalent no-replace and handle-binding guarantees, or keep Windows Restore unavailable.
- Root CI run: https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42682590849. SQLite driver evaluation: https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42682590841.
- Windows Root tests validate the current Windows identity/verified-move code, not namespace crash durability. Restore remains disabled. Do not start the executor, startup recovery, GUI/CLI Restore, or merge to main.


## Follow-up — Wails Windows native build proof — 2026-11-09

- [x] Wails v3 native application build, Windows CLI dispatch smoke test, and executable verification passed on Windows in run #42682591267.
- [ ] Complete the Ubuntu Wails build and Linux WebView/SQLite smoke tests in run #42682591267.
- [ ] Complete the remaining Linux distribution matrix in run #42682591212.
- Root CI and SQLite driver evaluation remain green for the tested code commit. Windows native build success does not resolve the separate Windows Restore namespace-durability gate.
- Restore remains disabled. No executor, startup recovery, GUI/CLI Restore, or main merge.


## Follow-up — Wails platform proof completed — 2026-11-09

- [x] Complete Wails v3 native build proof on Ubuntu and Windows. Ubuntu live WebView bridge/database reopen smoke test passed; Windows native build, CLI dispatch, and executable verification passed.
- [x] Complete Arch Linux, Fedora 44 GTK4, and Debian 13 desktop compatibility jobs.
- [ ] Complete remaining Linux distribution jobs in run #42682591212 (Ubuntu 22.04, openSUSE Tumbleweed, Fedora legacy GTK3, Ubuntu 24.04, Debian 12; some still active/queued at last check).
- Windows namespace durability remains an independent hard gate. Restore stays disabled; no executor, startup recovery, GUI/CLI Restore, or main merge.


## Verification update — Linux distribution matrix completed — 2026-11-09

- [x] Complete all 8 Linux distribution/GTK-WebKit matrix jobs in run [42682591212](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42682591212). All eight succeeded, including native app build, CLI dispatch, and WebView bridge/database reopen smoke tests.
- [x] Reconfirm branch HEAD after CI: `10b301a32477a53a70f9284e74786c7a6e611ab5`; CI code under test is `f1eb8179a3a95e5cabfa19baebbade03e97b8bf5`, with later commits documentation-only.
- [ ] Establish a documented Windows namespace durability barrier that preserves handle-bound no-replace semantics, or retain Windows Restore as unavailable.
- [ ] Keep Restore disabled until the required Linux and Windows safety gates are both met. Do not start executor, durable journal integration, startup recovery, GUI/CLI Restore, or merge to main before then.

### Windows contract review — 2026-11-09

- `FILE_RENAME_INFORMATION_EX` documents no-replace when the replace flag is omitted, but publishes no write-through/durability flag.
- `MoveFileExW(MOVEFILE_WRITE_THROUGH)` has broad “moved on disk” wording, while its explicit flush guarantee is for copy-and-delete moves. The contract does not unambiguously establish same-volume rename namespace durability; the API is path-based and cannot replace the current handle-bound primitive without weakening source/destination identity guarantees.
- `NtFlushBuffersFileEx` requires write/append access on the handle. `NtCreateFile` prohibits requesting file-write/file-append rights for directories and prohibits generic access rights for directory opens. No documented, ordinary-user directory flush access recipe was found.
- `FLUSH_FLAGS_FILE_DATA_SYNC_ONLY` is invalid for directory handles; `ReplaceFileW` says `REPLACEFILE_WRITE_THROUGH` is unsupported.
- Microsoft Q&A clarification pages were treated as questions, not as authoritative engineering answers. The unresolved point is a missing documented API contract, not a claim about NTFS's internal capabilities.
- No path-based fallback, overwrite-capable fallback, or undocumented directory flush is accepted. Restore remains disabled.


## In-place SQLite restore research — 2026-11-09

- [SQLite Online Backup API](https://www.sqlite.org/c3ref/backup_finish.html) holds a write transaction on the destination for the backup operation. If the operation is finished before `sqlite3_backup_step()` returns `SQLITE_DONE`, SQLite rolls back the incomplete destination transaction. The tests exercise both this rollback path and a completed backup followed by abrupt process termination.
- [SQLite backup documentation](https://www.sqlite.org/backup.html) states that a destination in WAL mode cannot be backed up from a source with a different page size (`SQLITE_READONLY`). The implementation in [SQLite backup.c](https://github.com/sqlite/sqlite/blob/master/src/backup.c) attempts to align destination page size and contains logic to handle different source/destination page sizes when the destination is not WAL.
- [SQLite PERSIST journal mode](https://sqlite.org/atomiccommit.html) retains the rollback journal and commits by overwriting its header with zeros rather than deleting the journal file. This avoids a directory-entry deletion at commit. The [journal_mode pragma documentation](https://www.sqlite.org/pragma.html#pragma_journal_mode) distinguishes PERSIST from WAL: WAL mode persists across reopen; PERSIST must be selected again on the restore connection.
- The test result confirms the target file identity remains unchanged during in-place restore. A 4096-byte target accepts a 1024-byte source in PERSIST mode; after closing/reopening, the target reports 1024-byte pages and the expected data. The same mismatch is rejected in WAL mode without changing the previous target.
- [SQLite Win32 VFS source](https://sqlite.org/src/file/src/os_win.c) shows `winSync` calling `FlushFileBuffers` on the file handle. Unlike the Unix VFS sync path, no parent-directory sync is visible in that Windows routine. PERSIST avoids journal filename deletion during commit, but the first journal-file creation and the durability of its directory entry still need explicit scrutiny. The process-termination tests are not power-loss tests.
- Independent blocker: the current [Windows journal publisher](https://github.com/SoufianoDev/OhMyFreeAI/blob/foundation/bootstrap/internal/infrastructure/sqlite/restore_journal_publish_windows.go) publishes JSON journal updates using `MoveFileExW(MOVEFILE_REPLACE_EXISTING|MOVEFILE_WRITE_THROUGH)`. The Microsoft documentation reviewed in the previous finding does not establish same-volume rename namespace durability. In-place database restore alone does not resolve that journal-publication gap.

### Candidate direction — not approved for implementation

Investigate an in-place restore protocol using SQLite's backup API with a pre-existing PERSIST rollback journal, plus a durable transaction marker that can distinguish the old database from the candidate after restart. Candidate/rollback snapshot creation and transaction-state publication still need a proven no-loss protocol. A database-resident marker or preallocated fixed-slot journal may avoid per-phase path renames, but neither is approved yet.

Do not treat this probe as proof of power-loss safety. Keep Restore disabled and do not start the Restore executor, journal integration, startup recovery, UI/CLI work, or merge until the complete platform gates are met.


## 2026-11-09 23:55Z — Windows relative rename follow-up

- The previous Win32 class-22 rename encoded an absolute destination path and could re-resolve a renamed ancestor after the directory guard check. That approach is removed.
- The Windows move and journal-publish paths now use native `NtSetInformationFile` with `FileRenameInformationEx` class 65, the retained destination directory handle in `RootDirectory`, and a simple relative destination leaf.
- The source is opened from the current path of the pinned directory handle. Its final handle path and the pinned directory handle path are checked again after open; the parent is checked again immediately before rename.
- The source handle keeps `FILE_FLAG_WRITE_THROUGH`; source buffers are flushed before rename. This follows Microsoft's documented NTFS metadata-flush behavior for write-through requests, without claiming stronger hardware/power-loss guarantees.
- Regression tests cover an ancestor rename with a replacement tree, rejection of a decoy source handle, and journal replacement using the pinned directory handle.
- CI on base `0e3e2868e6a74c9fdae698b314c987fe39391ddd` is green: Root CI Ubuntu+Windows; SQLite drivers 4/4; Wails Ubuntu+Windows; Linux distribution matrix 8/8. These results do not cover this new Windows change.
- **Blocking gate:** run and inspect fresh Root CI on the new commit, especially Windows Go tests. Keep Restore disabled and do not begin executor/journal recovery/UI/CLI integration or merge to main until the platform safety gates are met.


## 2026-11-10 00:12Z — Windows Root CI test correction

- Root CI on `79c3e6f3e5b8e6420bb965a112aba8f4e6664be4` passed Ubuntu but Windows failed in two regression-test setup steps: `os.Rename(parent, movedParent)` returned `Access is denied` while a descendant directory handle was open. The failure occurred before the tests exercised rename-to-target behavior.
- Rework the regressions to rename the pinned destination directory itself, then create a replacement at its former path. Existing Windows test coverage already verifies that a retained directory handle can continue resolving children from the original directory after that directory is renamed.
- Verify the rename destination remains attached to the original directory handle and never lands in the replacement tree. Keep a separate decoy-handle rejection test.
- Correct accidental extra indentation in the Windows source-open declarations.
- Base commit's other CI: SQLite 4/4, Wails 2/2, Linux distro matrix 8/8. Fresh Root CI is required for this test-only correction.
- Restore remains disabled; no executor, startup recovery, UI/CLI integration, or merge to main.


## 2026-11-10 00:15Z — Windows directory rename test ordering

- Root CI `42726626677`: Ubuntu succeeded; Windows failed in the new regression when it tried to rename a directory while a file handle inside that directory remained open.
- Microsoft FILE_RENAME_INFORMATION documentation explicitly describes restrictions on renaming directories containing open files. The test must not violate that platform rule.
- Reorder the regression: retain the directory handle, rename the directory before opening its source file, create a replacement directory/decoy at the old path, then open the source from the pinned directory handle and execute the handle-relative rename.
- The decoy validation test uses the same rename-before-open order. No production code changed.
- Run fresh Windows Root CI; do not mark Windows safety verified until Go tests pass.
- Restore remains disabled; no executor, startup recovery, UI/CLI integration, or merge to main.


## 2026-11-10 — Verification and JSC signal handling

- [x] Correct the Windows directory-rename regression ordering to respect Windows' open-file rename restrictions.
- [x] Verify final Windows handle-relative no-replace rename, decoy rejection, and journal relative replacement in Windows Root CI.
- [x] Root CI on `410dbf88d091e012f360fe5f3fe409da05811615`: Ubuntu + Windows SUCCESS; Go vet/tests/build, Python tests, frontend syntax and architecture checks passed; Ubuntu race detection passed.
- [x] SQLite driver evaluation on the same commit: modernc/ncruces × Ubuntu/Windows 4/4 SUCCESS.
- [x] Wails v3.0.0 platform proof on the same commit: Ubuntu + Windows SUCCESS; Linux live bridge and database reopen smoke passed; Windows native build/CLI smoke passed.
- [x] Linux distribution compatibility matrix on ancestor `79c3e6f`: 8/8 SUCCESS; no production code changed in subsequent test/planning commits.
- [x] Investigate `Overriding existing handler for signal 10`: verified Wails v3.0.0's upstream fix leaves JSC's SIGUSR1 handler alone, reapplies Go-compatible SA_ONSTACK flags to other relevant signals during first WebView initialization, and re-applies after page load. No arbitrary `JSC_SIGNAL_FOR_GC` override is warranted.
- [ ] Keep Restore disabled until full namespace durability, post-move identity, journal recovery and platform safety gates are independently complete. CI success is not a power-loss guarantee.
- No Restore executor, startup recovery, UI/CLI Restore, or merge to main.


## 2026-11-10 07:11Z — Restore platform-gate closure and current CI

- Verified branch head `9ca1f7e6de8ecca00970b3201601ca70f31ddb95` on `foundation/bootstrap`; latest commit message: `test(sqlite): use private restore test directories`.
- Root CI [42772101619](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42772101619): Ubuntu and Windows jobs SUCCESS. Ubuntu passed vet, Go tests, race detector, build, Python compile/tests, frontend syntax and architecture checks. Windows passed vet, Go tests, build, Python compile/tests, frontend syntax and architecture checks; Linux-only race step skipped as expected.
- SQLite driver evaluation [42772101510](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42772101510): 4/4 modernc/ncruces × Ubuntu/Windows jobs SUCCESS.
- Wails platform proof [42772101659](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42772101659): 2/2 jobs SUCCESS. Linux native build, CLI smoke, executable verification, WebView bridge and database reopen passed; Windows native build, CLI smoke and executable verification passed.
- Linux distribution compatibility [42772101557](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42772101557): 8/8 distro jobs SUCCESS (Debian 12/13, Ubuntu 22.04/24.04, Fedora 44 GTK3/GTK4, Arch rolling, openSUSE Tumbleweed).
- Linux no-replace move now fsyncs the pinned parent-directory FD after rename. Windows source open uses native FILE_WRITE_THROUGH, FlushFileBuffers, and the same retained handle for NtSetInformationFile(FileRenameInformationEx=65) with no replacement. **Superseded by the 2026-11-10 15:45Z documentation re-review:** the cited Microsoft contracts do not explicitly establish durability of the parent-directory namespace entry for this rename, so the Windows namespace-durability gate remains unresolved.
- No transaction executor, automatic startup recovery, process-death test matrix, or GUI/CLI Restore path exists. Restore remains disabled.
- GitHub compare reports 804 commits ahead and 0 behind main; no open PR exists. Do not merge the branch wholesale. The first real testable delivery must be curated selectively.
- Superseded by the 2026-11-14 qualification checkpoint below: SQLite PERSIST was rejected for the pinned production driver; the retained JSON ledger now has cross-process serialization and no-follow readers; and the fixed-local-NTFS write-through rename contract is documented. The filesystem transaction executor is now the next engineering unit. Restore remains disabled until its full Linux/Windows recovery matrix passes.


## 2026-11-13 verification update

- The requested historical Root CI run `42419106009` on `f5396ee` is complete and passed on Ubuntu and Windows (2/2).
- Current branch HEAD `21fdfb44bfc9da20bb94777092dcb78ee93b0e7e` has four successful workflow runs on that exact SHA: Root CI 2/2 ([43377131882](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43377131882)), SQLite driver evaluation 4/4 ([43377131804](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43377131804)), Wails platform proof 2/2 ([43377131897](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43377131897)), and Linux distribution compatibility 8/8 ([43377131790](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43377131790)).
- StoreController integration is complete and revalidated: 16 controller tests plus the backup archive publication/drain test; Wails composition root, AppService, configuration and backup paths use the controller as intended.
- Cross-process serialization for the retained JSON ledger is implemented with `restoreJournalLease`, Linux `flock`, Windows `LockFileEx`, and subprocess exclusion tests. Root CI's SQLite package passed on both OSes, and Ubuntu race detection passed. This closes the earlier missing-lock item, but the future executor must hold one lease across the whole transaction.
- Superseded 2026-11-14: PERSIST was rejected after the pinned modernc driver followed a PERSIST sidecar symlink on Windows and modified its external target. The Windows fixed-local-NTFS write-through metadata contract is documented at the OS API level; it is not a hardware-independent power-loss guarantee.
- Next: implement the isolated filesystem transaction executor against the retained JSON ledger. Do not add startup recovery, GUI/CLI Restore, or enable Restore until the complete failure-injection and process-death/restart matrix passes on Linux and Windows.


## 2026-11-13 14:12Z — PERSIST sidecar symbolic-link capability probe

### Probe implementation
- Added `TestPersistentSidecarSymlinkProbe` to the isolated `tests/sqlite-driver-eval` module in commit [cf034e4](https://github.com/SoufianoDev/OhMyFreeAI/commit/cf034e4bdbf7191731636f751a4cc54b1711d07f).
- The probe provisions a PERSIST journal, replaces the sidecar path with a symbolic link to a separate sentinel file, then attempts to re-enable PERSIST and commit a write. It records whether the target changed and whether the sidecar path remains a symlink.
- This is deliberately a diagnostic capability probe: a green matrix means the probe executed, not that every driver passed the no-follow requirement.

### Exact matrix observations
- modernc / Ubuntu: `PRAGMA journal_mode=PERSIST` returned “unable to open database file”; the symlink remained and the external target was unchanged.
- ncruces / Ubuntu: same fail-closed observation; symlink remained and the external target was unchanged.
- ncruces / Windows: PERSIST activation and the write succeeded; the sidecar path no longer remained a symlink, while the external target was unchanged. This driver removed/replaced the link entry rather than modifying its target.
- modernc / Windows: PERSIST activation and the write succeeded; the symlink remained and the external target changed. The pinned production driver followed the PERSIST sidecar symlink on Windows.

### Decision
- Reject SQLite PERSIST as the cross-platform Restore journal protocol with the currently pinned production driver (`modernc.org/sqlite`). The Windows result violates the required no-follow boundary.
- Do not switch production to ncruces based on this probe. It is only an evaluation candidate, and its Windows behavior differs from Linux; no production driver change is approved.
- Keep the retained JSON ledger as the current journal implementation while its Windows namespace-durability contract remains unresolved. Do not build the Restore executor on top of an unqualified PERSIST sidecar.
- The probe does not test a race that swaps the sidecar after preflight, nor does it establish power-loss durability.

### CI evidence
- Root CI [43440257027](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43440257027): Ubuntu + Windows SUCCESS (2/2). Logs show the SQLite production package passed on both systems; Ubuntu race detection, build, Python tests, frontend syntax and architecture checks also passed.
- SQLite driver evaluation [43440257066](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43440257066): modernc/ncruces × Ubuntu/Windows SUCCESS (4/4). The logs contain the four probe outcomes above.
- Wails and Linux distribution workflows were not triggered by this test-only change.
- No production Restore code changed. Restore remains disabled.


## 2026-11-14 — journal qualification and executor handoff

This section supersedes the stale 2026-11-12 status snapshot and the earlier 2026-11-13 statements that the PERSIST sidecar and Windows namespace-metadata gates were still open.

### Verified branch and CI
- Current code head: `cfcaa4be5f01128cf28ff08633e903b8e325a0ae` on `foundation/bootstrap`.
- The preceding code head `865c745cdeba899a6abdb4326af16f8ec89250a7` passed Root CI 2/2 ([43564870024](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43564870024)), SQLite driver evaluation 4/4 ([43564870094](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43564870094)), Wails 2/2 ([43564870013](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43564870013)), and Linux distribution compatibility 8/8 ([43564870022](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43564870022)).
- The current code head `cfcaa4b` passed Root CI 2/2 ([43565534118](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43565534118)), Wails 2/2 ([43565533969](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43565533969)), and Linux distribution compatibility 8/8 ([43565533971](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43565533971)). The SQLite matrix was not triggered by the script-only follow-up; its exact-head evidence remains the 4/4 run on `865c745`.

### Journal decision
- Retain `restore-journal.json` as the production journal protocol.
- Reject SQLite rollback-journal PERSIST for the pinned production driver. The isolated symlink probe showed modernc on Windows followed the PERSIST sidecar symlink and changed the external sentinel. ncruces behaved differently across OSes and is not approved as a production driver replacement.
- The JSON ledger now has Linux `flock` and Windows `LockFileEx` cross-process serialization. The executor must hold one lease across the entire transaction, not acquire/release it around individual writes.
- Linux and Windows no-follow readers inspect the ledger through safe handles. Windows error classification now maps directory/reparse entries to the intended invalid-ledger result.
- Windows lock-file validation now rejects hard-linked lock files; a regression test covers the link-count invariant on both supported CI platforms.
- The Windows fixed-local-NTFS write-through metadata barrier is documented in `RESTORE_RECOVERY_EXECUTOR.md`. It is an OS-level write-through request, not a guarantee against hardware/controllers that fail to honor flushes. Other Windows filesystem providers remain unsupported.

### Regression and CI reliability fixes
- The Windows journal-reader directory case was fixed by mapping the native directory status to `ErrRestoreJournalInvalid`; the exact code head `4e0ffbe` passed all four workflow families.
- A Debian 12 desktop smoke failure was traced to the test harness observing the marker immediately after Go's `os.WriteFile` created/truncated it but before the content write completed. Empty means “write in progress”; malformed non-empty content remains an error. The parser now treats only the empty window as pending, and a Python regression test covers it.
- Root CI logs on `cfcaa4b` report 16 Python tests passing. The Debian 13 WebView smoke log shows two successful bridge invocations and `WEBVIEW_REOPEN_PASS`; the full Linux matrix passed 8/8.

### Next engineering unit
Implement the isolated Restore transaction executor specified in `docs/architecture/RESTORE_RECOVERY_EXECUTOR.md`: hold the journal lease and StoreController exclusive lease for the full transaction; verify archive/candidate/previous identities through no-follow handles; persist intent before every namespace mutation; use only no-replace moves and verify each moved identity before SQLite opens; reopen and validate the published Store; and perform journaled quarantine/rollback on failure. Add failure-injection and abrupt-process-death/restart tests on Linux and Windows. Do not wire startup recovery or GUI/CLI Restore. Restore remains disabled.


## 2026-11-14 — move-error and staging-quarantine qualification

- [x] Recheck requested historical Root CI 42419106009 on f5396ee: Ubuntu and Windows jobs completed successfully; all steps passed.
- [x] Revalidate StoreController/Wails/AppService/config/backup integration and its 16 controller tests plus archive-publication drain test. Integration stage remains complete.
- [x] Add a private platform move-fault seam, nil in production.
- [x] Linux seam injects after renameat2(RENAME_NOREPLACE) and before parent-directory fsync.
- [x] Windows seam injects after the handle-bound NTFS write-through rename returns and before post-move identity verification; it does not claim a pre-barrier failure on Windows.
- [x] Make candidate-publication move errors fail closed rather than attempting rollback from an uncertain namespace state.
- [x] Add before/after-namespace error tests for all five no-replace move roles and verify recovery planning plus preserved content identities.
- [x] Add the staging-to-quarantine abrupt-process-death point.
- [ ] Verify Root CI run [43609032459](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43609032459) on both Ubuntu and Windows; inspect all failed-step logs if any.
- [ ] If CI passes, continue with restart reconciliation implementation and exhaustive recovery matrix. Keep Restore disabled and do not wire startup, Wails, GUI or CLI.

Code/test commit: [e65497f](https://github.com/SoufianoDev/OhMyFreeAI/commit/e65497f9c853904badb286db111193320d168bc1). At the time of this update, Ubuntu was in progress at Go setup and Windows was queued; no test result is claimed. No local test execution is claimed.


## 2026-11-14 — exact-head move-fault CI verification

- [x] Root CI [43609032459](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43609032459) on code/test commit e65497f completed successfully: Ubuntu 1/1 and Windows 1/1.
- [x] Ubuntu: Go vet, Go tests, race detector, build, Python compile/tests, frontend syntax and architecture checks all passed. SQLite package test: 3.306s; race package test: 16.402s.
- [x] Windows: Go vet, Go tests, build, Python compile/tests, frontend syntax and architecture checks all passed. SQLite package test: 30.724s. Linux-only race step skipped as expected.
- [x] Inspect both job summaries and logs; no failed steps.
- No Wails, SQLite driver evaluation or Linux distro workflow was triggered by this internal SQLite-only change. The preceding exact code/test head 10b8fa2 had 16/16 successful jobs across Root, SQLite driver, Wails and Linux distribution workflows.
- Code/test head: e65497f. Latest branch HEAD after planning/docs updates: 5d81500655a2e2bf3f870f6658a0f29c9169117f.
- Branch comparison: 919 ahead, 0 behind main. No main change, merge or force-push.

### Next
- [ ] Design and implement an isolated restart-reconciliation executor. Hold one journal lease, validate every artifact with no-follow handles, use only planner-approved no-replace operations, persist intent before mutation and completion after verification, and keep StoreController unavailable until the target database is verified.
- [ ] Add process-death/restart coverage for each recovery move and journal transition on Linux and Windows.
- [ ] Keep startup recovery and GUI/CLI Restore unwired until the full safety matrix passes.


## 2026-11-15 — recovery restart and fault-injection qualification

- [x] Recheck branch head `6ceaf9a0b58203c81582efa3faed22116bf1a031`; no open PRs, no other active workflow runs, and no conflicting active branch work were found.
- [x] Add subprocess recovery restart tests at nine boundaries covering previous preservation, intent publication, candidate quarantine from target/staging, rollback restoration, Store open, rollback completion, and committed Store open.
- [x] Add 14 recovery fault-injection/retry cases covering journal write failures, pre-move and post-namespace move failures for each recovery move, and Store-open failures. Verify journal phase and all four artifact identities before retry.
- [x] Root CI [43692619191](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43692619191): Ubuntu and Windows passed (2/2); Ubuntu race detector passed.
- [x] SQLite driver evaluation [43692619280](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43692619280): 4/4.
- [x] Wails platform proof [43692619207](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43692619207): 2/2.
- [x] Linux distribution compatibility [43692619203](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/43692619203): 8/8. Native desktop build, CLI smoke and WebView-to-Go/database-reopen smoke passed across all configured lanes.
- [x] Diagnose the Root CI failure on `71bfcfa`: ordinary read-only candidate validation left SQLite WAL sidecars, causing the following transaction step to reject the target. Fix at `eeeae13` uses immutable read-only validation for the closed candidate, then an existing-only open and configuration validation. Current exact-head CI is green.
- [x] Update the current plan to reflect the implemented transaction and recovery executors; older dated checkpoints remain historical.
- No Restore startup wiring, GUI/CLI Restore exposure, or main merge was added. Restore remains disabled.

### Next

- [ ] Finish the remaining ambiguity/no-follow race and unsupported-provider cases in the recovery executor.
- [ ] Verify first-database/no-previous-database recovery remains manual-review-only and preserves candidate evidence.
- [ ] Integrate the real backup archive inspector/candidate builder through an isolated application-level Restore service, without exposing a user action.
- [ ] Add startup recovery before canonical Store open only after the full platform safety matrix is complete.
- [ ] Design explicit safe export/retention before the bounded JSON ledger reaches its cap.


## 2026-11-15 — first-database restart policy

- [x] Recheck the requested historical Root CI run `42419106009`; Ubuntu and Windows both completed with all steps successful.
- [x] Re-review StoreController/Wails/AppService/config/backup lease integration and its 16 controller tests plus backup drain test; this phase is already complete.
- [x] Make committed first-database restart recovery manual-review-only, consistent with earlier first-database phases.
- [x] Add executor regression coverage for prepared, staging, publishing, published, quarantined, reopening and committed first-database artifacts; assert no SQLite open, no move, no journal write, and no evidence change.
- [ ] Verify exact code/test head `42147530aca221e6144b7a0b700f0dc11dbce1eb` through all triggered GitHub workflows. Current runs: Root `43724588470` pending; Wails `43724588405` queued; SQLite `43724588417` queued; Linux distributions `43724588493` queued/in progress. Inspect Ubuntu/Windows jobs and logs when available; fix any failures before proceeding.
- [ ] Audit hard-link handling in both no-follow identity readers. The current readers reject symlink/reparse and non-regular files, but the reviewed implementations do not currently enforce a single-link invariant for database artifacts. Add cross-platform hard-link tests and reject multi-link artifacts if the platform metadata supports it.
- [ ] Complete remaining source-leaf substitution, destination-collision, unreadable/mismatched artifact and unsupported-provider tests on Linux and Windows. Keep Linux's post-move content verification boundary explicit; do not claim all same-user races are eliminated.
- [ ] Only after the safety matrix passes, wire the real backup archive inspector/candidate builder through an isolated application-level Restore service without exposing a GUI/CLI action.
- [ ] Keep startup recovery and all Restore user entry points disabled until the full recovery matrix and app-level integration are independently verified on Linux and Windows.


## 2026-11-18 14:36 UTC — historical CI, StoreController and latest branch recheck

- Rechecked the user-requested historical Root CI [#42419106009](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42419106009) through the GitHub connector. The Ubuntu and Windows jobs are both completed with conclusion `success`; all 18 reported steps in each job succeeded. Job logs report 15 Python tests on each platform. This is evidence for commit `f5396ee592b9b9756779f67aeabd6d7167520c40`, not for the current branch tip.
- Re-read `store_controller.go` and all 16 tests in `store_controller_test.go`: shared/exclusive drain, writer preference, cancellation, nil Store rejection, replacement under exclusive lease, close/drain, verified replacement on operation error, fail-closed nil/panic handling, shared-lease release on panic, concurrent stress, config round-trip and Load/Save drain.
- Re-read the Wails composition root, AppService, configuration service, CLI backup composition, and `CreateWithStoreController`. The Wails composition root creates one controller after open/migration and closes through it; AppService retains the controller; config uses it as the repository; CLI/Wails backup export holds the shared lease around the complete archive creation and publication. `TestManagerCreateWithStoreControllerDrainsBeforeClose` covers the publication barrier. This integration phase is already complete; no duplicate code was added.
- Current branch tip is `78cfcfc620f6a74aeef785223652d9edf930972c` (`docs(progress): record host qualification CI and platform commands`). Compared with `main`, the branch is 967 commits ahead and 0 behind. `main` remains `a1b12fbe5dd854c4619463eb1c7cccc0bd951941`; GitHub search returned no open PRs.
- Root CI [#44252721602](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/44252721602) targets the exact current branch tip and completed successfully: Ubuntu and Windows 2/2. Both passed Go vet/tests/build, Python 22/22, frontend syntax, architecture checks and local Markdown links across 48 files. Ubuntu passed `go test -race ./...`; Windows skipped only the Linux-specific race step. Both job logs were inspected; no failed steps.
- The only commit after host-qualification runbook commit `549006b` changes `progress.md`, `task_plan.md` and `DESKTOP_BUILD.md`; no production code changed. No new code workflow or local test was run in this follow-up.
- The remaining next gate is still real-host qualification: Linux WebKit sandbox enabled in a logged-in desktop session, Windows WebView2 on fixed local NTFS with ACL evidence, and tests on the actual state-directory filesystem. No desktop host or live Google Colab Free runtime is attached to this execution. GitHub Xvfb evidence is not a substitute because its smoke process disables the WebKit sandbox. Colab Free is not a substitute for either desktop GUI host.
- After host qualification, continue with installer/upgrade/uninstall safety and explicit manual journal export/retention before the 256-record / 1 MiB cap. Do not prune evidence automatically.
- Restore remains disabled and unwired to Wails, GUI, CLI and startup recovery. No production code changed, no merge or force-push was performed, and `main` was not modified.

## 2026-11-26 14:33 UTC — historical CI, exact code-head verification and StoreController review

- Rechecked historical Root CI [#42419106009](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42419106009) through the GitHub connector. Checkout logs identify branch `foundation/bootstrap` and exact commit `f5396ee592b9b9756779f67aeabd6d7167520c40`. Ubuntu job `128543483467` and Windows job `128543483323` both completed successfully. The job-steps endpoint returns **18 steps per job**, all successful; this corrects the prior Nov 25 note that mistakenly stated 17. Full logs were fetched (32,250 and 33,346 characters); Python reported 15 tests on each OS, Go vet/test/build succeeded, and no error annotations, Go failures or non-zero exit markers were found.
- Re-verified Root CI [#45413656706](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/45413656706) on exact code/test commit `8b498f4d62ee14af5569ccde2aabba1bee20ed68`. Ubuntu job `138513900926` and Windows job `138513900229` completed successfully (2/2), with 20 steps each. Full logs (38,137 and 36,961 characters) show Python 27/27 on both platforms, successful Go package tests/vet/build, Ubuntu race detection success, and no error markers. Windows does not run the Linux-only race step.
- GitHub compare from `8b498f4` to `foundation/bootstrap` reports three commits ahead / zero behind; only `progress.md` and `task_plan.md` changed. Compare from the previously recorded `89e5c10` reports two commits ahead and the same planning-only file set. No production source changed after the exact code/test head; #45413656706 therefore remains applicable to the current code tree. No new CI run was triggered for this docs-only checkpoint.
- Compare against `main` (`a1b12fbe5dd854c4619463eb1c7cccc0bd951941`) reports 993 commits ahead / zero behind. Open PR search returned zero.
- Re-read StoreController (blob `3d5fd9d2cfc7e22949799a776107debea7533acc`) and all 16 tests (blob `d105e4ee2a9dd6c91f6c5e69cbc719e1800df6cf`). Confirmed shared/exclusive leases, drain, writer preference, cancellation, nil-store rejection, exclusive replacement, stale-store rejection after replacement/close, verified rollback publication, fail-closed panic/nil behavior, panic-safe release, stress, Config Load/Save and drain coverage.
- Re-read Wails composition root (`edceedbfcfc0c94ad6ccf70453adf95fc07c5728`), AppService (`88a3274d7b1a55dc9ddf1d5bfe6582e166b5ad81`), config service (`89f7f71c25bc88d251721d535860ef36587d87ad`), backup archive (`1c76a0c7e6d6dcf20c9a74ae32a87a9a8aa859ed`) and archive drain test (`bf81900a22d4b3b6dc8ff968d368addaac19daba`). StoreController integration is already complete; no duplicate production implementation was added.
- The next gate remains real-host qualification using the procedures in `docs/architecture/DESKTOP_BUILD.md`: Linux GNOME/Wayland with WebKit sandbox enabled and actual state filesystem, then Windows WebView2 as a normal user on fixed local NTFS with persistent ACL evidence. This execution has no attached desktop host, self-hosted runner or live Colab Free runtime. No local or real-host tests were run or claimed.
- Existing Restore journal/transaction/recovery components remain isolated. No new Durable Restore Journal integration, startup recovery, GUI/CLI Restore exposure or Restore UI was started. Restore remains disabled.
- No production source changed. No `main` modification, merge or force-push occurred.



## 2026-11-28 — historical CI and StoreController recheck

- [x] Rechecked historical Root CI #42419106009 on exact commit f5396ee; Ubuntu and Windows completed successfully with all 18 returned step objects and complete logs inspected.
- [x] Rechecked the latest branch Root CI #45413656706 on code/test head 8b498f4; Ubuntu and Windows passed, including Ubuntu race detection and Python 27/27 on both.
- [x] Compared current HEAD 2267a54 with the tested code head: seven planning-only commits, zero commits behind; compared the branch with main: 997 ahead, zero behind.
- [x] Re-reviewed all 16 StoreController tests and Wails/AppService/config/backup lease integration. The integration stage remains complete; no duplicate production implementation was added.
- [ ] Run real-host Linux GNOME/Wayland + WebKit sandbox qualification and actual state-filesystem tests.
- [ ] Run real-host Windows WebView2 + NTFS/ACL qualification and actual state-filesystem tests.
- Keep Restore journal/recovery components isolated and all Restore entry points disabled until both host/provider gates pass. No desktop hosts or live Colab Free runtime are attached to this execution; no host test is claimed.


## Scheduled continuation: 2026-11-30T14:07Z

### Requested historical Root CI

- Re-fetched [Root CI #42419106009](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/42419106009) through the GitHub connector. Run metadata confirms run number 185, branch `foundation/bootstrap`, exact commit `f5396ee592b9b9756779f67aeabd6d7167520c40`, status `completed`, conclusion `success`.
- Ubuntu job `128543483467` and Windows job `128543483323` both completed successfully. The jobs endpoint returned **18 successful step objects per job** (step numbers 1–13 and 23–27).
- Re-fetched both complete decoded logs: Ubuntu **32,250 characters**, Windows **33,346 characters**. Go vet, Go tests and Go build succeeded; Python reported **15 tests** on each platform; JavaScript syntax and architecture checks succeeded. Neither log contained `FAIL`, `##[error]`, fatal/panic markers or non-zero process-exit markers. The requested run was already complete; no retry was needed.

### Latest Root CI and exact branch state

- Queried the branch-filtered Actions run collection. The latest Root CI returned for `foundation/bootstrap` is [#45413656706, run 497](https://github.com/SoufianoDev/OhMyFreeAI/actions/runs/45413656706), created 2026-11-24T14:24:02Z on exact code/test head `8b498f4d62ee14af5569ccde2aabba1bee20ed68`; status `completed/success`.
- Ubuntu job `138513900926` and Windows job `138513900229` both succeeded. Each returned **20 step objects**. Ubuntu passed Go vet/tests, `go test -race ./...`, build, Python **27/27**, frontend syntax, architecture checks and the 48-file local Markdown link check. Windows passed all applicable checks and skipped only the Linux-specific race-detector step.
- Re-fetched both full job logs: Ubuntu **38,137 characters**, Windows **36,961 characters**. No `FAIL`, `##[error]`, fatal/panic or non-zero process-exit markers were found.
- Compared tested code/test head `8b498f4` with `foundation/bootstrap`: **9 commits ahead / 0 behind**; the only changed paths are this plan's `progress.md` and `task_plan.md`. The branch tip is confirmed as `fa7f55117650c581c97b512304eaae2e7e77ca99` (compare reports identical refs). No production source or test changed after the successful Root CI head.
- Compared `foundation/bootstrap` with `main`: **999 commits ahead / 0 behind**. No main ref was modified. No new CI run was triggered because the post-CI commits are planning-only.

### StoreController and integration review

- Re-read `internal/infrastructure/sqlite/store_controller.go` (blob `3d5fd9d2cfc7e22949799a776107debea7533acc`) and `store_controller_test.go` (blob `d105e4ee2a9dd6c91f6c5e69cbc719e1800df6cf`). All **16** controller tests are present: shared/exclusive drain, writer preference, cancellation, nil Store rejection, replacement under an exclusive lease, close/drain and post-close rejection, verified replacement on operation failure, fail-closed nil/panic behavior, panic-safe lease release, concurrent stress, Config round-trip, and Config Load/Save drain.
- Re-read Wails composition root (blob `edceedbfcfc0c94ad6ccf70453adf95fc07c5728`), AppService (blob `88a3274d7b1a55dc9ddf1d5bfe6582e166b5ad81`), config service (blob `89f7f71c25bc88d251721d535860ef36587d87ad`), backup archive (blob `1c76a0c7e6d6dcf20c9a74ae32a87a9a8aa859ed`) and backup drain test (blob `bf81900a22d4b3b6dc8ff968d368addaac19daba`).
- Confirmed the requested integration is already complete: Wails creates one application-lifetime Controller after opening/migrating the Store; AppService retains it; Config Load/Save use Controller-backed shared leases; backup holds a shared lease through archive creation, verification and publication; shutdown drains/closes through the Controller. `TestManagerCreateWithStoreControllerDrainsBeforeClose` verifies that Close waits at the archive-publication barrier.
- No production source or tests were changed. No local test command was run in this connector-only continuation; the test evidence cited above comes from the linked GitHub Actions logs.

### Next gate and safety

- The next planned stage remains real-host qualification per `docs/architecture/DESKTOP_BUILD.md`: Linux in an ordinary logged-in GNOME/Wayland session with WebKit sandbox enabled and tests on the actual application-state filesystem; then Windows as a normal user with WebView2, fixed local NTFS and persistent ACL evidence.
- No logged-in Linux/Windows desktop, self-hosted runner or live Google Colab Free runtime is attached to this execution. No real-host, WebKit sandbox, WebView2, actual filesystem-provider or live Colab/model/SSE test was run or claimed. GitHub Actions/Xvfb/container checks do not certify these properties.
- Existing Restore journal/transaction/application-service components remain outside startup, Wails, GUI and CLI entry points. No Restore UI, startup recovery or new Restore wiring was added. Restore remains disabled pending both host/provider gates.
- No `main` modification, merge or force-push occurred.

## 2026-12-01 scheduled continuation — workflow matrix and host gate

- [x] Recheck historical Root CI #42419106009 on exact commit f5396ee; Ubuntu and Windows both passed all 18 returned step objects and their full logs were inspected.
- [x] Recheck latest branch Root CI #45413656706 on code/test head 8b498f4; both jobs passed, Python 27/27 on each OS, Ubuntu race detection passed and Windows skipped only the Linux-only race step.
- [x] Inspect latest Wails, Linux distribution and SQLite driver workflow runs: Wails 2/2, distro matrix 8/8, SQLite driver evaluation 4/4. Preserve the distinction between Xvfb/container proof and real-host qualification.
- [x] Re-review StoreController, its 16 tests, Wails/AppService/config/backup shared-lease integration and shutdown drain coverage; this implementation stage remains complete.
- [ ] Run Linux GNOME/Wayland host qualification with WebKit sandbox enabled and actual application-state filesystem evidence.
- [ ] Run Windows WebView2/NTFS/ACL host qualification as a normal user.
- Keep Restore disabled and all journal/recovery components isolated until both host/provider gates pass. No attached desktop host or live Colab Free runtime is available to this execution.
- No production source changed; no merge, force-push or main modification occurred.

## 2026-12-01 scheduled continuation — Root CI #498 and host gate

- [x] Recheck historical Root CI #42419106009 on exact commit f5396ee; Ubuntu and Windows passed all 18 returned step objects and both full logs were inspected.
- [x] Run and verify exact-head Root CI #46668060682 on a06de847: Ubuntu and Windows 2/2; Python 27/27 on each OS; Ubuntu race detector passed; Windows skipped only the Linux-specific race step; Markdown links passed for 48 files on both.
- [x] Re-review StoreController, all 16 tests, Wails/AppService/config/backup shared-lease integration and shutdown drain coverage; implementation remains complete.
- [x] Reconcile Wails proof (2/2), Linux distro matrix (8/8) and SQLite driver evaluation (4/4), preserving their Xvfb/container/Windows-GUI limitations.
- [ ] Run Linux GNOME/Wayland host qualification with WebKit sandbox enabled and actual application-state filesystem evidence.
- [ ] Run Windows WebView2/NTFS/ACL host qualification as a normal user.
- Keep Restore disabled and journal/recovery components isolated until both host/provider gates pass. No desktop host or live Colab Free runtime is available to this execution.
- No production source changed; no merge, force-push or main modification occurred.

