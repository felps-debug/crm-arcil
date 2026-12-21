<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

---

# ARCIL CRM — Documentação Técnica

## Stack
- **Next.js 16** (App Router) + React 19 + TypeScript
- **Supabase** (auth + database + storage + realtime)
- **Chatwoot** (Application API) — caixa de atendimento em `/atendimento`
- **n8n** (agentes de WhatsApp, syncs do ERP) + **serviço Python externo** (disparo de cobrança)
- **Sentry** (`@sentry/nextjs`) — opcional, desliga sozinho sem DSN
- **Tailwind CSS v4** + Framer Motion + Recharts
- **Vitest** (unit) + **Playwright** (e2e)

## Scripts

```
npm run dev        next dev
npm run build      next build
npm run lint       eslint
npm run typecheck  tsc --noEmit
npm run test       vitest run
npm run test:e2e   playwright test
```

CI (`.github/workflows/ci.yml`) roda lint → typecheck → test → build e depois e2e.
Usa `npm install`, **não `npm ci`**: o lockfile foi gerado no Windows e não carregava
as optional deps Linux-only (binários do sharp), o que fazia `npm ci` falhar no runner.
O `sharp` saiu junto com o gerador de imagem (2026-12-17); dá para tentar voltar ao `npm ci`.

## Estrutura de pastas

```
src/
  proxy.ts            → middleware do Next 16 (roda em TODA request, inclusive /login;
                        constrói o client Supabase server-side — sem env ele 500a antes
                        de qualquer página renderizar)
  app/
    page.tsx          → Dashboard / central operacional ao vivo
    admin/            → Gestão de usuários (superadmin only)
    agentes/          → Monitoramento dos agentes IA por segmento
    atendimento/      → Caixa de entrada Chatwoot (conversas, inboxes, mensagens)
    cerebro/          → "Cerebro Arcil" — placeholder, em construção
    cobranca/         → Disparo, monitoramento, board financeiro, follow-ups
    demanda-estoque/  → Catálogo de produtos + sinal de demanda
    leads/            → Tabela de leads com filtros
    login/            → Login (Turnstile opcional)
    api/
      admin/users/, admin/users/[id]/, admin/leads/[id]/, admin/activity/
      agents/summary/, agents/[id]/conversations/
      atendimento/inboxes/, atendimento/conversations/[id]/messages/
      cobranca/disparo/            → valida telefones, chama o Python, confere gravação
      cobranca/financial-handoffs/
      cobranca/reenviar-nao-disparados/
      dashboard/snapshot/          → o que o dashboard chama: todas as seções numa
                                     request (permissão por seção, Server-Timing)
      dashboard/summary/, dashboard/pending-center/  (compatibilidade)
      perf/traces/                 → etapas medidas no browser → performance_traces
      inventory/summary/
      leads/, leads/[id]/, leads/[id]/conversations/, leads/[id]/financial-handoff/
  components/
    console/   → console-shell.tsx (ConsolePage, ConsoleCard, ConsoleMetric,
                 ConsoleStatus, ConsoleButton, ConsoleInput, ConsoleTable,
                 ConsoleLoading, ConsoleError), console-skeleton, versiculo
    layout/    → sidebar, main-wrapper, providers, access-guard
    ui/        → badge, button, empty-state, toast, turnstile-widget, drawers
                 (lead-drawer, cobranca-log-drawer, agent-conversations-drawer)
  hooks/
    use-current-user.tsx → role + permissões (Context; NÃO seta loading em
                           refresh de token, senão AccessGuard desmonta a página)
    use-supabase.ts      → hook genérico; com chave (`useSupabase(key, fn)`) usa o cache de tela
    use-urgent-followups.tsx → UMA contagem de follow-ups urgentes por sessão
                           (snapshot abastece, sidebar lê)
    use-sidebar.tsx, use-theme.tsx
  lib/
    env.ts             → leitura saneada de TODA env var (strip de não-ASCII/BOM)
    client-api.ts      → useApi (cache de tela) + fetchJson
    api-cache.ts       → último dado de cada tela, SÓ em memória da aba (30 s
                         fresco, stale-while-revalidate). Nunca localStorage:
                         é dado pessoal. Logout limpa.
    realtime-sections.ts → tabela → seções do dashboard + janela de 2 s
    perf/              → trace-context (AsyncLocalStorage, timeStage, conta idas
                         ao Supabase), trace-server, trace-client, trace-validate
    versiculo-do-dia.ts, utils.ts
    chatwoot/client.ts → Chatwoot Application API (lança erro só na 1ª request)
    supabase/          → client.ts (browser), server.ts (cookies), admin.ts
                         (service role — só em API routes), queries.ts
    server/
      api-auth.ts          → requireApiUser / requireApiPermission /
                             requireStaffUser / superadmin — ENFORCEMENT real.
                             Leitura: getClaims (JWT ES256 verificado local).
                             Mutação: `{ strict: true }` → getUser, que
                             enxerga sessão revogada. Rota nova que ESCREVE
                             tem que passar strict.
      dashboard-snapshot.ts → seções do dashboard, cada fonte lida uma vez
      product-metrics.ts   → números do catálogo via rpc product_metrics()
      select-all-pages.ts  → paginação completa (PostgREST corta em 1.000 sem avisar)
      roles.ts             → ROLE_PERMISSIONS
      crm-data.ts          → (72 KB) agregações do CRM
      crm-metrics.ts, crm-labels.ts, demanda.ts
      financial-handoff.ts → handoff financeiro → vendedor
      env-guard.ts
  types/index.ts   → tipos das tabelas Supabase
  types/api.ts     → contratos das rotas /api
supabase/
  migrations/      → migrações versionadas (últimas: 20260923_product_metrics,
                     20260923_rls_initplan_my_role, 20260923_performance_traces)
  functions/hybrid-search/
  schema.sql
e2e/login.spec.ts
scripts/seed.mjs, scripts/generate-arcil-checklist-pdf.mjs
```

