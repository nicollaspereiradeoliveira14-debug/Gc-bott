# GC BOT — Gamers Club

Primeira versão do bot em JavaScript (Node.js) com discord.js.

## Incluído nesta versão
- Comandos `/ping` e `/ajuda`
- Estrutura organizada para adicionar moderação, tickets, staff, campeonatos e logs
- Registro de comandos por servidor (guild)

## Requisitos
- Node.js 20.18.0 ou superior
- Uma aplicação/bot criado no Discord Developer Portal

## Configuração
1. Extraia o ZIP.
2. Instale o Node.js no computador.
3. Abra um terminal na pasta do projeto e execute: `npm install`
4. Duplique `.env.example`, renomeie a cópia para `.env` e preencha:
   - `DISCORD_TOKEN`: token do bot
   - `CLIENT_ID`: Application ID
   - `GUILD_ID`: ID do servidor GC
5. No Discord Developer Portal, em OAuth2 > URL Generator, marque `bot` e `applications.commands`. Para esta versão inicial, conceda permissões básicas de visualizar canais, enviar mensagens e incorporar links.
6. Use o link gerado para adicionar o bot ao servidor.
7. Execute `npm run deploy` para registrar os comandos.
8. Execute `npm start` para ligar o bot.

## Segurança
- Nunca compartilhe o token do bot.
- Não envie o arquivo `.env` para ninguém nem publique em repositórios.
- Se o token vazar, gere outro no Developer Portal.

## Próximas etapas
A próxima versão pode incluir tickets com botões, logs, moderação com permissões e sistema de inscrições em campeonatos. As permissões e os canais devem ser definidos com a equipe GC antes de ativar ações de moderação.
