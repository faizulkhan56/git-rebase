
# Git Rebase & Merge Conflict Playbook (with Kustomize YAML Examples)

This README is a **step‑by‑step, copy‑pasteable guide** to resolve GitHub PR conflicts using **`git rebase`** (preferred for a clean history) or **`git merge`** when needed. It combines:

1) **Example A:** `feature/PT-673-ep-otel-collector-prodn` — conflict in `clusters/prod/blue/kustomization.yaml` (keep both `elastic-agent` and `otel-collector`).  
2) **Example B:** `feature/PT-670-ep-redis-sentinal-prod` — similar Kustomize list conflict pattern (union both entries).  
3) **Generic Playbook:** a reusable checklist, commands, and troubleshooting.

> **TL;DR:** Always fetch, rebase onto the PR **base branch** (e.g., `origin/master`), resolve conflicts, `rebase --continue`, then `push --force-with-lease`.

---

## 0) Quick Command Flow (Rebase)

```bash
# 1) Be on your feature branch
git checkout <your-feature-branch>

# 2) Fetch everything & prune deleted remote branches
git fetch origin --prune

# 3) Rebase onto the PR's base branch (e.g., origin/master)
git rebase origin/<base-branch>

# 4) Resolve conflicts (edit files, remove markers), then mark them resolved
git add <conflicted-file(s)>

# 5) Continue the rebase (repeat 4–5 until done)
git rebase --continue

# 6) Push rewritten history to your PR branch
git push origin <your-feature-branch> --force-with-lease
```

**If you get lost:** `git rebase --abort` returns you to the pre‑rebase state.

---

## 1) Know Your PR Base Branch

**Error:** `fatal: invalid upstream 'origin/main'`  
**Cause:** The repo doesn't have `main`; the base is likely `master` (or another branch).

**Find base branch:**

```bash
# What is the remote default?
git remote show origin    # look for 'HEAD branch: <name>'

# See all remote branches
git branch -r

# If you use GitHub CLI (prints base branch of current PR)
gh pr view --json baseRefName -q .baseRefName
```

Then rebase onto the correct base:
```bash
git rebase origin/master   # or origin/develop, etc.
```

---

## 2) Understanding Conflict Markers

When a conflict occurs, Git inserts markers in your files:

```text
<<<<<<< HEAD
# Lines from the base branch (e.g., origin/master)
=======
# Lines from your feature branch (current commit being applied)
>>>>>>> <commit-sha> (<commit-msg>)
```

**Your job:** decide what final content should be, delete the markers, save.

For **Kustomize YAML** with `resources:` or `components:` **lists**, conflicts are often **list unions**: keep **both** unique entries.

---

## 3) Example A — PT‑673: `kustomization.yaml` (Add OTEL alongside Elastic Agent)

**Conflict file:** `clusters/prod/blue/kustomization.yaml`  
**Symptom:** One side adds **`elastic-agent`**, the other adds **`otel-collector`**.  
**Goal:** **Keep both** in `resources:` and `components:`.

**Typical conflicted hunk (illustrative):**
```yaml
resources:
<<<<<<< HEAD
  - ../../../argo-apps/base/elastic-agent
=======
  - ../../../argo-apps/base/otel-collector
>>>>>>> 5e0d01e (feature: PT-673: ep otel set up prod env)

components:
<<<<<<< HEAD
  - ../../../argo-apps/overlays/prod/elastic-agent
=======
  - ../../../argo-apps/overlays/prod/otel-collector
>>>>>>> 5e0d01e (feature: PT-673: ep otel set up prod env)
```

**Resolution (union both):**
```yaml
resources:
  - ../../../common
  - service-accounts/opensearch-sa.yaml
  - configmaps/cm-common-django-sub.yaml
  - ../../../argo-apps/base/bastion-host
  - ../../../argo-apps/base/external-systems-monitor-application
  - ../../../argo-apps/base/sub-admin-panel
  - ../../../argo-apps/base/elastic-agent
  - ../../../argo-apps/base/otel-collector

components:
  - ../../../argo-apps/overlays/prod/bastion-host
  - ../../../argo-apps/overlays/prod/external-systems-monitor-application
  - ../../../argo-apps/overlays/prod/sub-admin-panel
  - ../../../argo-apps/overlays/prod/elastic-agent
  - ../../../argo-apps/overlays/prod/otel-collector
```

Then:
```bash
git add clusters/prod/blue/kustomization.yaml
git rebase --continue
```

---

## 4) Example B — PT‑670: `kustomization.yaml` (Redis Sentinel changes)

**Branch:** `feature/PT-670-ep-redis-sentinal-prod`  
**Pattern:** Similar conflict in a list; one side adds/renames a Redis Sentinel Kustomize entry, the other adds a different app or path.

**Illustrative conflicted hunk:**
```yaml
resources:
  - ../../../common
<<<<<<< HEAD
  - ../../../argo-apps/base/redis-sentinel
=======
  - ../../../argo-apps/base/some-other-app
>>>>>>> <feature-commit>

components:
<<<<<<< HEAD
  - ../../../argo-apps/overlays/prod/redis-sentinel
=======
  - ../../../argo-apps/overlays/prod/some-other-app
>>>>>>> <feature-commit>
```