## Supabase

- **Projeto ID:** `swcqvrowqwylcegrcesu`
- **URL:** `https://swcqvrowqwylcegrcesu.supabase.co`
- **Tabelas principais:** `leads`, `followups`, `cobranca_log`, `cobranca_empresas`, `vendors`, `conversations`, `messages`, `user_profiles`, `financial_handoff_resolutions`, `cobranca_handoff_boleto_decisions`, `out_of_stock_requests`, `activity_log`
- **Produtos:** não existe `products_cache`. O catálogo vive em quatro tabelas por segmento — `products_consumer`, `products_reseller`, `products_installer`, `products_builder_architect` — e o CRM as unifica em `fetchProducts()`.
- **Buckets:** `chatbot-images` (fotos da parede) e `PDF` (imagens geradas) são do gerador de imagem, removido do CRM em 2026-12-17. Continuam no Storage com o histórico, assim como `image_generations` / `generated_images`, que o drawer do lead ainda mostra.
- **Migrações:** versionadas em `supabase/migrations/`. Toda mudança de schema entra como arquivo novo ali — não editar migração já aplicada.

### Estoque

O workflow n8n "ERP — SALDO DE ESTOQUE" grava `estoque` e `estoque_transito` de hora em hora nas **quatro** tabelas de produto (inclusive `products_builder_architect`, que tem a coluna). Em 2026-09-22, ~97% das linhas tinham saldo. `estoque` nulo continua significando "o ERP não mandou saldo" — nunca zero —, e a tela mostra "não sincronizado" nesse caso.

Contagem de produto é por `codigo_erp` (a mesma geladeira tem uma linha por segmento) e sai de `public.product_metrics()`: dashboard, pendências e `/demanda-estoque` usam o mesmo número. O sinal de demanda vem de `out_of_stock_requests`, que o agente preenche quando não consegue atender um pedido.

