# agent

The agent answers questions about the campaign from its published documents.

## What it does

- A worker claims a question from the api, researches it and posts the answer back.
- Its only tools are search and read over the Archive, an index of public documents served over MCP. It has no web, shell or file access.
- Models are reached through a LiteLLM gateway.
- It holds no database credentials for the record; the Archive only reads a narrow view of public document ids.

## Where the code is

`apps/agent`, Python with uv.

## Diagrams

The agent's containers (`deploy/compose/agent-archive.yml`) and what they call.

```mermaid
C4Container
  title agent
  System_Ext(discord, "discord", "chronicler bot")
  Container(api, "api", "Go", "Question jobs at /v1/agent/questions; public GraphQL at /v1/graphql")
  System_Boundary(agentsys, "agent") {
    Container(worker, "agent", "Python", "chronicler.agent worker: claims, answers, completes question jobs")
    Container(archive, "archive", "Python, MCP", "chronicler.archive: search_documents and read_document at /mcp")
    ContainerDb(index, "Archive index", "LanceDB", "Local folder at LANCEDB_PATH")
  }
  ContainerDb(pg, "API PostgreSQL", "PostgreSQL", "View public.archive_documents_v1")
  System_Ext(litellm, "LiteLLM", "Model gateway")
  Rel(discord, api, "POST question, poll GET")
  Rel(worker, api, "claim, renew, retry, complete")
  Rel(worker, archive, "MCP search and read")
  Rel(worker, litellm, "chat")
  Rel(archive, litellm, "embed, optional rerank")
  Rel(archive, api, "anonymous GraphQL")
  Rel(archive, index, "Vector and full-text search")
  Rel(archive, pg, "Reads candidate document ids, ARCHIVE_DATABASE_URL")
```

One mention question, from Discord to the reply. Questions that admission routes to a fixed answer skip the Archive and LiteLLM.

```mermaid
sequenceDiagram
  participant Bot as discord bot
  participant API as api
  participant Worker as agent worker
  participant Archive as archive (MCP)
  participant LLM as LiteLLM
  Bot->>API: POST /v1/agent/questions
  Worker->>API: POST /v1/agent/questions/claim
  API-->>Worker: job and lease receipt
  Worker->>Worker: admit_question
  loop until read evidence answers or budget ends
    Worker->>LLM: chat with tools
    Worker->>Archive: search_documents / read_document
  end
  Worker->>API: POST /v1/agent/questions/{id}/renew (while working)
  Worker->>API: POST /v1/agent/questions/{id}/complete
  Bot->>API: GET /v1/agent/questions/{id}
  API-->>Bot: answer or failure
  Bot->>Bot: reply to the message
```

## More detail

The full page, with requirements and links to deeper pages, is [docs/systems/agent](https://github.com/piyushsatti/chronicler/blob/main/docs/systems/agent/README.md) in the repository.
