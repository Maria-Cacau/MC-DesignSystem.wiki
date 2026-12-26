# 0011 — Site de documentação gerado do código

O site de documentação é gerado do código a cada versão, com as regras e as decisões lidas desta wiki.

- **Data:** 2026-12-13
- **Status:** aceita

## Contexto

Para saber o que o design system tem e como usar, era preciso ler o código. As imagens aprovadas existiam, mas só a CI olhava para elas.

## Decisão

O site nasce do código a cada versão: docstrings, stories, imagens aprovadas e tokens. Quando usar, quando evitar e acessibilidade ficam na docstring do componente.

As regras e as decisões continuam nesta wiki, e o site lê daqui na montagem: o repositório do pacote não guarda documentação em Markdown nem HTML. O menu da wiki (`_Sidebar.md`) é também o índice do site: cada título em negrito vira uma aba, com as páginas na mesma ordem e com os mesmos nomes. Os nomes e os grupos dos componentes ficam em `docs_site/catalog.py`.

O motor é o Zensical. As imagens e as tabelas saem de um script nosso, para não depender dele.

## Consequências

- Cada informação tem uma casa só.
- Componente novo sem documentação falha na CI.
- Uma mudança só na wiki, inclusive no menu, aparece no site na próxima publicação.
- Página fora do menu não vai para o site, e um link para ela interrompe a montagem.
- Mexer no componente dentro da página não é possível: PyQt não roda no navegador.
