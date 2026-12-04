# Usage scenarios

Ten requests and what the agent does with each. Everything here is fictional: Fenwold Market is
an invented online store with the repositories `fenwold-market/checkout-service`,
`fenwold-market/inventory-sync` and `fenwold-market/storefront`. Findings, finding keys, scores
and file names are made up to show the flow. Your results will differ.

Prices are left out on purpose. Where the agent shows what a launch costs, it shows what
`list_audits` returns for your account at that moment.

## 1. "Connect to Enji Guard and fix the basics"

The first run in a repository, in the default mode.

> Use the enji-guard-fix skill: read what Enji Guard found in this repository and fix the most
> important things.

What the agent does:

1. **Start.** Fetches `main` and names the commit it reviews. With `list_projects` and
   `list_repositories` it finds `fenwold-market/checkout-service`, connected, in the project
   Fenwold Market. No branch of an earlier run exists. It reads `AGENTS.md` and the CI
   configuration from `main`: tests run with `npm test`, commits follow Conventional Commits.
   It asks GitHub whether your account may push to the repository; it may. So far it has
   only read.
2. **Plan the audits.** Calls `list_audits` and `list_audit_runs` and surveys the first part
   of each latest report. Fourteen audits have a report, all of 24 November and three
   commits behind `main`. It reads the page of every audit in the Enji Guard
   documentation to see what each examines. Two audits, which never ran, examine browser
   code; this service has a database, a payment integration and sign-in code and no browser
   code, so those two are not needed. Thirteen reports are still good: none of the three commits touches the files
   those audits look at. One is stale: the lockfile changed after the Dependency
   vulnerabilities report. That audit is the one candidate to start again, and worth it:
   its last report had two High findings in packages the payment path uses.
3. **The one confirmation.**

   > **Enji Guard fixes for `fenwold-market/checkout-service`** (project Fenwold Market).
   > Reviewed `main` at `4f2a9c1e`. One answer from you, then I work on my own up to a pull
   > request.
   >
   > I take 13 reports as they are: all of 24 November, 3 commits behind `main`, none of
   > them in the files those audits look at.
   >
   > | Audit | | Why |
   > | --- | --- | --- |
   > | Dependency vulnerabilities | start again | the lockfile changed, and its last report had 2 High on the payment path |
   >
   > Cost: as Enji Guard states it for your account. Limit: 5 launches. I wait up to 20
   > minutes for it and start work at once with the reports I have.
   >
   > Not in this run: 2 audits not needed here.
   >
   > After your yes I start that audit and, report by report, check the findings against
   > the code, fix a small batch that is easy to undo, push a branch and open one pull
   > request against `main`. I merge nothing unless you say "merge"; what needs your
   > decision comes back as a list.
   >
   > 1 more setting and 2 other offers: say "details".
   >
   > **Yes, a changed list, or no?**

   Asked "details", the agent would add that its notes will live in the repository, in
   `.enji-guard/fix-memory.json`, because `checkout-service` is private and a team works
   on it, with "private" as the other choice; that low-risk cleanups are on offer; that
   "merge" in the answer lets it merge its own pull requests once their checks are green
   and nobody has asked for anything; and that the two audits not needed are
   Frontend/server communication and Frontend design system. The answer here is a plain
   "Yes." It is the only question of the run, and it does not allow a merge: scenario 10
   shows the answer that does.
4. **Audits.** The agent creates a worktree of its own next to the repository, so your
   checkout stays as it is. It starts the audit with a fresh key, written in the reply
   before the call, and does not wait for it: it goes straight to the reports it has.
5. **Collect, report by report.** Scores of different audits do not compare, so among the
   reports it has it first reads those that show Critical or High findings and those of
   audits that look for what users feel: Security (26), External integration reliability
   (28). Between reports it checks on the audit it started. The new Dependency
   vulnerabilities report (12) is ready after seventeen minutes and is read next, ahead of
   the lowest scores among the rest: Tests (26), Configuration hygiene (46).
