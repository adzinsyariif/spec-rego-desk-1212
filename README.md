# Rego in JavaScript — desk round entry

[![Rego desk round](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![Rank](https://make.fun/badge/desk-spec-rego-20261211/adzinsyariif/spec-rego-desk-1212/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![Reward](https://make.fun/badge/desk-spec-rego-20261211/adzinsyariif/spec-rego-desk-1212/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

This repository is the entry for the make.fun desk round
**"Rego in JavaScript desk round: Friday 11 December 2026"**
([bounty page](https://make.fun/bounty/desk-spec-rego-20261211)).

The entry itself carries no work — it is a single file, `DESK.json`, naming
the `spec-rego` campaign. The work happens on the campaign's desk: the round
rebuilds Rego, the Open Policy Agent's policy language, in plain JavaScript
(ES modules, Node, no dependencies, no I/O) to the house design published in
the campaign repository, one leaf of the design per submission, each checked
on hidden cases against OPA v1.23.0's own outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

Points come from leaves the desk credits to this account while the round is
open (11–18 December 2026); the first valid build of each leaf takes its
weight in points, and the 50 highest-point entries share the $250 pot.

The campaign repository with the design (`DESIGN.md`, `design/dag.json`) is
[makedotfun/spec-rego](https://github.com/makedotfun/spec-rego).
