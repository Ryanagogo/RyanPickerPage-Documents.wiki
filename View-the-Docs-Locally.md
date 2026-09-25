# View the Docs Locally

From the project folder:

```bash
npm start
```

Then open [http://localhost:3000](http://localhost:3000). The dev server
hot-reloads, so any doc edits show up immediately.

In Claude Code, `/view-local-docs` does this for you — it starts the server (or
detects one already running) and gives you the link.

## Optional: preview the production build

```bash
npm run build
npm run serve
```

## Troubleshooting

If the dev server is showing stale content:

```bash
npm run clear
npm start
```