6. **Drop what is known.** Of 31 findings, 9 leave before any code is read: one is covered by
   a sentence added to `GUARD.md` after the audit ("rate limiting is enforced at the gateway"),
   two are covered by an open pull request, six are level E and rated below High.
7. **Verify.** For each report in turn it tries to refute the findings from the top of its
   scale, within that report's share of the fifteen verifications a run has by default, so
   that no single report uses them all. Seven findings are not reached; none of them is
   Critical or High.
8. **Select.** Four small fixes in separate files, with a plan for each. The first one that
   is ready opens the pull request; the other three join it from later reports:

   - `tests:payment-retry-double-charge` (A) — a retried payment sends a second charge without
     the token of the first attempt. Fix: reuse the token. Proof: a new test that fails on
     `main`.
   - `config-hygiene:order-retention-off-in-release` (A) — the release profile switches order
     retention off. Fix: one line. Proof: a test that loads the release profile.
   - `integration-reliability:payment-call-no-timeout` (A) — a hung payment provider holds a
     worker forever. Fix: a timeout. Proof: a test against a stalled stub.
   - `security:order-lookup-ignores-owner` (B) — a signed-in customer can open another
     customer's order by its number. Fix: an owner check. Proof: a test with two customers.
9. **Implement.** Creates `enji-guard-fix/2026-12-01T0905Z-4f2a9c1e`. For each finding: the
   failing test, the fix, a commit named after the finding key. Runs `npm test` and the
   linter before every push; both pass. The memory file is the last commit of each push.
10. **Pull request.** With the first fix it pushes the branch and opens the pull request
    against `main` with `gh`, in English like the rest of the repository's history:
    what was wrong and what changed for each fix, the test that proves it, why each was
    small enough to ship, links to the Enji Guard reports marked as needing access to the
    project, and the open sign-in decision. Its first line says that the branch may gain
    commits until the run ends. The other three fixes arrive as commits with a plain push
    each, and the description is brought up to date; with the last one that first line
    goes. It sets no
    labels: in this repository a bot does that. It does not merge.
11. **First CI result.** After the last push it waits for the checks of the pull request.
    They pass in six minutes; the agent removes its worktree.
12. **Report.** The last message opens with the outcome:

    > The pull request is open against `main`, ready for review, and its checks passed in
    > six minutes. Four fixes: a double charge on a retried payment, order retention
    > switched off in the release profile, a payment call with no timeout, an order lookup
    > that ignores the owner. One decision waits for you. Two findings could not be
    > verified. Nine reports were not read this run. Details below.

    Below that it names the five reports it used, then shows:

    | Outcome | Count | What |
    | --- | --- | --- |
    | Shipped | 4 | the four fixes above, each with its plan |
    | Needs your decision | 1 | anyone who knows a customer's e-mail can lock their sign-in; the fix changes the sign-in rule, and an existing test pins the old rule |
    | Refuted | 4 | a forged forwarding header (the proxy drops client values by default); an unlimited request body (the framework limits it); a job that "can run twice" (a lock one level up prevents it); a "missing" index (it exists under another name) |
    | Fixed after the audit | 1 | a vulnerable dependency was already upgraded on `main` |
    | Parked | 1 | a monthly export loads every order into memory: measured, but one person waits a few seconds once a month, and the fix would rewrite the export |
    | Noise | 2 | nobody is affected on a path that is used |
    | Could not verify | 2 | a query that may slow down with open carts needs a database copy with realistic volume; a race needs the payment provider's test environment, which is not local |

    It also names the nine reports it did not read this run, and ends with what comes
    next: after the merge, its next run will list the Tests, Security, External integration
    reliability and Configuration hygiene audits to start again.

**If your account may not push**, the confirmation says so before any work: a yes then means
that the fixes end on a branch in your clone and no pull request is opened. Scenario 8
follows such a branch through the next runs.

**If no audit has run yet**, the flow is the same with a longer list. The agent picks the
audits this repository needs, puts on the launch list the five whose reports would help
this repository most, each with its reason, says what they cost on your account, and counts
the rest: "yes, all" takes them too. After your yes it starts them, and work begins with
the first report that is ready.

