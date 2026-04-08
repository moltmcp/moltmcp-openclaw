# moltmcp-openclaw

> Python integration for MoltMCP — enables OpenClaw AI agents to make autonomous MPP payments settled on Base.

[![PyPI version](https://img.shields.io/pypi/v/moltmcp-openclaw)](https://pypi.org/project/moltmcp-openclaw/)
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue)](https://python.org)

---

## Installation

```bash
pip install moltmcp-openclaw
```

---

## Quick Start

```python
from moltmcp import MoltMCPClient

client = MoltMCPClient(
    base_rpc='https://mainnet.base.org',
    wallet=agent_wallet,
    policies={
        'max_per_transaction': 100_000,  # 100 USDC
        'daily_limit': 1_000_000         # 1000 USDC
    }
)

result = await client.pay_for_resource(
    url='https://api.weather.com/premium/forecast',
    parameters={'location': 'SF', 'days': 7}
)

print(f"Payment finalized: {result.signature}")
```

---

## OpenClaw Agent Integration

```python
from openclaw import Agent
from moltmcp import BasePaymentProvider

agent = Agent(
    name="research_assistant",
    providers=[
        BasePaymentProvider(
            wallet_path='~/.moltmcp/agent-wallet.json',
            network='mainnet',
            policies_path='./payment-policies.yaml'
        )
    ]
)

agent.run("""
Purchase premium API access and generate analysis report.
Budget: $50 max, auto-approve payments under $10.
""")
```

---

## Multi-Step Workflow

```python
from openclaw import Agent
from moltmcp import BasePaymentProvider

agent = Agent(
    name="market_analyst",
    providers=[BasePaymentProvider()]
)

result = await agent.execute("""
1. Purchase premium market data (markets.io/mpp)
2. Analyze trends using AI service (analysis.ai/mpp)
3. Generate PDF report (docs.io/mpp)
4. Return final analysis
""")
```

---

## Policy Configuration (`payment-policies.yaml`)

```yaml
policies:
  max_per_transaction: 10.00   # USD
  daily_limit: 100.00          # USD
  auto_approve_under: 5.00     # Auto-approve below this amount
  merchant_allowlist:
    - "0xMerchantAddress1"
    - "0xMerchantAddress2"
  require_proof_of_delivery: true
```

---

## Features

- Native OpenClaw provider
- Policy-based approval workflows
- Transaction history and auditing
- Budget management
- Async/await support

---

## Development

```bash
git clone https://github.com/jackyixuan/moltmcp-openclaw.git
cd moltmcp-openclaw
pip install -e ".[dev]"
pytest
```

---

## License

[MIT](LICENSE) © 2025 MoltMCP
