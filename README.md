# hndrs shared GitHub configuration

## Require CI before merging

Add this job alongside your existing jobs. Replace the two example job IDs
with every job that must pass, and pin the workflow to a full commit SHA
from this repository.

```yaml
  ci:
    name: CI
    needs: [build, compatibility]
    if: always()
    permissions: {}
    uses: hndrs/.github/.github/workflows/ci-gate.yml@<full-commit-sha>
    with:
      results: ${{ toJSON(needs.*.result) }}
```

Keep `if: always()` so the gate runs even when a dependency fails or is
skipped. A failed, cancelled or skipped result fails the gate, as does an
empty list. Leave optional jobs out of `needs`. For a matrix, list the job
ID once. GitHub supplies its combined result.

After the workflow runs on a pull request, require `CI / Required checks`
in the target branch rules. Use this name only once per repository. Keep
external checks such as the SonarCloud quality gate required separately.
