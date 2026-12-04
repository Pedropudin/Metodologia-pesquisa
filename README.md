# Página da Feira de Extensão — ICMC

Página simples em HTML + CSS com o conteúdo da atividade de extensão:
explicação sobre Metodologia Científica em Computação, as 21 pesquisas
apresentadas na feira, vídeo e slides.

## Arquivos

```
docs/
  index.html        → todo o conteúdo da página
  style.css         → aparência (cores, fontes, layout)
  assets/
    placeholder.svg → imagem provisória usada nas galerias
    slides.pdf      → slides para download
```


## O que ainda falta trocar

1. **Imagens** (seção `#galeria`)
   - Coloque os arquivos em `docs/assets/` (ex.: `docs/assets/imagem-1.jpg`).
   - Troque `src="assets/placeholder.svg"` pelo caminho da sua imagem e ajuste
     o texto `alt` e a legenda.
   - O mesmo vale para o esquema na seção `#o-que-e`.

2. **Slides** (seção `#slides`)
   - Salve o PDF como `docs/assets/slides.pdf` (ou ajuste o link `href`).

3. **Vídeo** (seção `#video`)
   - Já aponta para o vídeo da apresentação. Para trocar, copie o endereço de
     incorporação do YouTube (`https://www.youtube.com/embed/CODIGO`) e cole no
     atributo `src` do `<iframe>`.

Veja a [página ao vivo](https://pedropudin.github.io/Metodologia-pesquisa/)

