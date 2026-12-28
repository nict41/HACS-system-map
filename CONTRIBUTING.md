# Contributing

Bug reports, ideas and pull requests are welcome. Please open an
[issue](https://github.com/nict41/HACS-system-map/issues) before starting on a
large change.

## Development

```bash
node test/system-map-card.test.mjs      # no dependencies
```

No build step: the card is evaluated against a stubbed DOM, covering config
defaulting, hardware discovery and its derived edges, the problem and count
joins, the status-bar thresholds, the emitted markup, and that every optional
section can be switched off without taking the card down.

To regenerate the README screenshot against fixture data:

```bash
npm install --no-save playwright
npx playwright install chromium   # or set PLAYWRIGHT_CHROMIUM_PATH
node tools/screenshot.mjs
```

## Versioning and releases

Releases follow [semantic versioning](https://semver.org/) and are listed in
[CHANGELOG.md](CHANGELOG.md). `VERSION` in `system-map-card.js` is the source
of truth: it's shown in the card header and logged to the browser console on
load.

**Releases are automatic.** Bump `VERSION`, add a `CHANGELOG.md` entry, and
push to `main`; the `Release` workflow runs the tests, creates the tag and
publishes the release. Nothing else to do - and because HACS installs from
releases, that's also what makes the update appear in HACS rather than
needing a manual redownload.

If a version has already been released the workflow does nothing, so ordinary
commits that don't touch `VERSION` are free. Publishing a release from the
GitHub website works too (Releases → Draft a new release → create the tag on
publish); the workflow attaches the card to it. A tag pushed by hand is
checked against `VERSION` and refused if the two disagree.
