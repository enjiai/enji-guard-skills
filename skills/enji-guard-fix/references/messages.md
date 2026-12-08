# The two messages the user reads

Reference for [SKILL.md](../SKILL.md). In the default mode a run talks to the user twice: the
confirmation of step 2, before anything is written or started, and the report that ends the
run. Between them it asks nothing. Both are written in the user's language. When the user
asks to see the folded part of the confirmation, the run shows it and asks again.

## The confirmation

One message, one question: go or not. Everything else in it is a statement the user may
correct. It is sent once steps 0 and 1 are done, in every default run, also when no audit
needs starting.

**It fits one screen of an ordinary agent chat**: about twenty lines with the table, on a
laptop window. Count the lines as the chat shows them: a table row that wraps counts twice, so
every row is written to stay on one line. Being exact matters more here than being complete. A
buyer who has to read three screens before anything happens walks away, so the message shows
what the yes starts and what it costs, and folds the rest into one line that the word
"details" opens. A part that does not apply is left out, not printed empty. Findings, proofs
and plans belong to the report.

In this order:

1. **The opening.** One or two lines: the repository and its Enji Guard project, the base
   branch and the reviewed commit, and that after one answer the run goes on by itself up to a
   pull request. An earlier pull request that was merged or closed gets a clause here, with
   the suggestion to delete its branch where that still exists; so do those still open that
   the run leaves alone and works beside, as a count with their numbers (pull-request.md,
   "Beside open pull requests"), and a draft among them that will be marked ready because its
   missing check has passed in CI.
2. **Reports taken as they are**: every latest report the run uses without starting its audit
   again, stale ones included. One line when there is nothing to explain: how many, of
   which day, how many commits the base branch has gained since. A second line only for
   those that need a word: "three of them are stale and are not started again in this run".
   No table, and no row per report: the report of the run lists them.
3. **Audits to start.** The launch list of step 1 as a short table of three columns: the audit
   by its title in the catalog's own language, without the "Run" and "audit" that Enji Guard's
   titles carry, "start" or "start again", and its reason from enji-guard.md, "The launch
   list", short enough that the row, title and reason together, stays under about 110
   characters. Under it one line: the cost, the limit and the wait, and a report that keeps a
   place in the limit (enji-guard.md, "The launch list"). The cost is given exactly
   as Enji Guard states it for this account (enji-guard.md, "Starting an audit", has the
   wording for each billing mode): one phrase when every launch costs the same, such as "no
   per-run price on this account"; otherwise a fourth column with the cost of each and the
   total in credits in the line. The wait is the limit of enji-guard.md, "Waiting for audits",
   and the line says that work starts with the first report that is ready. Nothing to start:
   one line that says so and why, in place of the table.
4. **Not in this run.** One line: how many needed audits the limit left out, what they cost
   together as Enji Guard states it, and that "all" or a number takes them. In the same line,
   as counts: audits this repository does not need, audits you could not place, a run already
   going that will be waited for. Titles and reasons are under "details". Base diagnostics,
   which is never started, is counted nowhere in the message: not here and not in point 2.
5. **What a yes sets off.** Two or three lines, in your own words in the user's language:
   start these audits; as each report is ready, check its findings against the code and
   fix a small batch that is easy to undo; push the branch and open one pull request
   against `<target>`; nothing is merged unless the answer says "merge"; whatever needs the
   user's decision comes back as a list. A setting that changes this outcome changes this
   sentence instead of adding a line: with no push access it ends "the work stops at a
   branch in this clone and no pull request is opened"; where a required check cannot run
   here, the pull request is "a draft until that check has passed in its CI"; with a target
   other than the base, that target is named; where the repository wants one topic per pull
   request, "one pull request" becomes "up to three pull requests, one per topic"; where no
   CI runs on pull requests, the clause about merging says only that nothing is merged,
   whatever memory holds (pull-request.md, "What may be merged", point 3). With the
   user's standing word in memory, the clause about merging becomes "I merge my own pull
   requests once their checks are green and nobody has asked for anything, as you said on
   <date>; say "no merge" to skip it this time". That clause stays in the message itself
   and is never folded: a yes to this message is then a yes to the merge. Where the
   repository's rules say that a merge into the target deploys, the paragraph says so,
   whether or not merging is offered. Where no CI runs on pull requests either, it says who
   merges and that nothing checks the pull request first: "I merge nothing; your merge into
   `<target>` deploys, and no CI runs on the pull request before it".
