# Especificação e Plano — App de Financeiro Pessoal no Glide

## Premissas de construção (Glide real)
- **Mobile-first**: fluxo principal em até 2 toques por ação comum (lançar, editar, filtrar, exportar).
- **Autosave nativo**: sempre que possível, Inputs conectados diretamente às colunas da linha atual.
- **Sem recursos inventados**: uso de tabelas, colunas computadas, componentes (Cards/Collections/Charts/Tabs/Drawer/Actions) e Actions do Glide.
- **Escalável**: separação clara entre dados transacionais, agregações mensais e fila de exportação PDF.

---

## 1) MODELO DE DADOS (tabelas e colunas exatas)

> Convenção: `id` como Row ID, datas em UTC, moeda numérica (sem símbolo no dado).

### 1.1 `Transactions`
**Objetivo:** registros de entradas/saídas e vínculo com metas/projetos/categorias.

Colunas base:
- `id` (Row ID)
- `user_email` (Email / Text)
- `date` (DateTime)
- `month_key` (Text, ex: `2026-03`)
- `description` (Text)
- `amount` (Number, valor absoluto)
- `type` (Choice/Text: `Income` | `Expense`)
- `category_id` (Text / Relation key)
- `goal_id` (Text / opcional)
- `project_id` (Text / opcional)
- `account` (Text opcional, ex: Nubank, Itaú)
- `invoice_ref` (Text opcional, para “Fatura”)
- `is_archived` (Boolean)
- `created_at` (DateTime)
- `updated_at` (DateTime)
- `last_saved_at` (DateTime)
- `save_state` (Text: `Saving` | `Saved` | `Error`)

### 1.2 `Categories`
**Objetivo:** taxonomia para pizza e filtros.

Colunas base:
- `id` (Row ID)
- `user_email` (Email/Text)
- `name` (Text)
- `kind` (Choice/Text: `Income` | `Expense`)
- `color` (Text, nome/código)
- `icon` (Text / Emoji)
- `is_default` (Boolean)
- `is_archived` (Boolean)
- `sort_order` (Number)

### 1.3 `Goals`
**Objetivo:** metas financeiras com progresso e pin.

Colunas base:
- `id` (Row ID)
- `user_email` (Email/Text)
- `name` (Text)
- `description` (Text)
- `target_amount` (Number)
- `current_amount_manual` (Number opcional, quando controle manual)
- `start_date` (Date)
- `due_date` (Date opcional)
- `status` (Choice/Text: `Active` | `Completed` | `Paused` | `Archived`)
- `is_pinned` (Boolean)
- `is_archived` (Boolean)
- `folder` (Text default `Metas`)
- `updated_at` (DateTime)
- `last_saved_at` (DateTime)
- `save_state` (Text)

### 1.4 `Projects`
**Objetivo:** iniciativas financeiras paralelas (viagem, reforma, etc.).

Colunas base:
- `id` (Row ID)
- `user_email` (Email/Text)
- `name` (Text)
- `description` (Text)
- `budget_amount` (Number)
- `spent_amount_manual` (Number opcional)
- `start_date` (Date)
- `end_date` (Date opcional)
- `status` (Choice/Text: `Active` | `Completed` | `OnHold` | `Archived`)
- `is_archived` (Boolean)
- `folder` (Text default `Projetos`)
- `updated_at` (DateTime)
- `last_saved_at` (DateTime)
- `save_state` (Text)

### 1.5 `MonthlySummary` (recomendada)
**Objetivo:** performance e gráficos sem custo de cálculo excessivo em tempo real.

Colunas base:
- `id` (Row ID)
- `user_email` (Email/Text)
- `month_key` (Text `YYYY-MM`)
- `month_start` (Date)
- `gross_income` (Number)
- `total_expense` (Number)
- `net_income` (Number)
- `tx_count` (Number)
- `updated_at` (DateTime)

