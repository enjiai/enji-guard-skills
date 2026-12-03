# Enji Guard for this skill

Reference for [SKILL.md](../SKILL.md): how to find the repository in Enji Guard, which tools to
call and what their answers mean, how to read a report, how fresh it is and what was
published after it, what `GUARD.md` is, and when an audit may be started.

The MCP server is `https://guard.enji.ai/mcp`, registered in the agent as `enji-guard`. The
descriptions the server sends with its tools and the product documentation at
`https://guard.enji.ai/docs/getting-started/mcp-tools/` are the source of truth on facts about
the tools: parameters, fields, limits and codes. Where they differ from this file, they win.
They do not relax the skill's limits: this skill asks for a yes to every launch.

## The tools

| Tool | What it returns | Cost |
| --- | --- | --- |
| `list_projects` | projects the signed-in account can access: `id`, `name` | free |
| `list_repositories` | repositories of one project: `id`, `name` (the provider path, `owner/repo`), `provider`, `connected` | free |
| `list_audits` | the audits that can be started on a repository: `action_key` (such as `audit.security`), `title`, `billing` | free |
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
2. With identifiers in memory, confirm them with `list_repositories` for that project, every
   page, and go on. Without them, call `list_projects`, every page, and `list_repositories`
   for every project, and collect each repository whose `name` equals the path, ignoring
   letter case.
3. One match: keep `project_id`, `repo_id` and `name` in memory. These identifiers are not
   secrets: every report link contains them. Several matches: ask the user which project.
4. No match: stop. Either the repository is not in an Enji Guard project that the signed-in
   account can see, and the user adds it in the Enji Guard app; or `origin` is a fork or a
   mirror of the audited repository, and the skill needs a clone whose `origin` is the
   repository Enji Guard audits, because every command here works against `origin`.
5. `connected: false`: go on reading, and never offer to start an audit until the user has
   reconnected the repository in the app.

The skill works on one repository, the one it runs in. Other repositories of the same project
are left alone.

## Which runs to read

One history serves all audits. Call `list_audit_runs` without `action_key` and with `limit`
10, and page on while `has_more` is true, five pages at most. Rows come newest first, so the
first finished and readable row of an `action_key` is that audit's latest report. When the
history ends, an audit with no row has never run: there is nothing more to ask about it, and
the first stop lists it as never run. Only when five pages were not enough, call
`list_audit_runs` with `action_key` and `limit` 2 for each audit that still lacks a finished
and readable run, and page on, five pages at most.

- Finished: `status` is `completed`. With `pending` or `in_progress` the run is still going;
  `failed` ended without a result.
- Readable: `report_status` is `ready`. Only this field says whether there is a report to
  read. `pending` means none is readable now. `unavailable` means there is none to read:
  either the saved report cannot be read, and `report_error` says `INVALID_REPORT` or
  `REPORT_TOO_LARGE`, or the run itself is unavailable. Skip an audit without a readable
  report and name it in the run report.
- `task_available: false` — the run no longer exists or is out of reach: it has no status and
  no dates, and with `task_error` set no report link either. When a page has
  `has_unavailable_runs: true`, coverage is partial. Say so in the run report: partial coverage
  is not "checked, nothing found".
- A newer run of the same audit is still going: use the latest finished report and say that a
  newer one is on its way.
- A report whose `task_id` is already in the audit's `reports` in memory is not read again.

The history also holds an `action_key` that `list_audits` does not return: an audit hidden or
unpublished later, or Web Pentest, which cannot be started over MCP. Read those reports too;
never offer to start them.

## Reading a report

For a full read, call `get_audit_report` from the start (without `cursor`) with the run's
`task_id` and a `limit` of 32,000, and continue with `next_cursor` and the same `limit` until
`has_more` is false. Reading is free, and changing `limit` on a cursor from the 3,000-byte
survey of step 1 breaks the unchanged-inputs rule of cursors.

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
- The summary usually says how many findings there are and how severe. Step 1 orders the
  reading by that. A label attached to the score, such as `(severity: high)`, `warn` or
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
  label decides what is never dropped quietly; the user sees where it came from.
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
unrated, say in the header of the first stop that the report's count and its findings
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
  previous audit — explains them. Where a low criterion rating lowers a score, mention it to
  the user after the header of the first stop; do not fix it as a finding.
