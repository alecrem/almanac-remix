# Welcome to Remix!

- 📖 [Remix docs](https://remix.run/docs)

## Requirements

- Node.js 26.x
- pnpm 11, pinned in `package.json#packageManager` (Node 26 no longer bundles corepack: run `npm install -g corepack`, then `corepack enable`)

Dependency install scripts are disabled in `pnpm-workspace.yaml` because the app does not need them.

## Development

Install dependencies and run the dev server:

```shellscript
pnpm install
pnpm dev
```

## Deployment

First, build your app for production:

```sh
pnpm build
```

Then run the app in production mode:

```sh
pnpm start
```

Now you'll need to pick a host to deploy it to.

### DIY

If you're familiar with deploying Node applications, the built-in Remix app server is production-ready.

Make sure to deploy the output of `pnpm build`

- `build/server`
- `build/client`
