# Manutenção do site

Site estático da MANOLOSLabs, sem etapa de build: os arquivos HTML e CSS são servidos como estão pelo GitHub Pages.

## Regras

- **Links sempre relativos** (`assets/style.css`, `../index.html`), para o site funcionar tanto em `https://manoloslabs.com.br/` quanto em `https://maanoel.github.io/manoloslabs-site/`.
- **Nenhuma requisição externa:** sem fontes da web, CDNs, analytics, cookies ou rastreadores. Privacidade é a promessa da marca.

## Política de privacidade do FocoBlock

A página `focoblock/privacidade/index.html` é a versão publicada de
`docs/legal/politica-de-privacidade.md`, do repositório do app (manoloslabs-blocker).

**Sempre que a política mudar no repositório do app, esta página precisa ser atualizada
no mesmo dia para ficar idêntica ao texto de lá**: mesmo conteúdo, mesmas seções e
mesmos marcadores (por exemplo, `[e-mail de contato]`) até que sejam preenchidos lá.
A conversão de Markdown para HTML é feita à mão, sem alterar o texto. Ao terminar,
atualize também a data `lastmod` da página em `sitemap.xml`.

A URL publicada desta página é a que vai na Play Console:
`https://manoloslabs.com.br/focoblock/privacidade/`.