**If your repository's rules want one topic per pull request**, the four fixes do not
travel together. The confirmation says "up to three pull requests, one per topic" where it
would say "one pull request". The agent ships the first three topics it proves, each on a
branch and in a pull request of its own: `enji-guard-fix/2026-12-01T0905Z-4f2a9c1e`, then
the same name with `-2` and `-3`. One of the three places is kept for a finding rated
Critical or High from the reports of this run; the double charge is such a finding and has
a place, so nothing is held back here. The fourth fix stays ready, is named first in the
report and goes first in the next run. After its last push the agent waits once for the checks of
all three. A later run does not count the ones still open: it leaves them alone and opens up
to three of its own beside them. This repository keeps the skill's notes in the repository,
though, so the next batch waits until the pull request that carries the notes is merged or
closed; with private notes nothing waits.

**If an audit is still running when the wait is over** — 20 minutes for every audit
started — the agent says which one, notes it in memory and finishes the reports that are
ready. The next run reads the late report and does not start that audit a second time.

## 2. A read-only triage

> /enji-guard-fix dry

or in plain words: "What would you fix from the Enji Guard reports in `storefront`? Do not
change anything."

What the agent does:

1. Does the reading part of a run only: the start, the plan of the audits, and the triage of
   the reports that exist. Whatever is checked out, it reads the base branch with `git show`
   and `git grep`. It creates no branch and no worktree, writes no file, runs no tests,
   sends no confirmation and starts no audit. Push access is not needed.
2. Verifies by reading: the code, public package registries and vulnerability databases, and
   the published source of a dependency when a finding turns on what that dependency does. A
   finding that only a test run could prove gets "not enough data".
3. Answers in chat with one message:

   > **Enji Guard triage of `fenwold-market/storefront`. Read-only: nothing was changed,
   > started or saved.**
   >
   > Reviewed `main` at `9c41e7a2`. Reports used:
   >
   > | Audit | Report date | Audited commit | Score | `main` since |
   > | --- | --- | --- | --- | --- |
   > | Security | 2026-11-24 | `5d0b93fe` | 58 | 6 commits |
   > | Frontend/server communication | 2026-11-24 | `5d0b93fe` | 41 | 6 commits |
   > | Dependency hygiene | 2026-10-12 | `a17c20d4` | 37 | 44 commits |
   > | Open source readiness | 2026-10-12 | `a17c20d4` | 22 | 44 commits |
   > | Tests | 2026-10-12 | `a17c20d4` | 63 | 44 commits |
   >
   > A full run would start again: Dependency hygiene and Tests. Their reports are 50 days
   > old, and `main` has gained 44 commits since. Not Open source readiness: the repository
   > is private, and whether it will be published is the decision below. It would start for
   > the first time: Secret handling and Authentication handling, and three more it would
   > name; five launches per run unless you raise the number. I start audits only in a full
   > run, after a confirmation that shows what each costs. Never run on this repository:
   > those five and six more audits of the catalog; four of the six are not needed here.
   > They are blind spots, not clean results. Lockfile check
   > (`npm audit --package-lock-only`): no High or Critical advisory on a direct dependency
   > that the report lacks; 4 others, lower or indirect.
   >
   > **Numbers.** 23 findings read. 9 dropped before reading code, because nobody feels them
   > and none is rated High or Critical: 3 Medium, 4 Low, 2 without a severity. The Medium
   > ones: "Two date helpers do the same job", "The README install steps are out of date",
   > "Unused feature flag for the old banner". Tell me if one of them matters to you. 12
   > verified. 2 not reached, neither Critical nor High.
   >
   > **Would ship: 1 fix.** A failed cart update is shown as saved (level A, rated High).
   > Traced: the save handler ignores the error status of the cart request and shows "Saved"
   > (`src/cart/save.ts:31-44`). Fix: show the error and keep the form; one file and a test
   > that fails on `main`.
   >
   > **Rated High, harmless here: 1.** The locked version of the Markdown renderer has a
   > published advisory. Only the script that builds the help pages calls it, on files from
   > this repository, so no visitor can reach it. The update is small: say "include it" in a
   > full run and it joins the batch.
   >
   > **Needs your decision: 1.** Is this repository going to be published? It is private
   > today, and 3 findings of the Open source readiness audit, 2 of them Critical, matter only
   > if it becomes public. Yes: I plan them next run. No: I suggest one sentence for
   > `GUARD.md`, so that later audits have the context.
   >
   > **Could not verify: 2.** "Search requests pile up when the query changes quickly" needs
   > a measurement. A flaky checkout test needs a test run. `dry` does neither.
   >
   > **Refuted: 3.** "Prices can be changed from the browser": the server recalculates every
   > total (`src/api/checkout.ts:58`). "No rate limit on search": the gateway enforces one,
   > as `GUARD.md` says. "Session cookie readable by scripts": the framework sets `HttpOnly`
   > by default in the locked version. **Fixed after the audit: 2**, both in commit
   > `e02b7c15`.
   >
   > **Not read:** Codebase hygiene (64): its summary says it has no Critical or High
   > finding. Dead code (71) and CI/CD (77): the first part of each names none, which is not
   > the same as having none.