**Busca dos agentes de IA só devolve produto com saldo.** As RPCs `hybrid_search_{consumer,reseller,installer,builder,any}` (usadas pela edge function `hybrid-search`, que o sub-workflow `RAG 2 - Arcil` chama) filtram `estoque > 0` nos dois ramos da busca, antes do ranking (migração `20261008_busca_so_com_estoque`). Regra do negócio: **nunca oferecer produto sem estoque** — `estoque_transito` e saldo nulo também ficam de fora; pedido sem resultado vira linha em `out_of_stock_requests`. Antes, a Renata ofereceu 3 modelos zerados e deixou de fora os Philco 60.000 que tinham saldo (30/09/2026). Reversão em `docs/backups/rollback-busca-sem-filtro-estoque-20261008.sql` (pasta fora do Git; regenerável da migração).

**Os dois syncs só gravam o que mudou.** O "ERP — SALDO DE ESTOQUE" regravava todas as linhas toda hora (~2,4 mi de updates em `products_reseller`) até ganhar `IS DISTINCT FROM` nos UPDATEs (2026-09-23). O "ERP INTEGRAÇÃO" (nome, marca, grupo, preço e embedding) comparava o ERP com uma cópia só do produto e mandava o update para outra tabela: regravava ~170 produtos por hora em `products_installer` e deixou 777 ar-condicionados com preço velho em `products_consumer`. Desde 2026-12-17 compara cada cópia na própria tabela. Detalhes e rollback em `specs/001-otimizar-performance-crm/contracts/erp-sync-change.md`.

`estoque_transito` (migração `20260824_add_estoque_transito.sql`) rastreia o que está a caminho, separado do vendável.

### Lista de bloqueio (`blocked_phones`)

Números da própria Arcil (agentes, números de vendas) que o agente de WhatsApp ignora. O workflow n8n **AGENTE COMPLETO ARCIL** consulta a tabela no nó **LISTA DE BLOQUEIO**, logo depois de `VERIFICA NUMERO1`: número ativo encerra a execução sem criar lead e sem resposta da IA. Se a consulta falhar, a mensagem segue normal — a lista nunca pode calar o bot.

- Bloquear: `insert into blocked_phones (phone, motivo) values (55DDDNUMERO, motivo);` (13 dígitos, com o nono)
- Liberar para teste (ex.: Paulo testando o agente): `update blocked_phones set ativo = false where phone = ...;` e depois voltar para `true`.
- Os números não ficam no repositório, só no banco.

### Tabela `user_profiles`
Colunas: `id` (FK auth.users), `email`, `full_name`, `role` (enum), `permissions` (jsonb), `created_at`, `updated_at`

Enum `user_role`: `superadmin`, `owner`, `manager`, `vendor`, `employee`, `client`

Criada automaticamente via trigger `on_auth_user_created` quando um usuário é adicionado ao Auth.

### RLS
- `user_profiles`: usuário lê/edita apenas o próprio perfil
- Admin (service role) bypassa RLS → usar sempre via API routes (`/api/admin/`)
- Advisors do Supabase foram endurecidos em `20260903_advisor_hardening.sql` e `20260903_secure_financial_handoff_rpcs_and_chatbot_bucket.sql`. Rodar `get_advisors` depois de qualquer DDL.

## Roles e permissões

`ROLE_PERMISSIONS` vive em `src/lib/server/roles.ts` — essa é a fonte da verdade:

| Role        | Permissões                                                                                          |
|-------------|-----------------------------------------------------------------------------------------------------|
| superadmin  | view_all, manage_users, manage_roles, manage_cobranca, manage_estoque, manage_atendimento            |
| owner       | view_all, manage_cobranca, manage_estoque, manage_atendimento                                        |
| manager     | view_all, manage_cobranca, manage_atendimento                                                        |
| vendor      | view_leads                                                                                           |
| employee    | view_leads                                                                                           |
| client      | (nenhuma)                                                                                            |
| installer_manager | view_leads — **e preso ao segmento `INSTALLER`** (ver abaixo)                                  |
| builder_manager   | view_leads — **e preso aos segmentos `BUILDER` + `ARCHITECT`** (ver abaixo)                    |

