---
type: meta-mapa-agentes
titulo: Mapa de Agentes — Ledger Flow
ultima_atualizacao: 2026-08-17
versao: "1.6"
tags: [meta, agentes, ledger-flow, linear, cursor]
---

# Mapa de Agentes — Ledger Flow

Cheat sheet operacional. Detalhe completo: [[00_meta/linear-cursor-workflow]].

---

## Fluxo resumido

```
Backlog
  → Product Analyst → Software Architect → Todo

In Progress
  → Backend Engineer e/ou Frontend Engineer

Review (QA + Code Review)
  → Tech Lead (Code Review) → QA Analyst

Document (Technical Writer)
  → Technical Writer (`knowledge/`)

Done
  → Estado final do fluxo
```

---

## Gate de Decisão (rápido)

Se a etapa precisa de decisão do usuário para avançar:

1. **Não concluir** / não mover status.
2. Registrar bloqueio + perguntas no **Linear**.
3. Perguntar no **chat do Cursor** e aguardar resposta.
4. Atualizar o Linear com a **decisão**.
5. Só então concluir o passo.

Detalhe: workflow §15.1.

---

## Tabela etapa → agente

| Etapa Linear | Agente | MDC | Output |
| --- | --- | --- | --- |
| Backlog | Product Analyst | `agents/product-analyst.mdc` | Seção na Issue + handoff |
| Backlog | Software Architect | `agents/software-architect.mdc` | Seção na Issue + handoff |
| Todo | — | — | Issue pronta |
| In Progress | Backend Engineer | `agents/backend-engineer.mdc` | Código + resumo na Issue |
| In Progress | Frontend Engineer | `agents/frontend-engineer.mdc` | Código + resumo na Issue |
| Review (Code Review) | Tech Lead | `agents/tech-lead.mdc` | Code review na Issue |
| Review (QA) | QA Analyst | `agents/qa-analyst.mdc` | Relatório QA na Issue |
| Document | Technical Writer | `agents/technical-writer.mdc` | Atualiza `knowledge/` se necessário |
| Done | — | — | Concluída (reviews + docs internas avaliados) |

---

## Templates de texto (colar no Linear)

| Agente | Template |
| --- | --- |
| Product Analyst | [[00_meta/templates/template-refinamento]] |
| Software Architect | [[00_meta/templates/template-arquitetura-issue]] |
| QA Analyst | [[00_meta/templates/template-qa-report]] |

Formato mínimo de toda atualização (workflow §7):

```markdown
## [Nome do Agente] — [Tipo]

### Resumo
...

### Decisões / Recomendações
- ...

### Critérios / Checklist
- [ ] ...

### Riscos / Pontos de Atenção
- ...

### Próximo Passo
...

## Handoff
**Status:** concluído | requer ajustes | bloqueado
**Próximo agente recomendado:** ...
**Motivo:** ...
**Pontos de atenção:**
- ...
```

---

## Fontes de verdade

| Informação | Fonte |
| --- | --- |
| Status / histórico da demanda | Linear |
| Implementação | Git |
| Conhecimento permanente | `knowledge/` |

---

## Proibições rápidas

- Criar arquivo por Issue em `knowledge/`
- Duplicar histórico do Linear no repositório
- Mover status sem autorização / sem critérios
- **Regredir `Document` → `In Progress`** (status deve permanecer `Document` até `Done`)
- Passar `state` genérico (`started`) no MCP — usar nome exato do status
- Inventar decisão bloqueante no lugar do usuário
- Concluir etapa com pergunta bloqueante só no Linear, sem perguntar no chat
