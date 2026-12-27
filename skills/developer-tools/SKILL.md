---
name: developer-tools
description: >
  Cria landing pages e sites completos com Django no backend, painel administrativo Jazzmin,
  dashboard do cliente, SEO técnico completo, Docker para dev e produção (NGINX + Gunicorn +
  Postgres + Redis + Celery), segurança, monitoramento e módulos opcionais (blog, galeria,
  depoimentos, WhatsApp). Use este skill SEMPRE que o usuário pedir para criar uma landing page,
  site institucional, site de produto, site para cliente, ou qualquer variação — mesmo que diga
  apenas "cria um site para X", "quero uma landing page de Y", "faz o projeto do site do cliente Z",
  ou mencione Django + landing page em qualquer ordem. Também use quando o usuário pedir para
  adicionar funcionalidades a um projeto gerado por este skill (ex: "adiciona blog", "configura SEO").
---

# Skill: Landing Pages & Sites com Django

Este skill produz projetos completos e prontos para produção. Siga as fases em ordem.

---

## FASE 0 — Coleta de requisitos (sempre fazer antes de qualquer código)

Faça as perguntas **uma de cada vez**, de forma conversacional. Não dispare todas de uma vez.
Extraia do contexto o que o usuário já tiver informado — nunca repita uma pergunta já respondida.

**Ordem das perguntas:**

1. **Nome do projeto / cliente** — será o nome do diretório raiz e do pacote Django principal
2. **Frontend** — React ou HTML/CSS/JS puro?
3. **CMS** — o cliente vai editar conteúdo pelo painel? (sim completo / só campos pontuais / não)
4. **Módulos opcionais** — blog, galeria, depoimentos, WhatsApp flutuante? (pode ser nenhum)
5. **Identidade visual e briefing** — peça ao usuário que envie qualquer combinação de:
   - Arquivos (logo, brandbook, referências visuais, documento de briefing)
   - Texto descrevendo: paleta de cores, tipografia, tom de voz, público-alvo, diferenciais, seções desejadas
   - Se nada for fornecido, informe que o protótipo usará uma identidade visual genérica criativa e poderá ser ajustado depois

Após coletar as respostas, compile internamente um **resumo de identidade visual** com:
- Cores primária, secundária e de destaque (extraídas dos materiais ou definidas criativamente)
- Tipografia (fontes sugeridas com base no tom do projeto)
- Tom: formal / descontraído / técnico / emocional
- Seções confirmadas para o site

Use esse resumo como briefing para a Fase 1.

---

## FASE 1 — Protótipo visual (validação com o cliente)

Leia **obrigatoriamente** antes de gerar o protótipo:
→ `/mnt/skills/public/frontend-design/SKILL.md`
→ `references/performance.md` (LCP, CLS, fontes, imagens, acessibilidade)

- Gere um arquivo HTML único (`prototype.html`) com design completo e responsivo
- Aplique a identidade visual coletada na Fase 0 (cores, fontes, tom)
- **Aplique o checklist de performance desde o protótipo** — fontes self-hosted com preload, imagens WebP, `width`/`height` explícitos, `defer` em scripts
- Use dados fictícios realistas para o segmento do cliente
- Inclua todas as seções confirmadas: hero, features, depoimentos, galeria, contato, footer
- Adicione comentário no topo: `<!-- PROTÓTIPO DE VALIDAÇÃO — não é o código final -->`
- Entregue via `present_files` para o usuário aprovar antes de continuar

**Registre as decisões visuais do protótipo** (paleta exata, fontes, espaçamentos-chave) — elas serão replicadas no dashboard do cliente na Fase 3.

**Só avance para Fase 2 após aprovação do protótipo.**

---

## FASE 2 — Estrutura do projeto Django

Use a estrutura padrão do Django. O `manage.py` fica na raiz do projeto.
O pacote principal (settings, urls, wsgi) tem o mesmo nome do projeto.
**Não existe pasta `apps/`** — as apps ficam diretamente na raiz, lado a lado com o pacote principal.

### Site HTML/CSS/JS puro

