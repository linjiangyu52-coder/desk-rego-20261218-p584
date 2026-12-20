# Salt Air Over the Policy Harbour

[![make.fun competition](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![rank](https://make.fun/badge/desk-spec-rego-20261218/linjiangyu52-coder/desk-rego-20261218-p584/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![reward](https://make.fun/badge/desk-spec-rego-20261218/linjiangyu52-coder/desk-rego-20261218-p584/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218)

An entry joining the [Rego in JavaScript desk round](https://make.fun/bounty/desk-spec-rego-20261218)
of the spec-rego campaign.

## What the campaign is

Rego — the policy language of the Open Policy Agent — rebuilt from scratch
in plain JavaScript, no dependencies, to a design the house published:
`DESIGN.md` and `design/dag.json` split the engine into leaves, each with
its weight, its parent leaves and its own files.  A leaf can be built once
its parents have landed; the desk runs every hidden case through the build
in one sandbox while a second sandbox, which never runs the submitted
code, checks each outcome against the one computed from OPA v1.23.0's
official image, confirms no already-passing case breaks, and runs a code
quality gate over the files.  The first valid build of each leaf takes its
weight in points.

## This entry

`DESK.json` holds exactly the campaign name, as the round requires:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

Beside it sit only this README and the MIT licence.  The leaf work itself
is done on the desk and sent as pull requests against the campaign
repository (or on the desk) while the 168-hour round opened on Friday
18 December 2026 is open — the entry is one file naming the campaign;
the work is done on the desk.

## Approach to a leaf

- Read the leaf's card first: its files, its parents, its weight.
- Touch only that leaf's own files and the shared core.
- Plain JavaScript, zero dependencies; match OPA's observable behaviour,
  including its undefined-versus-error distinctions, rather than its
  internals.
- Never break a case that already passes: regressions score nothing.

## Licence

MIT — see [LICENSE](LICENSE).