**Resolution (union, dedupe if needed):**
```yaml
resources:
  - ../../../common
  - ../../../argo-apps/base/redis-sentinel
  - ../../../argo-apps/base/some-other-app

components:
  - ../../../argo-apps/overlays/prod/redis-sentinel
  - ../../../argo-apps/overlays/prod/some-other-app
```

Then:
```bash
git add clusters/prod/blue/kustomization.yaml
git rebase --continue
```

> **Tip:** For Kustomize lists, order usually doesn’t matter, but keep a **logical grouping** (core/base first, overlays second) and avoid duplicates.

---

## 5) Generic Resolution Strategy (YAML & Lists)

1. **Open all conflicted files:**
   ```bash
   git status
   git diff --name-only --diff-filter=U
   ```
2. **Decide strategy:**
   - **Lists:** union unique entries.
   - **Scalar fields / values:** pick the correct value (often base + your intended change).
   - **Blocks:** merge with attention to indentation and YAML validity.
3. **Validate YAML:**
   ```bash
   yamllint <file>
   kustomize build clusters/prod/blue  # sanity check if available
   ```
4. **Mark resolved & continue:**
   ```bash
   git add <file1> <file2> ...
   git rebase --continue
   ```
5. **Repeat until rebase completes.**

If you made a mistake:
```bash
git checkout --ours   <file>   # keep base-branch version
git checkout --theirs <file>   # keep feature-commit version
# then edit and union as needed
```

---

## 6) When to Use `merge` Instead of `rebase`

- Your team policy prefers merge commits (`--no-ff`), or
- The conflict set is huge and you want a single merge commit to capture the resolution.

**Commands:**
```bash
git checkout <your-feature-branch>
git fetch origin --prune
git merge origin/<base-branch>
# resolve conflicts, then:
git add <files>
git commit
git push origin <your-feature-branch>
```

> Rebase rewrites history → requires `--force-with-lease` on push. Merge does not rewrite your branch history.

---

## 7) Push Safely & Verify on GitHub

After a successful rebase/merge:
```bash
git push origin <your-feature-branch> --force-with-lease  # for rebase
# or
git push origin <your-feature-branch>                     # for merge
```

Then check the PR:
- Conflicts banner should disappear.
- CI re-runs.
- Approvals may persist or be dismissed per repo settings.

---

## 8) Troubleshooting

### “Everything up-to-date” after rebase
You probably rebased onto **your own branch** (no change), not the PR base branch. Re-run rebase using **`origin/<base-branch>`**.

### “fatal: invalid upstream 'origin/main'”
Repo doesn’t have `main`. Find the true base (`master`, `develop`, etc.) using:
```bash
git remote show origin    # HEAD branch
git branch -r
gh pr view --json baseRefName -q .baseRefName
```

### Abort / Skip / Continue
```bash
git rebase --abort     # back out completely
git rebase --skip      # skip current patch (use with care)
git rebase --continue  # after resolving files & git add
```

### Use a mergetool (optional)
```bash
git mergetool
# or configure a preferred tool, e.g. Meld, VSCode:
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd "code --wait $MERGED"
```

### Keep both sides quickly (advanced)
For a single file where you want **ours** or **theirs** as a baseline:
```bash
git checkout --ours   <file>   # start from base branch version
git checkout --theirs <file>   # start from feature version
# then manually union lists or tweak as needed
```

### Avoid common pitfalls
- Don’t leave conflict markers in files.
- Validate YAML after edits.
- **Always push with `--force-with-lease`** after a rebase (protects against clobbering teammates’ pushes).

---

## 9) Optional: Make Future Conflicts Easier

- **Smaller PRs** and **frequent rebases** reduce conflict surfaces.
- **Consistent list ordering** in YAML (alphabetize entries) reduces list diffs.
- Consider **`pre-commit`** hooks: `yamllint`, `kustomize build` dry-run.
- Enable **branch protection** to ensure CI validates after conflict resolution.

---

## 10) Copy-Paste Checklist (One Pager)

```bash
# 0) Identify base branch from PR page (e.g., master)
BASE=master
BR=feature/PT-XXX-description

git checkout $BR
git fetch origin --prune
git rebase origin/$BASE

# Resolve conflicts in editor:
# - union lists in kustomization.yaml: keep both unique entries
# - fix indentation & validate YAML
yamllint clusters/prod/blue/kustomization.yaml || true
kustomize build clusters/prod/blue || true

git add clusters/prod/blue/kustomization.yaml
git rebase --continue

# Repeat resolve/add/continue until done
git push origin $BR --force-with-lease
```

---

### Appendix: Example Final `kustomization.yaml` (from Example A)

```yaml
resources:
  - ../../../common
  - service-accounts/opensearch-sa.yaml
  - configmaps/cm-common-django-sub.yaml
  - ../../../argo-apps/base/bastion-host
  - ../../../argo-apps/base/external-systems-monitor-application
  - ../../../argo-apps/base/sub-admin-panel
  - ../../../argo-apps/base/elastic-agent
  - ../../../argo-apps/base/otel-collector

components:
  - ../../../argo-apps/overlays/prod/bastion-host
  - ../../../argo-apps/overlays/prod/external-systems-monitor-application
  - ../../../argo-apps/overlays/prod/sub-admin-panel
  - ../../../argo-apps/overlays/prod/elastic-agent
  - ../../../argo-apps/overlays/prod/otel-collector
```

---

**End of Playbook** — Use this README in your repo to guide teammates through safe, repeatable conflict resolution with rebase or merge.
