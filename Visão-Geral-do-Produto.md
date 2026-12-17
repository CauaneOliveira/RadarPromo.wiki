## O problema
Canais de promoção no Telegram publicam dezenas de ofertas por hora. Quem procura um produto específico (ex.: um console, um celular) precisa ficar olhando vários canais o tempo todo, e as boas ofertas acabam rápido. Além disso, buscas simples por palavra trazem muito ruído: acessórios, capas, jogos e versões diferentes do produto.

## A solução
O **Radar de Ofertas** é um monitor pessoal que:
- lê, em tempo real, todos os canais de promoção que você escolher;
- compara cada mensagem com as regras dos produtos que você cadastrou;
- extrai automaticamente o **preço** e o **link de compra**;
- envia um aviso para o **seu bot privado** no Telegram, uma única vez por oferta;
- guarda o histórico das ofertas e mostra a **variação de preço** ao longo do tempo.

## Para quem é
- Pessoas que caçam promoções de produtos específicos e querem ser avisadas na hora.
- Uso **pessoal**: cada instalação atende um usuário, com a própria conta do Telegram e o próprio bot.

## Como funciona (visão de alto nível)

```
Canais de promoção (Telegram)
        │  novas mensagens
        ▼
Conta Telegram do usuário (Telethon) ──► Motor de análise (regras dos produtos)
                                                │ corresponde?
                                                ▼
                                  Banco local (SQLite)  ──► Painel web (ofertas, gráfico)
                                                │
                                                ▼
                                    Bot privado do usuário (aviso)
```

## Principais funcionalidades

| Funcionalidade | Descrição |
|---|---|
| Vários canais | Monitora quantos canais públicos quiser, ao mesmo tempo. Cada canal pode ser ativado/desativado. |
| Vários produtos | Cada produto tem palavras obrigatórias, palavras proibidas e preço máximo opcional. |
| Exemplos de mensagens | No cadastro do produto, você adiciona mensagens que **devem** e que **não devem** avisar, e vê na hora se as regras acertam. |
| Sugestão de regras | O Radar sugere as palavras obrigatórias e proibidas a partir dos exemplos. |
| Busca nos canais | Procura mensagens reais nos canais para usar como exemplo. |
| Extração de preço e link | Prefere o preço depois de "por", ignora parcelas ("10x de") e pega o primeiro link externo. |
| Avisos sem repetição | Cada mensagem de cada canal gera no máximo um aviso automático. |
| Arquivamento inteligente | Ofertas ignoradas manualmente viram referência: mensagens ≥ 90% parecidas são arquivadas sozinhas. |
| Busca no histórico | Varre de 1 a 30 dias de mensagens antigas para preencher a lista (sem notificar). |
| Gráfico de preço | Mostra a variação de preço por produto em 1, 3, 7, 15 ou 30 dias. |
| Resiliência | Reconecta sozinho, verifica a conexão a cada 3 min e recupera mensagens perdidas enquanto esteve offline. |
| Roda 24 h no Android | Pode rodar no celular via Termux, com início automático. |
| Configuração protegida | A aba Configuração tem senha própria e os segredos ficam cifrados. |

## Produto e canal padrão
Na primeira execução, o Radar já vem com:
- **Produto exemplo:** Nintendo Switch 2 (obrigatórias: `switch 2/switch2`; proibidas: capa, case, película, bolsa, controle, joy-con, carregador, suporte, jogo).
- **Canal inicial:** o definido em `SOURCE_CHANNEL` ou, se não houver, `@LopesPromo`.

## Glossário

| Termo | Significado |
|---|---|
| **Canal** | Canal público do Telegram monitorado (ex.: `@LopesPromo`). |
| **Produto** | Item que o usuário quer encontrar, definido por regras de texto e preço. |
| **Palavras obrigatórias** | Termos que **todos** precisam aparecer na mensagem. |
| **Alternativas (`/`)** | Dentro de um termo obrigatório, formas equivalentes (basta uma). |
| **Palavras proibidas** | Termos que, se **qualquer um** aparecer, descartam a mensagem. |
| **Oferta** | Mensagem de um canal que correspondeu a pelo menos um produto. |
| **Notificada** | Oferta já enviada ao bot do usuário. |
| **Ignorada / arquivada** | Oferta escondida da lista, dos totais e do gráfico. Pode ser manual ou automática. |
| **Restaurada** | Oferta que estava ignorada e voltou para a lista. |
| **Monitor** | Processo que fica conectado ao Telegram ouvindo os canais. |
| **StringSession** | Credencial da sessão do Telegram; equivale à senha da conta. |
| **Bot** | Bot criado no `@BotFather` que envia os avisos ao usuário. |

## Limitações conhecidas
- Só lê canais que a conta autenticada consegue abrir.
- O preço é extraído do texto; mensagens só com imagem ou com formatos de preço incomuns ficam "sem preço".
- No celular, só funciona em **Android** (o iPhone não permite processos em segundo plano).
- Uso individual: não há múltiplos usuários nem perfis.
