# Talvez Poesia

Blog migrado de `talvezpoesia.wordpress.com` para **Hugo `v0.173.2`** com o tema [PaperMod](https://github.com/adityatelange/hugo-PaperMod) via **Hugo Modules**, preparado para publicação via **GitHub Pages** em `https://talvezpoesia.mateusfccp.me/`.

## O que foi migrado e estruturado

- **17 posts** em Page Bundles (`content/posts/<slug>/index.md`) com URLs curtas em `/posts/:slug/` e `aliases` preservando todas as 17 URLs antigas do WordPress.com (`/:year/:month/:day/:slug/`, incluindo `/2015/04/06/59/` → `/posts/chuva/`).
- **10 imagens** mantidas em resolução nativa junto aos respectivos posts e servidas em **AVIF** responsivo via `<picture>` (configuração `[imaging.avif]` em `config/_default/hugo.toml`: `hint = "drawing"` 4:4:4, `quality = 80`, `encoderSpeed = 8`), com fallback automático e clique abrindo o arquivo original intacto; crédito `Arte: [autor](https://...)` em `cover.caption`.
- **Favicon original** em `static/favicon.png`.
- **Shortcode `{{< poema >}}`** (`layouts/_shortcodes/poema.html`): renderiza `<section class="poema" aria-label="Poema">` com tipografia serifada literária e preservação de quebras de linha (`hardWraps = true`), mantendo `<blockquote>` reservado para citações reais (como a do blog *Omelética* em *(poesia sem título)*).
- **Série Poética: O Sonho**: taxonomia `series` com **timeline cronológica opt-in** definida em `data/series/o-sonho.yaml` (outras séries sem arquivo em `data/series/` continuam usando uma lista simples automaticamente via `layouts/_partials/extend_post_content.html`).
- **Taxonomias saneadas**: categorias originais sem *"Sem categoria"* e tags enxugadas de 55 para 22 temas reais.
- **Recursos ativos**: tema claro fixo, busca local (Fuse.js em `/busca/`), arquivo por ano (`/arquivo/`), RSS, tempo de leitura, botões de compartilhamento e **Disqus** (`shortname = "talvezpoesia"`).
- **Saneamento do XML**: descartados os 5 pingbacks automáticos e a página `Sobre` placeholder; link quebrado em *Coroação* corrigido; links internos reescritos para `/posts/<slug>/`; links externos atualizados para `https://`.

## Rodar localmente

Pré-requisitos: **Hugo `0.173.2`** (definido em `.hugo-version`) e **Go** (para Hugo Modules).

```bash
hugo server -D
```

Para validar o build de produção:

```bash
HUGO_ENVIRONMENT=production hugo --gc --minify --printPathWarnings
```

## Escrevendo um novo poema

Crie uma pasta em `content/posts/meu-poema/` com `index.md` (e, se houver imagem, salve o arquivo na mesma pasta):

```markdown
---
title: "Título do Poema"
date: 2026-12-29T12:00:00-03:00
slug: "meu-poema"
categories:
  - "Poesia"
tags:
  - "amor"
cover:
  image: "capa.jpg"
  alt: "Descrição da imagem"
  caption: "Arte: [Autor](https://...)"
  relative: true
draft: false
---

{{< poema >}}
Primeiro verso
Segundo verso

Nova estrofe
Outro verso
{{< /poema >}}
```

## Publicação no GitHub Pages (`talvezpoesia.mateusfccp.me`)

### 1. Criar repositório e enviar o código

Crie o repositório `mateusfccp/talvezpoesia` no GitHub e faça push da branch `master`:

```bash
git remote add origin git@github.com:mateusfccp/talvezpoesia.git
git push -u origin master
```

### 2. Configurar DNS em `mateusfccp.me`

No painel de DNS do domínio `mateusfccp.me`, adicione:

| Tipo | Nome / Host | Destino / Valor |
| --- | --- | --- |
| `CNAME` | `talvezpoesia` | `mateusfccp.github.io` |

### 3. Ativar GitHub Pages

No repositório `mateusfccp/talvezpoesia`:

1. Vá em **Settings → Pages**.
2. Em **Build and deployment → Source**, selecione **GitHub Actions**.
3. Em **Custom domain**, informe `talvezpoesia.mateusfccp.me` e salve.
4. Após a propagação do DNS e emissão do certificado, marque **Enforce HTTPS**.

O workflow `.github/workflows/hugo.yaml` fará o build e deploy automático a cada push na branch `master`.

### 4. Configurar Disqus

1. Acesse [disqus.com/admin/create/](https://disqus.com/admin/create/).
2. Crie um novo site usando o shortname **`talvezpoesia`**.
3. Confirme o domínio `talvezpoesia.mateusfccp.me` nas configurações do Disqus.

*(Se quiser alterar o shortname, basta editar `[services.disqus]` em `config/_default/hugo.toml`.)*

## Transição gratuita no WordPress.com

Sem contratar o upgrade *Site Redirect*, o endereço `talvezpoesia.wordpress.com` não faz redirecionamento automático 301. Para guiar leitores antigos gratuitamente:

1. No painel do WordPress.com, crie um novo post (ou edite a página inicial) e fixe-o no topo (**Fixar no topo do blog**).
2. Sugestão de texto:

> **O Talvez Poesia mudou de endereço!**
>
> Todo o acervo de poemas agora vive em um novo espaço, mais rápido e sem anúncios:
>
> **[talvezpoesia.mateusfccp.me](https://talvezpoesia.mateusfccp.me/)**
>
> Atualize seus favoritos e nos vemos por lá!

3. Opcionalmente, adicione também um link direto para `https://talvezpoesia.mateusfccp.me/` no menu de navegação e na descrição do site antigo.
