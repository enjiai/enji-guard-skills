# Enji Guard for this skill

Reference for [SKILL.md](../SKILL.md): how to find the repository in Enji Guard, which tools to
call and what their answers mean, which audits a repository needs and where the
documentation says what each examines, how fresh a report is, which audits a run starts, how
they are started and how the run works while they finish, how to read a report and what was
published after it, and what `GUARD.md` is.

The MCP server is `https://guard.enji.ai/mcp`, registered in the agent as `enji-guard`. The
descriptions the server sends with its tools and the product documentation at
`https://guard.enji.ai/docs/getting-started/mcp-tools/` are the source of truth on facts about
the tools: parameters, fields, limits and codes. Where they differ from this file, they win.
They do not relax the skill's limits: this skill starts only the launches the user confirmed.

## The tools

| Tool | What it returns | Cost |
| --- | --- | --- |
| `list_projects` | projects the signed-in account can access: `id`, `name` | free |
| `list_repositories` | repositories of one project: `id`, `name` (the provider path, `owner/repo`), `provider`, `connected` | free |
| `list_audits` | the audits that can be started on a repository: `action_key` (such as `audit.security`), `title`, `report_group`, `billing` | free |
| `list_audit_runs` | run history of a repository, newest first; `action_key` narrows it to one audit; `limit` 1–10, default 5 | free |
| `get_audit` | the state of one run: `status`, `created_at`, `completed_at`, `report_url` | free |
| `get_audit_report` | the report text of one run, in parts; `limit` is a size in bytes, 4–32,000, default 16,000 | free |
| `run_audit` | starts one audit; returns `task_id`, `status`, `report_url` | can use credits |

Identifiers form a chain, and each is copied exactly as returned: `list_projects` gives
`project_id`; `list_repositories` gives `repo_id`, which is Enji Guard's own identifier and not
the provider's number, URL or `owner/repo`; `list_audits` gives `action_key`; `list_audit_runs`
and `run_audit` give `task_id`.

Lists come in pages. While a response has `has_more: true`, call again with its `next_cursor`
as `cursor` and every other input unchanged, even after an empty page.

## Find the repository

1. Take the provider path from `git remote get-url origin`: drop the host and a trailing
   `.git`, so that `git@github.com:fenwold-market/checkout-service.git` becomes
   `fenwold-market/checkout-service`. Do not print the URL: it can hold a token.
2. With identifiers in memory or in the launch message, confirm them with `list_repositories`
   for that project, every page, check that the repository's `name` equals the path, and go
   on. Without them, call `list_projects`, every page, and `list_repositories` for every
   project, and collect each repository whose `name` equals the path, ignoring letter case.
3. One match: keep `project_id`, `repo_id` and `name` for memory. These identifiers are not
   secrets: every report link contains them. Several matches: take the project whose history
   holds the newest finished run for this repository, name it in the confirmation, and let
   the user name another.
4. No match: stop. Either the repository is not in an Enji Guard project that the signed-in
   account can see, and the user adds it in the Enji Guard app; or `origin` is a fork or a
   mirror of the audited repository, and the skill needs a clone whose `origin` is the
   repository Enji Guard audits, because every command here works against `origin`.
5. `connected: false`: go on reading, and put no audit on the launch list until the user has
   reconnected the repository in the app; the confirmation says so.

The skill works on one repository, the one it runs in. Other repositories of the same project
are left alone.

## Which runs to read

One history serves all audits. Call `list_audit_runs` without `action_key` and with `limit`
10, and page on while `has_more` is true, five pages at most. Rows come newest first, so the
first finished and readable row of an `action_key` is that audit's latest report. When the
history ends, an audit with no row has never run: there is nothing more to ask about it, and
step 1 treats it as never run. Only when five pages were not enough, call
`list_audit_runs` with `action_key` and `limit` 2 for each audit that still lacks a finished
and readable run, and page on, five pages at most.

- Finished: `status` is `completed`. With `pending` or `in_progress` the run is still going:
  note its `task_id`, step 3 waits for it. `failed` ended without a result.
- Readable: `report_status` is `ready`. Only this field says whether there is a report to
  read. `pending` means none is readable now. `unavailable` means there is none to read:
  either the saved report cannot be read, and `report_error` says `INVALID_REPORT` or
  `REPORT_TOO_LARGE`, or the run itself is unavailable. Skip an audit without a readable
  report and name it in the run report.
