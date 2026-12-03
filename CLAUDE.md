# CLAUDE.md — kiro-leftwm

**This is kiro-leftwm-nemesis, the testing twin of `~/KIRO/kiro-leftwm`** (cloned with full history from production `7275045`,
2026-12-03). Package `kiro-leftwm-nemesis` (recipe `~/KIRO-PKG-BUILD-APPS/kiro-leftwm-nemesis`, flow `flow-kiro-leftwm-nemesis`,
nemesis_repo) provides/conflicts `kiro-leftwm`: an opt-in swap, never on an ISO list. Every change to this edition is
tested here first (Erik, 2026-12-03: a `-nemesis` twin for every tiling WM). **Hold:** nothing goes to production
until Erik promotes all KiroTux ISOs at once, after considerable testing.

**Sync production → twin before every flow:** `git fetch production && git merge production/main` (remote
`production` = `~/KIRO/kiro-leftwm`). **Differs from production:** its own session entry "Kiro LeftWM" (`usr/share/xsessions/kiro-leftwm.desktop` → `usr/bin/kiro-leftwm-session`)
  seeds `.config/leftwm` with `kiro-seed-config`, exports `DESKTOP_SESSION=leftwm` and runs `leftwm`; the upstream
  entry is hidden (`kiro-leftwm-hide-upstream-session` + pacman hook; the recipe's `.install` hides on install, un-hides
  on removal). The recipe depends on what the session needs to start, instead of leaving it to ATT's install list. Study: Kiro-HQ
`STUDIES/TWM-CONFIG-FOLDER-STUDY.md`; test plan `Kirotux/TWM-TWINS-TESTPLAN.md`. **Break test** every round:
`~/.bin/kirotux-break-test.sh --host <box-ip> kiro-leftwm-nemesis`.

## Project Overview
Educational/tutorial repository for leftwm (a tiling window manager written in Rust).
Part of the `~/EDU/` series — learning, experimentation, and demo material.

