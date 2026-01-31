# EVM Transaction Debugger

Debug failed EVM transactions efficiently using Foundry's `cast` CLI.

## Installation

```bash
npx skills add nicofains1/evm-tx-debugger
```

## What This Skill Does

Provides AI agents with a systematic 6-step process to diagnose why blockchain transactions fail:

1. **Confirm failure** - Check receipt status and gas usage
2. **Get tx data** - Extract from, to, calldata, value
3. **Decode function** - Identify what was called
4. **Get decoded params** - Use Blockscout API for full decoding
5. **Reproduce error** - Simulate at previous block
6. **Context checks** - Validate balances, allowances, prices, deadlines

## Common Failures Covered

- Insufficient slippage (swaps)
- Expired deadline
- Insufficient balance
- Insufficient allowance
- Permit2 nonce already used
- Out of gas
- Contract paused
- Access control issues

## Networks Supported

Ethereum, Base, Optimism, Arbitrum, Polygon, BSC, Avalanche, Gnosis, Scroll, zkSync Era, Linea, Blast

## Example Usage

Give your AI agent a failed transaction:

```
Debug this failed transaction:
TX: 0xabc123...
Network: Base
```

The agent will follow the skill's process and return a structured debug summary with root cause and evidence.

## Requirements

- [Foundry](https://book.getfoundry.sh/getting-started/installation) (`cast` CLI)
- `jq` for JSON parsing

## License

MIT

## Contributing

Found a new failure pattern? PRs welcome!