- `task_available: false` — the run no longer exists or is out of reach: it has no status and
  no dates, and with `task_error` set no report link either. When a page has
  `has_unavailable_runs: true`, coverage is partial. Say so in the run report: partial coverage
  is not "checked, nothing found".
- A newer run of the same audit is still going: nothing is started for that audit. If the
  wait of step 3 ends before it does, use the latest finished report and say that a newer
  one is on its way ("Waiting for audits").
- A report whose `task_id` is already in the audit's `reports` in memory is not read again.

The history also holds an `action_key` that `list_audits` does not return: an audit hidden or
unpublished later, or Web Pentest, which cannot be started over MCP. Read those reports too;
never put them on the launch list.

## The survey

Step 1 needs three facts about every latest report before anything is read in full: its
score, the branch and commit it audited, and whether it shows a Critical or High finding.
Memory has them for a report it has met. For any other — its `task_id` is not the audit's
`latest`, or its `survey` is `null` and it is not in `reports` — call `get_audit_report` with
a `limit` of 3,000, and once more by cursor if the score or the audited commit has not
appeared yet. Base diagnostics has no score and no findings and is never started, so one part
is enough for it, and the branch and commit it shows or leaves out decide nothing.

The audit's `survey` for memory is `high` when those bytes show a Critical or High label on
any finding — in the summary's count, a findings row or a checklist item; `none` when the
summary says there is none, or counts every finding by severity with no Critical or High
among them; `silent` otherwise. A full read sets it to what the report holds: `high` when any
finding ends up Critical or High by "Reading a report", a label taken from a recommendation
or a checklist included; `none` otherwise. The same bytes usually say what the audit
examined (`What Was Checked`), which "Which audits this repository needs" uses.

### The audited branch

A report that names another audited branch than the base makes that branch the base.

- **In step 1**, before the confirmation: fetch `origin/<base>` and repeat steps 0.1–0.2, 0.4
  and 0.5 with it. Nothing has been created yet, so there is no worktree to switch, and the
  confirmation names the base it found.
- **In step 3**, when the first report to name a branch arrives after the confirmation and
  the run has committed nothing yet: fetch that branch (repository.md, "History"), switch the
  run's worktree in place (`git checkout --detach origin/<base>`; never remove and recreate
  its directory), repeat the same steps and go on. A stop that those steps call for ends the
  run with its report. Where memory names no other target, the pull request now goes to this
  base, which the confirmation did not name: the report says so in its first lines.
- **In step 3, once the run has committed a fix, or when the report disagrees with reports
  already used**: survey it and do not work on it. The run report names it, and the
  confirmation of the next run settles the base (messages.md, "Settings a yes accepts").

## Which audits this repository needs

The catalog changes: audits are added, renamed and split, and it keeps growing. So this
skill holds no list of audits, and no audit is judged by its name alone. Decide for every
audit of the catalog with two things in hand.

**What the audit examines** — its subject, in one phrase of your own, such as "the queries
the application sends to its database" or "how the browser code talks to the server". The
main source is the audit's page in the Enji Guard documentation ("The audit's page in the
documentation" below): it opens with the question the audit answers and says what the audit
looks at. The `title` in `list_audits`, and any description the server sends with it, only
name the audit. The head of its latest report (`What Was Checked`), when there is one, shows
the same subject as it was applied to this repository.

**Whether this repository has that subject** — a fact found by reading the base branch:
`git ls-tree -r --name-only origin/<base>`, the manifests and lockfiles, `git grep`. The
survey of Base diagnostics, when there is one, already maps the repository; check what it
says against the tree.

| The subject is | Verdict | For instance |
| --- | --- | --- |
| a part this repository has: a path or a manifest entry shows it | needed | a database audit, and the tree holds migrations and a database driver |
| a part this repository does not have: a search that would find it finds nothing | not needed; that search is the reason | the same audit, and the tree has no driver, schema, migration or query |
| a practice every codebase is expected to have: tests, CI, configuration, handling of secrets | needed. A missing practice is what such an audit reports, not a missing subject | a test audit, and the repository has no tests at all |
| tied to a premise about the project that the host or the repository's own rules settle | needed only when the premise holds | readiness for publication, and the host says the repository is private (`gh repo view --json visibility`) with no word about publishing it |
| something you cannot place | not placed: not started on your own judgment, and counted in the confirmation, where "details" names it and the user can add it | |

The verdict decides only what may be started. A report that exists is read whatever the
verdict: the audit ran, and its findings are checked against the code like any other.

