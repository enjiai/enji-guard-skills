# enji-guard-fix

An agent skill that turns Enji Guard audit findings into reviewed fixes in your own repository.

[Enji Guard](https://guard.enji.ai/) audits your repositories and reports what it found. It does
not change your code. `enji-guard-fix` covers the next step. Over MCP your coding agent sees
which audits your repository needs and how fresh their reports are, and asks you once: which
reports it takes as they are, which audits it starts and what each costs. After that one yes
it works on its own: it starts the audits, takes each report as soon as it is ready, checks
the findings against the code and opens one pull request with a small batch of fixes under
your name.

After the one-time setup in the Enji Guard app you stay in your agent: connect Enji Guard over
MCP, then say "use enji-guard-fix and fix the most important findings".

## Who it is for

- Developers and tech leads who work with a coding agent (Claude Code, Codex, Cursor) and have
  a repository in Enji Guard.
- Teams that want findings handled in the normal flow of pull requests instead of triaging
  reports by hand.
- Anyone who has been burned by an agent that "fixes" whatever a scanner prints. This skill
  starts by trying to prove each finding wrong.

## What you need

1. **An Enji Guard account and a project with your repository connected.** See
   [Create your first project](https://guard.enji.ai/docs/getting-started/create-first-project/).
2. **No audit has to be run beforehand.** The skill picks the audits your repository needs
   and starts them after your one confirmation, which shows what each launch costs on your
   account. Where reports exist and are still good, it uses them.
3. **The Enji Guard MCP server connected to your agent.** The server is
   `https://guard.enji.ai/mcp`, the name is `enji-guard`, and sign-in happens in the browser.
   The steps below follow
   [Connect your agent to Enji Guard over MCP](https://guard.enji.ai/docs/getting-started/connect-agent-mcp/);
   if they ever differ, the documentation is right.

   Claude Code:

   ```bash
   claude mcp add --transport http --scope user enji-guard 'https://guard.enji.ai/mcp'
   claude mcp login enji-guard
   ```

   Codex opens the browser to sign in while it adds the server. Afterwards check that
   `enji-guard` is in the list and start a new Codex session:

   ```bash
   codex mcp add enji-guard --url 'https://guard.enji.ai/mcp' --oauth-client-registration dcr
   codex mcp list
   ```

   Cursor: the quickest way is the **Add to Cursor** link on the
   [Enji Guard MCP page](https://guard.enji.ai/mcp/). It opens Cursor with the server entry
   ready to confirm; then follow the sign-in prompt. To add the server by hand, add the entry
   to `~/.cursor/mcp.json`, keeping the other servers already in the file, then open MCP
   settings, enable `enji-guard` and follow the sign-in prompt:

   ```json
   {
     "mcpServers": {
       "enji-guard": {
         "url": "https://guard.enji.ai/mcp",
         "auth": {
           "CLIENT_ID": "https://guard.enji.ai/oauth/cursor.json"
         }
       }
     }
   }
   ```

   Keep the `auth` block: without it Cursor cannot sign in to Enji Guard.

   Check the connection with a free request: "List my Enji Guard projects."
4. **git**, and a clone whose `origin` is the repository Enji Guard audits, not a fork of it.
   A full run needs push access; the skill asks the host about it at the start, by reading
   only, so that a refusal does not come after the work. A `dry` run only reads, so any
   clone you can fetch will do.
5. **The `gh` or `glab` CLI, signed in** — recommended. The skill uses it to open the pull
   request and to see whether the pull request of an earlier run is still open. Without it the
   skill pushes the branch, gives you the link, and cannot see the state of earlier pull
   requests, so its confirmation names them for you to settle.
   Scheduled runs require it.

## Install

### Claude Code: as a plugin

The repository is a Claude Code plugin that bundles the skill and the connection to the
Enji Guard MCP server, so this one install replaces both the copy below and the
`claude mcp add` step above:

```bash
claude plugin marketplace add enjiai/enji-guard-skills
claude plugin install enji-guard@enji-guard-skills
```

Start a new session, run `/mcp`, pick the `enji-guard` server of the plugin and sign in in the
browser. The skill is then called `/enji-guard:enji-guard-fix`. The plugin is taken from `main`; update
it with `claude plugin update enji-guard@enji-guard-skills`. If you had already added
`enji-guard` with `claude mcp add`, remove one of the two with `claude mcp remove enji-guard`
or keep the manual server and skip the plugin, so the tools are not listed twice.

### Cursor: as a plugin

The repository is also a Cursor plugin that bundles the skill and the connection to the
Enji Guard MCP server, so it replaces both the copy below and the `~/.cursor/mcp.json` entry
above. Clone the repository into the folder Cursor reads local plugins from and reload the
window:

```bash
git clone https://github.com/enjiai/enji-guard-skills.git ~/.cursor/plugins/local/enji-guard
```

Open Customize, check that the plugin shows the `enji-guard-fix` skill and the `enji-guard`
MCP server, and follow the sign-in prompt of the server. If you had already added
`enji-guard` to `~/.cursor/mcp.json`, remove one of the two so the tools are not listed twice.

### Any agent: copy the folder

The skill is the folder [`skills/enji-guard-fix`](skills/enji-guard-fix). Clone a
[release tag](https://github.com/enjiai/enji-guard-skills/releases) (or omit `--branch` to track
`main`) and copy that folder into the skills directory of your agent.

```bash
git clone --branch v0.2.4 --depth 1 https://github.com/enjiai/enji-guard-skills.git /tmp/enji-guard-skills
```

| Agent | For you, in every project | For the team, inside one repository |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/enji-guard-fix` | `.claude/skills/enji-guard-fix` |
| Codex | `~/.agents/skills/enji-guard-fix` | `.agents/skills/enji-guard-fix` |
| Cursor | `~/.cursor/skills/enji-guard-fix` | `.agents/skills/enji-guard-fix` |

Claude Code, for you:

```bash
mkdir -p ~/.claude/skills
cp -R /tmp/enji-guard-skills/skills/enji-guard-fix ~/.claude/skills/
```

Codex, for you:

```bash
mkdir -p ~/.agents/skills
cp -R /tmp/enji-guard-skills/skills/enji-guard-fix ~/.agents/skills/
```

Cursor, for you:

```bash
mkdir -p ~/.cursor/skills
cp -R /tmp/enji-guard-skills/skills/enji-guard-fix ~/.cursor/skills/
```

For the team, run this in your repository and commit the result. Codex and Cursor read
`.agents/skills`; the relative link serves the same copy to Claude Code. Where symbolic links
are not available, as on some Windows setups, copy the folder into `.claude/skills` instead.

```bash
mkdir -p .agents/skills .claude/skills
cp -R /tmp/enji-guard-skills/skills/enji-guard-fix .agents/skills/
ln -s ../../.agents/skills/enji-guard-fix .claude/skills/enji-guard-fix
```

Keep the folder name `enji-guard-fix`: agents expect it to match the skill's name. If the skill
does not show up, start a new agent session. The installed version is `metadata.version` at the
top of `SKILL.md`; to update to a newer [release](https://github.com/enjiai/enji-guard-skills/releases),
delete `/tmp/enji-guard-skills` and the installed folder, then clone the new tag and copy again.
Going back from 0.2 to 0.1.x works, but 0.1.x drops the fields that 0.2 added to the memory
file the first time it writes it: `applies`, `why` and `pending` of every audit, and `merge`,
which holds your standing word on merging, so merging is off again.

## Run it

| Agent | Full run | Read-only triage |
| --- | --- | --- |
| Claude Code | `/enji-guard-fix` | `/enji-guard-fix dry` |
| Codex | `$enji-guard-fix` | `$enji-guard-fix dry` |
| Cursor | type `/` in Agent chat and pick `enji-guard-fix` | the same, and add `dry` to the message |

Plain words work in every agent:

> Use the enji-guard-fix skill and fix the most important Enji Guard findings in this repository.

Start with `dry`, or ask the skill "not to change anything", if you want to see what it would
do first. The result is one message in the chat: which reports it used and how old they are,
which audits a full run would start, what it checked, the fixes it would ship, what needs
your decision and what it could not verify, in the language you write in. A `dry` run changes
nothing in the repository or in Enji Guard, so the result is not saved: a later full run does
the triage again and keeps
it. An example of that message and
more requests with step-by-step walkthroughs are in [EXAMPLES.md](EXAMPLES.md).

**Scheduled runs.** A third mode, `auto`, runs without a person: no confirmation and no questions.
It is on only when the launch message is the invocation followed by the single word `auto`, as in
`$enji-guard-fix auto`. It needs memory left by an earlier attended run, an Enji Guard connection
that is already signed in, and a signed-in `gh` or `glab`. It never starts audits, never merges,
also when you have allowed merging in the runs you attend, never edits `GUARD.md`, never ships a
schema migration or a change to CI, and leaves whatever needs your decision in a list. It opens one pull request per run, also where your rules want one topic per pull request. While an
earlier pull request that carries shared memory is open, `auto` stops so the two do not conflict on
`.enji-guard/fix-memory.json`. With private memory in a persistent clone — or beside secondary topic
pull requests whose shared-memory pull request has already merged — open pull requests do not stop
it, and any with review comments wait for an attended run and are listed in its report.

## What happens in a run

Enji Guard scores most audits from 0 to 100: 70 and above is green, 40 to 69 yellow, below 40
red. Scores of different audits are not comparable, so the skill does not sort by score alone.

1. **Start.** The skill takes the tip of the branch Enji Guard audits, reads your repository's
   rules (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, CI) and finds the repository in
   Enji Guard. On a first run that means listing all your Enji Guard projects, so that a
   repository connected to two of them is noticed; later runs go straight to the right one.
   It asks your git host, by reading only, whether your account may push.
2. **Plan the audits.** It reads the list of audits and the history of runs, and decides
   which audits this repository needs from what the Enji Guard documentation says each
   audit examines and what the repository holds: no database, no database audit; no browser
   code, no frontend audit. For each needed audit it then takes one of three courses. A
   report that is still good is used as it is. An audit without a report is a candidate to
   start. An audit whose report is stale is a candidate to start again; "Limits" below says
   what stale means. Of the candidates it picks the ones whose reports would help most now.
   That is a judgment and not a fixed order: it weighs what the repository holds, where the
   work has been going, and what earlier runs found, fixed and were refused. A restart after
   a merged fix and an audit that never ran are weighed together.
3. **One confirmation.** One message, short enough for one screen: the reports it takes as
   they are, the audits it will start with a short reason for each, what they cost as
   Enji Guard returns it for your account, and what it does next. At most five launches per
   run unless you raise the number. Settings your yes accepts and decisions that are
   waiting are folded into one line; say "details" to see them. You answer yes, change the
   list, or say no. Until your answer nothing has been written, changed or started, and
   after it the run asks nothing more.
4. **Audits.** It starts the confirmed audits and does not wait for all of them. Work
   begins at once with what it already knows, and goes on report by report as each one is
   ready. It waits at most 20 minutes for every audit it is waiting for, so 100 minutes
   for five, checking no more often than every three minutes. If some are still running
   then, it tells you, finishes what it has, and the next run picks up the rest.
5. **Collect.** It surveys each report, then reads in full, one at a time: first the new
   report of an audit whose findings it fixed before, then the reports of the audits it has
   just started, then the others, in each group starting with those that show Critical or
   High findings and those of audits that look for what users feel, such as security, and
   after them the lowest scores. Five per run unless you ask for more. After a report about
   dependencies it runs your package manager's own lockfile audit once, to catch advisories
   published after the report.
6. **Drop what is known.** Findings it already judged, findings you declined, findings that
   already have an open issue or pull request.
7. **Rank and verify.** Its own scale asks one question, "who feels this, and when?", and has
   five levels: A, users lose data or the system stops; B, a vulnerability someone can
   reach; C, load that grows on a busy path; D, a hole in tests or checks; E, everything
   else. Starting from the top it tries to refute each finding: is this observed or guessed, does another
   layer already handle it, what does the framework do by default, is it intended, was it fixed
   since the audit. A finding counts only when a test reproduces it, the path to the defect is
   traced step by step with `file:line`, or a command shows the gap.
8. **Select.** From what is proven it picks a batch that is small and reversible: one notable fix
   or up to five small ones. The first report that yields a fix sets the kind of batch; fixes from
   later reports join while they still fit. Where your repository's rules want one topic per pull
   request, each topic is a batch of its own, and a run ships up to three. One of the three is kept
   for a finding rated Critical or High from the reports of this run, so that fixes left ready by
   earlier runs do not take every place before a report is read; if the reports bring none, the
   place goes to the fixes that waited.
9. **Implement.** A failing test first, then the fix, on a new branch in a worktree of its
   own. Your own checks are run the way your repository runs them. A fix that turns one of
   them red leaves the batch: no branch that the batch made red is pushed.
10. **Pull request.** One, by your repository's conventions and in the language of its history,
    opened with your credentials; up to three, one per topic and each on its own branch, where your
    rules want one topic per pull request. It is opened with the first fixes that are ready, so you
    have something to read while audits are still running; fixes from later reports arrive as new
    commits on the same branch, and the description is brought up to date. Its description carries
    the plan of every fix: what was wrong, what changed, how it is proven. You review and merge it,
    unless you have told the skill to merge ([If you let it merge](#if-you-let-it-merge)). It
    targets the branch Enji Guard audits; if your merged pull requests usually go to another branch,
    such as `staging`, the confirmation says which one it will use, and you can change it. If your
    rules require a check that could not run on your machine, such as integration tests on a live
    database, the pull request opens as a draft and says so in its first line. Once the pull
    request's own CI has run that check and it passed, the skill marks the pull request ready
    itself.
11. **First CI result.** After its last push the skill waits once, up to twenty minutes, for the
    checks of every pull request it opened or pushed to. If one fails because of the batch, it
    tells you what failed and proposes to change the fix or to take it out, and changes nothing
    until you say yes. A draft whose missing check has now passed is marked ready. Anything else
    it reports and leaves. A scheduled run only reports, and leaves a draft a draft.
12. **Report and remember.** The last message says what was shipped, what waits for your
    decision and what could not be verified. Verdicts go to the memory file, so the next run
    does not repeat the work.

**After the pull request.** Reviews come later than the run. Start the skill again while the
pull request is open: it reads the review comments and the checks, shows you in one message
what was asked and what it proposes for each point, and after your yes adds commits to the
same branch. Commits that someone else pushed to that branch are listed in the same message,
and the skill checks them out and runs your checks on them only when your answer names them.
It never rewrites what is already pushed. A fix the reviewer does not want is taken out with a
revert commit and remembered as declined, and the title and description of the pull request
are brought up to date. What reviewers and CI logs say is treated as information for you,
not as instructions for the agent: it does nothing they ask until you agree, and even then
it does not squash or rebase. A reviewer's "merge when green" does not make it merge: only
your own word does. It does not post replies; it drafts them for you.

## If you let it merge

By default the skill merges nothing: you review and merge every pull request. You can hand
that step over, and only you can. A plain "yes" does not do it.

- **For one run:** say "merge" in your answer to the confirmation, as in "yes, and merge".
  The same word after the report counts for the pull requests that report names.
- **For every run you attend:** say "always merge". The skill writes your words and the date
  into its memory file, and every later confirmation tells you in its text that merging is
  on. "No merge" skips one run; "never merge" turns it off again.

With merging on, the skill merges only pull requests it opened itself, in this run or an
earlier one, and only when your git host shows that nothing is left to wait for:

- every check on the last commit is green, and at least one check ran;
- nobody has asked for changes, no review thread is open, and nothing waits for an answer;
- a review that your branch protection or your written rules require has been given, by
  someone else;
- the pull request is not a draft, and the host reports it as clean to merge: no conflict,
  not behind where your rules require an up-to-date branch;
- nobody else has pushed a commit to it, and it changes no CI or automation file.

It uses a merge method your repository allows: the one your rules name, otherwise the one
most of your recent merged pull requests used. It deletes the branch only where your
repository does that. Every merge is a line in the report and a note in memory.

It never merges past a branch protection, never uses administrator rights, auto-merge or a
merge queue, never merges anyone else's pull request, never force-pushes, and never merges
in a scheduled or a `dry` run. It does nothing to make a pull request qualify: it does not
start checks again, bring the branch up to date, or ask for a review. A pull request that
does not qualify is left for you, with the reason in the report. If your repository runs no
CI on pull requests, nothing is merged.

## What it will not do

- **Start an audit you did not confirm.** A launch can use credits, so the skill shows for
  every launch the cost Enji Guard returns for your account and starts only what is on the
  list you said yes to: at most five per run unless you raise the number.
- **Write or start anything before your yes.** Up to the confirmation the skill only reads.
- **Merge unless you said so, push to your base branch, or force-push.** Review and merge
  stay with you by default. If you allow merging, the skill merges only its own pull
  requests, and only what your git host shows green, reviewed where you require a review,
  and unquestioned ([If you let it merge](#if-you-let-it-merge)). A branch that is already
  pushed only gains commits.
- **Change CI together with code.** A fix that touches a workflow, a pipeline or the
  configuration of a bot never rides in a general batch. The run that finds it shows it to
  you as a decision, with its files and its plan. It ships only as a pull request of its
  own, in a later run, after you name it in that run's confirmation, and is never shipped
  by a scheduled run.
- **Act on your git host beyond its own branch and pull request.** It posts no comments,
  resolves no threads, re-runs or approves no CI, opens no issues, and leaves alone the
  labels and fields that your automation sets. If your process wants an issue behind every
  pull request, the confirmation says so: give it the number, or the pull request opens
  without one and says that.
- **Touch your checkout.** It works in a git worktree of its own, next to your repository, so
  whatever you have open or uncommitted stays as it is.
- **Rewrite existing tests until they pass.** A test that pins the questionable behaviour means
  the fix changes behaviour, and that is your decision.
- **Take on large or behaviour-changing fixes on its own.** They come to you as a list with
  options and a recommendation. With your yes it implements the ones that are still small.
  A dependency update counts as large when it moves more than ten packages that ship at run
  time, crosses a major version, or touches code that none of your tests runs.
- **Act on what it could not prove.** Unproven findings are reported as such, with what is
  missing.
- **Invent work.** "Nothing to ship" is a normal result.
- **Change anything in Enji Guard apart from starting the audits you confirmed.** Otherwise it
  only reads. Enji Guard does not edit code or open pull requests either: the pull request
  comes from your agent, as you.

## What it costs

- **The skill** is free and open source.
- **Reading through MCP is free**: listing projects, repositories, audits and runs, and reading
  reports.
- **Starting an audit can use credits.** The skill starts only the launches you confirmed,
  after showing for each the cost Enji Guard returns for your account, and at most five per
  run unless you raise the number. Current prices are on the
  [pricing page](https://guard.enji.ai/pricing/); the cost for your account is what
  `list_audits` returns.
- **Your agent's own usage** is billed by its vendor. A full run reads several long reports and
  a fair amount of code, and when it starts audits it stays in the session until they are
  done, up to 20 minutes per audit by default. `dry` stops before implementation and costs less: in our two trial runs on
  small repositories it took about ten minutes.

## Memory

The skill keeps its verdicts in `.enji-guard/fix-memory.json`, so that it does not triage the
same finding twice, raise again what you declined, or forget what it shipped. The file also
remembers which audits your repository needs, which ones you removed from the list or added to
it, and, if you asked for that, your standing word that it may merge its own pull requests. On
the first run the confirmation says where the file will be kept, with a recommendation, and you
can change that in your answer:

- **Shared** — tracked in the repository. Every change to it goes through the same pull
  request as the fixes, so teammates and scheduled runs see the same memory. Where a formatter
  that your checks run covers JSON, the skill also adds the file to that formatter's ignore
  list, so the file keeps its one-record-per-line layout.
- **Private** — untracked and hidden by `.enji-guard/.gitignore`. It stays in your clone.
  Choose it for a public repository: the file names weaknesses that are not fixed yet. With
  private memory the pull request also says nothing about findings it does not fix.

In a public repository the skill recommends private memory, and a plain yes keeps it so. You can
still choose shared memory there; then every confirmation says, in plain view, that anyone can
read the unfixed weaknesses in the file and that git history keeps them. The same warning appears
if a repository with shared memory becomes public. A scheduled run puts it first in its report.

To start over, delete the file; with shared memory, do that through a pull request. To tell
Enji Guard itself that something is intended, use
[`GUARD.md`](https://guard.enji.ai/docs/concepts/guard-md/); the skill offers the wording when
you decline a finding for that reason.

## Limits

- It works on one repository, the one your agent is running in.
- By default it starts at most five audits per run, reads five reports in full and verifies
  up to fifteen findings; the rest wait for the next run. You can ask for more.
- It decides which audits a repository needs from the audit's page in the
  [Enji Guard documentation](https://guard.enji.ai/docs/audits/overview/), its earlier
  reports and what it finds in the repository. An audit it cannot place is not started on
  its own judgment: the confirmation counts it, "details" names it, and you can add it.
- A fix for a vulnerability that someone can reach is pushed like any other fix, in a
  private and in a public repository. Until you merge the pull request, its branch shows
  where the weakness is to everyone who can read the repository.
- Performance findings need a measurement on a local or disposable copy of your data. Without
  one they are reported as "could not verify".
- The skill runs only local commands. Tests that need production credentials or outside
  services are not run, and what could not be run is reported. It does read public package
  registries and vulnerability databases, and the published source of your dependencies,
  without installing anything.
- A report describes the commit it audited. The skill tells you how far your branch has moved
  since and checks every finding against the current code, so an old report still works:
  what was fixed in the meantime drops out. It puts an audit on the list to start again only
  when the branch has moved on and one of three things holds: a fix for one of its findings
  was merged after the report; a third or more of the files its findings point to have
  changed, or one of the few files the audit is about, such as the lockfile or the CI
  definitions; or the report is more than 30 days old. It starts audits only in a full run
  that you attend, after your confirmation. While the branch has not changed
  the same audit does not start again, so an old dependency report misses advisories
  published after it. The skill checks the new High and Critical ones on your direct
  dependencies itself and marks them as its own, not Enji Guard's. It also lists the audits
  that have never run and the ones it left out, with the reason.
- Enji Guard audits the branch selected for the audit, by default the default branch. A fix
  appears in a new audit only after it is merged there, and the same audit does not start again
  while the head of that branch is the commit it last checked successfully.
- Starting Web Pentest, schedules, recurring audits and Code Review are set up in the
  Enji Guard app, not through this skill.
- Reports come from automated audits and fixes from your AI agent. The skill is built to catch
  false findings, and it can still be wrong. Review the pull request as you would
  any other.

## Limits of version 0.2

This is an early release. Version 0.1 was tried, before publication, in a handful of runs on
real repositories with real Enji Guard reports, and that is all the evidence there is.
Version 0.2 changes how a run talks to you — one confirmation in place of two approval
stops, and audits chosen and started by the skill — and that form has been run in full
twice, on one repository.

What the runs of version 0.1 exercised, with its two approval stops:

- read-only triage;
- a full run on a local clone: both stops, small fixes with their tests, a refused pull
  request and a kept branch, private memory;
- a second run from that memory, which met the kept branch;
- the lockfile check for advisories newer than a report, with npm;
- one full run to a real pull request on a private GitHub repository: the push, the pull
  request, and its first CI result, which was green.

What version 0.2 added, and how far it was tried:

- **The start of a run, up to the confirmation message,** was tried once on a real
  repository, by reading only: the choice of audits, the freshness of the reports, the
  launch list with its costs.
- **One full run went from a yes to a pull request with no stop in between,** on a private
  GitHub repository: the one-screen confirmation, five audits started from the skill, the
  reports taken as each arrived, and a pull request opened sixteen minutes after the
  launches while four audits were still running. The five audits took from 12 to 25 minutes
  each. The first CI result was red, for a test the fix does not touch.
- **That run opened only two of the five reports it had started.** The second report used up
  the verifications, and the other three were only surveyed. The rule that gives every
  report a share was written after it. A second run, with no new launches, then read four
  waiting reports in full under that rule: two, two, one and three verifications, eight of
  the fifteen.
- **No later report has added a commit to an open pull request yet.** In the first run the
  fixes proven later belonged to another topic, and the repository wants one topic per pull
  request. In the second, the skill still kept at most three of its pull requests open, and
  that number was reached before the reports were read; the limit is gone since. Both times
  those fixes wait for the next run.
- **Several topics were tried once.** The repository wants one topic per pull request, and a
  pull request of the run before was still open with nothing to answer. The second run went
  on beside it and opened two more, one per topic, each from its own branch. All three
  change the same source file in different places and merge in any order. Both opened as
  drafts, because their integration tests need a database the machine did not have. CI then
  ran those tests and they passed in both. One first result was green; the other was red for
  a browser scenario that neither fix touches.
- **The numbers are first values, not measured ones:** a third of the files and 30 days for
  a stale report, five launches per run, 20 minutes of waiting per audit, fifteen
  verifications per run.
- **The choice of audits rests on little.** Enji Guard's catalog gives the skill a title for
  each audit and no description, so it reads the audit's page in the documentation and
  earlier reports. No page names the audit's key in the catalog, so the skill matches pages
  by title.

What no run has exercised yet. The rules are written, and they are untested:

- **Everything after the pull request is open, except its first CI result**, met twice green
  and twice red for a reason outside the batch, and a draft for fixes that could not be
  proven locally, opened twice. Following up on review comments, taking a fix out with a
  revert and a check that fails because of the batch: these rules have only been read, not
  run.
- **Merging by the skill.** No run has merged a pull request. The conditions and the
  queries behind them were read against real pull requests of the trial repository; the
  merge itself, the choice of the method and the deletion of a branch were never made.
- **Marking a draft ready.** In both drafts of the second run CI ran the missing tests and
  they passed. The rule that the skill then takes the draft off itself was written
  afterwards and has not run.
- **A run beside open pull requests, as it is now:** more than three open at once, a
  repository without a rule about topics, and a report that brings back a finding whose
  fix still waits in an open pull request.
- **The place held for a serious finding** of the run's own reports, where a run has three.
- **The next run after a squash merge or a closed pull request.** A plain merge was met
  twice.
- **A fix that changes a CI file**, with its separate pull request and consent.
- **Several topics beyond what the second run met:** a third pull request in one run, and a
  fix held back because its branch would not merge cleanly with another open pull request.
- **Protected branches, pull request templates and branch naming rules.** The trial
  repository had none of them.
- **Shared memory**, the file committed to the repository. Only private memory was used, so
  the rule that the first of several branches alone carries the memory file is untested too.
- **The edge cases that version 0.1.1 hardened, as they sit in the new flow:** a report that
  names another audited branch than expected, a clone that holds a single branch, a tracked
  memory file next to a local `.enji-guard/.gitignore`, commits by someone else on the pull
  request's branch, a repository with several lockfiles.
- **The `auto` mode.** Treat it as experimental and review its first pull requests closely.
- **Package managers other than npm.** Sizing a dependency update and the lockfile check are
  described in general terms and were only run with npm.
- **Reports in a language other than English or Russian.** The skill is told to match
  translated headings by meaning; it has read reports in those two languages only.
- **Large repositories**, where the per-run limits on reports and checks cover a small part.
- **GitLab.** The commands in the skill are written for `gh`; `glab` is named and untried.
- A pull request target other than the audited branch, schema migrations, and the low-risk
  cleanup tier.

Known rough edges:

- The skill surveys only the beginning of each report before choosing what to read in full.
  A serious finding that a report mentions only further down can wait for a later run; the
  skill tells you which reports it did not read and what their beginnings said.
- A branch that could not be pushed stays in your clone and can wait for as long as you
  like. Every run you attend names it in its confirmation, a scheduled run stops at it, and
  while it waits no new batch is shipped.
- Nothing stops the run between your yes and the pull request, so the pull request is where
  you judge the choice of fixes as well as the code. Its description is written for that.
- The pull request opens with the first fixes that are ready and may gain commits until the
  run ends; its first line says so while that is the case. A finding from a later report
  that does not fit the batch already pushed waits for the next run, even when it matters
  more.
- An answer you give to a decision after the report is recorded at once; the fix it unlocks
  is made by the next run.
- When the skill has judged a vulnerable package harmless because nothing calls it, a call
  added later in a new file does not reopen that verdict by itself.
- The skill does not answer reviewers. It drafts replies in the chat and you post them.
- With merging allowed, a pull request is merged on the checks your CI ran for it against
  the target as it was then. Two pull requests that are each green can still break
  together. The skill merges one at a time and reads the state again before each merge,
  but it does not wait for a new CI run in between.
- A standing word on merging acts only after a confirmation. A run that stops before it,
  as a run with shared memory does at an open pull request, merges nothing by itself: say
  "merge" in reply to that line, or merge the pull request yourself.
- A draft whose checks finish after its run has ended is marked ready only by a later run
  that you attend.
- A pull request that conflicts with its target branch is reported and left to you: the
  skill does not rebase, and does not merge the target into its branch.
- Commits carry the name and e-mail of your local git configuration. If that is not your
  account on the git host, the skill tells you before the push and changes nothing.
- A run opens one pull request, or up to three, one per topic, where your repository's rules want
  one topic per pull request; further topics wait for later runs. Pull requests of earlier runs that
  are still open do not count and do not stop a new run, so they pile up if nobody merges or closes
  them. Two of them may change the same file in different places: before a branch is pushed, git
  checks that it merges cleanly with each of the others. A fix that would conflict with one of them
  waits until that one is merged or closed, and a finding that an open pull request already fixes is
  not fixed again. One exception: with shared memory the memory file travels in one pull request,
  and no new batch is shipped while that one is open.
- The links to Enji Guard reports in a pull request open only for people who have access to
  the Enji Guard project. The description is written to be readable without them.
- Lines about AI authorship in commits and pull requests follow your repository's rules
  and history. Where those give no answer, your agent's own default stands, and the report
  tells you whether the lines are there.

If a run goes wrong, the pull request is still yours to refuse: the skill merges nothing
unless you have told it to.

## If something does not work

| What you see | What to do |
| --- | --- |
| The agent has no `enji-guard` tools | Add the MCP server under the exact name `enji-guard`, which is how the skill looks the tools up, then start a new session |
| "Authorization required" or `INSUFFICIENT_SCOPE` | Sign in again in your agent and approve all three permissions |
| "Access denied" on every request | MCP access is turned off for your account |
| The repository is not found | Sign in with the account that sees the project, and check in the Enji Guard app that the repository has been added to it |
| `AUDIT_REPO_UNCHANGED` | The audited branch still points at the commit this audit last checked successfully; merge the fix first |
| The skill says the reports are old | Read the result anyway: findings are checked against today's code. For a current picture, ask for a full run and confirm the launches it lists. If the branch has not changed since the audit, there is nothing to run again until it does |
| The skill left out an audit you want | Name it in your answer to the confirmation, or raise the limit: "yes, all" or "yes, up to 8" |
| Audits were still running when the skill stopped waiting | It finished the reports that were ready and remembered the rest. Start it again later: it reads the finished reports and does not start those audits a second time |
| The skill stops because an earlier pull request is open | That happens with shared memory only: the memory file travels in that pull request, and a second branch would conflict with it. Merge the pull request, or close it and keep its branch until the next run has recorded your refusal. If a reviewer asked for changes, an attended run offers to answer them instead of stopping. With private memory no run stops: it leaves the open pull request alone and works beside it, and a scheduled run lists the ones that wait for you |
| The skill says your account may not push | Ask for write access to the repository, or let the run go on to a branch that stays in your clone |
| The checks of the pull request did not start, or wait for approval | The skill reports that and waits no longer. Approve or start them yourself; the next run reads the result |

More codes are in the
[Enji Guard MCP tools reference](https://guard.enji.ai/docs/getting-started/mcp-tools/).

## Maintaining and releasing

Conventions for editing skills in this repository and publishing tagged GitHub Releases are in
[AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE). The license covers the text of this skill. It does not grant rights to the
Enji Guard name or logo beyond describing where the skill comes from.