```
{projeto}/                        ← raiz — aqui fica o manage.py
├── {projeto}/                    ← pacote principal Django
│   ├── settings.py               ← única settings (python-decouple + dj-database-url)
│   ├── urls.py
│   ├── wsgi.py
│   ├── asgi.py
│   ├── core/                     ← AbstractBaseModel, mixins, context processors
│   │   ├── templates/            ← templates base (base.html, partials/)
│   │   │   └── core/
│   │   │       ├── base.html
│   │   │       └── partials/
│   │   └── static/               ← static global (fonts, ícones compartilhados)
│   │       └── core/
│   ├── pages/                    ← landing page, seções, SEO
│   │   ├── templates/
│   │   │   └── pages/
│   │   └── static/
│   │       └── pages/
│   ├── dashboard/                ← painel do cliente (identidade visual do site)
│   │   ├── templates/
│   │   │   └── dashboard/
│   │   └── static/
│   │       └── dashboard/
│   ├── contacts/                 ← formulário de contato + Cloudflare Turnstile
│   │   ├── templates/
│   │   │   └── contacts/
│   │   └── static/
│   │       └── contacts/
│   ├── blog/                     ← opcional
│   │   ├── templates/
│   │   │   └── blog/
│   │   └── static/
│   │       └── blog/
│   ├── gallery/                  ← opcional
│   │   ├── templates/
│   │   │   └── gallery/
│   │   └── static/
│   │       └── gallery/
│   └── testimonials/             ← opcional
│       ├── templates/
│       │   └── testimonials/
│       └── static/
│           └── testimonials/
├── media/                        ← uploads (ignorado pelo git)
├── nginx/
│   └── nginx.conf
├── .github/
│   └── workflows/
│       ├── tests.yml             ← testes + ruff (push apenas)
│       ├── cz.yml                ← valida Conventional Commits (push apenas)
│       ├── release.yml           ← cria release/tag (workflow_dispatch)
│       ├── pre-release.yml       ← cria pre-release/tag (workflow_dispatch)
│       └── deploy.yml            ← deploy via SSH (release publicada ou workflow_dispatch com tag)
├── requirements.txt
├── requirements-dev.txt
├── Dockerfile
├── docker-compose.dev.yml
├── docker-compose.yml            ← produção
├── deploy.sh
├── .env.example
├── .gitignore
├── Makefile
└── manage.py
```

### Site com React

```
{projeto}/
├── {projeto}/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   ├── asgi.py
│   ├── core/
│   │   └── templates/            ← templates base (base.html para admin/painel)
│   │       └── core/
│   ├── pages/
│   ├── dashboard/                ← painel do cliente
│   │   ├── templates/
│   │   │   └── dashboard/
│   │   └── static/
│   │       └── dashboard/
│   ├── contacts/
│   ├── blog/                     ← opcional
│   ├── gallery/                  ← opcional
│   └── testimonials/             ← opcional
├── media/
├── frontend/                     ← projeto Vite + React
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── vite.config.js            ← proxy aponta para service web do Django
│   └── ...
├── nginx/
│   └── nginx.conf
├── .github/
│   └── workflows/
│       ├── tests.yml
│       ├── cz.yml
│       ├── release.yml
│       ├── pre-release.yml
│       └── deploy.yml
├── requirements.txt
├── requirements-dev.txt
├── Dockerfile
├── docker-compose.dev.yml
├── docker-compose.yml
├── deploy.sh
├── .env.example
├── .gitignore
├── Makefile
└── manage.py
```

Para detalhes de cada camada, leia o arquivo de referência correspondente:
- Configurações Django, requirements e Makefile → `references/django.md`
- Docker Compose (dev + prod), NGINX e deploy.sh → `references/infra.md`
- GitHub Actions workflows → `references/github.md`
- SEO técnico completo → `references/seo.md`
- Dashboard do cliente → `references/dashboard.md`
- Módulos opcionais → `references/modules.md`
- Segurança e monitoramento → `references/security.md`
- Performance & Core Web Vitals → `references/performance.md`

---

