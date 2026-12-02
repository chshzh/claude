---
name: chsh-sk-ncs-git-release
description: Use when tagging a release, watching CI, or publishing firmware to GitHub for NCS projects. Covers git tag → CI → GitHub Release artifact.
---

# chsh-sk-ncs-git-release — Release Tagging & Publishing

Covers the full release cycle for NCS firmware projects: git tag → GitHub Actions CI → release artifact → flash → verify.

> **Prerequisites**: A passing build and a GitHub repo with a CI workflow that publishes `.hex` artifacts.
> If CI is broken, fix it first with **chsh-sk-ncs-3-dev-debug** Mode G before tagging.

---

## Step 0 — Decide Release Type

| Situation | Action |
|-----------|--------|
| New feature set ready | Bump `MAJOR.MINOR` — create annotated tag |
| Bug fix only | Bump `PATCH` — create annotated tag |
| Rolling/nightly release | Push to `main`/`master` — CI overwrites `latest` release |
| Pre-release / RC | Tag as `v1.2.0-rc1`, mark GitHub release as pre-release |

Read the current version:

```bash
git -C <app> describe --tags --abbrev=0   # latest tag
git -C <app> log --oneline -5             # recent commits
```

---

## Step 1 — Prepare and Tag

### 1a. Verify the build is clean

```bash
nrfutil sdk-manager toolchain launch --ncs-version=v3.3.0 -- \
  west build -b <board> -d <app>/build <app>
```

Do not tag a broken build.

### 1b. Create annotated tag

```bash
git -C <app> tag -a v<MAJOR>.<MINOR>.<PATCH> -m "Release v<MAJOR>.<MINOR>.<PATCH>

- <summary of key changes>
- <bug fixes>"

git -C <app> push <remote> v<MAJOR>.<MINOR>.<PATCH>
```

> **Remote name:** resolve `<remote>` with `git -C <app> remote` — don't assume `origin`
> (e.g. `nordic-wifi-memfault`'s only remote is `chshzh`).
>
> **Tag scheme** for `nordic-wifi-memfault`: `v<NCS version>.<build>` (e.g. `v3.4.1.0` → `v3.4.1.1`),
> not semver `MAJOR.MINOR.PATCH`. Pushing the tag triggers the `Release` workflow (~5 min),
> which publishes `.elf` / `.hex` / `.signed.bin` for both boards.

> For rolling/nightly releases that use GitHub Actions to overwrite `latest`, just push to main:
> ```bash
> git -C <app> push origin main
> ```

---

## Step 2 — Watch CI

After pushing, monitor the GitHub Actions run:

```bash
# List recent runs
gh run list --repo <owner>/<repo> --limit 3

# Watch live (updates every 30 s)
gh run watch <run-id> --repo <owner>/<repo> --interval 30

# On failure — get failing step logs
gh run view <run-id> --repo <owner>/<repo> --log-failed
```

**Expected CI outcome**: a new GitHub Release is created (or updated) with a `.hex` artifact named like:
```
<project>-<board>-<shield>-ncs<version>.hex
```

If CI fails, see **Common CI failures** below. Fix, push, watch again (do not re-tag unless the previous tag is wrong).

---

## Step 3 — Create / Update GitHub Release (manual, if CI doesn't auto-release)

```bash
# Create a new release for a version tag
gh release create v<MAJOR>.<MINOR>.<PATCH> \
  --repo <owner>/<repo> \
  --title "v<MAJOR>.<MINOR>.<PATCH>" \
  --notes "See README for setup instructions." \
  <app>/build/merged.hex#<descriptive-filename>.hex

# Or upload additional artifacts to an existing release
gh release upload v<MAJOR>.<MINOR>.<PATCH> \
  <path/to/firmware.hex> \
  --repo <owner>/<repo> --clobber

# Delete a stale artifact (e.g. renamed from merged.hex)
gh release delete-asset v<MAJOR>.<MINOR>.<PATCH> merged.hex \
  --repo <owner>/<repo> --yes 2>/dev/null || true
```

**Release notes policy**: keep them short.
- State what the build contains and the commit SHA.
- Link to the README Evaluator Quick Start for setup instructions.
- Do NOT repeat hardware modification steps or version requirements — these duplicate the README.

---

## Common CI Failures

| Failure | Root cause | Fix |
|---------|-----------|-----|
| `curl: (22) 404` on nrfutil | URL no longer valid | Switch to `ghcr.io/nrfconnect/sdk-nrf-toolchain:<ver>` container |
| `west: command not found` | Toolchain not in PATH | Use container image |
| `merged.hex not found` | No MCUboot sysbuild | Fallback to `zephyr/zephyr.hex`; check `sysbuild.conf` |
| `git am` fails "already applied" | Patch cached | Add idempotent check: `git am --check "$p" && git am "$p"` |
| Permission denied on git ops | UID mismatch in container | Add `git config --global --add safe.directory '*'` |
| Release step fails | Missing `permissions: contents: write` | Add at workflow top level |

---

## Fix-Push-Verify Loop

When CI is failing, iterate:

```
edit → commit (chsh-sk-ncs-git-commit) → push → gh run watch
  → (fail) → gh run view --log-failed → fix → repeat
  → (pass) → done
```

---

## Related Skills

| Task | Skill |
|------|-------|
| Commit before pushing | `chsh-sk-ncs-git-commit` |
| Debug CI failures, UART capture | `chsh-sk-ncs-3-dev-debug` (Mode G) |
| Build commands, toolchain | `chsh-sk-ncs-env` |

---

## Self-Update Policy

At the **end of each conversation**, review what was discovered and check
whether any facts in this skill are new, corrected, or outdated (e.g. new
CI workflow names, GitHub API changes, firmware artifact paths, toolchain
hash updates).

If updates are warranted:
1. Collect all proposed changes with a brief rationale for each.
2. Present a summary to the user and ask for approval using `AskQuestion`.
3. Apply approved updates to this file immediately.

Do **not** modify this skill mid-conversation unless the user explicitly asks.
