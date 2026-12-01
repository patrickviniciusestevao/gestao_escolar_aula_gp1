# R-002 — Primeiro push; permissões (RLS), telas e rotas, arquitetura

| Campo | Valor |
|---|---|
| Data | 2026-11-30 |
| Etapa | 1.1 (antecipada) e 0.3 — Itens 4, 5 e 6 do PROMPT 1 |
| Commit | 1.1: `c51d716` (já no GitHub) · 0.3 sugerido: `docs(etapa-0.3): permissões, telas, rotas e arquitetura` |
| Status | Validado pelo professor (2026-11-30) |

## Pedido
Respostas às pendências P1–P5 (3 perfis; modelo de 10 tabelas aprovado; `id_profile`; repositório **público** na `main`;
senhas de teste fora do repositório), autorização do primeiro commit + push, sem hook de bloqueio, e "prossiga para a próxima etapa".

## O que foi feito
**Registro das respostas**
- `docs/pendencias.md`: P1–P5 movidas para "Resolvidas". `docs/decisoes.md`: propostas viraram aprovadas.
- `docs/concepcao.md`, R-000 e R-001 marcados como validados.

**Etapa 1.1 (antecipada): primeiro commit e push**
- Git sem autor configurado na máquina. Por escolha do professor, configurado **só neste repositório**:
  `Patrick Vinícius Estevão <60794165+patrickviniciusestevao@users.noreply.github.com>`. O ID foi lido da API pública do GitHub.
- Commit `c51d716` `docs(etapa-0.1-0.2): concepção, harness e relatórios` enviado para `origin/main`.
  Conferido antes: `estrutura_legado/` fora do commit.

**Etapa 0.3: itens 4 a 6 do PROMPT 1**
- `specs/permissoes.md`: princípio do RLS, 6 funções auxiliares, matriz das 10 tabelas × S/I/U/D × 3 perfis com o mecanismo de cada regra,
  criação segura de contas e **15 testes negativos** (entre perfis e dentro do mesmo perfil).
- `specs/telas-e-rotas.md`: `RotaPrivada`/`RotaPerfil`/`Layout`, 2 rotas públicas, 2 comuns, 8 de admin, 8 de professor, 4 de responsável,
  marcadas SEG/QUA, com histórias, estados obrigatórios e menu por perfil.
- `specs/arquitetura.md`: diagrama (React → Supabase/RLS, Edge Function, GitHub → Vercel), árvore de pastas do `frontend/src`,
  tabela de variáveis e segredos, configurações dos painéis.
- `database/README.md`: o que vai na pasta e como o professor executa.
- `.gitattributes`: fim de linha `LF`. O primeiro commit mostrou avisos de CRLF, comuns no Windows.
- `README.md`: situação e links para `specs/` e `database/`.
- **`frontend/` não foi criada:** o `npm create vite` da etapa 1.2 cria a pasta, e criá-la antes, já com arquivos,
  faria o Vite perguntar se pode apagar o conteúdo.

## Conceito da disciplina aplicado
- **Rotas protegidas por perfil** (React Router, `<Navigate replace />`, `Outlet`) × **autorização no banco** (RLS): a primeira é conforto, a segunda é segurança.
- **Context** para a sessão (`AuthContext`) e **TanStack Query** nas telas: a arquitetura já separa *quem está logado* de *dados remotos*.
- **Separação de responsabilidades:** componente → `services/` → Supabase; cálculo de frequência numa função pura.

## Decisões tomadas
- Aprovadas: as respostas P1–P5 e o e-mail noreply nos commits.
- Propostas para validar: as 8 linhas de 2026-11-30 marcadas "Proposta" em [decisoes.md](../decisoes.md). Destaques:
  - admin sem acesso a aulas, frequências, ocorrências e mensagens;
  - perfil em `raw_app_meta_data`;
  - mensagens com UPDATE só em `lida_em`;
  - view `security_invoker` + cálculo no front;
  - Edge Function publicada pelo painel.

## Como testar
1. Abrir https://github.com/patrickviniciusestevao/gestao_escolar_aula_gp1: os arquivos do commit `c51d716` aparecem, e **não** há `estrutura_legado/`.
2. Ler `specs/permissoes.md` e fazer o exercício: "o responsável A consegue ver o filho de B?" Achar na matriz qual regra impede (T02).
3. Conferir que cada história H01–H19 tem pelo menos uma rota em `specs/telas-e-rotas.md` (H19 é teste/deploy).

## Ação necessária do professor
- [ ] Validar `specs/permissoes.md`, `specs/telas-e-rotas.md` e `specs/arquitetura.md`.
- [ ] Responder **P6, P7 e P8** em [pendencias.md](../pendencias.md).
- [ ] Autorizar o commit + push desta etapa: `docs(etapa-0.3): permissões, telas, rotas e arquitetura`.

## Pendências / próximos passos
- Etapa 1.2: criar `frontend/` com Vite, instalar dependências e Tailwind v4 (**primeira instalação de pacotes**).
- Etapa 1.3 (professor, com roteiro): criar o projeto no Supabase. Pode ser feita em paralelo à 1.2.

## Verificação realizada
- Cruzamento manual: todas as 10 tabelas aparecem na matriz; cada rota tem história; nenhuma rota de aluno.
- Nenhum código ou SQL para executar nesta etapa. O SQL das políticas só será escrito e revisado na etapa 1.4.
