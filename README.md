# Baralho da Resenha

Jogo de cartas multiplayer online e privado, feito com os memes, fotos, apelidos e histórias de um grupo de amigos.

A ideia é ser fácil de pegar: **comprar cartas, usar até duas ações por turno, atacar e defender, sobreviver e vencer**. Quem é derrotado vira **fantasma**, continua atrapalhando a partida e pode ressuscitar uma única vez.

> **Status:** Fases 0 a 11 prontas e o jogo está no ar em https://baralho-resenha.vercel.app. Depois do lançamento vieram as partidas dinâmicas (cronômetros e respostas automáticas), seis cartas novas (catálogo com 200 cartas e 41 modelos), o motor de cartas em handlers e a mesa de feltro com a mão em leque. A especificação completa está em [BARALHO_DA_RESENHA_PLANO_TECNICO.md](BARALHO_DA_RESENHA_PLANO_TECNICO.md).

## O que o jogo tem

- Login com **usuário e senha** e autocadastro em `/cadastro`
- Lobby para criar uma sala ou entrar por código ou link
- Salas de **3 a 8 jogadores** com a mesa sincronizada em tempo real
- Baralho principal com **180 cartas** (36 modelos) e Baralho do Além com **20 cartas** (5 modelos), todas com arte própria
- Turnos, mãos privadas, dano, reações, cura, efeitos temporários, ressaca progressiva, fantasmas, ressurreição e vitória, tudo calculado automaticamente
- Cronômetros por turno, reação e escolha, com fim de turno e respostas automáticas quando não há o que decidir
- Visual "Resenha Neon", mesa de feltro, animações, sons (com modo silencioso), tutorial de 3 passos, regras rápidas, histórico com zoeira e revanche
- Interface web responsiva, que funciona no desktop e no celular

**Fora do MVP:** pagamentos, ranking global, chat elaborado, adversário controlado por IA, torneios, modo offline, app nativo e espectadores.

## Regras em resumo (Resenha Simples v7.1)

| Item                | Regra                                                                         |
| ------------------- | ----------------------------------------------------------------------------- |
| Jogadores           | 3 a 8, em ordem fixa no sentido horário                                       |
| Vida inicial/máxima | 3 jogadores: 16 · 4–5 jogadores: 18 · 6–8 jogadores: 16                       |
| Mão inicial         | 5 cartas                                                                      |
| Início do turno     | compra 2 cartas                                                               |
| Ações por turno     | até 2 (reações não gastam ação)                                               |
| Limite de mão       | 7 cartas ao encerrar o próprio turno                                          |
| Duração máxima      | 10 rodadas completas                                                          |
| Prazos              | 60 s por turno (renova a cada jogada) · 20 s para reagir · 30 s para escolher |

As regras completas, com os casos limite e o catálogo de cartas, estão nas seções 5 e 6 do plano técnico.

## Stack

| Camada            | Tecnologia                                                                   |
| ----------------- | ---------------------------------------------------------------------------- |
| Frontend          | React, TypeScript e Vite                                                     |
| UI                | Tailwind CSS v4, shadcn/ui, Radix UI e lucide-react                          |
| Navegação e dados | React Router e TanStack Query                                                |
| Formulários       | React Hook Form e Zod                                                        |
| Backend           | Supabase: Auth, PostgreSQL com RPC em PL/pgSQL, Realtime Broadcast e Storage |
| Testes            | Vitest, Testing Library, pgTAP e Playwright                                  |
| Deploy            | Vercel (cada push na `main` publica) e Supabase Free em São Paulo            |

**Decisão de arquitetura:** o projeto **não tem backend Node, Nest ou Express separado**. Toda a lógica de jogo que precisa ser confiável roda no banco, em funções RPC transacionais. O navegador só envia comandos e mostra o estado que o servidor autorizou, então ninguém consegue espiar a mão dos outros nem alterar vida ou turno pelo DevTools.

## Como rodar localmente

Pré-requisitos: Node.js 22 ou mais novo, pnpm 9, Git e Docker Desktop aberto (o Supabase local roda em containers).

```bash
pnpm install
pnpm db:start                # sobe o Supabase local e aplica as migrações e o seed
cp .env.example .env.local   # cole a "Publishable key" impressa pelo db:start
pnpm dev                     # http://localhost:5173
```

