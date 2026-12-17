## Senha da aba Configuração
- Criada no primeiro acesso (mínimo 4 caracteres) e guardada como **hash PBKDF2-SHA256 com sal** (200 mil iterações) no banco.
- O desbloqueio dura **15 min** sem uso. Após 5 erros, novas tentativas esperam 30 s.
- Redefinição: `python main.py --reset-senha` (com o app parado).

## Segredos no `.env`
- `TG_API_HASH`, `TG_SESSION` e `BOT_TOKEN` são gravados **cifrados** (Fernet, prefixo `enc:v1:`).
- A chave vem, nesta ordem: `CONFIG_ENCRYPTION_KEY` → derivada de `DASHBOARD_PASSWORD` → arquivo local `.radar-config.key` (criado automaticamente, permissão 600).
- O `.env` só funciona junto com a mesma chave. Ao copiar o projeto, leve os dois.

## Acesso ao painel
- Por padrão o painel só escuta em `127.0.0.1` (só o próprio aparelho acessa).
- Para acesso pela rede, use `HOST=0.0.0.0` **com** `DASHBOARD_PASSWORD`. Sem senha, o acesso remoto é somente leitura.

## Boas práticas
- Nunca publique `.env`, `.radar-config.key`, `TG_SESSION`, `TG_API_HASH` ou `BOT_TOKEN`.
- A **StringSession** dá acesso à conta do Telegram: trate como senha.
- Use uma conta do Telegram secundária, dedicada ao monitoramento.
- O monitor só lê o que a conta já pode ver. Respeite os termos do Telegram e as regras de cada canal.