`permissions` (jsonb em `user_profiles`) sobrescreve/estende o default do role por usuário.

### `installer_manager` e `builder_manager` — papéis presos a segmentos

Quem cuida só de uma área. `installer_manager` (Thiago): segmento `INSTALLER`. `builder_manager` (Claudio): `BUILDER` + `ARCHITECT` (engenheiros, construtoras, arquitetos). Veem Dashboard, Leads e Agentes IA **só desses segmentos**; sem conversas de lead, cobrança, financeiro nem estoque. Atendimento só se o admin der `manage_atendimento` + os inboxes (abaixo). O mapa papel → segmentos é `ROLE_SEGMENT_SCOPE` em `lib/server/roles.ts`; papel novo preso a segmento = valor novo no enum `user_role` (migração) + uma linha ali.

- **Isolamento no banco:** as políticas `staff_read_*` listam os papéis por nome e este não está nelas, então ele não lê nada direto pelo Supabase com o token dele. Todo dado passa pelas rotas, que usam o admin client. Se criar tabela nova com política `staff_read_*`, **não** inclua este papel sem decidir isso de propósito.
- **Escopo na API:** `segmentScope(role)` em `lib/server/roles.ts` → `lib/server/segment-scope.ts` (`scopeCore`, `scopeSummary`, `scopePending`, `scopeLeadDetail`). Rotas: `requireScopedUser` / `requireStaffScope` devolvem o `scope`; `requireUnscopedStaff` / `requireUnscopedUser` recusam o papel (conversas de lead, rotas `dashboard/summary` e `pending-center` legadas).
- **Rota nova que lê lead/conversa/venda por admin client** tem que escolher: aplicar `scope` ou usar uma das `requireUnscoped*`. Esquecer = vazamento de outros segmentos.
- **Dashboard:** sem realtime (RLS não entrega evento a ele), atualiza por polling de 60 s.
- Os toggles de módulo do `/admin` continuam valendo: dar `manage_*` a ele abre o módulo inteiro, sem escopo.
- **Atendimento com vários números:** quem não é manager+ vê só os inboxes do Chatwoot vinculados em `user_profiles` — `chatwoot_inbox_id` (texto, vínculo antigo) **somado** a `chatwoot_inbox_ids` (`integer[]`). `requireAtendimentoScope` devolve `scopedInboxIds`; lista, detalhe, envio e a lista de inboxes aplicam `lib/server/inbox-scope.ts`. No `/admin` o vínculo é por checkbox (marcar grava a lista e zera o campo antigo). Hoje o Thiago vê os inboxes 15 (Thiago), 23 (Rodiney) e 22 (Karina — era "Alex - Instaladores", renomeado no Chatwoot em 2026-10-08).

**Duas camadas, sempre as duas:**
- `<AccessGuard perm="...">` (`components/layout/access-guard.tsx`) só esconde a UI.
- `requireApiPermission("...")` / `requireStaffUser()` (`lib/server/api-auth.ts`) é o enforcement de verdade. Rota nova sem isso = dado exposto.

Super admins atuais: `lukeottoboni@gmail.com`, `welisonfelipe132@gmail.com`

## Variáveis de ambiente (`.env.local`)

Toda leitura passa por `src/lib/env.ts`, que remove não-ASCII e BOM — env var copiada do Windows já quebrou o header do fetch do Supabase mais de uma vez.

**Obrigatórias:**
```
NEXT_PUBLIC_SUPABASE_URL=https://swcqvrowqwylcegrcesu.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...        ← /api/admin/* e todo uso de createAdminClient
```

