# HARNESS — como trabalhar neste repositório

> **Harness** = regras, convenções e fluxo de trabalho para o agente de IA **e** para as pessoas.
> O Claude Code só carrega sozinho um arquivo chamado `CLAUDE.md`; por isso o [CLAUDE.md](CLAUDE.md) apenas importa este arquivo (`@HARNESS.md`).
> **Edite sempre este arquivo**, nunca os atalhos `CLAUDE.md` e `AGENTS.md`.
> Outras ferramentas (Cursor, Codex, Copilot) chegam aqui pelo [AGENTS.md](AGENTS.md).
> **O quê** construir: [docs/concepcao.md](docs/concepcao.md) + os prompts do professor em [specs/](specs/) (`PROMPT_1_*`: regras de negócio; `PROMPT_2_*`: stack e forma de trabalho).
> **Em que etapa estamos:** [docs/roadmap.md](docs/roadmap.md). **Histórico:** [docs/relatorios/](docs/relatorios/README.md).

## Projeto em uma linha
**Sistema de Controle de Frequência Escolar** — aplicação web didática (disciplina Desenvolvimento Front-end, Sistemas de Informação)
em que professores registram frequência e ocorrências, responsáveis acompanham os filhos e os dois trocam mensagens.
Perfis: `admin`, `professor`, `responsavel`. **Aluno não tem login.**

**Papéis:** o **professor da disciplina** é o dono do projeto: valida cada etapa e decide as regras de negócio.
O agente propõe, explica e pergunta; nunca decide regra de negócio sozinho.

## Regras inegociáveis
1. **Uma etapa por vez.** Cada linha de [docs/roadmap.md](docs/roadmap.md) é um prompt. Ao terminar, **parar** e esperar o "OK" do professor.
2. **Relatório a cada etapa.** Toda etapa (inclusive as só de documentação ou análise) gera um relatório
   `docs/relatorios/R-NNN_AAAA-MM-DD_titulo-curto.md` no modelo de [docs/relatorios/README.md](docs/relatorios/README.md)
   e atualiza o índice desse README. Atualizar também: status em `docs/roadmap.md`, decisão nova em `docs/decisoes.md`,
   pergunta aberta em `docs/pendencias.md`.
3. **Banco é do professor.** O agente escreve `database/schema.sql` (comentado) e explica; **quem executa no SQL Editor do Supabase é o professor**.
   O agente não executa SQL nem altera o projeto Supabase.
4. **Segredos fora do repositório.** No frontend só `VITE_SUPABASE_URL` e `VITE_SUPABASE_PUBLISHABLE_KEY`.
   `service_role` nunca no front, no GitHub ou em variável `VITE_*`; só em Edge Function (secret do Supabase).
5. **Só dados fictícios.** Nenhum dado real de aluno menor de idade, nem em seed, prints ou conversas com IA.
6. **Git:** um commit por etapa, mensagem `tipo(etapa-x.y): resumo` (ex.: `feat(etapa-1.2): cria projeto Vite`).
   Commit e push só com autorização do professor. Conferir `git status` antes do primeiro commit.
7. `estrutura_legado/` é material de **consulta** de outro projeto: não editar e **nunca versionar** (está no `.gitignore`).

## Fluxo de uma etapa
1. Ler a linha da etapa no roadmap e os documentos que ela cita.
2. Dúvida que muda o resultado (regra de negócio, permissão, onde guardar um dado) → **perguntar antes de construir** e registrar em `docs/pendencias.md`.
3. Implementar o mínimo da etapa, com o código mais simples que o aluno consiga explicar.
4. Verificar o mínimo (`npm run build` no frontend; SQL revisado à mão).
5. Escrever o relatório e atualizar os documentos do assunto.
6. Ao responder: **o que foi feito, conceito da disciplina aplicado, como testar e commit sugerido**. Depois esperar o "OK".

