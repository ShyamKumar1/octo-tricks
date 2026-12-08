<div align="center">
  <img src="assets/banner.svg" alt="octo/tricks — the GitHub you did not know you had" width="100%">
</div>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3fb950.svg" alt="MIT"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-58a6ff.svg" alt="PRs welcome"></a>
  <a href="https://github.com/ShyamKumar1/octo-tricks/commits/main"><img src="https://img.shields.io/github/last-commit/ShyamKumar1/octo-tricks?color=8957e5" alt="Last commit"></a>
  <img src="https://img.shields.io/badge/install-none-6e7681.svg" alt="No install">
</p>

<p align="center">
  Every GitHub trick worth knowing — URL swaps, hidden paths, search operators, keyboard shortcuts and
  <code>gh</code> one-liners. No extensions. No sign-up. No build step.
</p>

---

## Why this exists

GitHub has spent two decades bolting features onto one URL scheme. Almost none of them are discoverable from the interface, and the ones people do learn get buried under stale blog posts.

Everything here was tested against a live GitHub session. Where a trick is undocumented, quirky or quietly broken, this repo says so instead of pretending it works.

> [!TIP]
> **Read this like a menu, not a book.** Section 1 and 2 are what you'll actually use day to day. Section 8 lists the tricks that died, so you don't burn twenty minutes on them like everybody else.

## Contents

