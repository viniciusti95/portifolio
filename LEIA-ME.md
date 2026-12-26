# Portfólio Vinicius Ferreira: site em 3 idiomas

Cada idioma tem a sua própria página, que é o que faz o Google mostrar o site para quem busca em português, inglês ou espanhol.

| Idioma | Arquivo | Endereço (GitHub Pages) |
|---|---|---|
| Português | `index.html` | https://viniciusti95.github.io/portifolio/ |
| English | `en/index.html` | https://viniciusti95.github.io/portifolio/en/ |
| Español | `es/index.html` | https://viniciusti95.github.io/portifolio/es/ |

Também estão aqui: `robots.txt`, `sitemap.xml`, `404.html`, os ícones, as imagens de compartilhamento (`assets/og-*.png`) e as fontes (`assets/fonts`), que ficam no próprio site.

## Para o site aparecer

No repositório: Settings > Pages > "Deploy from a branch" > branch `main`, pasta `/ (root)`.

## Quando tiver domínio próprio

1. Troque `viniciusti95.github.io/portifolio` pelo domínio em todos os arquivos de uma vez (no VS Code: Ctrl+Shift+H). Afeta os três `index.html`, `robots.txt` e `sitemap.xml`.
2. Adicione o domínio em Settings > Pages e ative o HTTPS.
3. Com domínio próprio, o `robots.txt` passa a valer. No endereço atual (com `/portifolio/`) o Google o ignora, porque ele precisa ficar na raiz do domínio.

## Depois de publicado

1. **Google Search Console** (search.google.com/search-console): adicione o site, confirme a propriedade e envie `sitemap.xml`. Em "Inspeção de URL", peça a indexação das três páginas.
2. **Compartilhamento:** teste o link no LinkedIn Post Inspector (linkedin.com/post-inspector). A imagem 1200x630 deve aparecer.
3. **Velocidade e dados estruturados:** pagespeed.web.dev e search.google.com/test/rich-results.
4. **Divulgue o link:** campo "Site" nas informações de contato do LinkedIn, assinatura de e-mail, currículo em PDF e GitHub.

## Atenção

- A seção Contato mostra e-mail e telefone em texto. Robôs de spam coletam esses dados. Considere deixar só o LinkedIn e o botão "Copiar e-mail".
- O texto de cada idioma está dentro do respectivo `index.html`. Ao mudar algo, altere as três páginas para elas continuarem iguais.
