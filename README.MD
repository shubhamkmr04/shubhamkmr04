### Working on the LDK node in [ZEUS](https://github.com/ZeusLN/zeus)

**LSPS2 just-in-time channels:** receive with no inbound liquidity; the LSP opens a channel as the payment arrives.
- [ZeusLN/zeus#5765](https://github.com/ZeusLN/zeus/pull/5765) LSPS2 JIT channels for the LDK node (in review)

**External accounts:** watch-only xpub accounts (hardware wallets included), with sends signed externally via PSBT.
- [ZeusLN/zeus#4210](https://github.com/ZeusLN/zeus/pull/4210) External accounts for the LDK node (draft)
- [ZeusLN/ldk-node#1](https://github.com/ZeusLN/ldk-node/pull/1) Watch-only on-chain accounts in ldk-node (draft)

### Building a Lightning invoice library for JavaScript
Read and strictly check Lightning payment requests in TypeScript, for Node, browsers and React Native. BOLT11 first, then BOLT12 offers and LNURL. The repo is private for now and goes public once it's published to npm.
