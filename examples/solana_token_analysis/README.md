# Solana Token Analysis with OpenGradient LLM

Analyzes Solana tokens using verifiable LLM inference on OpenGradient's
decentralized network. Fetches live data from DexScreener and returns
a risk assessment with an onchain transaction hash as proof of execution.

## Setup

pip install -r requirements.txt

## Configure

export OG_PRIVATE_KEY="0x..."

## Run

python main.py

## Output

Wallet: 0x...
Token: BONK | Price: $0.000012
Liquidity: $2,500,000 | Volume 24h: $890,000

Running verifiable inference on OpenGradient network...

--- Analysis: BONK ---
TX Hash: 0x...
BONK shows strong liquidity and healthy buy pressure...
