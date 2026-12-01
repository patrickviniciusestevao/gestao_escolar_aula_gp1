# Permissões — matriz e RLS

> Item 4 do PROMPT 1. **Status: PROPOSTA — aguardando validação do professor.** Base: [docs/concepcao.md](../docs/concepcao.md) (modelo aprovado).
> O SQL de verdade será escrito na etapa 1.4 (`database/schema.sql`). Aqui está **o quê** cada perfil pode e **como** o banco garante.

## Princípio
**Esconder um botão ou proteger uma rota no React não protege o dado.** Qualquer pessoa logada pode abrir o console do navegador
e chamar a API do Supabase direto, com a chave pública. Quem decide o que volta é o **RLS** (Row Level Security): cada tabela tem
políticas que o PostgreSQL confere **em toda consulta**, usando `auth.uid()` (o id de quem está logado).

Regras gerais:
- **RLS ligado em todas as 10 tabelas.** Sem política = acesso negado (o padrão do RLS é negar).
- O papel `anon` (sem login) **não acessa nada**.
- **Conta desativada não vê nada:** toda política passa pela função `perfil_atual()`, que devolve `null` quando `ativo = false`.
- **Sem DELETE para usuários**, exceto aula ainda não finalizada. O resto se desativa (`ativo = false`), preservando o histórico.
- **Admin com acesso mínimo:** cadastra e vincula, mas **não** lê aulas, frequências, ocorrências nem mensagens.

## Funções auxiliares (`security definer`)
As políticas ficam curtas e legíveis chamando funções. `security definer` faz a função rodar com o dono do banco, o que evita
**recursão** (política de `profiles` consultando `profiles`) e repetição de subconsultas. Todas com `stable` e `set search_path = public`.

| Função | Devolve | Para que serve |
|---|---|---|
| `perfil_atual()` | `text` ou `null` | Perfil de `auth.uid()` se a conta estiver **ativa**; `null` se desativada ou inexistente |
| `is_admin()` | `boolean` | `perfil_atual() = 'admin'` |
| `professor_da_oferta(id_professor_turma)` | `boolean` | A oferta está ativa e `id_professor = auth.uid()` (professor ativo) |
| `professor_do_aluno(id_aluno)` | `boolean` | Existe oferta ativa do professor logado na **turma do aluno** |
| `responsavel_do_aluno(id_aluno)` | `boolean` | Existe vínculo **ativo** em `responsaveis_alunos` com `id_responsavel = auth.uid()` |
| `pode_conversar(id_destinatario, id_aluno)` | `boolean` | Remetente e destinatário são, um professor do aluno e o outro responsável do aluno (em qualquer ordem) |

## Matriz entidade × ação × perfil

Legenda: **S** select · **I** insert · **U** update · **D** delete · `—` negado.

| Tabela | admin | professor | responsavel | Como o RLS garante |
|---|---|---|---|---|
| **profiles** | S todos; U `nome`/`ativo` de outros; I só via Edge Function | S o próprio + responsáveis dos seus alunos; U só o próprio `nome` | S o próprio + professores das ofertas dos filhos; U só o próprio `nome` | Políticas por `id_profile = auth.uid()` e pelas funções de vínculo. **Trigger** `proteger_profile` recusa mudança de `perfil`, `ativo` e `email` por quem não é admin, e impede o admin de desativar a si mesmo. Inserção só pelo trigger de `auth.users` |
| **turmas** | S I U | S as das suas ofertas | S a turma dos filhos | `is_admin()`; subconsulta em `professores_turmas` / `alunos` |
| **disciplinas** | S I U | S as das suas ofertas | S as das ofertas da turma dos filhos | Idem |
| **alunos** | S I U | S `professor_do_aluno(id_aluno)` | S `responsavel_do_aluno(id_aluno)` | Funções de vínculo |
| **responsaveis_alunos** | S I U | S vínculos dos seus alunos (para saber com quem conversar) | S os próprios | `is_admin()`; `professor_do_aluno`; `id_responsavel = auth.uid()` |
| **professores_turmas** (oferta) | S I U | S as próprias | S as da turma dos filhos (aulas previstas e % para a cota) | `is_admin()`; `id_professor = auth.uid()`; turma dos filhos |
| **aulas** | — | S I U nas próprias ofertas; D só se `em_andamento` | S as **finalizadas** das ofertas da turma dos filhos | `professor_da_oferta(id_professor_turma)` em `using` **e** `with check` |
| **frequencias** | — | S I U nas aulas das suas ofertas, só para alunos **daquela turma** | S as dos filhos, só de aulas finalizadas | `with check`: aula é do professor **e** `alunos.id_turma` = turma da oferta |
| **ocorrencias** | — | S dos seus alunos; I com `id_professor = auth.uid()`; U só as próprias | S as dos filhos | `professor_do_aluno`; `with check (id_professor = auth.uid())`; `responsavel_do_aluno` |
| **mensagens** | — | S onde é remetente ou destinatário; I como remetente; U só `lida_em` como destinatário | Igual ao professor | `auth.uid() in (id_remetente, id_destinatario)`; `with check (id_remetente = auth.uid() and pode_conversar(...))`; **GRANT de coluna** só em `lida_em` |

