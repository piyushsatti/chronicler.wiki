# operations

Operations builds and ships every part of Chronicler. Releases run only through GitHub Actions.

## What it does

- A CalVer tag on `main` starts a production release.
- The api and bot run as Docker containers on one DigitalOcean VM, reached only through a Cloudflare Tunnel. The VM has no open inbound ports.
- The database is DigitalOcean Managed PostgreSQL. It is backed up before each migration.
- The web app is built and deployed to Vercel after the backend passes its health check.
- If a deploy fails after it starts, the workflow rolls back to the previous images.

## Where the code is

`deploy/` and `.github/workflows/`.

## Diagrams

The production deployment. The VM runs the API (with its background worker in the same process), the bot and `cloudflared` from `deploy/compose.production.yaml`; production uses hosted PostgreSQL (`local_database: false`), so the `local-db` profile stays off.

```mermaid
C4Container
  title Production deployment
  Person(member, "Member", "Browser")
  System_Ext(discordgw, "Discord", "Gateway and REST")
  System_Ext(actions, "GitHub Actions", "deploy-production.yml calls deploy-release.yml")
  Container(vercel, "Web frontend", "Vercel", "Static build of apps/web; rewrites /v1, /auth/discord and /health to the API")
  System_Boundary(vm, "Production VM") {
    Container(runner, "Self-hosted runner", "GitHub Actions runner", "Label chronicler-production")
    Container(cloudflared, "chronicler-cloudflared", "cloudflare/cloudflared", "Tunnel profile")
    Container(api, "chronicler-api", "Go", "HTTP API on 8080, background worker in-process")
    Container(bot, "chronicler-discord-bot", "discord.js")
  }
  System_Ext(tunnel, "Cloudflare Tunnel", "Publishes the API host")
  ContainerDb(pg, "Managed PostgreSQL", "DigitalOcean", "DATABASE_URL, sslmode=require")
  Rel(member, vercel, "HTTPS")
  Rel(vercel, tunnel, "Rewrites API paths")
  Rel(tunnel, cloudflared, "Tunnel")
  Rel(cloudflared, api, "http://chronicler-api:8080")
  Rel(bot, discordgw, "Gateway")
  Rel(bot, api, "Observations, heartbeats, questions")
  Rel(api, pg, "SQL")
  Rel(actions, runner, "backend job")
  Rel(actions, vercel, "frontend job: vercel deploy --prebuilt")
```

One production release, as `deploy-release.yml` runs it after a CalVer tag push. A failure or cancellation after deploy starts rolls back to the image IDs recorded before the build.

```mermaid
sequenceDiagram
  actor User as The user
  participant GH as GitHub Actions
  participant Admit as admit job
  participant Backend as backend job (self-hosted runner)
  participant DB as Managed PostgreSQL
  participant Frontend as frontend job
  participant Vercel
  User->>GH: Push tag YYYY.MM.DD[.N]
  GH->>Admit: deploy-production.yml calls deploy-release.yml
  Admit->>Admit: Validate tag pattern
  Admit->>Admit: Require tagged commit on main
  GH->>Backend: production environment
  Backend->>Backend: Write environment file
  Backend->>Backend: Build images (chronicler-api, chronicler-discord-bot)
  Backend->>Backend: Record rollback target (current image IDs)
  Backend->>DB: Back up hosted database (scripts/backup-db)
  Backend->>DB: Migrate (chronicler-api migrate)
  Backend->>Backend: Start services (compose up --wait)
  Backend->>Backend: Check public health (GET /health)
  alt success
    Backend->>Backend: Remove old release images
    GH->>Frontend: production environment
    Frontend->>Frontend: Validate credentials, pull project settings
    Frontend->>Frontend: Build, verify API routing in build output
    Frontend->>Vercel: Deploy prebuilt
  else failure or cancelled after deploy started
    Backend->>Backend: Roll back to previous images
  end
```

## More detail

The full page, with requirements and links to deeper pages, is [docs/systems/operations](https://github.com/piyushsatti/chronicler/blob/main/docs/systems/operations/README.md) in the repository.
