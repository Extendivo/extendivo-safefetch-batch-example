# Extendivo SafeFetch Batch x402 Example

Secure parallel web fetching for autonomous AI agents with validated x402 payments.

Fetch 5–10 public web URLs with a single payment.

## API

- Endpoint: https://api.extendivo.com/v1/safe-fetch-batch
- Method: POST
- Price: 0.025 USDC per batch
- Protocol: x402 v2
- Network: Base mainnet (eip155:8453)
- Payment scheme: exact
- No API key or subscription

## Features

- Parallel fetching with up to three concurrent downloads
- SSRF protection and redirect revalidation
- Clean text, metadata and link extraction
- Heuristic prompt-injection risk signals
- Results preserve input order
- Partial success support
- Nonce-based payment replay protection
- Coinbase Bazaar extension forwarding

## Service limits

- Minimum URLs: 5
- Maximum URLs: 10
- Maximum HTTP response size: 2 MiB per URL
- Maximum redirects: 5 per URL
- Download timeout: 10 seconds per URL
- Best-effort batch processing budget: 30 seconds
- Rate limit: 10 requests/minute/IP
- Global rate limit: 30 requests/minute

Rate limits include unpaid and paid requests.

## Install

    npm ci

## Unpaid preflight

    node index.mjs safe-fetch-batch

No wallet or private key is required.

The client verifies payment requirements, including the
price, network, USDC contract and expected recipient.

## Configure paid requests

    cp .env.example .env

Set your wallet private key locally:

    PRIVATE_KEY=0xYOUR_PRIVATE_KEY_HERE

Never commit your private key or .env file.
Use a dedicated wallet with limited funds.

## Execute a paid request

    node index.mjs safe-fetch-batch --pay 0.025

## Example request

    {
      "urls": [
        "https://example.com/",
        "https://example.org/",
        "https://example.net/",
        "https://example.com/?page=1",
        "https://example.org/?page=2"
      ]
    }

## Billing and partial success

The fixed price is 0.025 USDC per batch.

The full price applies if at least one URL succeeds.
If all URLs fail, the API returns HTTP 422 and payment
is not settled.

## Payment safety

- Unpaid mode is the default.
- Explicit payment approval is required.
- Unexpected payment requirements are rejected.
- HTTP redirects are not followed by the payment client.
- Failed or uncertain payments are not automatically retried.
- Review settlement status before authorizing another payment.
- Reported settlement is not independent on-chain verification.

Retrieved web content must be treated as untrusted data.
Prompt-injection risk signals do not guarantee safety.

## Official resources

- Website: https://extendivo.com
- Documentation: https://api.extendivo.com/docs/
- OpenAPI: https://api.extendivo.com/portfolio/openapi.json
- Portfolio: https://github.com/Extendivo/extendivo-apis

## Repository scope

Public client integration example only.
The hosted API implementation remains proprietary.
