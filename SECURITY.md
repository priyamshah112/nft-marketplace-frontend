# Security

## Supported Use

This repository is a frontend prototype. It should not be treated as a complete secure marketplace without backend, contract, wallet, and operational review.

## Secrets

- Runtime configuration belongs in `.env`.
- Commit `.env.example`, not `.env`.
- Do not commit private keys, seed phrases, API tokens, admin endpoints, or production service credentials.

## Web3 Risk Notes

- Users must explicitly approve wallet transactions.
- Contract addresses and network IDs must be verified before use.
- Backend marketplace records should not be treated as ownership truth unless reconciled with contract state.

## Reporting

Report security issues privately to the repository owner rather than opening a public issue with sensitive details.