> Pode ser mantida por Action “upsert” ao salvar transações **ou** atualizada via Glide Big Tables com refresh periódico.

### 1.6 `ExportRequests`
**Objetivo:** fila de exportações PDF e rastreio de status.

Colunas base:
- `id` (Row ID)
- `user_email` (Email/Text)
- `request_type` (Choice/Text: `Resumo` | `Extrato` | `Fatura` | `Metas` | `Projetos` | `Completo`)
- `period_type` (Choice/Text: `Este mês` | `Últimos 30` | `Últimos 60` | `Custom`)
- `period_start` (Date opcional)
- `period_end` (Date opcional)
- `include_summary` (Boolean)
- `include_goals` (Boolean)
- `include_categories` (Boolean)
- `include_detailed` (Boolean)
- `include_invoices` (Boolean)
- `include_projects` (Boolean)
- `privacy_hide_descriptions` (Boolean)
- `status` (Choice/Text: `Draft` | `Generating` | `Ready` | `Error`)
- `provider` (Choice/Text: `DocsAutomator` | `PDFMonkey`)
- `payload_json` (Text/JSON)
- `pdf_link` (URL)
- `error_message` (Text)
- `created_at` (DateTime)
- `updated_at` (DateTime)

---

## 2) COLUNAS COMPUTADAS (Relations, Queries, Rollups, If-Then-Else, Single Value etc.)

## 2.1 Em `Transactions`
- `rel_category` (Relation: `category_id` -> `Categories.id`)
- `category_name` (Lookup via `rel_category`)
- `signed_amount` (Math/If-Then-Else):
  - se `type = Income` => `amount`
  - se `type = Expense` => `amount * -1`
- `expense_only` (If-Then-Else): se `Expense`, retorna `amount`, senão `0`
- `income_only` (If-Then-Else): se `Income`, retorna `amount`, senão `0`
- `is_current_month` (If-Then-Else comparando `month_key` com mês atual)

## 2.2 Em `Categories`
- `rel_transactions` (Relation: `id` -> `Transactions.category_id`, filtrado por `user_email`)
- `rollup_expense_sum` (Rollup SUM de `expense_only`)
- `rollup_income_sum` (Rollup SUM de `income_only`)
- `expense_share_pct` (Math = `rollup_expense_sum / total_expense_context`)

> `total_expense_context` pode vir de User Profile ou linha de contexto (Single Value).

## 2.3 Em `Goals`
- `rel_goal_transactions` (Relation: `id` -> `Transactions.goal_id`)
- `saved_from_tx` (Rollup SUM de `income_only` ou regra de categoria “Poupança/Meta”)
- `current_amount_effective` (If-Then-Else):
  - se `current_amount_manual` preenchido -> usar manual
  - senão -> `saved_from_tx`
- `progress_pct` (Math = `current_amount_effective / target_amount`, limitado a 1)
- `remaining_amount` (Math = `target_amount - current_amount_effective`)
- `due_label` (If-Then-Else): sem prazo => “Sem prazo”; com prazo vencido => “Em atraso”

## 2.4 Em `Projects`
- `rel_project_transactions` (Relation: `id` -> `Transactions.project_id`)
- `spent_from_tx` (Rollup SUM de `expense_only`)
- `spent_amount_effective` (If-Then-Else manual vs rollup)
- `budget_remaining` (Math = `budget_amount - spent_amount_effective`)
- `budget_used_pct` (Math = `spent_amount_effective / budget_amount`)

## 2.5 Em `MonthlySummary`
- `rel_transactions_month` (Relation por `user_email + month_key`)
- `gross_income_calc` (Rollup SUM de `income_only`)
- `expense_calc` (Rollup SUM de `expense_only`)
- `net_income_calc` (Math = `gross_income_calc - expense_calc`)
- `tx_count_calc` (Rollup COUNT)
- (Opcional) `gross_prev_month` / `net_prev_month` (Single Value via Query)
- `gross_variation_pct` / `net_variation_pct` (Math)

