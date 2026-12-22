# depends-on

Holds a pull request until what it depends on is merged, and tells a pull
request when what it watches has landed.

- `Depends-on:` lines hold an open pull request. The action sets a commit
  status (`depends-on`) on its head commit; make it a required check in a
  ruleset and GitHub keeps the merge button disabled until the status turns
  green.
- `Notify-when:` lines hold nothing: the pull request can be merged at once.
  When a line is met, also long after the merge, the action comments on the
  pull request, so its participants learn that, say, a patch it carries
  has landed upstream and the copy can go.

## Lines

One condition per line in the pull request description, after `Depends-on:`
or `Notify-when:`. Lines inside fenced code blocks or quotes do not count.

| Condition | Met when |
|---|---|
| `#123` | pull request 123 of this repository is merged |
| `owner/repo#123` | that pull request on GitHub is merged |
| `https://github.com/owner/repo/pull/123` | the same |
| `owner/repo#123 released` | it is merged and its merge commit is in the latest release |
| `owner/repo#123 in <branch or tag>` | it is merged and its merge commit is in that branch or tag |
| `git <https url> <branch or tag>` | the ref exists in that git repository |
| `git <https url> <ref or commit> in <ref>` | that commit is reachable from `<ref>` |
| `git <https url> contains "<text>" in <ref> after <tag>` | a commit message in `<ref>` after `<tag>` contains `<text>` |

The `contains` form is for patches sent by mail: their commit is not known
until a maintainer applies them. Search for something the applied commit is
sure to carry, such as the Message-ID that `b4` puts on its `Link:` line, or
the subject. For example, to learn when a patch reaches mainline:

```
Notify-when: git https://github.com/torvalds/linux.git contains "20261005-kexec-v2-1-0123456789ab@example.org" in master after v7.3
```

Only `https://` URLs and plain ref names are accepted; `<text>` is up to 200
characters without `"`.

### Kernels Armbian builds

`Notify-when: armbian:kernel [board:<a,b>] [family:<x,y>] contains "<text>"`
searches the kernels Armbian builds for those boards and families, or every
kernel without them, as listed in `armbian-map` (the daily `image-info.json`
of armbian.github.io): for each kernel source and branch or tag of version
X.Y, the commit messages after the release before X.Y, so that the merge
window of X.Y counts. Each kernel where `<text>` turns up is announced once,
with the first tag of X.Y that has the commit (for a kernel pinned to a tag,
that tag) and the boards named, or the families, that build that kernel, by
branch; the kernels found in one run share a comment:

```
Notify-when met:
- `rtc: pcf8563: pass the driver data to the alarm interrupt handler` in v7.3.4 as f711f8f5af0b:
  - edge:
    meson64, rockchip64, sunxi64

- `rtc: pcf8563: pass the driver data to the alarm interrupt handler` in v6.18.63 as 5cc7fddfce17:
  - cloud:
    x86
  - current:
    meson64, rockchip64, sunxi64
```

So a patch copied into Armbian is announced when a stable release picks it
up, and again when Armbian moves a branch to a kernel that has it. A kernel
is its source and branch or tag: when Armbian moves a pinned tag, say from
v7.3.1 to v7.3.4, the new tag is announced as well. Kernels pinned to a
commit, missing branches, and sources without the tag `vX.Y` (or
`vX.Y-rc1`) and the release tag before it are not searched. The `notify-pending` label stays while a searched kernel does not
have the commit. These lines fetch within `armbian-max-fetches`, apart from
the other lines; a kernel already announced costs no fetch, and each period
of `git-every-hours` starts at another kernel of the list, so that a smaller
budget still reaches them all. A long list of boards is cut in the comment. The form works in `Notify-when:` lines only.

`git-mirrors` names where to fetch a source from instead, one
`<url> <mirror url>` per line; by default git.kernel.org stable and
mainline are fetched from armbian/linux and torvalds/linux on GitHub, as
git.kernel.org cannot leave out files.

## Status and comments

For `Depends-on:` the status is `success` when every line is met, `pending`
while one is not met yet, and `failure` when one cannot be met (closed
without merge), cannot be read, or is not understood, or when the pull
request has more than `max-lines` lines. When all lines are met, the action
comments once for that set of lines.

For `Notify-when:` the action comments once per line when it is met, quoting
the line, with a link to the commit when a `git` condition found one. While some line is not
announced, the pull request carries the `notify-pending` label; scheduled
runs look only at open pull requests and at those with the label, not at
every merged one. A pull request closed without merge stops being watched,
and a merged one gives up after `notify-ttl-days` with a last comment.

Commit links are known for github.com, gitlab.com, git.u-boot-project.org
(and source.denx.de), gitlab.freedesktop.org, salsa.debian.org, codeberg.org,
git.sr.ht, git.kernel.org and git.openwrt.org. Add others with
`commit-links`, one `<host> <URL>` per line, where the URL uses `{repo}`
(the path without `.git`), `{path}` and `{sha}`. Without a template the
comment gives the full commit and the repository.

## Git servers

