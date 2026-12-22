# Changelog

All notable changes to Stux.Dev GitHub Pages Redirect (stuxdev.github.io) are documented here.

Each release's sections come in this order: Added, Changed, Fixed, Removed, Security, Deprecated. This project uses [Date Versioning](https://datevers.ing) since v26.10.23 (`YY.MM.DD`, the UTC release date, with `-1`, `-2`… for later releases the same day); earlier releases used [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v26.12.22-1

### Changed

- The README's footer is the standard Stux.Dev one, the same in every Stux.Dev repository: built and maintained by Stux.Dev, hosted by Stuxedo, part of the Stux.Group brand of businesses.

## v26.12.22

### Fixed

- The README footer called Stux.Group a "Brand of Companies"; it's the Stux.Group brand of businesses.

## v26.11.15

### Changed

- Releases go live through a `staging` branch: `test` → `staging` → `main`, each step a pull request reviewed and merged by Leo. Nothing is pushed to `staging` or `main` directly. `commit.sh` / `commit.bat` now refuse to run on `staging` or `main`, and after tagging they print the push command and both `gh pr create` commands. CONTRIBUTING has a "Branches and going live" section, the README's Versioning section says so, and CI also runs on `staging` (deploys stay on `main`).

## v26.11.06-1

### Added

- A `test` branch. Work happens on `test`, and changes reach `main` only through a pull request from `test`, which needs CI to pass and is reviewed and merged by Leo; release commits and tags are made on `test` and go live when it's merged. CONTRIBUTING has a Branches section, its release steps end by pushing `test` and opening that pull request, and the README's Versioning section says so.
- `.github/workflows/ci.yml`, which runs `tests/version.sh` on pushes to `main` and `test` and on pull requests.

## v26.11.06

### Changed

- The README and CONTRIBUTING call this template by its full name, Stux.Dev GitHub Pages Redirect, as services.stux.dev
  does, and their logos follow GitHub's light or dark theme.
- The README's Configuration section shows the lines actually in `index.html` (which redirect to github.com/StuxDev),
  and says the visitor's path isn't carried over. The feature list no longer claims it is.
- The README's footer matches the other Stux.Dev repositories, and its License section gives the copyright holder,
  Stux.Group.
- This changelog's intro gives the house section order instead of citing Keep a Changelog, whose order differs.

## v26.10.23

### Added

- `tests/version.sh`, which checks that `VERSION.md` is a valid Date Version, a real calendar date not in the future, and the same as the newest entry in this changelog

### Changed

- Switched from Semantic Versioning to [Date Versioning](https://datevers.ing): releases are numbered by their UTC release date as `YY.MM.DD`, with `-1`, `-2`… for later releases the same day. This release follows v1.0.1
- `commit.sh` and `commit.bat` refuse a `VERSION.md` that isn't a valid Date Version or is dated in the future (UTC), and warn when it's dated before today
- `README.md` and `CONTRIBUTING.md` describe Date Versioning and the release steps

## v1.0.1

### Fixed
- GitHub Pages was using the legacy branch-deploy build system, which can silently stop auto-deploying with no error recorded anywhere (discovered on SeasonalOverlaysLibrary — its live site served stale content for over an hour with no visible failure). Switched to GitHub Actions-based Pages deployment (`.github/workflows/pages.yml`), making every deploy an ordinary, observable CI run instead.

## v1.0.0

### Added
- Initial GitHub Pages redirect repo for Stux.Dev, redirecting `stuxdev.github.io` to `github.com/StuxDev` — `VERSION.md`/`CHANGELOG.md`/`CONTRIBUTING.md`/`commit.sh`+`commit.bat` added, following the standard release-flow convention used across other Stux.Group family repos.