## 2.6 Em `ExportRequests`
- `period_label` (Template: tipo + datas)
- `is_custom_period_valid` (If-Then-Else: start/end obrigatórios quando `period_type = Custom`)
- `can_generate` (If-Then-Else: validações mínimas)
- `ready_to_open` (If-Then-Else: `status = Ready` e `pdf_link` não vazio)

---

## 3) ESTRUTURA DE TELAS NO GLIDE (componentes e layout)

## 3.1 Página 1 — Dashboard

### Estrutura
1. **Top bar**: título + filtro de período (choice chip: mês atual / 30 / 60 / custom).
2. **Cards KPI (3)**:
   - Renda Bruta
   - Saídas
   - Renda Líquida/Disponível
   - com variação opcional vs período anterior
3. **Box “Metas Fixadas”** (Collection/Card list): 2–4 metas `is_pinned = true`.
4. **Gráfico pizza** (Chart): gastos por categoria.
5. **Destaque “Líquido disponível”** (Highlight card logo abaixo ou sobreposto no bloco de gráfico).
6. **Últimos lançamentos** (Collection/List): ordenar por data desc, com ações inline editar/excluir.
7. **FAB “+ Lançamento”** (Action button).

### Componentes Glide recomendados
- **Container Cards / Rich Text / Collection / Chart / Action Row / Inline Actions**.
- **Form Screen** para adicionar/editar transação (com autosave ao editar em tela de detalhe).

## 3.2 Página 2 — Metas & Projetos

### Estrutura
1. **Sidebar/Drawer** com duas “pastas lógicas”:
   - Metas
   - Projetos
2. **Lista selecionável** do grupo ativo (Collection compacta).
3. **Painel principal** do item selecionado:
   - nome, status, progresso, valor alvo/orçado, saldo/restante
   - ações: Renomear, Arquivar, Editar
4. **Gráfico combinado mensal**:
   - barras = renda bruta mensal (`MonthlySummary.gross_income`)
   - linha = renda líquida mensal (`MonthlySummary.net_income`)
5. **Interação por mês (tap no ponto/barra)**:
   - abre detalhe do mês com resumo
   - lista de transações do mês (filtrada)

### Observação prática Glide
- Se o componente de gráfico não suportar clique por ponto com ação direta, usar:
  - uma **Collection de meses** sincronizada com o gráfico para seleção,
  - ao tocar no mês da lista, seta `selected_month_key` no User Profile e atualiza o painel.

## 3.3 Página 3 — Exportar PDF (Wizard)

### Passos do wizard
1. **Tipo de arquivo** (Choice component)
2. **Período** (Choice + campos data para custom)
3. **Toggles de conteúdo**
4. **Revisão + Gerar PDF**

### Componentes
- Form container com progressivo (seções condicionais)
- Switch/Toggles
- Botão principal “Gerar PDF”
- Estado de execução (badge/status)
- Botão “Abrir PDF” quando `status = Ready`

---

## 4) WORKFLOWS / AÇÕES (Add Row, Update Row, Delete, Set Columns)

## 4.1 Criar transação
1. Action: **Show Form Screen**.
2. Submit: **Add Row em `Transactions`** com `save_state = Saving`, timestamps.
3. Pós-submit (encadeado):
   - **Set Columns**: `save_state = Saved`, `last_saved_at = now`.
   - (Opcional) atualizar/gerar linha em `MonthlySummary`.

## 4.2 Editar transação (autosave)
- Tela de detalhe da transação com Inputs ligados às colunas (`description`, `amount`, `category_id`, etc.).
- Ao mudar campo:
  - **Set Column** `save_state = Saving`
  - após atualização, **Set Column** `save_state = Saved` e `last_saved_at = now`.
- Feedback visual por texto/ícone condicional: “Salvando…” / “Salvo”.

