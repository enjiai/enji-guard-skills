# Usage scenarios

Nine requests and what the agent does with each. Everything here is fictional: Fenwold Market is
an invented online store with the repositories `fenwold-market/checkout-service`,
`fenwold-market/inventory-sync` and `fenwold-market/storefront`. Findings, finding keys, scores
and file names are made up to show the flow. Your results will differ.

Prices are left out on purpose. Where the agent "shows the price", it shows what `list_audits`
returns for your account at that moment.

## 1. "Connect to Enji Guard and fix the basics"

The first run in a repository, in the default mode.

> Use the enji-guard-fix skill: read what Enji Guard found in this repository and fix the most
> important things.

What the agent does:

1. **Start.** Fetches `main` and names the commit it reviews. With `list_projects` and
   `list_repositories` it finds `fenwold-market/checkout-service`, connected, in the project
   Fenwold Market. No branch of an earlier run exists. It creates a worktree of its own next to
   the repository, so your checkout stays as it is, and reads `AGENTS.md` and the CI
   configuration there: tests run with `npm test`, commits follow Conventional Commits. It
   asks GitHub whether your account may push to the repository; it may.
2. **Collect.** Calls `list_audits`, finds the latest finished report of each audit with
   `list_audit_runs`, and surveys the first part of each. Fourteen audits have a report.
   Scores of different audits do not compare, so it first reads the reports that show
   Critical or High findings and those of audits that look for what users feel: Dependency
   vulnerabilities (12), Security (26), External integration reliability (28). Then the
   lowest scores among the rest: Tests (26), Configuration hygiene (46).
3. **Drop what is known.** Of 31 findings, 9 leave before any code is read: one is covered by
   a sentence added to `GUARD.md` after the audit ("rate limiting is enforced at the gateway"),
   two are covered by an open pull request, six are level E and rated below High.
4. **Verify.** It tries to refute the rest from the top of its scale and stops at fifteen
   verifications, the default. Seven findings are not reached; none of them is Critical or High.
5. **First stop.** The message opens with what you have to answer and a short summary:

   > 1. Where should I keep my triage notes: in the repository or only in this clone? I
   >    recommend the repository: `checkout-service` is private and a team works on it.
   > 2. Ship these four small fixes as one pull request? I recommend yes.
   >
   > Reviewed `main` at `4f2a9c1e`. Four fixes are ready: a double charge on a retried
   > payment, order retention switched off in the release profile, a payment call with no
   > timeout, an order lookup that ignores the owner. One decision waits for you. Two
   > findings could not be verified. Nine reports were not read this run. Details below.

   Below that it names the five reports it used, all of 24 November and three commits
   behind `main`, then shows:

   | Outcome | Count | What |
   | --- | --- | --- |
   | Ship | 4 | see the batch below |
   | Needs your decision | 1 | anyone who knows a customer's e-mail can lock their sign-in; the fix changes the sign-in rule, and an existing test pins the old rule |
   | Refuted | 4 | a forged forwarding header (the proxy drops client values by default); an unlimited request body (the framework limits it); a job that "can run twice" (a lock one level up prevents it); a "missing" index (it exists under another name) |
   | Fixed after the audit | 1 | a vulnerable dependency was already upgraded on `main` |
   | Parked | 1 | a monthly export loads every order into memory: measured, but one person waits a few seconds once a month, and the fix would rewrite the export |
   | Noise | 2 | nobody is affected on a path that is used |
   | Could not verify | 2 | a query that may slow down with open carts needs a database copy with realistic volume; a race needs the payment provider's test environment, which is not local |

   The batch, four small fixes in separate files:

   - `tests:payment-retry-double-charge` (A) — a retried payment sends a second charge without
     the token of the first attempt. Fix: reuse the token. Proof: a new test that fails on
     `main`.
   - `config-hygiene:order-retention-off-in-release` (A) — the release profile switches order
     retention off. Fix: one line. Proof: a test that loads the release profile.
   - `integration-reliability:payment-call-no-timeout` (A) — a hung payment provider holds a
     worker forever. Fix: a timeout. Proof: a test against a stalled stub.
   - `security:order-lookup-ignores-owner` (B) — a signed-in customer can open another
     customer's order by its number. Fix: an owner check. Proof: a test with two customers.

   It also names the nine reports it did not read this run. The memory question is asked
   because this is the first run; under the summary it spells out the two choices: in the
   repository, where the team and scheduled runs see the notes and they change only through
   its pull requests, or only in this clone, hidden from git.
