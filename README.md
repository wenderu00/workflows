# workflows

Workflows reutilizáveis do GitHub Actions.

## `node-ci.yml`

Faz o checkout, instala o Node da versão em `.nvmrc`, roda `npm ci` e depois os scripts `lint`, `typecheck` e `test` (os que existirem no `package.json`).

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
jobs:
  ci:
    uses: wenderu00/workflows/.github/workflows/node-ci.yml@v1
    # with:
    #   scripts: lint format:check test:unit
```

O repo precisa de um `.nvmrc` e de um `package-lock.json`.