`OPENAI_API_KEY`, `N8N_CHATBOT_WEBHOOK` e `N8N_CONDENSADORA_WEBHOOK` eram do gerador de imagem e não são mais lidas; podem sair da Vercel.

**Atendimento (Chatwoot):**
```
CHATWOOT_BASE_URL=...
CHATWOOT_ACCOUNT_ID=...
CHATWOOT_API_ACCESS_TOKEN=...
```
Opcionais no boot: `lib/chatwoot/client.ts` só lança erro quando uma request precisa mesmo chegar no Chatwoot.

**Handoff financeiro:**
```
N8N_FINANCIAL_HANDOFF_WEBHOOK=...
N8N_FINANCIAL_HANDOFF_SECRET=...
```

**Cobrança (serviço Python):**
```
PYTHON_COBRANCA_URL=...      ← default hardcoded: https://arcil-arcil-cobranca-py.47nukb.easypanel.host/cobranca
PYTHON_BASE_URL=...          ← default hardcoded: mesma host, sem path
```

**Opcionais:**
```
NEXT_PUBLIC_TURNSTILE_SITE_KEY=...   ← sem isso o captcha do login some silenciosamente
NEXT_PUBLIC_SENTRY_DSN=...           ← client
SENTRY_DSN=...                       ← server/edge
SENTRY_ORG=, SENTRY_PROJECT=, SENTRY_AUTH_TOKEN=   ← upload de sourcemap no build
```
Sem DSN, o Sentry fica desabilitado e não envia nada — é seguro deixar em branco.

## Fluxo de Cobrança (Disparos)

**O disparo NÃO passa mais pelo n8n** — vai para um serviço Python externo
(`PYTHON_COBRANCA_URL`, hospedado no easypanel). `NEXT_PUBLIC_N8N_COBRANCA_WEBHOOK`
no `.env.local` é resíduo e não é lido por nenhum código.

1. Upload de CSV/XLSX em `/cobranca` (aba Disparar → `_components/disparar-tab.tsx`)
2. Frontend parseia com `xlsx` (sheetjs) — colunas: telefone/fone/celular/whatsapp, nome, valor, vencimento, documento
3. Preview antes de confirmar; teto de **1000 leads por disparo**
4. POST `/api/cobranca/disparo` (`requireApiPermission("manage_cobranca")`):
   - normaliza telefone para `^55\d{10,11}$`; recusados (vazio / fixo / inválido) **são gravados** em `cobranca_log` com `status_disparo = "NAO DISPARADO"` e o motivo em `metadata` — senão ninguém descobre que aquele boleto ficou de fora
   - encaminha os válidos ao serviço Python
   - `waitForRows()` reconsulta até 8 s: o Python responde 200 **antes** de inserir, e descarta lead em silêncio; a conferência existe por causa disso
5. Realtime (`postgres_changes`) atualiza a tabela ao vivo. O realtime emite **um evento por linha** — um disparo em lote grava dezenas de uma vez, então os refetches são agrupados com debounce (mesmo padrão em `src/app/page.tsx`)
6. `/api/cobranca/reenviar-nao-disparados` chama `POST {PYTHON_BASE_URL}/reenviar-pendentes`

Abas de `/cobranca`: Disparar · Logs · Financeiro (board de handoff) · Follow-ups · Técnico (superadmin).

## Gerador de imagem (removido em 2026-12-17)

A tela `/chatbot`, as rotas `generate-image`, `check-result` e `products/search`, a permissão `manage_gerador_imagem` e a composição da prévia (`sharp` + `satori`) saíram do CRM: o cliente deixou de usar. O histórico continua no banco e no Storage (ver Supabase acima). No n8n, o grupo do `Webhook` de path `6fdf0bcb-…` dentro de `PVtyGZ6gQrBABe83` era o do CRM e ficou sem chamador; os outros dois grupos do mesmo canvas não são do CRM. O código está no histórico do git, antes do commit que removeu.

