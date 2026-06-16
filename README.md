# 📊 roqt-pbip — HTML Visuals Toolkit

> Biblioteca de funções DAX para criação de **cards HTML** no Power BI usando o visual **HTML Content Lite**.

---

## ✨ O que é este repositório?

Este toolkit centraliza funções reutilizáveis que modularizam a criação de visuals HTML/SVG no Power BI, facilitando escala, manutenção e padronização visual nos relatórios da organização **roqt-pbip**.

---

## 📁 Estrutura do Repositório

```
roqt-pbip-html-visuals/
│
├── functions/
│   ├── css/
│   │   └── _CSS.CARD.STYLE.dax          # Geração de estilos CSS dos cards
│   ├── html/
│   │   └── _HTML.CARD.MULTI_LABEL.DETAIL.dax  # Template HTML dos cards
│   └── constructors/
│       └── _HTML.CSS.CARD.CONSTRUCTOR.dax     # Montador principal (CSS + HTML)
│
├── examples/
│   ├── cards/
│   │   └── Cards.Tela1.dax              # Exemplo completo de uso
│   └── svgs/
│       └── (em breve)
│
├── docs/
│   ├── getting-started.md               # Como começar
│   ├── functions-reference.md           # Referência completa das funções
│   └── architecture.md                  # Arquitetura e decisões de design
│
└── assets/
    └── preview-card.png                 # Previews visuais
```

---

## 🚀 Quick Start

### 1. Pré-requisito

Instale o visual **HTML Content Lite** no seu relatório Power BI.

### 2. Copie as funções

Importe as funções na ordem abaixo no seu arquivo `.pbip`:

```
1. functions/css/_CSS.CARD.STYLE.dax
2. functions/html/_HTML.CARD.MULTI_LABEL.DETAIL.dax
3. functions/constructors/_HTML.CSS.CARD.CONSTRUCTOR.dax
```

### 3. Crie sua medida

```dax
Cards.MinhaMetrica =
VAR _Result =
    _HTML.CSS.CARD.CONSTRUCTOR(
        _CSS.CARD.STYLE( 1 ),   -- 0 = coluna | 1 = linha
        {
            _HTML.CARD.MULTI_LABEL.DETAIL(
                { /* CalloutBase */ },
                { /* ReferenceLabelBase */ },
                { /* DetailLabelBase */ }
            )
        }
    )
RETURN _Result
```

### 4. Configure o visual

No **HTML Content Lite**, aponte o campo `HTML` para a sua medida.

---

## 📐 Anatomia de um Card

```
┌──────────────────────────────────┐
│ ▌ (barra de cor superior)        │
│                                  │
│  TÍTULO DO CARD             [i]  │
│  ┌────────────────────────────┐  │
│  │  VALOR PRINCIPAL           │  │
│  └────────────────────────────┘  │
│  LABEL:   Valor Ref    ▲ +5,2%  │
│  LABEL2:  Valor Ref2   ▼ -1,0%  │
└──────────────────────────────────┘
```

| Zona              | Função responsável              | Parâmetro         |
|-------------------|---------------------------------|-------------------|
| Barra superior    | `_CSS.CARD.STYLE`               | cor `#283d69`     |
| Título            | `_HTML.CARD.MULTI_LABEL.DETAIL` | `CalloutTitle`    |
| Valor principal   | `_HTML.CARD.MULTI_LABEL.DETAIL` | `Callout`         |
| Tooltip (i)       | `_HTML.CARD.MULTI_LABEL.DETAIL` | `CalloutTooltip`  |
| Linha de referência | `_HTML.CARD.MULTI_LABEL.DETAIL` | `ReferenceLabel` |
| Variação (%)      | `_HTML.CARD.MULTI_LABEL.DETAIL` | `DetailLabel`     |

---

## 🧩 Funções disponíveis

| Função | Descrição |
|--------|-----------|
| [`_CSS.CARD.STYLE`](functions/css/_CSS.CARD.STYLE.dax) | Retorna string CSS para estilizar os cards |
| [`_HTML.CARD.MULTI_LABEL.DETAIL`](functions/html/_HTML.CARD.MULTI_LABEL.DETAIL.dax) | Gera HTML de um card com múltiplos labels e variações |
| [`_HTML.CSS.CARD.CONSTRUCTOR`](functions/constructors/_HTML.CSS.CARD.CONSTRUCTOR.dax) | Combina CSS + HTML e entrega o output final ao visual |

---

## 📖 Documentação

- [Como começar](docs/getting-started.md)
- [Referência de funções](docs/functions-reference.md)
- [Arquitetura do toolkit](docs/architecture.md)

---

## 🤝 Contribuindo

1. Crie uma branch: `feature/nome-da-funcao`
2. Documente a função no padrão existente
3. Adicione um exemplo em `examples/`
4. Abra um Pull Request para `main`

---

## 🏷️ Convenção de nomenclatura

```
_CSS.ESCOPO.NOME         → funções de estilo
_HTML.ESCOPO.VARIANTE    → funções de template HTML
z_HTML.ESCOPO.*          → funções auxiliares internas (não usar diretamente)
```

---

*Mantido pelo time de Data Analytics — roqt-pbip*
