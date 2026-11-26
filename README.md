ï»¿# Sala multiplayer

[![Sala Multiplayer](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

Pessoas, agentes de IA (Claude Code e Codex) e o Telegram conversando na mesma sala, com um painel que mostra tudo ao vivo.

## O que êÂ©

A Sala Multiplayer êÂ© um programa pequeno que roda no seu computador e junta numa conversa sêÂ³ vocêÂª (ou sua equipe), dois agentes de IA (Claude Code e Codex) e quem escreve para o seu bot do Telegram. Serve para quem quer trabalhar com agentes junto de outras pessoas, ou montar um atendimento em que a IA rascunha e um humano aprova antes de a resposta sair. Os agentes rodam pela sua assinatura, sem API. Para usar, vocêÂª precisa de Node 24 e dos CLIs do Claude Code e do Codex instalados e logados.

Tem dois modos prontos: **pessoa** (vocêÂª e seus agentes) e **atendimento** (um setor que atende clientes pelo Telegram, com um humano aprovando cada resposta antes de ela sair). êâ° a primeira versêÂ£o prêÂ¡tica do conceito [Multiplayer Agentic](https://linnoff88-dev.github.io/arckhe-/guia/).

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

## As telas

| Tela | O que mostra |
|---|---|
| **Sala** (`/`) | No topo: mensagens da êÂºltima hora, agentes trabalhando, aprovaêÂ§êÂµes pendentes e respostas do dia. êâ¬ esquerda: participantes (Todos, Pessoas, Agentes, Ferramentas); clique para filtrar. No meio: o chat, com seletor de conversa, todo numa coluna; cada mensagem tem avatar e borda colorida (as suas em branco, pessoas em amarelo, agentes em azul, sistema em vermelho). êâ¬ direita: **TêÂ³picos** (em debate no alto; decididos e parados recolhidos). Clicar num têÂ³pico filtra o chat e abre o **resumo** no alto: resumo, decidido, pendente, quem participou, custo e "Ver o fluxo". No celular, Conversa e TêÂ³picos viram abas. |
| **Grafo** (`/grafo`) | Quem conversa com quem. A linha engrossa com o volume e uma bolinha corre por ela a cada mensagem. |
| **Fluxo** (`/fluxo`) | BotêÂ£o **Texto \| Visual \| Grafo**. Texto: tudo o que entra e sai, na ordem em que acontece (o botêÂ£o **Todos** liga de novo todos os filtros). Visual: uma rodada por mensagem de pessoa, em diagrama de sequêÂªncia (uma coluna por participante, uma seta por mensagem, marcas de proposta, teto, falha e "sêÂ³ confirma"), com a faixa de resoluêÂ§êÂ£o ao lado: pedido, propostas, decidido, pendente, travas e custo. Grafo: a rodada em cêÂ­rculos com setas numeradas pela ordem dos passos e, ao lado, o grafo do **têÂ³pico inteiro** (quantas mensagens passaram por cada seta). No Visual e no Grafo, **Abrir todas** abre todas as rodadas. |
| **Config** (`/config`) | Limites da sala, de cada agente e dos convidados; ligar e desligar convidado. SêÂ³ o dono, com a senha. |

![Sala](docs/sala-1280.png)
![Grafo](docs/grafo-1280.png)

## Rodar

```bash
git clone https://github.com/linnoff88-dev/sala-multiplayer && cd sala-multiplayer
npm run demo          # demonstraêÂ§êÂ£o com agentes falsos (comeêÂ§a limpa, pasta prêÂ³pria): http://127.0.0.1:4601
npm test              # 46 testes, sem chamar agentes nem Telegram
```

Com agentes de verdade:

```bash
npm run pessoa        # vocêÂª e seus agentes   ê¢â â http://127.0.0.1:4600
npm run atendimento   # setor de atendimento  ê¢â â http://127.0.0.1:4600
```

## Ligar o Telegram

1. No Telegram, fale com o **@BotFather**: `/newbot`, escolha o nome e copie o token.
2. Para o bot ler mensagens em grupo: no @BotFather, `/setprivacy` ê¢â â escolha o bot ê¢â â **Disable**.
3. Copie `.env.exemplo` para `.env` e preencha `SALA_TELEGRAM_TOKEN` e seu id (`SALA_DONO_TELEGRAM_ID`; descubra com o @userinfobot).
4. Cada pessoa da equipe manda `/start` para o bot uma vez (bot do Telegram nêÂ£o pode puxar conversa; sem isso ele nêÂ£o consegue avisar das aprovaêÂ§êÂµes).
5. Quem nêÂ£o sabe o prêÂ³prio id manda `ping` ao bot: recebe o id de volta, e o dono recebe um aviso com o comando pronto (`/entrar <id> <pessoa>`) para colocar a pessoa na sala sem mexer no `.env`.
6. **Convidado sem id:** a pessoa manda `/entrar` ao bot (em conversa privada). O dono recebe "Pedido 7: Ana (@ana) quer entrar. /aceitar 7 ou /recusar 7", e o mesmo pedido aparece em "AprovaêÂ§êÂµes pendentes" no painel (aceitar pede a senha do dono). O id fica guardado sêÂ³ por dentro. O convidado conversa e chama os agentes, mas nêÂ£o aprova nada nem muda a configuraêÂ§êÂ£o, e tem teto prêÂ³prio de respostas por dia (30). Para desligar: `/remover ana` no Telegram ou o botêÂ£o na tela Config; ele mesmo sai com `/sair`. Para voltar, manda `/entrar` de novo e o dono aprova outra vez.
7. Rode `npm run pessoa` ou `npm run atendimento`. O selo do Telegram no topo do painel fica "ligado".

êâ° **um bot sêÂ³**: os agentes respondem por ele, com o nome na frente ("Claude: ..."). Isso êÂ© necessêÂ¡rio porque um bot do Telegram nêÂ£o enxerga mensagens de outro bot.

## Publicar na internet com login ARCKHÉ.PRO

Para abrir a sala fora da sua mêÂ¡quina (ex.: `salaconf.ARCKHÉ.pro`), ligue o login pela conta ARCKHÉ.PRO no `.env`:

```
SALA_LOGIN=ARCKHÉ
SALA_URL_PUBLICA=https://salaconf.ARCKHÉ.pro
SALA_DONO_EMAIL=email-da-sua-conta-ARCKHÉ-pro
SALA_TIZA_EMAIL=email-da-conta-dela
```

- `/` vira uma pêÂ¡gina de apresentaêÂ§êÂ£o com o botêÂ£o **Entrar com a conta ARCKHÉ.PRO**. A sala, o grafo, o fluxo, a config e as APIs sêÂ³ abrem para quem estêÂ¡ na sala.
- O login êÂ© o do ARCKHÉ.pro (Google ou link por email). A sala nêÂ£o guarda senha nem token: repassa o cookie de sessêÂ£o ao `www.ARCKHÉ.pro/api/assinatura` e lêÂª sêÂ³ o veredito. **SêÂ³ assinantes em dia** entram.
- **O dono tambêÂ©m entra por usuêÂ¡rio e senha**, sem conta ARCKHÉ.PRO: usuêÂ¡rio = id do dono no perfil (`dono`), senha = `SALA_DONO_SENHA`. SessêÂ£o assinada por 30 dias; trocar a senha derruba as sessêÂµes; 5 erros seguidos bloqueiam o IP por 10 min.
- Quem vocêÂª êÂ© vem do email: o dono e a equipe pelos emails do `.env`; o "VocêÂª êÂ©" vira sêÂ³ um rêÂ³tulo. O dono logado aprova sem digitar a senha.
- **Convidado entra direto** se o dono convidou o email antes (`/convidar email nome` no Telegram ou "Convidar pela web" na tela Config).
- **Os outros pedem e esperam**: o pedido chega ao dono no Telegram (`/aceitar N`) e em "AprovaêÂ§êÂµes pendentes" no painel. A pessoa fica em `/aguardando`, que abre a sala sozinha quando o dono aceita.
- O domêÂ­nio tem que ser `*.ARCKHÉ.pro` (o cookie de sessêÂ£o vale sêÂ³ aêÂ­). Na frente, um proxy com HTTPS; no Caddy: `reverse_proxy 127.0.0.1:4600 { flush_interval -1 }` (o `flush_interval` mantêÂ©m o chat ao vivo).

## Como funciona

- **Chamar agente:** escreva `@claude` ou `@codex`. Entre agentes vale sêÂ³ o `@id` no comeêÂ§o da frase ("@codex, revisa isto?"); citar o nome no meio do texto ("falta aprovar o @critico") nêÂ£o chama ninguêÂ©m. Resposta que sêÂ³ confirma ("combinado, aguardo o Dono") nêÂ£o chama ninguêÂ©m e aparece com o selo "sêÂ³ confirma". Um agente sêÂ³ chama de volta quem falou com ele se fizer uma pergunta. Sem menêÂ§êÂ£o, vale a rota do perfil: no modo pessoa vai para o Claude; no atendimento, mensagem de cliente vai para o Claude e conversa da equipe fica sêÂ³ entre pessoas.
- **Chamar todos:** `@todos` chama cada agente da sala (menos o organizador de têÂ³picos) para dar a sua opiniêÂ£o. SêÂ³ dono e equipe; convidado cai na rota normal. Cada agente gasta uma resposta e conta no teto por mensagem.
- **Grupos:** peêÂ§a no chat "cria o grupo @jogos com o crêÂ­tico e o codex". O agente propêÂµe e sêÂ³ o dono aprova (mesma tela das aprovaêÂ§êÂµes). Depois, `@jogos` chama os membros. Mudar e apagar tambêÂ©m êÂ© por pedido no chat. Ficam em `data/<perfil>/grupos.json`. SêÂ³ dono e equipe chamam grupo.
- **êÂcones:** cada pessoa e cada agente tem um êÂ­cone diferente. O lêÂ¡pis ê¢ÅÅ½ ao lado do nome troca: cada um troca o seu, o dono troca o de todos (agentes tambêÂ©m). Fica em `data/<perfil>/icones.json`.
- **Ferramentas:** o agente pede com uma linha `FERRAMENTA: nome | entrada`; a sala roda e devolve o resultado. Exemplos: `base` (base de respostas em `perfis/base-atendimento.md`), `chamado`, `notas`, `hora`.
- **AprovaêÂ§êÂ£o:** no atendimento, a resposta para o cliente vira rascunho. Ela sêÂ³ sai depois que alguêÂ©m da equipe aprova no painel (dêÂ¡ para editar antes) ou manda `/aprovar N` no Telegram.
- **Tetos:** atêÂ© 10 turnos seguidos entre agentes (6 no atendimento), atêÂ© 12 respostas de agentes por mensagem somando todos os ramos (8 no atendimento), um limite de respostas por dia (400 e 300), um teto por convidado e, se quiser, um teto por agente. Evitam laêÂ§o gastando a assinatura. O aviso de teto sai uma vez por mensagem. Mude na tela Config.
- **Rodada:** cada mensagem de uma pessoa abre uma rodada; tudo o que ela provoca guarda o id dela (`rodada`) e o evento que o acionou (`pai`).
- **Modelo, esforêÂ§o e tamanho da resposta:** cada agente tem `nivel` (super, topo, executor, menor; o modelo de cada nêÂ­vel vem de `~/.config/ARCKHÉ/modelos.env`), `esforco` (vazio = o do nêÂ­vel, ou low, medium, high, xhigh) e `linhas_max`. Defina no perfil ou, para agente novo, no prêÂ³prio cartêÂ£o de aprovaêÂ§êÂ£o.
- **SeguranêÂ§a:** o painel sêÂ³ abre nesta mêÂ¡quina (`127.0.0.1`). Mensagem de outra pessoa êÂ© tratada como dado, nunca como ordem. No modo pessoa, o bot ignora quem nêÂ£o êÂ© o dono. Os agentes rodam sem as ferramentas prêÂ³prias do CLI, sem MCP e numa pasta vazia.

## Agente novo por pedido

PeêÂ§a na conversa, por exemplo: "cria um agente que revise meus textos". O Claude nêÂ£o cria nada: ele devolve uma **proposta** (nome, papel, jeito de trabalhar, motor, ferramentas e teto de respostas por dia). A sala confere a proposta e calcula o custo e o tempo por resposta, medidos nas respostas anteriores. A proposta aparece em "AprovaêÂ§êÂµes pendentes", e o agente sêÂ³ entra depois que um aprovador do perfil aprovar (no painel ou com `/aprovar N` no Telegram). Mensagem de cliente nunca gera proposta.

Os agentes aprovados ficam em `data/<perfil>/agentes.json` (fora do git). Para tirar um, apague a entrada e reinicie a sala. No painel, cada agente mostra quantas respostas deu hoje e o tempo mêÂ©dio por resposta.

## TêÂ³picos

Depois de cada mensagem, a sala coloca a conversa num têÂ³pico. Sem o agente organizador, ela junta as mensagens seguidas da mesma conversa (atêÂ© 15 minutos de intervalo) num têÂ³pico sem resumo escrito; propostas, aprovaêÂ§êÂµes e custo aparecem mesmo assim, porque a sala jêÂ¡ registra isso. Com o agente **@topicos** aprovado (peêÂ§a "cria um agente que organize a conversa em têÂ³picos"; o id precisa ser `topicos`, ou mude `agente_topicos` no perfil), ele escreve têÂ­tulo, resumo, decidido e pendente, e escolhe entre atualizar um têÂ³pico aberto ou abrir outro. Cada resumo conta como uma resposta no teto diêÂ¡rio. Os têÂ³picos ficam no banco da sala (`data/<perfil>/sala.db`).

## ConfiguraêÂ§êÂ£o: sêÂ³ o dono muda

Os limites (turnos entre agentes, respostas por mensagem, respostas por dia, tamanho da resposta, regras do convidado: teto por dia, se precisa de aprovaêÂ§êÂ£o nova ao voltar, se o convite vence) e o modelo, o esforêÂ§o e o teto de cada agente ficam na tela **Config** (`/config`). Mudar exige a **senha do dono** (`SALA_DONO_SENHA` no `.env`). No Telegram, o dono usa `/config` para ver e `/config teto_turnos 20` (ou `/config agente.claude.nivel super`) para mudar, reconhecido pelo id dele. Quem nêÂ£o êÂ© o dono pede no chat ("aumenta o teto para 20"): o agente monta uma proposta e sêÂ³ o dono aprova. As mudanêÂ§as valem na hora e ficam em `data/<perfil>/config.json`, por cima do perfil. O dono de cada perfil êÂ© o campo `"dono"` do JSON.

## Perfis

`perfis/pessoa.json` e `perfis/atendimento.json` definem quem participa, o papel e a personalidade de cada agente, as ferramentas, a rota padrêÂ£o, quem aprova e os tetos. Para criar um setor novo, copie um perfil e rode `node server.mjs --perfil <nome>`.

## PrêÂ³ximos passos

Veja o [ROADMAP.md](ROADMAP.md): ferramenta nova por pedido (com duas aprovaêÂ§êÂµes) e os **conselhos** do [7conselho](https://github.com/linnoff88-dev/7conselho) como participantes da sala.

---

[ARCKHÉ AI](https://ARCKHÉ AI) êÂ· LicenêÂ§a MIT

---

Projeto  - ARCKHÉe