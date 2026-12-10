# Changelog

All notable changes are recorded here. Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.2.0] — 2026-12-10

Structure only. No change to the Operations or Workflows method content.

### Changed

- **Repository is the plugin.** `plugin.json` moved from `plugins/zuora-operations-and-workflows/.claude-plugin/` to `.claude-plugin/` at the root; the marketplace entry's `source` is now `./`. The `plugins/` folder is gone.
- **Skill path.** `skills/zuora-operations-and-workflows/SKILL.md` → `skills/SKILL.md`.
- **Router plus domains.** `SKILL.md` is now a short router (layers, routing table, tool table, cross-domain rules). The former Part 1 and Part 2 moved verbatim to `skills/references/domains/operations/operations.md` and `skills/references/domains/workflows/workflows.md`.
- **Reference files** moved under their owning domain folder; paths inside the domain files updated.
- **Version** lives in `plugin.json` only; removed from `marketplace.json`.

### Added

- `CHANGELOG.md`.
- Repository layout, versioning, and "adding a domain" sections in `README.md`.

### Removed

- The plugin-level `README.md` (merged into the root `README.md`).

---

## [0.1.0] — 2026-12-08

### Added

- Initial release: the `zuora-operations` and `zuora-workflow-creator` skills merged into one skill with six reference files, packaged as a plugin with a marketplace manifest.
