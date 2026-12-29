# enji-guard-skills

Public open-source repository of coding-agent skills for [Enji Guard](https://guard.enji.ai/).
Everything in this repository — files, commit messages, pull requests, tags and release notes —
is written in plain English and contains no internal identifiers, private repository names or
secrets.

## Layout and invariants

Each skill lives in `skills/<skill-name>/`:

- `SKILL.md` — Agent Skills entry point. Must start with valid YAML frontmatter (`name` matching
  the folder name, `description` up to 1,024 characters, `license: MIT`, `compatibility`, and
  `metadata.version` in `MAJOR.MINOR.PATCH` SemVer) and stay at or below **500 lines**.
- `LICENSE.txt` — kept byte-identical to root [`LICENSE`](LICENSE).
- `agents/openai.yaml` — display metadata (`display_name`, `short_description`, `default_prompt`).
- `references/*.md` — detailed procedures loaded by `SKILL.md`.

The repository root is also a Claude Code plugin: `.claude-plugin/plugin.json` (the plugin
`enji-guard`, with the MCP server declared inline) and `.claude-plugin/marketplace.json` (the
marketplace `enji-guard-skills`, whose only plugin has `source: "./"`). `version` in `plugin.json`
equals `metadata.version` of `skills/enji-guard-fix/SKILL.md`; bump both in the same pull request.
`claude plugin validate .` must pass.

The repository root is a Cursor plugin as well: `.cursor-plugin/plugin.json` (the plugin
`enji-guard`, with the MCP server declared inline and the logo in `assets/logo.png`). Cursor
finds `skills/` on its own. The server entry carries `auth.CLIENT_ID`, the address of the
OAuth client description published at `https://guard.enji.ai/oauth/cursor.json`; without it
Cursor cannot sign in, so keep it identical in the manifest and in the README. Its `version` equals `metadata.version` too; bump all three
together.

Facts about Enji Guard (the `https://guard.enji.ai/mcp` endpoint, the seven MCP tools, billing
modes, error codes and `GUARD.md` semantics) must match the live documentation at
`https://guard.enji.ai/docs/`.

## Checks before opening or merging a pull request

Run these checks on every change:

1. `SKILL.md` is at most 500 lines and its `description` is at most 1,024 characters.
2. `cmp -s LICENSE skills/enji-guard-fix/LICENSE.txt` succeeds.
3. Every relative Markdown link in `*.md` resolves to an existing file, and every prose
   cross-reference of the form `(file.md, "Section heading")` inside `skills/` matches an actual
   heading in that file.
4. Every external URL returns `200` (except `https://guard.enji.ai/mcp`, which answers `401`
   without OAuth).
5. The canonical Python formatter in `skills/enji-guard-fix/references/memory.md` formats the
   sample `.enji-guard/fix-memory.json` identically byte for byte, sorts disordered keys and
   `files`, fills omitted fields, and rejects `ready`/`needs-human`/`parked` records without
   `proof` or `declined` records without `note`.
6. Every `git` and `gh` command added or edited is valid syntax and respects the skill's safety
   rules (never touches the user's checkout, never runs `rm -rf` or `git worktree remove --force`,
   never force-pushes in user repositories, and merges there only the skill's own pull requests,
   only with the user's permission, as the skill's rules for merging say).

## Pull request and review workflow

1. Branch from `origin/main`. Never push directly to `main` or force-push a shared branch.
2. Bump `metadata.version` in `skills/<skill-name>/SKILL.md` and update the pinned `--branch vX.Y.Z`
   install command in `README.md` in the same pull request when the skill changes:
   - **patch** (`0.1.x`) — bug fixes, command fixes, edge-case hardening and clarifications;
   - **minor** (`0.x.0`) — new backwards-compatible capabilities or modes;
   - **major** (`x.0.0`) — incompatible memory-format or invocation changes.
3. Open a pull request in English summarizing what changed and how it was verified.
4. Self-review `git diff origin/main...HEAD` critically as a fresh reader — git and CLI edge
   cases, monorepos and containers, security boundaries, cross-file consistency and line limits.
   Fix every real defect in new commits, re-run the checks above, and repeat until a pass finds
   nothing to change.
5. Squash-merge the pull request into `main` (`gh pr merge <N> --squash --delete-branch`).

## Cutting a release

Every change to a skill shipped to `main` gets an annotated git tag and a GitHub Release right
after merge:

1. Fetch `origin/main` and confirm `HEAD` and `metadata.version` in `SKILL.md` match the target
   version `X.Y.Z`:

   ```bash
   git fetch origin main
   SHA=$(git rev-parse origin/main)
   ```

2. Create and push an annotated tag `vX.Y.Z` on that exact commit:

   ```bash
   git tag -a "vX.Y.Z" "$SHA" -m "enji-guard-fix vX.Y.Z"
   git push origin "vX.Y.Z"
   ```

3. Publish the GitHub Release from the verified tag with clear English release notes:

   ```bash
   gh release create "vX.Y.Z" \
     --verify-tag \
     --title "vX.Y.Z" \
     --notes-file <notes-file>
   ```

Never move or delete a published release tag. Ship follow-up fixes as the next patch version.
