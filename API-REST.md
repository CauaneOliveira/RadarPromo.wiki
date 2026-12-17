Base: `http://127.0.0.1:8080`. Todas as respostas são JSON. Erros de regra retornam **400** com `{"error": "mensagem"}`.

Legenda: 🔒 = exige a aba Configuração desbloqueada (cabeçalho `X-Settings-Token`).

## Status e monitor
| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/status` | Estado do monitor, passos da configuração concluídos e contadores |
| POST | `/api/monitor/start` | Para e inicia o monitor |
| POST | `/api/monitor/stop` | Para o monitor |
| POST | `/api/monitor/scan` | Busca no histórico. Corpo: `{"days": 1..30}` |

## Ofertas
| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/offers?include_ignored=1` | Até 200 ofertas mais recentes |
| GET | `/api/offers/{canal}/{id}` | Detalhe de uma oferta (404 se não existir) |
| PUT | `/api/offers/{canal}/{id}` | Ignorar/restaurar. Corpo: `{"ignored": true\|false}` |
| POST | `/api/offers/{canal}/{id}/forward` | Reenvia a oferta ao bot |
| DELETE | `/api/offers` | Apaga todas as ofertas |
| GET | `/api/prices?days=7` | Pontos de preço do período (1–30) e quantidade sem preço |
| POST | `/api/test` | Testa um texto. Corpo: `{"text": "..."}` |

## Produtos
| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/products` | Lista com exemplos e `examples_failing` |
| POST | `/api/products` | Cria. Corpo: `name, terms, exclude, max_price, enabled, examples[]` |
| PUT | `/api/products/{id}` | Atualiza |
| DELETE | `/api/products/{id}` | Exclui (com exemplos) |
| POST | `/api/products/check` | Testa exemplos contra regras não salvas. Corpo: `{"rules": {...}, "examples": [...]}` |
| POST | `/api/products/suggest` | Sugere regras. Corpo: `{"examples": [{"text", "should_match"}]}` → `{"terms", "exclude_add"}` |
| POST | `/api/messages/search` | Procura mensagens nos canais. Corpo: `{"q": "termo"}` |

## Canais
| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/channels` | Lista com status de acesso |
| POST | `/api/channels` | Adiciona. Corpo: `{"username": "@canal"}` |
| PUT | `/api/channels/{nome}` | Ativa/desativa. Corpo: `{"enabled": true\|false}` |
| DELETE | `/api/channels/{nome}` | Remove |

## Configuração
| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/settings/lock` | Se há senha e se está desbloqueado |
| POST | `/api/settings/setup` | Cria a senha (só se não existir) → token |
| POST | `/api/settings/unlock` | Desbloqueia → token |
| POST | `/api/settings/relock` | Bloqueia |
| POST | `/api/settings/change` 🔒 | Troca a senha. Corpo: `{"current", "new"}` |
| GET | `/api/config` 🔒 | Configuração com segredos mascarados |
| POST | `/api/config` 🔒 | Salva configuração |
| POST | `/api/login/send-code` 🔒 | Envia código. Corpo: `{"phone"}` |
| POST | `/api/login/verify` 🔒 | Confirma código ou senha 2FA. Corpo: `{"code"}` ou `{"password"}` |
| POST | `/api/bot/detect-chat` 🔒 | Vincula o chat mais recente do bot |
| POST | `/api/bot/test` 🔒 | Envia mensagem de teste |

## Autenticação remota
Quando `DASHBOARD_PASSWORD` está definida, todas as rotas exigem HTTP Basic (qualquer usuário, essa senha). Sem ela e fora de `127.0.0.1`, só `GET` e `POST /api/test` são aceitos (403 nos demais).
