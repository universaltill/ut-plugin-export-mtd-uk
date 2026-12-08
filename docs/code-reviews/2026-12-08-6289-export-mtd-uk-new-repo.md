# Review — new repo ut-plugin-export-mtd-uk 1.0.0 (MTD VAT return export moved from tax-uk, ut-docs#6289)

Date: 2026-12-08 · Lane: `lane:local` (orchestrator, local gate) · Branch: `feat/6289-mtd-export-plugin` · Version 1.0.0 (new repo, no earlier tag)

Pre-flight: gofmt, go vet (host + wasip1), go test (incl. wasmrun under wazero), scripts/build.sh, validate.sh, guard-plugin-i18n.sh, package.sh pass locally.

## Findings

- Taxonomy: `canonical_type: export` (ADR-0002), repo name `ut-plugin-export-mtd-uk` (ADR-0009), one `export` entry on `eod_closes`; no `tax` hook or type, so it is never auto-installed (ADR-0172 section 6). Repo files match the siblings: README, LICENSE, CLAUDE.md, manifest, locales, scripts, CI/release/auto-tag/attribution workflows with the same action pins as tax-uk. Siblings have no CODEOWNERS.
- Permissions: `events:receive`, `sales:read`, `storage` and exactly one network host, `net:test-api.service.hmrc.gov.uk` (sandbox only; validate.sh refuses any other host and production is refused in `Settings.Validate`). Installed by choice only.
- No secrets in code: the `hmrc_*` settings are empty-default names; credentials are entered by the merchant. Boxes 1 and 6 are integer pence from archived day-closes (same logic as tax-uk `vatfigures`); Boxes 2/4/7/8/9 only from merchant settings; Fraud Prevention Headers omitted, never invented.
- Release: first publish of 1.0.0 happens through the repo's own pipeline after merge; signing in CI only.
