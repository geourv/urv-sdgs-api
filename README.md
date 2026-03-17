# URV SDGs API (JSON)

Static JSON API published for the URV SDGs dashboard.

## Current snapshot

- Latest version: `v1`
- Generated at: `2026-02-19T12:20:05Z`
- Source batch: `data/urv_teaching_guides/scraped-20251127`
- Coverage: 12 centres, 167 programmes, 4,951 courses

Detailed provenance for the scraping batch is embedded in `v1/meta.json`. The archival Zenodo concept DOI for the scraped teaching-guide corpus is <https://doi.org/10.5281/zenodo.17652176>, and the current published data release for batch `scraped-20251127` is version `2025.11.27`: <https://doi.org/10.5281/zenodo.17652441>.

## Structure

- `versions.json`: pointer to the active API version.
- `v1/meta.json`: snapshot metadata and scraping provenance.
- `v1/index/*.json`: lightweight indexes for filters and selectors.
- `v1/centres_programs_detail/*.json`: aggregated data by centre.
- `v1/programmes-courses-detail/*.json`: aggregated data by programme.
- `v1/courses-detail/*.json`: per-course detail payloads.

## Public endpoints

- API base URL: `https://geourv.github.io/urv-sdgs-api/`
- Dashboard consumer: `https://geourv.github.io/urv-sdgs-dashboard/`

## Update workflow (manual)

From the `urv-sdgs-tracker` repository:

```bash
rsync -a --delete dist/api/ ../urv-sdgs-api/
cd ../urv-sdgs-api
git add -A
git commit -m "api snapshot $(date -u +%F)"
git push
```

## Notes

This repository publishes the current API snapshot generated in `urv-sdgs-tracker`.
Long historical tracking of API snapshots is not required here; the archival channel for data releases is Zenodo.