## 4.3 Excluir transação
- Ação inline “Excluir”:
  - Confirm dialog
  - **Delete Row**
  - refresh automático dos rollups/KPIs

## 4.4 Fixar/Desfixar meta
- Ação no card da meta:
  - **Set Column** `is_pinned = not is_pinned`
- Limite visual: mostrar até 4 no dashboard (Query + Take first 4)

## 4.5 Selecionar item na sidebar (Metas/Projetos)
- No User Profile:
  - `selected_folder` (`Metas`/`Projetos`)
  - `selected_item_id`
- Ao tocar em item:
  - **Set Columns in User Profile**
  - painel principal usa Relation para carregar detalhes

## 4.6 Renomear e arquivar meta/projeto
- Renomear: ação **Show Edit Screen** -> **Set Columns**
- Arquivar: **Set Column** `is_archived = true`, `status = Archived`
- Collections padrão ocultam arquivados (Query filter)

## 4.7 Gerar PDF (Wizard + fila)
1. Botão “Gerar PDF”:
   - **Add Row em `ExportRequests`** com `status = Draft` + parâmetros.
2. Em seguida:
   - **Set Column** `status = Generating`.
3. Integração webhook/API (DocsAutomator ou PDFMonkey):
   - envia `id`, filtros e payload.
4. Retorno:
   - sucesso: **Set Columns** `status = Ready`, `pdf_link` preenchido.
   - erro: **Set Columns** `status = Error`, `error_message`.
5. UI:
   - se `Ready`, exibir botão **Abrir PDF**.

## 4.8 Tratar erro de exportação
- Mostrar bloco de erro com `error_message`.
- Ação “Tentar novamente”:
  - duplica parâmetros da request atual
  - cria nova linha `ExportRequests` com novo `id`.

---

## 5) CHECKLIST DE TESTES (casos de borda)

### Dados e cálculos
- [ ] Mês sem transações: KPIs = 0, gráficos sem quebra, mensagem amigável.
- [ ] Apenas entradas sem saídas: líquido = bruto, pizza de gastos vazia.
- [ ] Apenas saídas: bruto = 0, líquido negativo suportado.
- [ ] Categoria arquivada ainda vinculada a transação antiga aparece corretamente no histórico.

### Metas e projetos
- [ ] Meta sem prazo mostra “Sem prazo”.
- [ ] Meta com `target_amount = 0` não deve quebrar percentual (tratar divisão por zero).
- [ ] Mais de 4 metas fixadas: dashboard mostra no máximo 4 (regra definida).
- [ ] Projeto sem orçamento definido: esconder/ajustar barra de progresso.

### UX e navegação
- [ ] Seleção de item na sidebar persiste ao voltar para tela.
- [ ] Renomear item reflete imediatamente em listas e painel.
- [ ] Excluir transação atualiza lista “Últimos lançamentos” sem duplicidade.

### Exportação
- [ ] Export sem dados no período gera PDF com seção “sem movimentações” (ou bloqueio com aviso).
- [ ] Período custom inválido bloqueia botão gerar.
- [ ] Status transiciona corretamente: Draft → Generating → Ready/Error.
- [ ] `pdf_link` vazio com status Ready deve ser impedido por validação.

### Resiliência
- [ ] Offline/intermitência: alterações locais sinalizam erro de sync e permitem retry.
- [ ] Reabertura do app mantém estado salvo e filtros principais.

---

## Integração PDF — DocsAutomator vs PDFMonkey

## Caminho A: DocsAutomator
**Como funciona:** gera documento a partir de template Google Docs e exporta PDF.

Prós:
- Melhor para relatórios com **layout textual rico** e tabelas grandes.
- Edição de template amigável para não-dev.
- Fácil branding (logo/cabeçalho/rodapé) em Docs.

Contras:
- Dependência de ecossistema Google.
- Pode demandar ajustes de paginação mais manuais.

