# Concepção — Sistema de Controle de Frequência Escolar

> **Status: APROVADA pelo professor em 2026-11-30** (itens 1 a 3 do PROMPT 1; P1–P3 de [pendencias.md](pendencias.md)).
> Conflitos e perguntas abertas: [pendencias.md](pendencias.md). Relatório: [R-000](relatorios/R-000_2026-11-30_concepcao-visao-funcionalidades-modelo.md).

Legenda de origem: **P** = ideia inicial do professor · **M** = moderação (perfil admin) · **C1–C4** = contribuições aprovadas dos alunos
(C1 mensagens, C2 conceito, C3 cota de faltas, C4 ocorrências).

## 1. Visão

**Problema em uma frase:** a escola não tem um lugar único e confiável em que o professor registre a frequência e a família acompanhe
presenças, faltas, ocorrências e converse com o professor.

- **Público:** professores, responsáveis por alunos menores de idade e a administração escolar.
- **Perfis de acesso (3):** `admin` (cadastra e organiza vínculos), `professor` (aulas, frequência, ocorrências, mensagens),
  `responsavel` (acompanha os filhos, mensagens). **Aluno é apenas dado**: sem login, senha ou tela.
- **Objetivo:** aplicação web didática, responsiva, com login real, dados no PostgreSQL e permissões garantidas pelo **RLS**.
- **Fora do escopo:** acesso de alunos; cadastro público; chat em tempo real, push, WhatsApp, e-mail próprio, anexos, chamadas;
  notas, boletins, pagamentos, app nativo, relatórios avançados; dados reais ou uso em produção.

## 2. Funcionalidades (histórias de usuário)

### [SEG] Fundação, autenticação, cadastros e frequência básica

| # | História | Origem | Critérios de aceite essenciais | Depende de |
|---|---|---|---|---|
| H01 | Como **usuário**, quero entrar com e-mail e senha e cair no meu painel, para usar só o que é do meu perfil. | M | Uma tela de login; redireciona pelo `perfil`; conta desativada é barrada com mensagem; logout. | — |
| H02 | Como **usuário**, quero ser bloqueado ao abrir rota de outro perfil, para que ninguém acesse o que não deve. | M | Rota mostra "Acesso negado"; mesmo forçando pela API, o RLS não devolve os dados. | H01 |
| H03 | Como **admin**, quero cadastrar, editar e desativar **alunos**, para manter a base escolar. | M | Nome, matrícula **única**, situação; desativar em vez de excluir. | H01 |
| H04 | Como **admin**, quero criar contas de **professores** e **responsáveis**, para que acessem o sistema. | M | Criação por Edge Function que confere se quem chama é admin; `service_role` nunca no front; e-mail único; editar e desativar. | H01 |
| H05 | Como **admin**, quero manter **turmas**, **disciplinas** e **ofertas** (turma + disciplina + professor + aulas previstas + % de faltas). | M | Sem duplicidade; % padrão 25; aulas previstas > 0. *Pode começar com dados fictícios e telas simples.* | H03, H04 |
| H06 | Como **admin**, quero **vincular responsáveis a alunos** (N:N), para que as famílias vejam só os próprios filhos. | M | Sem vínculo duplicado; vários responsáveis por aluno e vice-versa; vínculo desativável. | H03, H04 |
| H07 | Como **professor**, quero ver **apenas minhas** turmas, disciplinas e alunos. | P | Professor A não vê ofertas do professor B (teste negativo). | H05 |
| H08 | Como **professor**, quero registrar uma aula (data + ordem) e marcar cada aluno presente/ausente. | P | "Todos presentes" explícito; não marcado ≠ falta; só salva completo; sem duplicar (aluno, aula) nem (oferta, data, ordem). | H07 |
| H09 | Como **responsável**, quero ver o histórico de presenças e faltas dos meus filhos. | P | Só alunos com vínculo ativo; responsável A não vê filhos de B (teste negativo). | H06, H08 |

### [QUA] Indicadores, ocorrências, mensagens, testes e publicação

