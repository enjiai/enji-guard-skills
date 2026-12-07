# Memory between runs

Reference for [SKILL.md](../SKILL.md). A run can start in a fresh session, on another machine
or under another agent, and remembers nothing of the previous one. Memory is what keeps it from
triaging the same finding twice, proposing again what the user declined, or forgetting what it
shipped. Reports themselves are not stored: Enji Guard keeps them.

## Where memory lives

One file, `.enji-guard/fix-memory.json`, at the repository root, in one of two placements.

- **Shared** — the file is tracked. Every change to it travels in the run's pull request and
  is reviewed with the code, so the memory on the base branch always matches the code on the
  base branch: a fix and the record of it land together and are reverted together. It works on
  any git host and under any agent, needs no extra permissions, and its history is `git log`.
  The cost: a run's verdicts reach the base branch only when its pull request is merged. If
  the pull request is closed instead, step 0 recovers them from its branch.
- **Private** — the file is untracked and hidden by a `.enji-guard/.gitignore` that contains
  the single line `*`; that line hides the `.gitignore` itself as well. The file exists only in
  this clone. Choose it for a public repository, because the file names weaknesses that are not
  fixed yet, or when the user does not want triage notes in the repository. Read and write it
  in the main working tree, the first entry of `git worktree list`, even when the work happens
  in another worktree.

To find memory, check git first: shared memory exists when
`git cat-file -e origin/<base>:.enji-guard/fix-memory.json` succeeds, and is always read with
`git show` from there (never from the working tree on disk, where `git pull` also places the
tracked file). For a team that does not merge into the base first, the branch most merged pull
requests go to can hold a newer copy (repository.md, "Where the pull request goes"): use the
copy with the later `run`. Private memory exists only when no branch holds the tracked file and
the main working tree has `.enji-guard/.gitignore` alongside `.enji-guard/fix-memory.json`. If
both exist — a tracked file on `origin/<base>` and a local `.enji-guard/.gitignore` — tell the
user before writing, and let them say which placement to keep. The confirmation is where that
happens: it states, as a setting a yes accepts, that both exist and that the tracked file is
used, and the answer can name the private one instead (messages.md, "Settings a yes accepts").
The skill does not take the tracked file out of the repository: that is a pull request of the
user's, and until it is merged the private placement cannot be kept. `auto` stops; `dry` reads
the tracked file and says that both exist. Neither, once the base branch is certain,
means a first run: the default mode puts "The first-run choice" below into its confirmation.

When memory is written:

- never before the confirmation is answered: steps 0 and 1 only read;
- shared — as the last commit of the fix branch (SKILL.md, step 8, and flushed again when the
  rounds of step 3 end if later rounds changed memory; pull-request.md, "A pull request that
  gains commits"), of the first branch when a run has several (pull-request.md, "One topic
  per pull request"), or in a pull request of its own cut from fresh `origin/<target>` when
  unpushed shared-memory changes remain and no pull request carrying the file is still open
  (step 10);
- private — in place: right after the confirmation is answered (step 3), again after every
  round and when the wait for audits ends, and in step 10, so that the run's work is not
  lost if the session ends early;
- `dry` reads memory, never writes it and does not ask where to keep it.

### The first-run choice

On a first run the confirmation states where the notes will be kept, as a setting a yes
accepts: the placement you recommend, in one clause why, and the other one by name
(messages.md, "Settings a yes accepts"). It is not a separate question. The two placements,
in the words to use when the user asks what they mean:

> Where I keep my triage notes, so that the next run does not repeat this work:
>
> 1. **In the repository.** `.enji-guard/fix-memory.json` is committed and changes only
>    through my pull requests. Your team and scheduled runs see the same notes. The file
>    names weaknesses that are not fixed yet, and a run that fixes nothing needs a small pull
>    request with this one file.
> 2. **Only in this clone.** The same file, hidden from git. Nothing about unfixed findings
>    leaves this machine, and my pull requests describe only what they fix. Other clones and
>    scheduled runs do not see it.

Recommend 2 for a public repository, because of the unfixed weaknesses, and for a user who
works alone. Recommend 1 for a private repository that several people or a scheduled run will
use. Several people means two or more authors of `origin/<base>` in the last 90 days, bots left
out (`git shortlog -sne --since=90.days origin/<base>`). Take the visibility from the host
(`gh repo view --json visibility`); unknown: 2.

### Shared memory in a public repository

Placement 1 is the user's to choose in a public repository too, but never without the risk in
front of them. Whenever memory is shared, or the answer to a first run may make it so, ask the
host for the visibility in every run, not only the first. Public: the confirmation states the
risk in the message itself, not folded under "details" (messages.md, "Settings a yes
accepts"):

> This repository is public. `.enji-guard/fix-memory.json` lists weaknesses that are not fixed
> yet, with files and lines: anyone can read them, and git history keeps them after the file
> is removed.

On a first run the sentence comes with the recommendation of placement 2, so a plain yes keeps
memory in the clone; placement 1 takes the answer's own words, as any other placement does. In
a later run the sentence also names the way out: the user's own pull request takes the file
out of the repository, and the next run keeps memory in the clone ("Where memory lives"). A yes
goes on with shared memory. `auto` cannot show the sentence: it puts it first in its report and
goes on, since the attended runs before it showed it. A repository whose visibility the host
does not give is treated as public here.

## Format

JSON with one record per line, so that a changed record is a one-line diff and two agents do
not reformat each other's work:

- UTF-8, one newline at the end; characters are written as they are, and only `"`, `\` and
  control characters are escaped;
- the lines are, in order: `{"version":1,"run":"<run ID>",` — the `"repository":{…},` record
  — `"audits":[` — one audit record per line — `],` — `"findings":[` — one finding record per
  line — `]}`;
- records of a list are separated by a comma at the end of the line; an empty list is its two
  bracket lines with nothing between them;
- `audits` are sorted by `action_key` and `findings` by `key`, in plain byte order;
- the keys of a record follow the order of the tables below, with no spaces after `:` or `,`
  outside strings;
- a value that is absent is `null` or `[]`; keys are never left out.

With shared memory, a formatter or linter that the repository's checks run over JSON files
can rewrite or reject this layout. When one covers the file and its ignore list does not name
it yet, the next memory commit adds it there, and the pull request says so: that entry is the
only other change a memory commit makes.

```json
{"version":1,"run":"2026-12-01T0905Z-4f2a9c1e",
"repository":{"project_id":"7d2b6c1e-3a54-4f0b-9c8e-5a1d2e3f4b6c","repo_id":"repo_c41f9a2e-6b7d-4e15-8a30-9d2c7b5e1f04","name":"fenwold-market/checkout-service","base":"main","target":null,"merge":null},
"audits":[
{"action_key":"audit.tests","latest":"0e9d7c3a-52b1-4c6f-a8e4-1b3f5d7a9c20","date":"2026-11-24","commit":"b7e3d0a94c1f58267a9e0d3b5c8f1a2e4d6b7c90","score":26,"survey":"high","reports":["0e9d7c3a-52b1-4c6f-a8e4-1b3f5d7a9c20"],"applies":true,"why":"a practice every codebase needs; tests live in src/**/*.test.ts","pending":null}
],
"findings":[
{"key":"tests:payment-retry-double-charge","title":"A retried payment can charge the same order twice","level":"A","severity":"Critical","status":"ready","files":["src/orders/pay.ts","src/payments/retry.ts"],"seen":[{"task":"0e9d7c3a-52b1-4c6f-a8e4-1b3f5d7a9c20","id":"F-001","date":"2026-11-24"}],"reviewed":"4f2a9c1e8b7d6a5c3e2f1a0b9c8d7e6f5a4b3c2d","proof":"Traced: POST /orders/:id/pay calls retryCharge (src/payments/retry.ts:41), which sends a second charge without the token of the first attempt (retry.ts:58). Refutation: 1 observed in code; 2 no caller removes duplicates (src/orders/pay.ts:22-40); 3 the pinned payment client adds no token by default (its README for the locked version); 4 nothing in GUARD.md or docs/decisions; 5 unchanged since the audit","note":"Size S: reuse the first attempt's token in the retry; one file and a test","fix":null}
]}
```

`version` is 1; a file with a higher version was written by a newer skill, so stop and say
so. `run` is the ID of the run that last wrote the file; run IDs sort by time. A key that an
older file lacks reads as `null`, and the next write adds it. A `fix` that holds a branch
name where this version would write a URL or a merge commit is read as before: the lock
finds the pull request by its branch.

Do not type the file by hand: with twenty records that goes wrong. Keep the records as data
during the run and format them with a script that enforces the key order of the tables below,
fills omitted fields with `null` or `[]`, sorts `files`, and checks the invariants under
"Statuses" and the form of `repository.merge`. Any language on the machine will do. In
Python, reading the whole memory as ordinary JSON from standard input:

```python
import json, sys

REPO = ("project_id", "repo_id", "name", "base", "target", "merge")
AUDIT = ("action_key", "latest", "date", "commit", "score", "survey", "reports", "applies", "why", "pending")
FINDING = ("key", "title", "level", "severity", "status", "files", "seen", "reviewed", "proof", "note", "fix")
STATUSES = {"unchecked", "ready", "fixed", "resolved", "needs-human", "parked", "noise", "refuted", "declined"}

m = json.load(sys.stdin)
if m.get("version") != 1:
    raise SystemExit(f"unsupported memory version: {m.get('version')}")
pick = lambda r, ks: {k: r.get(k) for k in ks}
line = lambda r: json.dumps(r, ensure_ascii=False, separators=(",", ":"))
repo = pick(m["repository"], REPO)
if repo["merge"] is not None and not str(repo["merge"]).startswith("user: "):
    raise SystemExit("repository.merge is null or the user's own words, starting with 'user: '")
audits = []
for a in sorted(m.get("audits") or [], key=lambda r: r["action_key"].encode()):
    ar = pick(a, AUDIT)
    ar["reports"] = ar["reports"] or []
    audits.append(ar)
findings = []
for f in sorted(m.get("findings") or [], key=lambda r: r["key"].encode()):
    r = pick(f, FINDING)
    r["files"] = sorted(set(r["files"] or []))
    r["seen"] = r["seen"] or []
    if r["status"] not in STATUSES:
        raise SystemExit(f"{r['key']}: invalid status {r['status']!r}")
    if r["status"] in ("ready", "needs-human", "parked") and not r["proof"]:
        raise SystemExit(f"{r['key']}: {r['status']} requires proof")
    if r["status"] == "declined" and not r["note"]:
        raise SystemExit(f"{r['key']}: declined requires note")
    findings.append(r)
rows = lambda rs: [",\n".join(line(r) for r in rs)] if rs else []
out = [f'{{"version":1,"run":{line(m["run"])},', f'"repository":{line(repo)},',
       '"audits":[', *rows(audits), '],', '"findings":[', *rows(findings), ']}']
sys.stdout.write("\n".join(out) + "\n")
```

Without Python, apply the same key order, defaults and invariant checks with `jq` or `node`.

The `repository` record:

| Field | Meaning |
| --- | --- |
| `project_id`, `repo_id` | the Enji Guard identifiers of this repository |
| `name` | its provider path, as `list_repositories` returns it |
| `base` | the base branch |
| `target` | the branch pull requests go to, as a confirmation settled it, which can be the base itself (repository.md, "Where the pull request goes"); `null` while no confirmation has settled it, and the base is then used |
| `merge` | the user's standing word that the skill may merge its own pull requests (pull-request.md, "Merging on the user's word"). `null` is off. Otherwise one line that starts with `user:` and holds their words and the date, as in `user: always merge when the checks are green, 2026-12-01`. It is written only when the user asks for merging to stay on, and goes back to `null` when they withdraw it; a word for one run is never written here, and the skill never sets the field on its own judgment. A file without the key reads as off |

An audit record, one for every audit of the catalog and every audit met in the run history,
read or not. An audit that never ran has `null` in `latest`, `date`, `commit`, `score` and
`survey`:

| Field | Meaning |
| --- | --- |
| `action_key` | as Enji Guard returns it, such as `audit.tests` |
| `latest` | `task_id` of the newest finished report met, surveyed or read |
| `date`, `commit`, `score` | of that report: the UTC date its run completed, the audited commit, the score as an integer or `null` when it has none |
| `survey` | what the survey of that report showed: `"high"`, `"none"` or `"silent"`, as enji-guard.md, "The survey", defines them. A label on the score is not a label on a finding. Step 3 orders the reading by it without surveying the same report again. A full read sets it to what the report holds, by the same section |
| `reports` | `task_id`s of the reports read in full, newest first, two at most |
| `applies` | whether this repository needs the audit (enji-guard.md, "Which audits this repository needs"): `true`, `false`, or `null` when it could not be placed |
| `why` | one line: what the audit examines, in your phrase, and the fact about the repository that decided `applies`. When the user decided — said the repository does not need the audit, or added it by name — the line starts with `user:` and holds their words and the date; such a verdict is the user's and is not judged again. A launch merely taken off one run's list changes nothing here |
| `pending` | `task_id` of a run of this audit that was still going when the wait of step 3 ended; `null` otherwise, and `null` again once that run has finished or failed |

A finding record:

| Field | Meaning |
| --- | --- |
| `key` | see "Finding keys"; never changes once created |
| `title` | what is wrong, in one plain sentence |
| `level` | A–E on the skill's scale; `null` until ranked |
| `severity` | Enji Guard's label in the newest report where the finding was seen: the highest label any part of that report gives it, and the highest when audits disagree; `null` when no report rates it. When the highest label is not the finding's own, `note` starts with both, as in "Medium; High by the priority of its recommendation". For a candidate from the advisory check, the advisory's own rating |
| `status` | see "Statuses" |
| `files` | paths from the report's evidence, from verification and from the fix itself, new files included, sorted; they decide whether a verdict still holds |
| `seen` | where Enji Guard reported it, the newest report per audit: `task`, `id` (the finding's ID in that report, or `row-<n>`, or `item-<n>`; several IDs separated by commas when that report raised the same finding more than once), `date` (the day that run completed). A sighting that step 4 dropped without a record is added once another report, read earlier or later in this run or in a later one, gives the finding a record. `[]` for a candidate from the skill's own advisory check, which no report has |
| `reviewed` | the reviewed commit of the run that gave the last verdict; `null` if there is none |
| `proof` | what proves it and how each of the five refutation attempts ended, on one line; `null` unless proven or hygiene |
| `note` | one sentence on the verdict: for `ready` the size and idea of the fix; for `needs-human` the plan, the options and the recommendation; for `declined` the user's words and the date; for a candidate from the advisory check it starts with the advisory's ID and the vulnerable range |
| `fix` | where the fix is. For the skill's own pull request: its URL while it is open — with shared memory its branch, because the file is committed before the pull request exists — and the merge commit once it is merged. Otherwise a branch kept local, a commit, a link to the issue or pull request that tracks it, or the word `owner` when the user took the work on themselves and named no link; `null` when there is none of these |

## Statuses

| Status | Meaning | Set in |
| --- | --- | --- |
| `unchecked` | not verified yet. With `reviewed` set: verified, not enough data. With a link in `fix`: tracked in an open issue or pull request | steps 3–5 |
| `ready` | proven and through the gates; waits for a batch. With a branch in `fix`: already made on that branch, which was not pushed | steps 0, 6 and 8 |
| `fixed` | a fix is in the pull request that `fix` names by URL or by branch, is merged, or was made after the audit; waits for a report that has seen it. With private memory the batch becomes `fixed` in step 10, once its pull request is open | steps 0, 5, 8 and 10 |
| `resolved` | a report that has seen the fix no longer has the finding | step 4 |
| `needs-human` | proven, and waits for a person: it is not small and reversible, or the user took the work on themselves; on the decision list while `fix` is `null` | step 6, decisions |
| `parked` | proven, but nobody would notice; returns when its `files` change | step 6 |
| `noise` | verified, and nobody feels it: it failed gate 3, or it is hygiene, whose `note` says what refuted the harm. A finding dropped by its text in step 4 gets no record | step 6 |
| `refuted` | the code disproves it, or the owners' recorded intent and its reason do | step 5 |
| `declined` | the user said no or accepted the risk, or agreed to take the fix out of a pull request at review | steps 0 and 4, decisions, a follow-up |

Three rules hold in every written file, so check them before saving:

- `ready`, `needs-human` and `parked` always have a `proof`: only proven findings reach the
  user or the batch;
- `declined` always keeps in `note` what said no — the user's words, the guidance, the
  revert, the closed pull request or the review comment the user agreed with — and a date,
  and a later verdict adds to them instead of
  replacing them: a person's decision must stay distinguishable from the skill's own
  judgment;
- except for `fixed`, a verdict is trusted only while the record's `files` are unchanged since
  `reviewed`. A recorded commit that this clone does not have counts as changed. Changed files
  alone start no verification: the record is verified again when a report read in a later run
  carries the finding (SKILL.md, step 4) or the user's answer calls for it. Until then a
  `needs-human` record stays on the decision list, and its entry says that its files have
  changed since it was verified.

## Finding keys

A finding's ID belongs to one report: `F-002` in the next report can be a different finding.
Identity across reports is the key, `<audit>:<mechanism>`, lowercase with hyphens. `<audit>`
is the `action_key` of the audit in whose report the skill first met it, without its `audit.` prefix
when it has one. `<mechanism>` is two to five words about what is broken, not where:
`payment-retry-double-charge`, `order-lock-order`, `stock-history-full-scan`. No line numbers,
finding IDs or file names: files move, and IDs change from report to report. A fix cut into
steps keeps the key for its first step and adds `-step-2`, `-step-3` for the records of the
others. The same goes for a record that names more than the planned fix covers, as a record
merged from two audits often does: the part the fix covers keeps the key, and the rest moves
to a `-step-2` record with its own `files`, verdict and outcome. A candidate from the skill's
own advisory check has the key `advisory:<package>-<what breaks>` (enji-guard.md, "Advisories
newer than the report").

Before creating a key, look for an existing record, otherwise the history of one finding
splits in two:

1. records of the same audit whose `files` overlap with the finding's — compare the substance;
2. records of other audits with overlapping `files` — the same substance reported by another
   audit is a duplicate;
3. the substance matches: it is the same finding, so update `seen` and `files`, keep the key;
4. nothing matches: create a new key.

A finding that covers two existing records updates `seen` and `files` of both and merges
nothing. When unsure whether a finding is the same or new, decide "the same" and say so in
the run report. A wrong merge is visible and is undone in one record; a duplicate quietly splits the
history.

## Decisions

The user answers the decision list in the confirmation of a run, or in the conversation
after a report. Apply the answer at once and record it; an answer given with the
confirmation can change this run's batch, one given after the report waits for the next run:

- **Yes to a plan** — the user's word passes gate 2. It does not pass gate 1: size, rollback
  and migration rules still apply. Gate 1 passes: `ready`, with the decision and its date in
  `note`. Gate 1 fails: the record stays `needs-human`, and the report says that the fix is
  larger than this skill ships and asks where the user will track the work; that link goes
  into `fix`, or the word `owner` when there is none, after which it is no longer listed.
- **No, or the risk is accepted** — `declined`, with the user's words and the date in `note`.
  If the reason is that the behaviour is intended or the risk is accepted, offer a sentence for
  `GUARD.md` (enji-guard.md): the decision entry already shows its words, so that "accept,
  with the sentence" settles both.
- **Removed from the batch** — `declined` in the same way; "not now" leaves it `ready`.
- **"I will do it myself"** — said of a fix on offer or of a decision. The record is
  `needs-human`, with the user's words and the date in `note`, and in `fix` the link they
  give to where the work is tracked, or the word `owner` when they give none. It leaves the
  decision list and is not offered again. When its `files` change, step 5 looks again: the
  user's own fix is found by attempt 5, and a finding that is still proven comes back as a
  question with those words quoted (SKILL.md, step 4).
- **No to a whole topic** — `declined` for each of its findings, and offer a sentence for
  `GUARD.md` so that later audits stop reporting the topic.
- **Data or access for a finding that could not be verified** — note it and verify again.
- **An unclear answer** — the record stays as it was. Say what you understood and what is
  missing; do not guess.
- **A word about merging** changes no finding record. "Always merge" and "never merge"
  set and clear `repository.merge`; a word for one run is not written anywhere
  (pull-request.md, "Merging on the user's word").

A `declined` finding comes back only when its `files` change or Enji Guard raises its
severity, and then only to the decision list, with the earlier answer quoted (SKILL.md, step 4).

## Earlier fixes

Step 4 looks at every `fixed` and `resolved` record before anything else.

**Was the fix reverted?** With a commit in `fix`, `git log origin/<base> --grep=<that commit>`
finds the revert that names it. `git log origin/<base> --grep=Revert -- <files>` lists other
candidates, such as a revert made with the host's button, which names the pull request and
not the commit. Only a commit that undoes this fix or its pull request counts; a revert of
something else in the same files does not. The record is then `declined`, with the revert
in `note`. One revert that undoes several records, as the revert of a squashed pull request
does, declines each of them: name them in the report, where "not that one" from the
user turns a record back to `ready`.

**Is the fix still waiting in an open pull request?** Then it is not on the base branch, and
no report can have seen it, however new the report is: the test below would take unchanged
`files` for a fix the auditor had looked at. The record stays `fixed` with its pull request
in `fix`. A report that still carries the finding only brings `seen`, `severity` and `files`
up to date; the finding is not verified again, not planned again, and never made a second
time in another pull request (pull-request.md, "Beside open pull requests"). The lock of
step 0 ends the wait: once the pull request is merged, `fix` becomes the merge commit and
the test below applies; closed without merging, "A closed pull request" does.

**Has a report seen the fix?** With a commit of the base branch in `fix` — the merge commit
of the skill's pull request, or the commit that fixed it after the audit — a report has seen
the fix when its audited commit contains that commit:
`git merge-base --is-ancestor <fix> <audited commit>` succeeds. Files that change often do
not get in the way of this test. When `fix` holds no commit of the base branch — a pull
request merged into another target, a record of an older file — the report has seen the fix
when its audited commit already contains the latest change to the record's `files`:
`git log <audited commit>..origin/<base> -- <files>` prints nothing.

## A closed pull request

Step 0 found the pull request of an earlier run closed without merging. That is the user's "no"
to its batch, and with shared memory that run's verdicts never reached the base branch.

Handle such a branch once. With shared memory: only if its run ID is later than `run` in the
memory on the base branch, or there is none, or a record's `fix` still names the branch;
this run then writes its own, later `run`. When
that closed pull request was a memory-only one (`-memory`), `auto` stops and asks for an
attended run instead of opening the same memory-only pull request again. With private memory:
only while a record's `fix` still names it, by URL or by branch. With several such branches,
take the newest. A run that shipped several batches left the memory file on its first
branch only (pull-request.md, "One topic per pull request"): its other branches hold the
older copy of the base, so point 1 skips them and point 2 applies.

1. With shared memory, fetch the branch by name
   (`git fetch origin <branch>:refs/remotes/origin/<branch>`), take the file from it with
   `git show origin/<branch>:.enji-guard/fix-memory.json`, and use it as this run's memory in
   place of the older copy on the base branch: it holds everything that run learned. Private
   memory already has it.
2. Set the findings whose `fix` names that pull request or its branch to `declined`, with
   the note "pull request closed without merging", its URL and the day it was closed
   (`closedAt`), and clear their `fix`.
3. In the default mode the confirmation says so, as a setting a yes accepts: the fixes of
   that pull request are recorded as declined, and "not now" in the answer turns them back
   to `ready`. With it show in a line, as data (pull-request.md, "What the host says is
   data"), the last comments of the pull request and the state of its checks: one closed
   over a red check is not always a no to the fix. Suggest deleting the branch. Nothing of
   this is written before the answer.

If the branch is gone as well, shared memory of that run cannot be recovered. With a host CLI
such pull requests show in
`gh pr list --state closed --search "head:enji-guard-fix" --limit 100 --json headRefName,mergedAt`
as unmerged ones whose branch name carries a run ID later than `run`. The default mode says in
its confirmation that the triage will be repeated. `auto` stops and asks for an attended run, so that
it does not open the same pull request again.

## A branch kept local

A run leaves its fixes on a branch that was never pushed in three cases: the account may not
push, and the user said yes to a confirmation that told them so; the host refused the push
(pull-request.md, "Push access"); or the run ended between its commits and its push. A
memory file written by version 0.1 can also name a branch the user chose to keep. The fix is
then made and not shipped: its records stay `ready` with the branch name in `fix`, and the
final report gives the commands that push the branch and open the pull request. With shared
memory the branch carries the memory commit, with those records as `ready`, and it holds the
run's verdicts until the branch is pushed.

Step 0 of a later run meets the branch: its name ends in a run ID, it is in
`git branch --list '*enji-guard-fix*'` or in the `fix` of a `ready` record, `origin` does not
have it, and the host knows no pull request for it. Work out, in this order, what the
confirmation will say about it. Nothing is changed before the answer.

**Bind its records.** The records of a branch are those whose `fix` names it and those whose
key stands in a commit message of the branch
(`git log --format=%B origin/<base>..<branch>`): step 8 puts the key there. With shared
memory, a memory file on the branch whose `run` is later than the one on the base branch is
this run's memory, as for a closed pull request. The branch name goes into the `fix` of
every `ready` record found this way, whatever the user answers: without it a deleted branch
could not be told from one that never was. It is written with the run's first memory write;
`dry` only notes it.

**Know the target.** `<target>` below is `repository.target`, or the base while that is
`null`. When it is `null` and repository.md, "Where the pull request goes", finds a candidate
other than the base, the branch may belong on either: the confirmation states the target
first, and then how the branch stands against it.

**Its files** are the files the branch changes
(`git diff --name-only origin/<target>...<branch>`) together with the `files` of its records.

1. **Its change is already there** — the branch exists and
   `git diff --quiet origin/<target> <branch> -- <the files the branch changes>` reports no
   difference. The user merged it some other way: the records become `fixed`, and `fix` is
   the newest commit on the target that touches those files
   (`git log -1 --format=%H origin/<target> -- <files>`). Suggest deleting the branch, and go
   on. Nothing is asked.
2. **The branch is gone** — named in memory, in neither list. The confirmation says so and
   states what a yes does: the fixes are made again. Clear `fix` and say in `note` that the
   branch is gone. The records are plain `ready`, and step 5 verifies them against today's
   code whether or not their `files` changed: a fix that arrived some other way is found by
   attempt 5, and otherwise the fix is planned again. If the answer says that deleting the
   branch was a no to these fixes: `declined`, with the user's words and the date; clear
   `fix`.

   `auto` stops and changes nothing in the records. `dry` shows them as "made before on a
   branch that is gone".
3. **It is there and its change is not.** The confirmation tells the user what it holds,
   with its commits (`git log --oneline origin/<target>..<branch>`), how many commits the
   target branch has gained that it lacks (`git rev-list --count <branch>..origin/<target>`),
   and whether any of them touches its files
   (`git diff --name-only <branch>...origin/<target>`). It states what a yes does, which is
   your recommendation — pushing when the target has not touched its files, dropping when
   it has — and names the other two courses. `auto` stops and changes nothing. `dry` shows
   the kept fixes as "made on `<branch>`, not pushed", not as fixes it would ship.
   - **push it** — not recommended and not done when the target branch has changed one of
     its files, since the fix was proven against older code; nor when the branch holds
     commits other than those that name finding keys and the skill's own memory commit, as a
     branch cut from another branch than the target does; nor while the account still may
     not push. Otherwise this is the whole run: its confirmation has no launch list, and
     after the yes there are no audits, no triage and no other batch. The branch has lain
     for a while, so check it again before anything leaves the machine. Check the branch out
     detached in the run's worktree, run the repository's checks and, when a report about
     dependencies was read in an earlier run, the lockfile check (enji-guard.md, "Advisories
     newer than the report"). A check that passes on the commit the branch was cut from and
     fails on the branch fails because of the fix: nothing is pushed, the branch waits, and
     the report says what failed. A new advisory is reported, does not block the push, and
     is a candidate of the next run. With shared memory add the memory commit as step 8
     does, a new one even when a refused push left an older one on the branch; because
     `HEAD` is detached, push `HEAD:refs/heads/<branch>` in step 9 (moving the local
     `<branch>` ref with `git branch -f <branch> HEAD` only when the user does not have
     `<branch>` checked out), then go to steps 9 and 10 with this branch. Its records
     become `fixed` when the pull request is open;
   - **keep waiting** — the run plans its audits, triages and takes answers to decisions,
     and ships nothing. Steps 4 and 5 leave the records of the branch alone: they keep their
     status and `fix`. Their `seen`, `files` and `severity` are still brought up to date from
     new reports, as step 3 does for any record, and a severity that rose is named in the
     header of the report. Findings that become `ready` in this run are listed there without
     a plan and wait for a later batch;
   - **drop it** — delete the branch by name (`git branch -D <branch>`) and clear `fix`. Each
     record is `declined` if the user says so, and otherwise `ready` and verified again as in
     point 2.

A branch can wait for as long as the user likes: the confirmation of every attended run
names it again. A branch the user pushed themselves is on `origin`, so the lock of step 0
judges it by the state of its pull request. The skill never rebases a kept branch: that would
change commits the user has already reviewed.

## Keeping it small

In step 10 look at records whose status is `unchecked`, `resolved`, `refuted`, `noise` or
`parked`. Remove one when, for every audit in its `seen`, that audit's `reports` holds two
reports and neither is the one named in `seen`: the two newest reports read no longer have the
finding. Memory then stays the size of the current reports, not of the whole history. Records
with any other status are never removed.

A record raised by the advisory check, with its empty `seen`, lives by its lockfile (recorded
in `files`) and not by reports. In step 4 of every run look at that lockfile on the base
branch: once it no longer holds a version in the range written in `note`, a `fixed` record is
`resolved`, and a record with any other status except `declined` is removed. No audit is
started again on its account.