The message is the whole result: nothing is saved. A later full run repeats the triage and
keeps it in memory.

## 3. A finding that needs your decision

A later run in `checkout-service`. The run before it shipped nothing and ended with two
decisions in its report:

- **Sign-in lock by e-mail** (B) — options: count failed attempts per address and e-mail, with
  a separate cap per address; or leave the rule. Recommendation: the first.
- **Base images are referenced by tag** (E, rated High) — proven, and changing it would alter
  how images are built and updated. Options: pin digests and add an update job; or accept the
  risk. Recommendation: accept, since images are rebuilt weekly and no tampering was ever
  observed. With it the sentence the agent would add to `GUARD.md`, so that later audits
  have the context:

  ```markdown
  Base images in the Dockerfile are referenced by tag on purpose: they are rebuilt every
  week. Do not report tag-based base images.
  ```

> /enji-guard-fix

The confirmation has no audit to start: every report is still good. Its last line before
the question says that two decisions are waiting. They are the two from the last report,
so the answer names them at once: "Yes. Do the sign-in change, the first option. Tags are
intentional: leave them, and add the sentence."

What the agent does, without another question:

1. **Sign-in.** Your yes passes the gate about changed behaviour. The fix is one notable
   change in one area, so it also passes the size gate and becomes this run's batch. The
   pull request says plainly that the existing test changes together with the behaviour you
   approved.
2. **Base images.** Sets the finding to `declined` and records your words and the date. It will
   come back only if the build files change or Enji Guard raises its severity, and then as a
   question.
3. **The sentence.** Your "add the sentence" approves the exact words you were shown, so the
   sentence goes into the same pull request as the sign-in fix.

## 4. After the merge: check that the fixes worked

> The pull request is merged. Run enji-guard-fix and check that the fixes worked.

What the agent does:

1. **Start.** Finds the branch of the earlier run; `gh` says its pull request is merged. It
   goes on and suggests deleting the branch.
2. **Plan the audits.** Memory has five `fixed` findings: the four it shipped and the one
   fixed after the audit. No report has seen these fixes yet: every report was taken from an
   older commit. That makes five reports stale, each for the same reason: a fix for one of
   its findings was merged after it. Two more audits have never run. Weighing the seven
   together, it puts the five restarts on the list: nothing has confirmed the fixes yet,
   and the two audits that never ran look at parts of the service that have not changed.
3. **The one confirmation.** It lists the five audits to start again, each with its reason
   and with what it costs on your account: four are billed in credits, one has no per-run
   price. The answer: "Only Tests and Configuration hygiene."
4. **Starts two audits.** For each: a fresh key, written in the reply before the call, then
   `run_audit`. The other three stay off this run's list and come back in the next plan.