## n8n

**Armadilha:** com o editor do n8n aberto numa aba, salvar de lá sobrescreve qualquer alteração feita via API depois que a aba foi aberta — o editor grava o estado inteiro que tem em memória. Um ramo inteiro (modo de ajuste) já sumiu assim. Recarregue a aba antes de editar manualmente.

## Design System

- Tipografia: **Montserrat** (UI — mesma fonte do site institucional arcil.com.br) + **IBM Plex Mono** (dados numéricos, classe `font-data`)
- Tema: variáveis CSS em `globals.css` — sempre `var(--bg-surface)`, `var(--text-primary)`, `var(--text-muted)`, `var(--border-strong)`, `var(--bg-inset)`
- Dark/light via classe `.dark` — NÃO usar `bg-white` hardcoded
- **Tela nova usa o console shell**, não os componentes antigos: `ConsolePage`, `ConsoleCard`, `ConsoleMetric`, `ConsoleStatus`, `ConsoleButton`, `ConsoleInput`, `ConsoleTable`, `ConsoleLoading`, `ConsoleError` (`components/console/console-shell.tsx`). `MetricCard`/`SectionTitle`/`Card` do design antigo não existem mais.
- Drawers de detalhe (lead, log de cobrança, conversas do agente) vivem em `components/ui/`.

## Armadilhas conhecidas

- **Lint local varre `.worktrees/`.** `eslint.config.mjs` ignora `.claude/worktrees/**`, mas os worktrees deste repo ficam em `/.worktrees/` (raiz). Resultado: `npm run lint` acha milhares de problemas dentro de checkouts aninhados. O CI passa porque lá não existe `.worktrees/`. Pra ver só o código real: `npx eslint src e2e scripts`.
- **`src/proxy.ts` roda em toda request**, `/login` inclusive, e constrói o client Supabase sem condição. Sem `NEXT_PUBLIC_SUPABASE_*` ele 500a antes de qualquer página aparecer — inclusive o próprio formulário de login.
- **Realtime emite um evento por linha.** Disparo em lote grava dezenas de linhas de uma vez. Agrupe numa janela de 2 s que abre no primeiro evento e **não reinicia** (`REALTIME_WINDOW_MS` em `lib/realtime-sections.ts`) — debounce que reinicia adia a tela indefinidamente durante um lote grande. No dashboard, cada tabela só invalida as seções que dependem dela.
- **Admin client ignora RLS.** Dado que o browser lia com RLS e passou a vir por rota com `createAdminClient` precisa da regra reaplicada à mão na rota — ex.: `activity`/`urgentFollowups` no snapshot exigem staff, porque a RLS `staff_read_*` barrava a role client.
- **`use-current-user` não seta `loading` em refresh de token.** O Supabase dispara `onAuthStateChange` toda vez que a aba volta ao foco; como `AccessGuard` desmonta os filhos enquanto carrega, isso apagava o estado de formulários longos (era o wizard do antigo gerador de imagem) só de trocar de aba.

## Deploy (Vercel)

- Projeto Vercel: `crm-arcil`, escopo **`felps-debugs-projects`** (`.vercel/project.json`). Conta `ottoboniluke` não tem acesso a esse escopo — `vercel` CLI/MCP retorna 403 sem re-autenticar nele.
- Push em `master` → deploy de produção automático via integração GitHub (`vercel[bot]`). PR → preview.
- **Região: `gru1`** (`vercel.json`), perto do banco em `sa-east-1`. Antes as funções rodavam no padrão `iad1` e cada query cruzava o continente. `performance_traces.region` confirma onde a função rodou.
- Repo canônico: `felps-debug/crm-arcil` (remote `origin`). `ottoboniluke/crm-arcil` é fork/espelho (remote `ottoboniluke`).
- Configurar as mesmas env vars do `.env.local` no painel da Vercel.
