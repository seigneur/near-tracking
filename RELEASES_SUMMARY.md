# Latest Releases

*Last updated: 2026-12-08 00:01:11 UTC*

## Aztec CLI

**Latest Version:** v6.1.0

**Published:** 2026-11-19T10:59:01Z

**URL:** https://github.com/AztecProtocol/aztec-packages/releases/tag/v6.1.0

**Release Notes:**

```
   B A R R E T E N B E R G  ·  L 1  ·  6 · 1 · 0
```

**Date:** 2026-11-19 · **Tag:** `v6.1.0` · **Baseline:** `v6.0.0` · Minor release, no protocol changes

npm: `@aztec-foundation/bb.js@6.1.0` · crates.io: `barretenberg-rs 6.1.0` · Noir: `v1.0.0-rc.3` (unchanged)

## Summary

v6.1.0 is a maintenance release on the v6 line. It brings Barretenberg hardening and memory work, a world-state fix, and the governance payload that configures per-registry sequencer rewards through the AZIP-31 reward

---

## NEAR Protocol

**Latest Version:** 2.15.0

**Published:** 2026-12-07T14:25:35Z

**URL:** https://github.com/near/nearcore/releases/tag/2.15.0

**Release Notes:**

```
CODE_COLOR: CODE_YELLOW_MAINNET
RELEASE_VERSION: 2.15.0
PROTOCOL_UPGRADE: TRUE
DATABASE_UPGRADE: TRUE
SECURITY_UPGRADE: FALSE
```

# External contract calls

2.15 adds external contract calls ([NEP-667](https://github.com/near/NEPs/pull/667)). An external call is a new kind of transaction that carries a contract's name and a payload. The contract decides in its `__external_call` method whether to accept the call. It then pays for the call from its own balance. Checking a signature, a nonce a

---

## Nethermind

**Latest Version:** 2.3.0

**Published:** 2026-12-02T15:21:33Z

**URL:** https://github.com/NethermindEth/nethermind/releases/tag/2.3.0

**Release Notes:**

# Nethermind 2.3.0

## Hoodi operators: upgrade before Glamsterdam

> [!IMPORTANT]
> **Upgrade Nethermind on Hoodi to 2.3.0 before 15 December 2026 at 19:12:24 UTC (epoch 143,616).** Hoodi activates Glamsterdam at that time: Amsterdam on the execution layer and Gloas on the consensus layer. If you run a separate consensus client, make sure it also supports the Hoodi fork. This fork schedule does not apply to Ethereum mainnet or other networks. [Nethermind fork support](https://github.com/Ne

---

