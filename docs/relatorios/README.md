# Relatórios de desenvolvimento

Um relatório por etapa, inclusive as de documentação e análise. Serve para rastrear o que foi pedido, o que foi feito,
o que ficou pendente e o que o professor precisa fazer. Também serve de material de estudo para a turma.

## Convenção de nome
`R-NNN_AAAA-MM-DD_titulo-curto.md`: numeração sequencial, nunca reutilizada.

## Índice

| ID | Data | Etapa | Título | Commit |
|---|---|---|---|---|
| [R-000](R-000_2026-11-30_concepcao-visao-funcionalidades-modelo.md) | 2026-11-30 | 0.1 | Concepção: visão, funcionalidades e modelo de dados | — |
| [R-001](R-001_2026-11-30_analise-do-legado-e-estrutura-de-trabalho.md) | 2026-11-30 | 0.2 | Análise do legado e estrutura de trabalho (relatórios, roadmap, regras) | — |

## Modelo

```markdown
# R-NNN — <Título>

| Campo | Valor |
|---|---|
| Data | AAAA-MM-DD |
| Etapa | <x.y> — <nome> ([SEG] ou [QUA]) |
| Commit | <hash> ou "sugerido: tipo(etapa-x.y): resumo" |
| Status | Concluído — aguardando validação do professor |

## Pedido
<resumo do que o professor pediu>

## O que foi feito
- <mudança> — `caminho/arquivo`

## Conceito da disciplina aplicado
- <ex.: Context para a sessão; rota protegida com <Navigate replace />; useQuery com estados de carregamento>

## Decisões tomadas
- <decisão e motivo> (copiar para docs/decisoes.md se for relevante)

## Como testar
1. <passo a passo que um aluno consegue seguir>

## Ação necessária do professor
- [ ] <ex.: validar a etapa / executar o schema.sql no SQL Editor / configurar variável na Vercel>

## Pendências / próximos passos
- <o que fica para a próxima etapa>

## Verificação realizada
- <npm run build, revisão do SQL… ou "nenhuma"> e o que **não** foi testado
```
