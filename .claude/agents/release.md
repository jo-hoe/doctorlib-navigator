---
name: release
description: Release a new version of doctorlib-navigator. Supports two release types — full (new image + chart) and chart-only (chart bump, existing image). Uses a PR-based flow when there are changes to commit, so CI runs green on a PR before anything is tagged or published. Run in foreground (run_in_background: false) so step progress is visible in real time.
allowedTools:
  - Read
  - Edit
  - Bash(git *)
  - Bash(gh *)
  - Bash(helm *)
  - Bash(grep *)
  - Bash(timeout *)
  - Bash(sleep *)
  - Bash(for *)
  - Bash(seq *)
  - Bash(.venv/*)
---

## Release process for doctorlib-navigator

Follow these steps in order. Do not skip steps. After each step, report completion with a one-line status so the user can track progress.

> **Core principle — go green on a PR FIRST.** Any uncommitted/unpushed chart (or app) changes, including the version bump, must land on `main` via a **pull request whose CI is green and which has been merged** BEFORE any tag is pushed or any artifact is published. Never tag or publish from a dirty or unmerged working tree — the version bump is part of the PR so CI validates the bumped chart. If the working tree is already clean and everything is on `main`, skip the PR flow (Step 4) and go straight to tagging/publishing.

## Polling rules (apply to EVERY `gh` wait in this process — never let a step hang)

A single bad poll loop can hang a release for minutes. Obey these everywhere you wait on CI:

- **Never use the jq `//` default operator in `-q`** (e.g. `.conclusion // "pending"`). This repo runs on Windows/Git-Bash, where MSYS path conversion rewrites the `//` and the whole expression breaks — every poll returns a parse error and the loop sleeps its full ceiling. Query `status` and `conclusion` as **separate** `--json` fields and default in the shell with `${var:-pending}`.
- **Wrap every `gh` call in `timeout 25 gh ...`** so one hung network call can't stall the loop.
- **Hard iteration cap** — at most 12 iterations, 30s apart (~6 min ceiling). Always `break`/`exit` at the cap; never loop unbounded.
- **Run long waits as a background task** (`run_in_background: true`) so the turn is never blocked for minutes. Read the task's output file to collect the result, or react to its completion notification. Do not foreground-poll for more than one quick status check.
- Treat an empty/`null` conclusion as `pending`, never as an error.

### Step 1 — Determine version and release type

Report: `[Step 1/7] Determining version and release type...`

Check the current versions and what has changed since the last tag, and inspect the working tree:
```bash
grep -E '^version:|^appVersion:' charts/doctorlib-navigator/Chart.yaml
git tag --sort=-v:refname | head -3
git log $(git tag --sort=-v:refname | head -1)..HEAD --oneline
git diff $(git tag --sort=-v:refname | head -1)..HEAD -- charts/doctorlib-navigator/ app/ main.py requirements.txt Dockerfile
git status --short   # also inspect the uncommitted working tree
```

**Determine release type from the diff AND the working tree:**
- **No release needed** — only non-app, non-chart files changed (e.g. `.claude/`, docs, CI config). Skip the bump and tag steps, but still land any uncommitted working-tree changes via the Step 4 PR flow (no version bump in that PR). Report: `[Step 1/7] No version bump needed — opening PR for non-release changes.`
- **Full release** — app code changed (`app/`, `main.py`, `requirements.txt`, `Dockerfile`). Bumps both `version` and `appVersion`. Pushes a new semver tag to trigger `Release Image`.
- **Chart-only release** — only chart templates/values changed (`charts/`), no app code changes. Bumps only `version`, keeps `appVersion`. No new tag pushed.

Confirm the target version with the user if it is not obvious from the changes.

Report: `[Step 1/7] ✓ Release type: <full|chart-only>, chart version: <new-version>, appVersion: <app-version>`

### Step 2 — Bump Chart.yaml

Report: `[Step 2/7] Bumping Chart.yaml...`

**Full release:** update both fields in `charts/doctorlib-navigator/Chart.yaml`:
```yaml
version: <new-version>
appVersion: "<new-version>"
```

**Chart-only release:** update only `version`, leave `appVersion` unchanged:
```yaml
version: <new-version>
appVersion: "<current-app-version>"   # unchanged
```

This bump is committed as part of the PR in Step 4 so CI validates the bumped chart — do NOT bump on a `main` working tree and push directly.

Report: `[Step 2/7] ✓ Chart.yaml updated`

### Step 3 — Run tests locally

Report: `[Step 3/7] Running tests...`

Run the test suite from the project venv so the PR starts from a known-good state. If dependencies changed (e.g. `requirements.txt`), sync the venv first:
```bash
.venv/Scripts/python.exe -m pip install -r requirements.txt
.venv/Scripts/python.exe -m pytest
```

If any test fails, report the failure and stop. Do not open a PR with failing local tests. (The 2 `test_smoke_live.py` tests are expected to skip offline.)

Report: `[Step 3/7] ✓ All tests passed`

### Step 4 — Open a PR, wait for green CI, and merge

Report: `[Step 4/7] Opening release PR...`

> This is the gate: changes land on `main` only through a green, merged PR. Tagging and publishing (Steps 5–6) happen only AFTER the merge.

**4.1 — Branch.** If the working tree already sits on `main`, create a release branch so the changes go through a PR rather than a direct push:
```bash
git fetch origin
git switch -c release/v<new-version> origin/main   # or reuse an existing feature branch
```

**4.2 — Commit.** Stage and commit the release changes (any app/chart edits AND the Step 2 version bump) on the branch. Use `git diff --cached` to write an accurate message:
```bash
git add charts/doctorlib-navigator/Chart.yaml <any other changed files>
git commit -m "chore: bump chart and appVersion to <new-version>"
```

**4.3 — Push the branch and open the PR** (base is `main`):
```bash
git push -u origin release/v<new-version>
gh pr create --repo jo-hoe/doctorlib-navigator --base main --fill \
  --title "release: v<new-version>" \
  --body "Release v<new-version>. <one-line summary of what changed.>"
PR=$(gh pr view --repo jo-hoe/doctorlib-navigator --json number -q .number)
echo "PR=#$PR"
```

**4.4 — Wait for PR CI to go green, then merge.** Enable auto-merge so the PR merges the moment required checks pass, then wait (bounded, per the polling rules) for it to actually merge. Run the wait as a **background task** so the turn is not blocked:
```bash
gh pr merge "$PR" --repo jo-hoe/doctorlib-navigator --merge --auto --delete-branch
```

Background wait loop (≤12 polls, 30s apart, status/conclusion as separate fields):
```bash
for i in $(seq 1 12); do
  STATE=$(timeout 25 gh pr view "$PR" --repo jo-hoe/doctorlib-navigator --json state -q .state 2>/dev/null)
  CHECKS=$(timeout 25 gh pr view "$PR" --repo jo-hoe/doctorlib-navigator --json statusCheckRollup -q '[.statusCheckRollup[].conclusion] | join(",")' 2>/dev/null)
  echo "[Step 4/7] Poll $i/12 — PR state: ${STATE:-?}, checks: ${CHECKS:-pending}"
  [ "$STATE" = "MERGED" ] && { echo "MERGED"; break; }
  if echo "$CHECKS" | grep -qiE 'failure|cancelled|timed_out'; then
    echo "[Step 4/7] ✗ PR checks failed: $CHECKS"
    timeout 25 gh pr checks "$PR" --repo jo-hoe/doctorlib-navigator 2>&1 | tail -20
    exit 1
  fi
  [ "$i" -eq 12 ] && { echo "[Step 4/7] ✗ ceiling reached without merge"; exit 1; }
  sleep 30
done
```

If checks fail, report the failing check and stop — do NOT tag or publish.

After the merge, sync local `main`:
```bash
git switch main && git pull --ff-only origin main
```

> **Chart-only release:** the merge to `main` is the only trigger needed — `Release Chart` fires on the push to `main` because `Chart.yaml` changed. Skip Step 5 (no new image) and go to Step 6.

Report: `[Step 4/7] ✓ PR #<n> merged to main (CI green)`

### Step 5 — Full release only: tag merged main, wait for the image

Report: `[Step 5/7] Tagging merged main and waiting for image build...`

Skip this step entirely for chart-only releases.

> **Ordering invariant:** the chart's `appVersion` makes the deployment pull `ghcr.io/jo-hoe/doctorlib-navigator:v<appVersion>`. That image is built **only** by the `v<new-version>` tag push (`Release Image`). So the image build must reach `success` before the release is complete. Tag immediately after merge and confirm the image.

Tag the merged `main` HEAD (which now contains the app code) and push the tag:
```bash
git switch main && git pull --ff-only origin main
git tag v<new-version>
git push origin v<new-version>        # triggers Release Image
```

Wait for the image build (the `Release Image` run on the `v<new-version>` tag ref) to reach `completed/success`, as a **background task**, obeying the polling rules:
```bash
RUN_ID=$(timeout 25 gh run list --repo jo-hoe/doctorlib-navigator --branch v<new-version> \
  --workflow "Release Image" --limit 1 --json databaseId -q '.[0].databaseId')
for i in $(seq 1 12); do
  S=$(timeout 25 gh run view "$RUN_ID" --repo jo-hoe/doctorlib-navigator --json status -q .status 2>/dev/null)
  C=$(timeout 25 gh run view "$RUN_ID" --repo jo-hoe/doctorlib-navigator --json conclusion -q .conclusion 2>/dev/null)
  echo "[Step 5/7] Poll $i/12 — image: ${S:-?}/${C:-pending}"
  [ "$S" = "completed" ] && [ "$C" = "success" ] && { echo "IMAGE_OK"; break; }
  if [ "$S" = "completed" ] && [ "$C" != "success" ]; then
    echo "image build failed: $C"; timeout 60 gh run view "$RUN_ID" --repo jo-hoe/doctorlib-navigator --log-failed 2>&1 | tail -40; exit 1
  fi
  [ "$i" -eq 12 ] && { echo "[Step 5/7] ✗ ceiling reached"; exit 1; }
  sleep 30
done
```

Report: `[Step 5/7] ✓ Image v<new-version> built`

### Step 6 — Babysit chart publish

Report: `[Step 6/7] Waiting for Release Chart (bounded)...`

The merge to `main` triggered `Release Chart` (and the main-branch `Test`). Track `Release Chart` with a bounded, backgrounded poll (polling rules apply; status/conclusion as separate fields):
```bash
for i in $(seq 1 12); do
  rc_s=$(timeout 25 gh run list --repo jo-hoe/doctorlib-navigator --workflow "Release Chart" --limit 1 --json status -q '.[0].status' 2>/dev/null)
  rc_c=$(timeout 25 gh run list --repo jo-hoe/doctorlib-navigator --workflow "Release Chart" --limit 1 --json conclusion -q '.[0].conclusion' 2>/dev/null)
  echo "[Step 6/7] Poll $i/12 — chart: ${rc_s:-?}/${rc_c:-pending}"
  [ "$rc_s" = "completed" ] && { echo "CHART=$rc_c"; break; }
  [ "$i" -eq 12 ] && { echo "[Step 6/7] ✗ ceiling reached"; break; }
  sleep 30
done
```

If `Release Chart` shows `failure`, fetch logs and stop:
```bash
timeout 60 gh run view <id> --repo jo-hoe/doctorlib-navigator --log-failed
```

Report: `[Step 6/7] ✓ Chart publish completed`

### Step 7 — Verify and confirm

Report: `[Step 7/7] Verifying published artifacts...`

This repo publishes the chart to the OCI registry. Verify it:
```bash
helm show chart oci://ghcr.io/jo-hoe/charts/doctorlib-navigator --version <new-version>
```

For full releases, the image tag is confirmed by the image build succeeding in Step 5 (the image API requires `read:packages` scope which may not be available).

If chart verification fails, report the error and stop.

Confirm:
- PR: `#<n>` merged to main with green CI
- Chart: `oci://ghcr.io/jo-hoe/charts/doctorlib-navigator --version <new-version>`
- Image: `ghcr.io/jo-hoe/doctorlib-navigator:v<app-version>` (full release) or `unchanged at v<current-app-version>` (chart-only)

Report: `[Step 7/7] ✓ Release complete`

> **Branch cleanup:** `gh pr merge --delete-branch` already removed the remote release branch. If a local `release/v<new-version>` branch remains, delete it (squash/merge leaves git reporting it as unmerged, so force-delete): `git branch -D release/v<new-version>`.
