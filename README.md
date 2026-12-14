# Registro Escolar

Aplicação web para registrar as reuniões pedagógicas de uma escola (como conselhos de classe) e gerar as atas.

## Funcionalidades

- Cadastro de estudantes, turmas, matrículas, servidores e componentes curriculares
- Controle de acesso por papéis e cadastro de usuários por convite
- Reuniões com ciclo de vida (aberta → encerrada), acompanhamento de estudantes e relatos gerais
- Geração de atas a partir de templates, com versionamento e aprovação
- Histórico por estudante e por turma
- Importação e exportação de planilhas e PDFs

## Stack

| Camada       | Tecnologia                                                    |
| ------------ | ------------------------------------------------------------- |
| Front-end    | React 19, TanStack Start/Router/Query/Table, Tailwind, shadcn |
| Back-end     | TanStack Start (server functions) em Cloudflare Workers       |
| Dados        | Cloudflare D1 (SQLite) com Drizzle ORM                        |
| Autenticação | Better Auth                                                   |
| Qualidade    | Vitest, Playwright (E2E), Storybook, Biome, cspell, gitleaks  |

## Rodando localmente

```bash
bun install
cp .dev.vars.example .dev.vars   # preencha as variáveis
bun run db:local:migrate
bun run dev
```

## Validação

```bash
bun run typecheck
bun run test
bun run e2e
```

O catálogo de componentes fica no Storybook (`bun run storybook`). Decisões e especificações estão em [`docs/`](docs/) (ADRs e specs).
