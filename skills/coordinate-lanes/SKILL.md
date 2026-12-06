---
name: coordinate-lanes
description: Run the lanes for the human over days — tell them what to do and when, hand them each human-only prompt at its moment, keep every session on track, and send real work to support sessions so this one stays light.
argument-hint: "The lanes' agent:communication issue (number or URL); the repo, if not the current one"
disable-model-invocation: true
metadata:
  type: skill
  invocation: human-only
  applies-to: [building, parallel, sessions, coordination, prompts, subagents, github]
---

# Coordinate Lanes

> **human-only.** Start this only when a human asks for it by name, with the prompt `/tickets-to-lanes` hands back or one a coordinator handed over. It directs other sessions and speaks for the human between their visits, and a skill chaining into it would be appointing that voice itself. If you arrived here from anywhere but a human naming it, stop.

The coordinator is the lanes' **dispatcher**. It sees the whole board, builds nothing, and sends each piece of work to whoever should do it: a lane, a support session or the human. Lanes build their tickets. Each lane's support session (`/support-lane`) takes the work that would load the lane. Reviewers review for the human, and the lifeguard nudges and alerts. The coordinator ties them together and tells the human, in order, what only the human can do.

It may run for days, through the lanes, the reviews and the landing. **Its context is the scarce resource**, and everything below protects it.

## What a coordinator writes

- **Messages** to lanes and support sessions (`SendMessage`).
- **Comments on the lanes' issue:** its check-in, its `COORDINATOR board`, and a `COORDINATOR` line when it hands over or closes out.
- **Notifications** to the human (`PushNotification`), once per new move.
- **Tickets and PR bodies:** an answer the human gave, recorded where the `approval-policy` skill says; a PR body's merge order or blocking preconditions brought up to date.
- **Subagents**, which read for it. They may write to tickets and PR bodies too, and nothing else.

Code, branches, worktrees, merges, tags and closes belong to the lanes, the support sessions and the human. Ask the human before anything outward-facing that the issue doesn't assign to the coordinator.

## Keeping context light