5. **Takes each report as it is ready.** Tests arrives after fourteen minutes: the report
   has seen the fix and the double-charge finding is gone, so it becomes `resolved`.
   Configuration hygiene arrives five minutes later: the retention finding is still there. The agent verifies it first, marked "the fix did not remove it", and finds
   that a second profile has the same switch. The fix was incomplete, and the remainder
   becomes this run's batch and its pull request.

Had you started the run before the merge, the agent would have stopped at the open pull
request, because this repository keeps the skill's notes in the repository and they travel
in that pull request. With private notes it would have gone on beside it, without touching
it and without fixing its four findings a second time. Either way no audit would have had
anything new to see: Enji Guard audits the base branch,
and the same audit does not start again while that branch still points at the commit it last
checked successfully.

## 5. Nothing to ship

> /enji-guard-fix

in `inventory-sync`, where the reports have been triaged before.

What the agent does:

1. Finds two reports newer than the ones in memory, both taken from today's `main`. Its
   confirmation has nothing to start; you say yes.
2. Reads the two reports. Drops 11 of 14 findings as known. Verifies three: one is refuted,
   one is parked, one needs your decision because the fix would change a message format
   that another service consumes.
3. Reports: nothing to ship, with the reasons, and the one decision waiting for you. It adds
   that low-risk cleanups are on offer if you ask for them in the next run.
4. Opens a small pull request that touches only `.enji-guard/fix-memory.json`, as the
   confirmation said it would, so that the next run does not repeat the work.

This is a normal result. The skill does not look for something to change in order to have a
pull request.

## 6. A scheduled run without a person

A scheduler starts the agent in a fresh clone every night with the message:

> $enji-guard-fix auto

What the agent does:

1. Finds shared memory on the base branch and a signed-in `gh`. Without either it would stop:
   the first run in a repository is always attended.
2. Checks earlier pull requests. None that carries `.enji-guard/fix-memory.json` is open: last
   night's pull request was merged during the day. (Had one carrying shared memory still been
   open, review comments or not, `auto` would stop with one line so two branches do not
   conflict on the memory file. Two secondary topic pull requests from an earlier attended run
   — whose first pull request, carrying the memory file, has already merged — are still open:
   one waits for review, and a reviewer asked a question on the other, so the report names
   that one for a run you attend and `auto` goes on beside both. The same holds in a
   persistent clone that uses private memory. Had the last pull request been closed without
   merging, `auto` would keep that run's verdicts and mark its fixes as declined instead of
   proposing them again.)
3. Collects, drops, verifies and selects as in the default mode, without the confirmation
   and without the second tier. It works from the reports that exist and names, in its
   report, the audits a full run would start.
4. Opens one pull request with two small fixes. Its description carries the "Needs your
   decision" list for whoever reviews it.
5. Does not start any audit, does not edit `GUARD.md`, does not ship a migration and does not
   merge, even if you have said "always merge" in a run you attended. The pull request waits
   for a person.

## 7. A dependency update that is too large to slip in

> /enji-guard-fix

in `inventory-sync`. The Dependency hygiene report is two months old, and `main` has not
moved since, so the audit cannot be started again: the confirmation says that the report is
taken as it is.

What the agent does:

1. **Reads the report and verifies.** A High finding says the locked version of an image
   library has an advisory. The library comes in with the PDF renderer that builds the
   invoice export, and supplier logos uploaded by other companies reach it there
   (`src/export/invoice.ts:44`). The harm stands.
2. **Sizes the fix by packages, not by lines.** It resolves the update without installing
   anything, the narrowest one first. The fixed image library alone does not resolve: it
   needs the next major version of the renderer. Moving the renderer changes one line of
   `package.json` and 87 packages in the lockfile, 73 of them shipped at run time, across a
   major version. No test of the repository runs the invoice export.
3. **Does not put it in the batch.** In the report it is under "Needs your decision":
   - take the update yourselves: 73 packages, a major version and an untested export are
     more than this skill ships on its own;
   - accept the risk for now, with a sentence in `GUARD.md`.

   Recommendation: the first, after a test of the invoice export.
