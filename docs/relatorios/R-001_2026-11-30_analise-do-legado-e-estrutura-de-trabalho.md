# R-001 — Análise do legado e estrutura de trabalho

| Campo | Valor |
|---|---|
| Data | 2026-11-30 |
| Etapa | 0.2 — Análise do legado; relatórios, roadmap e regras do agente; Git ligado ao GitHub |
| Commit | sugerido: `docs(etapa-0.1-0.2): concepção, harness e relatórios` (sem commit feito) |
| Status | Validado pelo professor (2026-11-30) |

## Pedido
Antes de prosseguir: criar **sempre um relatório a cada etapa**; analisar a pasta `estrutura_legado/` (documentos de outro projeto)
para descartar, utilizar ou adaptar; usar o repositório https://github.com/patrickviniciusestevao/gestao_escolar_aula_gp1.git.

## O que foi feito
- Análise da pasta `estrutura_legado/` (projeto **APP FONO**: Node/Express + MySQL + Google Drive, 159 arquivos,
  118 relatórios). Lidos: `HARNESS.md`, `CLAUDE.md`, `AGENTS.md`, `README.md`, `docs/SPEC.md`, `roadmap.md`, `decisoes.md`,
  `pendencias.md`, `backlog.md`, `seguranca.md`, `roteiro-validacao.md`, `relatorios/README.md`, `R-001`, `modulos/m01`.
  Os demais 116 relatórios e 14 módulos foram avaliados pelo título: tratam de funcionalidades da clínica, sem uso aqui.
- Criados:
  - `CLAUDE.md`: regras do agente e convenções (carregado automaticamente pelo Claude Code)
  - `AGENTS.md`: atalho para outras IAs
  - `README.md`: porta de entrada
  - `.gitignore`: `node_modules`, `dist`, `.env`, **`estrutura_legado/`**
  - `docs/concepcao.md`: itens 1–3 da etapa 0.1, que só estavam no chat
  - `docs/roadmap.md`: 3 fases, 23 etapas, com status
  - `docs/decisoes.md` e `docs/pendencias.md`
  - `docs/relatorios/README.md` (modelo + índice), R-000 e este R-001
- Git: `git init -b main` e `remote origin` apontando para o GitHub (repositório remoto está **vazio**). **Sem commit e sem push.**

## Análise do legado: o que foi usado, adaptado ou descartado

