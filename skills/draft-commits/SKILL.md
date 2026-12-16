---
name: draft-commits
description: Draft and apply a repository-matched commit plan before creating Git commits. Always use before creating a Git commit. Require plan approval only when the user explicitly invokes /draft-commits; model-initiated use proceeds without confirmation.
---

# Draft Commits

Turn uncommitted work into a complete commit plan, authorize it under the
applicable mode, then apply that exact plan.

## Authorization modes

Use **approval-gated mode** only when the user explicitly invokes
`/draft-commits` (or the equivalent explicit skill invocation). Present the plan
and wait for approval before committing.

Use **automatic mode** when the model reaches this skill itself, including from
another workflow or a subagent. A general request to commit is model-initiated
use of this skill. Present the plan and apply it without requesting confirmation.

Keep automatic commits within the current task's scope and existing repository
instructions. Exclude unrelated or ambiguously owned changes. A calling workflow
may supply a baseline and content manifest to establish ownership, but neither is
required by this skill. Record the mode and invocation source in the plan.

## 1. Inspect conventions and changes

Read the nearest `AGENTS.md` and inspect recent commit subjects:

```bash
git log -12 --pretty=format:"%s"
```

Infer prefixes, casing, tone, and title length from the repository. Inspect
branch names when proposing a new branch so the suggestion follows local
conventions rather than imposing a global prefix scheme.

Gather and inspect every staged, unstaged, and untracked change without staging
anything:

```bash
git status --porcelain
git diff
git diff --cached
git diff --stat
git branch --show-current
```

Read every diff in full. If tool output is truncated, read the saved output in
chunks or request smaller per-path diffs until every omitted section is inspected.
A diff summary or content hash does not substitute for reading the changes. For
binary changes, inspect the file with an appropriate tool and state any inspection
limits in the plan.

Read untracked files needed to understand their purpose. In approval-gated mode,
mark their inclusion as requiring the user's decision. In automatic mode,
include those attributable to the current task and exclude unrelated or
ambiguously owned files. If there are no changes, stop and report that.

This step is complete when the repository's title and branch conventions are
known and every changed path has been inspected and classified as staged,
unstaged, or untracked.

## 2. Build the commit plan

Group changes by the reason they belong together. Keep coupled implementation,
tests, migrations, generated artifacts, and dependency lockfiles together when
one would be incomplete without the others. Separate genuinely independent
behaviour, maintenance, documentation, or formatting changes. Prefer a few
coherent commits over micro-commits. Shape the plan with the
`incremental-commits` skill.

For each planned commit, provide:

- one single-line title in the repository's inferred style
- one sentence explaining what changes and why
- every included path with Git status and staged state

Account for every changed path exactly once by placing it in a planned commit or
listing it as excluded or awaiting an inclusion decision.

Suggest the target branch with the plan. Use the current branch when it matches
the work. Otherwise propose a branch name in the repository's observed style;
when no convention is visible, propose a descriptive name. In automatic mode,
resolve routine branch choices using the task context and repository instructions.

This step is complete when the branch is explicit and every changed path is
accounted for exactly once.

## 3. Present the authorization artifact

Present the complete plan in a reviewable form:

```text
Authorization: approval required
# or: automatic — model-initiated use from <task or workflow>
Suggested branch: use current branch <name>
# or: create <proposed-name>

Commit 1 — <title>
  <what changes and why>
  M  path/to/file — staged
  A  path/to/other — untracked, proposed for inclusion

Excluded:
  path/to/file — <reason>
```

In approval-gated mode, ask the user to review the branch, grouping, titles,
inclusions, and exclusions. An unambiguous confirmation made in direct response
to this complete plan authorizes it.

Before presenting the artifact, save a content manifest outside the repository.
Record the current branch and HEAD, and for each included path record its Git
status, index blob ID and mode, and working-tree content hash and mode (or an
explicit absent/deleted marker). Include untracked files and symlink targets.
Hash working-tree content without Git filters. Record whether each planned commit
uses index content, working-tree content, or an explicitly selected patch; retain
the exact binary diff for each planned commit. Partial staging must preserve that
selection rather than silently including the whole working-tree file.

Include the manifest location and its SHA-256 fingerprint in the artifact. This
binds authorization to the inspected content, not a snapshot first captured after
approval. Keep the manifest until all authorized commits are verified.

In automatic mode, verify that this content is within the current task's scope,
present the artifact, and continue without pausing for confirmation.

This step is complete when the content-bound artifact is presented and either
awaits explicit approval or is ready to apply in automatic mode.

## 4. Resolve plan authorization

In approval-gated mode, apply requested regrouping, renaming, inclusion,
exclusion, splitting, or merging. Present the complete revised plan again; each
revision replaces the previous artifact and requires fresh approval. Questions
that leave the plan unchanged do not create a revision.

In automatic mode, inspect revisions for scope and ownership, update the
complete plan, and continue without requesting approval.

This step is complete when the current complete plan is either explicitly
approved or ready to apply in automatic mode.

## 5. Apply the authorized plan

Before changing either the branch or index, recompute the saved manifest from
current branch, HEAD, path statuses, index content and working-tree content.
Compare it with the manifest fingerprint presented in the artifact; do not replace
the original with a fresh baseline. If any value differs, inspect the changes and
present an updated complete plan with a new manifest and fingerprint in the same
authorization mode.
In approval-gated mode, obtain fresh approval before continuing. In automatic
mode, continue once the revised plan is within scope and excludes ambiguous changes.

Create the authorized branch when required. Apply each commit from an isolated
temporary index so existing staged changes cannot enter it:

1. Record the current `HEAD` as the parent. Create a temporary index, initialize
   it from that parent, and stage the commit's exact paths into it.
2. Inspect the temporary index's complete `--name-status` and `--binary` cached
   diff, reading any truncated output in chunks. Compare both with the exact
   planned diff saved before authorization, not a new diff captured at apply time.
   Continue only when paths, modes and content match exactly.
3. Commit with the temporary index by setting `GIT_INDEX_FILE` for `git commit`.
   Use one `-m` value and no commit body.
4. Record the created hash and verify its complete paths and content against the
   artifact before changing the real index.
5. On success, run `git reset -q HEAD -- <exact authorized paths>` without
   `GIT_INDEX_FILE`, then remove the temporary index. This refreshes only the
   committed paths while preserving unrelated staged changes.

If a hook changes the commit or post-commit verification cannot complete,
atomically restore the branch with
`git update-ref HEAD <parent-hash> <created-hash>`, remove the temporary index,
and stop. If staging, a hook, or a commit fails, remove the temporary index and
report the resulting repository state so the user can choose the next action.

After each verified commit, report its hash and title. Finish by showing the new
commits and all remaining changes:

```bash
git log -<number-of-created-commits> --oneline
git status --short
```

The workflow is complete when every authorized commit exists on the authorized
branch and every remaining change is visible in the final status.
