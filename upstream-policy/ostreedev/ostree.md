---
verdict: bot-ok
ai-trailer: default (Generated-by: AI); nothing written, and precedent on main is Assisted-by or Generated-by (20 of the last 100 commits, five authors)
dco: no (docs/CONTRIBUTING.md says Signed-off-by is not required, main's rulesets have no status checks and its branch protection requires only Jenkins pr-merge, and no DCO check ran on the 8 recent PR heads sampled)
sources:
  - repo: ostreedev/ostree
    path: .gemini
    sha: 88df54196690e5750f622b07aaa84a91abbaec7a
  - repo: ostreedev/ostree
    path: CONTRIBUTING.md
    sha: 49d1b98f97e06d65fd653f76d26aecc174771064
  - repo: ostreedev/ostree
    path: docs/CONTRIBUTING.md
    sha: 3574c9e2aa507a3f0150fb44e8bd028901da6c21
  - repo: ostreedev/ostree
    path: docs/contributing-tutorial.md
    sha: 06cbd2bf946b28cff3f0c43b3d27e81e925b532e
checked: 2026-12-18 by an implement run (all sources re-read at main bd22dfe4a163; only docs/contributing-tutorial.md changed, adding SUSE build-dependency commands in e41f84ca; no new policy-named files; the dco evidence is the 2026-11-24 check's)
rebase: any
---

No file mentions AI, LLMs or disclosure trailers. There is no AGENTS.md, no PR
template, and no ostreedev/.github repository. The top-level CONTRIBUTING.md
is a symlink to `docs/CONTRIBUTING.md`; `docs/contributing-tutorial.md` is a
build walkthrough; `.gemini/config.yaml` only tunes Gemini code review.

## Quotes

> "Instead, we use an instance of
> [Homu](https://github.com/servo/homu), currently known as
> `cgwalters-bot`."
> — ostreedev/ostree docs/CONTRIBUTING.md (3574c9e2aa50), "Submitting patches"

> "Please look at `git log` and match the commit log style, which is very
> similar to the
> [Linux kernel](https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git).
>
> You may use `Signed-off-by`, but we're not requiring it."
> — ostreedev/ostree docs/CONTRIBUTING.md (3574c9e2aa50), "Commit message style"

The first quote is historical: the `cgwalters-bot` account was the project's
Homu merge bot, which says nothing about AI contributions from it now.

## Rationale

human-text, because nothing is written down. Silence alone would pass as bot-ok under policy-check.md, but these records were seeded conservatively: with no written word on AI-written PR text or commit messages, the bot drafts the code and cgwalters writes the text. Precedent favors
AI-assisted commits (12 of the last 100 on main carry Assisted-by or
Generated-by, from four authors), but none of it speaks to bot-written PR text.
cgwalters is an ostree maintainer; landing the bootc-dev common AGENTS.md here
would make it bot-ok on re-check.

## Operator default for silent repositories (2026-10-15)

The sources say nothing that forbids AI-written text or bot accounts. The
verdict was human-text only as a conservative default. jmarrero adopted
cgwalters' standing default for these repositories (jmarrero-forge/tracker#23):
when he accepts a forge PR, it is posted upstream under the bot identity, and
upstream rules on LLMs are an advisory warning unless they clearly disallow
bot accounts.

## Re-check and rebase (2026-11-24)

Every source still has its recorded id, and no other policy-named file
has appeared in the scanned directories; ostreedev/.github is still
absent. Main's classic branch protection requires the Jenkins pr-merge
check, not a DCO check; the counts above replace the 12 quoted in the
rationale. `rebase: any` is as cgwalters-forge/tracker's record of
ostree has it (his 10 November decision: a clean promotion rebase needs
no further approval, a conflict holds), taken with jmarrero's 2026-11-24
decision to maintain ostree that way.
