# Releasing the Teak SDK suite

How to cut a coordinated release across the three SDK repos (`teak-ios`,
`teak-android`, `teak-unity`). The natives ship first, Unity consumes them, and a
human approves the final "latest" promotion.

Every release is cut against its **stable branch** — `X.Y-stable` (e.g.
`4.3-stable`, `4.4-stable`). A new minor/major starts by cutting that `X.Y-stable`
branch on all repos; a patch reuses the existing one. Below, `<stable>` is that
branch and `<ver>` is the version you're shipping.

> **Per-repo mechanics** (tag orb, CI workflows, S3 paths) live in each repo's
> own `CLAUDE.md` "Release Flow" / "Version Management" section. This doc is the
> *cross-repo orchestration* — it does not duplicate those.

## Who does what

- **APM** owns the mechanical execution of this runbook end-to-end.
- **Lead** owns the judgment calls this runbook marks **ESCALATE** — chiefly
  changelog curation / cross-platform parity.
- Whoever pushes **acks before every immutable push** (a promote commit creates
  a permanent tag), same as the APM acks before a merge.
- **Human** owns the `deploy_latest` approval gate (and the iOS CocoaPods
  publish). That is the only step a human touches.

## The shape

```
teak-ios    ─ promote ─► CI tags + deploy_versioned ─► CDN ─┐
teak-android─ promote ─► CI tags + deploy_versioned ─► CDN ─┤
                                                            ├─► teak-unity promote
                                             (unity pulls natives by version)
```

Natives **must** be on the CDN before Unity promotes — the Unity build
downloads `Teak-<ver>.xcframework.zip` / `teak-<ver>.aar` by the versions in
`native.config.yml`. Promote Unity too early and its build 404s on the natives.

## Preconditions

- Every fix intended for this release is merged to `<stable>` on all three repos.
- The beta/rc line has been validated (integration-tested).
- You know the next version. **Versions are immutable** — once a `Promote to:`
  commit is pushed and CI tags it, that version is permanently consumed. Check
  existing tags first: `git ls-remote --tags origin '<version>'`.
- **teak-unity-cleanroom builds via both consumption paths**: `.unitypackage`
  and UPM (Package Manager resolve of `#<major>.<minor>`, no `Teak.unitypackage`
  present). The two paths are independent — a packaging change to one can
  silently break only the other — so neither build alone clears this gate.

  ```bash
  # .unitypackage — point at the cut worktree, not the live checkout
  FL_TEAK_SDK_SOURCE=<cut-worktree>/ USE_FACEBOOK=false \
    bundle exec rake package:copy package:import config:all build:android:local

  # UPM — resolves the published package, so test against an rc promote
  USE_FACEBOOK=false bundle exec rake package:upm package:import config:all build:android:local
  ```

  UPM resolves `upm-package-teak`, which only carries published versions — so
  promote an rc first (`Promote to: <ver>.rc0`) and gate on that. That's what the
  rc line is for; going straight to a final promote leaves the UPM path untested.

## Work in isolated worktrees, never the live checkout

`<stable>` is checked out in the human's primary checkout (may have WIP / a
running Unity). Cut from a fresh **detached** worktree so nothing collides:

```bash
git -C <repo> fetch origin
git -C <repo> worktree add --detach <repo>-cut-<ver> origin/<stable>
# ...build commits...
git -C <repo>-cut-<ver> push origin HEAD:<stable>
```

Promote commits go **directly** to `<stable>` (not via PR) — a promote is a
mechanical version bump, not reviewable work. Changelog finalization is also
lead-owned, so it commits directly too.

## Step 1 — Changelog finalization (per repo)   ⚠️ ESCALATE curation to lead

