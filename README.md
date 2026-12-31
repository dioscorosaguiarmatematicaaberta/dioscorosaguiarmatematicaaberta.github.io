# Coleção Matemática Aberta — site

Livros gratuitos de matemática, de Dióscoros Aguiar. Projeto editorial independente.

Site estático para GitHub Pages: https://dioscorosaguiarmatematicaaberta.github.io/

## Livros

| Volume | Título | PDF | DOI |
|---|---|---|---|
| I | Geometria Analítica: no plano e no espaço | [Geometria_Analitica.pdf](Geometria_Analitica.pdf) | [10.5281/zenodo.25841228](https://doi.org/10.5281/zenodo.25841228) |
| II | Matemática Discreta: princípios de contagem e estruturas combinatórias | [Matematica_Discreta.pdf](Matematica_Discreta.pdf) | [10.5281/zenodo.25842283](https://doi.org/10.5281/zenodo.25842283) |
| III | Álgebra Elementar: da aritmética ao pensamento algébrico | [Algebra_Elementar.pdf](Algebra_Elementar.pdf) | [10.5281/zenodo.25842424](https://doi.org/10.5281/zenodo.25842424) |
| IV | Geometria Elementar: das formas à resolução de problemas | [Geometria_Elementar.pdf](Geometria_Elementar.pdf) | [10.5281/zenodo.25842477](https://doi.org/10.5281/zenodo.25842477) |
| V | Noções de Lógica: da linguagem ao raciocínio matemático | [Nocoes_de_Logica.pdf](Nocoes_de_Logica.pdf) | [10.5281/zenodo.25842523](https://doi.org/10.5281/zenodo.25842523) |
| VI | Funções Elementares: das relações matemáticas à modelagem de fenômenos | [Funcoes_Elementares.pdf](Funcoes_Elementares.pdf) | [10.5281/zenodo.25842578](https://doi.org/10.5281/zenodo.25842578) |
| VII | Trigonometria: dos ângulos à matemática dos fenômenos periódicos | [Trigonometria.pdf](Trigonometria.pdf) | [10.5281/zenodo.25842604](https://doi.org/10.5281/zenodo.25842604) |
| VIII | Geometria Plana: dos axiomas à demonstração geométrica | [Geometria_Plana.pdf](Geometria_Plana.pdf) | [10.5281/zenodo.25842654](https://doi.org/10.5281/zenodo.25842654) |

A referência de cada volume está na seção “Como citar” do site e no verso da folha de rosto do livro.

## Publicação

1. Coloque os arquivos na raiz do repositório, substituindo os existentes. Mantenha `autor.jpg`, `hipotrocoide.svg` (desenho da abertura), `compartilhar.jpg` (imagem da prévia do link) e a pasta `capas` ao lado de `index.html`.
2. Confira os nomes dos arquivos PDF, respeitando maiúsculas e minúsculas.
3. Envie os arquivos ao repositório e configure o GitHub Pages para publicar a raiz da branch desejada. A publicação é manual. Ao mudar `style.css`, troque também o número depois de `style.css?v=` em `index.html`, para os navegadores carregarem o estilo novo.

Para testar localmente, abra `index.html` em um navegador. Os links apontam para arquivos relativos à raiz do site.

## Acrescentar um volume

Adicione o PDF à raiz, gere uma miniatura da capa e coloque-a em `capas`. Duplique um elemento `<article class="book">` em `index.html`, atualize número, título, descrição, imagem, nome exato do PDF e DOI, com o endereço `https://doi.org/` seguido do identificador. Acrescente a referência à lista da seção “Como citar” e o volume à tabela acima. Atualize também a quantidade de volumes no texto de apresentação.

Os livros estão sob CC BY-NC 4.0. Consulte `LICENSE` e os créditos de cada obra.
