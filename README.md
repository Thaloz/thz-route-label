# Thaloz Box route label

A GitHub Action that picks the `runs-on` label for a job on a [Thaloz Box](https://thz.sh) route. It gives the route's own Box label, or a CI vendor's label from the same route when Box's label leaves jobs waiting.

## Use

Run the pick in a small job, then use its label in the real one. The pick job needs `id-token: write`, because it proves the repository to Box with GitHub's OIDC token. It sends no secret.

```yaml
jobs:
  pick:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
    outputs:
      label: ${{ steps.route.outputs.label }}
    steps:
      - id: route
        uses: Thaloz/thz-route-label@v1
        with:
          route: ci
          size: default

  build:
    needs: pick
    runs-on: ${{ needs.pick.outputs.label }}
    steps:
      - run: echo "running on ${{ needs.pick.outputs.label }}"
```

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `route` | required | The route's name. |
| `size` | `default` | `small`, `default`, `large` or `xlarge`. |
| `api` | `https://api.thz.sh` | The Thaloz Box API. |
| `fallback` | empty | The label to use when Box cannot answer. Empty fails the step instead. |

## Outputs

| Output | Meaning |
|---|---|
| `label` | The `runs-on` label to use. |
| `pool` | The route's pool that offers it. |

The step's log names each pool Box skipped and why.
