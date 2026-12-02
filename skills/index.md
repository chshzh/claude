# Skills Index

> Skill catalog. Each entry links to the SKILL.md for that skill.
> Last updated: 2026-07-17 | Total skills: 26

## NCS / Firmware Workflow

- [chsh-sk-ncs-0-workflow](chsh-sk-ncs-0-workflow/SKILL.md) — Entry point for any NCS project work; orchestrates PRD → Specs → Code → QA phases
- [chsh-sk-ncs-1-pm-prd](chsh-sk-ncs-1-pm-prd/SKILL.md) — Interactive PRD authoring for NCS IoT projects
- [chsh-sk-ncs-2-dev-spec](chsh-sk-ncs-2-dev-spec/SKILL.md) — Translates a PRD into architecture.md and per-module engineering specs
- [chsh-sk-ncs-3-dev-coding](chsh-sk-ncs-3-dev-coding/SKILL.md) — Implements NCS project code from engineering specs
- [chsh-sk-ncs-3-dev-debug](chsh-sk-ncs-3-dev-debug/SKILL.md) — Debugs boot failures, WiFi issues, driver crashes, kernel hangs
- [chsh-sk-ncs-3-dev-memopt](chsh-sk-ncs-3-dev-memopt/SKILL.md) — Analyzes RAM/Flash usage, reduces footprint, debugs stack overflows
- [chsh-sk-ncs-4-test-verification](chsh-sk-ncs-4-test-verification/SKILL.md) — Verification: code review, static analysis, doc audit
- [chsh-sk-ncs-4-test-validation](chsh-sk-ncs-4-test-validation/SKILL.md) — Hardware validation (run anytime): PLAN → execute shell-first → REPORT with ZView memory watermarks
- [chsh-sk-ncs-env](chsh-sk-ncs-env/SKILL.md) — Sets up NCS environment and runs west build/flash commands
- [chsh-sk-ncs-migrate](chsh-sk-ncs-migrate/SKILL.md) — Upgrades/ports an NCS project to a newer SDK version
- [chsh-sk-ncs-clang-format](chsh-sk-ncs-clang-format/SKILL.md) — Runs clang-format on NCS/Zephyr code

## NCS Test Cases

- [chsh-sk-ncs-tc-memfault-log-debug](chsh-sk-ncs-tc-memfault-log-debug/SKILL.md) — Debugs missing or truncated Memfault log entries
- [chsh-sk-ncs-tc-wifi-throughput](chsh-sk-ncs-tc-wifi-throughput/SKILL.md) — Tests Wi-Fi throughput with zperf/iperf on nRF devices
- [chsh-sk-ncs-tc-nrf70-fw-stats](chsh-sk-ncs-tc-nrf70-fw-stats/SKILL.md) — Parses nRF70 rpu_sys_fw_stats blobs; interprets PHY/LMAC counters for disconnect/lockup diagnosis

## Git & Release

- [chsh-sk-ncs-git-commit](chsh-sk-ncs-git-commit/SKILL.md) — Plans and executes git commits; delegates to chsh-ag-git
- [chsh-sk-ncs-git-release](chsh-sk-ncs-git-release/SKILL.md) — Tags a release, watches CI, publishes firmware to GitHub

## Memfault

- [chsh-sk-memfault](chsh-sk-memfault/SKILL.md) — Symbol upload, OTA release, cohort deploy, crash trace decode

## Infrastructure

- [chsh-sk-router-control](chsh-sk-router-control/SKILL.md) — Controls lab routers (RT-BE92U, EX5700, GL-BE10000) for reconnection tests, failure simulation, and AP-generated wake-traffic fixes (GL tertf ARP polling)
- [chsh-sk-security-scan](chsh-sk-security-scan/SKILL.md) — Scans for credentials, tokens, and sensitive data before commits

## Memory / AI Tools

- [chsh-sk-llm-wiki](chsh-sk-llm-wiki/SKILL.md) — Builds and maintains a Karpathy-style LLM Wiki
- [chsh-sk-llm-wiki-maintain](chsh-sk-llm-wiki-maintain/SKILL.md) — Audits wiki health and lints pages (runs as scheduled routine)

## Skill Meta

- [chsh-sk-skill-create](chsh-sk-skill-create/SKILL.md) — Creates and authors new SKILL.md files
- [chsh-sk-skill-maintain](chsh-sk-skill-maintain/SKILL.md) — Audits and health-checks existing skills (runs as scheduled routine)

## Text & Docs

- [chsh-sk-txt-review](chsh-sk-txt-review/SKILL.md) — Polishes emails, messages, and customer-facing text

## Customer Success

- [chsh-sk-cs-engineer](chsh-sk-cs-engineer/SKILL.md) — Reviews customer-facing replies, triages reported issues, sounding board for customer care strategy

## Productivity

- [chsh-sk-grill-me](chsh-sk-grill-me/SKILL.md) — Relentlessly interviews the user to stress-test a plan, decision, or idea before they commit to it
