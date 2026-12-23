# grug-grug

[![AI-DECLARATION: copilot](https://img.shields.io/badge/䷼%20AI--DECLARATION-copilot-fee2e2?labelColor=fee2e2)](https://ai-declaration.md)
[![Dimwit Pledge](https://dimwit.me/pledge.svg)](https://dimwit.me/pledge)

Grug small brained skill. Grug look at code, diffs, PRs, snippets. Grug sniff out complexity demon before demon get comfortable and invite friends.

> [!NOTE]
> This project is backed by the [Dimwit Pledge](https://dimwit.me/pledge).

## What Grug Do

- Grug read code, diff, PR, or pasted snippet through simple brain, no fancy lens.
- Grug only point club at real complexity smell. Grug not invent smell to look busy.
- Grug hand back Complexity Demon Score, findings, and plan grug would actually do.

## How Grug Get Summoned

Say one of these, grug come running with club:

- `/grug-grug`
- "grug check this PR"
- "is this over-engineered?"

## Two Grug

| Mode | Summon | What grug do |
|---|---|---|
| **ic** (default) | `/grug-grug` or `/grug-grug ic` | Grug review alone. Score, findings, plan. |
| **lead** | `/grug-grug lead` | Grug sit with [Ponytail](https://github.com/DietrichGebert/ponytail) reviewer. They argue. Grug bring back one short list both agree on, and tell how talk went. |

In lead mode grug pick who to talk to: `ponytail-review` for a change, `ponytail-audit` for whole codebase. Ponytail must be installed, or grug just work alone.

Both mode also read comments by the [no-comments](https://github.com/DimwitLabs/no-comments) rule (comment must say what code cannot), and squeeze big output through [headroom](https://github.com/headroomlabs-ai/headroom) when it is there, so grug small context not explode. Neither is required.

## How Grug Move In

As a skill, clone into skills folder:

```bash
git clone https://github.com/DimwitLabs/grug-grug ~/.claude/skills/grug-grug
```

As a plugin, modes become own commands, `/grug-grug:ic` and `/grug-grug:lead`:

```
/plugin marketplace add DimwitLabs/grug-grug
/plugin install grug-grug@grug-grug
```

It also comes with [Dimwittery](https://github.com/DimwitLabs/Dimwittery), alongside the other Dimwit skills.

## Grug Friends

Grug not install friends for you. Grug work without them, but work better with them.

| Friend | What for | Without it |
|---|---|---|
| [Ponytail](https://github.com/DietrichGebert/ponytail) | Other reviewer in lead mode | Lead mode say so, then grug work alone |
| [no-comments](https://github.com/DimwitLabs/no-comments) | Full rule for judging comments | Grug use short rule he carry himself |
| [headroom](https://github.com/headroomlabs-ai/headroom) | Squeeze big output | Grug read in small parts by hand |

Ponytail:

```
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

no-comments:

```bash
git clone https://github.com/DimwitLabs/no-comments ~/.claude/skills/no-comments
```

## What Grug Bring Back

1. Complexity Demon Score (1-10), how strong demon today
2. Short grug talk about what grug see
3. Table of findings, what wrong, why matter, how fix
4. Plan of action, in order grug would swing club

Lead mode bring back less: one list of fixes that survive both reviewers, what got dropped and why, and short transcript of the talk.

## Grug Belief

Simple good. Complexity demon patient, wait for big brain to invite him in with "extensibility" and "just in case." Abstraction earned by real use case, not imagined one. When two use case become three, grug allow abstraction. Not before.

## Credit

Big brain concept "grug brained developer" belong to [grugbrain.dev](https://grugbrain.dev/). Grug just borrow club.
