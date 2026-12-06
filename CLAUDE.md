# maxautoshop
_Last verified: 2026-12-06._

maxautoshop is a static auto-service site; its README labels the project `mechanic`, and its live pages and assets are on `gh-pages`.
Product: maxautoshop; unit: WorldEnterpriseGroup, WEG portfolio.

## Build, test, run, ship
- The static site has no build or test command; `index.html` is its entry page on `gh-pages`.
- CI on `gh-pages` runs `check:local-refs`, which calls `scripts/check-new-missing-refs.sh`; it checks local references and does not build.
- GitHub Pages publishes from `gh-pages`; the pipeline does not deploy the site.

## Layout and traps
- Default branch `master` contains only README.md and LICENSE; the site, CI config, and separate `CLAUDE.md` are on `gh-pages`.
- The default branch is a metadata stub, not the website source.

See fleet standards at `~/.claude/CLAUDE.md` and ownership at `hypervoid/hyperharness/src/hyperharness/prompts/ownership.md`.
