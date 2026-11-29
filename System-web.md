# web

The web app is where members read and write the record. It is a static React app hosted on Vercel.

## What it does

- It fetches, caches and shows data from the api. It never decides permissions itself; it shows what the api allows.
- Vercel serves the built files and forwards `/v1`, `/auth/discord` and `/health` to the api, so the browser only ever talks to one origin.
- A mock mode (`VITE_API_MODE=mock`) runs the app against fake data with no api.

## Where the code is

`apps/web`, TypeScript, React and Vite, built with Bun.

## Diagrams

The web app is static files served by Vercel. Vercel rewrites API paths to the production host through the Cloudflare Tunnel and sends every other path to `index.html` (`apps/web/vercel.json`).

```mermaid
C4Container
  title web
  Person(user, "Member", "Uses the browser")
  System_Boundary(websys, "web") {
    Container(spa, "Single-page app", "React, Vite", "Built to dist and run in the browser")
    Container(vercel, "Vercel", "Static hosting", "Serves dist; rewrites /v1, /auth/discord and /health")
  }
  System_Ext(api, "api", "Go GraphQL and REST server")
  System_Ext(discord, "Discord", "OAuth2 sign-in")
  Rel(user, vercel, "HTTPS")
  Rel(vercel, spa, "index.html and assets")
  Rel(spa, vercel, "POST /v1/graphql, /v1/* REST, /auth/discord")
  Rel(vercel, api, "Rewrite to the production host")
  Rel(user, discord, "Authorizes sign-in")
```

Sequence and state diagrams for map activation are in [map-authoring](https://github.com/piyushsatti/chronicler/blob/main/docs/systems/web/map-authoring.md).

## More detail

The full page, with requirements and links to deeper pages, is [docs/systems/web](https://github.com/piyushsatti/chronicler/blob/main/docs/systems/web/README.md) in the repository.
