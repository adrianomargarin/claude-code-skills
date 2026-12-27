---
name: github-workflows
description: Cria GitHub Actions workflows de CI/CD e release automation a partir de templates parametrizados — CI (lint + testes/coverage + badge), validação de Conventional Commits, versionamento com commitizen (pre-release rc e release estável), build/push de imagens Docker no ghcr.io e deploy manual via SSH (tag por texto livre, sem PAT). Use quando o usuário pedir para criar, recriar, restaurar ou adicionar workflows de GitHub Actions a qualquer projeto — ex.: "cria o workflow de CI", "configura release automation", "adiciona deploy por SSH", "recria os workflows de release".
---

# GitHub Workflows — release automation reutilizável

Skill para gerar GitHub Actions workflows a partir de templates parametrizados em
`templates/`. O núcleo reutilizável é o pipeline de release: **commitizen bump →
GitHub Release → build/push Docker no ghcr.io → deploy SSH informando a tag**.
Funciona em qualquer projeto; só o `ci.yml` assume stack Python (ajuste os
comandos de lint/test para outra linguagem).

## Fluxo de uso

1. **Descubra quais workflows** o usuário quer (um, vários ou todos — ver tabela).
2. **Reúna os valores dos placeholders** (tabela abaixo). Ordem de preferência:
   inspecionar o projeto (nome no `pyproject.toml`/`package.json`, `Dockerfile`,
   `requirements.txt`, versão de Python, `deploy.sh`), depois perguntar ao usuário o
   que faltar (host/caminho de deploy, nome da imagem, tag de exemplo). Não invente
   segredos nem paths de servidor.
3. **Substitua os `{{PLACEHOLDERS}}`** e escreva em `.github/workflows/<arquivo>.yml`.
   Não deixe nenhum `{{...}}` no arquivo final.
4. **Segunda imagem Docker** (opcional): se o projeto builda uma segunda imagem
   versionada junto (gateway/sidecar), cole `snippets/second-image.yml` no lugar do
   marcador `# {{SECOND_IMAGE_JOBS}}` em pre-release/release. Senão, remova esse
   marcador.
5. **Confirme antes de sobrescrever** workflows existentes.
6. Trabalhe em **branch dedicada com PR** (nunca commit direto na `main`).
7. Ao final, **liste os secrets** que o repositório precisa ter (seção abaixo).

## Workflows disponíveis

| Arquivo | Nome | Gatilho | O que faz | Depende de stack? |
|---------|------|---------|-----------|-------------------|
| `ci.yml` | CI | `push` | **lint** + **test** (coverage, com Postgres/Redis opcionais) + **update-badges** (só em `main`) | Sim — Python; adapte lint/test |
| `cz.yml` | Conventional Commits | `push` (qualquer branch) | `cz check` no range `origin/main..HEAD` (não bloqueia — `|| true`) | Não |
| `deploy.yml` | Deploy | `workflow_dispatch` | Deploy SSH: recebe a tag por texto livre, faz checkout dela e roda o script de deploy no servidor | Não |
| `pre-release.yml` | Pre-release | `push` em `main` + manual | `cz bump --prerelease rc` (encerra sem publicar se não houver commit elegível), GitHub pre-release, build/push Docker | Parcial (commitizen + Docker) |
| `release.yml` | Release | `workflow_dispatch` | Igual, com `cz bump` (release estável) | Parcial |

## Placeholders

| Placeholder | Onde | Significado | Exemplo |
|-------------|------|-------------|-----------------|
| `{{PYTHON_VERSION}}` | todos | Versão do Python no runner | `3.12` |
| `{{LINT_INSTALL}}` | ci | Comando p/ instalar o linter | `pip install ruff==0.15.0` |
| `{{LINT_CMD}}` | ci | Comando de lint | `ruff check .` |
| `{{DEPS_INSTALL}}` | ci | Instalar dependências | `pip install -r requirements.txt` |
| `{{TEST_CMD}}` | ci | Rodar testes + gerar `coverage.json` | `coverage run manage.py test` (+ `report`/`json`) |
| `{{DB_NAME}}`/`{{DB_USER}}`/`{{DB_PASSWORD}}` | ci | Credenciais do Postgres de serviço | `app`/`app`/`app` |
| `{{APP_IMAGE}}` | pre-release, release | Nome da imagem no ghcr.io (sem owner) | `my-app` |
| `{{DEPLOY_PATH}}` | deploy | Diretório do projeto no servidor | `/home/apps/my-app` |
| `{{DEPLOY_SCRIPT}}` | deploy | Comando de deploy no servidor | `bash deploy.sh` |
| `{{DEFAULT_TAG}}` | deploy | Tag de exemplo mostrada na descrição do input (apenas ilustrativa) | `0.1.0` |

