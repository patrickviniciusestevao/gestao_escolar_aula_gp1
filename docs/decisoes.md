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
| 2026-11-30 | Sem hook de bloqueio de commit; a regra do relatório fica só no `CLAUDE.md` | Aprovada | [pendencias.md](pendencias.md) |
