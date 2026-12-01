# Pendências — perguntas para o professor

> Perguntas que só o professor pode responder. Ao receber a resposta: marcar `[x]`, anotar data e resposta,
> registrar a decisão em [decisoes.md](decisoes.md) e ajustar o documento afetado.
> A coluna **Bloqueia** diz a partir de qual etapa do [roadmap](roadmap.md) a resposta é necessária.

## Abertas

| # | Pergunta | Recomendação do agente | Bloqueia |
|---|---|---|---|
| P6 | O professor vê as ocorrências que **outros professores** registraram para o mesmo aluno? | Sim, para ter a visão pedagógica completa do aluno; editar só as próprias. | 1.4 |
| P7 | Senha inicial: o admin define a senha ao criar a conta e a entrega à pessoa fora do sistema. Ter tela "Trocar minha senha"? | Admin define a senha inicial; "Trocar minha senha" entra como incremento opcional na QUA. | 1.9 |
| P8 | O perfil de uma conta pode mudar depois de criada? O admin pode criar outros admins pela tela? | Não e não: perfil fixo (se errou, desativa e cria outra); novo admin só por SQL, como o primeiro. | 1.4 |

## Resolvidas (histórico)

| # | Pergunta | Data | Resposta |
|---|---|---|---|
| [x] P1 | Conflito PROMPT 1 × PROMPT 2 (perfis e cadastro público) | 2026-11-30 | Três perfis: `admin`, `professor`, `responsavel`. Vale o PROMPT 1 para as regras de negócio: sem cadastro público, contas criadas pelo admin. |
| [x] P2 | Modelo com 10 tabelas (sem `conversas` e sem `matriculas`) | 2026-11-30 | Aprovado. |
| [x] P3 | Nome da chave de `profiles` | 2026-11-30 | `id_profile`. |
| [x] P4 | Senhas das contas de teste no repositório | 2026-11-30 | Seguir a recomendação: senhas de teste **fora** do repositório (o repositório é público). |
| [x] P5 | Visibilidade do repositório e branch | 2026-11-30 | Repositório **público**; trabalho direto na `main`. |
| [x] — | Primeiro commit + push `docs(etapa-0.1-0.2): concepção, harness e relatórios` | 2026-11-30 | Autorizado. |
| [x] — | Recriar o hook que bloqueia commit sem relatório | 2026-11-30 | Não. A regra fica só no `HARNESS.md`. |
| [x] P9 | Copiar a pasta `.claude/` (hook) do GP2? | 2026-11-30 | Não: manter sem. |
| [x] — | Commits e push das etapas 0.3 e 1.2 | 2026-11-30 | Autorizados. |
