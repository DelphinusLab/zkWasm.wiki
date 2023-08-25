# 1. Setup Phase

## * Error: Validation: Unknown opcode 192

Try to use `wasm-opt` with `--signext-lowering` flag to eliminate the unsupported opcode, for example

```
wasm-opt -O3 pkg/zkwasm_rlp_bg.wasm -o zkwasm_rlp_bg.wasm --signext-lowering
```