# Página da Feira de Extensão — ICMC

Página simples em HTML + CSS com o conteúdo da atividade de extensão:
explicação sobre Metodologia Científica em Computação, as 21 pesquisas
apresentadas na feira, vídeo, galeria de imagens e slides.

## Arquivos

```
site/
  index.html        → todo o conteúdo da página
  style.css         → aparência (cores, fontes, layout)
  assets/
    placeholder.svg → imagem provisória usada nas galerias
    slides.pdf      → slides para download
```

## O que já está pronto

- Texto de introdução e explicação sobre metodologia científica.
- Sete passos de uma pesquisa, com exemplos e links para as pesquisas da feira.
- As 21 pesquisas, organizadas em seis temas.
- Seção "Quatro ideias que apareceram em quase todas as pesquisas".
- Vídeo do YouTube incorporado.

## O que ainda falta trocar

1. **Imagens** (seção `#galeria`)
   - Coloque os arquivos em `site/assets/` (ex.: `site/assets/imagem-1.jpg`).
   - Troque `src="assets/placeholder.svg"` pelo caminho da sua imagem e ajuste
     o texto `alt` e a legenda.
   - O mesmo vale para o esquema na seção `#o-que-e`.

2. **Slides** (seção `#slides`)
   - Salve o PDF como `site/assets/slides.pdf` (ou ajuste o link `href`).

3. **Vídeo** (seção `#video`)
   - Já aponta para o vídeo da apresentação. Para trocar, copie o endereço de
     incorporação do YouTube (`https://www.youtube.com/embed/CODIGO`) e cole no
     atributo `src` do `<iframe>`.

## Como visualizar

Basta abrir `site/index.html` no navegador. Também é possível rodar um servidor
local simples a partir de `site/`:

```bash
cd site
python3 -m http.server 8000
# depois abra http://localhost:8000
```

## Publicar no GitHub Pages

1. Envie os arquivos de `site/` para o repositório.
2. No GitHub: *Settings* → *Pages* → escolha a branch `main` e a pasta `/site`
   (GitHub Pages aceita apenas `/` ou `/docs`, então use um workflow de
   deploy ou renomeie a pasta para `docs/`).
3. O site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.
