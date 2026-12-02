# QDay Counter — my first post-quantum transaction on QoreChain

**A `Counter` contract deployed through QoreChain's hybrid (secp256k1 + ML-DSA-87) authorisation — the chain itself verified the post-quantum signature.** The deploy transaction carries a 4,627-byte `PQCHybridSignature` extension, and QoreChain's verdict is on chain: `pqc_hybrid_verify = verified` (dilithium5). This is the full Workshop 1 ceremony, done live on testnet: register the ML-DSA-87 key, open a 600-block EVM window, deploy.

**Project page:** https://build.qorechain.io/p/qday-counter
**Demo video (1:29, silent):** [quantum-pass-demo.mp4](quantum-pass-demo.mp4)
**Guide followed:** https://docs.qorechain.io/build-before-qday/workshop-1
**Explorer:** https://explore.qore.network (switch to Testnet)

**Level:** Quantum Pass — QoreChain Developer Fest "Build Before Q-Day"
**Network:** QoreChain testnet (`qorechain-diana`, EVM chain ID 9800). Test QOR has no value.
**Licence:** MIT.

## On-chain proof (live, 27 Nov 2026)

- **Counter contract:** `0x9ccf9c87f89212493c10c33e8099c620c667526d` — deployed via EVM tx `0x39ebc1cbea7aef6d0c698fb2dd317a6bd781efe64245c5bfa2fd19b70fc648c1`, block 10803171, status success; `count()` = 0 (read live via `eth_call`, 28 Nov).
- **Hybrid verification:** Cosmos wrapper tx `DF5C67CFB0051080D608E1C6EC98059D8263D9D87280FF39A72CDA663EB06994`, code 0 — extension `/qorechain.pqc.v1.PQCHybridSignature` (4,627 bytes), event `pqc_hybrid_verify` = **verified** (`algorithm_id: dilithium5` = ML-DSA-87).
- **PQC key registered:** tx `35293527BFEDC9155B1655D2ED7C66F8F88C70FBD716AF066485CBACB00FDFA4`.
- **EVM window opened:** tx `B23185F4E649CE47C6BCD9926C4F3B2B1DC587B4756B9C41CD3C246DECDBEF86`, code 0.
- **Faucet:** 100 QOR, tx `78F8E7BA64742D2CC5EA2FBBCE080988221069C968906421E65266339C7623EC`.
- **Tests: 2/2 pass** (Hardhat).
- Deployer: EVM `0x8251F4F18524FC92CB60FBd16Be8c8C864f74044` · QoreChain `qor1sfglfuv9yn7f9jmql0gkh6xgepj0wszyt0pwdt`.

Verify it yourself:

```sh
curl https://api-testnet.qore.host/cosmos/tx/v1beta1/txs/DF5C67CFB0051080D608E1C6EC98059D8263D9D87280FF39A72CDA663EB06994
# → code: 0
# → extension PQCHybridSignature, 4,627 bytes
# → event pqc_hybrid_verify: status = verified
```

## Why this matters

Every EVM transaction on QoreChain needs two things a normal EVM chain never asks for:

1. a registered **ML-DSA-87** (post-quantum, FIPS 204) key for the sender, and
2. a live **EVM authorisation window**, opened by a native-lane message
   signed hybrid (secp256k1 + ML-DSA-87).

That is the whole point of this project: prove, on chain, that the account
survived "Q-Day" — the day a quantum computer breaks secp256k1, this
account's money still needs its ML-DSA-87 key.

## What I did

```sh
pnpm window status     # account, PQC key, window
# → faucet 100 QOR → pnpm window register   (±0.09 QOR)
# → pnpm window open   (600 blocks, 5 txs)
pnpm build
pnpm deploy:testnet    # Counter on qorechain-diana
```

One honest note: `pnpm deploy:testnet` (Hardhat Ignition) stalled before
submitting anything on this network, so the deploy was done directly with
viem (`scripts/deploy-counter.ts`) — same contract, same constructor
argument (initial count 0). The faucet claim also credited 1,000 fUSD,
0.5 fETH and 0.02 fBTC alongside the 100 QOR.

## Run it yourself

```sh
pnpm install
cp .env.example .env   # fill in your own throwaway key + recovery code
pnpm build && pnpm test          # 2/2 tests on a simulated network

pnpm window status               # shows your account, PQC key, window
# → claim 100 QOR at https://dashboard.qorechain.io/faucet (sign-in required)
pnpm window register             # register your ML-DSA-87 key (±0.09 QOR)
pnpm window open                 # open a 600-block, 5-tx EVM window
pnpm deploy:testnet              # deploy Counter on qorechain-diana
```

Then verify your deploy the same way as above: query the Cosmos wrapper tx
at `https://api-testnet.qore.host/cosmos/tx/v1beta1/txs/<DEPLOY_HASH>` and
look for code 0, the `PQCHybridSignature` extension, and
`pqc_hybrid_verify: status = verified`.

## Status

- [x] Scaffold (`create-qorechain-dapp@0.14.0`), `pnpm test` 2/2 passing
- [x] Throwaway testnet account created (keys only in `.env`, never committed)
- [x] Faucet claim (100 QOR) — done 27 Nov ~02:11 WITA
- [x] `pnpm window register` + `pnpm window open`
- [x] Deploy + on-chain hybrid verification (see proof above)
- [x] Demo video ≤ 3 min (silent) — [quantum-pass-demo.mp4](quantum-pass-demo.mp4), 1:29
- [x] Submitted — project page: https://build.qorechain.io/p/qday-counter

Built with `@qorechain/sdk` ^0.14.0, Hardhat 3, viem. Scaffolding by
`create-qorechain-dapp`; the window ceremony follows the official
Workshop 1 guide (https://docs.qorechain.io/build-before-qday/workshop-1).