- Read the scope and limitations. What the audit could not see was not checked.
- Evidence can contain sensitive values. Do not copy them anywhere.
- `report_url` of the run opens the same report in the Enji Guard app. Give it to the user
  instead of pasting long excerpts.

## How fresh a report is

A report describes its audited commit. For the header of the first stop, count for each
report read the commits the base branch has gained since:
`git rev-list --count <audited commit>..origin/<base>`.

- **Behind** — the count is above zero. The audit is worth running again when its report is
  also older than 30 days, or was audited before a change to the files its findings name.
  Name such audits; a launch is offered at the end of the run, in step 8, never in `dry` or
  `auto`.
- **Not behind** — the report still describes today's code, whatever its date, and the audit
  cannot be run again until the branch moves ("Starting an audit", point 5). What it took
  from outside the repository, such as vulnerability advisories, is still as old as the
  report: say both. The next section covers the advisories.
- **Never run** — list the audits of the catalog that have no run at all, by title. They are
  blind spots, not clean results.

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
run completed is not in it; for an older one, look in the report. Each is a candidate for steps 2–4 like a finding:
the same proof, the same gates and, when its harm is refuted, the same hygiene outcome. Its
severity is the advisory's own rating. It has no audited commit: in step 2 check guidance
added since publication with `git log --since=<published date> origin/<base> -- <guidance file>`,
and in step 3 attempt 5 does not apply because the check just ran on `origin/<base>`. It is not
an Enji Guard finding, and it is marked the same way everywhere:

- in memory its key is `advisory:<package>-<what breaks>` (when several manifests carry the
  same package, include the manifest directory in `<what breaks>`), its `seen` is `[]`, its
  `files` include the manifest and lockfile paths, and its `note` starts with the advisory's ID
  and the vulnerable range;
- at the first stop the header has a line "Newer than the reports" that lists these
  candidates, and wherever one appears — the batch, hygiene, the decision list — it carries
  the advisory's ID and date and the words "found by the lockfile check, not by Enji Guard";
- a pull request that fixes it says the same in its table, with a link to the advisory in
  place of a report link.

Everything else the check prints is three counts in that header line — how many the report
already has, how many memory has a record for, and how many are new to both — with the
advice to run the dependency audit again when it can be run.

## GUARD.md

`GUARD.md` in the repository root is plain-language guidance from the repository's owners that
every audit reads before it starts: what is intentional, what to skip, what context is missing.
A file named exactly `ENJI_GUARD.md` anywhere in the tracked tree serves when root files are
not allowed; a root `GUARD.md` wins over it.

For this skill it is two things:

- **Input.** Guidance that was already there when the audit ran did not stop the finding, so
  it is evidence for refutation attempt 4, not a reason to drop the finding unread. Guidance
  added after the audited commit is the owners' newer word (SKILL.md, step 2).
- **Output.** When the user declines a finding as intended or accepts a risk, or a finding was
  refuted because the audit lacked context — the job is done in another layer, a directory
  holds generated code — offer one or two sentences for the guidance file, so that later
  audits have the context. Write to the file that is already there;
  with none, create `GUARD.md` in the root. Only with the user's yes to the exact words, never
  in `auto`. The sentence travels in the batch's pull request; with no batch, in the pull
  request that carries memory; with private memory and no batch, give it to the user to
  commit, and remind them that in a public repository it is public.

Write only what the code bears out. Audits check the guidance against the repository and
reject what is stale, and guidance cannot set a score or hide a security risk that is actually
reachable.

## Starting an audit

`run_audit` is the only tool that changes anything, and the only one that can cost the user
credits or take their free first run of an audit.

