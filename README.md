# Sistema de Controle de Frequência Escolar

Aplicação web **didática** da disciplina Desenvolvimento Front-end (Sistemas de Informação): professores registram frequência
e ocorrências, responsáveis acompanham os filhos e os dois trocam mensagens. Perfis: `admin`, `professor` e `responsavel`
(o aluno não tem login). **Usa apenas dados fictícios.**

> **Situação:** concepção aprovada; permissões, telas/rotas e arquitetura propostas (aguardando validação);
> frontend instalado (Vite + React, Tailwind v4, Router, TanStack Query, Supabase), ainda sem telas.
> Próxima etapa: [docs/roadmap.md](docs/roadmap.md).

## Por onde começar

| Se você vai… | Leia |
|---|---|
| Entender o projeto | [docs/concepcao.md](docs/concepcao.md): visão, histórias, modelo de dados |
| Saber quem pode fazer o quê (RLS) | [specs/permissoes.md](specs/permissoes.md) |
| Ver telas, rotas e arquitetura | [specs/telas-e-rotas.md](specs/telas-e-rotas.md) · [specs/arquitetura.md](specs/arquitetura.md) |
| Executar o banco | [database/README.md](database/README.md) |
| Saber **como trabalhar** aqui (pessoas e IA) | [HARNESS.md](HARNESS.md) |
| Ver ou pedir a próxima etapa | [docs/roadmap.md](docs/roadmap.md): uma etapa = um prompt |
| Ver o que já foi feito | [docs/relatorios/](docs/relatorios/README.md): um relatório por etapa |
| Ver decisões e perguntas abertas | [docs/decisoes.md](docs/decisoes.md) · [docs/pendencias.md](docs/pendencias.md) |
| Ler a especificação original | [specs/PROMPT_1](specs/PROMPT_1_Concepcao_Frequencia_Escolar.md) · [specs/PROMPT_2](specs/PROMPT_2_Especificacao_Tecnica_React_Supabase.md) |

## Stack
React + Vite (JavaScript) · Tailwind CSS v4 · React Router · TanStack Query · Supabase (Auth, PostgreSQL, RLS) · GitHub · Vercel.

## Como rodar (Windows, terminal do VS Code)
Pré-requisitos: Node.js 20.19+ (testado com 26), npm e Git.

```bash
cd frontend
npm install                 # instala as dependências (só na primeira vez)
copy .env.example .env      # depois preencha com os dados do Supabase (etapa 1.3)
npm run dev                 # abre em http://localhost:5173
```

Outros comandos: `npm run build` (gera `dist/`), `npm run lint` (Oxlint), `npm run preview` (testa o build).
O `.env` nunca vai para o GitHub. A partir da etapa 1.6 (login), sem ele o app para com a mensagem
"Configure VITE_SUPABASE_URL…" no console. Até lá, a página de verificação abre normalmente.
