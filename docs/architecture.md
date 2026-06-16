# 🏗️ Arquitetura do Toolkit

Este documento descreve as decisões de design e o fluxo de dados do toolkit.

---

## Visão geral

O toolkit é composto por **três camadas** que se combinam para gerar um documento HTML completo:

```
┌─────────────────────────────────────────────────────────┐
│                    MEDIDA DAX                           │
│  Cards.Tela1 = _HTML.CSS.CARD.CONSTRUCTOR( ... )        │
└─────────────────────────┬───────────────────────────────┘
                          │
          ┌───────────────┴───────────────┐
          │                               │
          ▼                               ▼
┌─────────────────┐            ┌──────────────────────────┐
│  _CSS.CARD.     │            │  _HTML.CARD.MULTI_LABEL. │
│  STYLE(Display) │            │  DETAIL(Base, Ref, Detail)│
│                 │            │                          │
│  → string CSS   │            │  → fragmento HTML         │
└────────┬────────┘            └───────────┬──────────────┘
         │                                 │
         └──────────────┬──────────────────┘
                        │
                        ▼
              ┌──────────────────┐
              │  <!DOCTYPE html> │
              │  <style>CSS</style>│
              │  <body>          │
              │    <div class=   │
              │    'outspace'>   │
              │      [cards]     │
              │    </div>        │
              │  </body>         │
              └──────────────────┘
```

---

## Camada 1 — CSS (`_CSS.CARD.STYLE`)

Responsável por toda a apresentação visual. Recebe apenas o parâmetro de layout (`Display`) e retorna uma string CSS pura.

**Decisão de design:** o CSS é gerado em DAX (e não hardcoded no HTML) para permitir variações de layout dinâmicas baseadas em parâmetros do relatório, como exibição condicional em coluna ou linha dependendo do tamanho do visual.

---

## Camada 2 — Template HTML (`_HTML.CARD.MULTI_LABEL.DETAIL`)

Recebe três tabelas de dados e aplica uma pipeline de transformação:

```
CalloutBase ──────────────────────────────────────┐
                                                   │
ReferenceLabelBase ──┬── NATURALLEFTOUTERJOIN ──► JOIN_1
                     │                             │
DetailLabelBase ─────┘                             │
                                            CONCATENATEX
                                           (por CalloutTitle)
                                                   │
                                             HTML por card
                                                   │
                                           NATURALLEFTOUTERJOIN
                                          (com CalloutBase)
                                                   │
                                            HTML final
```

### Pipeline detalhada

```
1. _CalloutBase         → normaliza colunas (Value1..4 → nomes semânticos)
2. _ReferenceLabelBase  → normaliza colunas
3. _DetailLabelBase     → normaliza colunas
4. _ReferenceLabelQuery → JOIN entre ReferenceLabel + DetailLabel
5. _ReferenceLabelQueryHTML → SUMMARIZE: agrega linhas de referência
                              em HTML por CalloutTitle
6. _JoinedQuery         → JOIN entre Callout + HTML de referências
7. _TableWithCards      → ADDCOLUMNS: monta HTML do card completo
8. CONCATENATEX         → une todos os cards em uma única string
```

**Por que `NATURALLEFTOUTERJOIN`?**

Permite que cards sem linha de detalhe (`DetailLabel`) continuem sendo renderizados — a coluna ausente resulta em `BLANK()`, que a função trata com `COALESCE`.

---

## Camada 3 — Constructor (`_HTML.CSS.CARD.CONSTRUCTOR`)

Age como uma função de composição simples: recebe o CSS e os fragmentos HTML e os envolve no documento HTML completo.

**Decisão de design:** separar o constructor das funções de template permite reutilizar o mesmo CSS com diferentes tipos de card futuramente (ex: cards de gráfico, cards de tabela) sem duplicar a lógica de estilo.

---

## Convenções de nomenclatura

```
_CSS.ESCOPO.NOME          → funções de apresentação (retornam CSS)
_HTML.ESCOPO.VARIANTE     → funções de template (retornam HTML)
_HTML.ESCOPO.CONSTRUCTOR  → funções de composição (retornam doc completo)
z_HTML.ESCOPO.*           → funções auxiliares internas
```

O prefixo `z_` indica funções de suporte que não fazem parte da API pública e podem mudar entre versões sem aviso.

---

## Extensibilidade

### Adicionar um novo tipo de card

1. Crie `functions/html/_HTML.CARD.NOVO_TIPO.dax`
2. Implemente a assinatura com `CalloutBase` compatível com o constructor
3. Documente em `docs/functions-reference.md`
4. Adicione um exemplo em `examples/cards/`

### Adicionar um tema CSS alternativo

1. Crie `functions/css/_CSS.CARD.STYLE.DARK.dax` (ou outro sufixo)
2. Mantenha as mesmas classes CSS (`.card`, `.callout`, etc.)
3. O constructor e as funções HTML continuam funcionando sem alteração

---

## Limitações conhecidas

| Limitação | Descrição |
|-----------|-----------|
| Sem estado | DAX é stateless; cada avaliação recalcula tudo |
| HTML inline only | O visual HTML Content Lite não carrega CSS externo |
| Performance | `CONCATENATEX` com muitos cards pode impactar refresh em modelos grandes |
| Tooltip mobile | O comportamento `hover` do botão [i] pode não funcionar em touch |