1. **Only with a yes to this launch.** The user agrees in this conversation, after seeing the
   price. Never in `dry` or `auto`, never "to be safe". "All of them" counts only as an answer
   to a list that showed every price.
2. **Show the price first.** Call `list_audits` right before asking and show, for each audit
   you propose, its title and `billing`:

   | `billing.mode` | Tell the user |
   | --- | --- |
   | `credits` | it costs `credit_cost` credits on this account — show the number |
   | `demo` | the first free run of this audit is available, and this launch would take it |
   | `included` | there is no per-run price on this account |
   | `unavailable` | it cannot be started now; `reason` says why — do not offer it |

   The price is informational: Enji Guard checks billing again when the audit starts.
3. **One call per approved audit**, with the `action_key` from the current `list_audits` and a
   fresh `idempotency_key`: a new UUID (`uuidgen`, or your runtime's generator), written in
   your reply before the call so that it survives a failed call.
4. **An unclear outcome is retried with the same key.** After a timeout or
   `AUDIT_OUTCOME_UNKNOWN`, `AUDIT_LAUNCH_IN_PROGRESS`, `RATE_LIMITED` or `UNAVAILABLE`, repeat
   the call with the same project, repository, audit and key. A new key can start and bill a
   second audit, so never change the key to get past an error.
5. **`AUDIT_REPO_UNCHANGED`** — the same audit does not start again while the head of its
   branch is the commit it last checked successfully. There is nothing to run: read the
   previous report. Enji Guard audits the branch selected for the audit or, if none is
   selected, the default branch, which is why a re-run is offered only after the fix is merged
   there.
6. **Do not wait and do not poll in a loop.** A later run reads the report, or the user asks
   whether it is done and you check once with `get_audit`.

A re-run is worth offering in two cases: a fix for a finding of that audit was merged after the
report's commit, or the report is behind the branch and stale ("How fresh a report is").

Only in the Enji Guard app, not over MCP: creating projects, connecting repositories, starting
Web Pentest, schedules and recurring audits, Code Review, buying credits.

## Errors

A failed tool call returns a code and a sentence with the next step. Follow that sentence. What
this skill does on the codes it meets most:

| Code | Meaning | What to do |
| --- | --- | --- |
| `AUTHORIZATION_REQUIRED` | the sign-in has expired | stop; the user signs in again in their agent |
| `INSUFFICIENT_SCOPE` | the connection lacks `projects:read`, `audits:read` or `audits:run` | stop; the user signs in again and approves all three permissions |
| `ACCESS_DENIED` | the account's access does not allow this, usually no access to the project | stop; the user checks the project in the Enji Guard app |
| `NOT_FOUND` | the audit, run or repository is no longer available | list again and choose from what is there |
| `RATE_LIMITED`, `UNAVAILABLE` | too many requests, or the service could not complete the call | wait, then continue; a launch keeps its key |
| `INVALID_CURSOR` | the continuation is no longer valid | start that list or report again without a cursor |
| `CREDITS_REQUIRED`, `INSUFFICIENT_CREDITS` | not enough credits | tell the user and stop; once they have added credits it is a new launch: price, yes, new key |
| `AUDIT_REQUEST_FINALIZED` | this launch is closed and its key cannot be used again | do not repeat the call; a new launch needs a new yes |
| `DEMO_LIMIT_AUDIT_RUN` | the free audit allowance has been used | tell the user; another launch needs credits |
| `AUDIT_FREE_RUN_RESERVED` | the free first run of this audit is already starting or running | do not launch again; its report comes with a later run |
| `PRO_ONLY_SERVICE`, `PROJECT_AUDIT_HIDDEN` | this audit is not open to this account or project | choose another audit or tell the user |

`list_projects` and a refused connection can answer with a plain sentence where the other
tools give a code: "Authorization required" means the user signs in again; "Access denied" on
every request means MCP access is turned off for the account; "Access verification
unavailable" is temporary, so try again later.