O seed cria as contas de teste **teste1** a **teste9** para uso manual (a teste9 serve para testar sala cheia). Da **teste10** à **teste40** elas são reservadas aos testes E2E, que rodam em paralelo. A senha de todas é `resenha123`. Para testar uma sala, abra janelas anônimas diferentes, uma para cada conta.

O painel do banco local fica em http://127.0.0.1:54323.

### Scripts

| Comando                | O que faz                                                                            |
| ---------------------- | ------------------------------------------------------------------------------------ |
| `pnpm dev`             | Servidor de desenvolvimento                                                          |
| `pnpm build`           | Typecheck e build de produção em `dist/`                                             |
| `pnpm check`           | Typecheck, lint, formatação e testes unitários                                       |
| `pnpm test`            | Testes unitários (Vitest)                                                            |
| `pnpm test:db`         | Testes do banco: RLS e permissões (pgTAP)                                            |
| `pnpm test:e2e`        | Testes ponta a ponta no desktop e no celular (Playwright, precisa do Supabase local) |
| `pnpm db:reset`        | Recria o banco local do zero: migrações e seed                                       |
| `pnpm db:types`        | Regenera `src/types/database.generated.ts` depois de mudar o schema                  |
| `pnpm users <comando>` | Gestão de contas pelo administrador (veja abaixo; precisa do `.env.admin`)           |
| `pnpm art:build`       | Gera as artes otimizadas das cartas a partir de `art/cards/`                         |
| `pnpm art:upload`      | Envia as artes para o Storage local                                                  |
| `pnpm sim`             | Simula partidas com robôs nas RPCs reais (balanceamento e integridade)               |
| `pnpm users:prod …`    | Os mesmos comandos de contas, na produção (precisa do `.env.production.admin`)       |
| `pnpm art:upload:prod` | Envia as artes para o Storage da produção                                            |
| `pnpm prod:check`      | Confere a produção sem alterar nada (site, segurança, Auth, migrações, artes)        |

### Contas e login

O Supabase Auth só aceita senha junto com e-mail ou telefone. Por isso, cada usuário (`leo`, por exemplo) corresponde a um e-mail técnico `leo@<VITE_AUTH_EMAIL_DOMAIN>`. O jogador nunca vê esse e-mail.

- Cada pessoa cria a própria conta em `/cadastro`, com usuário, nome e senha. O "Confirm email" precisa ficar desligado no Supabase, porque o e-mail técnico nunca recebe mensagem.
- O administrador também cria e gerencia contas pelo terminal. Senhas novas são geradas aleatoriamente e aparecem uma única vez:

  ```bash
  pnpm users create leo "Leo"      # cria a conta (o perfil nasce do app_metadata.username)
  pnpm users reset-password leo    # recuperação de senha (não existe "esqueci a senha" por e-mail)
  pnpm users disable leo           # bloqueia no Auth e derruba a sessão aberta no app
  pnpm users enable leo
  pnpm users list
  pnpm users remove leo --confirmar  # exclui; se já jogou, anonimiza em vez de excluir
  pnpm users confirm-pending       # ativa contas do /cadastro presas esperando confirmação de e-mail
  ```

- O `.env.admin` guarda a secret key. Copie de `.env.admin.example` e nunca faça commit desse arquivo.

> Só `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` e `VITE_AUTH_EMAIL_DOMAIN` podem ficar em variáveis `VITE_*`. Elas vão para o navegador. A secret key / `service_role` nunca pode ir para lá.

### Salas e tempo real

- As tabelas das salas ficam no schema `app_private`, que não é exposto. O navegador só usa as RPCs (`create_room`, `join_room`, `start_game` e as outras), e cada uma confere quem está chamando e se a pessoa faz parte da sala.
- Toda mudança aumenta `games.version` e o banco manda um aviso `game_changed` no canal privado `game:<id>`. O aviso só leva o id e a versão. Quem recebe busca o estado de novo.
- Se o tempo real cair, a tela passa a consultar a cada 5 segundos até reconectar.
- O código da sala tem 10 caracteres, nunca se repete e o host pode trocar por um novo a qualquer momento. Quem o host remove só volta se ele liberar.
- Cada tela aberta manda um sinal de presença ao banco a cada 20 segundos. É esse sinal, com o horário do servidor, que define quem está conectado: quando o host sai, o posto passa ao conectado mais antigo.
- Os lugares da partida são sorteados no banco ao iniciar.
- **Em produção:** em Realtime → Settings, desligue o acesso público (deixe só canais privados).

