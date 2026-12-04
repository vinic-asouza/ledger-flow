# Ledger Flow

Metodologia de **workflow de desenvolvimento com IA**: agentes com papéis definidos, Linear como fonte de verdade operacional e uma base de conhecimento permanente.

Não descreve um produto. Cada projeto que adotar o Ledger Flow preenche `knowledge/01_produto/` em diante com o próprio domínio, stack e regras.

O fluxo cobre o ciclo da demanda no Linear até `Done` (refinamento, implementação, review, QA e documentação técnica interna). Módulos opcionais: Gate de UX/UI, documentação de usabilidade para o usuário final e Deploy (nunca automático).

## Estrutura

```text
ledger-flow/
├── README.md
├── CHANGELOG.md
├── LICENSE
├── NOTICE
├── ledger-flow.example.yml
├── rules/                             # papéis (.mdc)
│   ├── linear-cursor-workflow.mdc     # alwaysApply: true
│   ├── product-analyst.mdc
│   ├── software-architect.mdc
│   ├── backend-engineer.mdc
│   ├── frontend-engineer.mdc
│   ├── tech-lead.mdc
│   ├── qa-analyst.mdc
│   ├── technical-writer.mdc
│   └── optional/
│       ├── ux-ui-designer.mdc
│       └── user-docs-writer.mdc
├── kb-template/                       # esqueleto da KB do projeto
│   ├── README.md
│   ├── 00_meta/
│   ├── 01_produto/ … 07_decisoes-tecnicas/
│   ├── releases/
│   └── optional/08_usabilidade/
└── local/
    └── test-credentials.mdc.example
```

## Pré-requisitos

- Linear com o MCP configurado no Cursor, e um time com os status `Backlog, Todo, In Progress, Review, Document, Done`.
- Integração GitHub ↔ Linear (necessária para o §15.6).
- Cursor com Project Rules em `.cursor/rules/`.

## Como adotar

Até existir o plugin, a adoção é manual:

1. Copiar `rules/*.mdc` e os `rules/optional/*.mdc` dos módulos ativos para `.cursor/rules/`.
2. Copiar `kb-template/00_meta/` para `<kb_path>/00_meta/` (padrão `knowledge/00_meta/`).
3. Criar os esqueletos `01…07`, `releases/` e `08_usabilidade/` só se ainda não existirem.
4. Criar `ledger-flow.yml` a partir de `ledger-flow.example.yml`.
5. Copiar `local/test-credentials.mdc.example` para `.cursor/rules/test-credentials.mdc` e garantir a linha correspondente no `.gitignore`.

O projeto fixa a versão em `ledger_flow_version`. A KB do produto (`01…07`, `releases/`) nunca é sobrescrita.

Não copie para o novo projeto: nome, domínio, tenants, stack, regras de negócio ou credenciais de outro produto.

## Leitura obrigatória

1. [`kb-template/README.md`](kb-template/README.md) — índice da KB (convenção)
2. [`kb-template/00_meta/linear-cursor-workflow.md`](kb-template/00_meta/linear-cursor-workflow.md) — fluxo completo
3. [`kb-template/00_meta/mapa-de-agentes.md`](kb-template/00_meta/mapa-de-agentes.md) — etapa → agente → output

## Parâmetros (`ledger-flow.yml`)

Copie `ledger-flow.example.yml` para a raiz do projeto como `ledger-flow.yml`. Chaves principais: `ledger_flow_version`, `kb_path`, `index_name`, `linear`, `roles`, `user_docs`, `decision_policy`, `review_loop_max`, `commit_per_step`, `git_policy_file`, `pr`, `releases`, `deploy`.

## Papéis

| Etapa Linear | Agente | Instrução |
| --- | --- | --- |
| Todo | Product Analyst | `rules/product-analyst.mdc` |
| Todo | Software Architect | `rules/software-architect.mdc` |
| Todo (opcional) | UX/UI Designer | `rules/optional/ux-ui-designer.mdc` |
| In Progress | Backend Engineer | `rules/backend-engineer.mdc` |
| In Progress | Frontend Engineer | `rules/frontend-engineer.mdc` |
| Review | Tech Lead | `rules/tech-lead.mdc` |
| Review | QA Analyst | `rules/qa-analyst.mdc` |
| Document | Technical Writer | `rules/technical-writer.mdc` |
| Document (opcional) | User Docs Writer | `rules/optional/user-docs-writer.mdc` |

## Princípios

- **Linear** é a fonte de verdade operacional da demanda. Análises, reviews e QA vão na Issue, não em arquivos temporários no Git.
- **`knowledge/`** só recebe conhecimento permanente.
- Decisão Assumida registrada no Linear; chat só em Gate de Emergência e em Done.

## Versionamento

O método usa SemVer. Cada projeto fixa a versão aplicada em `ledger_flow_version` no `ledger-flow.yml`.

## Licença

**Licença.** O Ledger Flow é distribuído sob a Apache License 2.0 com a condição "Commons Clause" v1.0 (veja `LICENSE` e `NOTICE`). Você pode usar, copiar, modificar e redistribuir o método, inclusive aplicá-lo nos seus produtos e projetos comerciais. Não pode vender o Ledger Flow em si, nem um produto ou serviço cujo valor venha inteira ou substancialmente dele (por exemplo, revendê-lo como pacote, plugin ou serviço hospedado). Por essa condição, o Ledger Flow é *source-available*, e não *open source* no sentido da OSI.