### Pontos de atenção (por que cada regra existe)
- **Ninguém escolhe o próprio perfil.** O trigger que cria o `profile` lê o perfil de `raw_app_meta_data`, que **só a `service_role`**
  (Edge Function) consegue gravar. Ele **não** lê `raw_user_meta_data`, que o próprio usuário consegue preencher no `signUp`.
  Sem perfil informado, a conta nasce como `responsavel` sem vínculos (não vê nada). O primeiro admin é promovido por SQL.
- **Cadastro público desligado** no painel do Supabase (*Allow new users to sign up* = off). A Edge Function continua criando contas.
- **Mensagem não pode ser adulterada:** `revoke update on mensagens from authenticated; grant update (lida_em) …`. Mesmo o destinatário
  só consegue mudar `lida_em`. Remetente, destinatário e conteúdo ficam congelados. Sem DELETE.
- **"Todos presentes" e chamada completa:** a frequência só conta quando a aula está `finalizada`. Na etapa 1.4 será proposto um trigger
  que só aceita finalizar quando **todos os alunos ativos da turma** têm registro.
- **Cálculos respeitam o RLS:** a view de resumo de frequência será criada com `security_invoker = true`, para obedecer às políticas
  de quem consulta (sem isso a view enxergaria tudo).

## Criação administrativa segura de contas
Edge Function `criar-usuario` (detalhes em [arquitetura.md](arquitetura.md)):
1. Recebe `nome`, `email`, `senha inicial`, `perfil` (`professor` ou `responsavel`) e o token de quem chamou.
2. Confere que quem chamou é **admin ativo** (`profiles`). Se não for, responde 403.
3. Com a `service_role` (secret do Supabase, nunca no front) chama `auth.admin.createUser` com `email_confirm: true`
   e `app_metadata: { perfil }`. O trigger cria o `profile`.

## Testes negativos (roteiro da etapa 2.7)
Rodados no app (console do navegador com a sessão de cada conta) ou no SQL Editor simulando o usuário:
`set local role authenticated; set local request.jwt.claims = '{"sub":"<uuid>"}';`

| # | Quem | Tenta | Esperado |
|---|---|---|---|
| T01 | sem login | `select` em `alunos` | nenhuma linha |
| T02 | responsável A | ver o filho do responsável B (filtrando pelo `id_aluno`) | nenhuma linha |
| T03 | responsável A | ver frequência de aula `em_andamento` do filho | nenhuma linha |
| T04 | professor A | `select` nas frequências de oferta do professor B | nenhuma linha |
| T05 | professor A | `insert` de frequência em aula do professor B | erro de RLS |
| T06 | professor A | `insert` de frequência, na própria aula, de aluno de **outra turma** | erro de RLS |
| T07 | professor | `update profiles set perfil = 'admin'` no próprio registro | erro do trigger |
| T08 | responsável | `insert` de ocorrência | erro de RLS |
| T09 | responsável | enviar mensagem com `id_remetente` de outra pessoa | erro de RLS |
| T10 | responsável | enviar mensagem a professor que **não** dá aula ao filho | erro de RLS |
| T11 | destinatário | `update` do `conteudo` de mensagem recebida | *permission denied* |
| T12 | admin | `select` em `mensagens`, `frequencias`, `ocorrencias` | nenhuma linha |
| T13 | conta desativada (qualquer perfil) | qualquer `select` | nenhuma linha |
| T14 | admin | desativar a própria conta | erro do trigger |
| T15 | professor | chamar a Edge Function `criar-usuario` | 403 |
