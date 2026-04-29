# NFT Marketplace Frontend

This repository contains the React frontend for an NFT marketplace experience. It supports asset browsing, asset detail views, creator profiles, asset creation, IPFS metadata uploads, MetaMask connection, and Web3 contract interactions.

## Status

Prototype / frontend application.

The paired backend and smart-contract deployment history should be reviewed before public promotion. This repository passed the current redacted full-history secret scan, and the tracked `.env` file has been replaced with `.env.example`.

## Features

- Browse marketplace assets and asset detail pages.
- Create an asset with metadata, traits, levels, stats, and unlockable content fields.
- Upload asset metadata to IPFS.
- Connect to MetaMask through the browser Ethereum provider.
- Read deployed contract artifacts from `src/contracts`.
- Support profile, settings, leaderboard, edit asset, and price-setting routes.

## Tech Stack

- React 17
- Create React App
- React Router
- Web3.js
- IPFS HTTP client
- Axios
- Tailwind CSS
- Semantic UI React

## Configuration

Copy `.env.example` to `.env` and set environment-specific values:

```bash
cp .env.example .env
```

```text
REACT_APP_SERVER=https://example.com/api
REACT_APP_ASSET_ADDRESS=0x0000000000000000000000000000000000000000
REACT_APP_ASSET_API=https://example.com/api/assets/
```

Do not commit `.env`.

## Getting Started

```bash
npm install
npm start
```

The development server runs at `http://localhost:3000` by default.

## Project Structure

```text
.
|-- public/
|-- src/
|   |-- App.js
|   |-- Components/
|   |-- CSS/
|   |-- Images/
|   |-- Mock_Api/
|   |-- contracts/
|   `-- index.js
|-- .env.example
|-- package.json
`-- README.md
```

## Documentation

- `docs/overview.md` - project context and scope
- `docs/architecture.md` - frontend, IPFS, backend, and wallet flow
- `docs/product.md` - product journeys and constraints
- `docs/decisions.md` - technical decisions and tradeoffs
- `docs/operations.md` - setup and maintenance notes
- `SECURITY.md` - security notes

## Known Limitations

- The backend and contract deployment are external dependencies.
- The contract artifact network ID is currently oriented around Polygon Mumbai-style development (`80001`).
- Several flows still rely on prototype-era assumptions and should be hardened before production use.
- Marketplace, bidding, and ownership state must be validated by backend and contract sources of truth.

## License

No license file is currently included. Treat reuse as restricted until a license is added.