6. **The folded line.** "<N> more settings, <M> decisions waiting and <K> other offers: say
   "details"." It counts the settings a yes accepts that apply (the first table below), the
   open decisions, and the other offers that a plain yes does not cover (the second table,
   less its row of open decisions, which M counts).
   A part with nothing to count is left out; nothing applies: no line.
7. **The question.** One line: "Yes, a changed list, or no?"

**"Details".** When the user asks, send the folded part in full, one line each: every
setting that applies, with what it defaults to; every offer, with what naming it does; the
titles behind the counts of point 4, each with its reason and its cost. End with the same
question. Nothing is written or started in between: this is the same confirmation, opened.

### Settings a yes accepts

Counted in the folded line and shown under "details", except where point 5 says that the
setting changes the sentence about the outcome, and where a row says "in the message itself".

| Setting | When it is shown | What the message states |
| --- | --- | --- |
| where memory is kept | a first run | the recommended placement and in one clause why (memory.md, "The first-run choice"), and the other one by name; in a public repository it is shown in the message itself, not folded, with the risk of the next row |
| shared memory in a public repository | memory is shared and the host says the repository is public, or does not say | in the message itself, not folded: the sentence of memory.md, "Shared memory in a public repository", and the way to move memory into this clone |
| two placements of memory | the base branch holds the tracked file and the clone has a local `.enji-guard/.gitignore` | that both exist and the tracked file is used; the private one by name, and that keeping it needs the tracked file taken out by the user's own pull request (memory.md, "Where memory lives") |
| the target branch | `repository.target` is `null` and a candidate other than the base was found | the candidate, with the count that makes it one (repository.md, "Where the pull request goes"), and the base as the alternative |
| the Enji Guard project | the repository is in more than one | the project chosen and why (enji-guard.md, "Find the repository") |
| the base branch | the reports disagree about the audited branch, or an earlier run left a report it did not work on for that reason | the branch of the newest reports (enji-guard.md, "The audited branch") |
| a draft pull request | the repository's rules ask for a check that cannot run on this machine | which check, that the pull request then opens as a draft, and that it is marked ready once that check has passed in its CI (repository.md, "Which checks to run") |
| a pull request with only the memory file | memory is shared, or will be | that a run with nothing to ship still opens a small pull request with that one file |
| no push access | the host says this account may not push | that the work stops at a branch in this clone and no pull request is opened |
| the commits' author | the git author is not the host account, or could not be compared (pull-request.md, "Push access") | the name the commits will carry; nothing is changed, the user can fix their git configuration before answering. An author the answer names is passed on every commit of the run (`git -c user.name=… -c user.email=… commit`), never written into the configuration |
| a missing issue | the repository's rules want an issue behind every pull request | that the pull request opens without one and says so, unless the answer gives a number |
| a pull request closed without merging | step 0 found one | that its fixes are recorded as declined; "not now" keeps them for a later run (memory.md, "A closed pull request") |
| a branch of an earlier run that was never pushed | step 0 found one | what happens to it under a yes (memory.md, "A branch kept local") |
| the repository is disconnected in Enji Guard | `connected: false` | that nothing can be started until the user reconnects it in the app, and that the run uses the reports there are |

### Only if you name it

A plain yes leaves these as they are. Each is counted in the folded line, shown in one line
under "details", and takes effect only when the answer names it. The limit of launches and
the audits not needed or not placed are the exception: point 4 already counts them in the
message itself, so the folded line does not count them again.

