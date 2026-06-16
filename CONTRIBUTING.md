# 🤝 Como Contribuir

Obrigado por contribuir com o toolkit! Este guia define o processo para adicionar ou modificar funções.

---

## Fluxo de trabalho

```
main (produção)
  └── feature/nome-da-funcao   ← crie aqui
        └── PR → revisão → merge
```

1. Crie uma branch a partir de `main`:
   ```bash
   git checkout -b feature/css-dark-theme
   ```

2. Faça as alterações seguindo os padrões abaixo

3. Abra um Pull Request descrevendo:
   - O que foi adicionado / modificado
   - Exemplo de uso
   - Print ou GIF do resultado no Power BI (quando aplicável)

---

## Padrões de código DAX

### Cabeçalho obrigatório

Todo arquivo `.dax` deve começar com o bloco de documentação:

```dax
-- ============================================================
-- FUNÇÃO: NOME.DA.FUNCAO
-- Descrição: Uma linha descrevendo o propósito.
--
-- Parâmetros:
--   NomeParam (Tipo) — descrição
--
-- Retorno: Tipo — descrição do retorno
-- ============================================================
```

### Nomes de variáveis

- Prefixo `_` para variáveis intermediárias: `VAR _CalloutBase`
- CamelCase para variáveis: `VAR _ReferenceLabelQuery`
- Nomes descritivos, sem abreviações obscuras

### Comentários

Use `-- ── seção ──` para separar blocos lógicos dentro de uma função:

```dax
-- ── 1. Normaliza tabela de entrada ─────────────────────────
VAR _Base = ...

-- ── 2. Join com detalhes ─────────────────────────────────────
VAR _Joined = ...
```

---

## Estrutura de arquivos

| Tipo de função | Pasta | Nomenclatura |
|---------------|-------|-------------|
| CSS / estilos | `functions/css/` | `_CSS.ESCOPO.NOME.dax` |
| Templates HTML | `functions/html/` | `_HTML.ESCOPO.VARIANTE.dax` |
| Construtores | `functions/constructors/` | `_HTML.ESCOPO.CONSTRUCTOR.dax` |
| Auxiliares internos | `functions/html/` | `z_HTML.ESCOPO.NOME.dax` |

---

## Documentação obrigatória

Ao adicionar uma nova função pública, atualize:

- [ ] `docs/functions-reference.md` — assinatura, parâmetros, exemplos
- [ ] `README.md` — tabela de funções disponíveis
- [ ] `examples/` — ao menos um exemplo de uso real

---

## Checklist de PR

- [ ] Arquivo `.dax` com cabeçalho documentado
- [ ] Função testada em Power BI Desktop
- [ ] `docs/functions-reference.md` atualizado
- [ ] Exemplo adicionado em `examples/`
- [ ] `README.md` atualizado (se nova função pública)
