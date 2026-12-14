# PreQuit Web

PreQuit is a social app for finding posts and people through shared interests. The web client brings together a ranked feed, topic search, profiles, and direct messages between mutual follows.

## Screenshots

Captured from the running web app with sample accounts, posts, and messages.

### For You feed

![Desktop feed with navigation, For You, Explore and Trending tabs, and ranked posts](docs/screenshots/feed.png)

### Search and direct messages

| Search | Direct messages |
| --- | --- |
| [![Search results for a GRUB bootloader question](docs/screenshots/search.png)](docs/screenshots/search.png) | [![A direct message thread with the conversation list alongside it](docs/screenshots/messages.png)](docs/screenshots/messages.png) |

### Profile and mobile feed

[![A PreQuit profile with a bio, post counts, and published posts](docs/screenshots/profile.png)](docs/screenshots/profile.png)

<img src="docs/screenshots/feed-mobile.png" alt="Mobile feed with bottom navigation and ranked posts" width="300">

## What you can do

- Browse For You, Explore, and Trending feeds. Posts can show why they were recommended.
- Search by topic or question, and find people by name or handle.
- Create posts, upload media, comment, like, and save posts.
- Follow accounts, manage follow requests, and choose whether your profile is public or private.
- Message mutual follows in real time.

## Run locally

Use Node.js 22.11 or newer and a running PreQuit backend. The web client defaults to port 3000 and the API defaults to port 4000.

```sh
npm ci
cp .env.example .env.local
npm run dev
```

Open [localhost:3000](http://localhost:3000). For a backend on a separate origin, include the frontend origin in the backend’s `HTTP_CORS_ORIGINS`. See the [setup guide](docs/setup.md) for running the backend with in-memory storage.

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_API_ORIGIN` | Backend origin, such as `http://localhost:4000`. |
| `NEXT_PUBLIC_API_BASE_URL` | Optional API root override. Defaults to the backend origin followed by `/api/v1`. If you change the origin, update the explicit value in `.env.local` or remove that override. |
| `NEXT_PUBLIC_API_TIMEOUT_MS` | HTTP request timeout in milliseconds. Defaults to `15000`. |
| `NEXT_PUBLIC_REALTIME_URL` | Optional Socket.IO origin override. Defaults to the backend origin. |
| `NEXT_PUBLIC_GIPHY_API_KEY` | Optional public GIPHY key for the sign-in and sign-up title effect. |

Run `npm run typecheck` to check types and `npm run build` to create a production build. The included [Dockerfile](Dockerfile) packages the Next.js standalone server.

## Code and documentation

The client uses Next.js App Router, React, TypeScript, and Tailwind CSS. TanStack Query manages server state, Axios handles HTTP requests, and Socket.IO powers live chat.

| Path | What lives there |
| --- | --- |
| `app/` | Routes, layouts, and application providers |
| `src/presentation/` | Screens, components, hooks, and navigation |
| `src/application/` | Use cases |
| `src/domain/` | Entities and repository contracts |
| `src/data/` | API clients, repository implementations, mappings, and browser storage |

See the [documentation index](docs/README.md) for the architecture, API contract, and design system.

## License

The original PreQuit Web source code and documentation are available under the [MIT License](LICENSE). Third-party dependencies, fonts, artwork, and media retain their own terms. The bundled Arexa Demo font is supplied by Nirmana Visual for personal use. [Nirmana Visual licensing](https://nirmanavisual.com/license/)