### Cartas

- O catálogo (`app_private.card_definitions`) é versionado por `set_version`. Se mudar um efeito, crie uma versão nova em vez de editar a atual: partidas que já começaram continuam na versão em que começaram.
- Cada partida cria 200 linhas em `game_cards` (180 do baralho principal e 20 do Além), uma por cópia, com zona (baralho, descarte, mão) e posição. O embaralhamento acontece no banco. Quando entra carta nova, as partidas em andamento recebem as cópias no fundo do baralho.
- O navegador nunca lê `game_cards`. A RPC `get_game_view` devolve a sua mão; dos outros jogadores, só a quantidade de cartas. A ordem dos baralhos nunca sai do banco.
- As artes ficam num bucket privado do Storage, fora do acesso público.

#### Como o motor executa cada carta

O núcleo (`cmd_play_card`, `cmd_play_ghost_card`, `resolve_pending`, `resolve_sabotage`, `finish_pending`, `apply_choices`) não conhece nenhum efeito. Ele valida alvos e custo, gasta a ação e chama a função registrada em `app_private.card_effect_handlers` para o `effect_code` da carta.

| Ponto          | Quando roda                                           | Retorno                      |
| -------------- | ----------------------------------------------------- | ---------------------------- |
| `validate`     | antes de gastar a ação (ex.: alvo precisa ter cartas) | —                            |
| `play`         | a jogada em si (obrigatório para toda carta jogável)  | `jsonb` da resposta          |
| `resolve`      | sabotagem, depois da defesa                           | `false` se abriu uma escolha |
| `after_damage` | depois do dano em lote de ataque ou caos              | `false` se abriu outra etapa |
| `finish`       | ao fechar a jogada                                    | —                            |
| `choices`      | ao aplicar as escolhas (sem handler: descarta)        | —                            |

**Carta nova:** uma migração com o `insert` em `card_definitions` (e as cópias nas partidas em andamento), a função do efeito e o `insert` em `card_effect_handlers`. Se o efeito já existe (outro ataque `damage`, por exemplo), basta o `insert` da carta. As assinaturas de cada ponto estão no topo de `20261020100000_effect_handlers.sql`, e o teste `effect_handlers.test.sql` acusa carta sem handler, assinatura errada ou efeito escrito à mão no núcleo.

### Turnos

- Toda jogada passa por `submit_game_command`, com a versão da mesa e um `request_id` por clique. O banco trava a partida, valida quem está na vez e a fase, aplica tudo numa transação e grava um evento público. O mesmo `request_id` nunca é aplicado duas vezes, então clique duplo e retry de rede são seguros.
- O histórico (`game_events`) mostra compras só como contagem. Descartes aparecem com as cartas, porque a pilha é aberta.
- O turno encerra sozinho quando não há mais o que fazer (ações gastas ou mão vazia, com a mão dentro do limite). O banco também responde sozinho quando nada é revelado: sem cartas na mão, sem reação possível ou escolha forçada. Sem defesa que sirva, a tela do alvo aceita após 2 a 5 s ao acaso, para não entregar que ele não tem defesa.
- Vencido um prazo, qualquer participante cobra com `TIMEOUT` e o banco confere a hora: passa a resposta, sorteia a escolha ou encerra o turno descartando o excesso ao acaso. Não há cron.

### Combate

- `PLAY_CARD` valida carta, alvos e custo, gasta a ação e abre uma janela de reação com o dano já fixado (inclui o +1 do Mais Odiado).
- Cada alvo responde com `RESPOND`, mesmo fora da vez: aceitar ou usar uma reação permitida. A lista de reações válidas vem do banco e só aparece para a própria pessoa.
- Com todas as respostas, o banco aplica o dano em lote, transforma os mortos em fantasmas, conta as eliminações e trata Última Palavra, o dano próprio da A Braba e a morte no próprio turno.