6. **Waits.** The answer: "Go. Shared memory. I will think about the sign-in change."
7. **Implement.** Creates `enji-guard-fix/2026-12-01T0905Z-4f2a9c1e`. For each finding: the
   failing test, the fix, a commit named after the finding key. Runs `npm test` and the linter.
8. **Second stop.** Shows the diff summary, the four tests that failed before and pass now,
   and what will leave the machine: the branch, a ready pull request against `main`, its
   title. The answer: "Open it." The agent adds the memory file as the last commit.
9. **Pull request.** Pushes the branch and opens the pull request against `main` with `gh`,
   in English like the rest of the repository's history: what was wrong and what changed
   for each of the four fixes, the test that proves it, links to the Enji Guard reports
   marked as needing access to the project, and the open sign-in decision. It sets no
   labels: in this repository a bot does that. It does not merge.
10. **First CI result.** Waits for the checks of the pull request. They pass in six minutes;
    the agent says so and removes its worktree.
11. **Report.** Ends with what was done and one suggestion: after the merge, run the Tests,
    Security, External integration reliability and Configuration hygiene audits again, "ask me
    and I will show the prices first".

**If you say no at the second stop**, nothing is pushed, and you can keep the branch in your
clone. Scenario 8 follows that branch through the next runs.

**If no audit has finished yet**, the run is short. The agent says there are no reports, shows
the audits with the price of each for your account, including those whose first run is still
free, and asks which ones to start. After your answer it starts exactly those and ends the run:
an audit takes a while.

## 2. A read-only triage

> /enji-guard-fix dry

or in plain words: "What would you fix from the Enji Guard reports in `storefront`? Do not
change anything."

What the agent does:

1. Runs steps 0–5 only. Whatever is checked out, it reads the base branch with `git show` and
   `git grep`. It creates no branch and no worktree, writes no file, runs no tests and starts
   no audit. Push access is not needed.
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
   > Worth running again: Dependency hygiene, Open source readiness and Tests. Their reports
   > are 50 days old, and `main` has gained 44 commits since. I start audits only in a full
   > run, after showing you the price. Never run on this repository: Secret handling,
   > Authentication handling and nine more audits of the catalog. They are blind spots, not
   > clean results. Lockfile check (`npm audit --package-lock-only`): no High or Critical
   > advisory on a direct dependency that the report lacks; 4 others, lower or indirect.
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

A later run in `checkout-service`. Memory holds the open sign-in decision from scenario 1, and
a new Security report has a High finding that was not there before.

> /enji-guard-fix

At the first stop nothing is ready to ship, and the agent lists two decisions:

- **Sign-in lock by e-mail** (B) — options: count failed attempts per address and e-mail, with
  a separate cap per address; or leave the rule. Recommendation: the first.
- **Base images are referenced by tag** (E, rated High) — proven, and changing it would alter
  how images are built and updated. Options: pin digests and add an update job; or accept the
  risk. Recommendation: accept, since images are rebuilt weekly and no tampering was ever
  observed.

The answer: "Do the sign-in change, the first option. Tags are intentional, leave them."

What the agent does:

1. **Sign-in.** Your yes passes the gate about changed behaviour. The fix is one notable
   change in one area, so it also passes the size gate and becomes this run's batch. The agent
   shows its plan, which says plainly that the existing test changes together with the
   behaviour you approved, and waits for "go".
