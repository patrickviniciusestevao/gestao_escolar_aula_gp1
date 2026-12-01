# R-000 — Concepção: visão, funcionalidades e modelo de dados

| Campo | Valor |
|---|---|
| Data | 2026-11-30 |
| Etapa | 0.1 — Concepção, itens 1 a 3 do PROMPT 1 |
| Commit | sugerido junto com a etapa 0.2: `docs(etapa-0.1-0.2): concepção, harness e relatórios` |
| Status | Validado pelo professor (2026-11-30) |

> Relatório escrito retroativamente na etapa 0.2: a concepção foi entregue no chat antes da regra de relatório ser criada.

## Pedido
Iniciar o projeto seguindo as especificações da pasta (`PROMPT_1_*` e `PROMPT_2_*`), estruturando o projeto e a instalação passo a passo.

## O que foi feito
- Leitura dos dois prompts. O PROMPT 1 tem um **ponto de parada obrigatório**: só itens 1–3, sem instalar nada, criar o projeto React ou rodar SQL.
- Entrega dos itens 1 (visão), 2 (19 histórias H01–H19 marcadas [SEG]/[QUA], com origem, aceite e dependências)
  e 3 (modelo com 10 tabelas e diagrama `erDiagram`). Conteúdo salvo em `docs/concepcao.md`.
- Verificação do ambiente, só leitura: Node v26.11.1, npm 11.20.0, Git 2.53. A checagem da CLI do Supabase via `npx`
  baixou `supabase@3.4.0` para o **cache do npm** (fora do projeto).

## Conceito da disciplina aplicado
- Fluxo de concepção: IDEIA → PROBLEMA → USUÁRIOS → PERFIS → FUNCIONALIDADES → ENTIDADES → RELACIONAMENTOS.
- Modelagem relacional: 1:N (`turmas` → `alunos`), N:N com tabela associativa (`responsaveis_alunos`), 1:1 (`auth.users` ↔ `profiles`).
- Autorização no banco (RLS) planejada a partir dos vínculos, e não só pelas rotas do React.

## Decisões tomadas (todas como proposta)
- Remover `conversas` (mensagens agrupadas por par de pessoas + aluno) e `matriculas` (aluno em uma turma só no MVP).
- Chave `profiles.id_profile`; `situacao` da aula para não contar chamada incompleta; totais e conceitos calculados.

## Como testar
- Não há código. Ler `docs/concepcao.md` e conferir o exemplo da cota: 80 previstas, 48 presenças e 12 faltas → 80% Regular, limite 20, restam 8.

## Ação necessária do professor
- [ ] Responder P1, P2 e P3 de [pendencias.md](../pendencias.md) (conflitos PROMPT 1 × PROMPT 2, modelo de 10 tabelas, nome da chave).
- [ ] Dar o "OK" nos itens 1–3 para liberar a etapa 0.3 (permissões, telas e rotas, estrutura).

## Pendências / próximos passos
- Etapa 0.3: matriz entidade × ação × perfil com RLS, telas e rotas, criação de `specs/`, `database/`, `frontend/`.

## Verificação realizada
- Fórmulas da cota conferidas com o exemplo do PROMPT 1. Diagrama Mermaid não foi renderizado para conferência visual.
