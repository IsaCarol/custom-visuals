# 📖 Referência de Funções

Documentação técnica completa de todas as funções do toolkit.

---

## `_CSS.CARD.STYLE`

**Arquivo:** `functions/css/_CSS.CARD.STYLE.dax`

Gera a string CSS que estiliza os cards. Deve ser sempre o primeiro argumento de `_HTML.CSS.CARD.CONSTRUCTOR`.

### Assinatura

```dax
_CSS.CARD.STYLE( Display )
```

### Parâmetros

| Parâmetro | Tipo | Valores aceitos | Descrição |
|-----------|------|-----------------|-----------|
| `Display` | `int64` | `0` ou `1` | `0` = cards em coluna (empilhados) · `1` = cards em linha (lado a lado) |

### Retorno

`TEXT` — bloco CSS completo.

### Exemplo

```dax
-- Cards em linha
_CSS.CARD.STYLE( 1 )

-- Cards em coluna
_CSS.CARD.STYLE( 0 )
```

### Classes CSS geradas

| Classe | Elemento |
|--------|----------|
| `.outspace` | Container externo (flex) |
| `.card` | Card individual |
| `.card-topbar` | Barra colorida superior |
| `.card-body` | Área de conteúdo do card |
| `.title` | Título do card |
| `.callout` | Valor principal |
| `.referenceLabel` | Linha de referência |
| `.reference-title` | Rótulo da referência (ex: "MA:") |
| `.reference-value` | Valor da referência |
| `.detailLabel` | Bloco de variação |
| `.detail-value` | Texto de variação com cor |
| `.tooltip` | Texto do tooltip |
| `.info` | Botão [i] |

---

## `_HTML.CARD.MULTI_LABEL.DETAIL`

**Arquivo:** `functions/html/_HTML.CARD.MULTI_LABEL.DETAIL.dax`

Gera o fragmento HTML de um ou mais cards. Cada card possui título, valor principal, e N linhas de referência com indicador de variação.

### Assinatura

```dax
_HTML.CARD.MULTI_LABEL.DETAIL(
    CalloutBase,
    ReferenceLabelBase,
    DetailLabelBase
)
```

### Parâmetros

#### `CalloutBase` — TABLE

Cada linha representa um card. As colunas são passadas como construtor de tabela `{ ( col1, col2, ... ) }`.

| Posição | Nome interno | Tipo | Descrição |
|---------|-------------|------|-----------|
| Value1 | `CalloutTitle` | TEXT | **Chave única** do card. Usada para join nas demais tabelas |
| Value2 | `Callout` | TEXT | Valor principal exibido em destaque |
| Value3 | `CalloutTooltip` | TEXT | Texto do tooltip. `BLANK()` = sem botão [i] |
| Value4 | `CalloutTooltipFontSize` | TEXT | Atributo style inline (ex: `"style='font-size:9px'"`) |

```dax
-- Exemplo
{
    ( "RECEITA",  FORMAT( [Total Receita], "R$ #,0" ),  BLANK(),  BLANK() ),
    ( "MARGEM",   FORMAT( [Margem %], "0.0%" ),          "Margem sobre receita bruta",  BLANK() )
}
```

#### `ReferenceLabelBase` — TABLE

Cada linha representa uma linha de referência dentro de um card. Múltiplas linhas com o mesmo `CalloutTitle` geram múltiplas referências no mesmo card.

| Posição | Nome interno | Tipo | Descrição |
|---------|-------------|------|-----------|
| Value1 | `CalloutTitle` | TEXT | Chave de join com `CalloutBase` |
| Value2 | `ReferenceLabelTitle` | TEXT | Rótulo exibido (ex: `"MA:"`, `"META:"`) |
| Value3 | `ReferenceLabel` | TEXT | Valor formatado da referência |
| Value4 | `ReferenceLabelDescription` | TEXT | Texto exibido no tooltip desta linha |
| Value5 | (reservado) | — | Deve ser `BLANK()` |

```dax
-- Exemplo
{
    ( "RECEITA",  "ANO ANT:",  FORMAT( [Receita AA],   "R$ #,0" ),  "Mesmo período do ano anterior",  BLANK() ),
    ( "RECEITA",  "META:",     FORMAT( [Meta Receita], "R$ #,0" ),  "Meta definida em planejamento",  BLANK() ),
    ( "MARGEM",   "ANO ANT:",  FORMAT( [Margem AA],    "0.0%" ),    BLANK(),                          BLANK() )
}
```

