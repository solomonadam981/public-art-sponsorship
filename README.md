
A minimal on-chain program to coordinate funding for local public art. Sponsors contribute toward specific projects, receive on-chain sponsorship tokens reflecting their share, and can burn tokens to cast verified impact attestations once installations are complete. The design avoids traits and cross-contract calls to keep the system simple and auditable.

## Goals
- Track proposed art projects with a funding target, artist address, and basic metadata.
- Let anyone sponsor a project using integer “units” recorded on-chain (no STX escrow in this version).
- Mint a simple fungible-like token inside the same contract to represent a sponsor’s share per project cycle.
- Allow the admin to mark progress, publish updates, and finalize projects.
- Let sponsors burn tokens to register an impact vote, creating an on-chain trail of community feedback.

## Non-goals (for simplicity)
- No STX transfers or external tokens. All accounting is internal.
- No traits, NFT standards, or cross-contract calls.
- No off-chain file storage—metadata uses bounded buffers.

## Actors
- Admin: the contract deployer (can add projects, finalize, and moderate updates).
- Artist: a principal associated with a project (receives credit in metadata).
- Sponsor: any principal that pledges funding units and receives sponsorship tokens.

## Data model (high level)
- projects: id → { title, location, goal-units, artist, start-height, end-height, raised-units, active, finalized }
- sponsorships: (project-id, sponsor) → { units, attested? }
- token-ledger: sponsor → balance (fungible-like points minted when sponsoring)
- updates: update-id → { project-id, when, note }
- metrics: (project-id, key) → value

## Core flows
1) Admin creates a project with a goal and metadata.
2) Anyone sponsors with integer units; units increase both project’s raised-units and the sponsor’s token balance.
3) Admin posts updates and simple metric counters (e.g., "visits", "photos") to provide transparent progress.
4) Admin finalizes a project when complete.
5) Sponsors optionally burn tokens to attest impact; these votes are counted per project.

## Safety and constraints
- All buffers have conservative length limits.
- Admin-only actions are enforced by checks.
- Arithmetic is checked using match/unwrap-or-return patterns where relevant.

## Development
- Create the contract: `clarinet contract new art-sponsorship`
- Type-check: `clarinet check`
- Run tests (once added): `npm test` or `clarinet test`

## Notes
This reference keeps the mechanics straightforward so it’s easier to audit and extend. You can later add escrowed STX flows, milestone payouts, or more sophisticated voting without changing the basic records structure.
