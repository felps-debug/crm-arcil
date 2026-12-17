# Contrato: Mudança no Sincronizador ERP (Fase 2, fora deste repo)

**Workflow**: n8n "ERP — SALDO DE ESTOQUE" (roda de hora em hora; lê saldo do NetOne)
**Responsável**: não formalizado. Mudança aplicada via API do n8n em 2026-09-23 03:58 UTC, a pedido do dono do repositório.
**Não bloqueia** o merge da Fase 1 (clarificação Q4).

## Mudança exigida (RF-016)

Nos `UPDATE products_{consumer,reseller,installer,builder_architect} p SET estoque = v.qtd FROM (VALUES …) v(codigo, qtd) WHERE p.codigo_erp = v.codigo`:

```sql
  AND p.estoque IS DISTINCT FROM v.qtd
```

E o mesmo nos `UPDATE … SET estoque_transito = v.qtd`:

```sql
  AND p.estoque_transito IS DISTINCT FROM v.qtd
```

`IS DISTINCT FROM` trata `NULL → 5`, `5 → NULL` e `5 → 6` como mudança, e `NULL → NULL` e `5 → 5` como igual. É exatamente o que o edge case da spec pede.

**Upsert de catálogo** (PostgREST `UPDATE products_installer SET content, embedding, …`): só regenerar embedding e mandar a linha quando `nome` ou `content` mudarem em relação ao que está gravado. Comparar pelo hash de `content` no n8n antes de chamar a API.

## Aplicado em 2026-09-23

- Workflow `krRXPmBmuEOkRXRi` ("ERP — SALDO DE ESTOQUE"), nó **MONTA SQL**. Backup do estado anterior em `docs/backups/n8n/erp-saldo-estoque-2026-09-23.json` (fora do git).
- Os quatro UPDATEs por tabela ganharam o filtro de "só se mudou":
  - `SET estoque = v.qtd ... AND p.estoque IS DISTINCT FROM v.qtd`
  - `SET estoque = NULL WHERE p.estoque IS NOT NULL AND ...` (antes regravava NULL sobre NULL)
  - os mesmos dois para `estoque_transito`
- O `sku` já tinha `IS DISTINCT FROM`.
- **Upsert de catálogo** (workflow "ERP INTEGRAÇÃO", `IJ5BbOBcRMDF8Fjr`): o ramo agendado já compara nome/marca/grupo/preço com o banco antes de gravar e gerar embedding. Não foi alterado.
- Linha de base de `n_tup_upd` antes da mudança: consumer 1.435.704 · installer 1.435.786 · reseller 2.427.895 · builder_architect 48.917.
- **Primeira execução depois da mudança** (231037, 2026-09-23 04:00 UTC, 16,5 s, sucesso): `n_tup_upd` não mudou em nenhuma das 4 tabelas — 0 regravações num lote sem mudança (antes: as ~3.300 linhas, duas vezes). Falta conferir uma execução em horário comercial, com saldo mudando, para a outra metade do CS-006.

## Procedimento

1. **Recarregar** a aba do editor do n8n antes de editar (armadilha do AGENTS.md: salvar pelo editor sobrescreve mudanças feitas via API).
2. Exportar o JSON do workflow atual pra `docs/backups/n8n/erp-saldo-estoque-<data>.json`.
3. Anotar a linha de base: `select relname, n_tup_upd from pg_stat_user_tables where relname like 'products_%';`
4. Aplicar a mudança e salvar.
5. Esperar 2 execuções.

## Validação (CS-006, CS-007)

- `n_tup_upd` cresce **no máximo** o número de produtos cujo saldo mudou de verdade entre duas execuções. Conferir contra o ERP ou pelo log do n8n, que deve registrar `rowCount` por UPDATE.
- Lote idêntico → `rowCount = 0` em todos os UPDATEs.
- Durante uma execução, rodar a medição do dashboard ([quickstart.md](../quickstart.md) §4). O p95 tem que ficar ≤ 2 s.

## Rollback

Reimportar o JSON salvo no passo 2.

## ERP INTEGRAÇÃO: comparação por tabela (2026-12-17)

O ramo agendado do `IJ5BbOBcRMDF8Fjr` comparava e roteava só por `codigo_erp`. O mesmo produto mora em mais de uma tabela (ar-condicionado em consumer + reseller, peça em installer + reseller), e o `Map` ficava com a última tabela lida do banco e com o último destino do ERP. A comparação olhava uma cópia e o update ia para outra, então nunca convergia:

- `products_installer`: 145.279 updates desde 13/11 (~170 por hora, quase todos não-HOT, com embedding novo a cada vez), contra 1.021 em consumer e 3.622 em reseller.
- 1.062 produtos com preço diferente entre tabelas. Em consumer + reseller, 777 de 778. Numa amostra de 40, reseller batia com o ERP em 33 e consumer em nenhuma.
- Uma execução (473690) montou 395 updates, 2 inserts e 71 deletes.

Mudanças, feitas via API do n8n (backup em `docs/backups/n8n/wf-IJ5BbOBcRMDF8Fjr-2026-12-17.json`, fora do git):

- **Execute a SQL query**: um `UNION ALL` com a tabela de cada linha (`t` = C/I/R/A), `codigo_erp`, `preco_venda` e `metadata`, no lugar de quatro `SELECT metadata`.
- **Code in JavaScript1**: chave `rota|codigo_erp`. Toda cópia que existe no banco é comparada com o ERP e atualizada na própria tabela; insert só nos destinos do ERP; delete continua só sinalizado (`Switch4` desligado e sem saída). Preço compara a coluna `preco_venda`, com meio centavo de tolerância.
- **variaveis4 / variaveis5**: `metadata` passa a sair de `JSON.stringify`. O template antigo quebrava o JSON quando o nome tinha aspas (10 produtos), e esses voltavam como "novos" toda hora.

A primeira execução depois do desbloqueio do Supabase corrige de uma vez as cópias atrasadas (~1.100 updates com embedding). Daí em diante, só o que o ERP mudou.

Efeito colateral: a API pública do n8n recusa `settings.availableInMCP`, então o workflow saiu do MCP do n8n. Religar em Settings no editor, se fizer falta.

Validação: `n_tup_upd` de `products_installer` em 22:40 UTC de 17/12 era 145.279. Depois da primeira execução completa, cada hora deve somar só os produtos que mudaram no ERP.