#### `DetailLabelBase` — TABLE

Cada linha é a variação associada a uma linha de referência específica. O join é feito por `CalloutTitle` + `ReferenceLabelTitle`.

| Posição | Nome interno | Tipo | Descrição |
|---------|-------------|------|-----------|
| Value1 | `CalloutTitle` | TEXT | Chave de join com `CalloutBase` |
| Value2 | `ReferenceLabelTitle` | TEXT | Chave de join com `ReferenceLabelBase` |
| Value3 | `DetailLabel` | NUMERIC | Valor bruto da variação (antes do FORMAT) |
| Value4 | `DetailLabelFormatingString` | TEXT | String de formato DAX (ex: `"+0.0%;-0.0%"`) |
| Value5 | `DetailLabelConditionalFormating` | NUMERIC | Valor que define a cor e a seta: `> 0` → ▲ verde · `< 0` → ▼ vermelho · `= 0` → cinza |

```dax
-- Exemplo
{
    ( "RECEITA",  "ANO ANT:",  [% Receita vs AA],  "+0.0%;-0.0%",  [% Receita vs AA]  ),
    ( "RECEITA",  "META:",     [% Receita vs Meta], "+0.0%;-0.0%",  [% Receita vs Meta] ),
    ( "MARGEM",   "ANO ANT:",  [% Margem vs AA],    "+0.0 p.p.;-0.0 p.p.", [% Margem vs AA] )
}
```

### Retorno

`TEXT` — fragmento HTML com os cards, sem `<html>` ou `<style>`. Deve ser envolvido pelo constructor.

### Comportamento de cores

| `DetailLabelConditionalFormating` | Cor | Seta |
|-----------------------------------|-----|------|
| `> 0` | `#22C55E` (verde) | ▲ |
| `< 0` | `#EF4444` (vermelho) | ▼ |
| `= 0` ou `BLANK()` | `#6B7280` (cinza) | — |

---

## `_HTML.CSS.CARD.CONSTRUCTOR`

**Arquivo:** `functions/constructors/_HTML.CSS.CARD.CONSTRUCTOR.dax`

Monta o documento HTML final combinando CSS e os blocos de cards.

### Assinatura

```dax
_HTML.CSS.CARD.CONSTRUCTOR( CSS, CardsHTML )
```

### Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `CSS` | TEXT | String CSS retornada por `_CSS.CARD.STYLE` |
| `CardsHTML` | TABLE | Tabela com uma coluna `Value1` contendo os fragmentos HTML dos grupos de cards |

### Retorno

`TEXT` — documento HTML completo (`<!DOCTYPE html> … </html>`), pronto para o visual HTML Content Lite.

### Exemplo completo

```dax
Medida.Cards =
    _HTML.CSS.CARD.CONSTRUCTOR(
        _CSS.CARD.STYLE( 1 ),
        {
            _HTML.CARD.MULTI_LABEL.DETAIL(
                { ( "KPI 1", [Valor 1], BLANK(), BLANK() ) },
                { ( "KPI 1", "REF:", FORMAT( [Ref 1], "#,0" ), BLANK(), BLANK() ) },
                { ( "KPI 1", "REF:", [% Var 1], "+0.0%;-0.0%", [% Var 1] ) }
            )
        }
    )
```

---

## Funções auxiliares internas (z_)

As funções prefixadas com `z_` são utilitários internos usados pelas funções principais. **Não use diretamente** — a interface pública pode mudar entre versões.

| Função | Usado por |
|--------|-----------|
| `z_HTML.CARD__BASE_TABLE_SELECTOR__` | `_HTML.CARD.MULTI_LABEL.DETAIL` |
| `z_HTML.CARD.MULTI_LABEL__BASE_TABLE_SELECTOR__` | `_HTML.CARD.MULTI_LABEL.DETAIL` |

---

## Compatibilidade

| Recurso DAX usado | Disponível desde |
|-------------------|-----------------|
| `NATURALLEFTOUTERJOIN` | Power BI Desktop (todos) |
| `CONCATENATEX` | Power BI Desktop (todos) |
| `COALESCE` | Power BI Desktop (todos) |
| `FORMAT` | Power BI Desktop (todos) |
| Construtor de tabela `{ ( ... ) }` | Power BI Desktop (todos) |