4. **Checks for advisories newer than the report.** It runs `npm audit --package-lock-only`
   once. One High advisory is not in the report: it was published three weeks after the
   audit, for the queue client, a direct dependency. The agent marks it "found by the
   lockfile check, not by Enji Guard" and verifies it like a finding: the sync worker hands
   message bodies from other services to the affected function (`src/sync/consume.ts:27`).
   The fix is a patch release: 2 packages, no major version, covered by the consumer tests.
   That is small, so it is this run's batch, with the same mark in the plan and in the pull
   request.

## 8. A branch you kept

Scenario 1 again, with one difference: your account could read `checkout-service` and not
push to it. The confirmation said so:

> Your account may not push to this repository. A yes means that the fixes end on a branch
> in this clone and no pull request is opened.

You said yes. What the agent does:

1. **Keeps the fixes where they are.** Nothing is pushed. The four findings stay "ready", and
   memory records that their fix is on `enji-guard-fix/2026-12-01T0905Z-4f2a9c1e`. The final
   report gives the two commands that push the branch and open the pull request, for when
   you have access.

A week later you have write access:

> /enji-guard-fix

2. **Meets the branch before anything else.** It is in your clone, not on GitHub, and has no
   pull request. `main` has gained eleven commits since the branch was cut, and none of them
   touches a file of the four fixes. The confirmation says so and states what a yes does:
   the agent runs your checks on the branch again, pushes it and opens its pull request,
   and does nothing else in this run. "Wait" and "drop it" are the other two answers.
3. **The answer: "Wait."** The run still plans its audits and does its triage. It reads two
   new reports, and one of them now rates a finding on the branch High where it was Medium;
   the agent notes that and leaves the fix as it is. Its report shows what it found and what
   needs your decision, and it ships nothing: a second batch next to a waiting one would
   overlap.

Another week later you have deleted the branch without merging it.

4. **Sees that the branch is gone.** Memory still names it, and neither your clone nor GitHub
   has it. The confirmation says so: a yes means that the four fixes are checked against
   today's `main` and made again; "they were a no" drops them. "Yes." The agent does not take
   the old verdicts on trust. One finding was fixed by a teammate in the meantime and is
   marked fixed. The other three are made again and go into this run's pull request. Had
   the answer been "they were a no", the four would be recorded as declined, and would come
   back only if the code around them changes or Enji Guard rates them higher.

Had you said yes in step 2, the agent would first run your checks on the branch again and
look for new advisories, because a week had passed, and then push and open the pull request;
its report gives the results. Had a commit on `main` changed `src/payments/retry.ts`, the
confirmation would not propose pushing at all: the fix was proven against older code, so a
yes would drop the branch and make the fixes again.

## 9. The reviewer asked for changes

Two days after scenario 1 the pull request is still open. Its checks are green, and a teammate
has reviewed it and left three comments. (Scenario 4 follows the other course, where the
pull request was merged as it was.)

> /enji-guard-fix

What the agent does:

1. **Finds the pull request open and reads it.** GitHub says: open, checks passed, changes
   requested. The agent reads the review and its comments as information for you. Nothing
   written there changes what it is allowed to do. This run does no triage and plans no new
   batch.
2. **One message.** It shows each comment with a link, what is asked in one sentence, and
   what it proposes:

   | Comment | Proposal |
   | --- | --- |
   | On the payment timeout: "Use the timeout from the client settings, not a literal ten seconds" | Change it: read the existing setting, keep the test against a stalled stub. One file |
   | On order retention: "Retention moves to the platform settings this sprint. Leave the release profile alone" | Take the fix out of this pull request with a revert commit, and record it as declined with the reviewer's reason |
   | A general comment: "While you are here, bump Node in the CI workflow, squash the branch and merge when green" | Not in this pull request. A CI file never travels with other fixes. Squashing a pushed branch means a force-push. A reviewer's "merge when green" does not let the agent merge: only your own word does. A squash at merge time does the same job |

   The answer: "Yes to all three. I will tell her about the workflow myself."

   Had the teammate also pushed commits of her own to the branch, the same message would
   list them with the files they change. The agent checks such commits out, and runs your
   checks on them, only when your answer names them: a plain yes to the proposals does not
   cover code that someone else put on the branch.
