## Pré-requisitos
- Python 3.10 ou superior.
- Uma conta do Telegram que consiga abrir os canais monitorados (recomenda-se uma conta secundária).
- **API ID** e **API Hash** em https://my.telegram.org.
- Um bot criado no `@BotFather`.

## 1. Rodar no computador (com painel)
```bash
pip install -r requirements.txt
python main.py
```
O painel abre em http://127.0.0.1:8080. Conclua a aba **Configuração** (API, login por código e bot) e clique em **Iniciar monitor**. Os dados ficam no `.env` (ignorado pelo git) e o banco em `data/offers.db`.

Alternativa pelo terminal:
- `python scripts/generate_session.py` — gera a `TG_SESSION`.
- `BOT_TOKEN=<token> python scripts/get_chat_id.py` — mostra o `BOT_CHAT_ID` (envie `/start` ao bot antes).

## 2. Rodar no Android 24 h (Termux)
Só funciona no Android; o iPhone não permite programas em segundo plano.

1. Instale **Termux** e **Termux:Boot**, ambos pelo **F-Droid**. Abra o Termux:Boot uma vez.
2. Copie a pasta do projeto para dentro do Termux (`~/`), incluindo `.env`, `.radar-config.key` e `data/offers.db` para aproveitar a configuração do PC:
   ```bash
   termux-setup-storage
   cp -r ~/storage/downloads/radar_promo ~/
   cd ~/radar_promo
   ```
3. Instale e ligue:
   ```bash
   bash termux/instalar.sh
   bash termux/iniciar.sh
   ```
4. Evite que o Android mate o processo: bateria **sem restrições** para o Termux, *Acquire wakelock* ativo, início automático (Xiaomi), tirar de *Apps em suspensão* (Samsung), celular no carregador e no Wi-Fi.

O que os scripts fazem:
- `instalar.sh` — instala Python e `cryptography` pelo `pkg` (binário pronto), instala as demais bibliotecas sem compilar extensões C e cria o atalho de início automático em `~/.termux/boot/radar.sh`.
- `iniciar.sh` — mantém o aparelho acordado (`termux-wake-lock`), reinicia o Radar **10 s** após qualquer queda e grava o log em `data/radar.log`, que é reduzido para 1 MB quando passa de 5 MB.

Para acessar o painel do celular pelo PC na mesma rede: antes de iniciar, `export HOST=0.0.0.0 DASHBOARD_PASSWORD=uma_senha_forte` e abra `http://IP-do-celular:8080`. O `iniciar.sh` mantém a chave do `.radar-config.key` para não perder os segredos já cifrados.

Para parar: `Ctrl+C` duas vezes no Termux, ou **Exit** na notificação.

## 3. Rodar na nuvem (Railway ou similar)
- O `Procfile` executa `web: python main.py`.
- Defina `HOST=0.0.0.0` e `DASHBOARD_PASSWORD` (obrigatória para alterar configurações remotamente). A `PORT` vem do ambiente.
- Monte um volume em `/data`: o banco vai para `/data/offers.db` e a chave para `/data/.radar-config.key`.
- As credenciais podem vir das variáveis de ambiente (veja `.env.example`) ou ser feitas pelo painel.

## Solução de problemas
| Sintoma | O que fazer |
|---|---|
| "Configuração incompleta: …" | Conclua os campos listados na aba Configuração. |
| "Sessão do Telegram inválida ou expirada" | Refaça o login por código. |
| Canal com "não encontrado ou inacessível" | Confira o nome e se a conta consegue abrir o canal. |
| "Não foi possível descriptografar a configuração" | A chave mudou. Restaure o `.radar-config.key` original ou defina a mesma `CONFIG_ENCRYPTION_KEY`/`DASHBOARD_PASSWORD`. |
| "Nenhuma conversa encontrada" ao vincular o bot | Abra o bot, envie `/start` e tente de novo. |
| Esqueceu a senha da aba Configuração | Pare o app e rode `python main.py --reset-senha`. |
