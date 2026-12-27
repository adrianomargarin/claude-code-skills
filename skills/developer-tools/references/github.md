# Referência: GitHub Actions Workflows

## .github/workflows/tests.yml

Roda **apenas em push** (qualquer branch). Executa testes Django + ruff.

```yaml
name: Tests & Lint

on:
  push:
    branches: ["**"]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_DB: test_db
          POSTGRES_USER: test_user
          POSTGRES_PASSWORD: test_pass
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    env:
      SECRET_KEY: ci-secret-key-not-for-production
      DEBUG: "True"
      DATABASE_URL: postgres://test_user:test_pass@localhost:5432/test_db
      REDIS_URL: redis://localhost:6379/0
      ALLOWED_HOSTS: localhost,127.0.0.1

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install UV
        uses: astral-sh/setup-uv@v3

      - name: Install dependencies
        run: uv pip install --system -r requirements-dev.txt

      - name: Run ruff
        run: ruff check .

      - name: Run tests
        run: python manage.py test --no-migrations --verbosity 2
```

---

## .github/workflows/cz.yml

Valida que todo commit segue o padrão Conventional Commits (Commitizen).
Roda em push para qualquer branch.

> Requer `pyproject.toml` com `[tool.commitizen]` configurado e `commitizen` no `requirements-dev.txt`.

```yaml
name: Commitizen Check

on:
  push:
    branches: ["**"]

jobs:
  commitizen:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install commitizen
        run: pip install commitizen

      - name: Check commit messages
        run: cz check --rev-range origin/main..HEAD || true
```

**`pyproject.toml` — configuração mínima do Commitizen:**

```toml
[tool.commitizen]
name = "cz_conventional_commits"
version = "0.1.0"
tag_format = "v$version"
update_changelog_on_bump = true
```

**Adicionar ao `requirements-dev.txt`:**
```
commitizen==3.29.1
```

---

## .github/workflows/release.yml

Acionado **manualmente pelo usuário** via `workflow_dispatch`.
O usuário informa a versão e o workflow cria a tag + release no GitHub.

```yaml
name: Release

on:
  workflow_dispatch:
    inputs:
      version:
        description: "Versão da release (ex: v1.2.3)"
        required: true
        type: string

jobs:
  release:
    runs-on: ubuntu-latest

    permissions:
      contents: write

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Validate version format
        run: |
          if ! echo "${{ inputs.version }}" | grep -qP '^v\d+\.\d+\.\d+$'; then
            echo "Versão inválida: '${{ inputs.version }}'. Use o formato vX.Y.Z"
            exit 1
          fi

      - name: Create Git tag
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git tag ${{ inputs.version }}
          git push origin ${{ inputs.version }}

      - name: Create GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ inputs.version }}
          generate_release_notes: true
          prerelease: false
```

**Como usar:** GitHub → Actions → Release → Run workflow → informar a versão.

---

## .github/workflows/pre-release.yml

Acionado **manualmente pelo usuário** via `workflow_dispatch`.
Cria uma pre-release marcada como pré-lançamento no GitHub (RC, beta, alpha).

```yaml
name: Pre-Release

on:
  workflow_dispatch:
    inputs:
      version:
        description: "Versão da pre-release (ex: v1.2.0-rc.1, v2.0.0-beta.1)"
        required: true
        type: string

jobs:
  pre-release:
    runs-on: ubuntu-latest

    permissions:
      contents: write

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Validate pre-release version format
        run: |
          if ! echo "${{ inputs.version }}" | grep -qP '^v\d+\.\d+\.\d+-(alpha|beta|rc)\.\d+$'; then
            echo "Versão inválida: '${{ inputs.version }}'."
            echo "Use: v1.0.0-rc.1 | v1.0.0-beta.1 | v1.0.0-alpha.1"
            exit 1
          fi

      - name: Create Git tag
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git tag ${{ inputs.version }}
          git push origin ${{ inputs.version }}

      - name: Create GitHub Pre-Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ inputs.version }}
          generate_release_notes: true
          prerelease: true
```

**Como usar:** GitHub → Actions → Pre-Release → Run workflow → informar a versão (ex: `v1.2.0-rc.1`).

---

## .github/workflows/deploy.yml

Dispara automaticamente após qualquer release ser publicada.
Também pode ser acionado **manualmente** informando a tag que deve ser deployada.

```yaml
name: Deploy

on:
  release:
    types: [published]
  workflow_dispatch:
    inputs:
      tag_name:
        description: "Tag a fazer deploy (ex: v1.2.3 ou v1.2.0-rc.1)"
        required: true
        type: string

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Resolve tag name
        id: tag
        run: |
          if [ "${{ github.event_name }}" = "workflow_dispatch" ]; then
            echo "tag=${{ inputs.tag_name }}" >> $GITHUB_OUTPUT
          else
            echo "tag=${GITHUB_REF#refs/tags/}" >> $GITHUB_OUTPUT
          fi

      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: ${{ secrets.SSH_PORT || 22 }}
          script: |
            cd ${{ secrets.DEPLOY_PATH }}
            git fetch --tags
            git checkout ${{ steps.tag.outputs.tag }}
            bash deploy.sh ${{ steps.tag.outputs.tag }}
```

**Como usar manualmente:** GitHub → Actions → Deploy → Run workflow → informar a tag.

### Secrets necessários no GitHub

Configurar em `Settings → Secrets and variables → Actions`:

| Secret | Descrição |
|---|---|
| `SSH_HOST` | IP ou domínio do servidor |
| `SSH_USER` | Usuário SSH (ex: `deploy`) |
| `SSH_PRIVATE_KEY` | Chave privada SSH (conteúdo do `~/.ssh/id_rsa`) |
| `SSH_PORT` | Porta SSH (padrão: 22) |
| `DEPLOY_PATH` | Caminho do projeto no servidor (ex: `/opt/{projeto}`) |

### Setup no servidor

```bash
adduser deploy
usermod -aG docker deploy

mkdir -p /home/deploy/.ssh
echo "CHAVE_PUBLICA_AQUI" >> /home/deploy/.ssh/authorized_keys
chmod 700 /home/deploy/.ssh
chmod 600 /home/deploy/.ssh/authorized_keys

git clone https://github.com/seu-usuario/{projeto}.git /opt/{projeto}
chown -R deploy:deploy /opt/{projeto}
```

---

## Fluxo completo

```
push (qualquer branch)
  ├─► tests.yml        — testes + lint
  └─► cz.yml           — valida mensagens de commit (Conventional Commits)

Usuário aciona manualmente:
  ├─► release.yml      — cria tag vX.Y.Z + GitHub Release (produção)
  └─► pre-release.yml  — cria tag vX.Y.Z-rc.N + GitHub Pre-Release (homologação)

Após release publicada (ou acionamento manual):
  └─► deploy.yml       — SSH → git checkout <tag> → bash deploy.sh <tag>
```
