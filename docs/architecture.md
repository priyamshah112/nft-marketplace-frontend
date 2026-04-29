# Architecture

This frontend coordinates four external systems: a browser wallet, an API backend, IPFS, and deployed NFT contracts. React routes compose the marketplace screens, while service helpers encapsulate backend and Web3 calls.

## Components

- React routes: home, browse, profile, settings, asset, create asset, edit asset, set price, and leaderboard.
- API calls: Axios calls to marketplace backend endpoints.
- IPFS upload: asset files and metadata are uploaded through the IPFS HTTP client.
- Wallet integration: MetaMask account access through `window.ethereum`.
- Contract integration: Web3.js reads deployed contract artifacts from `src/contracts`.

```mermaid
flowchart LR
  User["Creator or collector"]
  UI["React marketplace UI"]
  Wallet["MetaMask / browser wallet"]
  API["Marketplace API"]
  IPFS["IPFS metadata storage"]
  Contract["NFT smart contract"]

  User --> UI
  UI --> Wallet
  UI --> API
  UI --> IPFS
  UI --> Contract
  Wallet --> Contract
  API --> UI
  IPFS --> UI
  Contract --> UI
```

## Asset Creation Sequence

```mermaid
sequenceDiagram
  participant Creator
  participant UI as React UI
  participant Wallet as MetaMask
  participant IPFS
  participant API as Marketplace API
  participant Chain as NFT Contract

  Creator->>UI: Enter asset details and upload media
  UI->>Wallet: Request account access
  Wallet-->>UI: Active account
  UI->>IPFS: Upload media and metadata
  IPFS-->>UI: Metadata URI
  UI->>Chain: Optional mint transaction
  Chain-->>UI: Token id or transaction result
  UI->>API: Persist marketplace asset record
  API-->>UI: Save status
  UI-->>Creator: Redirect to profile
```

## Data Flow

1. The user connects a wallet.
2. The UI collects asset attributes and uploads metadata to IPFS.
3. Contract calls can mint or read token data.
4. Backend APIs store marketplace-specific records and profile data.

## Integration Boundaries

- Contract artifacts must match the deployed network and address.
- API base URLs belong in `.env`, not source control.
- Wallet and chain errors need user-safe handling before production use.
