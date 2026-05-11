# OpenFeature Downloads Dashboard

A live download stats dashboard for the [OpenFeature](https://openfeature.dev) ecosystem, built as a single self-contained HTML file.

**Live at:** https://jonathannorris.github.io/openfeature-downloads/

## What it shows

- Weekly npm download trends for all OpenFeature JavaScript SDKs and providers
- All-time download totals for .NET (NuGet), PHP (Packagist), and Ruby (RubyGems)
- Monthly download history for PHP and Ruby
- flagd release download counts

## Usage

Open the live URL above in any browser — no install or build step needed.

Data is fetched directly from public registry APIs (npm, NuGet, Packagist, RubyGems, GitHub) and cached in your browser for 1 hour so repeated visits are instant.

To force a refresh, click the **↻ Refresh** button in the top right.

## Updating

```bash
# Edit index.html, then:
git add index.html && git commit -m "Update dashboard" && git push
```

GitHub Pages deploys automatically within ~60 seconds of a push.
