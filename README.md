# Gestão de Equipe Dismax

Sistema web (SPA em HTML/CSS/JavaScript puro) para gestão de tarefas, rotinas recorrentes, acompanhamento de prazos, mapa mental e sugestões da equipe de Trade Marketing & B.I da Dismax, com persistência no **Supabase** e cache local (`localStorage` / `sessionStorage`).

---

## Sumário

1. [Arquitetura e Fluxo Geral](#arquitetura-e-fluxo-geral)
2. [Funcionalidades do Site](#funcionalidades-do-site)
3. [Estrutura de Arquivos e Como Cada Um Foi Trabalhado](#estrutura-de-arquivos-e-como-cada-um-foi-trabalhado)
   - [`index.html`](#indexhtml)
   - [`supabase-config.js`](#supabase-configjs)
   - [`supabase-client.js`](#supabase-clientjs)
   - [`auth.js`](#authjs)
   - [`script.js`](#scriptjs)
   - [`style.css`](#stylecss)
4. [Banco de Dados (Tabelas no Supabase)](#banco-de-dados-tabelas-no-supabase)
5. [Perfis de Acesso e Permissões](#perfis-de-acesso-e-permissões)
6. [Modo Local / Contingência Offline](#modo-local--contingência-offline)

---

## Arquitetura e Fluxo Geral

O aplicativo carrega os scripts em ordem sequencial no `index.html`:

```text
@supabase/supabase-js (CDN)
        │
        ▼
supabase-config.js  ──► define window.SUPABASE_CONFIG (url, anonKey)
        │
        ▼
supabase-client.js  ──► cria window.dxSupabase e expõe window.dxApi
        │
        ▼
auth.js             ──► expõe window.dxAuth (sessão do membro em localStorage)
        │
        ▼
script.js           ──► estado S/U, autenticação, views, eventos e sincronização
```

Ao abrir a página, `bootstrap()` (em `script.js`) verifica `window.dxAuth.load()`:
- Se não houver usuário salvo, exibe a tela de login (`showLogin()`) enquanto dispara `syncFromRemote()` em segundo plano.
- Se houver cache local em `localStorage` (`dx_board_v1`), entra imediatamente com os dados em cache (`enterApp()`) e sincroniza com o Supabase via `syncFromRemote()`, atualizando a interface em seguida.
- Se não houver cache local, aguarda `syncFromRemote()` antes de montar a tela principal.

---

## Funcionalidades do Site

### 1. Autenticação por E-mail Corporativo
- Login via e-mail cadastrado na tabela `membros` do Supabase.
- Identificação automática do perfil (`gerente` para cargos **Gerente** e **Coordenador**; `analista` para **Supervisor**, **Analista de Trade** e **Promotor**).
- Sessão persistida em `localStorage` (`dx_me`) com logout no botão de sair do cabeçalho.

### 2. Barra Lateral, Busca Global e Navegação
- Alternância entre as **7 visualizações**: `Tabela principal`, `Rotinas diárias`, `Kanban`, `Mapa mental`, `Painel e atrasos`, `Sugestões de melhoria` e `Equipe`.
- **Busca em tempo real** (`#sideSearch`): pesquisa por título da tarefa, nome dos responsáveis ou descrição dentro do escopo visível ao usuário e mostra prévia clicável na sidebar.
- **Filtro por departamento** (`#sideDepts`): exibe contagem de tarefas abertas e badge de atrasos por departamento.
- **Alternância de tema** (`Clean` / `Dark`) persistida em `localStorage` (`dx_mode`) e suporte a **Tela cheia**.

### 3. Tabela Principal (`#tabela`)
- Agrupamento de tarefas por **departamentos** (com opção de recolher/expandir grupo, editar título do departamento para gerentes e barra de resumo/distribuição de status `battery()`).
- Edição inline de título da tarefa, adição rápida no rodapé de cada grupo (`+ Adicionar tarefa`) e abertura do painel lateral (`drawer`) para detalhes completos.
- Popovers rápidos na linha da tarefa para:
  - **Responsáveis** (múltiplos responsáveis ordenados por departamento);
  - **Status** (`Não iniciado`, `Em andamento`, `Em aprovação`, `Travado`, `Concluído`);
  - **Prazo** (`Hoje`, `Amanhã`, `+7d`, data customizada ou limpar prazo);
  - **Prioridade** (1 a 5 estrelas: `Mínima` até `Crítica`).
- Cálculo automático de linha do tempo (`timeline()`), progresso (`progress()`), tags de prazo (`dueTag()`) e `doneAt` ao concluir.
- **Filtros na toolbar**:
  - Por **responsável** (avatares clicáveis);
  - Por **atrasadas** (`Atrasadas (N)`);
  - Por **status** (seleção múltipla nos chips `Todos`, `Não iniciado`, `Em andamento`, `Em aprovação`, `Travado`, `Concluído`, com contadores dinâmicos);
  - Botão **Limpar filtros** e persistência dos filtros da sessão em `sessionStorage` (`dx_ui`).

### 4. Rotinas Diárias / Recorrentes (`#rotinas`)
- Cadastro e edição de rotinas com frequência: **Diária (seg a sex)** (`uteis`), **Diária (todos os dias)** (`todos`), **Semanal** (`semanal` com dias específicos) ou **Mensal** (`mensal` com dia do mês ajustado ao último dia quando necessário).
- Navegação por data (`Dia anterior`, `Próximo dia`, `Voltar para hoje`) bloqueando marcação em datas futuras.
- Controle de atraso no horário configurado (`rLate()`), histórico visual dos últimos **7 dias** (`rSquares()`), aderência dos últimos **30 dias** (`rStats()`) e botão **Copiar pendências de hoje** (`rPendText()`).
- Persistência direta de conclusão na tabela `execucoes_rotina` do Supabase via `dxApi.setRoutineExecution(routineId, executionDate, completed)`.

### 5. Quadro Kanban (`#kanban`)
- Colunas por status com ordenação por prazo.
- **Drag & Drop** nativo (`dragstart`, `dragover`, `dragleave`, `drop`, `dragend`) para mover tarefas entre status e atualizar `doneAt` automaticamente ao mover para `Concluído`.
- Criação de tarefa já no status da coluna pelo botão `+ Adicionar`.

### 6. Mapa Mental (`#mapa`)
- Visualização espacial em canvas com departamentos ao centro (anel de progresso em `conic-gradient`) conectados por curvas SVG (`mmPath()`, `mmLinks()`) às demandas.
- Arraste livre (`pointerdown`, `pointermove`, `mmEnd()`) de departamentos e demandas com salvamento das coordenadas em `S.mm` (incluindo mover tarefa de departamento ao soltar sobre outro círculo).
- Controles de legenda, ocultar/mostrar concluídas, zoom (`-`, `+`, `Ver tudo`), reorganização automática e tela cheia dedicada.

### 7. Painel e Atrasos (`#painel`)
- KPIs do quadro: **Tarefas abertas**, **Em atraso**, **Vencem em 7 dias**, **Travadas**, **Rotinas de hoje** e **Entregas no prazo**.
- Para gerentes: gráfico de **Carga por responsável** clicável (abre a tabela filtrada pela pessoa).
- Listas de **Tarefas atrasadas** (com botão `Copiar cobrança` via `cobrancaText()`) e **Próximos 7 dias**.

### 8. Sugestões de Melhoria (`#sugestoes`)
- **Sugestões automáticas** (`insights()`): alertas críticos, de atenção e informativos gerados dinamicamente (acúmulo de atrasos, prioridades altas paradas perto do prazo, tarefas travadas, concentração de carga, tarefas sem responsável/prazo e rotinas pendentes).
- **Ideias da equipe**: envio de sugestões (`ideaForm`), votação (`vote`) e ordenação por votos.

### 9. Equipe (`#equipe`)
- Cards por membro com foto (redimensionada no navegador via `<canvas>` em `resizeImage()`), cargo, departamento e estatísticas de tarefas (`Abertas`, `Atrasadas`, `Concluídas` para gerentes).
- Gerentes podem adicionar novos membros (`member-add`), alterar nome/cargo/departamento e excluir membros (`member-del`).

---

## Estrutura de Arquivos e Como Cada Um Foi Trabalhado

### `index.html`
Ponto de entrada da aplicação:
- Configura metadados, título (`Gestão de Equipe Dismax`) e fontes Google (`Figtree` e `Poppins`).
- Importa a folha de estilos `style.css`.
- Define o container raiz `<div id="root"></div>`, onde toda a interface é renderizada dinamicamente.
- Carrega o SDK `@supabase/supabase-js@2` via jsDelivr e os módulos locais na ordem necessária (`supabase-config.js` → `supabase-client.js` → `auth.js` → `script.js`).

### `supabase-config.js`
Arquivo de configuração isolado para credenciais do projeto Supabase:
- Define `window.SUPABASE_CONFIG` com `url` e `anonKey`.
- Mantido separado do restante do código para facilitar troca de ambiente (homologação/produção) sem alterar a lógica de sincronização.

### `supabase-client.js`
Camada de integração com o Supabase encapsulada em uma IIFE, expondo `window.dxSupabase` e `window.dxApi`:
- **Inicialização defensiva**: lê `window.SUPABASE_CONFIG` (ou aliases), cria o cliente com `persistSession: false` e `autoRefreshToken: false` (já que o login é gerenciado via tabela `membros` + `auth.js`). Caso falte configuração ou SDK, ativa `makeOfflineApi()` para fallback local sem quebrar a interface.
- **`deterministicUuid(seed)`**: gera UUIDs v4 determinísticos válidos via hash FNV-1a (para `subtarefas`, `atualizacoes_tarefa` e `execucoes_rotina`), garantindo compatibilidade com colunas `uuid` no PostgreSQL.
- **Helpers de escrita e verificação**: `checkResult()`, `doUpsert()`, `doInsert()`, `doDeleteIn()` e `pruneOrphans()`.
- **`publish(S, opts)`**:
  - Protege contra envio de estado vazio não inicializado.
  - Faz upsert de `quadros`, `departamentos`, `membros`, `tarefas`, `rotinas` e `ideias`.
  - Sincroniza tabelas filhas de tarefas (`tarefas_responsaveis`, `subtarefas`, `atualizacoes_tarefa`).
  - Se `opts.isGerente` for verdadeiro, remove registros órfãos removidos no front-end (`pruneOrphans`, incluindo `membros` somente quando `opts.allowPruneMembers` está ativo).
- **`setRoutineExecution(routineId, executionDate, completed)`**:
  - Consulta `execucoes_rotina` por `(routine_id, execution_date)`.
  - Se o registro já existe, atualiza `completed` e `completed_at`; se não existe e `completed` for `true`, insere novo registro com UUID determinístico. Evita sobrescritas concorrentes em marcações diárias da equipe.
- **`load()`**:
  - Executa `Promise.all` nas 10 tabelas do banco (ordenando `departamentos`, `subtarefas`, `atualizacoes_tarefa` e `execucoes_rotina` por `execution_date` decrescente).
  - Reconstrói índices em memória (`ownersByTask`, `subsByTask`, `updatesByTask`, `doneByRoutine`, `doneAtByRoutine`) e devolve o objeto no formato esperado por `script.js`.
  - Registra qualquer erro em `lastLoadError` (consultável via `getLastError()`).
- **Diagnóstico**: `ping()` e `selfTest()` (testa leitura em todas as 10 tabelas via `console.table`).

### `auth.js`
Módulo simples de persistência da sessão local do usuário logado (`window.dxAuth`):
- Armazena `{ id, ts }` sob a chave `dx_me` no `localStorage`.
- Métodos: `save(member)`, `load()`, `clear()` e `logout()` (limpa a chave e recarrega a página).

### `script.js`
Núcleo completo da aplicação em uma IIFE com `"use strict"`:
- **Constantes e Estado (`S` e `U`)**:
  - `STATUS`, `PRIO`, `IDEA_ST`, `CARGOS`, `COLORS`, `ICONS` (SVGs inline) e `VIEWS`.
  - `S`: estado de dados do quadro (`board`, `members`, `groups`, `tasks`, `ideas`, `routines`, `mm`), normalizado por `normalizeState()` e persistido em cache local (`dx_board_v1`).
  - `U`: estado de interface (`view`, `q`, `dept`, `person`, `lateOnly`, `statuses`, `openTask`, `me`, `tipo`, `readonly`, `rday`, `editR`, `mmZoom`, `mmHideDone`, `mmFull`, rascunhos e estado de popovers), persistido parcialmente em `sessionStorage` (`dx_ui`).
- **Persistência (`localSave`, `scheduleSave`, `doSave`, `commit`, `syncFromRemote`)**:
  - `commit()` salva localmente, atualiza `dx_ui` e re-renderiza a tela; `scheduleSave()` aplica debounce de `1200ms` antes de chamar `doSave()` -> `dxApi.publish()`.
  - `syncFromRemote()` atualiza `S` com os dados do Supabase, limpa eventuais filtros obsoletos em `U` (`dept`, `person`, `statuses`) e atualiza o cache local.
- **Escopo e Filtros (`scoped`, `filtered`)**:
  - `scoped()` aplica filtro de departamento e restringe visibilidade do perfil `analista` apenas às tarefas criadas por ele ou atribuídas a ele.
  - `filtered(ignoreStatus)` aplica busca textual, responsável, atrasadas e filtro múltiplo de status na tabela principal (`U.statuses`).
- **Renderizadores modulares**:
  - `shell()` e `renderNav()`: estrutura da sidebar, busca lateral (`renderSearch()`), abas mobile, avatares no header e seletor de tema.
  - `renderToolbar()`: ações contextuais, filtros de pessoas, atrasadas e barra de status (`.sfilter`).
  - `renderTable()` / `rowHTML()`, `renderRotinas()`, `renderKanban()`, `renderMapa()`, `renderPainel()`, `renderSugestoes()`, `renderEquipe()`.
  - `openDrawer()` / `closeDrawer()` e `showPopover()` / `hidePopover()`.
- **Delegação global de eventos**:
  - Listeners globais em `document` (`click` em `onClick`, `change` em `onChange`, `input` em `onInput`, `keydown` em `onKey`, `submit` em `onSubmit` / `onLoginSubmit`, drag de Kanban, pointer drag de Mapa Mental e `hashchange` em `onHash`) roteados via atributos `data-act`, `data-bind`, `data-addrow`, `data-mmdrag` e `data-drag`.
- **Bootstrap e Login**:
  - `showLogin()`, `enterApp()`, `onLoginSubmit()` e `bootstrap()`.

### `style.css`
Folha de estilos organizada em blocos temáticos com suporte nativo a modo claro (`Clean`) e escuro (`Dark`) via variáveis CSS:
- **Tokens e Tema**: `--bg`, `--surface`, `--surface-2`, `--cell`, `--text`, `--muted`, `--border`, `--line`, `--primary`, `--crit`, `--warn`, `--ok`, `--info`, respondendo a `prefers-color-scheme: dark`, `[data-theme]` e `[data-mode]`.
- **Base e Layout**: `.app`, `.side`, `.main`, `.head`, `.toolbar`, `.content`, `.chip`, `.sfilter` (barra de filtros de status), `.pfilter` (filtro por avatares), `.av` (avatares), `.tag`, `.pill`, `.pop`, `.drawer`, `.toast`.
- **Estilos por View**:
  - **Tabela**: `.tbl-wrap`, `.group`, `.grid`, `.ghead`, `.row`, `.c.fill`, `.tl` (timeline), `.battery`, `.stars`, `.owner-stack`.
  - **Rotinas**: `.r-top`, `.r-sum`, `.r-bar`, `.r-grid`, `.chk`, `.sqs` / `.sq` (quadradinhos de 7 dias), `.r-form`.
  - **Kanban**: `.kanban`, `.kcol`, `.kcard`, estados `.dragging` e `.over`.
  - **Mapa Mental**: `.mm-stage`, `.mm-bar`, `.mm-wrap`, `.mm-canvas`, `.mm-dept`, `.mm-node`, estados `.red` / `.yellow` / `.green`.
  - **Painel / Sugestões / Equipe**: `.kpis`, `.kpi`, `.load-row`, `.lt`, `.sg-grid`, `.sg`, `.idea`, `.team`, `.mcard`.
- **Login e Responsividade**: `.login`, `.login-card` e media queries para telas `<= 980px` e `<= 560px`, além de `prefers-reduced-motion: reduce`.

---

## Banco de Dados (Tabelas no Supabase)

| Tabela | Papel no Sistema |
| --- | --- |
| `quadros` | Metadados do quadro (`id`, `name`, `description`). |
| `departamentos` | Grupos/departamentos da tabela e rotinas (`board_id`, `name`, `color`, `collapsed`, `order_index`). |
| `membros` | Usuários da equipe para login e atribuição (`name`, `role`, `email`, `photo_url`, `color`, `departamento_id`). |
| `tarefas` | Tarefas principais (`group_id`, `creator_id`, `title`, `description`, `status`, `priority`, `start_date`, `due_date`, `done_at`). |
| `tarefas_responsaveis` | Relação N:N entre `tarefas` e `membros` (`task_id`, `member_id`). |
| `subtarefas` | Checklist de cada tarefa (`task_id`, `title`, `done`, `order_index`). |
| `atualizacoes_tarefa` | Histórico de comentários/atualizações por tarefa (`task_id`, `author_id`, `content`, `created_at`). |
| `rotinas` | Definição das rotinas recorrentes (`group_id`, `owner_id`, `creator_id`, `title`, `frequency`, `days_of_week`, `day_of_month`, `time`, `since`). |
| `execucoes_rotina` | Registro diário de conclusão das rotinas (`id`, `routine_id`, `execution_date`, `completed`, `completed_at`). |
| `ideias` | Banco de ideias e votação (`author_id`, `title`, `description`, `votes`, `status`, `created_at`). |

---

## Perfis de Acesso e Permissões

Definidos em `CARGOS` e `tipoDe()` no `script.js`:
- **Gerente** (`Gerente`, `Coordenador`):
  - Visualiza todas as tarefas e rotinas de todos os membros.
  - Pode criar/renomear departamentos, editar quadro, atribuir responsáveis em tarefas, gerenciar equipe (`member-add`, `member-del`, alterar cargo/departamento) e acionar remoção de órfãos no Supabase.
- **Analista** (`Supervisor`, `Analista de Trade`, `Promotor`):
  - Visualiza e edita tarefas em que é criador (`creator`) ou responsável (`owners`), e rotinas em que é criador ou responsável (`owner`).
  - Pode atualizar própria foto, votar/enviar ideias e marcar conclusão de suas rotinas.

---

## Modo Local / Contingência Offline

- Todo o estado `S` é salvo localmente em `localStorage` (`dx_board_v1`) a cada alteração, mesmo antes do debounce de envio ao Supabase.
- Caso `SUPABASE_CONFIG` esteja vazio, o SDK não carregue ou ocorra erro de permissão/rede, `window.dxApi` opera em fallback offline e o indicador de status no cabeçalho (`#saveBadge`) informa o estado atual (`Salvando…`, `Salvo no Supabase`, `Sincronizado`, `Modo local` ou `Salvo neste navegador`).
