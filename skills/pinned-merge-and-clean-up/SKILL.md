---
name: pinned-merge-and-clean-up
description: Land a PR whose head commit another repo pins, keeping that SHA (fast-forward, or a merge commit where base needs one), tag it, then remove the branches and worktree.
argument-hint: "The PR: a number, with its repo when it is not this one (owner/name#n)"
disable-model-invocation: true
metadata:
  type: command
  invocation: human-only
  applies-to: [prs, github, branching, git, worktrees, submodules, tags]
---

# pinned-merge-and-clean-up

> **human-only.** Start this only when a human asks for it by name. If you arrived here from another skill, stop and get explicit confirmation before running any step.

Land a PR whose head commit is **pinned** elsewhere (a submodule pointer, a lockfile, a dependency line in another repo's open PR) so that the pinned commit itself lands on the base branch with its SHA unchanged and carries its tag. Then clear what this session created. The **pin** is the SHA a consumer names; a **consumer** is the PR that names it.

A squash or a rebase lands the same content under a new SHA, and every pin is left naming a commit only the branch reaches. That route is `/squash-merge-and-clean-up` followed by a re-pin in every consumer. This skill is for the PRs where keeping the SHA is the point.

**Order is the whole risk: land, tag, confirm every pin is on base, and only then delete the branch.** Until the pin is on base, the branch is the only ref that reaches it, and deleting it orphans the commit every consumer names. A consumer's green CI is no evidence either way: CI fetches a branch commit as happily as a commit on `main`.

**Session-scoped throughout.** Other agent sessions run concurrently against the same repos, and their worktrees and branches sit in the same listings. Remove only what **this** session made. Everything else is someone's work in progress.

**Two gates, split on ownership.** Gate one covers the landing, the tag, and this session's own worktree and branches. Gate two covers the one step that touches **shared** state, bringing the PR repo's primary checkout current, and it runs only when such a checkout exists.

## 1. Survey

The argument names the PR. Pass `-R <owner/name>` on every `gh` call, so nothing depends on the current directory. Gather, and hold for the plan:

- `gh pr view <n> -R <repo> --json number,title,body,state,mergeable,headRefName,headRefOid,baseRefName,closingIssuesReferences`. `headRefOid` is the pin this skill lands.
- `gh pr checks <n> -R <repo>`. A docs-only PR may report no checks, which is a pass. A red check stops the plan: name it and ask.
- `gh api repos/<repo>/compare/<base>...<headRefOid> --jq '{status,ahead_by,behind_by}'`, which says how base and the pin relate and picks the way below.
- Whether base takes a direct push: `gh api repos/<repo>/branches/<base>/protection` (a 404 `Branch not protected` means yes) and `gh api repos/<repo>/rules/branches/<base>` (rulesets; an empty list means none). Also note whether merge commits are allowed: `gh api repos/<repo> --jq .allow_merge_commit`.
- **The consumers and their pins.** Look in the PR body, the issue it serves, and the open PRs of the repos that pin this one. For a submodule, read the pin at the consumer's head: `gh api "repos/<consumer>/contents/<submodule-path>?ref=<consumer-branch>" --jq .sha`. Hold each consumer PR and the SHA it pins. If you can name no consumer, ask the human which pin this protects before going on.
- **The tag.** Read the repo's convention: its README or `AGENTS.md`, and its existing tags (`git -C <clone> tag --sort=-creatordate | head`). Note their pattern, whether they sit on base, and whether they are lightweight or annotated (`git -C <clone> cat-file -t <tag>` prints `commit` for lightweight and `tag` for annotated). Take the name from the version the pin carries, such as `git -C <clone> show <pin>:package.json`, put through that pattern. If the tag already exists at the pin, that step is done. If it exists at another commit, stop and ask. A repo that does not tag gets no tag line.
- **A clone to push from.** This is any local clone that can fetch the pin: the PR's worktree, a submodule checkout, or a fresh clone in your scratch space. Run `git -C <clone> fetch origin --tags` first.
- `git -C <clone> worktree list` and `git -C <clone> branch -vv`. Note which entries this session created; `locked` marks another session's.

Sort every consumer pin against `headRefOid`:

- **The head.** This is what the skill lands.
- **An earlier commit of this branch.** It reaches base with the head but carries no tag. That consumer re-pins to the head before it merges, and the re-pin is its own session's work. Name it in the plan.
- **Anything else.** This PR does not hold that commit. Name it and leave it.

### Choosing the way

The outcome is that the pin is on base with its SHA unchanged. The scenario picks the way:

| Scenario | Way |
|---|---|
| `status: ahead`, base takes a direct push | **Fast-forward.** Push the pin to base. Base becomes the pin, and history stays linear. |
| `status: ahead`, base refuses direct pushes, merge commits allowed | **Merge commit**, guarded by the pin's SHA. Its tree equals the pin's tree, so base gains nothing the pin lacks. |
| `status: identical` or `behind` | **Already landed.** Base already reaches the pin. The plan starts at the tag. |
| `status: diverged` | **Ask** (below). |
| base refuses direct pushes and merge commits | **Stop.** GitHub can land this only under a new SHA, which means `/squash-merge-and-clean-up` and a re-pin in every consumer. Say so, and end there. |

**Diverged** means base has commits the pin lacks. List them with `git -C <clone> log --oneline <pin>..origin/<base>`, print the list, and ask one question, with the list as each option's `preview`:

> Base has moved past this PR's branch. How should it land?

- **Stop, rebase and re-pin (Recommended).** The PR's own session rebases onto base, every consumer re-pins to the new head, and this skill runs again.
- **Merge commit anyway.** The pin keeps its SHA, and its tag names a commit that lacks the commits listed.

Go on only with a merge commit chosen here. A stop is a clean finish.

**Done when:** you can name the pin, the way, the tag (or none), the status of every consumer pin, and this session's worktree and branches.

## 2. Gate one: print the plan, then ask

**The plan travels by two routes, because each one alone can fail.** Text printed just before a tool call may never render, and a plan inlined in the question arrives as one unreadable paragraph. So print the plan as ordinary output, **and** copy the same text verbatim into every option's `preview`.

Output the plan for steps 3 to 6 as a numbered list under a `PLAN:` heading. Name the **actual** repo, PR, SHAs, tag, branch and path. Never leave a placeholder:

```markdown
PLAN:
1. Fast-forward `<base>` of `<repo>` from `<base-sha>` to `<pin>` (PR #<n>'s head), pushing from `<clone>`
2. Confirm from the API that #<n> reads MERGED at `<pin>`, closing #<issue>
3. Tag `<pin>` as `<tag>` (<lightweight | annotated>, like the repo's other tags) and push the tag
4. Confirm every pin is on `<base>`: <consumer>#<m> pins `<pin>`; <consumer>#<k> pins `<pin>`
5. Remove the worktree at `<path>`
6. Delete `<branch>` locally and on origin
```

Adjust the lines to fit the case:

- For a **merge commit**, line 1 reads: Merge PR #<n> into `<base>` with a merge commit, guarded by `<pin>`.
- When the pin has **already landed**, line 1 reads: Nothing to land: `<base>` already reaches `<pin>`.
- A consumer pinned to an earlier commit reads: <consumer>#<m> pins `<old>`, an earlier commit, and must re-pin to `<pin>` before it merges.
- Drop the closing clause when the PR closes nothing, the tag line when the repo does not tag, and any removal line for something this session did not create.

Then ask with `AskUserQuestion`, one question, worded:

> Execute the pinned merge plan shown in the preview?

The options are **Yes, run it**, **No, stop here**, and **Don't see the plan. Output it again.** Give **every** option the full `PLAN:` list as its `preview`, copied verbatim from the output above. Put nothing from the plan in the question text, the labels, or the descriptions.

On **Don't see the plan**, neither route rendered. Print the full `PLAN:` list again and **end the turn there**, with the plan as the final message and no tool call after it, the one spot that always renders. Ask again only after the human responds. Proceed only on yes.

## 3. Land the pin

**Fast-forward:**

```
git -C <clone> push origin <pin>:refs/heads/<base>
```

A plain push: the server accepts it only as a fast-forward. A refusal means base moved after the survey, so go back to step 1.

**Merge commit:**

```
gh api -X PUT repos/<repo>/pulls/<n>/merge -f merge_method=merge -f sha=<pin>
```

The `sha` field makes GitHub refuse the merge if the head has moved off the pin. The call runs server-side and checks nothing out, so the worktree trap of `gh pr merge` (a merge that succeeds and then exits non-zero over a local checkout) never springs.

**Confirm from the API, not the exit code:**

```
gh pr view <n> -R <repo> --json state,mergedAt,mergeCommit
git ls-remote origin refs/heads/<base>
```

- **Fast-forward:** `state: MERGED`, `mergeCommit.oid` is the pin, and base is the pin. GitHub marks a pushed PR merged a few seconds after the push, so read it again once before calling it unmarked.
- **Merge commit:** `state: MERGED`, base is `mergeCommit.oid`, and the pin is among that commit's parents (`gh api repos/<repo>/commits/<oid> --jq '[.parents[].sha]'`).

Then check each issue in `closingIssuesReferences` with `gh issue view`. Name any issue still open in the report. Closing it by hand releases its dependents, so that call is the human's.

## 4. Tag the pin

Under both ways, the tag goes on the pin itself, the commit consumers name. Nobody pins a merge commit's own SHA.

```
git -C <clone> tag <tag> <pin>                    # lightweight
git -C <clone> tag -a <tag> -m "<tag>" <pin>      # annotated, when the repo's tags are
git -C <clone> push origin refs/tags/<tag>
git ls-remote origin "refs/tags/<tag>*"
```

**Done when:** `ls-remote` shows the tag at the pin. For an annotated tag, the pin appears on the `^{}` line.

## 5. Confirm every pin is on base

```
git -C <clone> fetch origin --prune --tags
git -C <clone> merge-base --is-ancestor <consumer-pin> origin/<base> && echo on-base
git -C <clone> tag --points-at <pin>
```

Run the first check once per consumer pin. **This step gates step 6.** Every consumer pin must be on base, and the pin must carry its tag. A pin that is not on base keeps the branch alive: stop, name it, and leave every branch standing.

## 6. Remove what this session created

Remove each item in order, once its precondition holds:

1. **The worktree.** Move the session's working directory outside it first. If you are Claude Code and entered it, use `ExitWorktree` with `action: "keep"`. `EnterWorktree` refuses a submodule's worktree, so a session that worked in one drove it by path and has nothing to exit. Then run `git -C <clone> worktree remove <path>` and `git -C <clone> worktree prune`. Skip any entry marked `locked` or that this session did not create. A worktree with populated submodules refuses a plain remove even when clean: confirm `git -C <path> status` shows nothing modified inside them, then remove it with `--force`.
2. **The local branch.** `git -C <clone> branch -D <branch>`. Removing the worktree is what frees it.
3. **The remote branch.** `git -C <clone> push origin --delete <branch>`. If a worktree this session did not create still holds the branch, its session may push again: leave the branch and name it.
4. **A scratch clone** made for step 3: delete it.

## 7. Gate two: bring the primary checkout current

This step runs only when the PR's repo has its own primary checkout on this machine. A submodule checkout does not count: it follows the pointer its superproject records, and that pointer moves when a consumer lands, so the consumer's merge brings it current.

Gate two has the same shape as gate one, including both routes. Print what the checkout looks like now:

```markdown
PLAN:
- Primary checkout `<path>` is on `<base>`, <clean | N uncommitted files>, <N> behind `origin/<base>`
- Fast-forward it to `origin/<base>` (`<sha>`) with `git merge --ff-only`
```

In a repo with submodules, a `+` in `git submodule status` marks a stale pointer, not work. Add a line that syncs it with `git submodule update --init -- <path>`. Files modified inside a submodule are someone's work: name them and leave that submodule out.

Then ask, one question:

> Bring the primary checkout current as shown in the preview?

The options are **Yes, run it** and **No, leave it**, each carrying the full `PLAN:` as its `preview`. On yes, fast-forward only when the checkout is clean and `0` ahead. A **no** is a clean finish.

## 8. Hand back

Report the pin, how it landed (fast-forward, or merge commit `<oid>`), the tag, what was removed, and anything left standing and why. Then list the consumers, which can now land, each with the line the human types:

```
/squash-merge-and-clean-up <owner/name>#<n>
```

Next to any consumer flagged to re-pin, say that it goes back to its own session first. Then stop. Each consumer is its own door.
