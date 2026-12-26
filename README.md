# ParametricInsurance (Zork Starter Template)

1-click starter template for Parametric Insurance pools in Zork (multi-file policy types, collateral resources, Chainlink checkUpkeep/performUpkeep, String/Bytes oracle metadata).

Compiles from a single `.zork` source file to:
- **EVM**: native bytecode (`.bin`), strict Yul (`.yul`), and Keccak-256 ABI (`.abi.json`) — Shanghai / Cancun / Osaka
- **Solana**: LLVM IR (`.ll`), Anchor-style IDL (`.idl.json`), and zero-dependency `no_std` Rust SBF crate (`.rs`)
- **Formal Verification**: Z3 SMT invariant proofs via `zorkc verify`

## Quick Start

```bash
cargo install zorkc

# Type-check & verify invariants with Z3
zorkc check insurance.zork
zorkc verify insurance.zork

# Build for both EVM and Solana
zorkc build insurance.zork --target all -o out

# Run live local Anvil EVM tests (requires Foundry anvil/cast + solc)
python3 test_live_anvil.py
```

## Verified Coverage
- **Live EVM (Anvil)**: 116/116 PASS (29 × 4 variants) (Shanghai native `.bin`, Cancun native `.bin`, `solc` Yul Shanghai, `solc` Yul Cancun)
- **Live Solana (Agave 4.4.2)**: 56/56 PASS (28 .ll + 28 .rs) (both `.ll` SBPF v3 and `.rs` SBF)

Built with [Zork](https://github.com/DHOTNetworks/zork).