| # | História | Origem | Critérios de aceite essenciais | Depende de |
|---|---|---|---|---|
| H10 | Como **professor**, quero corrigir a frequência das minhas aulas. | P | Só o professor da oferta; indicadores recalculam ao recarregar. | H08 |
| H11 | Como **professor**, quero consultar histórico por aluno, turma, disciplina e período. | P | Filtros; estado vazio. | H08 |
| H12 | Como **professor/responsável**, quero ver o **% de frequência com conceito** (Excelente…Crítica / Sem registros). | C2 | % **não arredondado** no cálculo; faixas num lugar só; cor é complemento, o texto sempre aparece. | H08 |
| H13 | Como **professor/responsável**, quero ver **aulas previstas, presenças, faltas, limite, restantes e excedentes** e um alerta. | C3 | Fórmulas do PROMPT 1; alertas normal / próximo (≥75% da cota) / atingido / ultrapassado; sem divisão por zero; nunca "reprovado". Ex.: 80 previstas, 48P/12F → 80% Regular, limite 20, restam 8. | H05, H08 |
| H14 | Como **professor**, quero registrar **ocorrências** (advertência, observação, comunicado, elogio). | C4 | Aluno, autor, data, tipo, título, descrição, oferta opcional; só alunos das ofertas do professor. | H07 |
| H15 | Como **responsável**, quero consultar as ocorrências dos meus filhos em ordem cronológica. | C4 | Somente leitura. | H06, H14 |
| H16 | Como **professor/responsável**, quero **trocar mensagens** sobre um aluno em comum. | C1 | Só com aluno vinculado a ambos; histórico, remetente, data/hora, interlocutor; atualiza ao recarregar ou com botão "Atualizar" (sem Realtime/polling). | H06, H07 |
| H17 | Como **destinatário**, quero ver as **não lidas** e marcá-las como lidas. | C1 | Só o destinatário marca leitura; ninguém altera remetente, destinatário ou conteúdo; admin não lê. | H16 |
| H18 | Como **admin**, quero ver indicadores de cadastros e vínculos. | M | Totais; alunos sem responsável. | H03–H06 |
| H19 | Como **turma**, queremos testes de RLS, responsividade e deploy na Vercel. | — | Testes negativos entre perfis e dentro do mesmo perfil; celular; F5 em rota interna funciona. | Todas |

**Risco de prazo:** H04 (Edge Function) e H16/H17 (mensagens + RLS) são as mais pesadas. Planos B sem cortar contribuições:
H04 pode começar com contas criadas no painel do Supabase e o admin só editando perfil/situação (Edge Function vira incremento);
H05 com dados fictícios e telas só de listagem.

**Decisões técnicas sugeridas (não aprovadas):** Edge Function para criar contas; faixas de conceito em um único arquivo JS;
`situacao` da aula para não contar chamada incompleta; tabela única de mensagens.

## 3. Modelo de dados (proposta)

**10 tabelas** (referência tinha 12):
- **Sem `conversas`:** a conversa é o conjunto de mensagens entre o mesmo par de pessoas sobre o mesmo aluno; `mensagens` guarda
  `id_remetente`, `id_destinatario` e `id_aluno`, suficiente para agrupar e para o RLS.
- **Sem `matriculas`:** no MVP cada aluno está em **uma** turma → `alunos.id_turma` (relacionamento **1:N**).
  *Custo:* se o aluno trocar de turma, o professor antigo deixa de enxergá-lo. Aceitável para duas aulas.

**Chave `id_profile`:** segue o padrão `id_nome_entidade`; é **PK e FK** para `auth.users(id)` (1:1), então `auth.uid()` (usado no RLS)
compara direto com ela. FKs para pessoas usam o nome do papel (`id_professor`, `id_responsavel`, `id_remetente`…) e apontam para `profiles.id_profile`.

| Tabela | Atributos (tipo PostgreSQL) | Restrições |
|---|---|---|
| **profiles** | `id_profile uuid` PK, `nome text`, `email text`, `perfil text`, `ativo boolean default true`, `criado_em timestamptz default now()` | FK → `auth.users(id) on delete cascade`; `perfil in ('admin','professor','responsavel')`; `email` único; sem senha |
| **turmas** | `id_turma bigint identity` PK, `nome text`, `ano_letivo smallint`, `ativo boolean` | único (`nome`, `ano_letivo`) |
| **disciplinas** | `id_disciplina bigint identity` PK, `nome text`, `ativo boolean` | `nome` único |
| **alunos** | `id_aluno bigint identity` PK, `nome text`, `matricula text`, `id_turma bigint`, `ativo boolean` | `matricula` única; FK → `turmas` (**1:N**) |
| **responsaveis_alunos** | `id_responsavel_aluno bigint identity` PK, `id_responsavel uuid`, `id_aluno bigint`, `parentesco text null`, `ativo boolean` | FKs; único (`id_responsavel`, `id_aluno`) → **N:N** |
| **professores_turmas** (oferta) | `id_professor_turma bigint identity` PK, `id_turma`, `id_disciplina`, `id_professor uuid`, `aulas_previstas smallint`, `percentual_max_faltas numeric(5,2) default 25`, `ativo boolean` | único (`id_turma`, `id_disciplina`); `aulas_previstas > 0`; `percentual_max_faltas between 0 and 100` |
| **aulas** | `id_aula bigint identity` PK, `id_professor_turma bigint`, `data_aula date`, `ordem smallint default 1`, `situacao text default 'em_andamento'`, `criado_em timestamptz` | único (`id_professor_turma`, `data_aula`, `ordem`); `ordem >= 1`; `situacao in ('em_andamento','finalizada')`; só `finalizada` entra nos cálculos |
| **frequencias** | `id_frequencia bigint identity` PK, `id_aula`, `id_aluno`, `presente boolean not null`, `atualizado_em timestamptz` | único (`id_aula`, `id_aluno`); FK `id_aula on delete cascade` |
| **ocorrencias** | `id_ocorrencia bigint identity` PK, `id_aluno`, `id_professor uuid`, `id_professor_turma bigint null`, `data_ocorrencia date`, `tipo text`, `titulo text`, `descricao text`, `criado_em timestamptz` | `tipo in ('advertencia','observacao','comunicado','elogio')`; título/descrição não vazios |
| **mensagens** | `id_mensagem bigint identity` PK, `id_aluno`, `id_remetente uuid`, `id_destinatario uuid`, `conteudo text`, `enviada_em timestamptz default now()`, `lida_em timestamptz null` | `id_remetente <> id_destinatario`; `conteudo` com 1 a 2000 caracteres; `lida_em` nulo = não lida |

