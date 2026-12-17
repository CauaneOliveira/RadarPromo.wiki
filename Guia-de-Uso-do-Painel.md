O painel abre no navegador em `http://127.0.0.1:8080`. No topo fica o botão **Iniciar/Parar** do monitor e o estado da conexão. Os dados da tela se atualizam a cada 5 segundos.

## Aba Configuração (faça primeiro)
Na primeira vez, crie a **senha da aba** (mínimo 4 caracteres). Depois siga os 3 passos:

1. **API do Telegram** — informe o *API ID* e o *API Hash* (obtidos em https://my.telegram.org) e clique em **Salvar**.
2. **Login por código** — informe o telefone com código do país (`+55…`), clique em **Enviar código** e depois **Confirmar** com o código recebido. Se a conta tiver verificação em duas etapas, digite a senha da nuvem. Use **Entrar com outra conta** para trocar.
3. **Bot** — crie um bot no `@BotFather`, cole o token e clique em **Salvar**. Abra o bot no Telegram, envie `/start` e clique em **Vincular meu chat**. Use **Enviar mensagem de teste** para conferir.

Ao final, clique em **Iniciar monitor**. A aba se bloqueia sozinha após 15 min sem uso; use **Bloquear** para fechar na hora e **Trocar senha** quando quiser.

## Aba Canais
- Digite o `@` do canal ou o link `t.me/…` e clique em **Adicionar**.
- Cada canal mostra se está acessível (com o título) ou com erro.
- Ative/desative com o interruptor ou remova com **✕**. O monitor reinicia sozinho para aplicar a mudança.

## Aba Produtos
Clique no cartão **＋** para cadastrar, ou em **Editar** / **Excluir** num produto existente.

Campos:
- **Nome** — como o produto aparece nas ofertas e no aviso.
- **Palavras obrigatórias** — separadas por vírgula; todas precisam aparecer. Use `/` para alternativas. Ex.: `iphone 15/iphone15, 128gb`.
- **Palavras proibidas** — qualquer uma descarta a mensagem. Ex.: `capa, película, pro, plus`.
- **Preço máximo** — opcional.

No cartão de cada produto há um interruptor para ativar/desativar.

**Exemplos (recomendado):**
- **＋ Deve avisar** / **＋ Não deve avisar** — cole mensagens reais. Cada exemplo mostra na hora se as regras acertam.
- **🔎 Procurar nos canais** — busca mensagens reais nos canais monitorados (monitor precisa estar ligado) para adicionar como exemplo.
- **✨ Sugerir regras pelos exemplos** — preenche as palavras obrigatórias e sugere proibidas a partir dos exemplos.

O cartão de cada produto avisa quando algum exemplo não bate com as regras.

## Aba Ofertas
- **Indicadores**: total, notificadas, ignoradas, produtos e canais ativos.
- **Filtros**: busca por texto, ordenação (*Mais recentes* / *Menor preço*) e chips por produto.
- **Variação de preço**: gráfico de 1d, 3d, 7d, 15d ou 30d. Com um produto, mostra último, menor, maior e variação; com vários, uma linha por produto. Toque/passe o mouse para ver cada ponto; há também uma tabela com os valores.
- Em cada oferta:
  - **Enviar ao Telegram** — reenvia o aviso para o seu bot.
  - **Ignorar** — arquiva a oferta. Mensagens muito parecidas (≥ 90%) do mesmo produto serão arquivadas sozinhas no futuro.
  - **Restaurar** — (em *Ver ignoradas*) devolve a oferta à lista.
- **Ver ignoradas (N)** — mostra/esconde as ofertas arquivadas, com a etiqueta *manual* ou *automática*.
- **Buscar no histórico** — escolhe 1, 3, 7, 15 ou 30 dias e procura ofertas já publicadas, **sem** notificar. Mostra o progresso por canal.
- **Limpar** — apaga toda a lista de ofertas (inclusive as ignoradas).

## Testar se uma mensagem seria avisada
Use os **exemplos** no cadastro do produto: cada mensagem colada mostra na hora se corresponde e o motivo (*corresponde*, *falta "x"*, *contém "y"*, *preço acima de…*). Para integrações, a rota `POST /api/test` devolve a análise completa (produtos, preço e link) de qualquer texto.

> O README ainda cita um botão "Testar filtro"; na versão atual do painel esse teste é feito pelos exemplos do produto.

## Dicas
- Comece com regras mais amplas e use os exemplos "Não deve avisar" para cortar acessórios.
- Depois de criar um produto novo, rode a **Busca no histórico** para ver ofertas recentes.
- Se você ignorar uma oferta repetida, o Radar aprende a arquivar as próximas iguais.
