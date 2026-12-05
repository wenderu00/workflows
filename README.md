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

## `docker-vps.yml`

Constrói a imagem Docker do projeto com o `Dockerfile` do próprio repo, publica em `ghcr.io/<dono>/<servico>:latest` (e em `:sha-<commit>`, para rollback) e atualiza o serviço na VPS (repo `wenderu00/vps`, em `~/vps`).

O `Dockerfile` precisa aceitar os build args `NODE_VERSION`, lido do `.nvmrc` ou do input `node-version` (padrão 22), e `NEXT_PUBLIC_BASE_PATH`, que é o input `base-path`. Sem os secrets da VPS, a imagem é publicada mas o deploy é pulado.

```yaml
name: Docker image
on:
  push:
    branches: [main]
  workflow_dispatch:
jobs:
  vps:
    uses: wenderu00/workflows/.github/workflows/docker-vps.yml@v1.2
    permissions:
      contents: read
      packages: write
    with:
      servico: algebrico
      base-path: /algebrico
    secrets: inherit
```

A imagem final serve o `out/` com nginx. O modelo de configuração fica em `docker/nginx-estatico.conf`: copie para `docker/nginx.conf` do projeto e use este estágio final no `Dockerfile`:

```dockerfile
# .gz ao lado de cada arquivo de texto, servidos pelo gzip_static do nginx.
RUN find out -type f \( -name '*.html' -o -name '*.js' -o -name '*.css' -o -name '*.txt' -o -name '*.json' -o -name '*.svg' \) -size +1k -exec gzip -9 -k {} +

FROM nginx:stable-alpine-slim
# Tira as páginas padrão da imagem (index.html e 50x.html): só o site fica servido.
RUN rm -rf /usr/share/nginx/html/*
COPY docker/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/out /usr/share/nginx/html
```

Antes do primeiro deploy, adicione o serviço e a rota no repo `vps`. Sem eles, o job `deploy` falha com "no such service", mas a imagem já fica publicada.