Pull request conditions and `git <github.com url> <commit> in <ref>` are
answered by the GitHub API. Whether a ref exists is asked with
`git ls-remote` on every run. The other `in` and `contains` conditions fetch
commits: without files where the server supports it, and only those after
`<tag>` where the server can cut there. On an event (an edited description,
a push, a label) a pull request is checked in full at once; scheduled runs
fetch every `git-every-hours` and otherwise leave the status as it is. Each
fetch has `git-fetch-timeout` seconds and a run at most `git-max-fetches`
fetches; a condition cut by these limits stays pending.

Some servers make this slow. git.kernel.org does not support partial fetch,
and a stable branch from there did not fit in five minutes; use the GitHub
mirrors of the kernel trees instead.

A line can name any server, and the runner is the one that contacts it, on
behalf of whoever wrote the pull request. So without asking the action only
contacts GitHub, the hosts with a commit link template (built in or from
`commit-links`) and the hosts in `allowed-hosts` (`*` allows any). A line
naming another host stays pending, and the action comments, naming each
operation, URL and ref it would use and the line that asks for it:

```
This pull request asks to contact servers outside allowed-hosts:
- git ls-remote and git fetch (commits only) of https://git.example.org/foo.git, ref main after tag v1.0 for the line `Depends-on: git https://git.example.org/foo.git contains "fix" in main after v1.0`
A maintainer can allow this by adding the label "depends-on: allow hosts".
```

The label counts when its author has at least `override-role` and added it
after the latest such request; it covers the hosts of that request. A line
naming a host that request did not brings a new request, and the action
removes the label. Only requests written by a bot count, so the `apply` job
must post with `github.token` or a GitHub App token, not a personal one.

## Releasing the hold

- Edit the description: anyone with write access can remove or change a
  `Depends-on:` line, and the status follows at once.
- Bypass the ruleset: actors on its bypass list can merge regardless.
- Add the `depends-on: override` label: it counts when the person who added
  it has at least the `override-role` (default `maintain`); the status then
  names who released it. Removing the label restores the hold.

## Workflow

```yaml
name: "Pull request dependencies"

on:
  pull_request_target:
    types: [opened, edited, synchronize, reopened, labeled, unlabeled, closed]
  schedule:
    - cron: "*/30 * * * *"
  workflow_dispatch:

permissions: {}

concurrency:
  # A closed pull request checks them all, like the schedule: one such run at a time.
  group: depends-on-${{ github.event.action != 'closed' && github.event.pull_request.number || 'all' }}
  cancel-in-progress: false

jobs:
  evaluate:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: read
      issues: read
    outputs:
      result: ${{ steps.evaluate.outputs.result }}
    steps:
      - id: evaluate
        uses: armbian/actions/depends-on@<commit sha>
        with:
          mode: evaluate

  apply:
    needs: evaluate
    runs-on: ubuntu-latest
    permissions:
      statuses: write
      pull-requests: write
    steps:
      - uses: armbian/actions/depends-on@<commit sha>
        with:
          mode: apply
          result: ${{ needs.evaluate.outputs.result }}
```

`pull_request_target` lets the check run for pull requests from forks; the
action never checks out their code, it reads only the description and labels
through the API. A closed pull request re-checks every open one, since others
may wait for it. The schedule catches changes in other repositories, which
send no event here. Pin the action to a commit: the workflow runs with write
access.

## Inputs

| Input | Default | |
|---|---|---|
| `mode` | `all` | `evaluate` (read-only, outputs `result`), `apply` (writes from `result`), or `all` in one step |
| `result` | | decisions of an `evaluate` step, for `apply` |
| `pull-requests` | | numbers or `all`; empty: the event's pull request, or all |
| `token` | `github.token` | must read every repository named in a line; for `apply`, a bot's token |
| `context` | `depends-on` | name of the commit status |
| `override-label` | `depends-on: override` | label that releases the hold |
| `override-role` | `maintain` | lowest role whose override label counts |
| `commit-links` | | extra commit page templates |
| `allowed-hosts` | | more servers allowed without asking, or `*` |
| `allow-hosts-label` | `depends-on: allow hosts` | label that approves the servers asked for |
| `git-mirrors` | | more `<url> <mirror url>` lines |
| `armbian-map` | armbian.github.io `image-info.json` | kernels Armbian builds, for `armbian:kernel` |
| `notify-label` | `notify-pending` | label of pull requests with lines not announced |
| `notify-ttl-days` | `365` | days after the merge to keep watching |
| `git-every-hours` | `6` | how often scheduled runs fetch commits |
| `git-max-fetches` | `10` | fetches per run |
| `armbian-max-fetches` | `20` | fetches per run for `armbian:kernel` lines, apart from `git-max-fetches` |
| `git-fetch-timeout` | `300` | seconds per fetch |
| `max-lines` | `20` | most lines per pull request |

## Trust

The `evaluate` job reads the descriptions and contacts the dependencies with a
read-only token; git speaks https only and takes words from a description
only as an `https://` URL or a plain ref name. The `apply` job writes statuses,
comments and the notify label, removes the allow label and reads no
description, but it trusts the decisions of `evaluate`: it only checks that a
status goes to the head commit of an open pull request and that a comment
has one of the fixed shapes. Never feed it a `result` from an untrusted run.

git follows a redirect from an allowed host to any other server, as moved
repositories need; put in `allowed-hosts` only servers you trust with that.

For `armbian:kernel` the sources come from `armbian-map`, not from the
description, and are fetched without asking about their hosts.

The default token reads only its own repository and public ones.