## Stack (não trocar sem perguntar)
- React + Vite em **JavaScript** (sem TypeScript); Tailwind **v4** via `@tailwindcss/vite`; `react-router-dom`.
- `@tanstack/react-query` (`useQuery` lê, `useMutation` grava; `retry: 1`; `invalidateQueries` depois de gravar).
- Supabase (Auth + PostgreSQL + RLS) via `@supabase/supabase-js`. Operação privilegiada (criar conta) só em **Edge Function**.
- Git, GitHub e Vercel. **Não usar:** Redux, bibliotecas de componentes prontos, axios, backend próprio.

## Estrutura do repositório
```
APP_ESCOLA_GP1/
├── HARNESS.md  ← estas regras · CLAUDE.md e AGENTS.md = atalhos para as IAs · README.md · .gitignore · .gitattributes
├── docs/       concepcao, roadmap, decisoes, pendencias, relatorios/  (+ design.md, seguranca.md e roteiro de testes depois)
├── specs/      PROMPT_1 e PROMPT_2 (especificação do professor), permissoes.md (RLS), telas-e-rotas.md, arquitetura.md
├── database/   (SEG) schema.sql comentado + seed fictício + edge-functions/criar-usuario/
├── frontend/   React + Vite (etapa 1.2) → src/{components,pages,contexts,services,routes}, App.jsx, main.jsx
│               comandos: `npm run dev` · `npm run build` · `npm run lint` (Oxlint)
└── estrutura_legado/  ← consulta, fora do Git
```

## Convenções do banco (PostgreSQL)
- Tabelas no **plural**, atributos no **singular**, tudo em minúsculas e `snake_case`.
- PK simples `id_<tabela no singular>` (`alunos.id_aluno`). Exceção: `profiles.id_profile` (uuid = `auth.users.id`).
- **Sem chaves compostas:** tabela associativa tem PK própria; a unicidade do par fica num `unique`.
- FK com o mesmo nome da PK referenciada; quando a pessoa tem um papel, o nome diz o papel (`id_professor`, `id_responsavel`, `id_remetente`).
- Nomes de constraint: `uk_<tabela>_<coluna>`, `chk_<tabela>_<regra>`, `fk_<tabela>_<referencia>`, `idx_<tabela>_<coluna>`.
- Desativar (`ativo = false`) em vez de excluir quando houver histórico. Totais e conceitos são **calculados**, não armazenados.
- **RLS em todas as tabelas.** Funções auxiliares (`is_admin()` etc.) com `security definer`.

## Convenções do frontend
- **Componente não chama o Supabase direto:** usa funções de `services/` que devolvem os dados ou lançam o erro (`if (error) throw error`).
- Erro do banco vira mensagem em português num lugar só (`services/erros.js`; ex.: código `23505` → "Já existe um cadastro com esses dados").
- Valores fixos do domínio (perfis, tipos de ocorrência, faixas de conceito, alerta da cota) num lugar só (`services/dominio.js`).
- Toda tela com dados tem **Carregando, Erro (com "Tentar novamente"), Vazio e Sucesso**.
- Formulário controlado; o mesmo formulário cria e edita. Excluir/desativar sempre pede confirmação.
- Somente Tailwind; mobile-first (pensar em 360 px primeiro); acessível (contraste, foco visível, `label` em todo campo; cor nunca é o único indicador).
- Comentários didáticos em português ligando ao conteúdo da disciplina (props, state, Context, Router, useQuery).
- Lembrar sempre: **esconder link e proteger rota não protegem o dado; quem protege é o RLS.**

## Como falar com o professor
- Português do Brasil, linguagem simples, explicando o porquê; exemplos concretos ("a Ana faltou na 2ª aula de terça").
- Quando houver opções, recomendar uma e dizer por quê. Decisão tomada vira linha em `docs/decisoes.md`.
- Terminar com um checklist do que o professor precisa fazer (validar, executar SQL, configurar painel).
