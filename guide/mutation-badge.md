---
title: Mutation Badge, cloud HTML report
type: guide
order: 80
---

# Mutation Badge, cloud HTML report

## Stryker Dashboard

Stryker Dashboard hosts a badge you can embed in your README and updates it with the scores Infection sends from CI. The Dashboard can also host the full report. [Infection’s HTML report](https://dashboard.stryker-mutator.io/reports/github.com/infection/infection/master)

![Infection MSI](https://img.shields.io/endpoint?url=https%3A%2F%2Fbadge-api.stryker-mutator.io%2Fgithub.com%2Finfection%2Finfection%2Fmaster)

### How to set it up

1. Set up CI for your repository. Infection uses `ondram/ci-detector` to identify the CI service. [Supported CI services](https://github.com/OndraM/ci-detector#supported-continuous-integration-servers)

2. Sign in with your GitHub account and enable the repository. The Dashboard generates an API key for it. [Stryker Dashboard](https://dashboard.stryker-mutator.io)

3. Pass the API key to the CI job as a secret environment variable named `INFECTION_DASHBOARD_API_KEY` or `STRYKER_DASHBOARD_API_KEY`.

4. In `infection.json5`, set `logs.stryker.badge` to the branch that should update the badge. This example uses a regular expression to match any branch starting with `release-`.

   ```json
   {
       "logs": {
           "stryker": {
               "badge": "/^release-.*$/"
           }
       }
   }
   ```

   For an exact branch match, use the branch name. For example, `"badge": "main"` updates the badge only on `main`.

   ::: warning
   Set one key under `logs.stryker`. To publish the HTML report and update the badge, use `report` in place of `badge`.
   :::

5. Run Infection in CI on a matching branch. After the run, copy the badge URL from the Dashboard into your README.

The hosted HTML report URL includes the repository owner, name, and branch.

`https://dashboard.stryker-mutator.io/reports/github.com/{username}/{repository_name}/{branch}`

## SVG badge

<span class="version-since">Unreleased</span>

Add `logs.svgBadge` to `infection.json5` to save the mutation score as an SVG.

```json
{
    "logs": {
        "svgBadge": "mutation-score.svg"
    }
}
```

Infection writes `mutation-score.svg` next to `infection.json5` when it reports the results. A README in the same directory can embed the file with a relative path.

```markdown
![Mutation score](mutation-score.svg)
```

### SVG badge options

This example sets every SVG badge option. It shows Covered Code MSI with the label `covered MSI`, a yellow threshold of 60%, and a green threshold of 85%.

```json
{
    "logs": {
        "svgBadge": {
            "path": "mutation-score.svg",
            "metric": "covered-msi",
            "label": "covered MSI",
            "thresholds": {
                "medium": 60,
                "high": 85
            }
        }
    }
}
```

Only `path` is required.

| Option | Accepted values and defaults |
| --- | --- |
| `metric` | `msi` (default) displays the [Mutation Score Indicator](./index.html#Mutation-Score-Indicator-MSI). `covered-msi` displays [Covered Code MSI](./index.html#Covered-Code-Mutation-Score-Indicator), which excludes mutants in uncovered code. |
| `label` | Text shown next to the score. Defaults to `mutation score` for `msi` and `covered code mutation score` for `covered-msi`. |
| `thresholds.medium` | Minimum score for yellow, from 0 to 100. Defaults to 50%. Scores below this threshold are red. |
| `thresholds.high` | Minimum score for green, from 0 to 100. Defaults to 90%. |

The `medium` threshold must be at or below `high`. When you set just one threshold, Infection adjusts the other as needed to keep them in order. For example, setting only `high` to 40 also lowers `medium` to 40. The badge chooses its color before rounding the displayed score down to a whole percent.

### Preview a badge

`debug:svg-badge` previews a score you supply without running mutation tests. This command saves a preview of 87.6% as `badge-preview.svg`.

```shell
infection debug:svg-badge 87.6 \
  --metric=covered-msi \
  --label="covered MSI" \
  --medium-threshold=60 \
  --high-threshold=85 > badge-preview.svg
```

![Green badge reading covered MSI 87%](/images/mutation-score-badge.svg)

### Publish the badge from GitHub Actions

If GitHub Actions generates the badge, you can commit the SVG next to your README and use the relative path above.

To update the badge from CI without a commit, upload the SVG to a stable, public HTTPS URL and use that URL in the README. The download URL from `actions/upload-artifact` requires a GitHub login and expires. [GitHub Actions artifact documentation](https://github.com/actions/upload-artifact#outputs)

If your workflow has the AWS CLI and credentials for the S3 bucket `acme-public-badges`, add this step after Infection runs. It uploads the badge on pushes to `main`.

```yaml
- name: Publish mutation score badge
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  run: |
    aws s3 cp mutation-score.svg s3://acme-public-badges/example-project/mutation-score.svg \
      --content-type image/svg+xml
```

If `badges.example.com` serves that bucket, the README can use the same URL after every upload.

```markdown
![Mutation score](https://badges.example.com/example-project/mutation-score.svg)
```
