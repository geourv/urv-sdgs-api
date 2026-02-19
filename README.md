# URV SDGs API (JSON)

JSON dataset repository for the URV SDGs tracker web app.

## Structure

- `versions.json`: pointer to the active API version.
- `v1/meta.json`: snapshot metadata.
- `v1/index/*.json`: lightweight indexes for filters and selectors.
- `v1/centres_programs_detail/*.json`: aggregated data by centre.
- `v1/programmes-courses-detail/*.json`: aggregated data by programme.
- `v1/courses-detail/*.json`: per-course detail payloads.

## Recommended base URL

- `https://geourv.github.io/urv-sgds-api/`

## Update workflow (manual)

From the `urv-sdgs-tracker` repository:

```bash
rsync -a --delete dist/api/ ../urv-sgds-api/
cd ../urv-sgds-api
git add -A
git commit -m "api snapshot $(date -u +%F)"
git push
```

## Notes

This repository is intended to publish the current API snapshot.
Long historical snapshot tracking is not required.
