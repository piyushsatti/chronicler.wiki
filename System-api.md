# api

The api is the Go server that holds the record. Everything else talks to it, and it talks to no other part of Chronicler.

## What it does

- It owns the PostgreSQL database: members, documents, quests, characters, maps, notifications.
- It decides who may see and change what. The sign-in token says who you are; what you may do is read from the database on every request.
- It serves GraphQL at `POST /v1/graphql` and a few REST routes under `/v1`.
- A background worker runs in the same process. It handles durable jobs, including quest announcements sent to Discord.
- It stores the questions the agent answers.

## Where the code is

`apps/api`, Go. The GraphQL schema lives in `packages/contracts`.

## Diagrams

The API's containers and who calls it. The background worker runs in the same process as the HTTP server (`workerrun.RunWithPool` in `cmd/api`); `cmd/worker` can also run it alone.

```mermaid
C4Container
  title api
  System_Ext(web, "web", "Browser app")
  System_Ext(bot, "discord", "chronicler bot")
  System_Ext(agent, "agent", "Worker and Archive")
  System_Boundary(apisys, "api") {
    Container(http, "HTTP server", "Go, net/http, gqlgen", "POST /v1/graphql, /v1/* REST, /auth/discord, /health")
    Container(worker, "Background worker", "Go", "Durable jobs, including Discord delivery")
    ContainerDb(pg, "PostgreSQL", "PostgreSQL 16", "Product data, ledgers, work table")
  }
  System_Ext(discord, "Discord", "OAuth2 and REST API v10")
  Rel(web, http, "GraphQL and REST, Bearer JWT")
  Rel(bot, http, "Ingest events and heartbeats, agent questions")
  Rel(agent, http, "Claim and complete questions; anonymous GraphQL")
  Rel(http, pg, "SQL")
  Rel(worker, pg, "Claims work")
  Rel(http, discord, "OAuth2 token and user lookup")
  Rel(worker, discord, "Announcement sync")
```

One GraphQL product request from the web app (`internal/platform/graphql`). Reads borrow their own connection per task; a command runs in one transaction through `uow.Runner.Do`, which commits on success and rolls back otherwise.

```mermaid
sequenceDiagram
  participant Web as web
  participant Auth as auth.Middleware
  participant GQL as GraphQL handler (gqlgen)
  participant Live as liveAuthority
  participant Res as Resolver and command
  participant UoW as uow.Runner.Do
  participant DB as PostgreSQL
  Web->>Auth: POST /v1/graphql, Authorization: Bearer JWT
  Auth->>GQL: request with claims
  GQL->>GQL: Depth, complexity and alias limits
  GQL->>Live: Resolve the member's current authority
  Live->>DB: Read roles and status
  GQL->>Res: Execute the operation
  alt mutation
    Res->>UoW: Do(command)
    UoW->>DB: Writes, history and work in one transaction
    UoW-->>Res: commit, or rollback on error
  else query
    Res->>DB: Reads, one connection per task
  end
  Res-->>GQL: Result or expected error value
  GQL-->>Web: data, or errors with a code extension
```

Document status. `documents.status` is `draft` or `published`; trash is `deleted_at`, and restoring keeps the status the document had.

```mermaid
stateDiagram-v2
  [*] --> draft: create
  draft --> published: publishDocument
  published --> draft: unpublishDocument
  draft --> trash: deleteDocument
  published --> trash: deleteDocument
  trash --> draft: restoreDocument (was draft)
  trash --> published: restoreDocument (was published)
```

Quest status (`quests.status`). `open` and `full` follow the filled slot count; `played` and `cancelled` come from `transitionQuestStatus`; only a `played` quest can be closed, through `closeQuest`.

```mermaid
stateDiagram-v2
  [*] --> open: create
  open --> full: filled_count reaches slots_max
  full --> open: filled_count drops below slots_max
  open --> played: transitionQuestStatus
  full --> played: transitionQuestStatus
  open --> cancelled: transitionQuestStatus
  full --> cancelled: transitionQuestStatus
  played --> closed: closeQuest
  closed --> [*]
  cancelled --> [*]
```

## More detail

The full page, with requirements and links to deeper pages, is [docs/systems/api](https://github.com/piyushsatti/chronicler/blob/main/docs/systems/api/README.md) in the repository.