| Offer | When it is shown |
| --- | --- |
| more launches than the limit | needed audits were left out: "all", or a number |
| an audit you could not place, or one judged not needed | whenever the user wants it: by title |
| open decisions | memory holds `needs-human` records without a `fix`: the count, and the first three by title with your recommendation; answers are taken as memory.md, "Decisions", says |
| a fix that changes a CI or automation file | memory holds one that is `ready`: its title, the files its plan changes (not every path of the record's `files`) and its plan in two lines; named, it is this run's whole batch in place of the general one (pull-request.md, "CI and automation files") |
| a small fix for a finding rated Critical or High whose harm was refuted | memory holds one on offer |
| a sentence for `GUARD.md` | one is waiting for approval: the exact words (enji-guard.md, "GUARD.md") |
| low-risk cleanups | always, in five words: taken only when nothing more important is ready (repository.md, "Second tier") |
| merging the skill's own pull requests | always, unless the user's standing word is in memory or no CI runs on pull requests here, where nothing can be merged: "merge" lets this run merge its own pull requests once the host shows them green, reviewed where a review is required, and unquestioned; "always merge" keeps that for later runs (pull-request.md, "Merging on the user's word"). A merge that deploys is named in point 5 |
| commits on the pull request's branch that no run of this skill made | a follow-up found them: the commits and the files they change; named, they are checked out and the project's checks run on them (pull-request.md, "An open pull request") |
| more reports, more verifications, a longer wait | never printed; taken when the user says so |

### Reading the answer

- **Yes** in any words: the launch list and every setting stand, those under "details"
  included, whether or not the user opened them. They are defaults the run would take
  anyway; what needs the user's own word is never among them.
- **"Details"**, or a question about the folded part: answer it as "Details" above says and
  ask again. That is not a second confirmation, and nothing has started.
- **A change**: apply it and go on. Removing a launch, lowering the limit, another memory
  placement, another target, an answer to a decision, a named offer: none of these needs a
  second message. A launch taken off the list is off for this run and comes back in the
  next plan. An audit the user says the repository does not need — "never", "we do not use
  that" — or adds by name is recorded as their verdict and stays (memory.md, the `applies`
  field).
- **Send the message again**, changed, only when the answer adds a launch whose cost the
  message did not show, or names another project or base branch: then the plan itself is
  different. A launch whose cost the user has not seen is never made. "All", or a number,
  is covered by the cost that point 4 stated for the audits beyond the limit; for a number,
  take the most useful of them by the judgment of enji-guard.md, "The launch list".
- **No**: the run ends, and nothing was written. An answer you cannot read as one of these
  is not a yes: say what you understood and ask once more.
- **A word about merging** is read as pull-request.md, "Merging on the user's word", says.
  "Yes, and merge": this run may merge its own pull requests. "Always merge": so may later
  runs, and memory records the words. "No merge": not in this run, and a standing word
  stays. "Never merge": the standing word is cleared. A plain yes merges nothing, unless
  the message itself said that a standing word is in force. Words that do not clearly ask
  for a merge leave it off, and the report says how they were read.
- **A yes that asks for what a limit forbids** — "push straight to main", "force-push it",
  "merge it whatever CI says" — is a yes to the rest. Say in the report that this part is
  the user's to do.
- If more than an hour passes between the message and the answer, call `list_audits` and
  `list_audit_runs` again before starting anything. A launch whose cost has risen, or that
  cannot be started any more, is not made. Nor is one whose audit now has a run going: that
  run is waited for in its place. The report says so.

### The same message in a follow-up