2. **Base images.** Sets the finding to `declined` and records your words and the date. It will
   come back only if the build files change or Enji Guard raises its severity, and then as a
   question. The agent offers a sentence for `GUARD.md`, so that later audits have the context:

   ```markdown
   Base images in the Dockerfile are referenced by tag on purpose: they are rebuilt every
   week. Do not report tag-based base images.
   ```

3. After your yes, the sentence goes into the same pull request as the sign-in fix.

## 4. After the merge: check that the fixes worked

> The pull request is merged. Run enji-guard-fix and check that the fixes worked.

What the agent does:

1. **Start.** Finds the branch of the earlier run; `gh` says its pull request is merged. It
   goes on and suggests deleting the branch.
2. **Check earlier fixes.** Memory has five `fixed` findings: the four it shipped and the one
   fixed after the audit. No report has seen these fixes yet: every report was taken from an
   older commit.
3. **Offers re-runs.** Calls `list_audits` and shows the five audits with what each costs on
   your account: four are billed in credits, one has no per-run price. It asks which to start.
   The answer: "Tests and Configuration hygiene."
4. **Starts two audits.** For each: a fresh key, written in the reply before the call, then
   `run_audit`. It reports the two runs with their report links and does not wait. Nothing else
   is ready, so the run ends with "nothing to ship" and the open sign-in decision.

A later run, after the audits have finished:

5. Reads the two new reports. Tests: the report has seen the fix and the double-charge finding
   is gone, so it becomes `resolved`. Configuration hygiene: the retention finding is still
   there. The agent verifies it first, marked "the fix did not remove it", and finds that a
   second profile has the same switch. The fix was incomplete, and the remainder becomes this
   run's batch.

Had you asked for a re-run before the merge, the agent would have explained instead: Enji Guard
audits the base branch, and the same audit does not start again while that branch still points
at the commit it last checked successfully.

## 5. Nothing to ship

> /enji-guard-fix

in `inventory-sync`, where the reports have been triaged before.

What the agent does:

1. Finds two reports newer than the ones in memory and reads them.
2. Drops 11 of 14 findings as known. Verifies three: one is refuted, one is parked, one needs
   your decision because the fix would change a message format that another service consumes.
3. At the first stop: nothing to ship, with the reasons, and the one decision waiting for you.
   It asks whether to look at low-risk cleanups instead. The answer: "No."
4. Asks whether to save the three verdicts as a small pull request that touches only
   `.enji-guard/fix-memory.json`, so that the next run does not repeat the work.

This is a normal result. The skill does not look for something to change in order to have a
pull request.

## 6. A scheduled run without a person

A scheduler starts the agent in a fresh clone every night with the message:

> $enji-guard-fix auto

What the agent does:

1. Finds shared memory on the base branch and a signed-in `gh`. Without either it would stop:
   the first run in a repository is always attended.
2. Finds no open pull request of an earlier run. With one open, it would stop with one line.
   Had the last one been closed without merging, it would keep that run's verdicts and mark
   its fixes as declined instead of proposing them again.
3. Collects, drops, verifies and selects as in the default mode, without the two stops and
   without the second tier.
4. Opens one pull request with two small fixes. Its description carries the "Needs your
   decision" list for whoever reviews it.
5. Does not start any audit, does not edit `GUARD.md`, does not ship a migration and does not
   merge. The pull request waits for a person.

## 7. A dependency update that is too large to slip in

> /enji-guard-fix

in `inventory-sync`. The Dependency hygiene report is two months old.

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
3. **Does not put it in the batch.** At the first stop it is under "Needs your decision":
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

At the second stop of scenario 1 the answer was different:

> Do not open the pull request. Keep the branch, I want to look at it myself first.

What the agent does:

