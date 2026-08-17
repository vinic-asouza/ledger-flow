# Ledger Flow

Metodologia de **workflow de desenvolvimento com IA**: agentes com papéis definidos, Linear como fonte de verdade operacional e uma base de conhecimento permanente.

Não descreve um produto. Cada projeto que adotar o Ledger Flow preenche `knowledge/01_produto/` em diante com o próprio domínio, stack e regras.

O fluxo cobre o ciclo da demanda no Linear até `Done` (refinamento, implementação, review, QA e documentação técnica interna). **Não** inclui documentação de usabilidade para o usuário final nem publicação em produção.

## O que este repositório contém

| Pasta | Conteúdo |
| --- | --- |
| `agents/` | Instruções dos papéis (Product Analyst, Software Architect, Engineers, Tech Lead, QA, Technical Writer) e o workflow sempre ativo |
| `knowledge/00_meta/` | Fonte de verdade do Ledger Flow: fluxo, mapa de agentes e templates |
| `knowledge/01_produto/` … `knowledge/07_decisoes-tecnicas/` | Convenção da KB do **produto que adota o Ledger Flow** (vazia até ser preenchida) |
| `knowledge/releases/` | Convenção para release notes permanentes |

## Como adotar em outro projeto

1. Copie `agents/` e `knowledge/` para o repositório do produto.
2. Para o Cursor carregar os papéis, copie (ou faça symlink de) `agents/*.mdc` para `.cursor/rules/`.
3. Preencha a KB com o produto real — visão, regras, arquitetura, módulos, padrões, integrações.
4. No Linear, use os status: `Backlog` → `Todo` → `In Progress` → `Review` → `Document` → `Done`.
5. Conecte o MCP do Linear.
6. Preencha `agents/test-credentials.mdc` só no ambiente local, com contas **deste** projeto. Nunca publique essas credenciais.

Não copie para o novo projeto: nome, domínio, tenants, stack, regras de negócio ou credenciais de outro produto.

## Leitura obrigatória

1. [`knowledge/README.md`](knowledge/README.md) — índice da KB
2. [`knowledge/00_meta/linear-cursor-workflow.md`](knowledge/00_meta/linear-cursor-workflow.md) — fluxo completo
3. [`knowledge/00_meta/mapa-de-agentes.md`](knowledge/00_meta/mapa-de-agentes.md) — etapa → agente → output

## Papéis

| Etapa Linear | Agente | Instrução |
| --- | --- | --- |
| Backlog | Product Analyst | `agents/product-analyst.mdc` |
| Backlog | Software Architect | `agents/software-architect.mdc` |
| In Progress | Backend Engineer | `agents/backend-engineer.mdc` |
| In Progress | Frontend Engineer | `agents/frontend-engineer.mdc` |
| Review | Tech Lead | `agents/tech-lead.mdc` |
| Review | QA Analyst | `agents/qa-analyst.mdc` |
| Document | Technical Writer | `agents/technical-writer.mdc` |

## Princípios

- **Linear** é a fonte de verdade operacional da demanda. Análises, reviews e QA vão na Issue, não em arquivos temporários no Git.
- **`knowledge/`** só recebe conhecimento permanente.
- Decisões bloqueantes: perguntar no chat do Cursor, registrar no Linear, só então concluir a etapa.
