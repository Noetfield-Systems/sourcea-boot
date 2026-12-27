# sourcea-boot

[![validate-sourcea-boot](https://github.com/Noetfield-Systems/sourcea-boot/actions/workflows/validate-sourcea-boot-v1.yml/badge.svg)](https://github.com/Noetfield-Systems/sourcea-boot/actions/workflows/validate-sourcea-boot-v1.yml)

**One command. PASS or BLOCK before your agents run.**

## Run in 5 minutes

```bash
pip install sourcea-boot
sourcea-boot --json
```

Or clone for editable install:

```bash
git clone https://github.com/Noetfield-Systems/sourcea-boot.git
cd sourcea-boot
pip install -e .
sourcea-boot --json
```

Published on PyPI via GitHub Actions trusted publishing (OIDC — no long-lived token). See `docs/PYPI_TRUSTED_PUBLISHING_SETUP.md`.

Writes `BOOT_REPORT.json` in the current directory. Exit code `0` = PASS, `1` = BLOCK.

Expected output:

```text
$ sourcea-boot --json
SOURCEA_BOOT PASS ok=true
  [PASS] policy_version: ...
  [PASS] provider: ...
  [PASS] receipt_fresh: ...
  [PASS] queue_truth: ...
REPORT=BOOT_REPORT.json
```

## CI validation

Factory CI runs `scripts/validate-sourcea-boot-v1.sh` — four checks, PASS/BLOCK contract, `BOOT_REPORT.json` on disk.

## What it checks

| Check | Meaning |
|-------|---------|
| `policy_version` | Project policy / SSOT file not stale vs last brief |
| `provider` | LLM embedding provider configured (no fake-green hash mode when keys exist) |
| `receipt_fresh` | Last boot/gate receipt fresh (<8h) and ok |
| `queue_truth` | Agent queue head matches inbox truth (when queue files present) |

## SourceA factory mode

When run inside a SourceA monorepo (detects `SOURCEA_UNIFIED_PORTFOLIO_COMMERCIAL_SSOT_LOCKED_v3.1.md`), runs full factory spine checks against `~/.sina/`.

## Zero config

Works in any project. Optional config: `.sourcea-boot.json` in project root.

```json
{
  "policy_file": "POLICY.md",
  "receipt_path": ".sourcea/boot-receipt.json",
  "max_receipt_age_hours": 8
}
```

## Repository

https://github.com/Noetfield-Systems/sourcea-boot

## License

MIT · [SourceA](https://sourcea.com) · hello@sourcea.app


---

## From the same team

`sourcea-boot` is the free, open-source check. It is built and maintained by
[Noetfield Systems Inc.](https://noetfield.com), who also run [SourceA](https://sourcea.app).

If the problem you are actually trying to solve is *where is my operation losing time and money*
rather than *did this agent run safely*, these may be more useful than a CLI:

- **[Leak calculator](https://sourcea.app/calculator)** — free. Four numbers, and you get the annual dollar cost of one manual process. Embeddable on your own site.
- **[Operations audit checklist](https://sourcea.app/ops-audit-checklist)** — free. The complete twelve-step method, nothing held back.
- **[Ops Leak Finder](https://sourcea.app/toolkit)** — $29. The same method as a spreadsheet, with the rules already applied.
- **[Ops Health Audit](https://sourcea.app/audit)** — $750, delivered in five business days. Refunded in full if the leaks we find total less than the audit cost.
     
      - No affiliate links and no vendor money anywhere on that site. "Do nothing" is a normal conclusion.
      -

## Ecosystem Atlas navigation
This bootstrap/conformance CLI is indexed in the private [Noetfield ECOSYSTEM-ATLAS](https://github.com/Noetfield-Systems/ECOSYSTEM-ATLAS) as a supporting tool, not a runtime, scheduler or CRM.