## FASE 3 — Ordem de geração dos arquivos

Gere nesta sequência para evitar dependências quebradas:

1. `requirements.txt` e `requirements-dev.txt`
2. `{projeto}/settings.py` + `.env.example`
3. `{projeto}/urls.py`, `wsgi.py`, `asgi.py`
4. `{projeto}/core/` (AbstractBaseModel, mixins, context processors)
5. `{projeto}/pages/` (models + admin + views + urls)
6. `{projeto}/contacts/` (form + Turnstile)
7. `{projeto}/dashboard/` (views, templates, urls — com identidade visual do site)
8. Módulos opcionais solicitados
9. `templates/` e `static/` de cada app, baseados no protótipo aprovado — templates base em `core/templates/core/`, templates de cada app em `{app}/templates/{app}/`, static de cada app em `{app}/static/{app}/`
10. `nginx/nginx.conf`
11. `Dockerfile`
12. `docker-compose.dev.yml`
13. `docker-compose.yml` (produção)
14. `deploy.sh`
15. `.github/workflows/tests.yml`
16. `.github/workflows/cz.yml`
17. `.github/workflows/release.yml`
18. `.github/workflows/pre-release.yml`
19. `.github/workflows/deploy.yml`
20. `Makefile`
21. `.gitignore`
22. `README.md`

Se frontend for React, gere também o projeto Vite em `frontend/` após o passo 9.

Para detalhes dos workflows GitHub Actions → `references/github.md`

---

## FASE 4 — Checklist de entrega

**Django**
- [ ] `django-jazzmin` em `INSTALLED_APPS` **antes** de `django.contrib.admin`
- [ ] `django-auditlog` instalado, configurado em `INSTALLED_APPS` e `AuditlogMiddleware` ativo
- [ ] `django-axes` instalado e configurado inteiramente via `python-decouple` no `settings.py`
- [ ] Admin customizado com logo, cores e menu lateral organizados via `JAZZMIN_SETTINGS`
- [ ] **Ícones Jazzmin**: cada app/model no menu lateral deve ter um ícone FontAwesome condizente com sua função — use `"icons"` dentro de `JAZZMIN_SETTINGS`. Exemplos de mapeamento semântico:
  - `pages` → `fas fa-file-alt`
  - `blog` → `fas fa-newspaper`
  - `contacts` / leads → `fas fa-envelope`
  - `gallery` → `fas fa-images`
  - `testimonials` → `fas fa-star`
  - `dashboard` → `fas fa-tachometer-alt`
  - `auth` (users/groups) → `fas fa-users-cog`
  - `auditlog` → `fas fa-history`
  - Adapte para qualquer app específica do projeto usando o ícone mais representativo da sua finalidade
- [ ] Dashboard do cliente em `/painel/` com identidade visual idêntica ao site (mesmas cores, fontes, estilo)
- [ ] Todos os models herdam de `AbstractBaseModel` (uuid, created_at, updated_at)
- [ ] `get_absolute_url()` implementado via `reverse()` em todos os models com página pública
- [ ] `SlugField` em todos os models com URL pública
- [ ] `createsuperuser` e setup inicial documentados no README
- [ ] **Nenhum** `config()` fora do `settings.py` — outros módulos usam `from django.conf import settings`
- [ ] DRF (`djangorestframework`) incluído **somente se explicitamente solicitado**
- [ ] `django-allauth` **não utilizado** — usar autenticação padrão do Django

**SEO**
- [ ] Model `SEOPage` com: title, meta_description, og_title, og_image, canonical_url, schema_type, noindex
- [ ] `{% block seo %}` nos templates com OG, Twitter Card, Schema.org JSON-LD
- [ ] Sitemap automático via `django.contrib.sitemaps`
- [ ] `robots.txt` servido via view Django (bloqueia `/admin/` e `/painel/`)
- [ ] GTM snippet no `<head>` e `<body>` (configurável via `.env`)

