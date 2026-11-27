# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- `dkd/c2pa-reader` 0.3: invalid Content Credentials are explained in the backend
  (reason in the metadata form, warning after an upload); backend labels in German.
- `dkd/c2pa-reader` 0.2: the setup fetches the C2PA trust lists on every start
  (`c2pa:trust:update`; without network the demo starts anyway) and checks all files
  again, so the example image shows as signed by a signer on the C2PA trust list.
- `dkd/c2pa-reader` 0.1.1: images are checked for C2PA Content Credentials on
  upload, and the site set `dkd/c2pa-reader-badge` shows an AI notice under
  AI-generated images. `provenance-demo:image-credentials` adds an example
  (an image made with ChatGPT) to *The Biography of an Object*; the setup runs
  it on every start, so it also reaches the existing database of the public
  demo.
- DDEV project that installs itself on the first `ddev start`: TYPO3 14, the
  four provenance extensions, demo content, a site key and provenance records.
- Site package `provenance_demo_site`: page template in the look of
  cms-provenance.org with a record panel (conformance level, signature,
  facts) read from the page's own JSON-LD.
- Demo content about the history of collecting: six pages, ten facts, each
  checked against its cited source. Every page has a complete record with an
  author (a disabled account whose profile is the page *Editorial team*) and
  the cited articles as sources, so the site really reaches L4.
- XML sitemap and canonical URLs through `typo3/cms-seo` (level L1).
- `provenance-demo:import` command creating the page tree through DataHandler.
- CI: cold start in DDEV, then `verify_site.py` from the conformance suite
  must report every page as valid; Trivy scan.
- CI checks the audit endpoint with `check_endpoint.py`, the facts with
  `check_facts.py` and the level of every page with `check_site.py` from the
  conformance suite.
- Container image (`Dockerfile`) and mittwald container stack
  (`docker-compose.mittwald.yml`) for the public demo at
  demo.cms-provenance.org. The container saves its state after the setup and
  restores it every full hour (`Build/demo-reset.sh`); `Build/deploy-mittwald.sh`
  deploys an image. CI starts the image, checks it and pushes it to ghcr.io.
- The demo editors may not change their password or add a second factor:
  the login is shared.

### Fixed

- The author's profile URL (the author `@id` in every record) is built from the
  site base instead of naming `typo3-provenance-demo.ddev.site`, so the public
  demo no longer publishes the DDEV address. An existing installation, such as
  the public demo with its saved state, is corrected by `provenance-demo:import`
  on the next start.

### Changed

- The site base comes from `DEMO_SITE_URL`; DDEV sets it in `.ddev/config.yaml`.
  After pulling this change, run `ddev restart`.
