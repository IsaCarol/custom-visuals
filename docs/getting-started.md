# 🚀 Getting Started

Este guia mostra como configurar o toolkit em um arquivo Power BI (`.pbip`) do zero.

---

## Pré-requisitos

| Item | Detalhe |
|------|---------|
| Power BI Desktop | Versão com suporte a `.pbip` |
| Visual HTML Content Lite | Instalado via AppSource ou arquivo `.pbiviz` |
| Acesso ao repositório | `roqt-pbip` no GitHub |

---

## Passo 1 — Instalar o visual HTML Content Lite

1. No Power BI Desktop, acesse **Visualizações → Obter mais visuais**
2. Pesquise por **HTML Content Lite**
3. Clique em **Adicionar**

> O visual aceita uma medida DAX que retorne uma string HTML e a renderiza diretamente no relatório.

---

## Passo 2 — Importar as funções DAX

As funções precisam ser criadas como **medidas de cálculo** (Calculation Item) ou como **funções nomeadas** no modelo semântico.

Importe nesta ordem para evitar dependências não resolvidas:

### Ordem de importação

```
1. functions/css/_CSS.CARD.STYLE.dax
2. functions/html/_HTML.CARD.MULTI_LABEL.DETAIL.dax
3. functions/constructors/_HTML.CSS.CARD.CONSTRUCTOR.dax
```

### Como importar

**Opção A — Tabular Editor (recomendado)**

1. Abra o Tabular Editor com o modelo carregado
2. Vá em **File → Open → From Clipboard** e cole o conteúdo do `.dax`
3. Salve e sincronize com o Power BI Desktop

**Opção B — DAX Studio**

1. Abra o DAX Studio conectado ao modelo
2. Cole o conteúdo de cada arquivo `.dax` e execute

**Opção C — Interface do Power BI Desktop**

1. Crie uma nova medida
2. Cole o conteúdo da função e confirme

---

## Passo 3 — Criar sua primeira medida de card

Crie uma nova medida na tabela desejada:

```dax
Cards.MeuPrimeiroPainel =
VAR _Result =
    _HTML.CSS.CARD.CONSTRUCTOR(
        _CSS.CARD.STYLE( 1 ),  -- 1 = lado a lado | 0 = empilhado
        {
            _HTML.CARD.MULTI_LABEL.DETAIL(
                -- CalloutBase: ( Título, ValorPrincipal, Tooltip, FontSizeTooltip )
                {
                    ( "RECEITA",    FORMAT( [Total Receita], "R$ #,0" ),   BLANK(), BLANK() ),
                    ( "DESPESA",    FORMAT( [Total Despesa], "R$ #,0" ),   BLANK(), BLANK() )
                },
                -- ReferenceLabelBase: ( Título, Rótulo, ValorRef, Descrição, reservado )
                {
                    ( "RECEITA",   "ANO ANT:", FORMAT( [Receita AA], "R$ #,0" ),  BLANK(), BLANK() ),
                    ( "DESPESA",   "ANO ANT:", FORMAT( [Despesa AA], "R$ #,0" ),  BLANK(), BLANK() )
                },
                -- DetailLabelBase: ( Título, Rótulo, ValorVariação, Formato, ValorCondicional )
                {
                    ( "RECEITA",  "ANO ANT:", [% Receita],  "+0.0%;-0.0%", [% Receita]  ),
                    ( "DESPESA",  "ANO ANT:", [% Despesa],  "+0.0%;-0.0%", [% Despesa]  )
                }
            )
        }
    )
RETURN _Result
```

---

## Passo 4 — Configurar o visual

1. Insira o visual **HTML Content Lite** na página
2. No painel de campos, arraste a medida criada para o campo **HTML**
3. Ajuste o tamanho do visual conforme necessário

---

## Dicas de produtividade

- Use `_CSS.CARD.STYLE( 0 )` para empilhar cards verticalmente em painéis laterais
- `BLANK()` no tooltip omite o botão **[i]** — use apenas quando houver informação útil
- A coluna `DetailLabelConditionalFormating` aceita qualquer medida numérica; valores negativos ficam vermelhos automaticamente
- Para adicionar mais linhas de referência por card, adicione mais linhas no `ReferenceLabelBase` com o mesmo `CalloutTitle`

---

## Próximos passos

- [Referência completa das funções](functions-reference.md)
- [Arquitetura do toolkit](architecture.md)
- [Ver exemplo completo](../examples/cards/Cards.Tela1.dax)
