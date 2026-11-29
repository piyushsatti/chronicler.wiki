# discord

The discord bot watches the community's Discord server and reports to the api. Nothing it sees is treated as the record.

## What it does

- It sends guild activity and a regular heartbeat to the api's ingest routes, using a shared ingest secret.
- When mentions are switched on, it passes questions to the api, polls for the answer and posts the reply.
- It has no database access and no slash commands. Quest announcements come from the api, not the bot.

## Where the code is

`apps/discord`, TypeScript with discord.js.

## Diagrams

The bot and what it talks to.

```mermaid
C4Container
  title discord
  System_Ext(gateway, "Discord", "Gateway and REST")
  System_Boundary(discordsys, "discord") {
    Container(bot, "chronicler-discord-bot", "discord.js, TypeScript", "apps/discord")
  }
  Container(api, "api", "Go")
  Rel(gateway, bot, "Gateway events (guilds, messages, reactions, voice states)")
  Rel(bot, gateway, "Replies to mention questions")
  Rel(bot, api, "POST /v1/ingest/discord-event, POST /v1/ingest/heartbeat (X-Ingest-Secret)")
  Rel(bot, api, "POST /v1/agent/questions, poll GET /v1/agent/questions/{id}")
```

## More detail

The full page, with requirements and links to deeper pages, is [docs/systems/discord](https://github.com/piyushsatti/chronicler/blob/main/docs/systems/discord/README.md) in the repository.
