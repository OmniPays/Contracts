# Contributing to OmniPays Contracts

## Setup

1. Install Node.js 20, Yarn, and Rust with `wasm32-unknown-unknown` target.
2. Copy `.env.example` to `.env` and fill values for the target network.
3. Run `yarn install` and `npm run build`.

## Checks

- Rust: `cd contracts && make fmt && make build && make test`
- TypeScript: `npm run typecheck`

## Pull requests

- Keep changes focused and network-safe.
- Update `README.md`/`docs/` when public behavior or scripts change.
- Do not include secrets, private keys, or local `.env` values.

## Notes

- Deployment and manual test scripts submit real transactions. Confirm network/account before running.
- Do not commit secrets.
- Keep `public/*.contracts.json` as the published address source of truth.
