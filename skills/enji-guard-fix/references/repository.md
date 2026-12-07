# Working in the repository

Reference for [SKILL.md](../SKILL.md): the history the checks need, where the pull request
goes, which checks to run, how large a dependency update is, schema migrations, and the second
tier.

## History

Steps 4 and 5 read history. If `git rev-parse --is-shallow-repository` prints `true`, run
`git fetch --unshallow origin`; in `dry`, say that history is partial instead. A branch that is
missing locally, as in a single-branch clone, is fetched by name:
`git fetch origin <branch>:refs/remotes/origin/<branch>`.

## Where the pull request goes

The base branch is the one Enji Guard audits, and findings are verified against it. The pull
request normally targets it too. Some teams merge into another branch first, such as `staging`,
and a pull request straight into the base would bypass their flow.

In step 0, before a kept branch is settled, when `repository.target` is `null` and the
repository's own rules (read with `git show`) do not say where changes go, look at the last
twenty merged pull
requests (`gh pr list --state merged --limit 20 --json baseRefName`). If most of them went
to one branch other than the base, that branch is a candidate target.

- The confirmation states the target once, as a setting a yes accepts: "The pull request
  goes to `<other>`: <n> of your last 20 merged pull requests went there. `<base>` is the
  branch Enji Guard audits; say so to target it instead." Keep the outcome in
  `repository.target` as a branch name, the base's own name included; `null` means that no
  confirmation has settled it.
- `dry` names the candidate in the header and asks nothing. `auto` uses the target in memory,
  and without one the base.
- No host CLI, no merged pull requests, or no clear majority: the target is the base.

With a target other than the base:

- Create the fix branch from `origin/<target>`, not from the reviewed commit.
- Findings were verified on the base. If
  `git diff --quiet origin/<base> origin/<target> -- <files of the batch>` reports a
  difference, verify those findings again on the target; one that does not hold there
  leaves the batch.
- Enji Guard sees the fix when it reaches the base, not when the pull request is merged. Say
  so in the final report; an audit is started again only after that.
- Shared memory lands on the target first. Look for the file on both branches and use the one
  with the later `run`.

## Which checks to run

Step 8 runs the repository's own checks. Take the commands from what CI runs on a pull
request; if CI runs none, from the contributor documentation; then from the task runner, such
as a `Makefile` or package scripts.

- When a wrapper only puts a container or a remote service around a command — a `make` target
  that starts Docker, while CI calls the test runner directly — run the inner command, on the
  runtime version CI uses when it is installed.
- Never start a check that needs credentials or reaches a service outside this machine.
- A check that already fails on the reviewed commit is reported as failing before the batch.
  It does not block the batch, and it is not fixed along the way.
- In the report and in the pull request's description list what ran, with the results, and
  what did not run and why.
- **Not proven here.** The repository's rules can ask for a check that cannot run on this
  machine for the kind of change the batch makes: integration tests against a live
  database, a smoke test in containers. The fixes that check would cover are then not proven
  here, however good their unit tests with stand-ins are. They may still ship, in the open:
  name them in the report, and the pull request opens as a draft whose first line says
  which check is missing, so that CI or a person runs it before anyone merges
  (pull-request.md, "Before the push" and "The description"). The user can say in the
  confirmation that they want a ready pull request instead, or that they will start the
  service so that the check runs before the push. `auto` opens the draft. Once the pull
  request's own CI has run that check and passed it, the skill marks the pull request ready
  itself (pull-request.md, "A draft that CI has proven"). Where the rules ask for no such
  check, a failing-first scenario at unit level is proof enough.
  - The confirmation already names the required check that cannot run here, so the draft
    is no surprise.
  - Do not start a database, a container or another service on your own to make the check
    runnable. If the repository documents a disposable local one, name it in the
    confirmation and start it only when the answer says so.
  - If the rules want a new test of that kind to come with the change, write it the way its
    neighbours are written, and say in the report and in the description that it has
    never been run. The scenario at unit level must still fail before and pass after.

## Sizing a dependency update

Lines say nothing here: one changed line in a manifest can move a hundred packages in the
lockfile. Size the update by what it moves.

A move of the toolchain or runtime itself — a version file such as `.nvmrc`, an `engines`
field, a base image — is not a dependency update: it changes the environment of everyone who
builds or runs the project, so it fails gate 2 and step 6 gives it the outcome its harm calls for.

**Which update.** The narrowest one that takes the locked version out of the vulnerable
range: first moving only the package the finding names, by a patch release or an override,
and only then moving its parent. The narrowest update that works is the fix, whatever the
report suggests.

**How to measure.** A repository can have several manifests and lockfiles across
subdirectories: resolve and measure in the one that owns the dependency. Before the plan,
resolve the update without installing anything, and compare that lockfile before and after. Do
it in the worktree, or in `dry` in a temporary copy outside the repository taken from
`origin/<base>` with `git show`, preserving relative directory paths and including workspace
member manifests (such as `packages/*/package.json`, `pnpm-workspace.yaml` or workspace
`Cargo.toml` files) so workspace packages are not dropped from the lockfile; for npm,
`npm install --package-lock-only --ignore-scripts`. This is reading in the sense of "Run only
what is local": nothing in the repository changes.

1. Count the packages, once per name, whose locked version changes or that are added or
   removed, leaving out those the lockfile marks as development-only. Where the lockfile does
   not tell them apart, count them all.
2. Note the largest version jump among them. Below 1.0, a minor step counts as major.
3. Name the test of this repository that executes the code path through the direct
   dependency that brings them in. A build or a type check alone does not count.

**Size S** when all three hold: at most ten such packages; none crosses a major version;
there is such a test. Otherwise the update fails gate 1 on size, whatever the finding's
severity; a dependency update is never size M. An update that cannot be resolved here — no
tool, a private registry — has an unknown size and fails the same way. What follows is step 6
as usual:

- the finding's harm stands, or is neither traced nor refuted — `needs-human`. `note` gives
  the count, the largest jump and the path no test covers, and the options are to take the
  large update outside this skill or to accept the risk;
- the finding is hygiene — no fix is offered. Its line in the report says how large the
  update would be.

**Several updates.** Updates under one manifest are one fix: one commit, one revert, a record
per finding. Measure them together. If together they are not size S, take the most important
one that is size S alone; the others wait.

The plan of a size S update names the count, the largest jump and the test, so the user sees
what moves. The failing-first scenario is the advisory check itself: the locked version is
inside the vulnerable range before and outside it after, with the repository's checks still
green.

## Schema migrations

Gate 1 lets a migration through only if it is additive and cheap: a plain index, a nullable
column or one with a constant default, a new table. Nothing that rewrites, constrains, drops,
renames or retypes existing data, and no rebuild of a large table: a revert does not undo a
migration that failed halfway on production. Time it first on a copy with production-like
volume; no such copy, no migration. A fix with a migration is always the whole batch, and
`auto` never ships one.

## Second tier

Low-risk cleanups, taken only as SKILL.md, step 7, says: when the user asked for them,
because without that they would be invented work. Candidates are level E findings of
the latest reports: what users see first, then maintainability. Verify as in step 5; size S
only; gates 1 and 2 in full. In place of a failing-first scenario each fix needs something that
would catch a regression of the change itself:

- dead code — the checks are green before and after, and no test refers to it;
- appearance — a visual test or screenshots;
- a leaner path — a test comparing results with the old ones, plus a measurement.

Nothing to catch a regression: do not take the fix. A finding taken gets its key and record
then; until then it has none. Say in the plan, in the pull request and in the report that
the batch is second tier.
