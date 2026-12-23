# AGENTS.md

Runs on Bare, not Node.js: use `bare-*` modules (except in `scripts/make.js`).

See [README.md](README.md) for the architecture and deployment instructions.

## Making it your app

- `package.json`: set your own `name`, `description`, `version` and `upgrade`
- App name (`productName` or `name`): use lowercase with dashes, or `pear-build` fails
- `pear.json`: set your own `publicKeys` and `namespace` before using multisig
- `test/index.js`: replace the placeholder test

## Adding code

- Worker args and IPC messages: keep in sync in `app.js` and `workers/main.js`
- Worker (`workers/main.js`): a thread, not a process. Add P2P code here, use its `store` and `swarm`
- Flags: declare in `bin.mjs`, unknown flags crash the app
- `require()`: fixed paths only, dynamic paths fail in builds
- Replication: off when updates are off, like in `npm start`. To always replicate, move `store.replicate()` out of the `updates` check and join your own topic

## Updates

- Only standalone builds update, not `npm start -- --updates`
- A release needs a higher `version`, also to roll back
- A running app can wait up to 1 hour, restart it to check now
- An update replaces the running binary, even in `out/make`

## Before finishing a task

1. Run `npm run lint` and `npm test`
2. Run `npm start`, check the app works, then stop it
3. Run `npm run make`, check the same with `./out/make/<name> --no-updates`
