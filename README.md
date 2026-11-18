# Sala multiplayer

[![Sala Multiplayer](guia/assets/banner.jpg)](https://inematds.github.io/sala-multiplayer/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

Pessoas, agentes de IA (Claude Code e Codex) e o Telegram conversando na mesma sala, com um painel que mostra tudo ao vivo.

## O que Ã©

A Sala Multiplayer Ã© um programa pequeno que roda no seu computador e junta numa conversa sÃ³ vocÃª (ou sua equipe), dois agentes de IA (Claude Code e Codex) e quem escreve para o seu bot do Telegram. Serve para quem quer trabalhar com agentes junto de outras pessoas, ou montar um atendimento em que a IA rascunha e um humano aprova antes de a resposta sair. Os agentes rodam pela sua assinatura, sem API. Para usar, vocÃª precisa de Node 24 e dos CLIs do Claude Code e do Codex instalados e logados.

Tem dois modos prontos: **pessoa** (vocÃª e seus agentes) e **atendimento** (um setor que atende clientes pelo Telegram, com um humano aprovando cada resposta antes de ela sair). Ã‰ a primeira versÃ£o prÃ¡tica do conceito [Multiplayer Agentic](https://inematds.github.io/multiplayer-agentic/guia/).

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/sala-multiplayer/guia/**

## As telas

| Tela | O que mostra |
|---|---|
| **Sala** (`/`) | No topo: mensagens da Ãºltima hora, agentes trabalhando, aprovaÃ§Ãµes pendentes e respostas do dia. Ã€ esquerda: participantes (Todos, Pessoas, Agentes, Ferramentas); clique para filtrar. No meio: o chat, com seletor de conversa, todo numa coluna; cada mensagem tem avatar e borda colorida (as suas em branco, pessoas em amarelo, agentes em azul, sistema em vermelho). Ã€ direita: **TÃ³picos** (em debate no alto; decididos e parados recolhidos). Clicar num tÃ³pico filtra o chat e abre o **resumo** no alto: resumo, decidido, pendente, quem participou, custo e "Ver o fluxo". No celular, Conversa e TÃ³picos viram abas. |
| **Grafo** (`/grafo`) | Quem conversa com quem. A linha engrossa com o volume e uma bolinha corre por ela a cada mensagem. |
| **Fluxo** (`/fluxo`) | BotÃ£o **Texto \| Visual \| Grafo**. Texto: tudo o que entra e sai, na ordem em que acontece (o botÃ£o **Todos** liga de novo todos os filtros). Visual: uma rodada por mensagem de pessoa, em diagrama de sequÃªncia (uma coluna por participante, uma seta por mensagem, marcas de proposta, teto, falha e "sÃ³ confirma"), com a faixa de resoluÃ§Ã£o ao lado: pedido, propostas, decidido, pendente, travas e custo. Grafo: a rodada em cÃ­rculos com setas numeradas pela ordem dos passos e, ao lado, o grafo do **tÃ³pico inteiro** (quantas mensagens passaram por cada seta). No Visual e no Grafo, **Abrir todas** abre todas as rodadas. |
| **Config** (`/config`) | Limites da sala, de cada agente e dos convidados; ligar e desligar convidado. SÃ³ o dono, com a senha. |

![Sala](docs/sala-1280.png)
![Grafo](docs/grafo-1280.png)

## Rodar

```bash
git clone https://github.com/inematds/sala-multiplayer && cd sala-multiplayer
npm run demo          # demonstraÃ§Ã£o com agentes falsos (comeÃ§a limpa, pasta prÃ³pria): http://127.0.0.1:4601
npm test              # 46 testes, sem chamar agentes nem Telegram
```

Com agentes de verdade:

```bash
npm run pessoa        # vocÃª e seus agentes   â†’ http://127.0.0.1:4600
npm run atendimento   # setor de atendimento  â†’ http://127.0.0.1:4600
```

## Ligar o Telegram

1. No Telegram, fale com o **@BotFather**: `/newbot`, escolha o nome e copie o token.
2. Para o bot ler mensagens em grupo: no @BotFather, `/setprivacy` â†’ escolha o bot â†’ **Disable**.
3. Copie `.env.exemplo` para `.env` e preencha `SALA_TELEGRAM_TOKEN` e seu id (`SALA_DONO_TELEGRAM_ID`; descubra com o @userinfobot).
4. Cada pessoa da equipe manda `/start` para o bot uma vez (bot do Telegram nÃ£o pode puxar conversa; sem isso ele nÃ£o consegue avisar das aprovaÃ§Ãµes).
5. Quem nÃ£o sabe o prÃ³prio id manda `ping` ao bot: recebe o id de volta, e o dono recebe um aviso com o comando pronto (`/entrar <id> <pessoa>`) para colocar a pessoa na sala sem mexer no `.env`.
6. **Convidado sem id:** a pessoa manda `/entrar` ao bot (em conversa privada). O dono recebe "Pedido 7: Ana (@ana) quer entrar. /aceitar 7 ou /recusar 7", e o mesmo pedido aparece em "AprovaÃ§Ãµes pendentes" no painel (aceitar pede a senha do dono). O id fica guardado sÃ³ por dentro. O convidado conversa e chama os agentes, mas nÃ£o aprova nada nem muda a configuraÃ§Ã£o, e tem teto prÃ³prio de respostas por dia (30). Para desligar: `/remover ana` no Telegram ou o botÃ£o na tela Config; ele mesmo sai com `/sair`. Para voltar, manda `/entrar` de novo e o dono aprova outra vez.
7. Rode `npm run pessoa` ou `npm run atendimento`. O selo do Telegram no topo do painel fica "ligado".

Ã‰ **um bot sÃ³**: os agentes respondem por ele, com o nome na frente ("Claude: ..."). Isso Ã© necessÃ¡rio porque um bot do Telegram nÃ£o enxerga mensagens de outro bot.

## Publicar na internet com login INEMA.PRO

Para abrir a sala fora da sua mÃ¡quina (ex.: `salaconf.inema.pro`), ligue o login pela conta INEMA.PRO no `.env`:

```
SALA_LOGIN=inema
SALA_URL_PUBLICA=https://salaconf.inema.pro
SALA_DONO_EMAIL=email-da-sua-conta-inema-pro
SALA_TIZA_EMAIL=email-da-conta-dela
```

- `/` vira uma pÃ¡gina de apresentaÃ§Ã£o com o botÃ£o **Entrar com a conta INEMA.PRO**. A sala, o grafo, o fluxo, a config e as APIs sÃ³ abrem para quem estÃ¡ na sala.
- O login Ã© o do inema.pro (Google ou link por email). A sala nÃ£o guarda senha nem token: repassa o cookie de sessÃ£o ao `www.inema.pro/api/assinatura` e lÃª sÃ³ o veredito. **SÃ³ assinantes em dia** entram.
- **O dono tambÃ©m entra por usuÃ¡rio e senha**, sem conta INEMA.PRO: usuÃ¡rio = id do dono no perfil (`dono`), senha = `SALA_DONO_SENHA`. SessÃ£o assinada por 30 dias; trocar a senha derruba as sessÃµes; 5 erros seguidos bloqueiam o IP por 10 min.
- Quem vocÃª Ã© vem do email: o dono e a equipe pelos emails do `.env`; o "VocÃª Ã©" vira sÃ³ um rÃ³tulo. O dono logado aprova sem digitar a senha.
- **Convidado entra direto** se o dono convidou o email antes (`/convidar email nome` no Telegram ou "Convidar pela web" na tela Config).
- **Os outros pedem e esperam**: o pedido chega ao dono no Telegram (`/aceitar N`) e em "AprovaÃ§Ãµes pendentes" no painel. A pessoa fica em `/aguardando`, que abre a sala sozinha quando o dono aceita.
- O domÃ­nio tem que ser `*.inema.pro` (o cookie de sessÃ£o vale sÃ³ aÃ­). Na frente, um proxy com HTTPS; no Caddy: `reverse_proxy 127.0.0.1:4600 { flush_interval -1 }` (o `flush_interval` mantÃ©m o chat ao vivo).

## Como funciona

- **Chamar agente:** escreva `@claude` ou `@codex`. Entre agentes vale sÃ³ o `@id` no comeÃ§o da frase ("@codex, revisa isto?"); citar o nome no meio do texto ("falta aprovar o @critico") nÃ£o chama ninguÃ©m. Resposta que sÃ³ confirma ("combinado, aguardo o Dono") nÃ£o chama ninguÃ©m e aparece com o selo "sÃ³ confirma". Um agente sÃ³ chama de volta quem falou com ele se fizer uma pergunta. Sem menÃ§Ã£o, vale a rota do perfil: no modo pessoa vai para o Claude; no atendimento, mensagem de cliente vai para o Claude e conversa da equipe fica sÃ³ entre pessoas.
- **Chamar todos:** `@todos` chama cada agente da sala (menos o organizador de tÃ³picos) para dar a sua opiniÃ£o. SÃ³ dono e equipe; convidado cai na rota normal. Cada agente gasta uma resposta e conta no teto por mensagem.
- **Grupos:** peÃ§a no chat "cria o grupo @jogos com o crÃ­tico e o codex". O agente propÃµe e sÃ³ o dono aprova (mesma tela das aprovaÃ§Ãµes). Depois, `@jogos` chama os membros. Mudar e apagar tambÃ©m Ã© por pedido no chat. Ficam em `data/<perfil>/grupos.json`. SÃ³ dono e equipe chamam grupo.
- **Ãcones:** cada pessoa e cada agente tem um Ã­cone diferente. O lÃ¡pis âœŽ ao lado do nome troca: cada um troca o seu, o dono troca o de todos (agentes tambÃ©m). Fica em `data/<perfil>/icones.json`.
- **Ferramentas:** o agente pede com uma linha `FERRAMENTA: nome | entrada`; a sala roda e devolve o resultado. Exemplos: `base` (base de respostas em `perfis/base-atendimento.md`), `chamado`, `notas`, `hora`.
- **AprovaÃ§Ã£o:** no atendimento, a resposta para o cliente vira rascunho. Ela sÃ³ sai depois que alguÃ©m da equipe aprova no painel (dÃ¡ para editar antes) ou manda `/aprovar N` no Telegram.
- **Tetos:** atÃ© 10 turnos seguidos entre agentes (6 no atendimento), atÃ© 12 respostas de agentes por mensagem somando todos os ramos (8 no atendimento), um limite de respostas por dia (400 e 300), um teto por convidado e, se quiser, um teto por agente. Evitam laÃ§o gastando a assinatura. O aviso de teto sai uma vez por mensagem. Mude na tela Config.
- **Rodada:** cada mensagem de uma pessoa abre uma rodada; tudo o que ela provoca guarda o id dela (`rodada`) e o evento que o acionou (`pai`).
- **Modelo, esforÃ§o e tamanho da resposta:** cada agente tem `nivel` (super, topo, executor, menor; o modelo de cada nÃ­vel vem de `~/.config/inema/modelos.env`), `esforco` (vazio = o do nÃ­vel, ou low, medium, high, xhigh) e `linhas_max`. Defina no perfil ou, para agente novo, no prÃ³prio cartÃ£o de aprovaÃ§Ã£o.
- **SeguranÃ§a:** o painel sÃ³ abre nesta mÃ¡quina (`127.0.0.1`). Mensagem de outra pessoa Ã© tratada como dado, nunca como ordem. No modo pessoa, o bot ignora quem nÃ£o Ã© o dono. Os agentes rodam sem as ferramentas prÃ³prias do CLI, sem MCP e numa pasta vazia.

## Agente novo por pedido

PeÃ§a na conversa, por exemplo: "cria um agente que revise meus textos". O Claude nÃ£o cria nada: ele devolve uma **proposta** (nome, papel, jeito de trabalhar, motor, ferramentas e teto de respostas por dia). A sala confere a proposta e calcula o custo e o tempo por resposta, medidos nas respostas anteriores. A proposta aparece em "AprovaÃ§Ãµes pendentes", e o agente sÃ³ entra depois que um aprovador do perfil aprovar (no painel ou com `/aprovar N` no Telegram). Mensagem de cliente nunca gera proposta.

Os agentes aprovados ficam em `data/<perfil>/agentes.json` (fora do git). Para tirar um, apague a entrada e reinicie a sala. No painel, cada agente mostra quantas respostas deu hoje e o tempo mÃ©dio por resposta.

## TÃ³picos

Depois de cada mensagem, a sala coloca a conversa num tÃ³pico. Sem o agente organizador, ela junta as mensagens seguidas da mesma conversa (atÃ© 15 minutos de intervalo) num tÃ³pico sem resumo escrito; propostas, aprovaÃ§Ãµes e custo aparecem mesmo assim, porque a sala jÃ¡ registra isso. Com o agente **@topicos** aprovado (peÃ§a "cria um agente que organize a conversa em tÃ³picos"; o id precisa ser `topicos`, ou mude `agente_topicos` no perfil), ele escreve tÃ­tulo, resumo, decidido e pendente, e escolhe entre atualizar um tÃ³pico aberto ou abrir outro. Cada resumo conta como uma resposta no teto diÃ¡rio. Os tÃ³picos ficam no banco da sala (`data/<perfil>/sala.db`).

## ConfiguraÃ§Ã£o: sÃ³ o dono muda

Os limites (turnos entre agentes, respostas por mensagem, respostas por dia, tamanho da resposta, regras do convidado: teto por dia, se precisa de aprovaÃ§Ã£o nova ao voltar, se o convite vence) e o modelo, o esforÃ§o e o teto de cada agente ficam na tela **Config** (`/config`). Mudar exige a **senha do dono** (`SALA_DONO_SENHA` no `.env`). No Telegram, o dono usa `/config` para ver e `/config teto_turnos 20` (ou `/config agente.claude.nivel super`) para mudar, reconhecido pelo id dele. Quem nÃ£o Ã© o dono pede no chat ("aumenta o teto para 20"): o agente monta uma proposta e sÃ³ o dono aprova. As mudanÃ§as valem na hora e ficam em `data/<perfil>/config.json`, por cima do perfil. O dono de cada perfil Ã© o campo `"dono"` do JSON.

## Perfis

`perfis/pessoa.json` e `perfis/atendimento.json` definem quem participa, o papel e a personalidade de cada agente, as ferramentas, a rota padrÃ£o, quem aprova e os tetos. Para criar um setor novo, copie um perfil e rode `node server.mjs --perfil <nome>`.

## PrÃ³ximos passos

Veja o [ROADMAP.md](ROADMAP.md): ferramenta nova por pedido (com duas aprovaÃ§Ãµes) e os **conselhos** do [7conselho](https://github.com/inematds/7conselho) como participantes da sala.

---

[INEMA.CLUB](https://inema.club) Â· LicenÃ§a MIT

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe