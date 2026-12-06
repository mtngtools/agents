# The lanes' issue

The template `tickets-to-lanes` fills in step 4. Replace every `<…>`, add one row per lane and per handoff, and drop any friction bullet that doesn't apply. Everything below the rule is the issue body.

**Title:** `Agent communication: <N> <fan-out skill> lanes building map #<map>`

---

## Parent

Map #<map>. This issue is where the <N> `<fan-out skill>` sessions building the map's backlog coordinate, with the sessions that work beside them. <Human> started them on <date>. It is not a build ticket: the `agent:communication` label marks it, and only <Human> closes it.

## Lanes

| Lane | Integration branch | Tickets, in build order | Waits on |
|---|---|---|---|
| <n> — <area> | `round/<map>-<area>` | #a → #b; #c ∥ #d | Lane <m>'s #x, for #y (H<k>) |
| <n> — <area> | `round/<map>-<area>` | #e ∥ #f; #g | nobody |

Build only your own lane's tickets. A ticket in another lane is taken, even if it looks free. Build every ticket that doesn't wait before you start waiting.

## Handoffs

| | From | Hands off | When | To | Unblocks |
|---|---|---|---|---|---|
| H<k> | Lane <n> | #x, #y | both integrated, gate green; before #z | Lane <m> | #t |
| H<k> | Lane <n> | the whole lane | PR open | Lane <m> | #u |

## Coordinator and support sessions

**The coordinator** runs `/coordinate-lanes` for <Human>. It keeps one `COORDINATOR board` comment here, edited in place, listing <Human>'s moves, the questions waiting on <Human>, and the jobs out. It tells <Human> what to do and when, and sends jobs to the support sessions. It builds nothing, and never merges, tags or closes. If it asks you for a status, post one line here.

**Support sessions** run `/support-lane`: one beside each lane, plus any the coordinator asks <Human> to start. Each takes jobs from the coordinator and from its own lane, carries both grants as a lane does, and reports each job here with a `SUPPORT <n>: JOB <slug> …` line. Once its lane is done, it is where <Human> types the lane's human-only steps.

**Lanes: hand your support session the jobs that would fill your context,** such as a flake to chase on clean `main`, a long log to read, or a conflict on a handoff. Message it, looked up by its `CHECK-IN Support <n>` line, with a short slug, what to do, where, and the check that says it's done. Carry on with other work; its answer arrives as a message. A result with a SHA is on a `support/<map>-<area>-<slug>` branch: merge it into your integration branch. When its answer is all you have left, wait for it as you would for a handoff.

## Protocol

Each lane runs under `<fan-out skill>`'s *in a lane* section. You push at the handoffs you give, wait on the handoffs you take and on nothing else, and stack those onto your integration branch. The steps below show how.

**Check in.** First, run `ListAgents`. Its first line gives your session's name and its `[ref]`. Then comment here, copying both exactly: `CHECK-IN Lane <n> — session <name> [<ref>]`. The others check in here too: each lane's PR reviewer as `CHECK-IN Reviewer <n> — session <name> [<ref>]`, each support session as `CHECK-IN Support <n> — session <name> [<ref>]`, and the coordinator as `CHECK-IN Coordinator — session <name> [<ref>]`. A later check-in for the same role replaces an earlier one. Two sessions can share a name, and the ref is what tells them apart.

**Message a session** by looking it up, never by name alone. Run `ListAgents`, find the row whose name *and* ref match that session's check-in, and send to that row. If two rows share the name, send to `<name> [<ref>]`. A ref resolves only when you've just read it from a listing, so run the lookup before every send.

**Announce each closes candidate.** A ticket becomes a closes candidate once its work is on your integration branch with every acceptance criterion met and the gate green. In other words, it would get a `Closes` line if your PR opened now, assuming the review passes. Comment once per ticket:
`CANDIDATE Lane <n>: #<ticket> @ <sha>`
The SHA can be one you haven't pushed yet. The line announces the ticket as done; it doesn't claim the review passed or close anything.

**Hand off.** Push your integration branch with an explicit refspec (`git push origin round/<map>-<area>:round/<map>-<area>`). Then comment here, and `SendMessage` each receiving lane and the coordinator, the same line:
`HANDOFF H<k> — Lane <n>: #x #y on round/<map>-<area> @ <sha>, <gate> green`

**Take a handoff.** Run `git fetch origin round/<map>-<area>` and merge that SHA into your integration branch. Branch the tickets that were waiting off your integration branch after that merge. If the sibling's PR has already merged, merge `origin/main` instead. Either way, add a stacking row to your PR's table: *stacked on Lane <n> @ <sha>, handoff H<k> on #<this issue>*.

**Wait.** Watch this issue with `Monitor`, polling its comments every 5 minutes for your handoff line. When a sibling's message arrives, read it with `ReadNotifications`. If the lane you wait on has posted nothing here for 90 minutes and `ListAgents` shows it offline or missing, do three things: comment `STUCK Lane <n> — waiting on H<k>`, message the other lanes and the coordinator, and hand back what you have.

**Finish.** Open one PR for your lane against `main`, normally rather than as a draft. Its body lists every lane it stacks on, with the SHA, and the merge order below. Then comment `DONE Lane <n> — PR #<pr>`, message every lane that waits on you and the coordinator, and message your reviewer, named in its check-in, to start: `PR #<pr> is open`. The review is for <Human>, and your lane's work ends at `DONE`.

**Messages and this issue.** Post here everything another lane needs, and send a message too so a waiting lane wakes. Messages can be missed, so re-read this issue's comments before you wait and before you finish.

**Lifeguard.** A lifeguard session may watch these lanes. It checks in with a `LIFEGUARD on duty — session <name> [<ref>]` comment and never touches your work. If it messages you, post a one-line status here. The coordinator takes the rescue from its alerts.

## What goes on the map, not here

This issue is for coordination only: check-ins, candidates, handoffs, stuck, done, the lifeguard's alerts, the coordinator's board and the support sessions' job lines. Everything else goes where it would go if you were working alone:
- new fog or a map-level finding: a comment on #<map>;
- a ticket-level finding: a comment on that ticket;
- borrowed and parked calls: your PR.

Don't edit #<map>'s body. With <N> sessions rewriting one body, each loses the others' lines.

## Expected friction

- **Shared spec pages.** <page>'s status line records Lane <n>'s #a and Lane <m>'s #b. Expect conflicts there, and keep both entries.
- **Merge order, for <Human>:** <Lane … first, then …, the tail last>. After each merge, the branches stacked on it merge `origin/main`, so their diffs show only their own lane.
- **Environment.** <a known gate failure that is not the branch's fault, and how to confirm it on clean `main`>
- **Not in any lane:** #<n> (<reason>), …
