# Contributing to RenderWeld

Thanks for helping. These rules apply in every RenderWeld repository that doesn't have its own CONTRIBUTING.md, and to everyone: maintainers, outside contributors and AI coding agents (ours and yours). A repository's own CONTRIBUTING.md and README add its setup steps and checks.

## 1. Before you start

- **Security problem?** Do not open an issue. Report it privately (see [SECURITY.md](SECURITY.md)).
- **Question?** See [SUPPORT.md](SUPPORT.md).
- **Every change starts with an issue.** Search first, then open one with the issue forms. For features, wait until a maintainer agrees on the approach (the `status: accepted` label or a comment) before writing code.
- **These repositories are public.** No plans, costs, prospects, secrets or customer data in issues, pull requests or code.
- **Be kind.** We follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## 2. Branches

Never commit to `main`. Changes reach it only through a reviewed, green pull request.

| Who | Branch name | Example |
| --- | --- | --- |
| People | `<type>/<issue-number>-<short-description>` | `fix/123-render-timeout` |
| AI agents | `<agent>/<short-description>` (`claude/`, `codex/`, `copilot/`, `cursor/`, `devin/`, `agent/`) | `claude/caption-presets` |
| Dependabot | `dependabot/…` | automatic |

`<type>` is one of `feat`, `fix`, `docs`, `chore`, `refactor`, `perf`, `test`, `ci`, `build`, `revert`, `security`, `hotfix` or `release`. Branches from forks may use any name.

## 3. Commits

- Small, focused commits with clear messages. We squash-merge, so the pull request title becomes the commit on `main`.
- Never commit secrets, keys, tokens, `.env` files, licence keys or personal data. Secret scanning with push protection blocks most of them; if one gets through, tell a maintainer at once so it can be rotated.

## 4. Pull requests

- Target `main`. Open it as a draft until your own checks pass.
- **Title:** a Conventional Commit, for example `fix(render): keep the first frame non-empty`. Add `!` for a breaking change.
- **Description:** fill in every section of the template: summary, linked issue (`Closes #123`), how it was tested, the checklist and AI assistance.
- One thing per pull request, under about 500 changed lines where possible.
- A bug fix includes a test that fails without the fix. Never delete, skip or weaken tests to make checks pass.
- Required checks must be green and the branch up to date with `main`.
- At least one approval from a code owner. New pushes dismiss earlier approvals, and all review conversations must be resolved.
- Squash merge only, by a maintainer.

**Maintainer-only files:** licence, notice, trademark, governance and CI files (`LICENSE*`, `NOTICE`, `*LICENSE*.md`, `TRADEMARK.md`, `CONTRIBUTING.md`, `AGENTS.md`, `CLAUDE.md`, `.github/`) are changed by maintainers only. If you think one needs to change, open an issue.

## 5. AI-assisted contributions

You may use AI tools. You are the author and fully accountable for what you submit.

- **Understand it.** If you can't explain what your change does and how it fits the system without AI help, don't open the pull request.
- **Disclose it** in the template's AI assistance section: the tool and model, the extent, and what you checked yourself.
- **Write the description and review replies yourself.** Don't paste raw model output into issues, pull requests or reviews.
- **No unattended agents.** Bots and agents may not open issues, pull requests or comments unless a maintainer approved that automation in advance.
- Security reports found with AI must say so, and you must verify them before sending.

## 6. Licence of contributions

RenderWeld is source-available under two licences: the PolyForm Noncommercial License 1.0.0 for everyone, and a paid RenderWeld Commercial License. To accept your contribution we need the right to offer it under both.

**Contributor licence agreement (in effect from 1 December 2026):** by opening a pull request you confirm that:

- you wrote the contribution, or have the right to submit it;
- you grant Jagodana LLC a perpetual, worldwide, non-exclusive, royalty-free, irrevocable licence to use, modify, sublicense and distribute your contribution under any licence, including the PolyForm Noncommercial License and the RenderWeld Commercial License;
- you grant a patent licence for any of your patent claims that your contribution necessarily infringes;
- you keep the copyright in your contribution.

Until a signed contributor licence agreement is in place, we do not merge code from outside contributors. The name "RenderWeld" and its logo are not licensed (see [TRADEMARK.md](TRADEMARK.md)).

## 7. What happens to a pull request that doesn't follow these rules

A maintainer or the repository's policy check asks for the fixes. Pull requests left without a fix for 14 days may be closed, and can be reopened at any time.
