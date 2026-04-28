# Operations

## Local Development

```bash
cp .env.example .env
npm install
npm start
```

## Build

```bash
npm run build
```

## Required External Services

- Marketplace API compatible with the frontend's Axios calls.
- IPFS endpoint used by `ipfs-http-client`.
- Browser wallet such as MetaMask.
- Deployed NFT contract matching the bundled artifact network configuration.

## Maintenance Notes

- Do not commit `.env`.
- Keep contract artifacts in sync with deployed contracts.
- Verify network ID and contract address before demoing wallet flows.
- Re-run secret scanning before promoting the repository.

## Troubleshooting

- Missing assets: verify API base URL and mock/API selection.
- Wallet errors: confirm MetaMask is installed, unlocked, and on the expected network.
- IPFS upload errors: check IPFS HTTP client compatibility and endpoint availability.
- Contract errors: confirm artifact network ID and address.
