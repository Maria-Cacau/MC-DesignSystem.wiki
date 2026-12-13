# Novo componente

O que um componente precisa ter para entrar. A CI falha se faltar um dos itens marcados com **CI**.

| Passo | Onde | Cobrado por |
|---|---|---|
| Código, montado pelas regras de [Componentes](Componentes) | `src/mc_designsystem/components/<família>/` | Revisão |
| Exportar o componente e os tipos dele | `components/__init__.py` | Revisão |
| `identifier=` e os nomes das partes | `tests/support/identifiers.py` | **CI** |
| Docstring com as seções de uso e um exemplo, no padrão de [Docstrings](Docstrings) | Classe do componente | **CI** |
| Testes unitários, no padrão de [Testes](Testes) | `tests/components/<família>/` | Revisão |
| Stories de cada estado | `tests/stories/<família>/` e `registry.py` | **CI** |
| Nome em português e grupo no site | `docs_site/catalog.py` | **CI** |

As imagens das stories são geradas pelo bot no Windows, no próprio PR. O site é montado a partir de tudo isso: não há página para escrever à mão.

## Antes de criar

- **Dá para montar com o que existe?** O design system dá peças genéricas, e quem usa junta. Uma barra de progresso dentro de um diálogo não é um componente novo.
- **Só falta abrir uma regra?** Se um componente quase serve, como aceitar um widget onde só cabia texto, mude esse componente.
