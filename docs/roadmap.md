# Roadmap — etapas

> **Cada linha é um prompt.** Etapas pequenas: rápidas de gerar, fáceis de revisar e de corrigir.
> Uma etapa por vez, com o "OK" do professor entre elas ([HARNESS.md](../HARNESS.md), regras 1 e 2). Histórico: [relatorios/](relatorios/README.md).

Legenda: ✅ Validada · ☑️ Concluída — aguardando validação · ⏳ Planejada · 🔒 Bloqueada por pendência
Quem faz: **IA** = agente · **Prof.** = ação do professor (painel Supabase, GitHub, Vercel, executar SQL)

## Como pedir uma etapa
```text
Execute a etapa 1.2 do roadmap.
```
Para corrigir sem avançar: `Corrija na etapa 1.2: <o que está errado>` (gera relatório novo).
Etapa que crescer demais é dividida em `x.ya` / `x.yb`.

## Fase 0 — Concepção

| # | Etapa | Quem | Status | Relatório |
|---|---|---|---|---|
| 0.1 | Visão, funcionalidades e modelo de dados (itens 1–3 do PROMPT 1) | IA | ✅ | R-000 |
| 0.2 | Análise do legado; estrutura de trabalho (CLAUDE.md, relatórios, roadmap, decisões, pendências); Git local ligado ao GitHub | IA | ✅ | R-001 |
| 0.3 | Itens 4–6 do PROMPT 1: matriz de permissões (RLS), telas e rotas, pastas `specs/`, `database/`, `frontend/` | IA | ✅ (P6–P8 seguem abertas) | R-002 |

## Fase 1 — [SEG] Fundação, autenticação, cadastros e frequência básica

| # | Etapa | Quem | Histórias | Status | Relatório |
|---|---|---|---|---|---|
| 1.1 | Primeiro commit e push para o GitHub (docs + harness) | IA + Prof. | — | ✅ antecipada (feita junto com 0.1–0.2) | R-002 |
| 1.2 | Criar `frontend/` (Vite + React JS), instalar dependências, Tailwind v4, pastas `src/`; estrutura da raiz no padrão do GP2 | IA | — | ✅ | R-003 |
| 1.3 | Criar projeto no Supabase, desativar confirmação de e-mail, preencher `frontend/.env` | Prof. (guiado) | — | ⏳ | |
| 1.4 | `database/schema.sql` comentado: tabelas, constraints, trigger de `profiles`, `is_admin()`, RLS | IA → Prof. executa | H01–H09 | ⏳ | |
| 1.5 | Seed fictício (turmas, disciplinas, contas de teste) e promoção do primeiro admin | IA → Prof. executa | — | ⏳ | |
| 1.6 | Cliente Supabase, `services/`, `AuthContext`, tela de login, logout, conta desativada | IA | H01 | ⏳ | |
| 1.7 | Rotas por perfil, layout com `Outlet`, "Acesso negado" e 404 | IA | H02 | ⏳ | |
| 1.8 | Admin: CRUD de alunos (desativar com confirmação) | IA | H03 | ⏳ | |
| 1.9 | Admin: contas de professores e responsáveis (Edge Function `criar-usuario`) | IA + Prof. (deploy da função) | H04 | ⏳ | |
| 1.10 | Admin: turmas, disciplinas, ofertas e vínculos responsável ↔ aluno | IA | H05, H06 | ⏳ | |
| 1.11 | Professor: minhas ofertas e registro de frequência | IA | H07, H08 | ⏳ | |
| 1.12 | Responsável: meus filhos e histórico de frequência | IA | H09 | ⏳ | |

## Fase 2 — [QUA] Indicadores, ocorrências, mensagens, qualidade e publicação

| # | Etapa | Quem | Histórias | Status | Relatório |
|---|---|---|---|---|---|
| 2.1 | Correção de frequência e histórico com filtros | IA | H10, H11 | ⏳ | |
| 2.2 | Conceito de frequência e cota de faltas (cálculo centralizado + alertas) | IA | H12, H13 | ⏳ | |
| 2.3 | Ocorrências (professor registra, responsável consulta) | IA | H14, H15 | ⏳ | |
| 2.4 | Mensagens (enviar, histórico, não lidas, marcar como lida) | IA | H16, H17 | ⏳ | |
| 2.5 | Indicadores do painel do admin | IA | H18 | ⏳ | |
| 2.6 | Impeccable: instalar, `docs/design.md`, revisar telas | IA | — | ⏳ | |
| 2.7 | Roteiro de testes de RLS (negativos entre perfis e no mesmo perfil) e responsividade | IA + Prof. | H19 | ⏳ | |
| 2.8 | Vercel (`vercel.json`, variáveis `VITE_`), Site URL/Redirect URLs no Supabase | IA + Prof. | H19 | ⏳ | |
