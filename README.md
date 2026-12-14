# PreQuit Web

PreQuit Web is the browser client for PreQuit, a social app built around shared interests. It combines personalized feeds, topic and people search, and real-time conversations between mutual followers.

![The PreQuit For You feed showing ranked posts and recommendation reasons](docs/screenshots/feed.png)

*For You feed with sample data.* [More screenshots](docs/screenshots)

## Features

- **Discovery** — Browse For You, Explore, and Trending. Recommended posts can explain why they appeared.
- **Publishing** — Share posts with media, join discussions, and save posts for later.
- **Social** — Find people, manage follow requests and profile visibility, and message mutual followers.

## Local development

Requires **Node.js 22.11+** and a running PreQuit backend.

```sh
npm ci
cp .env.example .env.local
npm run dev
```

Open [localhost:3000](http://localhost:3000). The example configuration points to the API at `http://localhost:4000/api/v1`. If your API runs elsewhere, update `NEXT_PUBLIC_API_ORIGIN` and `NEXT_PUBLIC_API_BASE_URL` in `.env.local`. Allow the frontend origin in the backend’s `HTTP_CORS_ORIGINS` when using separate origins.

See the [setup guide](docs/setup.md) for the full configuration and instructions for running the backend with in-memory storage.

| Command | Purpose |
| --- | --- |
| `npm run typecheck` | Check TypeScript types |
| `npm run build` | Build for production |

The [Dockerfile](Dockerfile) packages the Next.js standalone server.

## Architecture

Next.js App Router handles routing and layouts. The frontend uses React, TypeScript, and Tailwind CSS, with TanStack Query for server state, Axios for HTTP, and Socket.IO for live messaging.

- [Architecture](docs/architecture.md)
- [API contract](docs/api-contract.md)
- [Design system](docs/design-system.md)

## License

Original source code and documentation are licensed under the [MIT License](LICENSE). Third-party assets retain their own terms. The bundled Arexa Demo font is supplied for personal use under [Nirmana Visual’s terms](https://nirmanavisual.com/license/).
