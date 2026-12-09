# Commit messages and PR titles

PRs are squash-merged: PR title = commit subject, PR body = commit message.
Every commit goes into the changelog, which is delivered to customers.
A required PR check rejects PRs that break these rules.
Do not edit the text in the "Squash and merge" dialog.

## Format

    <type>(<scope>)<!>: <subject>

    <body: what and why, optional>

    BREAKING CHANGE: <what breaks and what to do>      # only with !
    Change-Type: improvement                           # optional, only on feat
    CVE: <ID> <CVSS>                                   # one line per CVE fixed
    Jira: <KEY>                                        # optional, one line per story
    Release-Note: <one customer-facing sentence> | NONE

    ---

    <PR template notes and checklist, not in the changelog>

- `subject`: imperative, lower case start, no trailing period.
- `scope`: required, lower case, one word (`a-z`, `0-9`, `-`). It names the area the change is about, not the files it touches: a feature or a tool (`helm`, `docker`, `ci`, `deps`). If a change touches several areas, use the feature. If there is no single feature, use the service name. Project scopes are listed under "Project specific" below.
- Footers: one block directly above the `---` line, one line each, no blank lines between them. `Release-Note` is required and is the last line.
- `---`: required, from `.github/pull_request_template.md`. Everything below it is left out of the changelog.
- Jira key: `Jira: PLAT-1234` footer, one line per story, optional; never in the title or body.
- No AI disclosure or attribution lines anywhere in the title, body or footers, e.g. `🤖 The following was written by an AI…`, `🤖 Generated with Claude Code`, `Co-Authored-By: Claude …`.

## Types

Only: feat, fix, perf, refactor, docs, test, build, ci, chore, revert, style.

| Type | Use for |
|---|---|
| feat | new capability for users or operators |
| feat + `Change-Type: improvement` | better behaviour of existing capability |
| perf | faster or lighter, same behaviour |
| fix | bug users or operators can hit |
| any type with `!` | breaking change |
| any type with `CVE:` | CVE fixed on purpose |
| refactor, docs, test, build, ci, chore, style, revert | everything else |

- Behaviour change users can see = feat, fix or perf; never chore or refactor.
- Dependency, plugin or base image bump: `chore(deps)`. `chore(docker)` only for changes to the Dockerfile itself.
- Revert: `revert(<original scope>): <original subject>`. If you use GitHub's Revert button, rename the PR title.
- Breaking = needs action on upgrade (removed or renamed Helm values, API changes, changed defaults, migrations): `!` + `BREAKING CHANGE:` footer.
- CVE: CVSS = CVSS v3 base score from NVD (https://nvd.nist.gov/vuln/detail/<ID>).

## Release-Note

- One sentence, one line, customer point of view. It will later go into the FCP documentation.
- Write one for features and other important changes; `Release-Note: NONE` for chores and anything customers don't need to know.
- No class names, file paths, internal component names, ticket keys.

Wrong: `bugfix(docker): pin digest`, `fix: pin digest`, `up adapter`, `Fixed login.`, `feature(helm): …`, `Support/3.6`, `Revert "feat(…): …"`.

## Rules for agents

- Check the header against
  `^(feat|fix|perf|refactor|docs|test|build|ci|chore|revert|style)\([a-z0-9-]+\)!?: [a-z].+$`
- PR title = header of the whole change, not the last commit.
- Before a PR is marked ready for review, rewrite its title and the text above `---` from the full diff. Keep everything below `---` unchanged.
- Do not change backport PR titles.

---

# Project specific

<!-- Everything above the line is the same in every repo. Everything below is for this project only: adapt it or drop it. -->

Service name: `wait4x`

## Scopes

- Features: `http`, `tcp`, `dns`, `exec`, `mysql`, `postgresql`, `redis`, `mongodb`, `rabbitmq`, `kafka`, `influxdb`, `temporal`, `waiter`
- Tools: `nix`, `docker`, `ci`, `deps`

## Examples

    feat(http): add opt-in h2c support for http:// URLs

    Release-Note: The http command can wait for HTTP/2 cleartext (h2c) endpoints with the --h2c flag.

    fix(http): prevent panic when setting a request header

    Jira: PLAT-1234
    Release-Note: The http command no longer crashes when a request header is set.

    feat(postgresql): add --expect-table to wait for a table

    Change-Type: improvement
    Release-Note: The postgresql command can wait until a given table exists.

    chore(deps): bump Alpine base image to 3.24.2

    CVE: CVE-2026-114938 9.8
    Release-Note: Updated Alpine in the wait4x image to 3.24.2.

    chore(ci): pin actions to commit hashes

    Release-Note: NONE
