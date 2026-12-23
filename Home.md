# MC-DesignSystem

Design system da Maria Cacau como pacote Python (`mc-designsystem` no PyPI, import `mc_designsystem`). Esta wiki guarda as regras de código e o porquê de cada decisão, e alimenta as abas Regras e Decisões do site de documentação. Como contribuir (branches, PR, CI, release): [CONTRIBUTING.md](https://github.com/Maria-Cacau/MC-DesignSystem/blob/main/CONTRIBUTING.md).

## Regras

| Página | Cobre |
|---|---|
| [[Arquitetura]] | Camadas do pacote, nomes, mixins, imagens, ícones e assets |
| [[Componentes]] | Paleta, cores, opacidade, status e como um componente é montado |
| [[Novo componente|Novo-componente]] | O que um componente precisa ter para entrar |
| [[Docstrings]] | Padrão de docstrings e configuração do ruff |
| [[Testes]] | Testes unitários e de snapshot |

## Decisões

Registros de decisão (ADR) em [[Decisões]]. Decisão registrada não é reaberta sem motivo novo.

## Vindo da 1.x

A API inteira mudou na 2.0.0, sem camada de compatibilidade: um app na 1.x fica com a versão fixada até migrar as telas.
