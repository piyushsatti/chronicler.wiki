# Architecture

Chronicler is one API, one web app, one Discord bot and one agent, around one PostgreSQL database. There is no service mesh and no message broker.

## Context

Who uses Chronicler and what it relies on outside itself.

```mermaid
C4Context
  title Chronicler
  Person(member, "Member", "A player or game master in the community")
  System(chronicler, "Chronicler", "Characters, quests, documents and maps")
  System_Ext(discord, "Discord", "Sign-in, the community server, announcements")
  System_Ext(ddb, "D&D Beyond", "Character sheets")
  System_Ext(litellm, "LiteLLM", "Model gateway for the agent")
  Rel(member, chronicler, "Reads and writes the record")
  Rel(member, discord, "Chats, mentions the bot")
  Rel(chronicler, discord, "OAuth sign-in, announcements, activity")
  Rel(chronicler, ddb, "Imports character snapshots")
  Rel(chronicler, litellm, "Chat and embeddings")
```

## Containers

The parts inside Chronicler. The web app, bot and agent all depend on the api and never on each other.

```mermaid
C4Container
  title Chronicler containers
  Person(member, "Member", "Browser and Discord")
  System_Boundary(c, "Chronicler") {
    Container(web, "web", "React, Vite on Vercel", "The website")
    Container(api, "api", "Go", "GraphQL and REST; background worker in the same process")
    ContainerDb(pg, "PostgreSQL", "DigitalOcean Managed PostgreSQL", "The record")
    Container(bot, "discord", "discord.js", "Activity, heartbeats, mention questions")
    Container(agent, "agent", "Python", "Answers questions from public documents")
  }
  System_Ext(discord, "Discord", "Gateway, OAuth2, REST")
  System_Ext(litellm, "LiteLLM", "Model gateway")
  Rel(member, web, "HTTPS")
  Rel(web, api, "GraphQL and REST")
  Rel(api, pg, "SQL")
  Rel(bot, api, "Ingest and questions")
  Rel(agent, api, "Claims and completes questions")
  Rel(bot, discord, "Gateway")
  Rel(api, discord, "OAuth2, announcements")
  Rel(agent, litellm, "Chat and embeddings")
```

## Rules that shape it

- **The website is where things get written.** Discord notifies and observes.
- **The api decides permissions, live.** The sign-in token only says who you are; roles are read from the database each time.
- **Agent questions go over HTTP.** The bot submits and polls; the agent claims and completes. No queue broker sits in between.
- **Releases run only through GitHub Actions.** No one deploys from a laptop.

Each part's own diagrams are on its page: [api](System-api), [web](System-web), [discord](System-discord), [agent](System-agent), [operations](System-operations).
