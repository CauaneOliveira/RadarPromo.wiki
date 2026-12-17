Regras extraídas do código-fonte. Cada regra tem um identificador (**RN-xx**) e indica onde está implementada, para facilitar a manutenção e os testes.

**Sumário:** [Canais](#1-canais) · [Produtos](#2-produtos) · [Correspondência](#3-correspondência-de-mensagens) · [Preço e link](#4-extração-de-preço-e-link) · [Processamento](#5-processamento-de-uma-mensagem) · [Notificação](#6-notificações) · [Arquivamento](#7-ignorar-arquivar-e-restaurar) · [Monitor](#8-monitor-conexão-e-recuperação) · [Histórico e busca](#9-busca-no-histórico-e-busca-de-mensagens) · [Lista e gráfico](#10-lista-de-ofertas-indicadores-e-gráfico) · [Exemplos e sugestão](#11-exemplos-e-sugestão-automática-de-regras) · [Configuração](#12-configuração-e-acesso)

---

## 1. Canais
*Código: `app/models/channel.py`, `app/api/routes/channels.py`, `app/database.py`*

| ID | Regra |
|---|---|
| RN-01 | O canal pode ser informado como `@nome`, `nome`, `t.me/nome`, `telegram.me/nome`, `https://t.me/s/nome` ou com caminho/parâmetros extras; o sistema guarda só o nome de usuário. |
| RN-02 | O nome do canal precisa ter de **4 a 64** caracteres, apenas letras, números e `_`. Fora disso: *"Use o @ do canal ou o link t.me (ex.: @LopesPromo)."* |
| RN-03 | Não é permitido cadastrar o mesmo canal duas vezes. A comparação **ignora maiúsculas/minúsculas**. |
| RN-04 | Todo canal novo entra **ativo**. Só canais ativos são monitorados. |
| RN-05 | Adicionar, ativar/desativar ou excluir um canal **reinicia o monitor** automaticamente, se ele estiver ligado. |
| RN-06 | Na primeira execução é criado um canal inicial: `SOURCE_CHANNEL` (variável de ambiente ou `.env`) ou, na falta dele, `LopesPromo`. Isso acontece **uma única vez**. |
| RN-07 | Ao conectar, cada canal recebe um status: OK (com o título do canal) ou *"Canal não encontrado ou inacessível"*. Um canal com erro não impede os outros de funcionarem. |
| RN-08 | Se **nenhum** canal ativo puder ser acessado, o monitor falha e tenta reconectar. Se não houver nenhum canal ativo cadastrado, o monitor para com o erro *"Adicione pelo menos um canal ativo."* |

## 2. Produtos
*Código: `app/models/product.py`, `app/database.py`*

| ID | Regra |
|---|---|
| RN-10 | **Nome** e **pelo menos uma palavra obrigatória** são obrigatórios: *"Informe o nome e pelo menos uma palavra obrigatória."* |
| RN-11 | Palavras proibidas e preço máximo são opcionais. |
| RN-12 | O preço máximo aceita formato brasileiro (`3.499,00`, `3499,9`) ou número. Vazio = sem limite. |
| RN-13 | O produto pode ser **ativado/desativado**. Produtos desativados não são avaliados nas mensagens. |
| RN-14 | Cada produto pode ter **exemplos** de mensagem, marcados como "Deve avisar" ou "Não deve avisar". Cada exemplo é limitado a **4.000 caracteres**; exemplos vazios são descartados. |
| RN-15 | Ao salvar um produto com a lista de exemplos, a lista anterior é **substituída** inteira pela nova. |
| RN-16 | Excluir um produto exclui também os seus exemplos. As ofertas já encontradas **não** são apagadas. |
| RN-17 | Na primeira execução é criado o produto padrão **Nintendo Switch 2** com um exemplo. Isso acontece **uma única vez**; se o usuário excluir, ele não volta. |
| RN-18 | Na lista de produtos, o sistema informa quantos exemplos **não batem** com as regras atuais (`examples_failing`). |

## 3. Correspondência de mensagens
*Código: `app/services/analyzer.py` (`normalize`, `term_regex`, `check_product`, `analyze`)*

| ID | Regra |
|---|---|
| RN-20 | Antes de comparar, o texto é **normalizado**: tudo minúsculo, sem acentos e sem os símbolos ®, ™ e ©. Assim "Película" = "pelicula". |
| RN-21 | Palavras obrigatórias são separadas por **vírgula** e **todas** precisam aparecer (lógica E). |
| RN-22 | Dentro de um termo, a **barra `/`** separa alternativas; basta **uma** aparecer (lógica OU). Ex.: `iphone 15/iphone15, 128gb`. |
| RN-23 | Entre palavras de um termo, aceita-se qualquer quantidade de **espaços ou hífens** (inclusive nenhum). Ex.: `switch 2` casa "switch2", "switch-2" e "switch  2". |
| RN-24 | Números e letras grudados são flexíveis: `128gb` casa "128 GB", "128-gb" e "128gb". |
| RN-25 | O termo precisa aparecer como **palavra inteira**: não pode estar colado a letras ou números antes/depois. Ex.: a proibida `pro` **não** bloqueia "produto". |
| RN-26 | Se **qualquer** palavra proibida aparecer, o produto não corresponde. |
| RN-27 | **Preço máximo**: o produto não corresponde se o preço identificado for **maior** que o máximo. Se o preço **não** for identificado, a regra de preço **não** bloqueia. Preço igual ao máximo passa. |
| RN-28 | A ordem de verificação é: obrigatórias → proibidas → preço. O motivo mostrado é o da primeira falha: *falta "termo"*, *contém "termo"* ou *preço acima de R$ X*. Se passar em tudo: *corresponde*. |
| RN-29 | Uma mesma mensagem pode corresponder a **vários produtos**; a oferta guarda todos os nomes. |
| RN-30 | Mensagens **sem texto** (ex.: só imagem sem legenda) são ignoradas. |

## 4. Extração de preço e link
*Código: `app/services/analyzer.py` (`extract_price`, `parse_price`, `extract_purchase_link`)*

| ID | Regra |
|---|---|
| RN-35 | São reconhecidos preços como `R$ 3.499,00`, `R$3499`, `R$ 1.299` e valores com centavos sem "R$", como `3.499,00` ou `3.499,00 reais`. |
| RN-36 | Valores precedidos (nos 15 caracteres anteriores) por padrão de **parcela** — `10x`, `10x de`, `10 x de` — são **ignorados**. |
| RN-37 | Entre os preços válidos, tem prioridade o primeiro que tenha a palavra **"por"** nos 15 caracteres anteriores (ex.: "de R$ 4.000 **por** R$ 3.499"). Sem "por", vale o **primeiro** preço válido. |
| RN-38 | O preço é guardado como texto original (ex.: `R$ 3.499,00`) e como número (`3499.0`), usado para filtros, ordenação e gráfico. |
| RN-39 | O **link de compra** é a primeira URL `http(s)` da mensagem que **não** seja do Telegram (`t.me/`). Pontuação final `) . , ; ]` é removida. |
| RN-40 | Sem preço ou sem link, a oferta continua válida e aparece como *"Não identificado"*. |

## 5. Processamento de uma mensagem
*Código: `app/services/monitor.py` (`Monitor.process`), `app/models/offer.py`*

Fluxo aplicado a cada mensagem (tempo real, recuperação ou histórico):

1. Mensagem sem texto → descarta.
2. Se a oferta (canal + id da mensagem) já está **ignorada** ou foi **restaurada** → não reprocessa.
3. Analisa as regras (seção 3). Nenhum produto corresponde → descarta (**não** é salva).
4. Salva a oferta. Se já existir, mantém a original.
5. Se for ≥ 90% parecida com uma oferta ignorada manualmente → **arquiva automaticamente** e não notifica (seção 7).
6. Se a notificação estiver habilitada e a oferta ainda **não** foi notificada → envia ao bot e marca como notificada.

| ID | Regra |
|---|---|
| RN-45 | A identidade de uma oferta é **canal + id da mensagem**. Uma mensagem nunca gera duas ofertas. |
| RN-46 | Cada oferta é notificada **no máximo uma vez** automaticamente (controle `notified`). |
| RN-47 | Se o envio ao bot falhar, o erro é registrado no log e a oferta **fica como não notificada**; ela pode ser notificada se a mensagem for processada de novo (ex.: na recuperação após queda). |
| RN-48 | Mensagens que não correspondem a nenhum produto **não ficam registradas**. Se você cadastrar um produto depois, use a *Busca no histórico* para encontrar ofertas antigas. |
| RN-49 | A data da oferta é a de publicação no canal; se não houver, usa a data em que foi encontrada. |

## 6. Notificações
*Código: `app/services/notifier.py`, `app/api/routes/offers.py`*

| ID | Regra |
|---|---|
| RN-50 | O aviso é enviado ao chat `BOT_CHAT_ID` pelo bot `BOT_TOKEN`, no formato:<br>`🎯 NOVA OFERTA — NOME DO(S) PRODUTO(S)` · `💰 Preço identificado` · `🔗 Link de compra` · `📣 Canal` · `🗨️ Mensagem original` · `🔎 Abrir publicação (https://t.me/canal/id)` |
| RN-51 | Os nomes dos produtos aparecem em **maiúsculas**, separados por vírgula. |
| RN-52 | A mensagem original é cortada em **2.500 caracteres** no aviso. |
| RN-53 | **Enviar ao Telegram** (manual, pela lista): reenvia a oferta ao bot mesmo que já tenha sido notificada, e **não** altera o status de notificação. Exige bot e chat configurados: *"Configure e vincule o bot do Telegram antes de encaminhar ofertas."* |
| RN-54 | Ofertas encontradas pela *Busca no histórico* **não** geram aviso. |

## 7. Ignorar, arquivar e restaurar
*Código: `app/models/offer.py` (`set_offer_ignored`, `is_similar_to_manually_ignored`)*

| ID | Regra |
|---|---|
| RN-60 | O usuário pode **ignorar** (arquivar) uma oferta. Ela sai da lista, dos totais e do gráfico, mas continua no banco e aparece em **Ver ignoradas**. |
| RN-61 | Toda oferta arquivada guarda a **origem**: `manual` (pelo usuário) ou `automatic` (pelo sistema). Ao restaurar, a origem passa a ser `restored`. |
| RN-62 | **Arquivamento automático:** uma nova oferta é arquivada sozinha se for **≥ 90% semelhante** a alguma oferta arquivada **manualmente** que tenha **pelo menos um produto em comum**. |
| RN-63 | Para comparar, os textos são padronizados: sem links, preços trocados por um marcador (assim a mesma oferta com preço diferente ainda é considerada igual), sem acentos e só com letras e números. |
| RN-64 | Textos padronizados com **menos de 40 caracteres** não entram na comparação (nem a nova oferta, nem a referência). |
| RN-65 | Só ofertas arquivadas **manualmente** servem de referência. Arquivadas automaticamente não geram novos arquivamentos em cadeia. |
| RN-66 | Oferta arquivada automaticamente **não** é notificada. |
| RN-67 | Uma oferta **restaurada** não é mais reprocessada: não volta a ser arquivada automaticamente nem gera novo aviso automático. |
| RN-68 | **Limpar** apaga **todas** as ofertas, inclusive as ignoradas (e, com elas, as referências de arquivamento e o controle de "já notificada"). |

## 8. Monitor: conexão e recuperação
*Código: `app/services/monitor.py`, `app/api/app.py`*

| ID | Regra |
|---|---|
| RN-70 | Estados do monitor: **parado**, **conectando**, **ativo** e **erro**. |
| RN-71 | Ao abrir o programa, o monitor liga sozinho se a configuração estiver completa (API ID, API Hash, sessão, token do bot e chat) **e** houver pelo menos um canal ativo. |
| RN-72 | **Erros fatais** param o monitor sem novas tentativas: configuração incompleta (lista os campos faltando), nenhum canal ativo, ou sessão do Telegram inválida/expirada (*"Faça login novamente."*). |
| RN-73 | **Erros de conexão** geram nova tentativa com espera crescente: 5 s, 10 s, 20 s… até no máximo **5 min**. Se a última conexão durou mais de 2 min, a espera volta para 5 s. |
| RN-74 | A cada **3 min** o monitor confere se o Telegram responde (timeout de 30 s). Se não responder, força a reconexão (*"Sem resposta do Telegram"*). |
| RN-75 | **Recuperação após queda:** ao reconectar, o monitor lê as mensagens publicadas desde o início da queda (com **2 min** de margem), até **200 por canal**, e **notifica** as ofertas que não tinham sido avisadas. |
| RN-76 | O botão **Iniciar** sempre para e reinicia o monitor (zera a conexão). |
| RN-77 | O status mostra: estado, erro, início, última mensagem recebida, mensagens vistas, canais ouvidos, número de reconexões e progresso da busca no histórico. |

## 9. Busca no histórico e busca de mensagens
*Código: `app/services/monitor.py` (`scan_history`, `search_messages`), `app/api/routes/monitor.py`*

| ID | Regra |
|---|---|
| RN-80 | A **Busca no histórico** só funciona com o monitor **ativo**. |
| RN-81 | O período deve estar entre **1 e 30 dias** (*"Escolha entre 1 e 30 dias."*). No painel, as opções são 1, 3, 7, 15 e 30 dias. |
| RN-82 | Só pode haver **uma** busca no histórico por vez. |
| RN-83 | Lê até **5.000 mensagens por canal** dentro do período, aplica as mesmas regras e **não notifica**. |
| RN-84 | Ao final informa: ofertas encontradas, quantas são **novas** no banco, mensagens lidas, dias e canais. |
| RN-85 | A **busca de mensagens** (usada para pegar exemplos no cadastro de produto) exige monitor ativo e pelo menos **2 letras**; traz até **8 mensagens por canal** e **40 no total**, das mais novas para as mais antigas. |

## 10. Lista de ofertas, indicadores e gráfico
*Código: `app/models/offer.py`, `app/api/routes/monitor.py`, `static/index.html`*

| ID | Regra |
|---|---|
| RN-90 | A lista mostra as **200** ofertas mais recentes (pela data de publicação), sem as ignoradas — a não ser que o usuário peça para ver as ignoradas. |
| RN-91 | Filtros da lista: por produto (chips "Todos" + um por produto), busca por texto (no texto da oferta e no nome do canal) e ordenação por **Mais recentes** ou **Menor preço**. |
| RN-92 | Na ordenação por menor preço, ofertas **sem preço** vão para o fim; empates de preço são desempatados pela mais recente. |
| RN-93 | Indicadores: total de ofertas (sem ignoradas), notificadas (sem ignoradas), ignoradas, produtos ativos e canais ativos. |
| RN-94 | O **gráfico de variação de preço** usa só ofertas **não ignoradas** e **com preço**, no período escolhido (1 a 30 dias; padrão 7). Informa também quantas ofertas ficaram sem preço. |
| RN-95 | Com **um** produto no gráfico, mostra: último preço, menor, maior e variação no período. Com **vários**, mostra a legenda com último e menor preço de cada um. |

## 11. Exemplos e sugestão automática de regras
*Código: `app/services/analyzer.py` (`check_examples`, `suggest_rules`)*

| ID | Regra |
|---|---|
| RN-100 | Durante o cadastro, cada exemplo é testado **ao vivo** contra as regras ainda não salvas e mostra se o resultado **concorda** com o esperado ("Deve avisar" / "Não deve"). |
| RN-101 | A sugestão exige pelo menos **um exemplo "Deve avisar"**. |
| RN-102 | A sugestão procura trechos (de 1 a 4 palavras) presentes em **todos** os exemplos positivos, desconsiderando preços, links, palavras comuns de promoção (ex.: "oferta", "pix", nomes de lojas) e capacidades (`128gb`, `5000mah`…). |
| RN-103 | Se houver um trecho com **número** (modelo, ex.: "switch 2"), usa o mais curto; e acrescenta modificadores em comum (`pro`, `max`, `plus`, `slim`, `lite`, `oled`, `mini`, `ultra`, `fe`, `digital`, `neo`). Sem número, usa o trecho mais longo que não seja genérico (ex.: "console", "celular", cores). |
| RN-104 | São sugeridas no máximo **3** palavras obrigatórias. Se os positivos não tiverem nada em comum: *"…Se forem produtos diferentes, cadastre-os separadamente."* |
| RN-105 | Para cada exemplo "Não deve avisar", é sugerida como proibida a **primeira** palavra relevante (≥ 3 letras, não numérica, não genérica) que **não** aparece nos positivos. Máximo de **6** sugestões. |

## 12. Configuração e acesso
*Código: `app/config.py`, `app/models/auth.py`, `app/api/middleware.py`, `app/api/routes/settings.py`*

| ID | Regra |
|---|---|
| RN-110 | A configuração tem 5 itens: `TG_API_ID`, `TG_API_HASH`, `TG_SESSION`, `BOT_TOKEN`, `BOT_CHAT_ID`. O que está salvo no `.env` pela interface **prevalece** sobre as variáveis de ambiente. |
| RN-111 | O **API ID** deve conter apenas números. |
| RN-112 | Segredos (`TG_API_HASH`, `TG_SESSION`, `BOT_TOKEN`) são **cifrados** no `.env` e aparecem mascarados (`••••••••`) no painel. Valor mascarado reenviado não sobrescreve o real. |
| RN-113 | O login no Telegram é por **código** enviado ao celular; se a conta tiver verificação em duas etapas, pede a senha da nuvem. Exige API ID e API Hash salvos antes. |
| RN-114 | **Vincular chat:** o sistema pega a conversa mais recente enviada ao bot. Se não houver: *"Abra o bot no Telegram, envie /start e tente de novo."* |
| RN-115 | **Senha da aba Configuração:** criada no primeiro acesso, mínimo de **4 caracteres**; só pode existir uma. |
| RN-116 | O desbloqueio vale **15 min** e é renovado a cada uso. Depois disso, a aba volta a bloquear. |
| RN-117 | Após **5 senhas erradas**, novas tentativas ficam bloqueadas por **30 s**. Cada erro também tem atraso de 0,7 s. |
| RN-118 | Trocar a senha exige a senha atual e **encerra todos os desbloqueios** ativos. Esqueceu: `python main.py --reset-senha`. |
| RN-119 | Ficam protegidas pela senha: credenciais, login do Telegram, bot e troca de senha. Canais, produtos e ofertas **não** exigem essa senha. |
| RN-120 | **Acesso remoto** (painel fora de `127.0.0.1`): com `DASHBOARD_PASSWORD`, todo o painel pede usuário/senha (HTTP Basic). Sem ela, o acesso remoto fica **somente leitura** (só consultas e a rota de teste `POST /api/test`). |
