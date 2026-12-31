# Coleção Matemática Aberta — site

Site estático para GitHub Pages. Os PDFs permanecem na raiz do repositório e não estão incluídos neste pacote.

## Publicação

1. Extraia o conteúdo deste ZIP na raiz do repositório GitHub, junto aos oito PDFs existentes. Mantenha a pasta `capas` ao lado de `index.html`.
2. Confira os nomes dos arquivos PDF, respeitando maiúsculas e minúsculas.
3. Envie os arquivos ao repositório e configure o GitHub Pages para publicar a raiz da branch desejada. A publicação é manual.

Para testar localmente, coloque os PDFs na mesma pasta de `index.html` e abra a página em um navegador. Os links apontam para arquivos relativos à raiz do site.

## Acrescentar um volume

Adicione o PDF à raiz, gere uma miniatura da capa e coloque-a em `capas`. Duplique um elemento `<article class="book">` em `index.html`, atualize número, título, descrição, imagem e nome exato do PDF. Substitua “A ser informado” pelo DOI somente depois de sua atribuição, usando o endereço `https://doi.org/` seguido do identificador. Atualize também a quantidade de volumes no texto de apresentação.

Os livros estão sob CC BY-NC 4.0. Consulte `LICENSE` e os créditos de cada obra.
