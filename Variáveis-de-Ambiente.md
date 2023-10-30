Para configurar o bot, você precisa preencher o arquivo `.env-template` com as seguintes variáveis:

- `DISCORD_BOT_SECRET`: O token do seu bot do Discord. Este é um segredo que o Discord usa para autenticar o seu bot. Você pode obter esse token no Portal de Desenvolvedores do Discord.
- `DB_NAME`: O nome do banco de dados SQLite que o bot usará para armazenar as atividades. Se essa variável não estiver definida, o bot usará `'default.db'` como o nome do banco de dados.
- `ROLE_ID`: O ID do cargo que tem permissão para fechar tickets no Discord.

Depois de preencher as variáveis, renomeie o arquivo para `.env`. Agora, seu bot está pronto para ser configurado!