### Sabotagem, caos e escolhas

- Sabotagens abrem uma janela em que só o Evento Raro serve. O sorteio de cartas acontece depois da defesa.
- Escolhas de cartas (Terapia de Boteco, Plano Dental Negado, Tio Paulo, Bucetada, O Acre Existe!, Só Mais Uma!) são privadas e simultâneas: nada muda até todos escolherem. Na Terapia de Boteco, a mão do alvo aparece só para quem jogou.
- A marca do Tem Alguém Seguindo fica em `status_effects`: +2 no próximo ataque, consumida no anúncio e expirando no fim da rodada seguinte.
- O Vale Entrosa também fica em `status_effects` (tipo `turn_steal`). Na vez do alvo, `start_turn` passa a vez para o autor e guarda o lugar roubado em `games.resume_seat`; `advance_turn` continua dali.

### Fantasmas e fim de partida

- No turno de fantasma, a ficha entra no começo. Com 3 fichas, o fantasma decide entre ressuscitar (6 PV, 3 cartas, uma vez só) e continuar no Além (compra 1 carta e joga até 1).
- A Ressaca Progressiva (1, 2 e 3 de dano nas rodadas 5 a 10) acontece no fim da rodada, sem reação e sem contar eliminação.
- O fim da partida é verificado depois de cada jogada. O último vivo vence só se nenhum fantasma ainda puder ressuscitar até a rodada 10. Com todos mortos, vence quem caiu no lote mais tardio, com mais PV antes do golpe.
- Quem fica mais de 2 minutos sem sinal pode ser removido pelo host e vira desistente. Se o host sumir, outro jogador pode assumir o posto.

### Estrutura

```text
src/
  app/          # App, rotas e providers
  components/   # layout e componentes compartilhados (ui/ = shadcn)
  features/     # auth, lobby, profile, rules... (uma pasta por área)
  lib/          # cliente Supabase, env, query client, erros, constantes
  types/        # tipos gerados do banco
supabase/
  migrations/   # schema versionado (fonte da verdade)
  seed.sql      # dados de desenvolvimento local
  tests/        # testes pgTAP
scripts/        # ferramentas do administrador
tests/e2e/      # Playwright
```

## Roadmap

| Entrega                     | Fases | O que dá para demonstrar                               | Status |
| --------------------------- | ----- | ------------------------------------------------------ | ------ |
| **M0 — Fundação**           | 0–2   | Login e navegação protegida                            | ✅     |
| **M1 — Multiplayer básico** | 3–5   | 3 contas na mesma sala, mãos privadas, compra e turnos | ✅     |
| **M2 — Combate**            | 6     | Ataques e defesas com reações e histórico              | ✅     |
| **M3 — Partida completa**   | 7–8   | Todas as cartas, fantasmas, ressaca e vencedor         | ✅     |
| **M4 — Beta divertido**     | 9–10  | Artes reais e partidas estáveis com 3, 5 e 8 pessoas   | ✅     |
| **M5 — Lançamento**         | 11    | URL online com as contas dos amigos                    | ✅     |

Depois do lançamento: cronômetros e partidas dinâmicas, as cartas H1 a H6 (Vale Entrosa, Só Mais Uma!, Nem Bateu, Rolê no Sítio, Bate e Joga e Bonde da Tempestade), carregamento sob demanda das telas, motor de cartas em handlers e a mesa de feltro.

## Documentação

- [Plano técnico completo](BARALHO_DA_RESENHA_PLANO_TECNICO.md): produto, regras, catálogo de cartas, arquitetura, banco de dados, segurança, fases e critérios de aceite
- [Decisões aprovadas](BARALHO_DA_RESENHA_DECISOES_APROVADAS.md): regras e escolhas de produto que prevalecem sobre o plano em caso de conflito
- [Publicação](docs/PUBLICACAO.md): como o jogo foi para o ar, configurações do painel e cuidados depois do ar (pausa do plano Free, backup, migrações)
- [Beta fechado](docs/BETA.md): roteiro de teste com o grupo
- [Balanceamento](docs/BALANCEAMENTO.md): resultado das partidas simuladas por `pnpm sim`
- [Prompts das artes](docs/ARTES_PROMPTS.md): briefing para gerar as artes das cartas
