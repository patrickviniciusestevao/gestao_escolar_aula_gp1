# Telas e rotas

> Item 5 do PROMPT 1. **Status: PROPOSTA — aguardando validação do professor.** Permissões: [permissoes.md](permissoes.md).
> Não existe área do aluno: ele não tem login.

## Como as rotas são protegidas
| Componente | O que faz |
|---|---|
| `RotaPrivada` | Sem sessão → `<Navigate to="/login" replace />`. Conta desativada → sai e volta ao login com aviso. |
| `RotaPerfil perfis={['admin']}` | Perfil fora da lista → `<Navigate to="/acesso-negado" replace />`. |
| `Layout` | Cabeçalho + menu do perfil + `<Outlet />` (onde a página da rota aparece). |
| `/` | Redireciona para o painel do perfil (`/admin`, `/professor` ou `/responsavel`). |

Lembrete para a turma: isso é **conforto de navegação**. A segurança está no RLS ([permissoes.md](permissoes.md)).
Trocar `:idAluno` na URL por um aluno de outra família mostra a tela **vazia**, porque o banco não devolve o dado.

## Mapa de rotas

### Públicas
| Rota | Tela | Aula |
|---|---|---|
| `/login` | Entrar com e-mail e senha (sem "criar conta") | SEG |
| `*` | 404: página não encontrada | SEG |

### Exigem login (qualquer perfil)
| Rota | Tela | Aula |
|---|---|---|
| `/` | Redireciona conforme o perfil | SEG |
| `/acesso-negado` | Aviso de acesso negado + link para o próprio painel | SEG |

### Admin (`/admin/*`)
| Rota | Tela | Histórias | Aula |
|---|---|---|---|
| `/admin` | Painel: totais de alunos, professores, responsáveis e ofertas; alunos sem responsável | H18 | QUA (casca na SEG) |
| `/admin/alunos` | Lista com busca; novo/editar (mesmo formulário); desativar/reativar com confirmação | H03 | SEG |
| `/admin/professores` | Lista; nova conta (Edge Function); editar nome; desativar/reativar | H04 | SEG |
| `/admin/responsaveis` | Lista; nova conta; editar nome; desativar/reativar; ver alunos vinculados | H04 | SEG |
| `/admin/vinculos` | Vincular responsável ↔ aluno; desativar vínculo | H06 | SEG |
| `/admin/turmas` | Lista + formulário simples | H05 | SEG (pode começar só listando o seed) |
| `/admin/disciplinas` | Lista + formulário simples | H05 | SEG (idem) |
| `/admin/ofertas` | Turma + disciplina + professor + aulas previstas + % máximo de faltas | H05 | SEG |

### Professor (`/professor/*`)
| Rota | Tela | Histórias | Aula |
|---|---|---|---|
| `/professor` | Painel: minhas ofertas (cartões) e mensagens não lidas | H07, H17 | SEG |
| `/professor/ofertas/:idOferta` | Alunos da oferta com %, conceito, faltas e cota; lista de aulas | H07, H12, H13 | SEG (lista) / QUA (indicadores) |
| `/professor/ofertas/:idOferta/chamada` | Nova chamada: data, ordem, "Todos presentes", marcar cada aluno, salvar só completa | H08 | SEG |
| `/professor/aulas/:idAula` | Ver e corrigir a chamada de uma aula | H10 | QUA |
| `/professor/historico` | Filtros: aluno, turma, disciplina, período | H11 | QUA |
| `/professor/ocorrencias` | Lista das ocorrências dos meus alunos + nova ocorrência | H14 | QUA |
| `/professor/mensagens` | Conversas (aluno + responsável), com não lidas em destaque | H16, H17 | QUA |
| `/professor/mensagens/:idAluno/:idInterlocutor` | Histórico da conversa, enviar, botão "Atualizar" | H16, H17 | QUA |

### Responsável (`/responsavel/*`)
| Rota | Tela | Histórias | Aula |
|---|---|---|---|
| `/responsavel` | Painel: um cartão por filho com conceito e alerta da cota; mensagens não lidas | H09, H12, H13 | SEG (lista) / QUA (indicadores) |
| `/responsavel/alunos/:idAluno` | Abas: **Frequência** (por disciplina: %, conceito, cota, histórico) e **Ocorrências** | H09, H12, H13, H15 | SEG / QUA |
| `/responsavel/mensagens` | Conversas (aluno + professor) | H16, H17 | QUA |
| `/responsavel/mensagens/:idAluno/:idInterlocutor` | Histórico, enviar, "Atualizar" | H16, H17 | QUA |

As telas de mensagens usam **os mesmos componentes** para professor e responsável; muda só o prefixo da rota.

## Estados obrigatórios de cada tela com dados
**Carregando** · **Erro** (mensagem em português + "Tentar novamente") · **Vazio** (texto que diz o que fazer, ex.: "Nenhuma aula registrada ainda") · **Sucesso**.
Depois de gravar: aviso de sucesso e `invalidateQueries` para a lista atualizar.

## Menu por perfil
| Perfil | Itens |
|---|---|
| admin | Painel · Alunos · Professores · Responsáveis · Vínculos · Turmas · Disciplinas · Ofertas |
| professor | Painel · Histórico · Ocorrências · Mensagens (com contador de não lidas) |
| responsavel | Meus filhos · Mensagens (com contador de não lidas) |

No celular o menu vira uma gaveta aberta por botão; no computador fica fixo na lateral.
