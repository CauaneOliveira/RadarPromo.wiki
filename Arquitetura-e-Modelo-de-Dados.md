## Tecnologias
| Camada | Tecnologia |
|---|---|
| Linguagem | Python 3.10+ |
| Cliente Telegram (leitura dos canais) | Telethon (`>=1.42,<2`) com `StringSession` |
| Servidor web / API | aiohttp (`>=3.9,<4`) |
| Avisos | Telegram Bot API (HTTP via aiohttp) |
| Banco de dados | SQLite (arquivo local) |
| Criptografia | `cryptography` (Fernet + PBKDF2) |
| Front-end | Página única `static/index.html` (HTML, CSS e JavaScript puro, gráfico em SVG) |
| Execução contínua | Termux (Android), Procfile (Railway/Heroku) |

## Estrutura do repositório
```
main.py                  Ponto de entrada (sobe o painel; flag --reset-senha)
app/
  config.py              Leitura/gravação do .env e criptografia dos segredos
  database.py            Conexão SQLite, criação e migração das tabelas, dados iniciais
  models/
    auth.py              Senha da aba Configuração (hash PBKDF2)
    channel.py           Canais: validação e CRUD
    product.py           Produtos e exemplos: validação e CRUD
    offer.py             Ofertas: gravação, notificação, arquivamento, histórico de preço
  services/
    analyzer.py          Motor de regras: normalização, correspondência, preço, link, sugestão
    monitor.py           Conexão com o Telegram, tempo real, reconexão, recuperação, histórico
    notifier.py          Bot API: envio e formato do aviso
  api/
    app.py               Fábrica da aplicação aiohttp e ciclo de vida
    middleware.py        Erros, autenticação remota e bloqueio da aba Configuração
    routes/              Endpoints REST (offers, products, channels, settings, monitor)
static/                  Painel (index.html, ícones)
scripts/                 Utilitários de terminal (gerar sessão, descobrir chat id)
termux/                  Instalação e execução 24 h no Android
```

## Componentes e fluxo

```
            ┌──────────── Painel (static/index.html) ────────────┐
            │  consulta /api/status a cada 5 s, chama a API REST  │
            └───────────────────────┬─────────────────────────────┘
                                    │ HTTP
                     ┌──────────────▼──────────────┐
                     │ aiohttp + middlewares        │
                     │ (erros, auth, bloqueio cfg)  │
                     └───┬───────────┬──────────┬───┘
                         │           │          │
                    models/*     Monitor     settings (login Telegram, bot)
                         │           │
                     SQLite ◄────────┤ process(msg)
                                     │   └─► analyzer.analyze → offer.save → notifier.bot_api
                                     │
                            Telethon (canais do Telegram)
```

O **Monitor** é um objeto único por aplicação. Ele roda numa tarefa assíncrona supervisionada (`_supervise`) que reconecta com espera crescente; um *watchdog* testa a conexão a cada 3 min; e `_catch_up` recupera mensagens perdidas. Todo caminho (tempo real, recuperação, histórico) passa por `Monitor.process`, que concentra as regras de oferta.

## Modelo de dados (SQLite)
Arquivo padrão: `data/offers.db` (ou `/data/offers.db` quando existe volume `/data`, ou `DB_PATH`).

### `products`
| Coluna | Tipo | Descrição |
|---|---|---|
| id | INTEGER PK | Identificador |
| name | TEXT | Nome do produto |
| terms | TEXT | Palavras obrigatórias (vírgula e `/`) |
| exclude | TEXT | Palavras proibidas |
| max_price | REAL | Preço máximo (nulo = sem limite) |
| example | TEXT | Exemplo legado (versões antigas) |
| enabled | INTEGER | 1 = ativo |

### `product_examples`
| Coluna | Tipo | Descrição |
|---|---|---|
| id | INTEGER PK | Identificador |
| product_id | INTEGER | Produto |
| text | TEXT | Mensagem de exemplo (até 4.000 caracteres) |
| should_match | INTEGER | 1 = deve avisar, 0 = não deve |
| created_at | TEXT | Data ISO (UTC) |

### `channels`
| Coluna | Tipo | Descrição |
|---|---|---|
| username | TEXT PK (sem diferenciar maiúsculas) | Nome do canal sem `@` |
| enabled | INTEGER | 1 = ativo |
| added_at | TEXT | Data ISO (UTC) |

### `offers`
| Coluna | Tipo | Descrição |
|---|---|---|
| channel | TEXT | Canal (parte da chave) |
| message_id | INTEGER | Id da mensagem no canal (parte da chave) |
| products | TEXT | Produtos correspondentes, separados por ", " |
| price | TEXT | Preço como aparece no texto |
| price_value | REAL | Preço numérico |
| link | TEXT | Link de compra |
| text | TEXT | Mensagem original |
| posted_at | TEXT | Data de publicação no canal |
| found_at | TEXT | Data em que o Radar encontrou |
| notified | INTEGER | 1 = aviso enviado |
| ignored | INTEGER | 1 = arquivada |
| ignored_by | TEXT | `manual`, `automatic`, `restored` ou vazio |

Chave primária: `(channel, message_id)`.

### `meta`
Chave/valor para controle interno: `products_seeded`, `channels_seeded`, `examples_migrated` (dados iniciais e migrações executados uma vez) e `settings_pw` (sal + hash da senha da aba Configuração).

## Migrações automáticas
`init_db()` roda a cada inicialização e é idempotente:
- cria as tabelas que faltam;
- adiciona colunas novas (`example`, `ignored`, `ignored_by`);
- migra o banco da versão antiga de **canal único** (todas as ofertas antigas viram do produto "Nintendo Switch 2");
- copia o campo `example` antigo para `product_examples`;
- marca como `manual` ofertas ignoradas sem origem.

## Configuração (`.env`)
| Variável | Uso |
|---|---|
| `TG_API_ID`, `TG_API_HASH` | Credenciais da API do Telegram |
| `TG_SESSION` | Sessão (StringSession) da conta que lê os canais |
| `BOT_TOKEN`, `BOT_CHAT_ID` | Bot que envia os avisos e o chat de destino |
| `SOURCE_CHANNEL` | Canal inicial (só na primeira execução) |
| `DB_PATH` | Caminho do banco |
| `HOST`, `PORT` | Endereço do painel (padrão `127.0.0.1:8080`) |
| `DASHBOARD_PASSWORD` | Senha do painel para acesso remoto |
| `CONFIG_ENCRYPTION_KEY` | Chave para cifrar os segredos |
| `ENV_FILE`, `CONFIG_KEY_FILE` | Caminhos alternativos do `.env` e da chave |
| `NO_BROWSER` | Não abrir o navegador ao iniciar |
