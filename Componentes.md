# Componentes

Regras que todo componente segue: paleta, opacidade, status, montagem e carregamento.

## Paleta

- `DSPalette` é **só um grupo de cores por papel** (`DSPaletteRole`; `palette.color(role)`).
- **O DS não faz lógica de cor**: nada de escolher cor pela claridade ou pelo contraste. Ver [ADR 0002](ADR-0002-Paleta-sem-logica-de-cor).
- **Customizar = passar outra paleta.** Atalhos como `DSPalette.from_accent(color, on_color=...)` só derivam valores fixos da cor recebida — `fill_hover = color.darker(110)` e `tint` com alpha fixo — sem lógica de escolha de cor. O consumidor passa `on_color` explicitamente.

```python
from PyQt6.QtGui import QColor

from mc_designsystem.components import DSButton
from mc_designsystem.tokens import DSPalette

green = DSPalette(fill=QColor("#2F7D4F"), fill_hover=QColor("#256340"))
confirm = DSButton("Confirmar", palette=green)
```

## Opacidade

- **Token não tem opacidade** — só cores sólidas. O alpha é aplicado no componente. Ver [ADR 0003](ADR-0003-Sem-opacidade-em-tokens).
- O estado desabilitado do `DSButton` usa a transparência padrão e não é sobrescrito.
- **Exceção explícita — cores de estado em `DSPalette`:** `text_disabled` carrega alpha, e `focus_ring` e `shadow` são derivados com alpha. São cores de estado derivadas, não de marca: o alpha faz parte do significado delas (esmaecer, anel de foco, sombra). Cores de marca continuam sólidas.

## Status

O status carrega a própria paleta: `DSStatusType.palette`.

## Montagem

- **Montado uma vez pelo construtor** quando o componente faz sentido assim. Ex.: `DSDialog` recebe `model`, `content`, `actions` e `width`; o conteúdo é uma view genérica do consumidor (qualquer `QWidget`). A validação mora na ação (`DSDialogAction.on_trigger`), não no diálogo. Ver [ADR 0009](ADR-0009-Dialogo-nativo-com-DS).
- **Customizável**: valor padrão + parâmetro explícito para trocar.
- **`DSCircle` é forma genérica**: serve de ponto e de círculo com conteúdo.

## Carregamento

Todo componente com estado de carregamento usa o `DSLoadingHandler`, e a regra vale para todos:

- **O tamanho congela** no instante em que o carregamento começa: o componente não encolhe nem cresce.
- **O conteúdo some** (texto, ícone, o que houver) e **só o indicador de carregamento aparece**, centralizado.
- **Ao terminar**, conteúdo e regras de tamanho voltam como estavam. Mudanças de tamanho pedidas durante o carregamento só valem depois dele.

O congelamento e a restauração moram no handler; o componente só informa como esconder e mostrar o próprio conteúdo.
