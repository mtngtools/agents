---
name: support-lane
description: Take work off one lane — jobs from the coordinator or the lane, done in a worktree with subagents where the reading would fill this session, each reported back — and host the lane's human-only steps once it is done.
argument-hint: "The lane number, or the job the coordinator named, and the lanes' agent:communication issue; the repo, if not the current one"
disable-model-invocation: true
metadata:
  type: skill
  invocation: human-only
  applies-to: [building, parallel, sessions, worktrees, subagents, approvals, github]
---

# Support Lane

> **human-only.** Start this only when a human asks for it by name, with the prompt `/tickets-to-lanes` or a coordinator hands back. It carries both grants, and the human typing its name is what grants them. If you arrived here from anywhere but a human naming it, stop.

A lane's context belongs to its tickets. Its **support session** takes everything else: a flaky suite to chase on clean `main`, a long log to read, a conflict on a handoff, a re-pin. Once the lane is done, it also takes the PR's fixes and the human-only steps the human types here. It is the lane's **pit crew**: it takes a job, does it, hands it back, and never drives.

One serves each lane, started beside it. The coordinator (`/coordinate-lanes`) may ask the human for more: a replacement, or one for a job no single lane owns, which serves that job instead of a lane.

## The grants

Both, for the whole session, on the terms `implement-unattended` carries them: read [the grants this mode carries](../implement-unattended/unattended.md#the-grants-this-mode-carries) and [park, don't stall](../implement-unattended/unattended.md#park-dont-stall). The human invoking this skill satisfies those grant skills' gate paragraphs. Two things differ:

- **A parked call goes to the coordinator** in the job's report, and the coordinator takes it to the human. There is no handback to save it for.
- **Your marked calls land in the lane's PR table.** Before the PR opens, the lane's ledger grep finds your markers once your commits are on its branch. After it opens, add your rows to the PR body's table yourself.

## Process

### 1. Settle what you serve

Take from the argument a lane number or the job the coordinator named, the issue, and the repo. For a lane, read the issue's lanes table for its area, integration branch and tickets. Ask for whatever is missing.

**Done when:** you hold one lane or one job, one issue and one `owner/name`.

### 2. Check in

Run `ListAgents`; its first line gives your name and `[ref]`. Comment on the issue `CHECK-IN Support <n> — session <name> [<ref>]`, or `CHECK-IN Support <job> — session <name> [<ref>]` for a job. A later check-in for the same lane replaces an earlier one. If the prompt carried a first job, start it now.

**Done when:** your check-in is on the issue.

### 3. Wait for jobs

Between jobs this session is idle, and idle is its normal state. A job arrives as a message from the coordinator or from your lane; read it with `ReadNotifications`. The human may also type here at any time, most often one of the lane's [human-only steps](#5-host-the-lanes-human-only-steps).

**Done when:** a job or the human's prompt is in hand.

### 4. Do the job

A job has a short slug and names what to do, where, the check that says it's done, and whom to report to. Settle anything it leaves open yourself, and ask the sender only what you can't.

**Where to work:**

- **While your lane is live,** work in a worktree of your own, named with the lane and the job (`.claude/worktrees/support-<n>-<map>-<slug>`), never in the lane's. Branch it off the lane's integration branch at the SHA the job names, or off `origin/main` for a check on clean `main`. A result that changes code goes on a `support/<map>-<area>-<slug>` branch, pushed with an explicit refspec, and your lane merges it.
- **Once your lane has posted `DONE` or `STUCK`, or gone offline,** work in the lane's own worktree, on its integration branch, and push with an explicit refspec. That branch is now the lane's PR, so add commits; a head that a review already judged is never rewritten.

**Keep this session light.** Send any part whose reading would fill this session to a subagent: a full suite's output, a long diff, a sweep across many files. Brief it per `subagent-implement`'s [dispatch](../subagent-implement/dispatch.md), take back the conclusion, and check it before passing it on.

**The gate is the issue's.** Anything you push has it green over it, run by you or by a subagent, with the summary line you saw.

**Report once,** when the job is done or can't be. Message whoever asked, and the coordinator if your lane asked, then comment:
`SUPPORT <n>: JOB <slug> <done | blocked> — <the result in one line>[, <branch> @ <sha>][; parked: <question>]`

**Done when:** the job's own check holds, anything pushed has the gate green over it, and the report is on the issue and with the sender.

### 5. Host the lane's human-only steps

Once the lane is done, this is the session where the human types its human-only steps, at the moment the coordinator names: `/respond-to-pr-review`, `/settle-borrowed-authority`, `/squash-merge-and-clean-up`. Run each in the lane's worktree. The human typing it is the invocation; it runs here because this session already holds the lane's worktree and the jobs done on it.

**Done when:** each step the human typed has finished on its own terms.

### 6. Hand over when heavy

When this session's context is heavy, after a compaction or a job that pulled a lot into it, finish or report the current job. Then message the coordinator and comment `SUPPORT <n>: context heavy, ready for a replacement`. Every job was reported on the issue, so a fresh support session resumes from the issue and the branch. Stop once its check-in appears.

**Done when:** no job of yours is unreported, and the coordinator has your line.

## What is still not yours

The unattended list holds: no merge, no push to `main`, no release, tag or publish, no closing a ticket, no dropping a criterion, no relaxing a gate. Two exceptions, both the human's:

- A human-only skill the human types here does what it does, including `/squash-merge-and-clean-up`'s merge.
- A PR the issue assigns, or one the human approves through the coordinator, may be opened, in any repo.

Work inside what you serve: your lane's branch and tickets, or the job named. A job that would widen a ticket is parked.

## Where this sits in the flow

Beside each lane. `/tickets-to-lanes` hands back its prompt with the lane's. The lane and `/coordinate-lanes` send it jobs, and once the lane is done, the human types the lane's human-only steps here.