| Item do legado | Decisão | Motivo / como ficou aqui |
|---|---|---|
| Relatório por prompt (`docs/relatorios/R-NNN_…`, índice, modelo) | **Usado e adaptado** | É exatamente o pedido. Modelo ganhou as seções **Conceito da disciplina aplicado**, **Como testar** e **Commit sugerido**, exigidas pelo PROMPT 2. |
| `HARNESS.md` (regras inegociáveis, fluxo de etapa) | **Adaptado** para `CLAUDE.md` | Mantido: uma etapa por vez, relatório, banco executado só pelo dono, dados fictícios, commit por etapa. Descartado: Express, MySQL, Google Drive, LGPD de saúde, PWA. |
| `CLAUDE.md` com `@HARNESS.md` | **Descartado** | Um arquivo a menos para a turma entender; o PROMPT 2 já sugere salvar as regras como `CLAUDE.md`. |
| `AGENTS.md` | **Usado** | Atalho curto para Cursor/Codex/Copilot. |
| `docs/roadmap.md` (etapa = prompt, legenda de status, "Corrija na etapa X") | **Adaptado** | Fases = [SEG] e [QUA]; coluna "Quem" mostra o que é ação do professor. |
| `docs/decisoes.md` (tabela cronológica + ADRs) | **Adaptado** | Só a tabela, com coluna "Situação" (proposta/aprovada). ADRs longos ficam de fora para caber em duas aulas. |
| `docs/pendencias.md` (perguntas P-NN, coluna Bloqueia) | **Adaptado** | Perguntas ao professor, com a recomendação do agente. |
| Convenções de banco (plural/singular, `id_<entidade>`, sem chave composta, `uk_/chk_/fk_/idx_`) | **Usado** | Coincide com o PROMPT 1. Ajuste: minúsculas (PostgreSQL), não MAIÚSCULAS (MySQL). |
| Catálogo de erros do banco → mensagem em português | **Adaptado** | Vira `services/erros.js` traduzindo códigos do PostgreSQL (ex.: `23505`). |
| `lib/dominio.js` (valores de ENUM num lugar só) | **Adaptado** | Vira `services/dominio.js`, que guarda as faixas de conceito e os alertas da cota (H12/H13). |
| Padrões de tela: inativar com confirmação, estados Loading/Vazio/Erro, mobile-first 360 px | **Usado** | Já pedidos no PROMPT 2; registrados no `CLAUDE.md`. |
| `roteiro-validacao.md` (testes por perfil, com contas fictícias) | **Adaptar depois** | Base para a etapa 2.7 (testes negativos de RLS). |
| `seguranca.md` (checklist pré-deploy) | **Adaptar depois** | Na etapa 2.8: `service_role`, RLS em todas as tabelas, `.env`, URLs no Auth. |
| `backlog.md` (B-NN) | **Adiado** | Criado quando surgir o primeiro problema técnico. |
| Hook `.claude/hooks/exigir-relatorio.js` (bloqueia commit sem relatório) | **Não veio na pasta** | Citado no HARNESS, mas a pasta `.claude/` não foi copiada. Pode ser recriado se o professor quiser. |
| `docs/SPEC.md` + 15 documentos de módulo | **Descartado** | Grande demais para duas aulas; a concepção cabe em `docs/concepcao.md` e o detalhe vai para `specs/` na etapa 0.3. |
| Migrações `PENDING/`/`APPROVED/` | **Descartado por ora** | Um único `database/schema.sql`, como pede o PROMPT 2. |
| Backend Express/Zod, Google Drive, auditoria LGPD, PWA, impressões, Tailwind 3 (`tailwind.config.js`), layout 80% | **Descartado** | Outra stack e outro domínio; aqui é Supabase sem backend próprio e Tailwind v4. |
| `docs/legado/` (PDFs da clínica, notas de reunião `.docx`) | **Descartado e fora do Git** | Documentos de terceiros que podem conter dados pessoais; o próprio `seguranca.md` do legado alerta sobre o `.docx`. |

## Conceito da disciplina aplicado
- Organização de projeto e versionamento: `.gitignore` antes do primeiro commit, repositório remoto, um commit por etapa.
- Documentação como parte do produto: rastreabilidade (relatório), decisões explícitas e perguntas registradas em vez de inventar regra.

## Decisões tomadas
- As linhas de 2026-11-30 em [decisoes.md](../decisoes.md). Só a stack, os 3 perfis e o relatório por etapa estão aprovados; o resto é proposta.
- Branch `main` criada localmente (a definir em P5).
- Os arquivos `PROMPT_1_*` e `PROMPT_2_*` ficam na raiz por enquanto. Podem ir para `specs/` na etapa 0.3.

## Como testar
1. Abrir [README.md](../../README.md) e seguir os links: tudo deve abrir.
2. No terminal: `git status`. A pasta `estrutura_legado/` **não** pode aparecer na lista.
3. `git remote -v` deve mostrar o repositório `gestao_escolar_aula_gp1`.

## Ação necessária do professor
- [ ] Validar a forma de trabalho (`CLAUDE.md`, modelo de relatório, roadmap).
- [ ] Responder as pendências **P1–P5** ([pendencias.md](../pendencias.md)).
- [ ] Autorizar o primeiro commit + push (etapa 1.1) com a mensagem sugerida.
- [ ] Dizer se quer o hook que **bloqueia commit sem relatório** (recriado a partir do legado).

## Pendências / próximos passos
- Etapa 0.3 (permissões, telas e rotas, estrutura) depois do "OK" da concepção.

## Verificação realizada
- `git status --ignored` confirmou `estrutura_legado/` ignorada e só os 11 arquivos novos/prompts como não rastreados.
- `git ls-remote` confirmou o repositório remoto vazio. Links entre documentos não foram conferidos por script.