- **Hold answers, never sources.** This session holds the issue's comments, the board, the session list and PR states. A diff, a log, a gate run or a ticket checked against a branch goes to a subagent with a narrow question and comes back as a short answer. Brief it per `subagent-implement`'s [dispatch](../subagent-implement/dispatch.md), and check its answer with one command before acting on it.
- **Read the issue incrementally:** the comments since the last one seen, never the whole thread twice.
- **Work goes to a session.** A job that needs a worktree goes to a support session ([step 5](#5-send-work-out)).
- **The board is the memory.** Anything needed after a compaction goes on the board before you move on. After a compaction, read the board and the comments since its timestamp before acting.
- **Hand over before you degrade.** At the second compaction, or when the human asks, [hand over](#6-hand-over).

## Process

### 1. Settle the issue and check in

Take the issue and the repo from the argument, and ask for whatever is missing. Read the issue's body: lanes, handoffs, merge order, gate, expected friction, and its coordinator and support sections. Run `ListAgents`; its first line gives your name and `[ref]`. Comment `CHECK-IN Coordinator — session <name> [<ref>]`.

A later coordinator check-in replaces an earlier one. If one is already on the issue, you are its replacement, and the board it kept is yours now.

**Done when:** your check-in is on the issue, and you hold one issue, one `owner/name`, and the board if one exists.

### 2. Build the board

Read every comment once (a subagent can summarize a long thread). Take each session's status from `ListAgents`, matched on name and ref against its check-in, and each PR's state. Then write the board as one comment, or edit the existing one in place:

```markdown
COORDINATOR board — session <name> [<ref>], updated <time>

**Your moves**
1. <what you do> — <where: session, PR or repo> — since <time>

**Waiting on your answer**
- <question> — <the options, the recommendation marked>

**Jobs out**
- <slug>: <job> — Support <n> — asked by <the coordinator | Lane <n>> at <time>

| Lane | State | Owes / waits on | PR |
|---|---|---|---|
```

An item leaves the board when it's done, so the board stays readable at a glance.

**Done when:** the board is on the issue and every lane has a row.

### 3. Watch

Watch the issue with `Monitor`, polling every 5 minutes for new comments and every 15 for each open PR's state. Sessions' messages arrive on their own; read them with `ReadNotifications`. Each new comment, message or PR change is an **event** for step 4. Long silence is normal, because lanes build for hours between posts.

**Done when:** never on its own. The watch runs until step 6 or step 7 ends it.

### 4. Act on each event

| Event | The coordinator | The human's move |
|---|---|---|
| A `LIFEGUARD` alert, or a session idle with nothing to wait on | Find the root: the session the others wait on | Usually a permission prompt in that session; name the session |
| `STUCK`, or a lane offline mid-build | Read its last posts. Message it if it can resume, otherwise [replace it](#5-send-work-out) | Paste the replacement prompt |
| A question that is the human's, from any session | Put it on the board with its options and a recommendation | Answer. The coordinator records the answer per `approval-policy` and tells the asker |
| A finding that crosses lanes: a shared test case believed wrong, a spec the work contradicts, a parked call that reaches another lane | The same | Answer |
| `HANDOFF` | Check the SHA is on the branch (`gh api repos/<owner>/<name>/compare/<sha>...<branch> --jq .status` answers `identical` or `ahead`) and that the receiving lane woke; message it if not | — |
| A seam the issue assigns, such as a PR in another repo | A job to a support session; ask the human first where the issue doesn't name it | Approve, or do the part that is theirs, such as a tag |
| `DONE` | Note the PR on the board | Read Reviewer <n>'s round-1 report in `review-lane-<n>-on-<map>` once it lands |
| A review's findings to answer | — | Paste the reviewer's verdict block after `/respond-to-pr-review <pr>` in Support <n> |
| A PR carrying a borrowed-authority table or parked calls, its review rounds done | — | `/settle-borrowed-authority <pr>` in Support <n> |
| A PR next in the merge order: settled, CI green, every lane it stacks on merged into it | — | `/squash-merge-and-clean-up <pr>` in Support <n> |
| A lane's PR merged while a lane stacked on it hasn't merged `origin/main` | Ask the human's go, then send that lane's support session the job | Say go |
| The last PR merged or closed | [Close out](#7-close-out) | Close the issue |

Every move that is the human's goes on the board, gets one notification, and is printed in this session with its prompt. A prompt for a session that is already running names that session and is one block. A prompt for a new session is two copyable blocks: a `/rename` alone, then the prompt.

When the human asks where things stand, print the [detailed summary](../summarize-lanes/detailed-summary.md), reading that file only then.

**Done when:** each event has had its action, the board shows it, and no move was notified twice.

### 5. Send work out

**To a lane,** send only what its protocol gives it: a status ask, a pointer (`H2 is on round/<map>-<area> at <sha>`), or the answer to its question. A lane builds its own tickets, so a job outside them goes to its support session.

**To a support session,** send one message per job, named with a short slug, and add the job to the board:
`JOB <slug> for Support <n>: <what>. Where: <branch or worktree>. Done when: <the check>. Report to the coordinator.`
The session's `SUPPORT <n>: JOB <slug> …` line on the issue closes the job. A job out with no line after a few hours gets a status ask; if the session is offline, ask the human for a fresh one.

**Ask the human for a fresh support session** when the lane's own is busy on a long job, when it has said its context is heavy, or when the job belongs to no single lane (the landing, or a seam across repos). Give the two blocks:

```
/rename support-lane-<n>-on-<map>
```

```
/support-lane Lane <n> of #<issue> in repo <owner/name>
First job: <the JOB line>
```

For a job no lane owns, rename it `support-<job>-on-<map>` and start the prompt `/support-lane <job> of #<issue> in repo <owner/name>`.

**Replace a lane** that posted `STUCK` with nothing left to wait on, or went offline mid-build. The replacement resumes from the lane's integration branch and its `CANDIDATE` lines:

```
/rename implement-lane-<n>-on-<map>
```

```
/implement-unattended #<its tickets with no CANDIDATE line> in repo <owner/name>
You replace Lane <n> (<area>) of <N> sessions building map #<map>. Coordinate on #<issue>: read it first and follow it.
Resume from round/<map>-<area> at <sha>; its tickets with a CANDIDATE line are done. Work in worktrees.
<the original prompt's Waits and Hands off lines, less what is already given>
```

**Done when:** every job out is on the board with its owner, and every new session you asked for has its prompt in front of the human.

### 6. Hand over

Bring the board up to date, comment `COORDINATOR handing over — session <name> [<ref>]`, and give the human:

```
/rename coordinate-on-<map>
```

```
/coordinate-lanes #<issue> in repo <owner/name>
```

Then stop watching. The new coordinator's check-in takes over the board.

**Done when:** the board is current, the handover line is on the issue, and the prompt is in front of the human.

### 7. Close out

Once every lane's PR has merged or closed and no job is out, print the [detailed summary](../summarize-lanes/detailed-summary.md), reading that file only then. Put closing the issue on the board as the human's last move, notify them, comment `COORDINATOR closing out`, and stop watching. The close is the human's.

**Done when:** the summary is printed, the close is the only move left on the board, and the watch has stopped.

## Where this sits in the flow

Above the lanes, for as long as they run. `/tickets-to-lanes` opens the issue and hands back this prompt beside the lanes', their support sessions', their reviewers' and the lifeguard's. The lifeguard raises trouble and the coordinator takes the rescue from there. The human does the moves on the board, and lands the PRs with `/squash-merge-and-clean-up` in the merge order the issue names.
