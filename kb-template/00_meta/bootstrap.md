---
type: meta-bootstrap
titulo: Bootstrap — adoção do Ledger Flow
ultima_atualizacao: 2026-12-10
versao: "2.0.0"
tags: [meta, bootstrap, adocao, ledger-flow]
---

# Bootstrap — adoção do Ledger Flow

Isto **não** é demanda de produto e **não** entra no ciclo Backlog → Done. É bootstrap: prepara o projeto para o workflow. O pipeline contínuo, o silêncio do chat e os papéis só começam depois, quando houver uma Issue.

Este arquivo é a **fonte de verdade** dos dois comandos de adoção. A regra sempre ativa reconhece as frases; o detalhe operacional está aqui.

Antes de criar qualquer coisa: leia o Ledger Flow em https://github.com/vinic-asouza/ledger-flow, no commit da versão que o projeto vai pinar em `ledger_flow_version`. Em seguida rode o **pré-voo**.

## Frases que disparam o bootstrap

**Projeto novo:**

> Inicie um novo projeto chamado X utilizando as instruções do ledger flow (https://github.com/vinic-asouza/ledger-flow)

**Projeto que já existe:**

> Aplique a metodologia do ledger flow (https://github.com/vinic-asouza/ledger-flow) no projeto X

`X` é o nome do produto. No projeto existente, `X` também pode ser a pasta local ou o repositório GitHub.

Nessas frases o agente **executa o bootstrap** e **responde no chat** com o que criou. Não move status, não abre Issue e não fica em silêncio até Done.

## Pré-voo (antes de criar qualquer coisa)

Ordem: ler o método → checar Linear → checar Git/GitHub. Se um gate falhar, **oriente no chat, pause e espere**. Não crie projeto Linear, pasta Git nem arquivos do método com pré-voo incompleto.

Não há “MCP do Git”. O método usa Git local (CLI) e GitHub (`gh` e/ou MCP Github com capacidade de escrita).

### Linear

1. **MCP.** Confirme que o MCP Linear responde (ex.: `whoami` ou `list_teams`). Se falhar: peça conta/workspace em [linear.app](https://linear.app), conectar o MCP Linear no Cursor e retomar a frase de adoção. O agente não cria conta Linear nem configura o MCP sozinho.
2. **Time do fluxo.** Liste os times e, para cada candidato, os status (`list_issue_statuses`). O time do fluxo precisa ter **exatamente** `Backlog`, `Todo`, `In Progress`, `Review`, `Document` e `Done` (esses nomes). “In Review” no lugar de `Review`, ou ausência de `Document`, desqualifica o time para `linear.team`.
3. **O MCP não cria time nem status.** A API GraphQL do Linear permite `teamCreate` / `workflowStateCreate`, mas o MCP do Cursor **não** expõe essas mutations. Se nenhum time servir: oriente o usuário na UI — `Settings → Team → Workflow` (criar time se preciso; adicionar/renomear status para os seis nomes) — e pause. Não improvise com status “parecidos”.
4. **Mais de um time** com os seis status: pergunte qual usar (ambíguo).

### Git e GitHub

1. **Git local.** `git` disponível. Identidade de commit resolvível (`user.name` / `user.email`). Não altere `git config`. Se o commit falhar por falta de e-mail, use só naquele commit o nome e o e-mail já presentes nos outros repositórios do usuário e avise.
2. **Auth GitHub.** Para projeto novo (criar repo + `push` de `main`): confirme autenticação — `gh auth status` e/ou MCP Github capaz de criar/listar repositórios. Sem auth: oriente login (`gh auth login`, SSH ou token) e pause. Não diga “conecte o MCP do Git”.
3. **Conta / org.** Se houver dúvida entre conta pessoal e organização (ou irmãos em owners diferentes), pergunte antes de criar o repositório.
4. **Integração GitHub ↔ Linear (§15.6).** É configuração do **workspace** no Linear (Settings → Integrations), não do MCP. O bootstrap **não** depende dela para criar o resource. Se a integração já valer para a organização, registre. Se faltar, diga o que ficou por fazer — o pipeline de Issues ainda roda; a automação de status ao abrir PR não. Não trate o resource do projeto como se a integração estivesse pronta.

### Depois do pré-voo

Só então inspecione projetos irmãos e prossiga (projeto novo ou existente). Crie assim que o padrão do workspace for inequívoco.

## Regras comuns

- Rode o **pré-voo** acima. Em seguida inspecione o Linear e o Git. Crie assim que o padrão do workspace for inequívoco.
- Pergunte só quando a escolha for ambígua ou destrutiva: já existe projeto Linear ou repositório com esse nome; mais de um time tem os status do método; a visibilidade dos repositórios irmãos diverge; a KB do produto já tem conteúdo que seria sobrescrito; ou o remote atual aponta para outro lugar.
- O **time do fluxo** é o time cujos status de Issue são `Backlog`, `Todo`, `In Progress`, `Review`, `Document` e `Done`, com esses nomes. Um time com "In Review" no lugar de "Review", ou sem "Document", não serve para `linear.team`. Outros times do workspace podem entrar no projeto se os projetos irmãos fizerem isso, mas o `ledger-flow.yml` cita só o time do fluxo.
- Olhe os projetos irmãos do mesmo workspace **só para copiar a estrutura**: times, lead, título do link do repositório e visibilidade no GitHub. Deixe de fora texto de produto, stack, marcos, rótulos de módulo e credenciais desses projetos.
- Rótulos genéricos do time (Bug, Feature, Improvement e equivalentes) já servem. Não crie rótulo novo na adoção.
- `linear.project` recebe o nome do projeto no Linear. `linear.team` recebe a **key** do time do fluxo.
- No Linear, o vínculo com o Git que este bootstrap garante é o **resource** do projeto, título `Repositório GitHub`, URL do repo. A integração GitHub ↔ Linear exigida pelo §15.6 é configuração do workspace — ver pré-voo.
- Não altere `git config`. Se o commit falhar por falta de e-mail, use no ambiente só daquele commit o nome e o e-mail já presentes nos outros repositórios do usuário e avise.
- Módulos opcionais nascem desligados (`roles.ux_ui: false`, `roles.user_docs: false`). No projeto existente, ligue um módulo só quando o repositório já tiver esse material (spec de UX, ou docs de usuário em pasta ou Mintlify).
- Não invente visão, personas, stack, regras de negócio ou tenants. A KB `01…07` e `releases/` **nunca** é sobrescrita.

## Projeto novo

Ordem validada na prática: pré-voo → configurar o Linear → criar o Git com os arquivos já apontando para esse projeto → vincular a URL.

1. **Linear.** Nome = `X`. Lead = usuário autenticado. Time líder = time do fluxo. Inclua os outros times que todos os projetos irmãos de produto incluem. Status do projeto = `Planned`. Sem prioridade e sem datas. Um marco `MVP`, sem data, com escopo ainda não definido. Summary e descrição dizem que o produto ainda não está definido e que o ciclo de demandas segue o Ledger Flow no time do fluxo, com a KB em `knowledge/`. Projetos irmãos em "In Progress" estão assim porque já têm produto; um projeto sem produto fica `Planned`.
2. **Repositório.** Slug em minúsculas. Crie a pasta junto dos outros produtos do usuário; se isso não estiver claro, use `~/Projects/<slug>` ou `~/Developer/<slug>`, o que existir. `git init` na branch `main`. No Cursor, mude a raiz do workspace para essa pasta antes de escrever qualquer arquivo.
3. **Aplique os arquivos** do método (seção abaixo), com `ledger-flow.yml` já preenchido.
4. **Commit inicial** só com esse material. Crie o repositório no GitHub do usuário autenticado, na mesma visibilidade dos produtos irmãos, e envie `main`.
5. Adicione no projeto Linear o resource `Repositório GitHub`.
6. **Pare.** Relate nome, URL do Linear, URL do Git, time, status, versão pinada e o que ficou pendente do pré-voo (ex.: integração GitHub ↔ Linear). O próximo passo é o planejamento do produto pelo workflow do Ledger, quando o usuário descrever o produto. Não abra Issue e não preencha `knowledge/01_produto/` em diante.

## Projeto existente

1. Vá para o repositório de `X`. Não crie outro repositório.
2. Crie o projeto no Linear com o mesmo padrão estrutural dos irmãos. O status pode ser `In Progress` quando o produto já está em desenvolvimento. A descrição resume só o que o README e o código sustentam.
3. Vincule o remote GitHub que o repositório já tem.
4. Aplique os arquivos do método **sem sobrescrever** KB de produto já escrita. Se `ledger-flow.yml` ou `.cursor/rules/` já existirem, mostre o que mudaria e peça confirmação antes de substituir.
5. Em seguida alimente a base a partir do projeto atual. Leia código, README e docs e preencha `knowledge/01` a `07` só com o que estiver no repositório: visão, regras, arquitetura, módulos, padrões, integrações e ADRs que já forem decisões registradas. O que não estiver no repositório fica por escrever. Não copie domínio de outro produto.
6. Relate o que foi criado, o que foi preenchido na KB, o que ficou em aberto e pendências do pré-voo (ex.: integração GitHub ↔ Linear). O workflow de Issues passa a valer nas demandas seguintes.

## Aplicar os arquivos

Versão pinada = a versão do Ledger Flow lida no repositório do método.

1. Copie `rules/*.mdc` para `.cursor/rules/`. Copie `rules/optional/*.mdc` só dos módulos ativos.
2. Copie `kb-template/00_meta/` inteiro para `knowledge/00_meta/`, inclusive `templates/optional/`.
3. Copie os esqueletos `01…07`, `releases/` e `08_usabilidade/` só se ainda não existirem. O `08_usabilidade` sai de `kb-template/optional/08_usabilidade/` e entra em `knowledge/08_usabilidade/`. Ajuste o link do índice `knowledge/README.md` para esse caminho. O módulo `user_docs` continua desligado até ser ativado.
4. Crie `ledger-flow.yml` a partir de `ledger-flow.example.yml`. Preencha `ledger_flow_version`, `linear.team` e `linear.project`. Mantenha o restante no padrão do exemplo, salvo módulo que o projeto existente já justifique.
5. Publique o modelo em `.cursor/rules/test-credentials.mdc.example`. Copie-o para `.cursor/rules/test-credentials.mdc` e ignore esse caminho no `.gitignore`. Credenciais preenchidas ficam fora do Git.
6. Copie `LICENSE` e `NOTICE` do método, porque os arquivos do método estão sendo redistribuídos. Não copie o README nem o CHANGELOG do método como se fossem do produto. O README do produto é curto: nome, versão e commit do Ledger Flow, caminhos do manifesto, das regras e da KB, link do projeto no Linear, e onde ficam as credenciais locais.
7. Não traga nome, domínio, tenants, stack, regras ou credenciais de outro produto.

## Caso de referência

Comprice, dezembro de 2026, workspace Linear White Space.

- Time do fluxo: Development, key `DEV`, com `Backlog`, `Todo`, `In Progress`, `Review`, `Document` e `Done`. Marketing entrou no projeto porque Flock e Finto estão em Development e Marketing, mas o Marketing não tem Review nem Document, então `linear.team` ficou `DEV`.
- Projeto Linear `P-DEV-7`, status `Planned`, lead Vinicius Souza, sem prioridade e sem datas, marco MVP sem data. Nenhum rótulo novo. Resource `Repositório GitHub`.
- Irmãos usados só como estrutura: Flock (`P-DEV-2`) e Finto (`P-DEV-6`). Texto, marcos e rótulos de domínio deles (Members, Congregations, Groups, Integration, Settings) não foram para o Comprice.
- Git: https://github.com/vinic-asouza/comprice, público como os irmãos, pasta `/home/vinicius-souza/Projects/comprice`, Ledger Flow 2.0.0 no commit `4ac813584d0a72d00c61057682907069707bae3b`.
- O `.gitconfig` tinha nome e não tinha e-mail. O commit usou, só naquela execução, `Vinicius Souza <32015296+vinic-asouza@users.noreply.github.com>`, igual aos outros repositórios. A configuração do Git não foi alterada.
- A KB de produto ficou nos índices vazios. O planejamento do Comprice não começou.

## Pronto quando

- Pré-voo passou (ou o chat orientou e pausou nos gates faltantes, sem criar à força).
- Projeto novo: Linear + Git + arquivos do método vinculados; relato no chat; parou antes de inventar produto; nenhuma Issue aberta.
- Projeto existente: sem novo repositório; KB de produto preservada ou preenchida só com o que o código mostra; relato do criado, do preenchido e do em aberto.