**Formulário de contato**
- [ ] Cloudflare Turnstile integrado (widget + verificação server-side)
- [ ] Rate limiting na view de contato
- [ ] Lead salvo no banco antes de disparar email
- [ ] Email de notificação assíncrono via Celery task
- [ ] Leads visíveis no admin Jazzmin e no dashboard do cliente

**Infraestrutura**
- [ ] `docker-compose.dev.yml`: Django + Postgres + Redis + Celery worker + Celery beat (sem portas expostas exceto web:8000)
- [ ] `docker-compose.yml`: apenas porta 80 do NGINX exposta ao host; todos os outros serviços na rede interna
- [ ] Único `Dockerfile` com UV para instalação de dependências; sem `EXPOSE` — porta declarada apenas no docker-compose
- [ ] `docker-compose.yml` usa imagem pré-buildada via `image: ${WEB_IMAGE}` — nunca `build: .`
- [ ] `command` do serviço `web` em produção contém **apenas** o gunicorn — migrate e collectstatic ficam no `deploy.sh`
- [ ] Volumes mapeados apenas para `static` e `media`
- [ ] Nenhuma variável sensível hardcoded — sempre via `.env` + `python-decouple`

**Segurança**
- [ ] Todas as configurações de segurança Django via `python-decouple` com defaults seguros
- [ ] `django-axes`: `AXES_FAILURE_LIMIT`, `AXES_COOLOFF_TIME`, etc. via `config()`
- [ ] Headers de segurança no NGINX (X-Frame, CSP, Referrer-Policy, Permissions-Policy)
- [ ] Compressão de imagens: `Pillow` + conversão automática para WebP no `save()`
- [ ] Sentry inicializado quando `SENTRY_DSN` estiver definido no `.env`

**CI/CD**
- [ ] `.github/workflows/tests.yml`: roda testes + ruff em todo **push** (qualquer branch)
- [ ] `.github/workflows/cz.yml`: valida Conventional Commits em todo push
- [ ] `.github/workflows/release.yml`: acionado manualmente (`workflow_dispatch`) pelo usuário; cria tag `vX.Y.Z` + GitHub Release
- [ ] `.github/workflows/pre-release.yml`: acionado manualmente (`workflow_dispatch`); cria tag `vX.Y.Z-rc.N` + GitHub Pre-Release
- [ ] `.github/workflows/deploy.yml`: dispara após release publicada **ou** via `workflow_dispatch` com input `tag_name`; conecta via SSH e executa `deploy.sh <tag>`

**Performance & Core Web Vitals** (ver `references/performance.md` para detalhes)
- [ ] Fontes self-hosted em `static/fonts/` com `font-display: swap`
- [ ] `<link rel="preload">` para cada `.woff2` **antes** do CSS principal no `<head>`
- [ ] Bootstrap/framework self-hosted — nunca CDN em produção
- [ ] CSS não-crítico (ícones, animações) carregado de forma assíncrona
- [ ] Scripts não-críticos com `defer`
- [ ] Imagens servidas em WebP via `<picture>` com fallback
- [ ] `width` e `height` explícitos em todas as imagens (previne CLS)
- [ ] `loading="lazy"` em imagens abaixo da dobra
- [ ] `fetchpriority="high"` na imagem principal do hero (LCP element)
- [ ] Contraste ≥ 4.5:1 para texto normal (WCAG AA)
- [ ] `alt` descritivo em imagens de conteúdo; `alt=""` em decorativas
- [ ] `aria-label` em links/botões que contêm apenas ícones

**Performance (infra)**
- [ ] Redis como cache backend (`django-redis`)
- [ ] `whitenoise` para static files
- [ ] GZIP habilitado no NGINX

---

## FASE 5 — Entrega final

Entregue os arquivos diretamente via `present_files`, **sem compactar**.
Apresente cada arquivo ou grupo de arquivos relacionados com uma breve descrição do que foi gerado.