## Caminho B: PDFMonkey
**Como funciona:** gera PDF via template HTML/CSS + API.

Prós:
- Maior controle visual “pixel-level”.
- Bom para documentos com design moderno e blocos dinâmicos.
- API direta e robusta para automações.

Contras:
- Exige maior cuidado técnico no template HTML/CSS.
- Curva um pouco maior para time não técnico.

## Recomendação objetiva
- **Recomendo PDFMonkey** para este app por flexibilidade visual e melhor aderência a múltiplos tipos (Resumo/Extrato/Fatura/Metas/Projetos/Completo) com um pipeline único.
- **Escolha DocsAutomator** se o time já usa fortemente Google Workspace e prioriza manutenção por usuários não técnicos.

---

## AUTOSAVE — padrão recomendado
- Inputs diretos em colunas da linha ativa (evitar estado paralelo).
- Coluna `save_state` controlada por ações em sequência:
  - antes de gravar: `Saving`
  - ao concluir: `Saved`
  - falha: `Error`
- Exibir `last_saved_at` em texto discreto (“Salvo às 14:32”).
- Em formulários longos, salvar por seção para reduzir perda.

---

## VERSÃO A (UI/UX) — Clean Claro

## Tokens
- **Espaçamento:** base 8px; blocos 16px; separação de seção 24px.
- **Bordas:** raio médio (10–12px), linhas suaves.
- **Tipografia:** títulos semibold, corpo regular, números KPI com peso alto.
- **Cores:** fundo claro neutro, cards brancos, primária azul/teal suave, sucesso verde discreto, erro vermelho moderado.

## Organização visual
- Hierarquia: KPIs no topo > metas fixadas > pizza + líquido > últimos lançamentos.
- Muito espaço em branco para leitura rápida.
- Ícones simples por categoria para reconhecimento imediato.

## Padrões de componentes Glide
- **Cards + Collections compactas** para metas e lançamentos.
- **Chart pizza** com legenda curta.
- **Tabs** inferiores para Dashboard / Metas&Projetos / Exportar.
- **Drawer** opcional na página 2 para alternar Metas x Projetos.

## Microinterações
- “Salvando…” com spinner pequeno ao lado do campo editado.
- “Salvo” com check verde por 1–2s.
- Estado vazio com CTA (“Adicionar primeira transação”).
- Excluir com confirmação em duas etapas (segurança).

---

## VERSÃO B (UI/UX) — Dark Premium

## Tokens
- **Espaçamento:** base 8px, com blocos um pouco mais densos (12/16/20).
- **Bordas:** raio 12–14px, aparência “glass/card”.
- **Tipografia:** alto contraste, números grandes nos KPIs.
- **Cores:** fundo grafite, cards cinza-escuro, acento roxo/azul elétrico, positivo em verde neon suave, alertas âmbar.

## Organização visual
- Cards KPI com brilho/acento superior.
- Gráfico combinado com contraste forte (barras opacas + linha luminosa).
- Painel de detalhe de meta/projeto em destaque central.

## Padrões de componentes Glide
- **Collections em formato card denso** com badges de status.
- **Charts** com paleta reduzida e alto contraste.
- **Drawer lateral** mais relevante para navegação por pastas.
- **Action buttons** fixos com destaque visual.

## Microinterações
- Feedback de autosave com transição curta de cor (cinza -> verde).
- Skeleton/loading em cards e listas ao trocar período.
- Erro de export com banner contrastante + ação “Tentar novamente”.
- Editar/excluir com haptics (quando disponível no dispositivo).

---

## Decisões de UX (objetivas)
- **Menos cliques:** ações principais visíveis (FAB de lançamento, editar inline, pin rápido).
- **Leitura rápida:** KPIs e gráfico antes de listas longas.
- **Consistência:** padrões iguais de editar/salvar/excluir em todas as entidades.
- **Confiabilidade percebida:** status explícito de autosave e de geração de PDF.