Each repo keeps unreleased entries as one fragment per change in
`docs/modules/changelog/unreleased/` (e.g. `c-834.yaml`) and
`versions/<ver>.yaml` (that release's notes; created at the first beta).

- `yarn changelog roll <ver>` appends every fragment to `versions/<ver>.yaml`
  (creating it if needed) and deletes the fragments. It refuses to run if any
  fragment fails `yarn changelog check`. Rolling again at a later beta/rc appends.
- CI fails a `Promote to: X.Y.Z` or `X.Y.Z.rcN` commit unless `versions/X.Y.Z.yaml`
  is committed and `unreleased/` has no fragments left. Alpha promotes skip this.
- **ESCALATE to lead**: whether an entry belongs in this release at all, and
  cross-platform parity — if iOS and Android shipped the *same* fix, they should
  read consistently (e.g. in 4.3.14, iOS carried no separate line for a shared
  LogListener-throws guard, so the identical Android line was dropped, not rolled in).
- Docs-only commits since the last beta do **not** need changelog entries.
- Commit the roll on its own (clear subject explaining it). Editorial rules:
  reserve "crash" for genuine uncaught exceptions (see changelog-editorial learning).

## Step 2 — Promote the natives (iOS + Android)   ⚠️ ACK before push

Native version comes from git tags, so the promote commit is **empty**:

```bash
git -C <native>-cut-<ver> commit --allow-empty -m "Promote to: <ver>"
git -C <native>-cut-<ver> push origin HEAD:<stable>   # immutable — ack first
```

(If a repo also has a changelog-finalization commit, it sits *before* the
promote so the promote stays HEAD — CI's orb parses the HEAD message.)

The push triggers: tag-promote orb → tag `<ver>` → tagged-build →
`deploy_versioned` uploads to `s3://teak-build-artifacts/{ios,android}/`, served
at `sdks.teakcdn.com`.

## Step 3 — Wait for the natives on the CDN

Poll until all four native artifacts return 200 (public CDN, no creds):

```
https://sdks.teakcdn.com/ios/Teak-<ver>.xcframework.zip
https://sdks.teakcdn.com/ios/TeakExtension-<ver>.xcframework.zip
https://sdks.teakcdn.com/ios/TeakResources-<ver>.bundle.zip
https://sdks.teakcdn.com/android/teak-<ver>.aar
```

**If a promote build fails on a transient infra step** (e.g. CircleCI's
"checkout code" step), it's a **CI re-run, not a tree fix** — the promote commit
is fine. Someone with CircleCI access re-runs the failed workflow; no new commit,
no version burned (the tag only gets cut once the build passes). Confirm the tree
is actually inert to the failed step before re-running — a changelog-only diff
can't break `assemble`/tests, so a build failure there is transient by
elimination. Check status via `gh api repos/GoCarrot/<repo>/commits/<sha>/status`.

## Step 4 — Promote teak-unity   ⚠️ ACK before push

Unity carries its version in files, not tags. In the unity worktree:

1. `VERSION`: `<ver>`. A beta keeps the suffix (`4.3.18.beta0`). An rc or final drops
   it (`4.3.18.rc0` → `4.3.18`).
2. `native.config.yml`: pin `ios` and `android` for the promote. A beta pins the beta
   natives if they exist. An rc may pin native betas, rcs or released natives; check
   the native tags before choosing. A final pins the finalized natives. Alpha promotes
   haven't been used for Unity, but nothing rules one out.
3. Changelog roll (Step 1) if any unreleased entries remain.
4. Commit `Promote to: <tag>` (VERSION + native.config; changelog roll is a separate
   preceding commit). `<tag>` is the full version with its suffix (`4.3.18.beta0`,
   `4.3.18.rc0`, `4.3.18`), even when VERSION drops it. Push to `<stable>`.

CI tags `<tag>` → tagged-build downloads the now-live natives, builds the
`.unitypackage` + UPM package, `deploy_versioned` to S3.

### Prerelease promotes on UPM

A prerelease promote (`betaN`, `rcN`) publishes to UPM. CI sets the `package.json`
version to `0.XYZ.N` (`4.3.18.beta0` → `0.4318.0`) and pushes it to the `X.Y` branch.
A `#X.Y` project with a `packages-lock.json` keeps its commit. One that adds the URL,
adds it again, or has no lock file gets the prerelease, despite the lower version
number. This is expected and needs no per-release sign-off.

### QA builds from `<stable>`

Every commit on `<stable>` also goes to S3 `unity/dev/`. The S3 objects expire after 7
days. A stable branch listed in `UPM_DEV_BRANCHES` (Rakefile) also publishes to UPM
`dev-X.Y`; today that's `4.3-stable` → `dev-4.3`. The `dev-X.Y` branch doesn't expire
and moves with each commit. Pin QA to the full `upm-package-teak` commit hash on
`dev-X.Y`, not the teak-unity SHA. Each dev commit records the teak-unity SHA in its
`Source-Commit:` line.

## Step 5 — Deploy as latest   👤 HUMAN gate

Each repo's `tagged-build` holds at a manual approval gate after
`deploy_versioned`. The human approves `deploy_latest` (and, for iOS, the
CocoaPods trunk publish). This is the only human touchpoint.

## After the cut

- Update the docs on `develop`, which the docs site builds from. After
  `deploy_latest`:
  1. In all three repos, merge `<stable>` into `develop` by PR, so `<ver>`'s
     changelog and docs are there.
  2. Then, by PR, set `version:` in `docs/antora.yml` to `<ver>` in all three
     repos. In teak-unity, also set the pin examples in
     `docs/modules/ROOT/pages/quickstart/install-sdk.adoc` and
     `docs/modules/ROOT/pages/upm.adoc` to `<ver>`.
  3. Once those merge, a human runs `script/deploy` in antora-ui-teak to update
     the production docs.
- Close the release's tracking issue (Linear auto-closes if the promote branch
  name carries the id; a direct-push promote has no such branch, so close it
  manually).
- Postmortem + any learnings as usual.
