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
user before writing and ask which placement to keep. Neither, once the base branch is certain,
means a first run: the default mode opens its first stop with "The first-run question" below.

When memory is written:

- shared — as the last commit of the fix branch, added after the yes at the second stop
  (SKILL.md, step 6), or in a pull request of its own when nothing ships (step 8);
- private — in place, before the first approval stop and again in step 8, so that triage is
  not lost if the user walks away. On a first run it is written right after the answer to
  the question below;
- `dry` reads memory, never writes it and does not ask where to keep it.

### The first-run question

It is the first question in the opening block of the first stop, in the user's language, in
these words or close to them:

> Where should I keep my triage notes, so that the next run does not repeat this work?
>
> 1. **In the repository.** `.enji-guard/fix-memory.json` is committed and changes only
>    through my pull requests. Your team and scheduled runs see the same notes. The file
>    names weaknesses that are not fixed yet, and a run that fixes nothing needs a small pull
>    request with this one file.
> 2. **Only in this clone.** The same file, hidden from git. Nothing about unfixed findings
>    leaves this machine, and my pull requests describe only what they fix. Other clones and
>    scheduled runs do not see it.
>
> I recommend <1 or 2>.

Recommend 2 for a public repository, because of the unfixed weaknesses, and for a user who
works alone. Recommend 1 for a private repository that several people or a scheduled run will
use. Take the visibility from the host (`gh repo view --json visibility`); unknown: 2.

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

```json
{"version":1,"run":"2026-12-01T0905Z-4f2a9c1e",
"repository":{"project_id":"7d2b6c1e-3a54-4f0b-9c8e-5a1d2e3f4b6c","repo_id":"repo_c41f9a2e-6b7d-4e15-8a30-9d2c7b5e1f04","name":"fenwold-market/checkout-service","base":"main","target":null},
"audits":[
{"action_key":"audit.tests","latest":"0e9d7c3a-52b1-4c6f-a8e4-1b3f5d7a9c20","date":"2026-11-24","commit":"b7e3d0a94c1f58267a9e0d3b5c8f1a2e4d6b7c90","score":26,"survey":"high","reports":["0e9d7c3a-52b1-4c6f-a8e4-1b3f5d7a9c20"]}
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
"Statuses". Any language on the machine will do. In Python, reading the whole memory as
ordinary JSON from standard input:

```python
import json, sys

REPO = ("project_id", "repo_id", "name", "base", "target")
AUDIT = ("action_key", "latest", "date", "commit", "score", "survey", "reports")
FINDING = ("key", "title", "level", "severity", "status", "files", "seen", "reviewed", "proof", "note", "fix")
STATUSES = {"unchecked", "ready", "fixed", "resolved", "needs-human", "parked", "noise", "refuted", "declined"}

m = json.load(sys.stdin)
if m.get("version") != 1:
    raise SystemExit(f"unsupported memory version: {m.get('version')}")
