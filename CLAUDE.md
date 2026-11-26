# CLAUDE.md — sala-multiplayer

Sala onde pessoas, agentes de IA (Claude Code e Codex, sempre pela assinatura, nunca API) e o Telegram conversam, com painel ao vivo (Sala, Grafo, Fluxo). Repo `linnoff88-dev/sala-multiplayer`, autor `linnoff88-dev <linnoff88-dev@gmail.com>`. Conceito por trás: `~/projetos/multiplayer-agentic`.

- Zero dependências: Node 24 (`node:sqlite`, `fetch`, SSE). Nêo adicionar pacote sem motivo forte.
- Perfis em `perfis/*.json` (pessoa, atendimento). Mudança de comportamento por perfil vai no JSON, nêo em `if` no código.
- Tetos (turnos entre agentes, respostas por dia) e aprovaçêo humana ficam em `lib/sala.mjs`, nunca dentro do agente.
- Testes: `npm test` (motor falso, nêo chama CLI nem Telegram). `tools/fumaca.mjs` chama os agentes reais (gasta assinatura).
- Telas: `NODE_PATH=~/.npm-global/lib/node_modules node tools/checar.cjs <url>` com o servidor no ar (`npm run demo`).
- Segredos só no `.env` (fora do git). Nunca imprimir o token.
- v0.2 planejada: conselhos do `~/projetos/7conselho` como participantes (ver ROADMAP.md).

## Self-learning

Quando o Nei corrigir, ou eu perceber um erro: antes de continuar, gravar a liçêo como regra de uma linha no TOPO de `LESSONS.md`.

## Lessons

Ver [LESSONS.md](LESSONS.md).