Gere sempre um `deploy.sh` na raiz do projeto. O script deve:
- Receber o `IMAGE_TAG` como primeiro argumento (padrão: `latest`)
- Garantir a existência da rede Docker `proxy` (ou `$PROXY_NETWORK`)
- Buildar a imagem com o nome `{projeto}:$IMAGE_TAG`
- Derrubar os containers anteriores com `docker compose down`
- Subir os serviços com `WEB_IMAGE=$FULL_IMAGE docker compose up -d`
- Aguardar o Postgres ficar pronto com `pg_isready`
- Rodar `migrate`, `collectstatic` e `compilemessages` no container `web`
- Exibir ao final o nome do container NGINX na rede proxy

O script do usuário acima é o modelo de referência — adapte o nome do projeto e serviços conforme necessário. Não copie literalmente, gere para o projeto atual.

Ao final da entrega, exiba no chat um resumo com:
- Deploy em produção: `bash deploy.sh` ou `bash deploy.sh v1.0.0`
- Desenvolvimento local: `make dev`
- URL do admin: `reverse('admin:index')`  → `/admin/`
- URL do painel do cliente: `reverse('dashboard:home')` → `/painel/`
- Variáveis obrigatórias no `.env` para o projeto funcionar

---

## Regras gerais

- **Nunca** use SQLite — sempre Postgres, mesmo em dev
- **Nunca** hardcode secrets — sempre `python-decouple` (`config('VAR')`) **exclusivamente no `settings.py`**; outros módulos importam de `django.conf import settings`
- **Nunca** chamar `config()` fora do `settings.py` — toda configuração via decouple fica centralizada lá
- **Nunca** criar pasta `apps/` nem apps soltas na raiz — todas as apps ficam dentro de `{projeto}/`
- **Nunca** arquivos separados de settings — única `settings.py` com `decouple` e `dj-database-url`
- **Nunca** usar strings hardcoded para URLs — sempre `reverse()` ou `reverse_lazy()`
- **Nunca** usar imports inline dentro de métodos — usar `apps.get_model()` para referências lazy
- **Nunca** usar `build: .` no `docker-compose.yml` de produção — sempre `image: ${WEB_IMAGE}`
- **Nunca** colocar `EXPOSE` no Dockerfile — porta declarada apenas no docker-compose
- **Nunca** colocar `migrate` ou `collectstatic` no `command` do docker-compose — essas operações ficam apenas no `deploy.sh`
- **Sempre** usar UV para instalar dependências no Dockerfile
- **Sempre** herdar de `AbstractBaseModel` em todos os models de domínio
- **Sempre** usar `reverse()` / `reverse_lazy()` para URLs
- **Sempre** implementar `get_absolute_url()` via `reverse()` em models com página pública
- **Sempre** usar `SlugField` em models acessados por URL pública
- **Sempre** que um model tiver imagem, aplicar conversão WebP automática no `save()`
- **Sempre** usar o `.gitignore` padrão do GitHub para Python (https://github.com/github/gitignore/blob/main/Python.gitignore)
- **Sempre** replicar a identidade visual do site no dashboard do cliente (mesmas variáveis CSS, fontes, cores)
- **Sempre** incluir versões das libs no `requirements.txt` (ex: `Django==5.1.4`, não `Django`)
- **Templates**: ficam dentro de cada app em `{app}/templates/{app}/`; templates base ficam em `core/templates/core/`; **não existe pasta `templates/` na raiz**
- **Static**: ficam dentro de cada app em `{app}/static/{app}/`; **não existe pasta `static/` na raiz**
- **Nunca** usar `django-allauth` — autenticação padrão do Django é suficiente
- **Nunca** configurar DRF (`djangorestframework`) salvo quando **explicitamente solicitado** pelo usuário
- SSL é responsabilidade do Cloudflare — NGINX escuta apenas na porta 80
- No `docker-compose.yml` de produção: somente NGINX expõe porta; volumes mapeados apenas para `static` e `media`
- `vite.config.js`: proxy aponta para `http://web:8000` (nome do service no docker-compose), não para `localhost`
- Se React: projeto Vite em `frontend/`, proxy em dev aponta para o service `web`
- Se HTML/CSS/JS: templates Django com `{% block %}` bem estruturado
- CMS: se "depende do projeto", perguntar especificamente antes de modelar `pages/`