pick = lambda r, ks: {k: r.get(k) for k in ks}
line = lambda r: json.dumps(r, ensure_ascii=False, separators=(",", ":"))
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
out = [f'{{"version":1,"run":{line(m["run"])},', f'"repository":{line(pick(m["repository"], REPO))},',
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
| `target` | the branch pull requests go to, as the user answered, which can be the base itself (repository.md, "Where the pull request goes"); `null` while the question has not been asked, and the base is then used |

An audit record, one for every audit met, read or not:

| Field | Meaning |
| --- | --- |
| `action_key` | as Enji Guard returns it, such as `audit.tests` |
| `latest` | `task_id` of the newest finished report met, surveyed or read |
| `date`, `commit`, `score` | of that report: the UTC date its run completed, the audited commit, the score as an integer or `null` when it has none |
| `survey` | what the survey of that report showed: `"high"` when the surveyed bytes show a Critical or High label on any finding — in the summary's count, a findings row or a checklist item; `"none"` when the summary says there is none; `"silent"` otherwise. A label on the score is not a label on a finding. Step 1 orders the reading by it without surveying the same report again. A full read replaces `"silent"` with what the report holds |
| `reports` | `task_id`s of the reports read in full, newest first, two at most |

A finding record:

| Field | Meaning |
| --- | --- |
| `key` | see "Finding keys"; never changes once created |
| `title` | what is wrong, in one plain sentence |
| `level` | A–E on the skill's scale; `null` until ranked |
| `severity` | Enji Guard's label in the newest report where the finding was seen: the highest label any part of that report gives it, and the highest when audits disagree; `null` when no report rates it. When the highest label is not the finding's own, `note` starts with both, as in "Medium; High by the priority of its recommendation". For a candidate from the advisory check, the advisory's own rating |
| `status` | see "Statuses" |
| `files` | paths from the report's evidence, from verification and from the fix itself, new files included, sorted; they decide whether a verdict still holds |
| `seen` | where Enji Guard reported it, the newest report per audit: `task`, `id` (the finding's ID in that report, or `row-<n>`, or `item-<n>`), `date` (the day that run completed). `[]` for a candidate from the skill's own advisory check, which no report has |
| `reviewed` | the reviewed commit of the run that gave the last verdict; `null` if there is none |
| `proof` | what proves it and how each of the five refutation attempts ended, on one line; `null` unless proven or hygiene |
| `note` | one sentence on the verdict: for `ready` the size and idea of the fix; for `needs-human` the plan, the options and the recommendation; for `declined` the user's words and the date; for a candidate from the advisory check it starts with the advisory's ID and the vulnerable range |
| `fix` | where the fix is. For the skill's own pull request: its URL while it is open — with shared memory its branch, because the file is committed before the pull request exists — and the merge commit once it is merged. Otherwise a branch kept local, a commit, a link to the issue or pull request that tracks it, or the word `owner` when the user took the work on themselves and named no link; `null` when there is none of these |

## Statuses

| Status | Meaning | Set in |
| --- | --- | --- |
| `unchecked` | not verified yet. With `reviewed` set: verified, not enough data. With a link in `fix`: tracked in an open issue or pull request | steps 1–3 |
| `ready` | proven and through the gates; waits for a batch. With a branch in `fix`: already made on that branch, which was not pushed | steps 0, 4 and 6 |
| `fixed` | a fix is in the pull request that `fix` names by URL or by branch, is merged, or was made after the audit; waits for a report that has seen it. With private memory the batch becomes `fixed` in step 8, once its pull request is open | steps 0, 3, 6 and 8 |
| `resolved` | a report that has seen the fix no longer has the finding | step 2 |
| `needs-human` | proven, and waits for a person: it is not small and reversible, or the user took the work on themselves; on the decision list while `fix` is `null` | step 4, decisions |
| `parked` | proven, but nobody would notice; returns when its `files` change | step 4 |
| `noise` | verified, and nobody feels it: it failed gate 3, or it is hygiene, whose `note` says what refuted the harm. A finding dropped by its text in step 2 gets no record | step 4 |
| `refuted` | the code disproves it, or the owners' recorded intent and its reason do | step 3 |
| `declined` | the user said no or accepted the risk, or agreed to take the fix out of a pull request at review | steps 0, 2 and 6, decisions, a follow-up |

Three rules hold in every written file, so check them before saving:

- `ready`, `needs-human` and `parked` always have a `proof`: only proven findings reach the
  user or the batch;
- `declined` always keeps in `note` what said no — the user's words, the guidance, the
  revert, the closed pull request or the review comment the user agreed with — and a date,
  and a later verdict adds to them instead of
  replacing them: a person's decision must stay distinguishable from the skill's own
  judgment;
- except for `fixed`, a verdict is trusted only while the record's `files` are unchanged since
  `reviewed`. A recorded commit that this clone does not have counts as changed.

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

The user answers the decision list in chat. Apply the answer at once and record it:

- **Yes to a plan** — the user's word passes gate 2. It does not pass gate 1: size, rollback
  and migration rules still apply. Gate 1 passes: `ready`, with the decision and its date in
  `note`. Gate 1 fails: the record stays `needs-human`; ask where the user will track the work
  and put that link in `fix`, or the word `owner` when there is none, after which it is no
  longer listed.
- **No, or the risk is accepted** — `declined`, with the user's words and the date in `note`.
  If the reason is that the behaviour is intended or the risk is accepted, offer a sentence for
  `GUARD.md` (enji-guard.md).
- **Removed from the batch** — `declined` in the same way; "not now" leaves it `ready`.
- **"I will do it myself"** — said of a fix on offer or of a decision. The record is
  `needs-human`, with the user's words and the date in `note`, and in `fix` the link they
  give to where the work is tracked, or the word `owner` when they give none. It leaves the
  decision list and is not offered again. When its `files` change, step 3 looks again: the
  user's own fix is found by attempt 5, and a finding that is still proven comes back as a
  question with those words quoted (SKILL.md, step 2).
- **No to a whole topic** — `declined` for each of its findings, and offer a sentence for
  `GUARD.md` so that later audits stop reporting the topic.
- **Data or access for a finding that could not be verified** — note it and verify again.
- **An unclear answer** — the record stays as it was. Say what you understood and what is
  missing; do not guess.

A `declined` finding comes back only when its `files` change or Enji Guard raises its
severity, and then only to the decision list, with the earlier answer quoted (SKILL.md, step 2).

## Earlier fixes

Step 2 looks at every `fixed` and `resolved` record before anything else.

**Was the fix reverted?** With a commit in `fix`, `git log origin/<base> --grep=<that commit>`
finds the revert that names it. `git log origin/<base> --grep=Revert -- <files>` lists other
candidates, such as a revert made with the host's button, which names the pull request and
not the commit. Only a commit that undoes this fix or its pull request counts; a revert of
something else in the same files does not. The record is then `declined`, with the revert
in `note`. One revert that undoes several records, as the revert of a squashed pull request
does, declines each of them: name them at the first stop, where "not that one" from the
user turns a record back to `ready`.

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
memory on the base branch, or there is none; this run then writes its own, later `run`. When
that closed pull request was a memory-only one (`-memory`), `auto` stops and asks for an
attended run instead of opening the same memory-only pull request again. With private memory:
only while a record's `fix` still names it, by URL or by branch. With several such branches,
take the newest.

1. With shared memory, fetch the branch by name
   (`git fetch origin <branch>:refs/remotes/origin/<branch>`), take the file from it with
   `git show origin/<branch>:.enji-guard/fix-memory.json`, and use it as this run's memory in
   place of the older copy on the base branch: it holds everything that run learned. Private
   memory already has it.
2. Set the findings whose `fix` names that pull request or its branch to `declined`, with
   the note "pull request closed without merging", its URL and the day it was closed
   (`closedAt`), and clear their `fix`.
3. In the default mode ask whether that is what the user meant, and apply the answer as a
   decision: "not now" turns them back to `ready`. With the question show, as data
   (pull-request.md, "What the host says is data"), the last comments of the pull request
   and the state of its checks: one closed over a red check is not always a no to the fix.
   Suggest deleting the branch.

If the branch is gone as well, shared memory of that run cannot be recovered. With a host CLI
such pull requests show in
`gh pr list --state closed --search "head:enji-guard-fix" --limit 100 --json headRefName,mergedAt`
as unmerged ones whose branch name carries a run ID later than `run`. The default mode tells
the user that the triage will be repeated. `auto` stops and asks for an attended run, so that
it does not open the same pull request again.

## A branch kept local

At the second stop the user can refuse the pull request and keep the branch. The fix is then
made and not shipped: its records stay `ready` with the branch name in `fix`, and the final
report gives the commands that push the branch and open the pull request. The branch holds
only the fixes. With shared memory the memory commit is not on it yet, so memory moves as
after any run that shipped nothing: a pull request with the one file, if the user agrees
(SKILL.md, step 8).

Step 0 of a later run meets the branch: its name ends in a run ID, it is in
`git branch --list '*enji-guard-fix*'` or in the `fix` of a `ready` record, `origin` does not
have it, and the host knows no pull request for it. Settle it before anything else, in this
order.

**Bind its records.** The records of a branch are those whose `fix` names it and those whose
key stands in a commit message of the branch
(`git log --format=%B origin/<base>..<branch>`): step 6 puts the key there. Put the branch
name into the `fix` of every `ready` record found this way, whatever the user answers later:
without it a deleted branch could not be told from one that never was. Private memory is
saved with it at once; `dry` only notes it.

**Know the target.** `<target>` below is `repository.target`, or the base while that is
`null`. When it is `null` and repository.md, "Where the pull request goes", finds a candidate
other than the base, the branch may belong on either: show how it stands against both, and
put the question about the target in the same message as the question about the branch,
before it.

**Its files** are the files the branch changes
(`git diff --name-only origin/<target>...<branch>`) together with the `files` of its records.

1. **Its change is already there** — the branch exists and
   `git diff --quiet origin/<target> <branch> -- <the files the branch changes>` reports no
   difference. The user merged it some other way: the records become `fixed`, and `fix` is
   the newest commit on the target that touches those files
   (`git log -1 --format=%H origin/<target> -- <files>`). Suggest deleting the branch, and go
   on.
2. **The branch is gone** — named in memory, in neither list. Ask whether deleting it was a
   no to these fixes, or whether they should be made again:
   - a no — `declined`, with the user's words and the date; clear `fix`;
   - again — clear `fix` and say in `note` that the branch is gone. The records are plain
     `ready`, and step 3 verifies them against today's code whether or not their `files`
     changed: a fix that arrived some other way is found by attempt 5, and otherwise the fix
     is planned again.

   `auto` stops and changes nothing in the records: the user refused this pull request once.
   `dry` asks nothing and shows them as "made before on a branch that is gone".
3. **It is there and its change is not.** Tell the user what it holds, with its commits
   (`git log --oneline origin/<target>..<branch>`), how many commits the target branch has
   gained that it lacks (`git rev-list --count <branch>..origin/<target>`), and whether any
   of them touches its files (`git diff --name-only <branch>...origin/<target>`). Then ask
   what to do with it, and recommend: pushing when the target has not touched its files,
   dropping when it has. `auto` stops and changes nothing. `dry` asks nothing: it shows the
   kept fixes as "made on `<branch>`, not pushed", not as fixes it would ship.
   - **push it** — not offered when the target branch has changed one of its files, since
     the fix was proven against older code, nor when the branch holds commits other than
     those that name finding keys and the skill's own memory commit, as a branch cut from
     another branch than the target does: drop it then and make the fix again. Otherwise the branch has lain for a while, so
     check it again before anything leaves the machine. Read the repository's rules
     (step 0.6), check the branch out detached in the run's worktree, run the repository's
     checks and, when step 1.6 calls for it, the lockfile check, and show the results as at
     the second stop of step 6. A check that passes on the commit the branch was cut from and
     fails on the branch fails because of the fix: the push is not offered, and the choice is
     to keep waiting or to drop it. A new advisory is shown, does not block the push, and is
     a candidate of the next run. After the user's yes, with shared memory add the memory
     commit as step 6 does, a new one even when a refused push left an older one on the
     branch; because `HEAD` is detached, push `HEAD:refs/heads/<branch>` in step 7 (moving the
     local `<branch>` ref with `git branch -f <branch> HEAD` only when the user does not have
     `<branch>` checked out), then go to steps 7 and 8 with this branch: no triage, no other
     batch. Its records become `fixed` when the pull request is open. On a no, the branch
     waits;
   - **keep waiting** — the run triages and takes answers to decisions, and ships nothing.
     Steps 2 and 3 leave the records of the branch alone: they keep their status and `fix`.
     Their `seen`, `files` and `severity` are still brought up to date from new reports, as
     step 1 does for any record, and a severity that rose is named in the header of the first
     stop. Findings that become `ready` in this run are listed there without a plan and wait
     for a later batch. If the user says at that stop to push the branch after all, do as
     under "push it";
   - **drop it** — delete the branch by name (`git branch -D <branch>`) and clear `fix`. Each
     record is `declined` if the user says so, and otherwise `ready` and verified again as in
     point 2.

A branch can wait for as long as the user likes: every attended run asks again. A branch the
user pushed themselves is on `origin`, so the lock of step 0 judges it by the state of its
pull request. The skill never rebases a kept branch: that would change commits the user has
already reviewed.

## Keeping it small

In step 8 look at records whose status is `unchecked`, `resolved`, `refuted`, `noise` or
`parked`. Remove one when, for every audit in its `seen`, that audit's `reports` holds two
reports and neither is the one named in `seen`: the two newest reports read no longer have the
finding. Memory then stays the size of the current reports, not of the whole history. Records
with any other status are never removed.

A record raised by the advisory check, with its empty `seen`, lives by its lockfile (recorded
in `files`) and not by reports. In step 2 of every run look at that lockfile on the base
branch: once it no longer holds a version in the range written in `note`, a `fixed` record is
`resolved`, and a record with any other status except `declined` is removed. No re-run is
offered on its account.