Never on the launch list, whatever the verdict:

- an audit that leaves nothing to fix: Base diagnostics maps the repository;
- an audit whose `billing.mode` is `unavailable`, or that the catalog does not return;
- any audit while the repository is `connected: false`.

Keep the verdict and its reason in the audit's memory record (`applies`, `why`): the subject
in your phrase, then the fact that decided and, where a search decided it, that search and what
it printed, such as `git ls-files '*.sql'` printing nothing, so that the next run repeats
exactly that search. A `why` that holds no search, as older versions of this skill wrote it,
gets one now: choose the search, run it, and rewrite the line with it and what it printed.
Your own verdict is checked again in every run: it is the same cheap
search, and a repository gains a database or a frontend. The user's verdict stands until the
user changes it: an audit they said the repository does not need is not put on the list again,
and one they added stays.
Taking a launch off one run's list is not such a verdict: it comes back in the next plan.

### The audit's page in the documentation

Every audit has a page in the Enji Guard documentation, in its `audits` section; that
section has no page of its own, only the pages in it. The pages are public:
read them with whatever your agent has for fetching a web page. A page opens with the
section "What this audit answers", the audit question in a sentence, and goes on to what the
audit checks and what it leaves out.

Read the page of an audit the first time the skill meets it — memory has no `applies` for it —
and again when its `title` in the catalog no longer fits the phrase in `why`: memory keeps no
title, so that phrase is what a later run compares. The phrase you take from the page stays in
`why`, so a later run fetches nothing for an audit it has placed.

No page names an `action_key`, and the address does not always follow from it. To find the
page:

1. **Try the address the key suggests**: the `action_key` without `audit.`, with hyphens
   for underscores, as in `https://guard.enji.ai/docs/audits/security/` for
   `audit.security`. It is the page when it answers and its heading is about the same audit
   as the `title`, whatever the wording: "How the security audit works" for a title such as
   "Run security audit". Try once; do not guess other spellings.
2. **Otherwise take the list, once per run.** The documentation home,
   `https://guard.enji.ai/docs/`, links every audit page by its title under "Audit
   catalog"; `https://guard.enji.ai/docs/audits/overview/` carries the same list. Where a
   page cannot be read as a list of links, `https://guard.enji.ai/sitemap.xml` leads to the
   same addresses, without titles. Match by the words of the `title`, leaving out "Run" and
   "audit": the audit titled "Run external integration reliability audit" has the page
   "External integration reliability audit". Match against the link's text and against the
   last part of its address: the list can show a page under a shorter name than its address
   carries, as "Tests" for `…/audits/test-quality/`.
3. **One page matches**: read its opening section. **Two could match, or none**: this audit
   has no page you can rely on, so do not pick the nearest one.

Without a page — none matches, the documentation cannot be reached, or the agent has no way
to read a web page — take the subject from the `title` and the head of the audit's latest
report. If those do not show it either, the audit is "not placed": it is not started on
your own judgment, and the confirmation counts it among the audits the user can add. Say in
the report which audits were placed without their page.

## How fresh a report is

A report describes its audited commit. For the latest report of every needed audit count the
commits the base branch has gained since:
`git rev-list --count <audited commit>..origin/<base>`.

| State | When | In the plan |
| --- | --- | --- |
| **Current** | the count is zero | used as it is. It cannot be run again until the branch moves ("Starting an audit", point 5). What it took from outside the repository, such as vulnerability advisories, is still as old as the report: say both. "Advisories newer than the report" covers the advisories |
| **Behind, still good** | the count is above zero and none of the three conditions below holds | used as it is; the message says how far behind |
| **Stale** | the count is above zero and at least one condition holds | started again, with the condition as the reason |
| **No report** | the audit never ran, or its latest run failed or left no readable report | started |
| **On its way** | a run of the audit is `pending` or `in_progress` | nothing is started; step 3 waits for that run |

A report that is behind is stale — old and probably no longer true of the code — when at
least one of these holds:

1. **A fix has landed.** A finding of this audit has a `fixed` record whose fix is on the
   base branch and not in the audited commit (memory.md, "Earlier fixes"). A `fix` that names
   the branch of a merged pull request counts as its merge commit (pull-request.md, "Pull
   requests of earlier runs"). Only a new report shows whether the fix worked.
2. **Its ground has moved.** Compare `git diff --name-only <audited commit>..origin/<base>`
   with the files this audit looks at:
   - the files its findings name — the `files` of the records this report is `seen` in.
     Stale when a third of them or more have changed;
   - where the subject is a small, nameable set of paths — a manifest and its lockfile, the
     CI definitions, a schema and its migrations, the agent instruction files — those paths.
     Stale when any of them has changed.

   A report that was never read in full has no finding files yet. For it, take all tracked
   files in their place (`git ls-tree -r --name-only origin/<base>`): stale when a third of
   them or more have changed.
3. **It is old.** Its run completed more than 30 days ago.

Why these: a new report is worth a launch when it would say something the old one cannot.
A few commits elsewhere in the code do not make a report wrong, and every finding is checked
against today's code anyway (SKILL.md, step 5, attempt 5), so an old report still works. A
condition counts only when its command shows it; in doubt the report is "behind, still
good". An audited commit that this clone does not have, as after a rewritten history, counts
as changed ground.

The message of step 2 and the report give the state of every needed audit and, for a stale
one, the condition in plain words: "two fixes for its findings were merged after its
report", "7 of the 18 files its findings point to have changed", "the lockfile changed",
"its report is 50 days old".

## The launch list

The starts and restarts of step 1 are the candidates. Which of them this run starts is a
judgment, made anew in every run: which new reports would help this repository most now.
There is no fixed order. An audit started again after a merged fix and an audit that never
ran are weighed together, on the same grounds:

- **What the repository is.** What it holds and what its users depend on. An audit whose
  subject carries the traffic, the money, the sign-in or the stored data here outweighs one
  about a corner of the tree. The first two levels of the scale, A and B, say what users
  feel first.
- **What has changed.** `git diff --stat <audited commit>..origin/<base>` and the log since
  the last run show where the work has been going. An audit whose subject lies in the
  changed part says more than one whose subject has stood still.
- **What has gone wrong before.** Memory and the earlier reports: which audits brought
  findings that were proven and fixed, and which were mostly refuted or noise here; a
  `fixed` record that no report has seen yet, since only a new report shows whether the fix
  worked; Critical and High findings that are still open; a subject where proven findings
  gather and that no audit has examined directly.
- **What the owner said.** Findings and topics they declined, audits they added or took
  off, guidance in `GUARD.md`. An audit that would mostly repeat what they refused is worth
  little; one they asked for comes first.
- **What a new report would add.** An audit that never ran opens a blind spot; a restart
  tells of ground that has moved. Two audits whose subjects overlap are worth less together
  than apart.

Give every chosen launch one reason that belongs to this repository, in one short line, so
that its row in the confirmation does not wrap (messages.md, "The confirmation", point 3):
"two fixes for its findings were merged, nothing has confirmed them yet", "never run; 25
controllers sit behind sign-in". A reason that would fit any repository is not one. The
confirmation shows these reasons, and memory keeps none of them: the next run judges again.

**Five launches per run** unless the user names another number in the confirmation. Five is
the number of reports a run reads in full, so nothing is started that this run cannot use,
and the most a plain yes can spend is five launches whose cost the user has just seen. The
confirmation counts the needed audits beyond the limit and states what they cost together;
"all" or a number takes them. The limit is stated again in every run: a number raised once
is not remembered.

Five launches would hold every place of "Which report next", and a report taken as it is
could then stay unread run after run. So when an earlier run already met a latest report
and left it unread — memory has it as the audit's `latest` and not in its `reports` — one
place is kept for the first such report in that section's order, and at most four launches
may need a place; a restart read outside the limit needs none. The line under the launch
table names that report. A number of launches or reports that the user names overrides this.

A stale report whose restart did not make the list is still read in this run, and the
message and the report call it stale: its findings are checked against today's code like any
other, and its audit comes up again in the next plan.

## Starting an audit

`run_audit` is the only tool that changes anything, and the only one that can cost the user
credits.

1. **Only confirmed launches.** The user said yes in step 2 to a list that showed every
   launch with its cost. Never in `dry` or `auto`, never "to be safe", never one more than
   confirmed. "All of them" counts only as an answer to a message that showed every cost.
2. **The cost, as Enji Guard states it.** The `billing` of `list_audits`, called in this run,
   for each audit on the list:

   | `billing.mode` | The cost shown |
   | --- | --- |
   | `credits` | `credit_cost` credits on this account — the number as returned |
   | `demo` | no credits for this launch: it is the first run of this audit, which Enji Guard lists as a demo run |
   | `included` | no per-run price on this account |
   | `unavailable` | it cannot be started now; `reason` says why — not on the launch list |

   Add nothing of your own: no estimate, no price from memory or from the documentation.
   The cost is informational: Enji Guard checks billing again when the audit starts.
3. **One call per confirmed audit**, with the `action_key` from the current `list_audits` and a
   fresh `idempotency_key`: a new UUID (`uuidgen`, or your runtime's generator), written in
   your reply before the call so that it survives a failed call.
4. **An unclear outcome is retried with the same key.** After a timeout or
   `AUDIT_OUTCOME_UNKNOWN`, `AUDIT_LAUNCH_IN_PROGRESS`, `RATE_LIMITED` or `UNAVAILABLE`, repeat
   the call with the same project, repository, audit and key. A new key can start and bill a
   second audit, so never change the key to get past an error.
5. **`AUDIT_REPO_UNCHANGED`** — the same audit does not start again while the head of its
   branch is the commit it last checked successfully. There is nothing to run: read the
   previous report. Enji Guard audits the branch selected for the audit or, if none is
   selected, the default branch, which is why an audit is started again only after the fix is
   merged there.
6. **A launch that Enji Guard refuses is not replaced.** Not enough credits, an audit closed
   to this account, any other refusal: that launch is not made, the others go on, and the
   report says which and why. Another audit is not started in its place: its cost was not
   confirmed.

Only in the Enji Guard app, not over MCP: creating projects, connecting repositories, starting
Web Pentest, schedules and recurring audits, Code Review, buying credits.

## Waiting for audits

The run does not wait for all its audits before it works. Once the last launch is made it
takes whatever can be worked on now, and the audits finish meanwhile (SKILL.md, step 3). In
our trials an audit took from twelve minutes to half an hour, a restart can take longer, and
audits started together ran side by side.

- **Check between pieces of work** — a finding verified, a fix committed, a round finished:
  one `list_audit_runs` with a `limit` that covers the runs still going, or one `get_audit`
  for each of them, not more often than every three minutes. With nothing to work on, wait
  about three minutes between checks with whatever your agent offers: a shell `sleep 180`, a
  background command, or a watch that ends on a condition. Where one way is refused, use
  another; when a wait ends sooner, repeat it. Do not check more often instead.
- **Arrived** is `status: completed` and a report that can be read: fetch its first 3,000
  bytes with `get_audit_report`, which is the survey as well, and its second part when the
  score or the commit has not appeared ("The survey"). While that answers
  `report_status: pending`, the report is still being stored: keep checking.
- **`failed`** is final. The audit is not started a second time in this run: say so in the
  report. The same goes for a run that is merely slow.
- **The limit is 20 minutes for every run waited for**: the audits this run started and the
  runs step 1 found on their way. Five launches make 100 minutes. It is counted from the
  last launch, or from the start of step 3 when nothing was started, and the user can name
  another time in the confirmation. The limit bounds the waiting, not the work: a report in
  hand is finished after it.
- **No verification left** ends the wait as the time running out does: a report that
  arrives after that could only be surveyed, and the next run takes it as it is.
- **When the time is up**, check once more. A report that has arrived is taken like any
  other. For every run still going, write its `task_id` into `pending` of its audit record
  and say in the report which audits are still running and since when. They are not waited
  for and not started again: the next run finds their reports in the history, and a
  `pending` run is neither started again nor counted as missing.
- **Nothing to work on when the time is up** — no report readable and nothing in memory:
  the run ends with its report and its memory.

The report gives for each run when it was started, when its report arrived and when its
round began. Enji Guard keeps the first two (`get_audit` gives `created_at` and
`completed_at`), so read them again when the report is written; note only when each round
began.

## Which report next

A round of step 3 works on one report. Each time the run is free it takes one from those
readable at that moment, and never holds back for a report that has not arrived. Scores of
different audits do not compare, so the score alone does not set the order.

1. First, outside the limit of five, the new report of an audit that has `fixed` records:
   step 4 needs it.
2. Second, the reports of this run's launches: they were chosen as the most useful, and
   the user confirmed them.
3. Third, the reports taken as they are that memory has not read in full.

Within a group: reports whose survey is `high` and reports of audits that look for what
users feel, levels A and B — exposed or lost data, access, secrets, vulnerabilities, failing
calls to other services — judged by the subject you worked out for the audit, never by a
list of names; then red scores, yellow, green, unscored, the lowest score first.

Five reports in full per run unless the user asks for more: each report read in full leaves
less room to check code. Of the five, one place is held for each launch of this run whose
report has not been read yet and will not be read outside the limit (point 1), so a report of
the third group is read in full only in a place no launch holds, such as the one "The launch
list" keeps for a report that earlier runs left unread. A launch that was refused or
failed, or that is still running when the wait ends, gives its place back. Name the unread
reports in the run report. Base diagnostics is orientation: its survey is enough and does not
count.

Before any report of this run is readable there is still work: what memory already holds
(SKILL.md, step 3). That is the first round.

### A round's share of the verifications

A run verifies fifteen findings unless the user asks for more (SKILL.md, step 5), and the
order of step 5 holds only inside a round. Without a share, the first long report spends
them all, and the other reports the user confirmed are never opened. So before a round
verifies anything, set its share: the verifications left, divided by the reports still to
come — this one, the others that are readable and unread, and those of runs still going —
rounded up. The first round, on what memory holds, counts as one report in this division.

- Inside the share the order is that of step 5. One finding taken through step 5 is one
  verification: a new one, a record verified again, duplicates from several reports merged
  into one, or findings of one report that share one cause and one fix, verified together
  with one proof. What step 4 drops costs none.
- The round's Critical and High findings, by their own label (SKILL.md, "The scale"), go on
  after the share is spent, as long as one verification stays for each report still to come
  after this one: a High here is not left for a later report's lesser findings, and every
  report the run waits for still gets its round. Those left unverified here wait for the end
  of the last round, as below. A label taken from a recommendation or a checklist item does
  not do this: such a finding is verified inside the share or at the end.
- What the round did not reach gets `unchecked` records. When the round of the last report is
  over, the verifications still left go to those records, by level and then by severity,
  across all the reports.
- A report whose round never began, because no verification was left, is surveyed and not
  read in full. It stays fresh for the next run, which takes it as it is and reads it first
  among such reports. Name it in the run report with what its survey showed.

## Reading a report

For a full read, call `get_audit_report` from the start (without `cursor`) with the run's
`task_id` and a `limit` of 32,000, and continue with `next_cursor` and the same `limit` until
`has_more` is false. Reading is free, and changing `limit` on a cursor from the 3,000-byte
survey breaks the unchanged-inputs rule of cursors. A full read may stop earlier once every
finding the summary counts, the improvement checklist and the scope and limitations are
behind, and the next part opens with criteria ratings or the score calculation, which only
rate findings already read. Without such a count in the summary, read to the end.

A report is Markdown, in English or, when that is the language set in Enji Guard, in Russian:
headings and labels are then translated, so match them by position and meaning and record
severity in memory in English. Layouts differ from audit to audit and between runs of one
audit, and new ones appear, so read for meaning and never for exact headings or columns.

**The head.** Most reports open with `Executive Summary`, `Audit Target` and `What Was
Checked`, and `Findings` starts with the audit question and its answer.

- The score is a number out of 100 stated in prose, in the summary or in the answer, in no
  fixed form: `a score of **26/100**`, `Final score: **26 / 100** (needs attention)`,
  `The score is 26`, or the older line `**Score: 26 / 100** · <label>`.
- `Audit Target` is a list or a two-column table. It names the branch as `Audited branch` or
  as `Default branch`, and the commit as `Audited commit` with the full hash.
- The summary usually says how many findings there are and how severe. The reading is
  ordered by that. A label attached to the score, such as `(severity: high)`, `warn` or
  `needs attention`, rates the score and not a finding: it puts no report in the second group.

**The findings.** A finding is one entry that names a specific problem and where it is:

- a row of the findings table, whatever its heading (`Top findings`, `Main findings`,
  `Risks Found`, or none) and columns
  (`| Priority | Finding | Impact | Path |`,
  `| Finding | Impact | Confidence | Evidence | Next action |`);
- an item of a findings list. Where items carry marks, those marked as a conflict, a gap or a
  risk count, and those that report agreement do not; or
- a heading such as `` ### `F-001` — <title> `` with `**Severity:** High` below it and blocks
  such as **What was found**, **Affected** and **Evidence**.

For each one:

- Severity is the highest label that any part of the report gives the finding: its own cell
  or line, whatever the column is called (`Priority`, `Severity`, `Impact`), the improvement
  checklist item, the scanner row or the line of the summary that speaks of the same thing.
  A checklist item rated Critical or High that cannot be tied to one finding rates every
  finding it may speak of. A scale in other words, such as P1–P3 or Must and Should, maps
  from the top: its top rank is High. Only a finding that no part of the report rates is
  `null`, which counts as below Low. When the highest label is not the finding's own — its
  line says Medium and its recommendation is rated High — keep both and show both wherever
  the finding appears, as "Medium; High by the priority of its recommendation". The higher
  label decides what is never dropped quietly; the drop of level E in step 4 and the gates of
  step 6 go by its own label (SKILL.md, "The scale"), and the user sees where each came from.
- The ID is the report's own, from a heading or from inside a cell; without one use
  `row-<n>`, numbering the report's findings from one in the order they appear, across its
  tables and lists.
- `files` are the paths in the entry and in the lines of `Evidence` about the same thing.
- A table that repeats findings — one per scanner or tool, or the improvement checklist at
  the end — adds evidence, next steps and, as above, severity, but no findings. A checklist
  item that matches no finding is one itself, with the priority the checklist gives it and
  the ID `item-<n>`, its position in the checklist; `item-` is for checklist items only. Rows
  of a criteria table, a scorecard or a table of questions and answers are ratings, not
  findings.

**A report with no list of findings** has only ratings and an improvement checklist. Each
checklist item that names a concrete gap is then a finding, and an item rated Critical or
High always is: its severity is the priority the item carries, or `null` when it carries
none; its ID is `item-<n>`; its `files` come from the item and the evidence. A report with
neither has no findings: give the user its score and its answer, and go on.

**No Critical or High may be lost to the layout.** After reading a report, compare the
Critical and High findings that its summary and its checklist count or name with the labels
you ended up with. If some are unaccounted for and you cannot tell which findings they are,
every unrated finding of that report is rated High from here on, in every step and in memory,
with "rated by the report's count, which does not say which finding" in `note`. If none is
unrated, say in the header of the run report that the audit report's count and its findings
disagree. The opposite happens too: labels taken from recommendations and checklists give
more Critical and High findings than the report counts. Change no label, and say it in the
header in numbers: "5 findings are High, 2 of them only by the priority of their
recommendation; the report counts 3".

In every layout:

- The severity levels are Critical, High, Medium, Low and Info; a report prints the last one
  as "Information".
- Score zones: 70–100 is green, 40–69 is yellow, 0–39 is red. If the survey finds no score,
  treat the report as unscored.
- Base diagnostics (recon) has no score and no findings to fix. It maps the repository:
  orientation, not a result.
- Everything outside the findings — criteria ratings, score calculation, comparison with the
  previous audit — explains them. Where a low criterion rating that you read lowers a score,
  mention it to the user after the header of the run report; do not fix it as a finding.
- Read the scope and limitations. What the audit could not see was not checked.
- Evidence can contain sensitive values. Do not copy them anywhere.
- `report_url` of the run opens the same report in the Enji Guard app. Give it to the user
  instead of pasting long excerpts.

## Advisories newer than the report

A report about dependencies goes stale without any change to the code: advisories keep being
published for the versions it checked. So in every run in which the latest report about
dependencies has been read in full, now or earlier, check every lockfile in the repository
(root and subdirectories, for a monorepo): run the package manager's own lockfile audit that
installs nothing, such as `npm audit --package-lock-only`. Run it on the base branch: in the
worktree, or in `dry` on a temporary copy outside the repository that preserves relative paths
and includes workspace member manifests (such as `packages/*/package.json`), extracted with
`git show`. With no such tool at hand, say in the header that the check was not made, and go
on.

From its output take only an advisory that is rated High or Critical, names a direct runtime
dependency — a package in that manifest that is not only for development — as the vulnerable
package itself, and is not in the report. An advisory published after the day the report's
run completed is not in it; for an older one, search the report's whole text for its ID (GHSA,
CVE) or for its package with the same vulnerable range, since a report can group advisories
under the package that brings them in. Each is a candidate for steps 4–6 like a finding:
the same proof, the same gates and, when its harm is refuted, the same hygiene outcome. Its
severity is the advisory's own rating. It has no audited commit: in step 4 check guidance
added since publication with `git log --since=<published date> origin/<base> -- <guidance file>`,
and in step 5 attempt 5 does not apply because the check just ran on `origin/<base>`. It is not
an Enji Guard finding, and it is marked the same way everywhere:

- in memory its key is `advisory:<package>-<what breaks>` (when several manifests carry the
  same package, include the manifest directory in `<what breaks>`), its `seen` is `[]`, its
  `files` include the manifest and lockfile paths, and its `note` starts with the advisory's ID
  and the vulnerable range;
- in the run report the header has a line "Newer than the reports" that lists these
  candidates, and wherever one appears — the batch, hygiene, the decision list — it carries
  the advisory's ID and date and the words "found by the lockfile check, not by Enji Guard";
- a pull request that fixes it says the same in its table, with a link to the advisory in
  place of a report link.

Everything else the check prints is three counts in that header line — how many the report
already has, how many memory has a record for, and how many are new to both. When the report
was read in an earlier run and no candidate above made you fetch it again, do not fetch it for
these counts: give how many memory has a record for and how many it has not. Count advisories
by their ID (GHSA or CVE), each once however many packages carry it. They do not
make the report stale by themselves: the next run decides by "How fresh a report is".

## GUARD.md

`GUARD.md` in the repository root is plain-language guidance from the repository's owners that
every audit reads before it starts: what is intentional, what to skip, what context is missing.
A file named exactly `ENJI_GUARD.md` anywhere in the tracked tree serves when root files are
not allowed; a root `GUARD.md` wins over it.

For this skill it is two things:

- **Input.** Guidance that was already there when the audit ran did not stop the finding, so
  it is evidence for refutation attempt 4, not a reason to drop the finding unread. Guidance
  added after the audited commit is the owners' newer word (SKILL.md, step 4).
- **Output.** When the user declines a finding as intended or accepts a risk, or a finding was
  refuted because the audit lacked context — the job is done in another layer, a directory
  holds generated code — offer one or two sentences for the guidance file, so that later
  audits have the context. Write to the file that is already there;
  with none, create `GUARD.md` in the root. Only with the user's yes to the exact words, never
  in `auto`: the words are shown in the decision entry or in the report, and the yes comes
  in the conversation after the report or in the confirmation of a later run. The sentence
  then travels in the next batch's pull request; with no batch, in the pull request that
  carries memory; with private memory and no batch, give it to the user to commit, and
  remind them that in a public repository it is public.

Write only what the code bears out. Audits check the guidance against the repository and
reject what is stale, and guidance cannot set a score or hide a security risk that is actually
reachable.

## Errors

A failed tool call returns a code and a sentence with the next step. Follow that sentence. What
this skill does on the codes it meets most:

| Code | Meaning | What to do |
| --- | --- | --- |
| `AUTHORIZATION_REQUIRED` | the sign-in has expired | stop; the user signs in again in their agent |
| `INSUFFICIENT_SCOPE` | the connection lacks `projects:read`, `audits:read` or `audits:run` | stop; the user signs in again and approves all three permissions |
| `ACCESS_DENIED` | the account's access does not allow this, usually no access to the project | stop; the user checks the project in the Enji Guard app |
| `NOT_FOUND` | the audit, run or repository is no longer available | list again and choose from what is there |
| `REPOSITORY_NOT_CONNECTED` | the repository is not connected to the project any more | no launch is made; the user connects it again in the Enji Guard app, and the run goes on with the reports there are |
| `RATE_LIMITED`, `UNAVAILABLE` | too many requests, or the service could not complete the call | wait, then continue; a launch keeps its key |
| `INVALID_CURSOR` | the continuation is no longer valid | start that list or report again without a cursor |
| `CREDITS_REQUIRED`, `INSUFFICIENT_CREDITS` | not enough credits | that launch is not made: go on with the others and say so in the report; once the user has added credits it is a new launch: a new confirmation, a new key |
| `AUDIT_REQUEST_FINALIZED` | this launch is closed and its key cannot be used again | do not repeat the call; a new launch needs a new confirmation |
| `DEMO_LIMIT_AUDIT_RUN` | the demo audit allowance has been used | that launch is not made; say so in the report: another launch needs credits |
| `AUDIT_FREE_RUN_RESERVED` | a demo run of this audit is already starting or running | do not launch again; find that run in the history and wait for it with the others |
| `PRO_ONLY_SERVICE`, `PROJECT_AUDIT_HIDDEN` | this audit is not open to this account or project | that launch is not made; say so in the report |

`list_projects` and a refused connection can answer with a plain sentence where the other
tools give a code: "Authorization required" means the user signs in again; "Access denied" on
every request means MCP access is turned off for the account; "Access verification
unavailable" is temporary, so try again later.
