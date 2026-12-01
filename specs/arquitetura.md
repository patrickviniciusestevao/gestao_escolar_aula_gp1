# Arquitetura

> Item 6 do PROMPT 1 (estrutura) + última etapa do fluxo de concepção. **Status: PROPOSTA — aguardando validação do professor.**

## Visão geral

```mermaid
flowchart LR
  U[Navegador<br/>React + Vite] -- supabase-js<br/>chave pública --> API[Supabase API<br/>PostgREST]
  U -- login/logout --> AUTH[Supabase Auth]
  API -- RLS confere<br/>auth.uid() --> DB[(PostgreSQL<br/>10 tabelas)]
  U -- token do admin --> EF[Edge Function<br/>criar-usuario]
  EF -- service_role<br/>secret do Supabase --> AUTH
  AUTH -- trigger cria profile --> DB
  GH[GitHub<br/>main] -- deploy automático --> V[Vercel<br/>site estático]
  V --> U
```

- **Sem backend próprio.** O React fala direto com o Supabase; a segurança fica no banco (RLS).
- **Uma única operação privilegiada:** criar conta. Ela roda na Edge Function, com a `service_role`, depois de conferir que quem pediu é admin.
- **Cálculos:** o banco entrega os números brutos (aulas previstas, % máximo, presenças, faltas) por uma view com `security_invoker`;
  o front calcula %, conceito, limite, restantes, excedentes e alerta numa **função pura** (`services/frequencia.js`), fácil de explicar e testar
  com o exemplo do PROMPT 1 (80 previstas, 48P/12F → 80% Regular, limite 20, restam 8).

## Estrutura de pastas

```
APP_ESCOLA_GP1/
├── HARNESS.md  ← estas regras · CLAUDE.md e AGENTS.md = atalhos para as IAs · README.md · .gitignore · .gitattributes
├── docs/
│   ├── concepcao.md  roadmap.md  decisoes.md  pendencias.md
│   ├── relatorios/                 ← R-NNN, um por etapa
│   └── (depois) configuracao.md · design.md · seguranca.md · roteiro-testes.md
├── specs/
│   └── PROMPT_1_*.md  PROMPT_2_*.md  permissoes.md  telas-e-rotas.md  arquitetura.md
├── database/
│   ├── README.md                   ← como o professor executa
│   ├── schema.sql                  ← (1.4) tabelas, constraints, funções, triggers, RLS, view
│   ├── seed.sql                    ← (1.5) turmas, disciplinas, alunos fictícios, ofertas, vínculos
│   └── edge-functions/criar-usuario/index.ts   ← (1.9) código da Edge Function (escrito em JS puro)
└── frontend/                       ← (1.2) criado pelo Vite
    ├── .env.example  vercel.json  index.html  vite.config.js  package.json
    └── src/
        ├── main.jsx                ← QueryClientProvider + BrowserRouter + AuthProvider
        ├── App.jsx                 ← mapa de rotas
        ├── index.css               ← @import "tailwindcss"
        ├── contexts/AuthContext.jsx
        ├── routes/RotaPrivada.jsx  RotaPerfil.jsx
        ├── services/
        │   ├── supabase.js         ← createClient com as variáveis VITE_
        │   ├── auth.js  profiles.js  alunos.js  turmas.js  disciplinas.js  ofertas.js  vinculos.js
        │   ├── aulas.js  frequencias.js  ocorrencias.js  mensagens.js  indicadores.js
        │   ├── frequencia.js       ← cálculo de %, conceito e cota (função pura)
        │   ├── dominio.js          ← perfis, tipos de ocorrência, faixas de conceito, limiar do alerta
        │   └── erros.js            ← erro do banco → mensagem em português
        ├── components/             ← Layout, Menu, Botao, Campo, Carregando, Erro, Vazio, Confirmar, BadgeConceito, CartaoCota…
        └── pages/
            ├── Login.jsx  AcessoNegado.jsx  NaoEncontrado.jsx
            ├── admin/  professor/  responsavel/  mensagens/
```

Por que o código da Edge Function fica em `database/`: o PROMPT 1 pede só quatro pastas, e a função é "parte do servidor" (Supabase).
A turma pode publicá-la **colando o código no painel do Supabase** (Edge Functions → Deploy a new function), sem instalar a CLI.

## Variáveis e segredos

| Nome | Onde fica | É público? |
|---|---|---|
| `VITE_SUPABASE_URL` | `frontend/.env` (local) e painel da Vercel | Sim: vai para o navegador |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | `frontend/.env` e painel da Vercel | Sim: só funciona dentro das regras do RLS |
| `SUPABASE_SERVICE_ROLE_KEY` | Já disponível **dentro** da Edge Function (secret do Supabase) | **Não.** Nunca no front, no Git ou em `VITE_*` |
| Senhas das contas de teste | Fora do repositório (repositório público) | **Não** |

`frontend/.env.example` (versionado) mostra os nomes com valores vazios; o `.env` real está no `.gitignore`.

## Configurações nos painéis (documentadas passo a passo nas etapas 1.3 e 2.8)
- **Supabase Auth:** desligar *Allow new users to sign up*; desligar *Confirm email*. Depois do deploy, colocar o domínio da Vercel em *Site URL* e *Redirect URLs*.
- **Vercel:** Root Directory = `frontend`, preset Vite, variáveis `VITE_*`. `frontend/vercel.json` com rewrite de tudo para `/index.html`
  (sem ele, apertar F5 em `/professor/historico` dá 404).
- **GitHub:** repositório público, branch `main`; cada push na `main` gera um deploy na Vercel.
