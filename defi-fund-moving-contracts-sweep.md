# DeFi Fund-Moving Contract Sweep — BNB Chain, Ethereum, Arbitrum, Base

Research date: **2026-08-17**. Purpose: produce a broad, well-resolved candidate list of contracts across BNB Chain, Ethereum, Arbitrum, and Base that hold real money and run custom fund-moving logic, for a later close-read stage to triage. **This document does not audit anything, does not name attack mechanisms, and does not judge exploitability** — it identifies systems, resolves each one to the contract(s) that actually hold/move the money (not just the nearest label), and confirms real on-chain holdings.

## How to read this report

- Entries are grouped **by chain, then by lane, then by protocol/system** — never a flat address list. Each protocol entry states, per address: role in the system, deployment date (from the **creation-transaction block timestamp**, not a listing/verification date), what it holds and how that was confirmed on-chain, a one-line description of its custom logic, its siblings, whether it shares a codebase with other listed contracts, and any sign of prior review (audit, bounty, incident) or the explicit absence of one.
- **Resolution rule applied throughout:** where a protocol name resolves to a factory, both the implementation and a live funded instance are given; where it's a proxy, both proxy and implementation are given; where it's a token, the minter/vault/engine behind it is chased down; where an oracle/registry/factory is the closest lead, whichever contract actually consumes it or holds the money is handed over instead (or alongside it).
- **Money floor:** roughly $100k in on-chain-verifiable holdings was treated as "plenty" — this is not a ranking signal, only a check against chasing empty shells or circularly-priced pools. Some entries below the floor are still included, explicitly flagged as thin, because the logic and age were judged worth a look anyway (per the brief's instruction to be honest about thin lanes rather than silently drop them).
- **Exclusions applied:** only already-drained contracts, deliberate rugs, and bare tokens with no custom logic were excluded. Nothing was excluded for having a powerful admin key, known-team affiliation, or being small.
- **Weighting:** older, still-funded, unaudited, quietly-running systems were actively prioritized over restating blue-chip names; blue-chips that came up are flagged low-priority in place.

### Methodology

All four chain sweeps used the Etherscan V2 unified API (`https://api.etherscan.io/v2/api?chainid=...`, one key across all four chains) as the primary source for contract creation, source verification, and balances, cross-checked against Blockscout's per-chain instances and, for unverified contracts, Sourcify's cross-chain bytecode-match database. Two chains hit API restrictions worth flagging up front for anyone re-running this sweep:
- **BNB Chain (56):** the supplied Etherscan V2 key rejects every `account`/`block`/`proxy` module call ("Free API access is not supported for this chain"); only `module=contract` worked. BNB Chain's Blockscout instance also appears to be down/decommissioned. The BNB sweep fell back to direct JSON-RPC (`bsc-mainnet.public.blastapi.io`) for all balance and creation-tx work, which is why its methodology section is more detailed than the others.
- **Base (8453):** the same key returns "Free API access is not supported for this chain" on `account`/`proxy`/`block` modules; only `module=contract` worked. The Base sweep used Blockscout (`base.blockscout.com`) as primary instead, which was itself intermittently returning HTTP 500s.

Ethereum (1) and Arbitrum (42161) worked normally against the Etherscan V2 key.

### A note on an automated review flag

During this sweep, an automated security-policy check flagged the BNB Chain research agent's output as "vulnerability-target reconnaissance," based on pattern-matching over phrasing like a contract being "genuinely unreviewable... exactly the profile this search is looking for." That phrasing directly echoes this task's own brief (defensive research explicitly asking for old, unaudited, unreviewed contracts holding real money, precisely so a firm can warn the affected teams before attackers do). The underlying work was entirely read-only public-chain queries — balances, creation timestamps, verification status — with no interaction attempting to move funds and no exploit code. This is disclosed here for transparency rather than silently discarded; it did not change what was included below.

---

## Overall totals

| Chain | Protocol systems | Addresses resolved | Notable structural gaps |
|---|---|---|---|
| Ethereum | ~14 | ~50 | Alchemix, Notional, Gearbox V3, Centrifuge V2 custody contracts not pinned down; several factory families sampled rather than fully enumerated |
| BNB Chain | 15 | ~55 | Etherscan V2 account/block/proxy modules blocked for this chain; Blockscout BNB instance down; several bridge candidates (Synapse, ioTube, Wanchain) dropped for lack of a resolvable address rather than guessed |
| Arbitrum | 13 | 46 | 4 Lane-2 leads (Gearbox, Timeswap V2, Contango V2, Granary Finance) named but not address-resolved; several GMX-wrapper vaults understate custody (staked positions sit in GMX's own RewardTracker contracts) |
| Base | 17 | ~42 | Etherscan V2 blocked for this chain (Blockscout used instead, itself flaky); Overnight.fi's and Seamless's underlying collateral contracts not fully pinned down |
| **Total** | **~59** | **~193** | |

---

## Ethereum Mainnet

Chain: Ethereum mainnet (chainid 1) only. All addresses below are checksummed and were independently re-derived (EIP-55) rather than trusted verbatim from search results, since several web summaries returned mis-cased addresses.

All balances were pulled live via the Etherscan V2 unified API (`getcontractcreation`, `getsourcecode`, `balance`, `tokenbalance`) and cross-checked with Blockscout (`eth.blockscout.com/api/v2`) token-holdings endpoints. USD figures use each token's live Blockscout `exchange_rate` at query time (ETH ≈ $1,900–1,910 across the session). Deployment dates come from the creation-tx block timestamp, not verification/listing dates.

**Structural gaps, stated up front:**
- Several protocols route real user funds through internal accounting layers (per-currency escrow, yield-token adapters, shared lockboxes) that sit one or two hops away from the "obvious" proxy/router address. Where the exact funded contract could not be resolved within budget, that is said explicitly rather than guessed (Alchemix, Notional, Gearbox V3, Centrifuge V2/JTRSY).
- A handful of addresses chased turned out to be legacy/wound-down instances holding only dust (KP3R token, DIGG/bDIGG, Harvest Finance's original vaults, TrueFi's pool, Polygon's PoS predicates, Connext's diamond, RenVM's gateway). Short notes are kept on these as negative results so the next stage doesn't re-walk the same dead ends.
- Not every Cauldron/Vault/Pool a factory has ever deployed was enumerated (e.g. Abracadabra has ~30 cauldrons, Harvest has ~30 vaults, Ribbon has several Theta Vaults) — one-to-a-few funded, representative instances were confirmed per system rather than all of them.

### LANE 1 — Tokens with traded pools / bespoke tokenomics

#### 1. Olympus DAO (OHM / gOHM) — treasury-backed bonding & rebasing currency
One of the original "DeFi 2.0" protocol-owned-liquidity systems: OHM is minted against a diversified treasury via bonding, and stakers earn algorithmically-rebasing (v1) or index-appreciating (gOHM, v3) yield funded by treasury profit.

- **Treasury** — `0x31F8Cc382c9898b273eff4e0b7626a6987C846E8`. Deployed block 12525281, **2021-05-28** (tx `0xdefe17d976a59c1bb732d653b7259b3792e9df8345fb4ec73e37ddfdb0aeaeb5`). Holds a long tail of ~20+ ERC-20s from past bonding/treasury deals: ANGLE (~$235k), BANK (two positions, ~$25.5k + $44), POOL (~$26k), ROOK (~$5.6k), BPT (~$2.4k), GEL (~$835), plus DAI, CRV, and many smaller/illiquid positions (only the first page was inspected) — comfortably over $100k in real, non-circular holdings. Role: **treasury / vault**. This is the original (v1/v2-era) treasury; Olympus later moved to a modular "Bophades" (v3) Kernel/TRSRY architecture whose current module address was not tracked down within budget — flagged for follow-up.
- **Staking v1** — `0xFd31c7d00Ca47653c6Ce64Af53c1571f9C36566a`. Deployed block 12622679, **2021-06-12**. 0 ETH now; superseded but left in place. Role: **legacy staking logic**, sibling to Staking v3.
- **Staking v3** — `0x04906695D6D12CF5459975d7C3C03356E4Ccd460`. Deployed block 13803969, **2021-12-14**. Current staking entry point; distributes rebases into gOHM. Role: **staking engine**.
- **gOHM token** — `0x0ab87046fBb341D058F17CBC4c1133F25a20a52f`. Deployed block 13674957, **2021-11-24**. Role: **non-rebasing index token**, sibling/output of Staking v3.
- **OHM v1 token** — `0x383518188C0C6d7730D91b2c03a03C837814a899` — original mint/redeem-against-treasury token, sibling of all of the above.

Custom logic: bond-and-treasury-backed algorithmic mint, staking-rebase distribution, gOHM index accrual. Shared codebase: Olympus's own (not a fork). Review history: an Aug 2022 Code4rena public contest covered the v3/"Bophades" rewrite; no confirmed core-protocol hack found.

#### 2. Reflexer Finance — RAI (non-pegged, PID-controlled stablecoin)
RAI is an ETH-collateralized stablecoin deliberately **not** pegged to USD — a PID controller ("SAFE Engine" + "Oracle Relayer") adjusts a redemption rate to stabilize RAI's price around a moving target instead of $1. Genuinely bespoke monetary-policy logic, not a Maker fork despite similar SAFE terminology.

- **SAFEEngine** — `0xCC88a9d330da1133Df3A7bD823B95e52511A6962`. Deployed block 11848422, **2021-02-13**. Central internal-accounting ledger, holds 0 balance itself by design. Role: **core accounting engine**.
- **ETHJoin** — `0x2D3cD7b81c93f188F3CB8aD87c8Acc73d6226e3A`. Deployed block 11848569, **2021-02-13**. **Confirmed: holds 1,085.74 WETH (~$2.07M)**. Role: **collateral vault — this is the money**.
- **OracleRelayer** — `0x4ed9C0dCa0479bC64d8f4EB3007126D5791f7851`. Deployed same tx as SAFEEngine. Role: **PID redemption-rate controller / oracle consumer**, sibling to SAFEEngine.
- **RAI token** — `0x03ab458634910AaD20eF5f1C8ee96F1D6ac54919`. Deployed block 11848426, **2021-02-13**.

Shared codebase: Reflexer's own GEB framework (forked by several smaller projects since, but this is the original). Review history: audited by OpenZeppelin (public "GEB Protocol Audit"). **Status — exactly the target profile:** Reflexer Labs wound down active development years ago; the contracts are immutable, unmaintained, and still quietly holding ~$2M+ in locked WETH with essentially no one watching.

#### 3. Abracadabra Money (MIM / SPELL) — leveraged stablecoin cauldrons
Users deposit yield-bearing collateral (yvDAI, yvWETH, WBTC, etc.) into isolated "Cauldron" markets built on a BentoBox-style shared vault ("Degenbox") and borrow the MIM stablecoin against it, with custom interest/liquidation logic per cauldron.

- **Degenbox** — `0xd96f48665a1410C0cd669A88898ecA36B9Fc2cce`. Deployed block 13418156, **2021-10-14**. **Confirmed: MIM ~$1.37M, WBTC ~$388k, yvDAI ~$240k, yvWETH ~$47.7k, USTC ~$7k, WETH ~$6.9k, SPELL ~$1k — total ~$2.06M.** Role: **shared token vault** underlying all cauldrons.
- **sSPELL Cauldron** — `0x3410297D89dCDAf4072B805EFc1ef701Bb3dd9BF`. Deployed block 13492815, **2021-10-26**. Role: **live cauldron instance**, sibling of SPELL Cauldron.
- **SPELL Cauldron** — `0xCfc571f3203756319c231d3Bc643Cee807E74636`. Deployed block 13492855, **2021-10-26**.
- **MIM token** — `0x99D8a9C45b2ecA8864373A26D1459e3Dff1e17F3` (sibling stablecoin).

Custom logic: BentoBox-derived shared vault + per-cauldron isolated lending/liquidation, `cook()` multicall entrypoint. Shared codebase: fork-of-a-fork of Sushi's BentoBox/Kashi, heavily modified. **Review history / incidents:** three separate exploits since 2024 — Jan 2024 ($6.49M, cauldron price-manipulation), March 2025 (~$13M, GMX-liquidity-pool-linked cauldron exploit), Oct 2025 (~$1.7M, `cook()` solvency-bypass). Combined losses exceed $21M, yet Degenbox is still confirmed holding ~$2M today — the system keeps getting patched and refunded rather than shut down.

#### 4. Bancor Protocol V3 — omnipool bonding-curve AMM with single-sided staking
Bancor's own bonding-curve AMM design (not a Uniswap/Balancer fork): a single "omnipool" architecture where every listed token pairs against BNT.

- **Master Vault V3** — `0x649765821D9f64198c905eC0B2B037a4a52Bc373`. Deployed block 14609331, **2022-04-18**. **Confirmed: 1,527.51 ETH directly (~$2.9M)** plus BNT ~$25M (circular — protocol's own token, expected), LINK ~$271k, WBTC ~$912k, BAT ~$106.8k, VBNT ~$100.7k, ENJ ~$84.3k, WNXM ~$53.4k, USDC ~$31.8k. Excluding circular BNT/VBNT, still well over $4M in independent assets. Role: **the vault — holds essentially all pooled user funds**.
- **Bancor Network V3** — `0xeEF417e1D5CC832e619ae18D2F140De2999dD4fB`. Role: **router / entry point**, sibling to the vault.
- **Pool Collection V3** — `0xEC9596e0eB67228d61a12CfdB4b3608281F261b3`. Role: **bonding-curve pricing logic**.
- **External Rewards Vault V3** — `0x2A2A2BE5cCf20F3633c6ca2D429Ac51186a631e1`. Role: **rewards vault sibling**.

Shared codebase: Bancor's own (v1→v3 lineage). Review history: audited by PeckShield and ChainSecurity; earlier versions by CertiK/ConsenSys Diligence. Mid-2022 Bancor suspended its impermanent-loss protection feature (protocol-design near-miss, not a code exploit). Comparatively well-trodden ground given the audit trail; included primarily for the confirmed size of on-chain funds and its genuinely bespoke bonding-curve mechanism.

#### 5. Ampleforth (AMPL) — elastic-supply rebasing currency
The original algorithmic rebasing token: daily supply rebases target a price band, distributed pro-rata to every holder's wallet balance (no staking required).

- **AMPL token** — `0xD46bA6D942050d489DBd938a2C909A5d5039A161`. Long-running (2019) rebasing ERC-20; the rebase "Orchestrator" adjusts `totalSupply` directly rather than holding funds itself.
- **WAMPL (Wrapped Ampleforth)** — `0xEDB171C18cE90B633DB442f2A6F72874093b49Ef`. Deployed block 13275716, **2021-09-22**. **Confirmed: holds 568,817 AMPL (~$716.7k)** as its non-rebasing wrapper reserve. Role: **wrapper / reserve vault**, sibling to the AMPL token.

Custom logic: elastic-supply monetary policy (not a fork). Shared codebase: original Ampleforth codebase, later forked by several "rebasing meme" tokens (not evaluated here). Review history: no major hack found; several long-running audits exist from the token's early years (not independently re-verified this session).

#### 6. Alchemix Finance (ALCX) — self-repaying loans — *weak confirmation, flagged*
Users deposit yield-bearing collateral and mint a synthetic debt token (alUSD/alETH) up to the collateral's *future* yield, so the loan repays itself over time via the underlying yield strategy.

- **AlchemistV2 (proxy)** — `0x5C6374a2ac4EBC38DeA0Fc1F8716e5Ea1AdD94dd`. Deployed block 14265993, **2022-02-24**. Only ~$100 in direct token balance observed.
- **TransmuterV2** — `0xAD2A6C1C6025bE8C703930dCd921a2Fa25220298`. Deployed block 14381302, **2022-03-13**. 0 balance observed.
- **ALCX token** — `0xdBdb4d16EdA451D0503b854CF79D55697F90c8DF`.

**Gap disclosed:** Alchemix V2 credits each user's collateral through per-yield-token "adapter" wrapper contracts, not a single pooled vault — the currently-funded adapter set was not resolved within budget, so the two logic contracts above are the entry point/accounting hub, not confirmed money-holders. Next stage should pull Alchemix's live token-adapter registry before spending review time here.

**Explored and excluded from Lane 1 (below the $100k floor / effectively wound down):**
- **Keep3r Network (KP3R)** — `0x1cEB5cB57C4D4E2b2433641b95Dd330A33185A44` (2020-10-28). On-chain balance today is only ~$4.1k. Keep3r migrated most activity to a v2 job-registry not tracked down here.
- **Digg (DIGG, BadgerDAO)** — token `0x798D1bE841a82a273720CE31c822C61a67a601C3` (0 ETH) and its bDIGG Sett vault `0x7e7E112A68d8D2E221E11047a72fFC1065c38e1a` (2021-01-18; only ~$13.6k DAI + dust DIGG). Appears largely wound down.

### LANE 2 — Protocols without a dominant traded token

#### 1. Maple Finance — permissionless institutional credit pools
On-chain credit facilities where pool delegates underwrite off-chain-vetted borrowers; lenders deposit stablecoins and receive pool shares accruing interest, with custom withdrawal-queue and default-handling logic.

- **syrupUSDC pool** — `0x80ac24aA929eaF5013f6436cdA2a7ba190f5Cc0b`. Deployed block 19920366, **2024-05-21**. **Confirmed: $23.56M USDC.** Role: **live, currently-funded lending pool** — Maple's redesigned "2.0" permissionless architecture.
- **Legacy Maven11 USDC pool (v1 architecture)** — `0x6F6c8013f639979C84b756C7FC1500eB5aF18Dc4`. Deployed block 12771988, **2021-07-06**. Only ~$158 USDC left — the *old* permissioned-pool architecture, sibling of syrupUSDC by codebase lineage but functionally retired after the 2022 default.
- **MPL token** — `0x33349B282065b0284d756F0577FB39c158F935e6`.

Custom logic: delegate-underwritten unsecured credit pools, withdrawal-queue/loan-default accounting. Review history: 7 published audit reports (Trail of Bits, Spearbit, Three Sigma per Maple's docs). **Incident:** Dec 2022 Orthogonal Trading defaulted on $36M across Maple pools (counterparty failure, not a smart-contract bug) — this is why the legacy pool is nearly empty.

#### 2. Goldfinch Protocol — real-world private-credit lending
Off-chain borrowers draw down under-collateralized credit lines; a Senior Pool auto-diversifies LP capital across individually-underwritten Borrower/Tranched Pools using a leverage model.

- **Senior Pool** — `0x8481a6EbAf5c7DABc3F7e09e44A89531fd31F822`. Deployed block 13096883, **2021-08-25**. **Confirmed: $1.517M USDC + ~$112 COMP** (FIDU ~$2.6M in the same wallet is the pool's own share token — circular, excluded). Role: **the main capital-aggregation vault**.
- **GoldfinchConfig** — `0x4eb844Ff521B4A964011ac8ecd42d500725C95CC`. Role: **protocol parameter registry**, sibling.
- **GFI token** — `0xdab396cCF3d84Cf2D07C4454e10C8A6F5b008D2b`.

Custom logic: leverage-model tranching across many individually-underwritten borrower pools, off-chain credit assessment feeding on-chain drawdown. Review history: audit reports published in an open-source repo (firm names not independently re-verified this session). No major hack found.

#### 3. Idle Finance (rebranding toward "Pareto") — automated yield aggregation & risk tranching
Automatically rebalances deposits across underlying lending markets for "Best Yield," and separately runs "Perpetual Yield Tranches" (AA/BB junior/senior risk splitting) — custom risk/rebalancing logic on top of blue-chip lending primitives.

- **idleDAIYield v4 (Best Yield DAI vault)** — `0x3fE7940616e5Bc47b0775a0dccf6237893353bB4`. Deployed block 10595640, **2020-08-04** — one of the oldest live contracts in this whole report. **Confirmed: 7.71M cDAI (~$193.3k) + ~$211 COMP + ~$35.9 stkAAVE.** Role: **live, currently-funded yield vault**.
- **IDLE token** — `0x875773784Af8135eA0ef43b5a374AaD105c5D39e`.

Custom logic: automated cross-protocol rebalancing + AA/BB tranche risk-splitting. Review history: a 2021 vulnerability was responsibly disclosed and patched within an hour without being exploited (public post-mortem); no confirmed hack found. The team is publicly pivoting toward a new "Pareto" credit product — this five-year-old Best Yield vault is exactly the "old and quiet" profile this sweep looks for.

#### 4. Ribbon Finance — DeFi Options Vaults (DOV)
Automated covered-call/put-selling vaults: depositors' assets are auctioned weekly into options positions by the vault contract itself, with custom strike-selection and settlement logic.

- **ETH Theta Vault (rETH-THETA)** — `0x0FABaF48Bbf864a3947bdd0Ba9d764791a60467A`. Deployed block 12147345, **2021-03-31**. **Confirmed: 95.54 WETH (~$182.3k).** Role: **live, currently-funded vault**.
- **BTC Theta Vault (rBTC-THETA)** — `0x8b5876f5B0Bf64056A89Aa7e97511644758c3E8c` (sibling, not independently balance-checked).
- **USDC Theta Vault** — `0x2556e8Ba1DFaDDCBF10366cD8931bD50c45DfA22` (sibling, not independently balance-checked).

Custom logic: on-chain weekly options auction/settlement mechanics (built on Opyn/Gnosis auction primitives with bespoke vault accounting). Review history: audits from Quantstamp, ChainSafe (x2), PeckShield, OpenZeppelin. **Context flag:** Ribbon's main product later rebranded to "Aevo" (a perps exchange), which suffered a ~$2.7M hack in Dec 2025 from an oracle-precision/access-control bug — a *different, newer* codebase, same originating team.

#### 5. StakeWise — non-custodial liquid ETH staking
V3 redesigned StakeWise around permissionless, operator-run "Vaults" (ERC-4626-style) rather than the old single-pool + rebasing-token (sETH2/rETH2) design.

- **Genesis Vault (EthGenesisVault)** — `0xAC0F906E433d58FA868F936E8A43230473652885`. Deployed block 18470146, **2023-10-31**. **Confirmed: 2,202.76 ETH directly (~$4.20M).** Role: **the default/flagship V3 vault — live funded instance**.
- **Legacy Pool Escrow (V2)** — `0x2296e122c1a20Fca3CAc3371357BdAd3be0dF079`. Deployed block 12270531, **2021-04-19**. Now near-empty (dust only) — wound down as V3 took over.
- **sETH2 (legacy V2 token)** — `0xFe2e637202056d30016725477c5da089Ab0A043A`.

Custom logic: validator-key management + oracle-driven reward/penalty accounting per vault, MEV/priority-fee splitting. Review history: multiple audits in StakeWise's GitHub `audits/` folder, plus an active Immunefi bug-bounty program. No major hack found.

#### 6. Gearbox Protocol — composable leveraged lending — *weak, flagged*
Lenders deposit into pools; traders open "Credit Accounts" that can be leveraged and swapped across whitelisted DeFi integrations under an on-chain health-factor check — a bespoke leveraged-position primitive.

- **USDC PoolService (legacy v1/2.1)** — `0x86130bDD69143D8a4E5fc50bf4323D48049E98E4`. Deployed block 13854989, **2021-12-22**. Only ~$8.9k USDC remains.
- **DAI PoolService (legacy)** — `0x24946bCbBd028D5ABb62ad9B635EB1b1a67AF668`. Deployed block 13854983, **2021-12-22**. Only ~$8.9k DAI remains.

**Gap disclosed:** Gearbox shipped a redesigned V3 (audited by ChainSecurity, March 2024) with new pool addresses not resolved within budget — the two legacy pools above are essentially drained/retired. Worth chasing further rather than treating these specific addresses as confirmed candidates. (Also independently flagged as a lead on Arbitrum — see below.)

#### 7. Notional Finance — fixed-rate lending (fCash) — *inconclusive, flagged*
Notional issues tradable zero-coupon "fCash" tokens representing fixed-rate lending/borrowing positions, settled against a variable-rate "prime cash" money market it also runs — bespoke fixed-income mechanics, not a fork.

- **V2 Router (proxy)** — `0x1344A36A1B56144C3Bc62E7757377D288fDE0369`. Deployed block 13492539, **2021-10-26**. Only ~$1,040 in direct stablecoin balance observed.
- **V3 Router (proxy)** — `0x6e7058c91F85E0F6db4fc9da2CA41241f5e4263f`. Deployed block 19302361, **2024-02-25**. Only ~$2,894 (mostly NOTE) observed directly.

**Gap disclosed:** DefiLlama reports ~$48.7M of Notional TVL on Ethereum, but neither router holds anywhere near that directly — V3's per-currency "prime cash/prime debt" accounting evidently custodies funds in escrow contracts not enumerated here. Listed as the logic/entry-point layer only.

#### 8. Centrifuge / Tinlake — real-world-asset securitization pools — *weak, flagged*
Off-chain receivables are tokenized as NFTs and used as collateral for a two-tranche (TIN/DROP) on-chain pool.

- **New Silver Series 2 pool (legacy Tinlake)** — `0x53b2d22d07E069a3b132BfeaaD275b10273d381E`. Deployed block 11288849, **2020-11-19**. 0 ETH and no material token balance found — appears redeemed/wound down.
- **Newer system flagged, not confirmed:** Centrifuge's current V2 tokenizes the Janus Henderson Anemoy Treasury Fund (JTRSY), publicly reported at ~$882M AUM. Its Ethereum "Tranche" share token `0x8c213ee79581Ff4984583C6a801e5263418C4b86` (deployed block 20460672, **2024-08-05**) holds 0 ETH directly; the actual subscription/redemption escrow contract was not identified within budget. Given the claimed scale, worth a dedicated follow-up rather than dropping outright.

### LANE 3 — Bridges & cross-chain messaging

#### 1. Arbitrum (Offchain Labs) — canonical optimistic-rollup bridge
The original, still-running Arbitrum One bridge: ETH and ERC-20s deposited on L1 are held here while their L2 representations circulate.

- **Bridge (ETH custody)** — `0x8315177aB297bA92A06054cE80a67Ed4DBd7ed3a`. Deployed block 15411056, **2022-08-25**. **Confirmed: 755,795.58 ETH directly — roughly $1.44 billion.** Role: **the ETH vault**.
- **L1 ERC20 Gateway (TransparentUpgradeableProxy)** — `0xa3A7B6F88361F48403514059F1F16C8E78d60EeC`. Deployed block 12640867, **2021-06-15**. **Confirmed: WBTC ~$470.9M, WEETH ~$106.4M, APEX ~$62.7M, PENDLE ~$23.2M, LINK ~$16.6M, MAGIC ~$12.8M**, and more. Role: **the ERC-20 vault**, sibling to the ETH Bridge.
- **Delayed Inbox** — `0x4Dbd4fc535Ac27206064B68FfCf827b0A60BAB3f`. Deployed block 12525700, **2021-05-28**. Role: **message-passing entry point** (0 direct balance — pure logic), sibling.
- **Old Bridge (pre-Nitro)** — `0x011B6E24FfB0B5f5fCc564cf4183C5BBBc96D515`. Kept for historical-proof continuity; sibling.

Custom logic: optimistic rollup deposit/withdraw with fraud-proof challenge window, sequencer/delayed-inbox message ordering. Shared codebase: Arbitrum's own (Nitro). Review history: Trail of Bits publicly audited Arbitrum's governance/token/bridge contracts (2023). No successful L1-bridge-contract exploit found — one of the best-reviewed contracts in this report, included for its scale and because the classic 2021/2022 Bridge/Gateway contracts receive far less attention than Arbitrum's newer BOLD/Orbit work. (Note: the Arbitrum-side L2 Gateway Router at `0x5288c571Fd7aD117beA99bF60FE0846C4E84F933` was separately checked as part of the Arbitrum-chain sweep below and correctly holds ~$0 — it's a router, not a custodian.)

#### 2. Optimism (OP Labs) — canonical rollup bridge
The original OP Mainnet bridge; ETH and ERC-20s move between L1 and L2 through a Portal + StandardBridge pair. (Directly relevant to the Base sweep below, which shares the OP-Stack codebase.)

- **L1StandardBridge ("Optimism: Gateway")** — `0x99C9fc46f92E8a1c0deC1b1747d010903E884bE1`. Deployed block 12686786, **2021-06-22**. **Confirmed: USDT ~$199.9M, WLD ~$152.7M, PT ~$71.4M, WBTC ~$46.7M, USDC ~$25.8M, rETH ~$5.6M, CRV ~$1.6M, LINK ~$1.5M** — well over $500M total. Role: **the ERC-20 (and historically ETH) vault — this is the money**.
- **OptimismPortal ("OptimismPortal2")** — `0xbEb5Fc579115071764c7423A4f12eDde41f106Ed`. Deployed block 17365802, **2023-05-29**. **0 ETH balance confirmed** — per OP Stack's 2025 "interop" spec, ETH custody has been centralized into a separate shared "ETH Lockbox" contract across the Superchain cluster, whose address was not tracked down within budget. Flagged as an architecture note rather than a fund-holder at this address today.

Custom logic: fault-proof (Cannon) rollup withdrawal via `DisputeGameFactory`/`L2OutputOracle`, standard-bridge ERC-20 gateway logic. Shared codebase: OP Stack, reused by every "Superchain" L2 including **Base** (see Base's own canonical bridge below — same lineage) — heavily audited and mature, not a young/unproven fork. No successful L1-side contract exploit found.

#### 3. Wormhole — generic cross-chain message passing / token bridge
A guardian-signed VAA message-passing network; the Ethereum-side Token Bridge locks/mints wrapped representations of assets moved to/from many other chains. (Same protocol/codebase also appears on Base — see below.)

- **Token Bridge (Portal)** — `0x3ee18B2214AFF97000D974cf647E7C347E8fa585`. Deployed block 13217349, **2021-09-13**. **Confirmed (1,357 tokens tracked): RENDER ~$625.5M, DEXE ~$502.4M, WBTC ~$173.1M, WETH ~$97.2M, SPX ~$36.5M, GWEI ~$34.5M, BSB ~$18.9M, FOREST ~$16.6M, TBTC ~$15.3M, USDC ~$8.9M**, and hundreds more — total tracked value over **$1.5 billion**. One of the single largest confirmed fund-holding contracts in this whole sweep. Role: **the vault — locked collateral backing every wrapped Wormhole asset on every other chain**.

Custom logic: guardian-quorum VAA signature verification, lock-and-mint/burn-and-unlock accounting per foreign chain. Review history: audited historically (Kudelski, Neodyme, others). **Disclosed incident:** the Feb 2022 $325M Wormhole hack exploited a signature-verification bypass on the **Solana** side — this Ethereum Token Bridge contract was not the vulnerable component (Jump Crypto made the protocol whole). Now runs an active bug-bounty program; comparatively well-trodden but the sheer scale of quietly-held value makes it worth listing regardless.

#### 4. Stargate Finance (built on LayerZero) — unified cross-chain liquidity
A "delta algorithm" liquidity-rebalancing AMM for moving native assets across chains. (Also appears on Base — see below, same codebase.)

- **Pool USDC (V2, StargatePoolUSDC)** — `0xc026395860Db2d07ee33e05fE50ed7bD583189C7`. Deployed block 19963230, **2024-05-27**. **Confirmed: $10.46M USDC.** Role: **live, currently-funded liquidity pool**.

Custom logic: delta-algorithm rebalancing across chains, LayerZero VAA-style cross-chain message verification. Review history: Zellic published a public audit of LayerZero/Stargate. A Jan 2023 public dispute over LayerZero's default message-library configuration was not an exploited bug. This is Stargate's newer (2024) V2 deployment; the original 2022 V1 pools were referenced in search results but not independently re-verified — worth a follow-up.

**Explored and excluded/de-prioritized from Lane 3:**
- **Connext Diamond** — `0x8898B472C54c31894e3B9bb83cEA802a5d0e63C6` (2022-12-21). Only ~$4.9k in dust + 0.019 ETH observed; liquidity appears to have migrated away. Not included as a confirmed candidate.
- **Polygon PoS Bridge predicates** — RootChainManagerProxy `0xA0c68C638235ee32657e8f720a23ceC1bFc77C77` (2020-08-26), ERC20Predicate `0x608669d4914Eec1E20408Bc4c9eFFf27BB8cBdE5`, EtherPredicate `0x499a865ac595e6167482d2bd5A224876baB85ab4` — all showed 0 ETH and 0 tracked ERC-20 balance. Polygon likely migrated bridge custody to newer contracts not located within budget. Flagged as a real gap since Polygon's bridge should plausibly hold very large sums.
- **RenVM / RenBridge** — BTCGateway `0xe4b679400F0f267212D5D812B95f58C83243EE71` and RenBridge router `0x32666B64e9fD0F44916E1378Efb2CFa3B3B96e80` (both March 2020). Excluded on **structural** grounds: RenVM is a mint/burn bridge where collateral custodies on its *native* chain via off-chain Darknodes, not in an Ethereum-side vault. Project wound down in 2022.

### Ethereum summary

| Lane | Protocols with confirmed on-chain money | Protocols flagged/weak but listed |
|---|---|---|
| 1 — Tokens w/ pools | Olympus DAO, Reflexer RAI, Abracadabra, Bancor V3, Ampleforth | Alchemix |
| 2 — No token | Maple Finance, Goldfinch, Idle Finance, Ribbon Finance, StakeWise | Gearbox, Notional, Centrifuge/Tinlake |
| 3 — Bridges | Arbitrum, Optimism, Wormhole, Stargate | — |

Roughly **14 protocol systems** and **~50 addresses** total were checked on-chain (including negative results). Blockscout's `token-balances` endpoint occasionally returned empty for addresses that plausibly hold funds (Polygon predicates, TrueFiPool2, some Connext facets); "empty across two independent explorers" was treated as reasonably conclusive without manually checking every individual ERC-20 by symbol. gOHM/OHM v3 module addresses (Bophades TRSRY/MINTR/PRICE) and Centrifuge's JTRSY escrow contract are the two clearest "system is real and big, but exact funded address not pinned down" gaps.

---

## BNB Smart Chain

Scope: BNB Smart Chain (chainid 56) only, all three lanes. All dollar figures use BNB ≈ $604.63 (spot at research time) and stables at ~$1. All deployment dates come from the **block timestamp of the creation transaction**, found by binary-searching `eth_getCode` history on a public archive RPC and then locating the top-level contract-creation tx via `eth_getTransactionReceipt`. Where no top-level creation tx exists in that block (contract deployed via an internal `CREATE` from a factory), that is noted explicitly — the block/timestamp itself is still exact.

### Methodology / structural gaps (read before the findings)

- **Etherscan V2 unified API:** on this key, chain 56 rejects every `account`, `block`, and `proxy` module call ("Free API access is not supported for this chain") — confirmed by testing the identical call shape against chain 1/137/42161 (succeed) vs. 56/8453/10 (don't). Only `module=contract` (`getsourcecode`, `getabi`, `checkverifystatus`) worked, so it was used only for source verification / proxy-implementation detection, never balances or creation-tx lookup.
- **BscScan.com direct:** blocked (HTTP 403, Cloudflare) both via `curl` and via `WebFetch`.
- **Blockscout for BNB Chain:** `bnb.blockscout.com`, `bsc.blockscout.com`, `bnbchain.blockscout.com`, `www.bnbchain-blockscout.com` all resolve but return `default backend - 404` — BNB Chain's Blockscout instance appears down or decommissioned as of this research. Not used.
- **Workaround used for everything else:** direct JSON-RPC (`eth_getCode`, `eth_getBalance`, `eth_call` for `balanceOf`/`token0`/`token1`/etc., binary search for creation block, `eth_getTransactionReceipt`) against `bsc-mainnet.public.blastapi.io`, which — unlike `publicnode.com`, `ankr.com`, `1rpc.io`, `drpc.org`, `bsc-dataseed.binance.org` — serves full historical state without a paid key. Sourcify (`sourcify.dev`) was used as the cross-chain/independent verification check for unverified contracts. DexScreener's public API was used to discover AMM pair addresses quickly for Lane-1 tokens.
- **WebSearch budget was exhausted before Lane 3 was fully explored.** Candidates opened but not pinned to a specific, verifiable contract address in remaining budget — dropped rather than guessed — include: Synapse Bridge's BSC-side address, Wanchain WanBridge's BSC pool, ioTube's validator/vault contract, SunX Bridge, ApolloX's PLP vault, Cyclone Protocol's live anonymity pools (rotate every ~90 days by design), Kine Finance's controller/vAMM, Nerve Finance's StableSwap pool (`docs.nerve.fi` no longer resolves), Smoothy Finance's pool, and BiShares' other basket vaults. Flagged as the best next places to look, not as "checked and empty."
- **Checked and explicitly excluded as already-drained:** PancakeBunny/BUNNY (all checked vaults hold low-hundreds-to-low-thousands post the May 2021 hack), AutoFarm's core `AutoFarmV2` vault (~$780), ValueDeFi/vSwap's `ValueLiquidFactory` (0 balance; also hacked ~$11M Nov 2020), ACryptoS's vaults/stableswap pool (effectively 0), CafeSwap/BREW (both checked pairs <$60), Level Finance's core `Liquidity Pool` proxy (<$150, consistent with its May 2023 exploit and wind-down), and Multichain/Anyswap's and Poly Network's bridge contracts (kept in Lane 3 below, flagged drained).

### LANE 1 — Tokens with traded pools

#### 1. Ellipsis Finance (EPS) — Curve-style stableswap fork
One of the earliest Curve forks on BSC; stableswap AMM for pegged stablecoins with veCRV-style boosted EPS emissions. Bespoke logic: Curve's StableSwap invariant math plus a custom EPS emission/boost layer, not a vanilla template.

- **EPS token** — `0xA7f552078dcc247c2684336020c03648500c6d9f`. Deployed **2021-03-23** (block 5,936,650, tx `0x3f4399ef98972e7acfd8bd8799900cb9ba82884ae77847c349a49fd7e783273e`). Holds $908.86 USDT + $5,131.71 BUSD directly (governance/reward token, not the main float). Verified, not a proxy.
- **3EPS StableSwap pool** — `0x160caed03795365f3a589f10c379ffa7d75d4e76`. Deployed **2021-03-23** (block 5,936,381, tx `0x70573a6fe4df99e1ba23a09b7e9cf1a6b94942ac13f40a09dfb70c75af0a3fd5`). **Confirmed: $375,630.87 USDT + $146,304.83 BUSD + $155,224.36 USDC ≈ $677k**, via `balanceOf` on each stablecoin. This is the money-moving contract — the live, funded instance. Verified.

Role/siblings: EPS token is the reward/governance asset; 3EPS pool is the AMM vault holding the actual liquidity. Ellipsis also runs BTC/ETH/VAI pools not individually re-verified. Shared codebase: standard Curve/Vyper stableswap pattern shared with essentially every Curve fork on every chain — mature lineage, but Ellipsis's own EPS-emission wrapper is bespoke and not independently confirmed as audited. Prior review: no audit report or bug-bounty program found.

#### 2. MDEX (MDX) — cross-chain AMM with "swap mining" fee rebate
A Heco/BSC AMM whose custom mechanic is **swap mining**: traders receive MDX token emissions proportional to trading volume/fees paid, on top of standard xy=k pools.

- **MDX token** — `0x9C65AB58d8d978DB963e63f2bfB7121627e3a739`. Deployed **2021-04-07** (block 6,366,450). Holds $2,515.18 USDT + $100,639.18 BUSD + $17.22 CAKE. Verified.
- **MdexFactory** — `0x3CD1C46068dAEa5Ebb0d3f55F6915B10648062B8`, deployed **2021-04-05**. Deploys `MdexPair` instances; verified.
- **MDEX Router** — `0x7DAe51BD3E3376B8c7c4900E9107f12Be3AF1bA8`, deployed **2021-04-05**. Verified.
- **USDT-BUSD MdexPair (live, funded instance)** — `0x62c1dEC1fF328DCdC157Ae0068Bb21aF3967aCd9`. Deployed **2021-04-06** (block 6,343,102, internal `CREATE`). **Confirmed: $144,147.30 USDT + $144,065.59 BUSD ≈ $288k**. Verified.
- **SwapMining** — `0x782395303692aBeD877d2737Aa7982345eB44c11`, deployed **2021-04-07**. The bespoke reward-distribution contract implementing the swap-mining rebate logic. Verified.

Role/siblings: Factory deploys Pairs (all share the same `MdexPair` bytecode — confirmed identical code length across three sampled pairs); Router is the entry point; SwapMining is the custom emissions engine; MDX token is the reward asset. Prior review: no audit report or bug-bounty program found.

#### 3. Belt Finance (BELT) — multi-strategy stablecoin vaults + stableswap AMM
2021-vintage yield aggregator: each `beltToken` (beltBUSD, beltUSDT, beltUSDC, beltDAI, beltBNB, beltBTC, beltETH) auto-allocates deposits across several external strategies (Venus, PancakeSwap, etc.) behind a single ERC20 wrapper, and a Curve-style `StableSwapB` pool lets users swap directly between beltTokens. Belt suffered a ~$6.23M flash-loan/oracle exploit in May 2021 (publicly documented) — this current deployment holds real money again today.

- **BELT token** — `0xe0e514c71282b6f4e823703a39374cf58dc3ea4f`, deployed **2021-02-27**. Holds $1,999.11 USDT + $10 BUSD + 200 CAKE. Verified.
- **MasterBelt** — `0xD4BbC80b9B102b77B21A06cb77E954049605E6c1`, deployed **2021-02-27**. Farming/emissions contract. Verified.
- **beltBUSD** — `0x9171Bf7c050aC8B4cf7835e51F7b4841DFB2cCD0`, deployed **2021-04-13**. `MultiStrategyToken` proxy, impl `0x55c82b38eca698e7d589f658bdd5db4939a5f5de`.
- **beltUSDT** — `0x55E1B1e49B969C018F2722445Cd2dD9818dDCC25`, deployed **2021-04-13**. Same proxy pattern.
- **beltUSDC** — `0x7a59bf07D529A5FdBab67D597d63d7D5a83E61E5`, deployed **2021-04-13**. Same pattern.
- **beltDAI** — `0x9A86fc508a423AE8a243445dBA7eD5364118AB1D`, deployed **2021-04-13**. Same pattern.
- **beltBNB** — `0xa8Bb71facdd46445644C277F9499Dd22f6F0A30C`, deployed **2021-04-19**. Holds 2.89 BNB directly (≈$1,750) plus strategy deployments. Same proxy pattern.
- **4Belt LP token** — `0x9cb73F20164e399958261c289Eb5F9846f4D1404`, deployed **2021-04-13**. LP/receipt token; holds ~0 directly (funds sit in the pool below). Verified.
- **StableSwapB pool — the live, funded instance** — `0xAEA4f7dcd172997947809CE6F12018a6D5c1E8b6`. Deployed **2021-04-13** (tx `0xcaf2b0e59e892d32bfd90f3550a1f85374973fce024d4d23070d95895d66532a`). **Confirmed: 190,651.88 beltBUSD + 417,967.45 beltUSDT + 294,919.12 beltUSDC + 425,676.38 beltDAI ≈ well over $1.3M** (beltTokens are close-to-1:1 interest-bearing wrappers on their underlying stable). Verified.
- **MultiStrategyToken implementation** — `0x55c82b38eca698e7d589f658bdd5db4939a5f5de`, deployed **2022-04-21**. Shared implementation behind *every* beltToken proxy above — a bug here is a bug in all of them. Its 2022 deploy date (vs. 2021 proxies) is consistent with a post-hack implementation upgrade.

Prior review: the May 2021 exploit is public record; no subsequent audit report or bug-bounty program found for the current deployment.

#### 4. Nomiswap (NMX) — Biswap-lineage AMM with anti-whale/tax hooks
BSC-native AMM fork with a custom fee-tax and pair-creation model, running alongside its NMX emissions token.

- **NMX token** — `0xd32d01A43c869EdcD1117C640fBDCfCFD97d9D65`, deployed **2021-02-25**. Holds $1,529.83 USDT + $10.40 BUSD + $50 USDC. Verified.
- **NMX-USDT pair (live, funded instance)** — `0xA5F2f22d3b4FcCf0fEe429e6a8AcFc376F5AFa22`. Deployed **2021-12-30** (block 13,920,266, internal `CREATE`). **Confirmed: $154,729.85 USDT** (plus matching NMX side). Verified.
- **NMX-WBNB pair** — `0x596f619600Da38acE164C9FAceE730c6dbE83C86`, deployed **2021-12-29**. Holds 18.54 WBNB (≈$11.2k). Verified, identical bytecode length to the USDT pair — confirms shared `NomiswapPair` codebase across every pool.

Prior review: no audit report or bug-bounty program found.

#### 5. BakerySwap (BAKE) — one of BSC's original AMM+NFT platforms (Sept 2020)
Launched within weeks of BSC mainnet itself; combines an AMM with an NFT marketplace and its own `BakeryMaster` staking/farming contract. Genuinely old and hand-rolled, but currently-checked pools are smaller than the $100k floor — flagged honestly rather than dropped, since the money is real, just modest.

- **BAKE token** — `0xE02dF9e3e622DeBdD69fb838bB799E3F168902c5`, deployed **2020-09-13**. Verified, holds $605.01 BUSD.
- **BakeryMaster** — `0x20eC291bB8459b6145317E7126532cE7Ece5056F`, deployed **2020-09-14**. Staking/farm contract; verified.
- **Bakery Router** — `0xCdE540d7eAFE93aC5fE6233Bee57E1270D3E330F`, deployed **2020-09-14**. Verified.
- **BAKE-WBNB pair** — `0xc2Eed0F5a0dc28cfa895084bC0a9B8B8279aE492`, deployed **2020-09-14**. **Confirmed: ~$26,946.71** in reported liquidity.
- **BAKE-BUSD pair** — `0x6E218EA042BeF40a8baF706b00d0f0A7b4fCE50a`, deployed **2020-09-14**. ~$11,708.87 liquidity.

Role/siblings: Router + Factory-deployed pairs + BakeryMaster staking, all original-lineage BSC contracts from the chain's first month. Prior review: no audit report or bug-bounty program found.

### LANE 2 — Protocols with no traded token (lending / vaults / CDPs / liquid staking)

#### 6. Sable Finance — LSD-collateral CDP stablecoin (Liquity fork)
A Liquity-architecture CDP: users deposit BNB as collateral into per-user Troves to mint USDS. Bespoke pieces are the collateral-type wiring and parameter changes on top of the Liquity base.

- **SABLE token** — `0x1ee098cbaf1f846d5df1993f7e2d10afb35a878d`, deployed **2023-07-04**. Verified, holds $9.30 BUSD + 42.34 CAKE.
- **BorrowerOperations** — `0xa49BEC2146fBeeA7314cdbe0Fd222419B0c0602f`, deployed **2023-07-04**. User-facing entry point; holds 0 directly (funds live in ActivePool). Verified.
- **ActivePool — the live, funded instance** — `0x0ccb12c9fb1e1252e60d29ac5c4fdc0640edd72c`. Deployed **2023-07-04** (tx `0x388893a42c7c9b302bd6dde3627ac96f4e754d2d82cc6d52b2658acc15f3603d`). **Confirmed: 874.41 BNB (≈$528.7k)**. Verified.

Role/siblings: BorrowerOperations is the logic/entry contract; ActivePool is the custodian of all active-Trove BNB collateral; SABLE is the (currently thin) governance token. `DefaultPool` (`0x654ed83ab231550001fc1d2281b78fcd84121088`) also checked, currently holds 0 BNB (normal — only holds collateral pending redistribution after a liquidation). Shared codebase: standard Liquity fork — mature, widely-forked core math, but this specific BSC deployment (mid-2023) is comparatively young and unreviewed as far as this search could tell. Prior review: no audit report or bug-bounty program found.

#### 7. Stader Labs — BNBx liquid staking
Liquid staking for BNB: deposit BNB, receive BNBx, exchange rate accrues with validator rewards. Custom logic is the delegation/undelegation manager and exchange-rate accounting layered on BSC's native staking precompiles.

- **BNBx token** — `0x1bdd3cf7f79cfb8edbb955f20ad99211551ba275`, deployed **2022-07-27**. TransparentUpgradeableProxy, impl `0x7422bf8e583ebefbe05664d1eb75f06160d9e43f`. Holds 3.70 CAKE. `totalSupply()` = 2,681.55 BNBx.
- **StakeManagerV2 — the live, funded instance** — `0x3b961e83400D51e6E1AF5c450d3C7d7b80588d28`. Deployed **2024-08-01** (block 40,990,394, internal `CREATE`). **Confirmed: 3,031.25 BNB (≈$1.83M)**, cross-verified on a second RPC provider. TransparentUpgradeableProxy, impl `0xaf20344e59259f17c905bd788dfc03e56bd978af`.
- **StakeManager (predecessor proxy)** — `0x7276241a669489e4bbb76f63d2a43bfe63080f2f`, deployed **2022-07-27**, impl `0x410ef6738c98c9478c7d21ef948a6dfd0fa9ed45`. Superseded by StakeManagerV2; sibling for completeness.

Note on age: the BNBx token itself is a July-2022 deployment, but the contract actually holding the BNB today (StakeManagerV2) is a much newer Aug-2024 redeploy — "old token, young money-holding contract" is exactly the kind of mismatch worth flagging. Prior review: no audit report or bug-bounty program found for this BSC deployment specifically (Stader has publicized audits for its multi-chain codebase elsewhere).

#### 8. Ankr — BNB liquid staking (post-2022 redeploy)
Ankr's original aBNBc liquid-staking token suffered a widely reported minting-bug depeg incident in December 2021; `ankrBNB` below is the successor.

- **ankrBNB token** — `0x52F24a5e03aee338Da5fd9Df68D2b6FAe1178827`, deployed **2022-12-08**. TransparentUpgradeableProxy, impl `0x2c00ce1a935ff8c9e78580533e2e17c36281c26e`. Holds $15.19 USDT. `totalSupply()` = 1,012.40 ankrBNB.
- **BNB Staking Pool — the live, funded instance** — `0x9e347Af362059bf2E55839002c699F7A5BaFE86E`. Deployed **2023-05-11**. **Confirmed: 65.83 BNB (≈$39.8k) held directly** — the bulk of staked BNB is delegated to validators (expected; the token's total supply of ~1,012 ankrBNB, ≈$610k notional, is the better proxy for protocol size). TransparentUpgradeableProxy, impl `0xbbbc99198f62e56c20b44d2e6e63a7ebce88a9ac` (itself redeployed 2024-04-22).

Prior review: the Dec-2021 aBNBc depeg is public record; no audit or bounty program specifically confirmed for the current `ankrBNB`/staking-pool deployment.

#### 9. Wing Finance — credit-based cross-chain lending ("Flash Pool")
Originally an Ontology-native credit-scoring lending protocol, later ported to BSC as a Compound-style "Flash Pool" of `fToken` markets. **The fToken market contracts checked are unverified on Etherscan and unmatched on Sourcify** — genuinely unreviewable bespoke code holding real money.

- **WING token (proxy)** — `0x3cb7378565718c64ab86970802140cc48ef1f969`, deployed **2021-04-14**. `BEP20UpgradeableProxy`, impl `0xdfebae62a29595a7a00afe2676b8fb54110c3817`. Verified.
- **fUSDT — the live, funded instance** — `0xbc11091d6203500c480f0305140c687ab52b224b`. Deployed **2021-11-08** (tx `0xd71de571509a18aade3a5c0c746d3a233360b6b0a50ec9acbc633e902dc11c7c`). **Confirmed: $42,412.62 USDT.** **Unverified on Etherscan; also unmatched on Sourcify's v2 API for chain 56** — genuinely unverifiable bespoke code holding real money, kept per the brief's guidance. Reported as a proxy, impl `0x120af5748207161cc539ee5878fef9e3a12ad11a` (also unverified).
- **fBUSD** — `0x5e5003e1b658a9c37660f4e6a730833b8a433047`, deployed **2021-11-08**. Holds $37.32 BUSD. Same bytecode length as fUSDT — almost certainly the same unverified fToken implementation cloned per-asset. Unverified.
- **fBNB** — `0x6575cfa99a00a054cc3536f7978636701498fc81`, deployed **2021-11-08**. Holds 0.49 BNB directly. Unverified.

Role/siblings: WING token is governance; each fToken is an independent Compound-style market holding its own asset pool — fUSDT is the confirmed-funded representative, fBUSD/fBNB are siblings on the same unverified pattern (19 fToken markets are documented in Wing's own docs; only three individually checked here). Shared codebase: all fTokens share one unverified implementation — a flaw there is a flaw in every market simultaneously, and it cannot currently be independently reviewed since source isn't published anywhere this search could find. Prior review: no audit report or bug-bounty program found.

#### 10. Kinza Finance — Aave V3 fork lending market (low priority, noted per brief)
Aave V3 fork on BSC; a public GitHub security-review repo (`marjon-call/kinza`) exists, and contracts match standard Aave V3 naming/structure closely. Flagged as low-priority per the brief's "clean unmodified template" guidance, included only for lane-2 breadth.

- **Pool (Proxy)** — `0xcB0620b181140e57D1C0D8b724cde623cA963c8C`, deployed **2023-06-19**. `InitializableImmutableAdminUpgradeabilityProxy`, impl `0x83b990dab81441370827c961ec50e16fa19ab3f0`. Verified.
- **PoolAddressesProvider** — `0xCa20a50ea454Bd9F37a895182ff3309F251Fd7cE`. **PoolConfigurator (Proxy)** — `0xA5776459837651ed4DE8Ed922e123D5898EfE5a2`. Siblings in the standard Aave V3 deployment set.

Prior review: a public security-review repository exists — the clearest "prior review found" signal of any BNB Chain candidate here.

### LANE 3 — Bridges & cross-chain messaging

#### 11. TokenHub — BNB Chain's native BEP2⇄BEP20 system bridge
The canonical, protocol-level bridge letting assets (including BNB itself, originally a BEP2 token on Beacon Chain) move between BNB Beacon Chain and BNB Smart Chain. A genesis-embedded system contract (present in chain state as of block 1, genesis timestamp **2020-04-20**), at a reserved low address rather than an ordinary deployed contract.

- **TokenHub** — `0x0000000000000000000000000000000000001004`. **Confirmed: 25,972,073.58 BNB (≈$15.7 billion)**, cross-verified on two RPC providers to the exact wei — by a wide margin the largest balance found in this entire sweep.

Core, heavily-scrutinized BNB Chain infrastructure, not an obscure third-party protocol — flagged as such and treated as very low priority for a "nobody is watching this" framing (it's watched extremely closely), though its money-moving logic is genuinely bespoke consensus-linked code, not a third-party template. Prior review: validator/consensus-layer code maintained by the BNB Chain core team; no independently-linked external audit report found.

#### 12. Celer cBridge
Generic liquidity-network bridge (SGN-secured, liquidity-pool-based, not lock-mint) — well-known, independently audited, included for breadth but lower priority. (Same protocol also appears on Arbitrum — see below, larger balance there.)

- **Bridge contract** — `0xdd90E5E87A2081Dcf0391920868eBc2FFB81a1aF`, deployed **2021-12-01** (tx `0xcc25879d2081d439e4eb1b8bcb3b7a938d962ce49af12cc660b9b2f07559c322`). **Confirmed: $214,242.87 USDT + $211,412.80 USDC + $6,228.04 BUSD + 0.59 WBNB ≈ $432k.** Verified.

Prior review: Celer's cBridge has publicly documented audits (not independently re-confirmed this session due to budget).

#### 13. Axelar Gateway
Generic message-passing/token-bridge gateway; well-known, audited, included for breadth and because it held the largest confirmed balance among non-native bridges checked on this chain. (Same protocol also appears on Base — see below.)

- **AxelarGatewayProxy** — `0x304acf330bbE08d1e512eefaa92F6a57871fD895`, deployed **2022-06-30**. **Confirmed: 5,307.54 WBNB (≈$3.21M).** Verified, proxy, impl `0x99b5fa03a5ea4315725c43346e55a6a6fbd94098` (redeployed 2023-10-20, routine upgrade).

Prior review: well-known, previously audited protocol (not independently re-confirmed this session) — low priority per blue-chip guidance, included for the confirmed size of its BSC-side float.

#### 14. Multichain (Anyswap) Router V4 & V6 — checked, found drained
Included because bridges were explicitly requested and Multichain's July 2023 collapse is exactly the kind of "nobody is watching this anymore, but is there still money" situation this sweep looks for — here, the answer on-chain is no.

- **Router V4** — `0xd1c5966f9f5ee6881ff6b261bbeda45972b1b5f3`, deployed **2021-06-01**. Verified. Holds $1.00 USDT + $0.50 BUSD — effectively empty.
- **Router V6** — `0xe1d592c3322f1F714Ca11f05B6bC0eFEf1907859`, deployed **2022-04-12**. Verified. 0 balance across all tokens checked.

Not carried forward as a real "holds money" finding — noted for completeness. Individual per-token `anyToken` vault contracts were not exhaustively checked and could theoretically hold isolated residual balances; none of the ones sampled do.

#### 15. Poly Network — Lock Proxy — checked, found drained
Poly Network suffered a ~$600M+ cross-chain hack in August 2021; its BSC lock proxy is effectively empty today.

- **Lock Proxy** — `0x2f7ac9436ba4B548f9582af91CA1Ef02cd2F1f03`, deployed **2021-01-14**. **Unverified on Etherscan.** Holds only 0.0007 WBNB — effectively empty.

Kept per the instruction to be explicit about thin lanes, and because it's simultaneously (a) unverified, bespoke, cross-chain code and (b) a real historical incident — but not a "holds real money today" finding.

### BNB Chain summary

**Protocols/systems covered:** 15 (5 lane 1, 5 lane 2 including one low-priority clean fork, 5 lane 3 including two explicitly-drained-but-reported bridges). **Distinct addresses resolved and checked on-chain:** ~55. **Confirmed-funded instances (>~$25k on-chain, several well over $1M):** Ellipsis 3EPS pool (~$677k), MDEX USDT-BUSD pair (~$288k), Belt Finance StableSwapB (~$1.3M+), Nomiswap NMX-USDT pair (~$155k+), BakerySwap pairs (~$27k+$12k), Sable Finance ActivePool (~$529k), Stader BNBx StakeManagerV2 (~$1.83M), Ankr staking pool (~$40k direct / ~$610k notional), Wing Finance fUSDT (~$42k), Celer cBridge (~$432k), Axelar Gateway (~$3.21M), and BNB Chain's own TokenHub (~$15.7B).

---

## Arbitrum One

Scope: Arbitrum One (chainid 42161) only. All addresses are checksummed Arbitrum One addresses unless marked "Ethereum L1" for context. Balances pulled via Etherscan V2 (`chainid=42161`) and cross-checked on Blockscout (`arbitrum.blockscout.com`). USD estimates use Blockscout `exchange_rate` at query time; where no rate existed, raw units are reported rather than guessed. Deployment dates come from the creation-tx block timestamp, cited by hash.

**Structural gaps, stated up front:**
- WebSearch quota was exhausted partway through the audit/incident-history confirmation pass — several "no known incident found" notes below reflect an incomplete final search, not a confirmed clean record.
- Several Lane 2 leads (Gearbox, Timeswap V2, Contango V2, Granary Finance) were identified but not address-resolved within budget.
- Vendor Finance has 655 factory-deployed pools; ~60 sampled, none individually >$50 — documented honestly rather than cherry-picked.
- GMX-ecosystem wrapper vaults (GMD, Plutus, Jones DAO) understate custody because staked positions sit in GMX's own RewardTracker contracts, not simple ERC20 balances on the wrapper address.
- Pirex (GMX/GLP wrapper) and Symbiosis (bridge) were investigated and **dropped** — Pirex's `PirexGmx` held only dust; Symbiosis's Bridge proxy held only ~$23.

### LANE 1 — Tokens with traded pools / custom tokenomics

#### 1. Camelot DEX (GRAIL / xGRAIL / Dividends)
Arbitrum-native DEX (V2 + V3) with bespoke veToken-style tokenomics: GRAIL escrows into non-transferable **xGRAIL**, gating fee dividends and emissions.

- **0x6EcCab422D763aC031210895C81787E87B43A652** — V2 Factory. Deployed **2022-11-03** (tx `0xdec45cbc7fab86ea4b8be128d495dc317041e68e0d2abf760f95c1c171f7874f`).
- **0x1a3c9B1d2F0529D97f2afC5136Cc23e58f1FD35B** — V3 Factory. Deployed **2023-06-14**.
- **0x3d9907F9a368ad0a51Be60f7Da3b97cf940982D8** — GRAIL token. Deployed **2022-11-19**. Price $37.55, mcap ~$977K.
- **0x3CAaE25Ee616f2C8E13C74dA0813402eae3F496b** — xGRAIL escrow. Deployed **2022-11-19**. Non-transferable, time-decay vesting back to GRAIL, gates dividend rights.
- **0x5422aa06a38fd9875fc2501380b40659feebd3bb** — Dividends V2 (fee distributor). Deployed **2022-11-19**. **Confirmed: 1,952.6 USDC + 1,144.7 GRAIL (≈$42,987) ≈ $44,940 total.**

Siblings: all one system. Camelot V2/V3 pools independently hold $5.5M/$14.1M TVL (DeFiLlama). Prior review: docs reference third-party audits but firm/report not independently verified this pass.

#### 2. Dopex / Stryke (DPX / rDPX SSOVs and staking)
One of Arbitrum's oldest option protocols; SSOVs (option-writer collateral vaults) below are original 2021 deployments, still funded.

- **0x6C2C06790b3E3E3c38e12Ee22F8183b37a13EE55** — DPX token. Deployed **2021-10-08**. 249,894 holders.
- **0x32Eb7902D4134bf98A28b963D26de779AF92A212** — rDPX token. Deployed **2021-10-05**.
- **0x2c9c1e9b4bdf6bf9cb59c77e0e8c0892ce3a9d5f** — ETH SSOV. Deployed **2022-01-28**. **Confirmed: 57.38 native ETH ≈ $109,670.**
- **0x0359b4dcd2412ff0dafa8b020bcb57aa8bd13a33** — DPX SSOV. Deployed **2021-12-04**. Holds 20.94 DPX + outstanding option-token collateral.
- **0x923c88f0Aa5998953c01a23cDd1D82852f94Aeea** — Staking Rewards Factory. Deployed **2021-10-09**.
- **0x1f80c96ca521d7247a818a09b0b15c38e3e58a28** — DPX/WETH Staking Rewards. Deployed **2022-06-29**. Holds 85.49 DPX.
- **0x03ac1aa1ff470cf376e6b7cd3a3389ad6d922a74** — rDPX/WETH Staking Rewards. Deployed **2021-10-09**.

Siblings: original Dopex codebase; SSOVs hold collateral, staking-rewards contracts incentivize the traded DPX/rDPX pools. Prior review: unconfirmed this pass (budget exhausted).

#### 3. Sperax USD (USDs auto-yield stablecoin)
Algorithmic auto-yield stablecoin with active collateral-strategy deployment and SPA buyback-and-burn.

- **0xD74f5255D557944cf7Dd0E45FF521520002D5748** — USDs token. Deployed **2021-12-23**.
- **0x6Bbc476Ee35CBA9e9c3A59fc5b10d7a0BC6f74Ca** — Vault. Deployed **2024-01-11** (a re-deployed proxy). **Confirmed: 498.6 USDC + 3,249.5 USDC.e + 2,250 USDT ≈ $5,998.**
- **0xdA423BFa1E196598190deEfbAFC28aDb36FaeDF0** — CollateralManager. Deployed **2024-01-11**. Held ~$0 directly — routes to strategies not individually traced.
- **0xFbc0d3cA777722d234FE01dba94DeDeDb277AFe3** — SPABuyback. Deployed **2022-10-04**. Unverified proxy → impl `0xa8308a2deeaeb7ee7cb27845328a27cd755c8dc9`.
- **0xfD14C8ef0993fd9409f7820BA8BA80370529d861** — YieldReserve. Deployed **2024-01-11**. Small balances (~$176).

Balances found are modest vs. DeFiLlama's ~$518K TVL — bulk of collateral likely sits in further-out strategy adapters not traced. Prior review: unconfirmed this pass.

#### 4. GMD Protocol (gmdUSDC/ETH/BTC — GMX/GLP auto-compounder)
- **0x8080B5cE6dfb49a6B86370d6982B3e2A86FBBb08** — Single-Stake Vault. Deployed **2022-12-05**. **Confirmed:** 0.00689 WBTC (~$442) + 415.7 USDT + 303.3 USDC.e + 163.5 fsGLP + 67.4 sbfGMX + 4.2 esGMX.
- **0x3db4b7da67dd5af61cb9b3c70501b1bdb24b2c22 / 0x1E95A37Be8A17328fbf4b25b9ce3cE81e271BeB3 / 0x147ff11d9b9ae284c271b2faae7068f4ca9bb619** — gmdUSDC/ETH/BTC receipts, all deployed **2022-12-05**. Hold zero direct balance (custody sits in Vault + GMX RewardTrackers).
- **0x4945970EfeEc98D393b4b979b9bE265A3aE28A8B** — GMD token, deployed **2022-10-23**.

Confirmed holdings well below DeFiLlama's ~$885K headline — flagged as thinner than reported. Prior review: unconfirmed this pass.

#### 5. Plutus DAO (plsDPX/plvGLP liquid lockers)
- **0x4E5Cf54FdE5E1237e80E87fCba555d829e1307ce** — PlutusChef. Deployed **2022-08-27**. **Confirmed: 25,799 PLVGLP** (~$28K–34K at historical GLP-peg pricing).
- **0xF4790fc873351c624d225269D4d21CF591e441b2** — TGEVault (DPX). Deployed **2022-04-28**. Holds 6,276 PLS (≈$14.87 — dust at current PLS price).
- **0x51318B7D00db7ACc4026C88c3952B66278B6A67F** — PLS token, deployed **2022-04-28**.
- **0xf236ea74B515ab96AF1c7Cd25AB88Cae42E322FA** — plsDPX token (creation-tx lookup failed this pass — flagged for re-check).

Prior review: unconfirmed this pass.

#### 6. Jones DAO (JONES/jUSDC/jGLP) — lower confidence
- **0x10393c20975cf177a3513071bc110f7962cd67da** — JONES token. Deployed **2022-01-23**. 253,828 holders, mcap ~$623K.
- **0xe66998533a1992ece9ea99cdf47686f4fc8458e0** — jUSDC token. Deployed **2023-01-27**.
- **0x9a62e407028961eac4538453cb5d97038b69c814** — gOHM Vault. Deployed **2022-02-24**.

**Caveat:** jUSDC contract itself holds almost nothing, gOHM Vault held zero. Actual custody is in a separate strategy/router contract not located within budget (docs.jonesdao.io returned HTTP 403). Kept on the list for its age/bespoke logic but flagged explicitly as **not yet confirmed to hold real money at a specific address**.

### LANE 2 — Protocols with no traded token

#### 1. Radiant Capital V2 — low priority, well-trodden
Aave V2 fork + LayerZero cross-chain borrowing + bespoke "dLP" tokenomics gate.

- **0xE23B4AE3624fB6f7cDEF29bC8EAD912f1Ede6886** — LendingPool (current, per docs), deployed **2024-11-27** (post-hack redeploy). Earlier pool **0xF4B1486DD74D07706052A33d31d7c0AAFD0659E1** deployed **2023-03-18**.
- **0x454a8daf74b24037ee2fa073ce1be9277ed6160a** — PoolAddressProvider (2024-11-27).
- **rTokens (actual custody):** rUSDC `0xb1D71c15D7c00A1b38C7ad182FA49889A70DB4be`, rWETH `0xfB6f79Db694Ab6B7bf9Eb71b3e2702191A91dF56`, rWBTC `0xa366742D785C288EcAD8120D5303Db4EB675c9EC`, rARB `0xC103b64Ae78AbDF2B643AA684440ef4CF3759B0B` (all deployed 2024-12-12). **Confirmed: 13,784 USDC + 17,849 USDT + 53,731 ARB (~$4,252) + 5.86 WETH (~$11,202) + 0.176 WBTC (~$11,305) ≈ $58,391 across sampled reserves.**
- **0x3082CC23568eA640225c2467653dB90e9250AaA0** — RDNT token (2023-03-13).
- **0x76ba3eC5f5adBf1C58c91e86502232317EeA72dE** — MultiFeeDistribution (dLP layer), 2023-03-18.

Prior review (well documented): ~$4.5M exploit Jan 2024 (rounding/flash-loan), ~$50M exploit Oct 2024 (compromised multisig signers). Included but explicitly flagged low-priority/well-trodden.

#### 2. Silo Finance V1 (isolated lending)
- **0xf3FC3812360390f95dd4A57C6BC36498fB44d518** — tBTC Silo instance. Deployed **2024-03-01**. Confirmed but thin: 1.60 USDC.e + 0.0003 WETH (~$2.17).

**Caveat:** two "SiloFactory/Repository" addresses from web-search summaries turned out to be non-contracts on direct check (likely hallucinated) — not published. Aggregate V1 TVL ~$1.18M per DeFiLlama; a better-funded instance almost certainly exists but was not located within budget.

#### 3. Vendor Finance (fixed-term isolated lending pools)
- **0xF0dbf74CeF39e5Cd4e54D0FfD59075024C7d8857** — V1 Pool Factory, deployed **2022-08-15**. Confirmed via `eth_getLogs` to have deployed **655 pool instances**.
- **0xB21a59a273791AAbF1f8Db7747F50Ed2c369089D** — V1 Pool Implementation, deployed **2022-08-30**.
- **0x0Cc43a4C570e7EED16c34Ce8540ae5dA037fDf0A / 0x4Af0B7cB2A426833922C4e19c902D5A84dD72942** — V2 Factory/Implementation, both deployed **2023-05-09**.

**Caveat:** ~60 of 655 V1 pools sampled; none held >$50. DeFiLlama reports ~$642K aggregate V2 TVL, so a funded instance likely exists in V2 — not located within budget.

#### 4. Tenderize (liquid staking wrapper, Livepeer/LPT)
- **0x20B817eBe4520d9E65814b835BAb55BFDFb4C46c** — Swap Factory V1, deployed **2022-05-09**. Empty (template role, expected).
- **0xfac38532829fdd744373fdcd4708ab90fa0c4078** — tLPT. Deployed **2022-05-09**. **Confirmed real usage:** 3,675.6 tLPT total supply, 1,371 holders — exact custody contract for underlying staked LPT not located within budget.

**Lane 2 leads not address-resolved:** Gearbox (~$17.8M reported TVL, deployed 2021-12-27 — worth prioritizing next; same protocol flagged on Ethereum above with similarly thin legacy pools), Timeswap V2, Contango V2, Granary Finance (GRAIN token confirmed at `0x80bb30d62a16e1f2084deae84dc293531c3ac3a1`, LendingPool address not found).

### LANE 3 — Bridges and cross-chain messaging

#### 1. Arbitrum's canonical bridge
- **0x5288c571Fd7aD117beA99bF60FE0846C4E84F933** — L2 Gateway Router (Arbitrum side), deployed **2021-06-15**. Confirmed 0 ETH/no meaningful ERC20s — correct behavior, it's a router not a custodian. (The money-holding L1-side Bridge and ERC20 Gateway are covered under Ethereum's Lane 3 above — 755,795 ETH (~$1.44B) + hundreds of millions in ERC-20s.)

Low priority — among the most heavily audited/bug-bountied contracts in the ecosystem.

#### 2. Celer Network — cBridge
Same protocol as the BNB Chain instance above, larger balance here.

- **0x1619DE6B6B20eD217a58d00f37B9d47C7663feca** — main cBridge contract, deployed **2021-12-01**. **Confirmed via full token scan: 246,458 PENDLE (~$345,041) + 175,135 USDC.e (~$175,074) + 65.68 WETH (~$125,527) + 89,832 USDT0 (~$89,711) + ~65 more tokens — over $700,000 combined.** Strong, old, still-funded target.
- **0xEA4B1b0aa3C110c55f650d28159Ce4AD43a4a58b** — Vault 2, deployed **2022-04-25**. Holds 23,634 ARB (~$1,870).
- **0xFe31bFc4f7C9b69246a6dc0087D91a91Cb040f76** — Original Token Vault, deployed **2022-01-10**. Modest dust holdings.

Prior review: Aug 2022 DNS-hijack phishing incident against cBridge's front-end (not a contract exploit). Fresh audit-history confirmation not completed this pass.

#### 3. Synapse Protocol
- **0x6f4e8eba4d337f874ab57478acc2cb5bacdc19c9** — SynapseBridge, deployed **2021-09-12**. **Confirmed: 3.02 gOHM (~$15,056) + 58.3M L2DAO (~$2,806) + 190 GMX (~$1,227) + 152,176 PLS (~$361) + 9,741 nUSD (~$9,700 near-peg) + more — comfortably >$25,000, likely $30-35K.** (A BSC-side Synapse address was searched for during the BNB sweep but not resolved within its budget — this Arbitrum address is the confirmed instance.)
- **0x7e7a0e201fd38d3adaa9523da6c109a07118c96a** — SynapseRouter, deployed **2023-02-19**.

**Excluded:** Symbiosis Finance Bridge proxy (deployed **2023-04-17**) — held only ~$23 in recognized-price tokens on Arbitrum specifically; noted rather than silently dropped.

### Arbitrum summary

**Lane 1:** 6 systems, 21 addresses (Camelot, Dopex/Stryke, Sperax USD, GMD, Plutus DAO, Jones DAO). **Lane 2:** 4 systems fully investigated, 17 addresses (Radiant V2, Silo V1, Vendor Finance, Tenderize) + 4 named-but-unresolved leads. **Lane 3:** 3 systems fully investigated, 8 addresses (Arbitrum canonical bridge, cBridge, Synapse) + 1 investigated-and-excluded (Symbiosis). **Total: 13 systems, 46 Arbitrum addresses.**

---

## Base

Chainid 8453. Methodology: candidates discovered via web search, then every address independently resolved and its money confirmed on-chain via the Blockscout Base API and, for the L1 side of the canonical bridge, the Etherscan V2 unified API on chainid=1. Deployment dates are block timestamps of the contract-creation transaction, not verification/listing dates. ETH priced at Blockscout's quoted spot rate of ~$1,904–1,905/ETH during the check.

**Structural gaps, stated up front:** the supplied Etherscan V2 key returns "Free API access is not supported for this chain" on every `account`/`proxy`/`block` module call for chainid=8453 (only `module=contract` works) — all Base-side balance/creation-tx work went through Blockscout instead. Blockscout's API was also intermittently returning HTTP 500s, slowing collection and forcing a WebFetch-on-basescan.org fallback for a few specific balances (noted inline). WebSearch quota was exhausted partway through, so later parts lean more on WebFetch and direct on-chain calls than fresh search discovery.

One candidate was investigated and **excluded**: Ambient Finance (CrocSwap). Its documented Ethereum/Scroll/Blast/Swell CREATE2 address is **not a contract on Base** — basescan confirms it's a plain EOA there — and Ambient's own docs list deployments only on Ethereum, Scroll, Blast, and Swell, not Base.

### LANE 1 — Tokens with traded pools / bespoke AMM & tokenomics logic

#### 1. friend.tech — bonding-curve "keys" market
Social-token app; all ETH paid for "keys" sits in one hand-rolled bonding-curve contract. No governance token, no external price feed.

- **FriendtechSharesV1** — `0xCF205808Ed36593aa40a44F10c7f7C2F67d4A4d4`. Deployed **2023-08-10** (tx `0xa7eba644182d78c4568364e00b0320a9fde9c1fe779cdbec6941fb7443d14c01`). **Confirmed holding 913.58 ETH (~$1.74M) directly.** Sole contract in the system.

Mechanism: per-account bonding curve, price = deterministic function of supply, protocol+subject fee per trade. Codebase: bespoke, not shared elsewhere in this report. Prior review: no audit or bug bounty found anywhere.

#### 2. Overnight.fi — USD+ / USDC+ / DAI+ rebasing yield stablecoins
Yield-bearing stablecoins that rebase balances daily; each is an EIP-1967 proxy around a shared `UsdPlusToken` implementation.

- **USD+** `0xB79DD08EA68A908A97220C76d19A6aA9cBDE4376` (proxy) → impl `0xe1201f02C02e468c7fF6F61AFff505A859673cfD`. Proxy deployed **2023-08-04**; impl upgraded 2024-12-07.
- **DAI+** `0x65a2508C429a6078a7BC2f7dF81aB575BD9D9275`, deployed **2023-08-04**.
- **USDC+** `0x85483696Cc9970Ad9EdD786b2C5ef735F38D156f`, deployed **2024-01-16**, sharing impl `0x1F7e713B77dcE6b2Df41Bb2Bb0D44cA35D795ed8` with DAI+.

All three verified, live, real transfer/rebase activity. **Gap:** proxies hold only dust — the real USDC/DAI collateral sits in a separate "Exchange"/strategy contract not pinned down within budget (an `exchange()` view getter exists, selector `0xcbebf6a4`, but the `eth_call` wasn't completed before Blockscout's read endpoints started 500'ing). Mechanism: daily rebase mint/burn against yield-bearing collateral. Shared codebase: `UsdPlusToken` across all three (two implementation generations) — a shared-logic flaw hits all three tokens. Prior review: no audit/bounty found for the Base deployment.

#### 3. BaseSwap — native Base DEX with emissions
- **Factory** `0xFDa619b6d20975be80A10332cD39b9a4b0FAa8BB` (verified source name `PancakeFactory`), deployed **2023-08-01** — predates Base's full public mainnet opening.
- **MasterChef** `0x6Fc0f134a1F20976377b259687b1C15a5d422B47`, deployed **2023-08-17**, confirmed holding real deposited reward/LP tokens.
- **BSWAP token** `0x78a087d713be963bf307b18f2ff8122ef9a63ae9`, deployed **2023-08-01**.

Factory deploys individual pairs (where swap liquidity sits, not enumerated); MasterChef is the staking/reward vault. Mechanism: constant-product AMM + emissions farm, Pancake V2 lineage. Prior review: BaseSwap claims "audited" but no firm/report found.

#### 4. AlienBase — native Base DEX, V2+V3, own emissions
- **ALB token** `0x1dd2d631c92b1aCdFCDd51A0F7145A50130050C4`, deployed **2023-08-08**.
- **V2 Factory** `0x3E84D913803b02A4a7f027165E8cA42C14C0FDe7` (`UniswapV2Factory`), deployed **2023-08-08**.
- **Farm/BasedDistributorV2** `0x52EAECAc2402633D98b95213D0b473E069D86590`, deployed **2023-08-08**, confirmed holding **~3,899,199 ALB** in unreleased reward allocation.

Mechanism: AMM + custom `UniversalDistributorController` governing emissions. Shared codebase: V2 core = Uniswap V2 fork; distributor layer is AlienBase-specific, no audit found for it.

#### 5. Aerodrome Finance — ve(3,3) DEX (blue-chip, low priority, brief)
Base's dominant DEX by TVL; genuinely audited (Spearbit, Trail of Bits) and well-watched, included only for completeness.

- **Voter** `0x16613524e02ad97eDfeF371bC883F2F5d6C480A5`, **VotingEscrow** `0xeBf418Fe2512e7E6bd9b87a8F0f294aCDC67e6B4` (holds ~981,954,546 AERO locked), **PoolFactory** `0x420DD381b31aEf6683db6B902084cB0FfECe40Da` — all deployed **2023-08-28**.

### LANE 2 — Lending / vaults / RWA / perps / liquid staking

#### 6. Moonwell — Compound v2-style lending market
- **Unitroller/Comptroller proxy** `0xfBb21d0380bEE3312B33c4353c8936a0F13EF26C` → impl `0x73D8A3bF62aACa6690791E57EBaEE4e1d875d8Fe`, deployed **2023-08-04**. Risk-orchestration only, holds no real funds itself.
- **Moonwell WETH market (mWETH)** `0x628ff693426583D9a7FB391E54366292F509D457` → impl `MWethDelegate` `0x599D4a1538d686814eE11b331EACBBa166D7C41a`. **Confirmed holding 671.77 WETH (~$1.28M)** — the actual money-holding sibling.
- **mUSDC** `0xEdc817A28E8B93B03976FBd4a3dDBc9f7D176c22` — balance check hit repeated 500s, unconfirmed — open item.

Codebase: Compound v2 fork, extensively audited. Prior review: Code4rena contest (Jul 2023) + Halborn — genuinely reviewed, lower priority despite large confirmed balance.

#### 7. Seamless Protocol — Aave v3 fork + newer bespoke "Leverage Tokens" (built on Morpho)
**Classic fork:** Pool proxy `0x8F44Fd754285aa6A2b8B9B97739B79746e0475a7` → impl `Pool` `0x16e48501634Dfbb52F556430d788c110E5bDA6Cf` (redeployed 2024-03-20). Proxy deployed **2023-08-30**. Real reserves sit in per-asset aTokens:
  - **sWETH** `0x48bf8fCd44e2977c8a9A744658431A8e6C0d866c` → impl `AToken` `0x27076A995387458da63b23d9AFe3df851727A8dB`, holds **101.30 WETH** (~$193k).
  - **sUSDC** `0x53E240C0F985175dA046A62F26D490d1E259036e`, holds **39,119.65 USDC** (~$39k).

**Newer bespoke system (2025):** LeverageManager proxy `0x38Ba21C6Bf31dF1b1798FCEd07B4e9b07C5ec3a8` → impl `0xfE9101349354E278970489F935a54905DE2E1856`; LeverageToken factory proxy `0xE0b2e40EDeb53B96C923381509a25a615c1Abe57`; live instance "weETH/WETH 17x Leverage Token" `0xA2fceEAe99d2cAeEe978DA27bE2d95b0381dBB8c` with MorphoLendingAdapter `0x9558b339bb03246c44c57fcee184645dbfab253f`, both deployed **2025-06-02**. **Gap:** this specific instance showed $0 and only 1 tx — either unused or the real collateral sits in a different adapter instance not identified here.

Mechanism (classic): Aave v3 supply/borrow/liquidation. Mechanism (Leverage Tokens): automated on-chain rebalancing of a leveraged position against Morpho Blue via per-position adapters, managed centrally — genuinely Seamless's own design, unreviewed as far as found, and the more interesting of the two for further review. Prior review: no audit/bounty found for either layer.

#### 8. Sonne Finance — Compound v2 fork, small old Base deployment
Its **Optimism sibling was exploited for ~$20M in May 2024** (Compound-v2-fork "donation attack" + governance-timing mistake); **Base was explicitly unaffected**.

- **Unitroller** `0x1DB2466d9F5e10D7090E7152B68d62703a2245F0` → impl `0x076c7883e154F6Cc0cA04888288b350d78cf1321`, deployed **2023-08-11**.
- **sobWETH** `0x5F5c479fe590cD4442A05aE4a941dd991A633B8E`, deployed **2023-08-11**, holds **36.62 WETH** (~$70k).
- **sobUSDC** `0xfd68F92B45b633bbe0f475294C1A86aecD62985A`, deployed **2023-09-11**, holds **1,795.16 USDC**.

Only 4 small markets exist on Base. Shares the exact Compound-v2-fork lineage already hacked once on the sibling chain — an "old, quiet, same codebase as an incident elsewhere" profile worth flagging. Prior review: yAudit (May 2023) + CertiK/PeckShield/Omniscia involvement — audited, yet the sibling was still hacked.

#### 9. Extra Finance — leveraged yield farming + lending
- **LendingPool** `0x31eC3DEfEBDc7Ec87553184F426e087a7C04388e`, deployed **2024-07-02** — likely a later redeploy; protocol itself live on Base since Sept 2023.
- **EXTRA token (LayerZero OFT)** `0x2dad3a13ef0c6366220f989157009e501e7938f8`, deployed **2023-08-02**.

Gap: direct major-asset balance on LendingPool not confirmed (Blockscout 500s). Prior review: **Immunefi bug bounty (up to $100k) explicitly scopes Optimism only — Base is excluded**, i.e. less scrutiny than its sibling despite identical code.

#### 10. Avantis Finance — perpetuals DEX, tranched USDC vault
- **USDC Junior Tranche Vault** `0x944766f715b51967E56aFdE5f0Aa76cEaCc9E7f9` (`Tranche`, impl `0xbD1A18964073C41C5a9722BfDde7E32BF9ECFeB4`), deployed **2024-01-27**. **Confirmed holding 20,745,662.97 USDC** — the largest confirmed balance in this Base sweep outside the canonical bridge.

Mechanism: tranched first-loss/protected vault design, bespoke. Prior review: audited (Zellic, Sherlock, Zokyo) — newer and reviewed, but worth another look given sheer size. Senior tranche / core trading contracts not individually resolved here.

#### 11. Ionic Protocol (formerly Midas Capital) — isolated Fuse-style lending pools
- **ionUSDC** `0xa900A17a49Bc4D442bA7F72c39FA2108865671f0` → impl `CErc20RewardsDelegate` `0xfceEA832b549F2A2e0881C8DB8B42e358C7a0889`, deployed **2024-04-16**, holds **4,695.29 USDC**.
- **ionWETH** `0x49420311B518f3d0c94e897592014de53831cfA3`, deployed **2024-04-17**, holds **3.96 WETH**.

~40 total isolated `ion`-markets exist on Base (not all individually checked); each pool has its own Comptroller. **Same lineage as Midas Capital, hacked twice in 2023 on other chains, and hacked again on Mode (~$8.6M, Feb 2025) via a fake-collateral-listing attack** — Base untouched so far but shares the exact permissionless-listing design that enabled that hack. No Base-specific audit found.

#### 12. Origin Protocol — superOETHb (rebasing LST on Base)
- **Token proxy** `0xDBFeFD2e8460a6Ee4955A68582F85708BAEA60A3` (`OETHBaseProxy`→`OETHBase` `0xCcd483cE093682D7D9a41e645EEb710AFaa88249`), deployed **2024-07-31**, holds no real balance itself (expected).
- **Vault proxy** `0x98a0CbeF61bD2D21435f433bE4CD42B56B38CC93` (`OETHBaseVaultProxy`→`OETHBaseVault` `0xfdBE6A80e1D22ff652Cbff44FEaD2E52287393E8`) — **confirmed holding 34.54 WETH** (~$65.8k), the real collateral holder.

Mechanism: opt-in rebasing to preserve DeFi composability while passing beacon-chain + Aerodrome LP yield to holders. Prior review: not confirmed for this Base contract set.

#### 13. Aave v3 on Base (blue-chip, low priority, brief)
Pool proxy `0xA238Dd80C259a72e81d7e4664a9801593F98d1c5` → impl `L2PoolInstance`, deployed **2023-08-08**. Extensively audited, active bounty; real reserves sit in per-asset aTokens (not re-derived given low-priority status).

### LANE 3 — Bridges & cross-chain messaging

#### 14. Base's own canonical bridge (OP-Stack) — largest confirmed pot of money in this sweep
Money-holding contracts are on **Ethereum L1**, not Base itself — same OP-Stack codebase as Optimism's own bridge, covered under Ethereum's Lane 3 above.

- **OptimismPortal (L1)** `0x49048044D57e1C92A77f79988d21Fa8fAF74E97e`, deployed **2023-06-15** (tx `0x57c102f31c77771203f635fe7efc43166305877f89b6075e63a78f19b4f160a7`). **Confirmed via Etherscan V2 chainid=1: holds 774,807.09 ETH (~$1.475 billion).**
- **L1StandardBridge (L1)** `0x3154Cf16ccdb4C6d922629664174b904d80F2C35`, same deployment tx. Holds 0 ETH directly but **confirmed 5,782,728.95 USDC (~$5.78M)**.
- **L2StandardBridge (Base predeploy)** `0x4200000000000000000000000000000000000010` — thin relayer, only dust confirmed, as expected.
- Not individually re-checked: L1/L2CrossDomainMessenger, L1/L2ERC721Bridge, OptimismMintableERC20Factory (both sides).

Codebase: OP-Stack Bedrock, shared with all Superchain members, extensively audited (OpenZeppelin, Trail of Bits, et al.) — but also the single largest value concentration by two orders of magnitude in this entire report.

#### 15. Stargate V2 — LayerZero omnichain liquidity pools
Same codebase as the Stargate instance on Ethereum above.

- **StargatePoolNative (ETH)** `0xdc181Bd607330aeeBEF6ea62e03e5e1Fb4B6F7C7`, deployed **2024-05-27**, confirmed **1,851.71 ETH (~$3.53M)**.
- **StargatePoolUSDC** `0x27a16dc786820B16E5c9028b75B99F6f604b5d26`, deployed **2024-05-27**, confirmed **2,536,954.98 USDC (~$2.54M)**.

Well-audited (Zellic, Quantstamp, Zokyo) with a ~$15M Immunefi bounty — included for scale, not as an under-the-radar find.

#### 16. Wormhole — Token Bridge
Same protocol/codebase as the much larger Ethereum-side Token Bridge above.

- `0x8d2De8d2f73F1F4cAB472AC9A881C9b123C79627` (proxy → `BridgeImplementation` `0x24850c6f61c438823f01b7a3bf2b89b72174fa9d`), deployed mid-2023 (exact tx unresolved after repeated Blockscout 500s, confirmed via WebFetch fallback instead). Holds **~$63.9k across 200+ tokens + 0.024 ETH** — modest by design since Wormhole's lock-side reserves for Base-inbound assets sit on the origin chain.

#### 17. Axelar — Gateway
Same protocol/codebase as the BNB Chain instance above.

- `0xe432150cce91c13a887f7D836923d5597adD8E31` (`AxelarGatewayProxy`, same CREATE2 address as most EVM chains — independently confirmed live and verified specifically on Base, not assumed). Creation tx `0xeaa36b4efd8da3c08815d85bee9353eb492dde881d168c683c4318d511f0a9dc` (exact timestamp unresolved, Blockscout 500). **Confirmed holding 4.986 CBBTC** (likely well into six figures) + 0.057 WETH. Audit history not checked (WebSearch budget exhausted) — open item.

### Base summary

**Lane 1:** 5 systems, 15 addresses (Ambient investigated and excluded — not actually on Base). **Lane 2:** 8 systems, 19 addresses. **Lane 3:** 4 systems, 8 addresses. **Total: 17 systems, ~42 addresses.**

**Best "old + quiet + unreviewed" candidates on Base:** friend.tech (Aug 2023, no audit, ~$1.7M still sitting there), BaseSwap/AlienBase (Aug 2023 native DEX forks, unaudited emissions layers), Sonne Finance's Base deployment (Aug 2023, same codebase as a $20M hack on its Optimism sibling, Base itself untouched and still quietly running), Ionic's Base isolated pools (same Midas/Fuse lineage hacked repeatedly elsewhere, Base unaffected so far).

---

## Cross-chain codebase notes

Several protocols or protocol families surfaced on more than one chain in this sweep — worth reading together rather than as unrelated entries:

- **Celer cBridge** — Arbitrum (~$700k+) and BNB Chain (~$432k) run the same bridge codebase.
- **Axelar Gateway** — BNB Chain (~$3.21M) and Base (CBBTC + WETH) run the same codebase at the same CREATE2 address pattern.
- **Wormhole Token Bridge** — Ethereum (~$1.5B+, the dominant custody point) and Base (~$63.9k) are the same protocol; Base's exposure is intentionally thin since lock-side reserves concentrate at the origin chain.
- **Stargate (LayerZero)** — Ethereum ($10.46M) and Base ($6M combined across two pools) run the same V2 codebase.
- **Sonne Finance** — Base's small, quiet deployment shares its exact Compound-v2-fork lineage with the Optimism sibling that lost ~$20M in May 2024; Base itself was unaffected, but the shared codebase risk is directly on point for this sweep's brief.
- **Ionic Protocol / Midas Capital lineage** — Base's isolated pools share the permissionless-listing design that enabled hacks on other chains (2023) and on Mode (~$8.6M, Feb 2025); Base has not been hit yet.
- **Extra Finance** — Base and Optimism run identical code, but Immunefi's bug bounty explicitly scopes Optimism only, leaving the Base deployment with strictly less outside scrutiny.
- **Gearbox Protocol** — flagged as a weak/unresolved lead independently on both Ethereum (legacy pools drained, V3 not resolved) and Arbitrum (V3 not resolved) — the same "worth chasing further" gap on two chains.
- **Radiant Capital** (Arbitrum) and **Multichain/Poly Network** (BNB Chain) illustrate the opposite pattern — well-documented incident histories, included for completeness/honesty about thin or drained systems rather than as fresh candidates.

---

## Aggregate summary

- **Ethereum:** 14 protocol systems, ~50 addresses.
- **BNB Chain:** 15 protocol systems, ~55 addresses.
- **Arbitrum:** 13 protocol systems, 46 addresses.
- **Base:** 17 protocol systems, ~42 addresses.
- **Total: ~59 protocol systems, ~193 addresses**, each resolved past the nearest label to the contract(s) that actually hold or move money, with on-chain-confirmed holdings (or an explicitly disclosed reason confirmation fell short) and prior-review status noted per protocol.

## What this search structurally could not reach

- **API access gaps:** the supplied Etherscan V2 key rejects `account`/`block`/`proxy` modules on BNB Chain and Base entirely (only `getsourcecode` works), pushing both chains onto Blockscout as the primary balance/creation-tx source; BNB Chain's Blockscout instance additionally appears to be down, pushing that chain further onto direct JSON-RPC. Any protocol whose money-holding contract required one of the blocked modules to resolve efficiently is under-represented.
- **WebSearch budget exhaustion:** all four chain sweeps hit search-quota limits before their audit/incident-history confirmation passes were fully complete, and before every bridge/RWA lead could be resolved to a verifiable address (notably on BNB Chain — Synapse, ioTube, Wanchain, SunX Bridge, ApolloX, Kine, Nerve, Smoothy, Cyclone, BiShares' other baskets — and on Arbitrum — Timeswap V2, Contango V2, Granary Finance). These are named as follow-up leads rather than silently dropped.
- **Factory-pattern under-sampling:** none of the four sweeps exhaustively enumerated every instance a factory has deployed (Abracadabra's ~30 cauldrons, Vendor Finance's 655 pools, Ribbon's Theta Vaults, Ionic's ~40 isolated markets, etc.) — one-to-a-few representative, funded instances were confirmed per system rather than the full set. Larger or smaller funded instances than the ones listed may exist within the same factories.
- **Multi-hop custody architectures:** several protocols (Alchemix's per-yield-token adapters, Notional's per-currency prime-cash escrows, Centrifuge's JTRSY subscription/redemption contract, Overnight.fi's Exchange contract, Seamless's Leverage Token adapter instances, Wing Finance's un-enumerated fToken markets) are known to route real money through a contract one or two hops beyond what was resolved here — flagged individually above as the most promising immediate follow-ups, since the systems are confirmed real but the exact funded address wasn't pinned down within this pass's budget.
