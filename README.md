# clone-lin-morpho-setowner

Experimental **LIN** clone of Morpho Blue `setOwner` leftover
(uint64-scale constructor leftover of `newOwner != address(0)`;
already-set leftover of `newOwner != owner`;
set-zero leftover of `setOwner` allowing `address(0)`, unlike the constructor).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_setowner.lin`](src/lin_morpho_setowner.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_setowner_c11.c`](test/oracles/morpho_setowner_c11.c)
- **Transpilable kernel:** [`test/oracles/morpho_setowner_kernel.c`](test/oracles/morpho_setowner_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_setowner/` and `make morpho-setowner-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/address/onlyOwner/msg.sender/emit. Not a production Morpho Blue owner setter.

Named goldens (uint64-scale leftover of `setOwner`):

| id | inputs | result |
|---|---|---|
| ctor_ok(0) | leftover of constructor ZERO_ADDRESS | **0** |
| ctor_ok(1) | leftover of first owner | **1** |
| already(1,1) | leftover of ALREADY_SET | **1** |
| already(1,2) | leftover of rotate | **0** |
| set_zero_ok(0) | leftover of setOwner allows 0 unlike constructor | **1** |
| ok(1,0) | leftover of disable to zero | **1** |
| next(1,2) | leftover of rotate | **2** |
| is_owner(2,1) | leftover of previous owner after rotate | **0** |
| ctor / WAD / I64MIN | leftover of uint160/address | **ok=0** |

Current and new owner ids are function arguments
(Solidity uses `onlyOwner`, `owner` storage, `address`, and `emit`).
Distinct from `setFeeRecipient` leftover of `ALREADY_SET` on feeRecipient
(`clone-lin-morpho-feerecipient`: zero allowed, no constructor ZERO),
`setFee` leftover of `MAX_FEE` (`clone-lin-morpho-setfee`),
`enableIrm` leftover, `enableLltv` leftover of `MAX_LLTV`, `_accrueInterest` leftover,
liquidate leftover LIF/isHealthy/seize, liquidate leftover bad-debt,
MathLib leftover, AdaptiveCurveIRM leftover, and SharesMathLib leftover.

## Reproduce proofs (in lin-open)

```
make morpho-setowner-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked /
`address` / `onlyOwner` / `msg.sender` / `emit`.
LIN replacing Morpho or the EVM. TVL or dollar savings. zk soundness.
