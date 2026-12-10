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
│   ├── 00_meta/                       # bootstrap.md, workflow, mapa, templates
│   ├── 01_produto/ … 07_decisoes-tecnicas/
│   ├── releases/
│   └── optional/08_usabilidade/
└── local/
    └── test-credentials.mdc.example
```

## Pré-requisitos

O bootstrap checa isso no **pré-voo** (`bootstrap.md`) e pausa com orientação se faltar algo:

- Conta Linear + MCP Linear conectado no Cursor; time com os status `Backlog, Todo, In Progress, Review, Document, Done` (nomes exatos). O MCP **não** cria time nem status — isso é na UI do Linear.
- Git local + autenticação GitHub (`gh` e/ou MCP Github com escrita) para criar/enviar o repositório. Não há “MCP do Git”.
- Integração GitHub ↔ Linear no workspace (necessária para o §15.6; o bootstrap registra se faltar).
- Cursor com Project Rules em `.cursor/rules/` (instalados na adoção).

## Como adotar

A adoção é **bootstrap**, não demanda de produto: não entra no ciclo Backlog → Done. Instruções completas (frases, ordem, regras e caso de referência): [`kb-template/00_meta/bootstrap.md`](kb-template/00_meta/bootstrap.md).

No chat do Cursor, use uma destas frases (`X` = nome do produto; no existente, também pasta ou repositório):

- Projeto novo: `Inicie um novo projeto chamado X utilizando as instruções do ledger flow (https://github.com/vinic-asouza/ledger-flow)`
- Projeto existente: `Aplique a metodologia do ledger flow (https://github.com/vinic-asouza/ledger-flow) no projeto X`

O agente lê o método, roda o pré-voo (Linear + Git/GitHub), configura Linear e Git conforme o caso, aplica os arquivos e responde no chat. Não abre Issue e não inventa produto.

Mapa do que o bootstrap aplica (miolo de “aplicar os arquivos”; detalhe e ordem em `bootstrap.md`):

| Origem no Ledger Flow | Destino no projeto |
| --- | --- |
| `rules/*.mdc` (+ `rules/optional/` dos módulos ativos) | `.cursor/rules/` |
| `kb-template/00_meta/` (inteiro) | `knowledge/00_meta/` |
| Esqueletos `01…07`, `releases/`, `optional/08_usabilidade/` | `knowledge/…` (só se ainda não existirem) |
| `ledger-flow.example.yml` | `ledger-flow.yml` (preencher versão, time e projeto) |
| `local/test-credentials.mdc.example` | `.cursor/rules/test-credentials.mdc.example` → cópia local `test-credentials.mdc` (no `.gitignore`) |
| `LICENSE`, `NOTICE` | raiz do projeto (redistribuição do método) |

O projeto fixa a versão em `ledger_flow_version`. A KB do produto (`01…07`, `releases/`) nunca é sobrescrita.

Não copie para o novo projeto: nome, domínio, tenants, stack, regras de negócio ou credenciais de outro produto.

## Leitura obrigatória

1. [`kb-template/README.md`](kb-template/README.md) — índice da KB (convenção)
2. [`kb-template/00_meta/bootstrap.md`](kb-template/00_meta/bootstrap.md) — adoção (bootstrap)
3. [`kb-template/00_meta/linear-cursor-workflow.md`](kb-template/00_meta/linear-cursor-workflow.md) — fluxo completo
4. [`kb-template/00_meta/mapa-de-agentes.md`](kb-template/00_meta/mapa-de-agentes.md) — etapa → agente → output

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