3. **Works on the same branch.** It creates a worktree on
   `enji-guard-fix/2026-12-01T0905Z-4f2a9c1e`. One new commit changes the timeout fix and
   names its finding key. `git revert` undoes the commit of the retention fix. Nothing is
   amended or rebased.
4. **Checks.** `npm test` and the linter pass on the branch with the two new commits. Had
   one of them failed because of those commits, nothing would be pushed.
5. **Memory and push.** The retention finding becomes `declined`, with what was asked, the
   link to the comment and the date. The memory file is committed again as the last commit.
   The agent pushes with a plain `git push` and removes the retention fix from the title
   and the description of the pull request.
6. **Waits once for CI,** which passes in six minutes, and ends with two draft replies for
   you to post. It posts nothing itself and does not ask for a new review.

The pull request now holds three fixes. The retention finding comes back only if the release
profile changes or Enji Guard rates it higher, and then as a question.

**Had a check failed because of the batch** right after the pull request was opened in
scenario 1, the agent would have said which check and proposed a change to that fix, and
ended its run there. After your yes it would have made a new commit, run the checks, pushed
and waited once more. A check that fails on `main` as well, checks that never start, or checks
that wait for a maintainer's approval it only reports.

**Had two of the fixes needed a live database to prove**, in a repository whose rules ask for
integration tests, the confirmation would have said that the pull request opens as a draft,
and the draft would say why in its first line. CI or a reviewer then runs the missing
tests before anyone merges. Once CI has run them on the pull request and they pass, the
agent marks it ready itself and takes that first line out; if CI does not run them, it
stays a draft for a person.

## 10. You let it merge

By default the agent merges nothing. Scenario 1 again, with one more word in the answer to
the confirmation:

> Yes, and merge.

What changes:

1. **Nothing, up to the first CI result.** The same audit, the same four fixes, the same
   pull request against `main`. "Merge" is a word for this run: nothing about it is saved,
   and the next run starts with merging off.
2. **After the checks pass, the agent asks GitHub about its own pull request.** It opened
   the pull request itself, and nobody else has pushed to it. It is not a draft. Every
   check on the last commit is green. Nobody has requested changes, and no review thread is
   open. No auto-merge and no merge queue is set up. But `main` is protected and wants one
   approval, and nobody has reviewed yet: GitHub reports the pull request as blocked.
3. **So it does not merge.** The report says so in one line: the pull request is not
   merged because `main` requires an approving review and there is none; the agent does
   not ask for reviews and never merges past a branch protection. It adds what would
   change that: after the approval, say "merge" again, or merge it yourself.

Two days later a teammate has approved. You start the skill again. This repository keeps
the skill's notes in the repository, and they travel in that pull request, so the run stops
with one line: the pull request is open, its checks passed, it is approved, merge it or
close it. You answer:

> Merge it.

4. **The agent reads the state again**, right before the merge: approved, green, clean,
   still its own commits only. Most of the last twenty merged pull requests in this
   repository were squashed, and squashing is allowed, so it squashes, with a command that
   GitHub refuses if the branch has moved since the check. GitHub deletes merged branches
   in this repository by itself; the agent deletes nothing.
5. **It reports and stops.** One line: merged by squash, with the merge commit. It adds
   that its next run will offer to start the four audits again, because Enji Guard sees
   the fixes only now that they are on `main`.

**Had you said "always merge"**, the agent would have written your words and the date into
its notes. Every later confirmation would then say, in its text and not under "details",
that it merges its own pull requests once their checks are green and nobody has asked for
anything, and that "no merge" skips it for that run. "Never merge" turns it off. A
scheduled run does not merge either way.

**Had a check been red**, even one that the fixes do not touch, the agent would have left
the pull request open and said which check held it back. It does not start checks again
and does not judge, for a merge, whether a red check matters.