1. **Keeps the fixes where they are.** Nothing is pushed. The four findings stay "ready", and
   memory records that their fix is on `enji-guard-fix/2026-12-01T0905Z-4f2a9c1e`. Memory is
   shared in this repository, so the agent asks whether to open a small pull request with
   only the memory file; you agree, and the next run will know about the branch from any
   clone. The final report gives the two commands that push the branch and open the pull
   request, for when you are ready.

A week later:

> /enji-guard-fix

2. **Meets the branch before anything else.** It is in your clone, not on GitHub, and has no
   pull request. `main` has gained eleven commits since the branch was cut, and none of them
   touches a file of the four fixes. The agent says so and asks: push it, keep waiting, or
   drop it? It recommends pushing.
3. **The answer: "Keep waiting."** The run still does its triage. It reads two new reports,
   and one of them now rates a finding on the branch High where it was Medium; the agent
   notes that and leaves the fix as it is. It shows what it found and what needs your
   decision, and ships nothing: a second batch next to a waiting one would overlap.

Another week later you have deleted the branch without merging it.

4. **Sees that the branch is gone.** Memory still names it, and neither your clone nor GitHub
   has it. The agent asks first: was deleting it a no to these fixes, or should they be made
   again? "Make them again." It does not take the old verdicts on trust: it checks the four
   findings against today's `main`. One was fixed by a teammate in the meantime and is marked
   fixed. For the other three it shows the plan again at the first stop and waits for your
   word. Had the answer been "it was a no", the four would be recorded as declined, and would
   come back only if the code around them changes or Enji Guard rates them higher.

Had you said "push it" in step 2, the agent would first run your checks on the branch again
and look for new advisories, because a week had passed, show you the results, and only then
push and open the pull request. Had a commit on `main` changed `src/payments/retry.ts`, it
would not offer to push at all: the fix was proven against older code, so it would recommend
dropping the branch and making the fixes again.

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
2. **First stop.** It shows each comment with a link, what is asked in one sentence, and what
   it proposes:

   | Comment | Proposal |
   | --- | --- |
   | On the payment timeout: "Use the timeout from the client settings, not a literal ten seconds" | Change it: read the existing setting, keep the test against a stalled stub. One file |
   | On order retention: "Retention moves to the platform settings this sprint. Leave the release profile alone" | Take the fix out of this pull request with a revert commit, and record it as declined with the reviewer's reason |
   | A general comment: "While you are here, bump Node in the CI workflow, squash the branch and merge when green" | Not in this pull request. A CI file never travels with other fixes. Squashing a pushed branch means a force-push, and merging is yours. A squash at merge time does the same job |

   The answer: "Yes to all three. I will tell her about the workflow myself."
3. **Works on the same branch.** It creates a worktree on
   `enji-guard-fix/2026-12-01T0905Z-4f2a9c1e`. One new commit changes the timeout fix and
   names its finding key. `git revert` undoes the commit of the retention fix. Nothing is
   amended or rebased.
4. **Second stop.** `npm test` and the linter pass. It shows the two new commits. The
   answer: "Push."
5. **Memory and push.** The retention finding becomes `declined`, with what was asked, the
   link to the comment and the date. The memory file is committed again as the last commit.
   The agent pushes with a plain `git push` and removes the retention fix from the title
   and the description of the pull request.
6. **Waits once for CI,** which passes in six minutes, and ends with two draft replies for
   you to post. It posts nothing itself and does not ask for a new review.

The pull request now holds three fixes. The retention finding comes back only if the release
profile changes or Enji Guard rates it higher, and then as a question.

**Had a check failed because of the batch** right after the pull request was opened in
scenario 1, the agent would have said which check and proposed a change to that fix. After
your yes it would have made a new commit, shown you the diff, pushed after a second yes, and
waited once more. A check that fails on `main` as well, checks that never start, or checks
that wait for a maintainer's approval it only reports.

**Had two of the fixes needed a live database to prove**, in a repository whose rules ask for
integration tests, the agent would have said so at the second stop and opened the pull
request as a draft with that in its first line. CI or a reviewer then runs the missing
tests before anyone merges.