| | |
|---|---|
| [1. Ten that surprise almost everyone](#1-ten-that-surprise-almost-everyone) | [5. Search operators](#5-search-operators) |
| [2. One-word URL swaps](#2-one-word-url-swaps) | [6. Git and `gh` one-liners](#6-git-and-gh-one-liners) |
| [3. Built-in URL tricks](#3-built-in-url-tricks) | [7. Analytics and discovery](#7-analytics-and-discovery) |
| [4. Keyboard shortcuts](#4-keyboard-shortcuts) | [8. Dead tricks](#8-dead-tricks) |

---

## 1. Ten that surprise almost everyone

Copy any of these into a repo you already have open.

**1 — Get the whole repo as one prompt-sized file.** No clone, no install.

```
https://gitingest.com/OWNER/REPO
```

**2 — Read a diff without the reformatting noise.**

```
https://github.com/OWNER/REPO/pull/123/files?w=1
```

**3 — Download just one commit as a patch, authors and messages intact.**

```
https://github.com/OWNER/REPO/pull/123.patch
```

```bash
git am < 123.patch   # replays the commits, not just the changes
```

**4 — Find work nobody has claimed.** Open issues with no pull request attached.

```
is:issue is:open -linked:pr
```

**5 — Search definitions instead of 400 call sites.**

```
symbol:NewClient
```

**6 — Subscribe to one file, not the whole repository.**

```
https://github.com/OWNER/REPO/commits/main/README.md.atom
```

**7 — Take anyone's public SSH keys, ready for `authorized_keys`.**

```
https://github.com/USERNAME.keys
```

**8 — Link to an exact line of a README.** Line anchors do nothing without `?plain=1`.

```
https://github.com/OWNER/REPO/blob/main/README.md?plain=1#L14
```

**9 — Recover what changed in a month you never cloned.**

```
https://github.com/OWNER/REPO/compare/main@{2026-01-01}...main@{2026-02-01}
```

> [!NOTE]
> Undocumented, and unlike local Git it needs no reflog — GitHub resolves the date server-side. Encode the braces as `%7B` and `%7D` inside scripts.

**10 — Preview the project as a picture before you read a single file.**

```
https://gitdiagram.com/OWNER/REPO
```

---

## 2. One-word URL swaps

Change the host, keep `owner/repo`. That's the entire trick. Every one of these is free for public repositories and needs no install.

| Swap to | You get | Worth knowing |
|---|---|---|
| `github1s.com` | Read-only VS Code in the tab | Search works, language servers don't. No sign-in |
| `github.dev` | The same editor **with** write access | Or just press <kbd>.</kbd> on any repo. No terminal, no builds |
| `gitingest.com` | The repo as one text digest for an LLM | Best-in-class: include/exclude globs, size cutoff. Skips files over 50 kB by default |
| `gitmcp.io` | The repo as a live MCP server your AI queries | Right choice when you'll ask more than once — never stale |
| `deepwiki.com` | An AI-written wiki, per topic, with chat | Only works if someone already indexed it; indexing asks for your email |
| `gitdiagram.com` | An interactive architecture diagram | Append **`.md`** for a paste-ready markdown version. Samples ~40 files, so treat it as a table of contents |
| `gitreverse.com` | A "build this from scratch" prompt | Reads README and metadata only — shallow by design |
| `uithub.com` | Prompt-friendly dump with token controls | Rejects plain `curl` |
| `explaingithub.com` | Chat directly against the repo | — |
| `github.gg` | Diagrams, quality score, AI docs, PR review as a comment | — |
| `gitpodcast.com` | The repo as an audio episode | Genuinely useful on a commute |
| `githubtree.mgks.dev/repo/OWNER/REPO` | Fast folder-tree explorer, exportable as a tree | Path shape differs: repo comes first |
| `openrepowiki.xyz` | Open-source DeepWiki alternative | — |
| `githubbox.com` | Opens the repo in CodeSandbox, runnable | JavaScript/Node only. Blank preview on everything else |
| `stackblitz.com/github.com/OWNER/REPO` | Full WebContainer dev environment | JavaScript/Node only |
| `bolt.new/github.com/OWNER/REPO` | Imports the repo into an AI app builder | — |
| `pr.new/OWNER/REPO` | Cloud IDE with a live preview URL | — |
| `gitpod.io/#https://github.com/OWNER/REPO` | Disposable cloud dev environment | Prefix form, not a host swap |

> [!TIP]
> **The index for this entire ecosystem is [forgithub.com](https://forgithub.com).** You can also go from any `github.com/_` URL to `forgithub.com/_` and get quick links to every tool that follows the same URL shape.

### Which one, for which question

```
Where is X and how is it written?        -> github1s
What are the parts and how do they fit?  -> gitdiagram, then verify in github1s
Answer questions about it, once          -> gitingest (with excludes)
Answer questions about it, repeatedly    -> gitmcp
Does it actually run?  (JS/Node only)    -> githubbox / stackblitz
What does this thing even do?            -> deepwiki, if indexed
```

> [!WARNING]
> **Every server-side tool above receives a copy of the repository.** That is fine for public code and a security decision for anything else. Scan before you paste:
>
> ```bash
> git clone --depth 1 https://github.com/OWNER/REPO && cd REPO
> grep -rInE 'AKIA|password *=|secret' . --exclude-dir=.git
> ```

---

## 3. Built-in URL tricks

No third party. These are served by GitHub itself, and most of them are faster than opening a tool.

### Diffs and patches

```
/pull/123.diff                  plain unified diff
/pull/123.patch                 mbox series — replays with git am, keeps authors and messages
/pull/123/files?w=1             hide whitespace-only changes
/commit/SHA?diff=split          side by side
/compare/v1.0.0...v2.0.0.patch  a range the web page refuses to render
/compare/main...OTHER_OWNER:main   across forks
/compare/SHA~5...SHA            a commit against five before it
```

> [!WARNING]
> `A...B` is not `A..B`. Three dots diff from the **merge base** — what a pull request shows. Two dots diff the **current tips**, so the answer changes whenever the base branch moves. Say which one you used when you paste a compare link into a bug report.

> [!TIP]
> `.diff` gives you one combined diff. `.patch` gives you the commits, so `git am` replays them with their messages and authors intact. Reach for `.patch` when you want history, `.diff` when you want to read.

### Files, lines and blame

```
/blob/main/README.md?plain=1        line numbers on rendered Markdown
/blob/main/file.py#L10-L20          highlight a range
/blame/main/file.py                 blame view, or press b
/find/main                          the fuzzy file finder, or press t
/raw/main/file.py                   same as raw.githubusercontent.com
raw.githubusercontent.com/O/R/SHA/PATH   immutable, uncached
```

> [!CAUTION]
> A raw URL carrying a **branch name** is cached for about five minutes, so a fresh push looks like it did nothing. Swap in the commit SHA and it is immutable and instant.

> [!NOTE]
> The file finder hides `.git`, `.hg`, `.sass-cache`, `.svn`, `build`, `dot_git`, `log`, `tmp` and `vendor` — so a file you know exists can look missing. Blame hides anything listed in `.git-blame-ignore-revs`; append `~` to the SHA in the URL to see past it.

### Downloads, feeds and identity

```
/archive/refs/heads/main.tar.gz         any branch as a tarball
/archive/refs/tags/v1.0.0.zip           any tag, slashes included
/releases/latest/download/tool.zip      always the newest asset — stable link
/commits/main/README.md.atom            an RSS feed for one file
/releases.atom   /tags.atom   /discussions.atom
github.com/USERNAME.keys                public SSH keys
github.com/USERNAME.gpg                 public PGP key
github.com/USERNAME.png?size=100        avatar at any size
```

> [!NOTE]
> `.gpg` never 404s. An account with no key returns a well-formed but empty armored block, so check the body rather than the status code. Archive URLs redirect to `codeload.github.com`, which strict firewalls block.

### Two hidden repositories

```bash
git clone https://github.com/OWNER/REPO.wiki.git   # the wiki is its own repo
git fetch origin pull/123/head:pr-123              # any PR, including closed ones
```

> [!WARNING]
> A wiki is never in a clone and never in an archive download. Backing up the repository does not back up the wiki.

### Prefilled forms

```
/issues/new?title=Bug&body=Steps&labels=bug&assignees=octocat&template=bug.md
/compare/main...feature?quick_pull=1&title=Fix%20the%20thing
/releases/new?tag=v1.0.1&title=v1.0.1&prerelease=1
/commits/main?author=USERNAME&since=2025-01-01&until=2025-01-08
```

> [!CAUTION]
> Permission is checked per parameter, and failure is all-or-nothing. One parameter you lack rights for turns the whole URL into a 404 instead of a partly filled form.

### Sections nobody bookmarks

```
/pulse                       activity digest — better than scrolling commits
/graphs/contributors         who actually writes the code
/graphs/commit-activity      is this project alive?
/graphs/traffic              (your repos) clones, views, referrers
/network/members             the fork network — who forked, and where it went
/network/dependencies        dependency graph
/community                   health score and missing community files
/security                    advisories, Dependabot, scanning
/actions                     every workflow and its history
/deployments   /environments
/branches/all  /tags  /releases
/wiki/_history              page history for the wiki
/discussions   /projects   /sponsors
```

### Site-wide

```
/trending?since=weekly&spoken_language_code=
/explore
/topics
/collections
/search?q=...&type=repositories&s=stars&o=desc
/search?q=...&type=code
/notifications?query=is:unread
/USERNAME?tab=repositories&sort=stargazers
/USERNAME?tab=stars
/orgs/ORG/people
/codespaces/new?hide_repo_select=true&repo=ID&ref=main
/new/import                  import any Git URL
```

---

## 4. Keyboard shortcuts

Press <kbd>?</kbd> on any page for the authoritative list for that page. These are the ones worth memorising.

### Anywhere

| Key | Does |
|---|---|
| <kbd>?</kbd> | Every shortcut for the page you're on |
| <kbd>s</kbd> or <kbd>/</kbd> | Focus search |
| <kbd>Cmd</kbd>/<kbd>Ctrl</kbd> + <kbd>K</kbd> | Command palette — do almost anything without the mouse |
| <kbd>g</kbd> then <kbd>n</kbd> | Notifications |

### In a repository

| Key | Does | Worth knowing |
|---|---|---|
| <kbd>t</kbd> | Fuzzy file finder | Hides nine directories |
| <kbd>l</kbd> | Jump to a line | Works on the blob view |
| <kbd>w</kbd> | Switch branch or tag | |
| <kbd>y</kbd> | Rewrite the URL as a permanent link | No confirmation, no reload |
| <kbd>b</kbd> | Blame | |
| <kbd>e</kbd> | Edit the file | |
| <kbd>.</kbd> | Open in github.dev | <kbd>></kbd> opens it in a new tab |
| <kbd>g</kbd> <kbd>c</kbd> | Code tab | |
| <kbd>g</kbd> <kbd>i</kbd> | Issues | |
| <kbd>g</kbd> <kbd>p</kbd> | Pull requests | |
| <kbd>g</kbd> <kbd>a</kbd> | Actions | |
| <kbd>g</kbd> <kbd>w</kbd> | Wiki | |
| <kbd>g</kbd> <kbd>g</kbd> | Discussions | |
| <kbd>g</kbd> <kbd>s</kbd> | Security and quality | Never settings — that's the point |

### In a diff or pull request

| Key | Does |
|---|---|
| <kbd>i</kbd> | Show or hide comments on diffs |
| <kbd>a</kbd> | Show or hide annotations |
| <kbd>Alt</kbd> + click a file's caret | Collapse **every** diff in the pull request |
| <kbd>Alt</kbd> + click a resolved thread | Toggle **all** outdated threads |
| <kbd>r</kbd> | Quote the selected text in your reply |
| <kbd>Cmd</kbd>/<kbd>Ctrl</kbd> + <kbd>G</kbd> | Insert a suggestion block from the selected lines |
| <kbd>Cmd</kbd>/<kbd>Ctrl</kbd> + <kbd>.</kbd> | Saved replies, then <kbd>Ctrl</kbd> + <kbd>N</kbd> |

### In an issue or PR list

| Key | Does |
|---|---|
| <kbd>c</kbd> | Create an issue |
| <kbd>u</kbd> | Filter by author |
| <kbd>l</kbd> | Filter by label |
| <kbd>m</kbd> | Filter by milestone |
| <kbd>a</kbd> | Filter by assignee |
| <kbd>Alt</kbd> + click a label | **Exclude** that label |
| <kbd>Alt</kbd> + <kbd>↑</kbd> | Move focus into a hovercard |

> [!TIP]
> Turn character shortcuts off at [github.com/settings/accessibility](https://github.com/settings/accessibility) by deselecting "Character keys". The modifier shortcuts keep working.

---

## 5. Search operators

### Code

```
symbol:NewClient            definitions only, never call sites
path:/src/**/*.js           anchored glob
content:README.md           the text, not the filename
/sparse.*index/             regex — no look-around, escape every slash
/(?-i)True/                 case-sensitive, which is not the default
NOT is:fork                 drop forks
```

> [!IMPORTANT]
> An absent result never proves the code is absent. Code search skips every branch except the default one, files over 350 KiB, any file with a line over 4,096 bytes, and non-UTF-8 files. Results stop at 100, and quoting a `path:` value silently disables globbing.

### Issues and pull requests

```
is:issue is:open -linked:pr        nobody is working on these
reason:completed                   closed as done
reason:"not planned"               closed as abandoned
user-review-requested:@me          asked of you, not your team
no:label no:assignee no:milestone  untriaged
interactions:>2000                 reactions plus comments
sort:reactions-+1                  ranked by thumbs up
```

> [!WARNING]
> `label:a,b` means **or**. `label:a label:b` means **and**. Nothing on screen tells you which one you built. And an issue closed as *duplicate* matches neither `reason:completed` nor `reason:"not planned"`, so two-bucket queries lose it silently.

### Repositories and commits

```
language:rust stars:>1000 pushed:>2026-01-01
size:1000..2000        kilobytes, not megabytes
topics:>3              by topic count, not topic name
org:ORGNAME            everything an org owns
parent:SHA             a commit's children
merge:true             merge commits only
saved:                 type this into the search bar for saved queries
```

> [!NOTE]
> Every search API result set stops at 1,000, and a timed-out query returns `incomplete_results: true` with a **200** status — so a partial answer looks complete.

---

## 6. Git and `gh` one-liners

### Clone less

```bash
git clone --filter=blob:none URL          # blobless: right for humans
git clone --filter=tree:0 --depth=1 URL   # treeless: CI only
git backfill                              # hydrate a blobless clone in batches

git fetch origin pull/123/head:pr-123     # any PR, closed or open
git config --add remote.origin.fetch '+refs/pull/*/head:refs/remotes/origin/pr/*'
```

> [!NOTE]
> `refs/pull/ID/head` always exists and GitHub never deletes it. `refs/pull/ID/merge` is simulated and only appears when GitHub can build it — roughly 3% of refs on a busy repository. Check with `git ls-remote origin 'refs/pull/123/*'` before relying on it.

### Review without switching branches

```bash
gh pr checkout 123 --worktree ../review-123
gh pr diff 123 --exclude '*.lock' --exclude 'generated/*'
gh run view <run-id> --log-failed
gh pr checks 123 --required --json name,bucket --jq '.[] | select(.bucket=="fail")'
```

### Inspect a repo you have not cloned

```bash
gh api repos/{owner}/{repo}/community/profile        # health score + missing files
gh api repos/{owner}/{repo}/git/trees/main?recursive=1
gh api repos/{owner}/{repo}/dependency-graph/sbom
gh repo read-file README.md --repo cli/cli
```

### Bulk and quiet wins

```bash
gh secret set -f .env                  # load from a dotenv file
gh ruleset check release/v9            # test a branch name before creating it
gh cache list --sort size_in_bytes --order desc
gh issue develop 123 --checkout        # create the linked branch
gh alias set epicsBy 'issue list --author="$1" --label="epic"'
export GH_TELEMETRY=false
```

> [!WARNING]
> `gh pr checks` **exits 8 while checks are still pending**. The usual `if ! gh pr checks; then fail; fi` reports an unfinished run as a failure.

> [!NOTE]
> `--paginate` emits concatenated JSON documents, not one array, so piping it into `jq` breaks silently on page two. Add `--slurp`. And `-f` sends strings while `-F` types values — `-f private=true` sends the string `"true"`, which endpoints ignore.

---

## 7. Analytics and discovery

| Tool | Answers |
|---|---|
| [star-history.com](https://star-history.com) | Is this project growing? Compare repos, embed the chart in a README |
| [gitstar-ranking.com](https://gitstar-ranking.com) | Global star leaderboard by user and org |
| [githubtracker.com](https://githubtracker.com) | Commits, issues and PRs over time |
| [grep.app](https://grep.app) | Cross-repo code search with no login |
| [sourcegraph.com/search](https://sourcegraph.com/search) | Cross-repo structural search |
| [gharchive.org](https://www.gharchive.org) | The raw public event firehose, via BigQuery |
| `/trending`, `/topics`, `/collections` | The discovery layer GitHub never links to |

Embeddable star chart:

```markdown
[![Star History Chart](https://api.star-history.com/svg?repos=OWNER/REPO&type=Date)](https://star-history.com/#OWNER/REPO)
```

---

## 8. Dead tricks

Don't lose twenty minutes to these. They still show up in blog posts and YouTube thumbnails.

| Trick | Reality |
|---|---|
| `svn checkout` against GitHub | The SVN bridge was retired |
| `git archive --remote` | Never supported by GitHub |
| `/stargazers` as a public page | Reported to 404 for logged-out visitors |
| `gh copilot suggest` / `explain` | Retired — replaced by the Copilot CLI |
| `github-readme-stats` | Self-declared unmaintained; use GitHub Stats Extended |
| OSSInsight | Shut down Dec 2026; dataset published for free |
| `hub` CLI | Superseded by `gh` |
| Raw URL with a branch name | Cached ~5 min, so it looks like your push did nothing |
| `> **Note**` in Markdown | Never an alert. A 2022 beta was rolled back; use `> [!NOTE]` |

---

## The 60-second workflow

For any repository you have never seen:

```
gitdiagram      -> what are the parts?
github1s        -> verify one file per part, in a real editor
gitingest       -> exclude everything else, then ask your actual question
gitmcp          -> if you'll keep asking, point your editor at it instead
```

And for anything you'll do twice, stop using the browser tools and do this:

```bash
git clone --depth 1 URL && cd REPO && rg --files
```

The web tools win the first minute. They lose every minute after that.

---

## Contributing

Found a trick that isn't here, or one that quietly stopped working? [Open an issue or a PR](CONTRIBUTING.md). Two rules: verify it live, and say what breaks.

## License

[MIT](LICENSE) © Shyam

<p align="center"><sub>If one of these saved you ten minutes, star the repo so the next person finds it.</sub></p>
