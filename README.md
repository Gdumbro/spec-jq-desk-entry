# spec-jq desk entry

[![make.fun · desk-spec-jq-20261127](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/Gdumbro/spec-jq-desk-entry/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/Gdumbro/spec-jq-desk-entry/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)

Entry for the make.fun desk campaign "jq in JavaScript, built to a design"
(round `desk-spec-jq-20261127`). Referral: zdpccb6x

This repository holds only the entry itself: a `DESK.json` naming the
`spec-jq` campaign. It carries no implementation work — the work is built
leaf by leaf on the campaign desk and sent as leaf submissions, one finding
at a time, against the public design in
[makedotfun/spec-jq](https://github.com/makedotfun/spec-jq).

## How the round works

- The campaign builds one jq 1.8.2 clone in plain JavaScript, cut into
  weighted leaves by `design/dag.json`.
- A leaf is credited to the first valid build by receipt; later valid builds
  of the same leaf are duplicates and score nothing.
- Points come only from leaves credited during the round's 72-hour window.

## Entry

- `DESK.json` — `{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}`
- `LICENSE` — MIT

## Status

- Round deadline: 2 December 2026, 02:00 WIB (1 December 2026, 19:00 UTC).
- First leaf target after the G01 pipeline lands: `L06-access` (5 points,
  `.foo`, `.["foo"]`, `.[e]`, slices), then `L12-call` (3 points).
