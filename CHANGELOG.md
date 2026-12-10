# Changelog

Formato: [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). Versionamento: SemVer.

## [Unreleased]

### Adicionado
- Bootstrap de adoção: duas frases reconhecidas pela regra sempre ativa — projeto novo (`Inicie um novo projeto chamado X…`) e projeto existente (`Aplique a metodologia do ledger flow… no projeto X`). Fonte de verdade em `kb-template/00_meta/bootstrap.md` (ordem Linear/Git, regras comuns, aplicar arquivos, caso Comprice). Fora do ciclo Backlog → Done: o agente executa o bootstrap e responde no chat; não move status, não abre Issue e não fica em silêncio até Done.
- Pré-voo Linear + Git no bootstrap: gates de MCP Linear, time com os seis status (MCP não cria time/status), Git local, auth GitHub e integração workspace GitHub ↔ Linear; pause e oriente no chat se faltar.

### Alterado
- README: seção "Como adotar" aponta para `bootstrap.md` e mantém o mapa de arquivos aplicados; pré-requisitos alinhados ao pré-voo.

## [2.0.0] — 2026-12-04

### Mudanças incompatíveis
- Estrutura do pacote: `agents/` → `rules/` (papéis opcionais em `rules/optional/`); `knowledge/` → `kb-template/`; `agents/test-credentials.mdc` → `local/test-credentials.mdc.example`.
- Refinamento com a Issue em `Todo`: `Backlog` é só fila; ao iniciar, o orquestrador move para `Todo`, roda Product Analyst → (UX/UI) → Software Architect e avança para `In Progress`.
- Execução contínua: um comando no chat leva a Issue até `Done`, sem pausas entre papéis; o chat fica em silêncio até `Done`, exceto no Gate de Emergência.
- Decisões: padrão "Decisão Assumida + Gate de Emergência" (`decision_policy: assumed`); o Gate de Decisão continua disponível como `decision_policy: gate`.
- Só o orquestrador move status; os papéis fazem handoff.

### Adicionado
- `ledger-flow.yml` por projeto (`ledger-flow.example.yml`): versão do método, caminho da KB, time e projeto no Linear, módulos e políticas.
- Módulo opcional UX/UI Designer, com Gate de UX/UI (§8.3) e template de spec.
- Módulo opcional User Docs Writer (§13), com provedor `folder` (`knowledge/08_usabilidade/`) ou `mintlify`.
- Módulo opcional Deploy (§14): nunca automático; `Done` e merge não autorizam deploy.
- Loop automático de Review (§10.3) com limite `review_loop_max` (padrão 2). O Tech Lead devolve aos Engineers antes do QA quando há correção obrigatória.
- Fechamento em `Done` (§15.3): resumo + PR; merge só com "sim" inequívoco.
- Commit por passo (§15.4); PR aberto em `In Progress` com restauração de status (§15.6); base do PR definida pela política de Git do projeto (§15.7).
- Proporcionalidade documental (§15.5).
- Release notes por PR para a branch de produção (§11.4), em `knowledge/releases/`.
- QA usa credenciais locais de `test-credentials.mdc`, que nunca é versionado.
- `LICENSE` (Apache-2.0 com Commons Clause) e `NOTICE`.

### Alterado
- Regra sempre ativa enxuta: princípios, decisões, status e handoff comuns saíram dos papéis e foram para a regra sempre ativa e o workflow.
- Texto repetido entre os papéis saiu para a regra sempre ativa e para o workflow. O processo próprio de cada papel foi mantido.

### Removido
- Mensagens de "etapa concluída" e "comandos para continuar" no chat durante o pipeline.

## [1.7] — 2026-08-17
- Primeira versão publicada do Ledger Flow.
