# Changelog

All notable changes to FairPriceJudge are documented here. The format follows [Keep a Changelog](https://keepachangelog.com), and versions follow the deployment milestones of the contract.

## [0.2.0] - 2026-12-12

### Added

- Bradbury / Clarke deployment (chain 4221) as the primary network, contract `0xC10C514cAF75d29f972E9ddE8Bedd13c3D81425D`
- First verified Bradbury judgment: medium rice in Cianjur at Rp15000 judged FAIR against a Rp13000 to Rp16000 reference
- Architecture documentation in `docs/ARCHITECTURE.md`
- MIT license and repository housekeeping files

### Changed

- Contract migrated to the GenVM v0.6 Python runner used by Bradbury Phase 3 and Clarke, including the v0.6 import idiom and `gl.contract.Contract` base class
- Landing page now presents Bradbury as the primary deployment
- README rewritten with deployment table, explorer links, and roadmap

## [0.1.0] - 2026-12-12

### Added

- Initial `FairPriceJudge` Intelligent Contract with `judge_price` and `get_last_judgment`
- Studionet (61999) and Studio Next (61997) deployments
- Static landing page on GitHub Pages