**Calculado, não armazenado:** presenças, faltas, %, conceito, limite, restantes e excedentes (de `frequencias` + `aulas` + `professores_turmas`),
possivelmente por uma *view* com `security_invoker` para respeitar o RLS.

**Regras que um `CHECK` não cobre (etapa de permissões):** `id_professor` precisa ter perfil `professor` e `id_responsavel` perfil `responsavel`;
UPDATE de mensagens limitado a `lida_em`, só pelo destinatário.

```mermaid
erDiagram
    AUTH_USERS ||--|| PROFILES : "1:1 (id_profile)"
    TURMAS ||--o{ ALUNOS : "1:N"
    PROFILES ||--o{ RESPONSAVEIS_ALUNOS : "responsavel"
    ALUNOS ||--o{ RESPONSAVEIS_ALUNOS : "N:N"
    TURMAS ||--o{ PROFESSORES_TURMAS : oferta
    DISCIPLINAS ||--o{ PROFESSORES_TURMAS : oferta
    PROFILES ||--o{ PROFESSORES_TURMAS : "professor"
    PROFESSORES_TURMAS ||--o{ AULAS : possui
    AULAS ||--o{ FREQUENCIAS : registra
    ALUNOS ||--o{ FREQUENCIAS : recebe
    ALUNOS ||--o{ OCORRENCIAS : recebe
    PROFILES ||--o{ OCORRENCIAS : "autor"
    PROFESSORES_TURMAS |o--o{ OCORRENCIAS : "contexto opcional"
    ALUNOS ||--o{ MENSAGENS : "contexto"
    PROFILES ||--o{ MENSAGENS : "remetente/destinatario"

    PROFILES { uuid id_profile PK text nome text email text perfil boolean ativo }
    ALUNOS { bigint id_aluno PK text nome text matricula bigint id_turma FK boolean ativo }
    RESPONSAVEIS_ALUNOS { bigint id_responsavel_aluno PK uuid id_responsavel FK bigint id_aluno FK boolean ativo }
    TURMAS { bigint id_turma PK text nome smallint ano_letivo boolean ativo }
    DISCIPLINAS { bigint id_disciplina PK text nome boolean ativo }
    PROFESSORES_TURMAS { bigint id_professor_turma PK bigint id_turma FK bigint id_disciplina FK uuid id_professor FK smallint aulas_previstas numeric percentual_max_faltas }
    AULAS { bigint id_aula PK bigint id_professor_turma FK date data_aula smallint ordem text situacao }
    FREQUENCIAS { bigint id_frequencia PK bigint id_aula FK bigint id_aluno FK boolean presente }
    OCORRENCIAS { bigint id_ocorrencia PK bigint id_aluno FK uuid id_professor FK date data_ocorrencia text tipo text titulo }
    MENSAGENS { bigint id_mensagem PK bigint id_aluno FK uuid id_remetente FK uuid id_destinatario FK text conteudo timestamptz lida_em }
```

**Como os vínculos viabilizam o RLS (detalhe na etapa 0.3):**
- Professor vê um aluno se existe oferta ativa sua na turma do aluno (`professores_turmas.id_professor = auth.uid()`).
- Responsável vê um aluno se existe vínculo ativo seu (`responsaveis_alunos.id_responsavel = auth.uid()`).
- Mensagens: só remetente e destinatário leem; inserir exige `id_remetente = auth.uid()` e aluno vinculado aos dois.
- Admin identificado por `is_admin()` com `security definer`.
