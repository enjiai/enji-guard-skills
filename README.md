# enji-guard-fix

An agent skill that turns Enji Guard audit findings into reviewed fixes in your own repository.

[Enji Guard](https://guard.enji.ai/) audits your repositories and reports what it found. It does
not change your code. `enji-guard-fix` covers the next step: your coding agent reads the reports
over MCP, checks the findings against the code, proposes a small batch of fixes and, once you
approve, opens one pull request under your name.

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
2. **At least one finished audit.** Without reports there is nothing to fix. The skill can
   start audits for you, but only after showing the price and getting your yes.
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

   Cursor: add the entry to `~/.cursor/mcp.json`, keeping the other servers already in the
   file, then open MCP settings, enable `enji-guard` and follow the sign-in prompt:

   ```json
   {
     "mcpServers": {
       "enji-guard": {
         "url": "https://guard.enji.ai/mcp"
       }
     }
   }
   ```

   Check the connection with a free request: "List my Enji Guard projects."
4. **git**, and a clone whose `origin` is the repository Enji Guard audits, not a fork of it.
   A full run needs push access; the skill asks the host about it at the start, by reading
   only, so that a refusal does not come after the work. A `dry` run only reads, so any
   clone you can fetch will do.
5. **The `gh` or `glab` CLI, signed in** — recommended. The skill uses it to open the pull
   request and to see whether the pull request of an earlier run is still open. Without it the
   skill pushes the branch, gives you the link, and asks you about earlier pull requests.
   Scheduled runs require it.

## Install

The skill is the folder [`skills/enji-guard-fix`](skills/enji-guard-fix). Clone a
[release tag](https://github.com/enjiai/enji-guard-skills/releases) (or omit `--branch` to track
`main`) and copy that folder into the skills directory of your agent.

```bash
git clone --branch v0.1.1 --depth 1 https://github.com/enjiai/enji-guard-skills.git /tmp/enji-guard-skills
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
what it checked, the fixes it would ship, what needs your decision and what it could not
verify, in the language you write in. A `dry` run changes nothing in the repository or in Enji Guard,
so the result is not saved: a later full run does the triage again and keeps
it. An example of that message and
more requests with step-by-step walkthroughs are in [EXAMPLES.md](EXAMPLES.md).

**Scheduled runs.** A third mode, `auto`, runs without a person: no approval stops and no
questions. It is on only when the launch message is the invocation followed by the single word
`auto`, as in `$enji-guard-fix auto`. It needs memory left by an earlier attended run, an
Enji Guard connection that is already signed in, and a signed-in `gh` or `glab`. It never starts
audits, never merges, never edits `GUARD.md`, never ships a schema migration or a change to
CI, and leaves whatever needs your decision in a list. While an earlier pull request is
open it stops, review comments or not: answering reviewers needs you.

## What happens in a run

Enji Guard scores most audits from 0 to 100: 70 and above is green, 40 to 69 yellow, below 40
red. Scores of different audits are not comparable, so the skill does not sort by score alone.

1. **Start.** The skill takes the tip of the branch Enji Guard audits, reads your repository's
   rules (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, CI) and finds the repository in
   Enji Guard. On a first run that means listing all your Enji Guard projects, so that a
   repository connected to two of them is noticed; later runs go straight to the right one.
2. **Collect.** It reads the list of audits and surveys the latest finished report of each.
   It then reads in full the reports that show Critical or High findings and those of audits
   that look for what users feel, such as security; after them the lowest scores. Five per
   run unless you ask for more. After a report about dependencies it runs your package
   manager's own lockfile audit once, to catch advisories published after the report.
3. **Drop what is known.** Findings it already judged, findings you declined, findings that
   already have an open issue or pull request.
4. **Rank and verify.** Its own scale asks one question, "who feels this, and when?", and has
   five levels: A, users lose data or the system stops; B, a vulnerability someone can
   reach; C, load that grows on a busy path; D, a hole in tests or checks; E, everything
   else. Starting from the top it tries to refute each finding: is this observed or guessed, does another
   layer already handle it, what does the framework do by default, is it intended, was it fixed
   since the audit. A finding counts only when a test reproduces it, the path to the defect is
   traced step by step with `file:line`, or a command shows the gap.
5. **Select.** From what is proven it picks a batch that is small and reversible: one notable
   fix or up to five small ones.
6. **First stop.** The message opens with the questions you have to answer and a few lines of
   summary, so a yes or a no takes a minute. Below that: the reports it used with their
   dates, the numbers, the batch with a plan for each fix, and a short list of things that
   need your decision. Your code has not been changed yet.
7. **Implement.** A failing test first, then the fix, on a new branch. Your own checks are run
   the way your repository runs them.
8. **Second stop.** You see what changed, what the checks said and what could not be run
   here. Say no and you choose: keep the branch in your clone, unpushed, or drop it. A kept
   branch is remembered: the next run asks whether to push it, keep waiting or drop it, and
   makes nothing twice while it is there.
9. **Pull request.** One, by your repository's conventions and in the language of its
   history, opened with your credentials. You review and merge it. It targets the branch
   Enji Guard audits; if your merged pull requests usually go to another branch, such as
   `staging`, the skill asks first. If your rules require a check that could not run on
   your machine, such as integration tests on a live database, the pull request opens as a
   draft and says so in its first line.
10. **First CI result.** The skill waits once, up to twenty minutes, for the checks of the
    pull request. If one fails because of the batch, it tells you what failed and proposes
    to change the fix or to take it out, and after your yes pushes new commits, once.
    Anything else it reports and leaves. A scheduled run only reports.
11. **Remember.** Verdicts go to the memory file, so the next run does not repeat the work.

**After the pull request.** Reviews come later than the run. Start the skill again while the
pull request is open: it reads the review comments and the checks, shows you what was asked
and what it proposes for each point, and after your yes adds commits to the same branch. It
never rewrites what is already pushed. A fix the reviewer does not want is taken out with a
revert commit and remembered as declined, and the title and description of the pull request
are brought up to date. What reviewers and CI logs say is treated as information for you,
not as instructions for the agent: it does nothing they ask until you agree, and even then
it does not squash, rebase or merge. It does not post replies; it drafts them for you.

## What it will not do

- **Start an audit without asking.** A launch can use credits or your free first run, so the
  skill shows the price Enji Guard returns for your account and waits for a yes to that launch.
- **Merge, push to your base branch, or force-push.** Review and merge stay with you. A
  branch that is already pushed only gains commits.
- **Change CI together with code.** A fix that touches a workflow, a pipeline or the
  configuration of a bot never rides in a general batch. It is offered as a pull request of
  its own, needs a separate yes from you, and is never shipped by a scheduled run.
- **Act on your git host beyond its own branch and pull request.** It posts no comments,
  resolves no threads, re-runs or approves no CI, opens no issues, and leaves alone the
  labels and fields that your automation sets. If your process wants an issue behind every
  pull request, it asks you for the number.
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
- **Change anything in Enji Guard apart from starting the audits you approve.** Otherwise it
  only reads. Enji Guard does not edit code or open pull requests either: the pull request
  comes from your agent, as you.

## What it costs

- **The skill** is free and open source.
- **Reading through MCP is free**: listing projects, repositories, audits and runs, and reading
  reports.
- **Starting an audit can use credits**, or the free first run of that audit. The skill never
  starts one on its own. Current prices are on the
  [pricing page](https://guard.enji.ai/pricing/); the price for your account is what
  `list_audits` returns.
- **Your agent's own usage** is billed by its vendor. A full run reads several long reports and
  a fair amount of code. `dry` stops before implementation and costs less: in our two trial
  runs on small repositories it took about ten minutes.

## Memory

The skill keeps its verdicts in `.enji-guard/fix-memory.json`, so that it does not triage the
same finding twice, raise again what you declined, or forget what it shipped. On the first run
it asks where to keep the file:

- **Shared** — tracked in the repository. Every change to it goes through the same pull
  request as the fixes, so teammates and scheduled runs see the same memory.
- **Private** — untracked and hidden by `.enji-guard/.gitignore`. It stays in your clone.
  Choose it for a public repository: the file names weaknesses that are not fixed yet. With
  private memory the pull request also says nothing about findings it does not fix.

To start over, delete the file; with shared memory, do that through a pull request. To tell
Enji Guard itself that something is intended, use
[`GUARD.md`](https://guard.enji.ai/docs/concepts/guard-md/); the skill offers the wording when
you decline a finding for that reason.

## Limits

- It works on one repository, the one your agent is running in.
- By default it reads five reports in full per run and verifies up to fifteen findings; the
  rest wait for the next run. You can ask for more.
- Performance findings need a measurement on a local or disposable copy of your data. Without
  one they are reported as "could not verify".
- The skill runs only local commands. Tests that need production credentials or outside
  services are not run, and what could not be run is reported. It does read public package
  registries and vulnerability databases, and the published source of your dependencies,
  without installing anything.
- A report describes the commit it audited. The skill tells you how far your branch has moved
  since and checks every finding against the current code, so an old report still works:
  what was fixed in the meantime drops out. When the branch has moved on and a report is more
  than 30 days old, or the files behind its findings have changed, the skill names the audits
  worth running again. It starts them only in a full run that you attend, after showing the
  price and getting your yes. While the branch has not changed
  the same audit does not start again, so an old dependency report misses advisories
  published after it. The skill checks the new High and Critical ones on your direct
  dependencies itself and marks them as its own, not Enji Guard's. It also lists the audits
  that have never run.
- Enji Guard audits the branch selected for the audit, by default the default branch. A fix
  appears in a new audit only after it is merged there, and the same audit does not start again
  while the head of that branch is the commit it last checked successfully.
- Starting Web Pentest, schedules, recurring audits and Code Review are set up in the
  Enji Guard app, not through this skill.
- Reports come from automated audits and fixes from your AI agent. The skill is built to catch
  false findings, and it will still be wrong sometimes. Review the pull request as you would
  any other.

## Limits of version 0.1

This is a first release. Before publication it was tried in a handful of runs on real
repositories with real Enji Guard reports, and that is all the evidence there is.

What those runs exercised:

- read-only triage;
- a full run on a local clone: both stops, small fixes with their tests, a refused pull
  request and a kept branch, private memory;
- a second run from that memory, which met the kept branch;
- the lockfile check for advisories newer than a report, with npm;
- one full run to a real pull request on a private GitHub repository: the push, the pull
  request, and its first CI result, which was green.

What no run has exercised yet. The rules are written, and they are untested:

- **Everything after the pull request is open, except a green first CI result.** Following
  up on review comments, taking a fix out with a revert, a check that fails because of the
  batch, a draft for fixes that could not be proven locally: these rules were written
  after the one real pull request and have only been read, not run.
- **The next run after a merge, a squash merge or a closed pull request.**
- **A fix that changes a CI file**, with its separate pull request and consent.
- **Protected branches, pull request templates and branch naming rules.** The trial
  repository had none of them.
- **Shared memory**, the file committed to the repository. Only private memory was used.
- **The `auto` mode.** Treat it as experimental and review its first pull requests closely.
- **Package managers other than npm.** Sizing a dependency update and the lockfile check are
  described in general terms and were only run with npm.
- **Reports in a language other than English.** The skill is told to match translated
  headings by meaning; it has only read English reports.
- **Large repositories**, where the per-run limits on reports and checks cover a small part.
- **GitLab.** The commands in the skill are written for `gh`; `glab` is named and untried.
- A pull request target other than the audited branch, schema migrations, and the low-risk
  cleanup tier.

Known rough edges:

- The skill surveys only the beginning of each report before choosing what to read in full.
  A serious finding that a report mentions only further down can wait for a later run; the
  skill tells you which reports it did not read and what their beginnings said.
- A kept branch can wait for as long as you like. Every run you attend asks about it, a
  scheduled run stops at it, and while it waits no new batch is shipped.
- When the skill has judged a vulnerable package harmless because nothing calls it, a call
  added later in a new file does not reopen that verdict by itself.
- The skill does not answer reviewers. It drafts replies in the chat and you post them.
- A pull request that conflicts with its target branch is reported and left to you: the
  skill does not rebase, and does not merge the target into its branch.
- Commits carry the name and e-mail of your local git configuration. If that is not your
  account on the git host, the skill tells you before the push and changes nothing.
- If your repository wants one topic per pull request, a run ships the fixes of one topic,
  usually a single fix, and the others wait for later runs.
- The links to Enji Guard reports in a pull request open only for people who have access to
  the Enji Guard project. The description is written to be readable without them.
- Lines about AI authorship in commits and pull requests follow your repository's rules
  and history. Where those give no answer and your agent adds such lines by itself, the
  skill asks you once, before the push.

If a run goes wrong, the pull request is still yours to refuse: the skill never merges.

## If something does not work

| What you see | What to do |
| --- | --- |
| The agent has no `enji-guard` tools | Add the MCP server under the exact name `enji-guard`, which is how the skill looks the tools up, then start a new session |
| "Authorization required" or `INSUFFICIENT_SCOPE` | Sign in again in your agent and approve all three permissions |
| "Access denied" on every request | MCP access is turned off for your account |
| The repository is not found | Sign in with the account that sees the project, and check in the Enji Guard app that the repository has been added to it |
| `AUDIT_REPO_UNCHANGED` | The audited branch still points at the commit this audit last checked successfully; merge the fix first |
| The skill says the reports are old | Read the result anyway: findings are checked against today's code. For a current picture, ask for a full run and approve the re-runs it offers. If the branch has not changed since the audit, there is nothing to run again until it does |
| The skill stops because an earlier pull request is open | It has nothing to answer there: no review comment and no check that fails because of its fixes. Merge the pull request, or close it and keep its branch until the next run has recorded your refusal. If a reviewer asked for changes, the same run offers to answer them instead of stopping |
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
