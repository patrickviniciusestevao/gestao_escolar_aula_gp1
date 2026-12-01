# Decisões registradas

> Decisões de produto, arquitetura e regra de negócio, em ordem cronológica. Nova decisão = nova linha
> (não reescrever as antigas; se uma substituir outra, dizer qual). Perguntas ainda abertas ficam em [pendencias.md](pendencias.md).

| Data | Decisão | Situação | Ref. |
|---|---|---|---|
| 2026-11-30 | Stack: React + Vite (JS) + Tailwind v4 + React Router + TanStack Query + Supabase (Auth, PostgreSQL, RLS) + GitHub + Vercel; sem backend próprio | Aprovada (PROMPT 2) | PROMPT 2 |
| 2026-11-30 | Três perfis autenticados (`admin`, `professor`, `responsavel`); aluno sem conta | Aprovada (PROMPT 1) | PROMPT 1 §2 |
| 2026-11-30 | Relatório obrigatório a cada etapa em `docs/relatorios/`, com índice | Aprovada (pedido do professor) | R-001 |
| 2026-11-30 | Forma de trabalho adaptada do projeto legado: uma etapa por prompt, relatório, roadmap com status, decisões, pendências; banco executado só pelo professor | Aprovada | R-001 |
| 2026-11-30 | `CLAUDE.md` contém as regras diretamente (sem o arquivo intermediário `HARNESS.md` do legado); `AGENTS.md` aponta para ele | Aprovada | R-001 |
| 2026-11-30 | Convenções de nomes do banco do legado reaproveitadas (plural/singular, `id_<entidade>`, sem chave composta, prefixos `uk_/chk_/fk_/idx_`), em minúsculas por ser PostgreSQL | Aprovada | R-001 |
| 2026-11-30 | `estrutura_legado/` fica só como consulta e fora do Git (contém documentos de outro projeto) | Aprovada | R-001 |
| 2026-11-30 | Modelo de dados com 10 tabelas (sem `conversas` e sem `matriculas`); chave `profiles.id_profile` | Aprovada (P2, P3) | R-000, [concepcao.md](concepcao.md) |
| 2026-11-30 | PROMPT 1 manda nas regras de negócio (3 perfis, sem cadastro público, contas criadas pelo admin); PROMPT 2 manda na stack e nas convenções | Aprovada (P1) | [pendencias.md](pendencias.md) |
| 2026-11-30 | Repositório GitHub **público**, trabalho direto na `main`; senhas das contas de teste ficam **fora** do repositório | Aprovada (P4, P5) | [pendencias.md](pendencias.md) |
| 2026-11-30 | Sem hook de bloqueio de commit (nem pasta `.claude/`, confirmado na P9); a regra do relatório fica só no `HARNESS.md` | Aprovada | [pendencias.md](pendencias.md) |
| 2026-11-30 | Commits com o e-mail noreply do GitHub (o repositório é público; o e-mail real não fica exposto) | Aprovada | R-002 |
| 2026-11-30 | RLS por funções `security definer` (`perfil_atual`, `is_admin`, `professor_do_aluno`, `responsavel_do_aluno`, `professor_da_oferta`, `pode_conversar`); conta desativada não vê nada | Proposta | [specs/permissoes.md](../specs/permissoes.md) |
| 2026-11-30 | Admin com acesso mínimo: não lê aulas, frequências, ocorrências nem mensagens | Proposta (PROMPT 1 §2) | [specs/permissoes.md](../specs/permissoes.md) |
| 2026-11-30 | Perfil gravado em `raw_app_meta_data` (só a `service_role` grava) e cadastro público desligado no Auth | Proposta | [specs/permissoes.md](../specs/permissoes.md) |
| 2026-11-30 | Mensagens imutáveis: GRANT de UPDATE só na coluna `lida_em`; sem DELETE | Proposta | [specs/permissoes.md](../specs/permissoes.md) |
| 2026-11-30 | Números brutos por view `security_invoker`; %, conceito e cota calculados numa função pura do front (`services/frequencia.js`) | Proposta | [specs/arquitetura.md](../specs/arquitetura.md) |
| 2026-11-30 | Código da Edge Function em `database/edge-functions/`, publicado pelo painel do Supabase (sem CLI) | Proposta | [specs/arquitetura.md](../specs/arquitetura.md) |
| 2026-11-30 | `.gitattributes` com `eol=lf` para evitar diffs falsos de fim de linha no Windows | Proposta | R-002 |
| 2026-11-30 | Estrutura igual ao projeto GP2: regras em `HARNESS.md`, `CLAUDE.md` só com `@HARNESS.md` (**substitui** a decisão "CLAUDE.md contém as regras diretamente"); prompts do professor em `specs/` | Aprovada (pedido do professor) | R-003 |
| 2026-11-30 | Frontend igual ao GP2: create-vite 9.4 (template `react`, Oxlint), Vite 8, React 19, React Router 7, TanStack Query 5, supabase-js 2, Tailwind 4 via `@tailwindcss/vite`; nome do pacote `frequencia-escolar` | Aprovada (pedido do professor) | R-003 |
