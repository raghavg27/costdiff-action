# costdiff-action

GitHub Action for [`costdiff`](https://github.com/InferenceLabs/InferenceCI) —
replay your LLM scenarios on every PR, diff token cost against the baseline
branch, post a sticky comment, fail the check on regression.

```yaml
name: costdiff
on:
  pull_request:

jobs:
  costdiff:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }                # need history for merge-base
      - uses: InferenceLabs/costdiff-action@v1
        with:
          config-path: costdiff.yaml
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

That's it. On every PR, you get:

- A sticky `<!-- costdiff:comment -->` PR comment with the cost diff.
- A failing check if the diff exceeds the thresholds in your `costdiff.yaml`.

---

## Inputs

| name | default | description |
|---|---|---|
| `config-path` | `costdiff.yaml` | Path to your costdiff config. |
| `baseline-source` | `merge-base` | `merge-base` re-runs scenarios on the PR's merge-base. `main-artifact` downloads `costdiff-baseline` artifact. |
| `comment-on-pr` | `true` | Post or update a sticky PR comment. |
| `fail-on-regression` | `true` | Fail the job if exit code ≠ 0. |
| `python-version` | `3.11` | Python used to run `costdiff`. |
| `costdiff-version` | (latest) | Pin a specific `inferenceci` version. |
| `working-directory` | `.` | Where `costdiff.yaml` lives. |

## Outputs

| name | description |
|---|---|
| `exit-code` | `0` within thresholds, `1` regression, `2` input error. |
| `report-path` | Absolute path of the head report JSON. |
| `baseline-path` | Absolute path of the baseline report JSON. |
| `comment-body` | Path to the rendered markdown comment file. |

## Permissions

The action posts PR comments, so the workflow needs:

```yaml
permissions:
  contents: read
  pull-requests: write
```

## Baseline modes

### `merge-base` (default)

The action computes `git merge-base origin/<base_ref> HEAD`, checks out
that commit in a temporary git worktree, and runs scenarios there. This
gives a true apples-to-apples diff for the PR.

Requirement: `actions/checkout` must use `fetch-depth: 0` so the merge-base
is reachable.

If the baseline commit predates the introduction of `costdiff.yaml`, the
diff step is skipped with a warning instead of failing.

### `main-artifact`

If running scenarios twice per PR is too slow or expensive, run them once
on `main` (e.g. nightly), upload `baseline_report.json` as an artifact
named `costdiff-baseline`, and the action will download it on PRs.

Example main-branch workflow:

```yaml
name: costdiff-baseline
on:
  push: { branches: [main] }
  schedule: [{ cron: "0 4 * * *" }]
jobs:
  baseline:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }
      - run: pip install inferenceci
      - run: costdiff run --output baseline_report.json
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
      - uses: actions/upload-artifact@v4
        with:
          name: costdiff-baseline
          path: baseline_report.json
```

PR workflow uses `baseline-source: main-artifact`.

---

## Cost notes

Running scenarios in CI calls real LLM providers and costs real money. To
keep PR cost trivial:

- Use cheap models for routine scenarios (`gpt-4o-mini`, `claude-haiku-4-5`).
- Constrain `max_tokens`.
- Lean on prompt caching where you can.
- Move expensive scenarios to a nightly `main-artifact` baseline.

A typical 3-scenario × 3-runs suite usually costs **under one cent** per PR.

---

## Versioning

Pin to the major version (`@v1`) for automatic patches:

```yaml
- uses: InferenceLabs/costdiff-action@v1
```

Or pin to an exact tag for full reproducibility:

```yaml
- uses: InferenceLabs/costdiff-action@v1.0.0
```

---

## License

Proprietary. © 2026 InferenceLabs.
