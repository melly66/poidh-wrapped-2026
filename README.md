# poidh Wrapped 2026

Your year in proofs. Type any wallet address or ENS name and get its 2026 on
[poidh](https://poidh.xyz): bounties posted and funded, claims submitted and
won, ETH put in and earned, an archetype, story slides, a monthly rhythm
chart, chain breakdown, standout proof, share cards sized for X (1200×675)
and Farcaster (1080×1080), and a two-wallet compare.

Built as an entry for [poidh bounty #1592](https://poidh.xyz/base/bounty/1592)
("Build poidh Wrapped 2026").

**Live app:** https://melly66.github.io/poidh-wrapped-2026/

## Run it

It's a single static file — no build step, no dependencies.

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

Or drop `index.html` + `og.svg` on any static host (GitHub Pages, Netlify,
Vercel, IPFS…). Deep links work: `?w=0x…` or `?w=name.eth`.

## How the data is pulled and counted

Everything runs client-side, read-only. No sign-up, no wallet connection,
nothing to sign, no server sees your query.

- **Source:** poidh's public JSON — `poidh.xyz/account/[address]/data` for
  the wallet, plus `poidh.xyz/[chain]/bounty/[id]/data` for the pot behind
  each winning claim. ENS names resolve via the public ensideas resolver
  (`api.ensideas.com`), with the address shown back for verification.
- **2026 only:** an item counts when it was created in 2026 (UTC), on
  Ethereum mainnet (1), Arbitrum (42161) or Base (8453).
- **Bounties created / funded** come from the account's relationship flags
  (`createdByProfile` / `fundedByProfile`) on each bounty.
- **ETH put in** is the exact BigInt sum of `contributionAmount` on ETH
  bounties that were not canceled (refunded money doesn't count), split into
  paid-out pots and pots still open.
- **ETH earned** is the gross pot behind each claim marked won in 2026,
  before poidh's 2.5% protocol fee — the same basis poidh's own profile
  totals use. If a pot can't be fetched, it's excluded and the wrap says so.
- **Win rate** counts decided claims only (won vs not selected); pending and
  canceled-bounty claims are excluded. **Streak** is the longest run of
  consecutive wins among decided claims, in date order.
- Non-ETH bounties (e.g. DEGEN) count toward activity stats but are never
  mixed into ETH totals.
- Wallets with no 2026 activity get a friendly empty state, not an error.

## Files

- `index.html` — the whole app (HTML/CSS/JS, no dependencies)
- `og.svg` — Open Graph image referencing bounty #1592

## License

MIT — see `LICENSE`.
