# BRUH BROWSER

A static GitHub Pages interface paired with an authenticated Docker/Node service that launches Chromium and streams an interactive browser session.

## GitHub Pages UI

`index.html` is static and needs no build step. Publish the repository root using **Settings → Pages**. For this repository, the expected page origin is `https://7smhn6njfv-wq.github.io`.

## Run the Chromium backend

Docker and Docker Compose are required. Set a strong, unique token and start the service:

```sh
export BROWSER_TOKEN="$(openssl rand -hex 32)"
# Optional: set this to a comma-separated list of exact browser origins.
export ALLOWED_ORIGINS="https://7smhn6njfv-wq.github.io"
docker compose up --build -d
```

Open the Pages site, enter the backend URL (for local testing, `http://localhost:3000`) and the same token. Enter a public `https://` or `http://` address in the toolbar. Click the remote screen to send keyboard input; mouse, wheel, and navigation are supported. Only one browser session is allowed at a time. Disconnect or close the tab to stop Chromium.

For local development without Docker, install Node.js 20+, run `npm install`, install the matching Playwright Chromium with `npx playwright install chromium`, then launch with `BROWSER_TOKEN=... ALLOWED_ORIGINS=http://localhost:8000 npm start`. Serve `index.html` from a local static server on that allowed origin.

## Security and deployment

- `BROWSER_TOKEN` is required; the service refuses to start without it. Use a high-entropy secret and never commit it or share it in a URL.
- `ALLOWED_ORIGINS` is an exact comma-separated origin allowlist. Its default is this repository's GitHub Pages origin. Add your local development origin explicitly when needed.
- Terminate TLS in a trusted reverse proxy for remote use. Do not expose an unauthenticated or plain-HTTP public endpoint.
- Chromium runs inside the container as an unprivileged user. The Docker Compose setup drops Linux capabilities, makes the filesystem read-only, and gives Chromium a temporary filesystem.
- The backend rejects requests to localhost/private/reserved IP addresses, including DNS names resolving to them. This is defense in depth, not a substitute for network egress isolation; DNS can change between checks. Restrict container egress at the host/network layer and do not mount host files or Docker sockets.
- A session is interactive and can access public websites. Protect the token and backend as you would any remote browsing service.

The `healthz` endpoint is available at `/healthz`; it reports service health only and does not create a browser session.
