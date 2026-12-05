---
title: Mutation Badge, cloud HTML report
type: guide
order: 80
---

# Mutation Badge, cloud HTML report

## Stryker Dashboard

Stryker Dashboard hosts and updates the badge with the mutation scores Infection sends from CI. Your README embeds the badge using the URL from the Dashboard. Stryker Dashboard can also host the HTML report, as it does for [Infection’s mutation testing results](https://dashboard.stryker-mutator.io/reports/github.com/infection/infection/master).

![Infection MSI](https://img.shields.io/endpoint?url=https%3A%2F%2Fbadge-api.stryker-mutator.io%2Fgithub.com%2Finfection%2Finfection%2Fmaster)

### How to set it up

Take these steps to enable the mutation score badge / cloud HTML report on your repository:

1. Make sure you have enabled a continuous integration service for your project. We use [`ondram/ci-detector`](https://github.com/OndraM/ci-detector) to detect continuous-integration services. Feel free to request an additional integration there if the list of [currently supported continuous-integration servers](https://github.com/OndraM/ci-detector#supported-continuous-integration-servers) does not contain a service you require.

2. Go to https://dashboard.stryker-mutator.io and sign in with your GitHub account.

3. Enable a repository for which you want to create a mutation badge / cloud HTML report. Stryker Dashboard will generate a key for you automatically.

4. Provide the API key for your project as a secret environment variable - either `INFECTION_DASHBOARD_API_KEY` or `STRYKER_DASHBOARD_API_KEY` can be used.

5. Configure the `stryker` logger in your `infection.json5` file:

    ```json
    {
        "logs": {
            "stryker": {
                "badge": "/^release-.*$/",
                // or:
                "report": "/^release-.*$/"
            }
        }
    }
    ```

    > You can use either `badge` or `report`, but not both.
    >
    > Using HTML report automatically enables badge on Stryker Dashboard.

    If you provide a value that is not a regular expression starting and ending with `/`, a direct match will be performed:

    ```json
    {
        "logs": {
            "stryker": {
                "badge": "main"
            }
        }
    }
    ```

7. Force a build by running:

   ```shell
   $ git push origin main
   ```

The hosted HTML report URL follows the pattern:

`https://dashboard.stryker-mutator.io/reports/github.com/{username}/{repository_name}/{branch}`

To get the badge image, go to Stryker Dashboard and copy the link there. Don't forget to add it to your readme file.

That's it! Hope you like it.

## SVG badge

<span class="version-since">Unreleased</span>

Infection can write the mutation score from a run to a standalone SVG file that you can embed in your README.

If your README and `infection.json5` are both in the project root, add the following `svgBadge` setting under `logs` to write `mutation-score.svg` alongside them.

```json
{
    "logs": {
        "svgBadge": "mutation-score.svg"
    }
}
```

Infection writes the badge when it reports the mutation testing results. It resolves relative paths from the directory containing the configuration file. If you commit the generated SVG alongside your README, the README can embed it with a relative path.

```markdown
![Mutation score](mutation-score.svg)
```

### SVG badge options

This `logs` example sets every option available in the `svgBadge` object. It writes Covered Code MSI to `mutation-score.svg` and displays the score in yellow from 60% and green from 85%.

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

Only `path` is required. The other options use these defaults.

| Option | Accepted values and defaults |
| --- | --- |
| `metric` | `msi` (default) displays the [Mutation Score Indicator](./index.html#Mutation-Score-Indicator-MSI). `covered-msi` displays [Covered Code MSI](./index.html#Covered-Code-Mutation-Score-Indicator), which excludes mutants in uncovered code. |
| `label` | Text shown next to the score. Defaults to `mutation score` for `msi` and `covered code mutation score` for `covered-msi`. |
| `thresholds.medium` | Minimum score for yellow, from 0 to 100. Defaults to 50%. Scores below this threshold are red. |
| `thresholds.high` | Minimum score for green, from 0 to 100. Defaults to 90%. |

The `medium` threshold must be at or below `high`. If you supply a single threshold that crosses the other threshold's default, Infection moves the omitted threshold to match it. For example, setting only `high` to 40 moves `medium` to 40 as well. The badge chooses its color before rounding the displayed score down to a whole percent.

### Preview a badge

`debug:svg-badge` renders a badge from a score you supply, without running mutation tests. Run the command below to save the preview as `badge-preview.svg` in the current directory.

```shell
infection debug:svg-badge 87.6 \
  --metric=covered-msi \
  --label="covered MSI" \
  --medium-threshold=60 \
  --high-threshold=85 > badge-preview.svg
```

The preview displays 87% in green because the supplied score exceeds the 85% threshold.

![Example badge reading covered MSI 87%](/images/mutation-score-badge.svg)

### Publish the badge from GitHub Actions

You can commit the SVG generated by GitHub Actions alongside your README and embed it with the relative image path shown above. The README shows the score from the most recently committed badge.

A workflow can publish the SVG at the same public HTTPS URL after each run on the default branch. The README keeps that URL as the score changes, and the SVG can stay out of version control. The download URL from `actions/upload-artifact` requires a GitHub login and expires, so the README needs a separate URL for the image. [GitHub Actions artifact documentation](https://github.com/actions/upload-artifact#outputs)

For example, suppose your workflow can write to the S3 bucket `acme-public-badges` using the AWS CLI and `https://badges.example.com` serves objects from that bucket. Add this step after the Infection step. It publishes only on pushes to `main`, the default branch in this example.

```yaml
- name: Publish mutation score badge
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  run: |
    aws s3 cp mutation-score.svg s3://acme-public-badges/example-project/mutation-score.svg \
      --content-type image/svg+xml
```

The object key `example-project/mutation-score.svg` becomes the path in the README image URL. Each upload replaces the SVG at that key.

```markdown
![Mutation score](https://badges.example.com/example-project/mutation-score.svg)
```
