# database/

Scripts do banco do Supabase. **Quem executa é o professor**, no SQL Editor do painel do Supabase. O agente de IA só escreve e explica
([HARNESS.md](../HARNESS.md), regra 3).

| Arquivo | Etapa | O que faz | Situação |
|---|---|---|---|
| `schema.sql` | 1.4 | Tabelas, constraints, funções auxiliares, triggers, RLS e view de resumo | ⏳ a escrever |
| `seed.sql` | 1.5 | Dados **fictícios**: turmas, disciplinas, alunos, ofertas e vínculos | ⏳ a escrever |
| `edge-functions/criar-usuario/index.ts` | 1.9 | Edge Function que cria contas de professor e responsável | ⏳ a escrever |

## Como executar (quando os arquivos existirem)
1. Supabase → **SQL Editor** → *New query*.
2. Colar o conteúdo de `schema.sql` inteiro e clicar em **Run**. Rodar **só uma vez** num projeto vazio.
3. Repetir com `seed.sql`.
4. Contar ao agente o resultado (sucesso ou a mensagem de erro completa).

Senhas das contas de teste **não** ficam neste repositório (ele é público).
