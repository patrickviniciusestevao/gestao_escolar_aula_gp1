# R-003 — Frontend instalado (Vite + React) e estrutura no padrão do GP2

| Campo | Valor |
|---|---|
| Data | 2026-11-30 |
| Etapa | 1.2 — Criar `frontend/`, instalar dependências, Tailwind v4 e pastas `src/` [SEG] |
| Commit | sugerido: `chore(etapa-1.2): frontend Vite + React e estrutura no padrão do GP2` |
| Status | Validado pelo professor (2026-11-30) |

## Pedido
"Pelo visto o projeto frontend com Vite não foi instalado; observe o padrão e a estrutura do projeto do print (APP_ESCOLA_GP2) para fazermos o mesmo."

## O que foi feito
**Comparação com o GP2.** A pasta `Desktop/APP_ESCOLA_GP2` existe na máquina e foi lida (sem alterações). Diferenças encontradas:

| Item | GP2 | GP1 antes | GP1 agora |
|---|---|---|---|
| `frontend/` instalado | sim | não (previsto para esta etapa) | **sim, idêntico** |
| Prompts do professor | `specs/` | raiz | **`specs/`** (`git mv`, histórico preservado) |
| Regras do agente | `HARNESS.md` + `CLAUDE.md` = `@HARNESS.md` | regras no `CLAUDE.md` | **igual ao GP2** (`git mv CLAUDE.md HARNESS.md`) |
| `.claude/` (hook que bloqueia commit sem relatório) | sim | não | **não**: o professor respondeu "não" ao hook (ver pendência P9) |
| `.gitignore` com `.vercel` e `dist-ssr` | sim | não | **sim** |
| `database/` | `.gitkeep` | `README.md` | mantido o `README.md` (explica a pasta) |
| `.gitattributes` | não | sim | mantido (evita os avisos de CRLF no Windows) |

**Instalação, os mesmos comandos do GP2:**
1. `npm create vite@latest frontend -- --template react --no-interactive --no-immediate --no-devtools` (create-vite 9.4.0)
2. `cd frontend` e `npm install`
3. `npm install react-router-dom @tanstack/react-query @supabase/supabase-js`
4. `npm install -D tailwindcss @tailwindcss/vite`

Resultado: 0 vulnerabilidades. Versões: Vite 8.4, React 19.3, React Router 7.18, TanStack Query 5.108, supabase-js 2.120, Tailwind 4.3, Oxlint 1.94.

**Limpeza do template e arquivos-base** (copiados do GP2, que já tinham comentários didáticos):
- Removidos: `README.md` e `.gitignore` internos, `src/App.css`, `src/assets/`, `public/icons.svg`. Mantido `public/favicon.svg`.
- Criadas: `src/components/`, `src/contexts/`, `src/pages/`, `src/routes/` (com `.gitkeep`) e `src/services/`.
- `frontend/vite.config.js`: plugins `react()` e `tailwindcss()`.
- `frontend/index.html`: `lang="pt-BR"` e título "Frequência Escolar".
- `frontend/src/index.css`: `@import "tailwindcss"`.
- `frontend/src/main.jsx`: `QueryClient` com `retry: 1`, `QueryClientProvider` e `BrowserRouter`.
- `frontend/src/App.jsx`: página provisória de verificação da instalação.
- `frontend/src/services/supabase.js`: cliente único, só chave pública, erro claro se faltar o `.env`.
- `frontend/.env.example` (nomes das variáveis, sem valores reais) e `frontend/vercel.json` (rewrite para `/index.html`).
- `package.json` com `"name": "frequencia-escolar"`; ficou **idêntico** ao do GP2.

**Documentação:**
- `HARNESS.md`: cabeçalho explica o atalho `@HARNESS.md`; estrutura com `specs/PROMPT_*` e comandos do frontend.
- `AGENTS.md`, `README.md`, `database/README.md`, `docs/roadmap.md`, `specs/arquitetura.md`: links para `HARNESS.md` e `specs/`.
- `README.md`: seção "Como rodar" para Windows.

## Conceito da disciplina aplicado
- **Providers no topo da árvore** (`main.jsx`): `QueryClientProvider` deixa `useQuery`/`useMutation` disponíveis para todos os componentes,
  e `BrowserRouter` habilita as rotas. É a mesma ideia do Context: quem está dentro do Provider recebe o valor.
- **Separação de responsabilidades:** só `services/` conversa com o Supabase; componentes chamam funções de `services/`.
- **Variáveis de ambiente no Vite:** só o que começa com `VITE_` chega ao navegador, por isso nunca se coloca segredo nelas.

## Decisões tomadas
- Estrutura e versões iguais ao GP2. Registrado em [decisoes.md](../decisoes.md); **substitui** a decisão de deixar as regras direto no `CLAUDE.md`.
- `.claude/` **não** foi criada, por causa da resposta anterior do professor. Confirmar na P9.

## Como testar
1. No terminal do VS Code: `cd frontend` e `npm run dev`.
2. Abrir http://localhost:5173. Deve aparecer o cartão "Frequência Escolar" centralizado, com fundo cinza-claro (sinal de que o Tailwind funciona).
3. `npm run build`: termina com "built in …ms" e cria `frontend/dist/`.
4. `git status` na raiz: **não** podem aparecer `node_modules/`, `dist/` nem `.env`.

## Ação necessária do professor
- [ ] Validar a etapa (rodar o teste acima).
- [ ] Responder a **P9** (criar ou não a pasta `.claude/` com o hook, como no GP2).
- [ ] Autorizar os commits pendentes: etapa 0.3 (R-002) e esta etapa 1.2. Podem ir num só push.
- [ ] Seguir para a etapa 1.3: criar o projeto no Supabase (o agente passa o roteiro).

## Pendências / próximos passos
- Etapa 1.3: projeto Supabase e `frontend/.env`.
- Etapa 1.4: `database/schema.sql` (depende de P6 e P8).

## Verificação realizada
- `npm run build` ok: CSS 6,98 kB e JS 281,52 kB. Os nomes dos arquivos gerados (`index-BIzngoB4.css`, `index-CJI5RS00.js`) são **iguais aos do GP2**,
  o que confirma que o código ficou idêntico.
- `npm run lint` (Oxlint) sem avisos.
- **Não** abri no navegador; o teste visual fica com o professor.
