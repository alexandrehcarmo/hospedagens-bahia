# Site de hospedagens v2 (estático, gratuito)

Arquivos: `index.html` (layout + filtros + ordenação) e `listings.js` (dados dos 26 anúncios, com foto de capa).

## Publicar com domínio gratuito (escolha um)
- GitHub Pages: repositório público -> enviar os arquivos -> Settings > Pages > main / root. URL: `https://SEUUSUARIO.github.io/NOME-DO-REPO/`
- Netlify Drop (app.netlify.com/drop): arrastar a pasta. URL: `https://nome.netlify.app`
- Cloudflare Pages: upload direto. URL: `https://nome.pages.dev`

## Editar dados
Cada item de `listings.js` aceita: url, title, kind ("Espaço inteiro" ou "Quarto"), type, city, bairro, guests, bedrooms, baths, rating, reviews, tag, note, image. Campos null não aparecem.

## Pendências
- Anúncio 23 (flat na Vitória): o link abre a busca geral do Airbnb em vez do anúncio. Confira o link e preencha os dados.
- Bairro vazio em alguns anúncios: o Airbnb não informa o bairro exato; preencha `bairro` à mão.
