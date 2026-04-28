# Overview

The NFT Marketplace Frontend is a React application for creating, browsing, and managing NFT-style digital assets. It explores the user-facing side of a marketplace that connects web UI, wallet identity, IPFS metadata, backend APIs, and deployed smart contracts.

## Problem

NFT marketplaces require several systems to work together: asset metadata, wallet ownership, contract state, pricing, bidding, user profiles, and browsing. This repository focuses on the frontend orchestration layer.

## Users

- Creators listing digital assets.
- Collectors browsing and interacting with assets.
- Operators validating marketplace workflows.
- Developers studying Web3 frontend integration patterns.

## Scope

In scope:

- Marketplace navigation and asset views.
- Asset creation and IPFS metadata upload.
- MetaMask connection.
- Web3 contract reads and writes through bundled artifacts.
- Profile, settings, leaderboard, and price-setting screens.

Out of scope:

- Backend implementation.
- Smart-contract source and deployment pipeline.
- Custody, marketplace compliance, and production wallet risk controls.

## Outcome

The repository demonstrates how a Web3 marketplace frontend can coordinate UI state, backend APIs, wallet identity, and asset metadata.
