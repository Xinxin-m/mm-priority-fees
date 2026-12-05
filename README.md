# BTC Priority Fees

Explore 191 Hyperliquid BTC perpetual wallets from the October 29, 2026 priority-fee sample, collected between 20:00 and 20:30 UTC. Find a wallet by address or estimated priority fee, then compare its quote style, signed BTC and USD inventory, and order placement by distance from the market.

The fee estimates are implied by the bids in the sample. The wallet cards show the date and coverage of each underlying dataset. Lifetime inventory is shown at one-minute resolution. The fee window draws every order the wallet placed from 20:00 to 20:30 as a price segment (blue buys, pink sells, brighter with a priority bid), with fills marked, the best bid, best ask and mid, and exact inventory steps beneath. Order size and resting time are shown as empirical percentile ranges for orders that rested for at least one second, using June 2026 and a separate October 29 half-hour cohort.

Open `index.html` to browse the wallets and their profiles; each profile loads its data from `wallets/` on demand, and the old `wallet-cards-lifespan.html` links redirect there. `priority-fee-research.html` holds the inventory and flow study. Everything runs in the browser without a backend.