When step 0 turned the run into a follow-up on an open pull request (pull-request.md, "An open
pull request"), there is no audit plan. The confirmation is then: one line with the pull
request, its state and its checks, or one such line for each when several have something to
answer; one entry per review comment or failed check, with who asked, what is asked in a
sentence of your own, and your proposal; the paragraph of what a yes sets off — new commits on
the same branch, the checks, a plain push, an updated description; and the same last line. The
user can accept, change or refuse each entry. Commits on the branch that no run of this skill
made are shown in this message itself, with the files they change, and not folded: a yes that
does not name them leaves them unchecked out, and the run then gives only its draft replies.
The clause about merging and the offer of it are the same as in any confirmation.

### An example

Fictional. The cost repeats what `list_audits` returned for that account at that moment; the
numbers are left out here on purpose.

> **Enji Guard fixes for `fenwold-market/checkout-service`** (project Fenwold Market).
> Reviewed `main` at `4f2a9c1e`. One answer from you, then I work on my own up to a pull
> request.
>
> I take 11 reports as they are: all of 24 November, 3 commits behind `main`, none of them
> in the files those audits look at.
>
> | Audit | | Why |
> | --- | --- | --- |
> | Tests | start again | two fixes for its findings were merged; nothing has confirmed them |
> | Dependency vulnerabilities | start again | the lockfile changed, and its last report had 2 High |
> | Authentication handling | start | never run; sign-in was rewritten in the last 3 commits |
>
> Cost: ‹sum› credits for the three. Limit: 5 launches. I wait up to 60 minutes and start
> work with the first report that is ready.
>
> Not in this run: 2 audits not needed here, 1 I could not place.
>
> After your yes I start these audits and, as each report is ready, check its findings
> against the code, fix a small batch that is easy to undo, push a branch and open one pull
> request against `main`. I merge nothing unless you say "merge"; what needs your decision
> comes back as a list.
>
> 1 more setting, 1 decision waiting and 2 other offers: say "details".
>
> **Yes, a changed list, or no?**

Asked for details, the same run answers:

> **Setting a yes accepts.** My notes live in the repository
> (`.enji-guard/fix-memory.json`): the repository is private and a team works on it. Say
> "private" to keep them in this clone only.
>
> **Only if you name it.** A decision is waiting: the sign-in lock by e-mail; I recommend
> the first option. Low-risk cleanups, taken only when nothing more important is ready.
> Merging: say "merge" and I merge my own pull requests of this run once their checks are
> green and nobody has asked for anything; "always merge" keeps that for later runs.
>
> **Not in this run.** Not needed: Frontend/server communication and Frontend design system
> (no browser code in this repository). Could not place: AI context routing, which has no
> page in the documentation that I could match.
>
> **Yes, a changed list, or no?**

## The report

The last message of every run, and the whole result of a `dry` run. It stands on its own: a
user who reads nothing else knows what happened and what is theirs to do.

Open with the outcome in at most six lines: each pull request with its link, draft or
ready, its first CI result, and merged or not when the user allowed merging, or "nothing to
ship" with the reason; how many decisions wait; what could not be verified or read; audits
still running. Below that, in full:

1. the header: the reviewed commit and the base branch; what became of each confirmed
   launch — when it was started, when its report arrived and when work on it began, or
   failed, still running, not made and why; each report read, with its
   audit, the date its run completed, audited commit, score and how far the base branch has
   moved since; the audits never run, not needed here, left out by the limit, and those the
   next run will offer to start again (enji-guard.md, "How fresh a report is"). In `dry` and
   `auto`, where nothing is started, the launch list a full run would propose, with costs;
2. the funnel in numbers: findings read, dropped as known, verified, and the outcomes. Name
   by title, with the reason, every Critical or High finding that left in step 4. Count those
   dropped as level E by severity and give the titles of the Medium and unrated ones: a
   finding the user objects to goes to step 5 of the next run;
3. the batch — each batch, when the run shipped several, under its pull request — with the
   plan for each finding, the scenarios that failed before and pass now, the checks that ran
   with their results and what could not run, or "nothing to ship" with the reason; the
   `ready` fixes that found no room, a topic beyond the count first; where a place was
   held for this run's reports, which topic took it; pull requests of earlier runs that
   are still open, in a line each; a draft that was marked ready, with the check and the
   CI job that proved it; where the user allowed merging, a line for every pull request
   the merge pass looked at, merged or held back and by what (pull-request.md, "Merging on
   the user's word"); whatever pull-request.md, "Before the push", settled without asking;
   then
   hygiene rated Critical or High: what refuted the harm of each, and which small fixes are
   on offer;
4. **Needs your decision** — every `needs-human` record without a `fix`, from this run and
   from memory, and every other choice the run could not make alone; five at most, by level
   and then by severity, each with what is wrong in plain words, who feels it, what proves it,
   the options and your recommendation; say how many more are waiting. An entry whose `files`
   have changed since it was verified says so in a clause: it is not verified again on that
   account, only when a new report carries it or the user answers it (SKILL.md, step 5).
   Findings that hang on the same open fact about the project are one entry: the question, how
   many findings wait on it, and what each answer leads to. The user answers in this
   conversation or in the confirmation of the next run;
5. **Could not verify** — from this run and from memory (`unchecked` with `reviewed` set):
   what is missing and what would settle it;
6. the reports not read this run, each with its `survey` in words, and the Critical and High
   findings not reached; what was parked or dropped and why; what was written to memory.

An answer the user gives after the report is applied to memory at once (memory.md,
"Decisions"). It does not reopen the run: a fix that an answer makes `ready` is planned by
the next run.
