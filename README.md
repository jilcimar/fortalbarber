# Fortal Barber 2027 — Landing page

Página estática (HTML + imagens) hospedada no GitHub Pages. Os botões de compra levam ao checkout em
https://eventos.marqueai.com.br/evento/fortal-barber-2027.

## Estrutura

```
index.html        página completa (CSS e JS embutidos)
assets/           imagens (palestrantes, mapa, decoração, logo, imagens de compartilhamento)
.nojekyll         serve os arquivos como estão, sem processamento do Jekyll
```

## Publicar

1. Commit e push na `main`.
2. No GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)`**.
3. Em cerca de 1 minuto a página fica disponível em https://jilcimar.github.io/fortalbarber/.

## Domínio personalizado

1. **Settings → Pages → Custom domain**: informe o domínio (isso cria o arquivo `CNAME` no repositório).
2. No DNS do domínio:
   - **Subdomínio** (ex.: `www.dominio.com.br`): registro `CNAME` → `jilcimar.github.io`
   - **Domínio raiz** (ex.: `dominio.com.br`): registros `A` →
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. Depois que o DNS propagar, marque **Enforce HTTPS**.
4. Troque `https://jilcimar.github.io/fortalbarber/` pelo domínio novo em `index.html`
   (link canônico, `og:url`, `og:image`, `twitter:image` e dados estruturados).

## Virada para o 1º lote (15/12/2026, 00h de Brasília)

Os preços, botões e textos da página trocam sozinhos via JavaScript. O que precisa de troca manual:

- Imagem de compartilhamento: trocar `og-fortal-barber-2027.jpg` por `og-fortal-barber-2027-lote1.jpg`
  nas tags `og:image`, `og:image:secure_url` e `twitter:image`.
- Textos de compartilhamento e SEO (`description`, `og:description`, `twitter:description`) e as
  ofertas nos dados estruturados, que ainda falam da pré-venda.
