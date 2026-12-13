# 0011 — Site de documentação gerado do código

- **Data:** 2026-12-13
- **Status:** aceita

## Contexto

Para saber o que o design system tem e como usar, era preciso ler o código. As imagens aprovadas existiam, mas só a CI olhava para elas.

## Decisão

O site nasce do código a cada versão: docstrings, stories, imagens aprovadas e tokens. Quando usar, quando evitar e acessibilidade ficam na docstring do componente.

As regras e as decisões continuam nesta wiki, e o site lê daqui na montagem: o repositório do pacote não guarda documentação em Markdown nem HTML. A wiki só guarda os textos; quais entram, em que aba e com que nome é decisão do site, em `docs_site/catalog.py`.

O motor é o Zensical. As imagens e as tabelas saem de um script nosso, para não depender dele.

## Consequências

- Cada informação tem uma casa só.
- Componente novo sem documentação falha na CI.
- Uma mudança só na wiki aparece no site na próxima publicação.
- Mexer no componente dentro da página não é possível: PyQt não roda no navegador.