Placeholders do snippet da 2ª imagem (`snippets/second-image.yml`): `{{SECOND_NAME}}`
(id do job, ex. `worker`), `{{SECOND_WATCH_PATH}}` (dir vigiado, ex. `worker`),
`{{SECOND_CONTEXT}}` (build context, ex. `./worker`), `{{SECOND_IMAGE}}` (nome da
imagem, ex. `my-app-worker`), `{{SECOND_IMAGE_TAG}}` (tag fixa, ex. `1.0.0`).

## Peças que precisam existir no projeto

- **CI/coverage:** `ci.yml` gera `coverage.json` e o job `update-badges` procura no
  `README.md` um badge no formato `coverage-<n>%25-<cor>`. Sem esse badge, o passo
  de `sed` não altera nada (não quebra, mas não atualiza).
- **commitizen:** `cz bump`/`cz check` exigem configuração de commitizen no projeto
  (`pyproject.toml` `[tool.commitizen]` ou `.cz.toml`) com `version` e
  `version_files`. Se não existir, crie/instrua antes. Para tags **sem** prefixo
  (`0.3.0` em vez de `v0.3.0`) use `tag_format = "$version"`; ao migrar de tags que
  já têm `v`, acrescente `legacy_tag_formats = ["v$version"]` para o bump reconhecê-las
  (senão dá `No tag matching configuration could be found`).
- **Docker:** `pre-release`/`release` fazem `docker build` do `context: .` — exige
  `Dockerfile` na raiz.
- **deploy.sh:** o `deploy.yml` chama `{{DEPLOY_SCRIPT}} <tag>` no servidor.
- **Django/system checks:** `manage.py test` roda os system checks; settings inválidos
  (ex.: `CSRF_TRUSTED_ORIGINS=*` no Django 4+) fazem o job de teste falhar — passe
  valores válidos no `env` do `ci.yml`. Testes que dependem de rede/credenciais
  externas devem ser marcados com `@tag('integration')` e excluídos no `{{TEST_CMD}}`
  com `--exclude-tag=integration`.

## Deploy: tag por texto livre (sem PAT)

O `deploy.yml` recebe a tag como **input de texto livre** (`type: string`) — você
digita a tag ao disparar o deploy. Não há dropdown auto-atualizado nem job
`update-deploy-options`.

**Por quê:** o `GITHUB_TOKEN` não pode criar/alterar arquivos em `.github/workflows/`
(trava de segurança do GitHub: _"refusing to allow a GitHub App to update workflow ...
without `workflows` permission"_). Manter um dropdown auto-atualizado exigiria editar o
`deploy.yml` via CI, o que só um PAT com escopo `workflow` faria. Texto livre elimina
essa dependência — sem PAT, sem marcadores `OPTIONS_*`, mais robusto.

## Pre-release resiliente

`pre-release.yml` roda a cada push na `main`. Se não houver commit `feat:`/`fix:`
desde a última tag (e o projeto não estiver já em pre-release), `cz bump` sai com
erro; o job trata isso e **encerra sem publicar** (`bumped=false` → `build-app` e
demais jobs pulados) em vez de ficar vermelho. Enquanto o projeto está em pre-release
(`X.Y.ZrcN`), **cada push na `main` gera um novo `rc`**; para sair, rode o
`release.yml` (estável).

## Secrets exigidos

- `deploy.yml`: `SSH_HOST`, `SSH_USER`, `SSH_KEY` (chave privada; a pública vai no `~/.ssh/authorized_keys` do usuário de deploy no servidor) e `SSH_PORT`.
- `pre-release.yml` / `release.yml`: **apenas o `GITHUB_TOKEN`** (automático). Nenhum
  PAT é necessário — o push do bump/tag na `main` usa `GITHUB_TOKEN` com
  `permissions: contents: write` (ok se a `main` não tiver branch protection
  restritiva; ela não pode editar arquivos de workflow, por isso o deploy é texto livre).
- Build/push no ghcr.io usa o `GITHUB_TOKEN` com `permissions: packages: write`.

Sempre avise o usuário, ao final, quais secrets precisam ser cadastrados no repositório.
