# Referência: Performance & Core Web Vitals

Todo frontend produzido deve atingir **LCP < 2.5s** e **CLS < 0.1**.
Aplique as práticas abaixo por padrão — não são opcionais.

---

## Por que cada item?

| Item | Impacto medido |
|---|---|
| Font preload | Elimina ~1.200ms da cadeia crítica HTML → CSS → woff2 |
| Bootstrap self-host | FCP 4.6s → 3.2s (elimina RTT do CDN) |
| Fontes self-host + swap | Remove dependência de fonts.googleapis.com |
| WebP logo | −38% tamanho (17.4KB → 10.8KB) |
| Contraste footer | Accessibility 95 → 100 |
| Bootstrap sem Popper | −20KB no bundle JS |

---

## Fontes

**Sempre self-host** — nunca carregar de fonts.googleapis.com em produção.

1. Baixe o `.woff2` da Google Fonts com User-Agent Chrome para obter o formato correto:
```bash
curl -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 \
  (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" \
  "https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" \
  -o fonts.css
# Baixe cada URL de .woff2 listada no fonts.css
```

2. Coloque os arquivos em `static/fonts/` e declare `@font-face` com `font-display: swap`:
```css
@font-face {
    font-family: 'Inter';
    font-style: normal;
    font-weight: 400;
    font-display: swap;
    src: url('/static/fonts/inter-400.woff2') format('woff2');
}
@font-face {
    font-family: 'Inter';
    font-style: normal;
    font-weight: 700;
    font-display: swap;
    src: url('/static/fonts/inter-700.woff2') format('woff2');
}
```

3. Adicione `<link rel="preload">` no `<head>` **antes** do CSS principal:
```html
<!-- Preload das fontes — deve vir ANTES do <link rel="stylesheet"> do CSS principal -->
<link rel="preload" href="{% static 'fonts/inter-400.woff2' %}" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="{% static 'fonts/inter-700.woff2' %}" as="font" type="font/woff2" crossorigin>

<!-- Só depois vem o CSS -->
<link rel="stylesheet" href="{% static 'css/main.css' %}">
```

Carregue apenas os pesos realmente usados na página.

---

## CSS

**Self-host frameworks** (Bootstrap, Bulma, etc.) — nunca via CDN em produção.

```bash
# Exemplo: baixar Bootstrap compilado
npm install bootstrap
cp node_modules/bootstrap/dist/css/bootstrap.min.css static/css/
cp node_modules/bootstrap/dist/js/bootstrap.bundle.min.js static/js/
# Se não usar tooltips/popovers, use bootstrap.min.js (sem Popper) → −20KB
```

CSS não-crítico (ícones, animações, Font Awesome): carregue assíncrono para não bloquear renderização:

```html
<!-- Carregamento assíncrono de CSS não-crítico -->
<link rel="preload" href="{% static 'css/icons.css' %}" as="style"
      onload="this.onload=null;this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="{% static 'css/icons.css' %}"></noscript>
```

Preconnect para domínios externos obrigatórios (ex: GTM, analytics):
```html
<link rel="preconnect" href="https://www.googletagmanager.com">
<link rel="preconnect" href="https://challenges.cloudflare.com">
```

---

## JavaScript

```html
<!-- Scripts não-críticos: sempre defer -->
<script defer src="{% static 'js/main.js' %}"></script>

<!-- Scripts de terceiros: defer ou async dependendo do caso -->
<script defer src="https://challenges.cloudflare.com/turnstile/v0/api.js"></script>
```

- Prefira Bootstrap sem Popper quando tooltips/popovers não forem usados (−20KB)
- Use vanilla JS para scroll effects, fade-in, auto-dismiss de alertas — evite jQuery ou bibliotecas pesadas para funcionalidades simples

---

## Imagens

### Formato WebP com fallback

```html
<picture>
    <source srcset="{% static 'images/hero.webp' %}" type="image/webp">
    <img src="{% static 'images/hero.jpg' %}"
         alt="Descrição da imagem"
         width="1200"
         height="600"
         fetchpriority="high">
         <!-- fetchpriority="high" apenas na imagem LCP (principal do hero) -->
</picture>
```

Imagens abaixo da dobra:
```html
<picture>
    <source srcset="{% static 'images/feature.webp' %}" type="image/webp">
    <img src="{% static 'images/feature.jpg' %}"
         alt="Descrição"
         width="600"
         height="400"
         loading="lazy">
</picture>
```

### Regras

- **Sempre** declarar `width` e `height` explícitos — previne CLS
- **Sempre** `loading="lazy"` em imagens abaixo da dobra
- **Sempre** `fetchpriority="high"` na imagem principal do hero (LCP element)
- **Nunca** servir imagem 2000px para exibir em 300px — dimensionar na resolução de display (2x para retina)
- Uploads via admin: conversão automática para WebP já está no `WebPImageMixin` do `core`

---

## Acessibilidade (impacta score Lighthouse)

```html
<!-- Contraste mínimo 4.5:1 para texto normal (WCAG AA) -->
<!-- ❌ #888 falha | ✅ #595959 passa em fundo branco -->

<!-- alt descritivo em imagens de conteúdo -->
<img src="foto.jpg" alt="João Silva, CEO da Empresa, sorrindo">

<!-- alt vazio em imagens decorativas -->
<img src="bg-pattern.svg" alt="">

<!-- aria-label em links/botões com apenas ícones -->
<a href="/instagram" aria-label="Instagram da empresa">
    <svg>...</svg>
</a>

<button type="button" aria-label="Fechar menu">
    <svg>...</svg>
</button>
```

Verificar contraste com a ferramenta: https://webaim.org/resources/contrastchecker/

---

## Checklist de performance (aplicar em todo protótipo e código final)

**Fontes**
- [ ] Fontes self-hosted em `static/fonts/` (`.woff2`)
- [ ] `@font-face` com `font-display: swap`
- [ ] `<link rel="preload">` para cada `.woff2` **antes** do CSS principal
- [ ] Apenas pesos usados na página foram baixados

**CSS**
- [ ] Bootstrap/framework self-hosted em `static/css/`
- [ ] CSS não-crítico carregado de forma assíncrona
- [ ] `<link rel="preconnect">` para domínios externos obrigatórios

**JavaScript**
- [ ] Scripts não-críticos com `defer`
- [ ] Bootstrap sem Popper quando popovers/tooltips não são usados

**Imagens**
- [ ] Imagens servidas em WebP com fallback `<picture>`
- [ ] `width` e `height` explícitos em todas as imagens
- [ ] `loading="lazy"` em imagens abaixo da dobra
- [ ] `fetchpriority="high"` na imagem LCP (hero)
- [ ] Imagens dimensionadas na resolução de display

**Acessibilidade**
- [ ] Contraste ≥ 4.5:1 para texto normal
- [ ] `alt` descritivo em imagens de conteúdo; `alt=""` em decorativas
- [ ] `aria-label` em links/botões com apenas ícones
