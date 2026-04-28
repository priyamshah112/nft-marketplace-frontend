# Product

## Product Goal

Provide a marketplace surface where creators can list digital assets and collectors can browse, inspect, and interact with them through wallet-connected flows.

## Primary Journeys

### Creator creates an asset

1. Creator connects MetaMask.
2. Creator uploads media and enters metadata.
3. Frontend stores metadata on IPFS.
4. Frontend records the asset with backend APIs and, where enabled, contract state.
5. Creator lands on profile or asset management.

### Collector browses assets

1. Collector opens the marketplace.
2. Collector browses asset cards and categories.
3. Collector opens an asset detail page.
4. Collector reviews price, history, and ownership-related information.

### Operator validates marketplace activity

1. Operator reviews leaderboard and profile behavior.
2. Operator checks whether API and contract state align.

## Constraints

- Wallet actions must be explicit and reversible where possible.
- Backend and contract state can diverge unless reconciliation is designed.
- NFT metadata should be immutable or versioned once referenced by a token.
- Public endpoints and contract addresses should be environment-specific.

## Roadmap Ideas

- Move all network configuration into typed environment configuration.
- Add wallet state, network mismatch, and transaction status UX.
- Add contract/source verification and deployment documentation.
- Add tests around asset creation, profile, and browse flows.
- Add marketplace moderation and abuse controls before production use.
