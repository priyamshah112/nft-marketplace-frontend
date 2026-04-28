# Decisions

## Frontend coordinates multiple external systems

The React application is responsible for coordinating backend API calls, wallet access, IPFS metadata, and Web3 contract interaction. This keeps the prototype visible and easy to inspect, but production systems should isolate critical trust decisions.

## IPFS for asset metadata

Asset metadata is uploaded to IPFS so token metadata can reference decentralized content addresses rather than only backend-hosted media.

## Contract artifacts bundled with the frontend

The app reads contract ABIs and network data from `src/contracts`. This makes local experimentation easy, but production deployments should version and validate artifacts carefully.

## Environment file hygiene

The tracked `.env` file was removed and replaced with `.env.example`. Runtime endpoints and addresses should stay local or deployment-specific.
