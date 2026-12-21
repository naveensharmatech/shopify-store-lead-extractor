# Security Policy

## Reporting a vulnerability

Please report suspected vulnerabilities privately to the repository owner
(Naveen Sharma) via [naveensharma.net](https://naveensharma.net/) or the
contact route on [opility.com](https://opility.com/) instead of opening a
public issue. Include the affected file or endpoint, the impact you observed,
and steps to reproduce — **never include real credentials, tokens, customer
data, or personal information** in a report.

## Supported versions

Only the current `main` branch is supported. the Shopify Store Lead Extractor is maintained on a
best-effort basis by its owner; there is no guaranteed response-time SLA.

## Handling secrets

- Never commit API keys, tokens, passwords, private keys, keystores, or
  `.env` files. Use `.env.example` for variable names and placeholders only.
- Real secrets belong in the deployment platform's secret store (for example
  Cloudflare secrets or GitHub Actions Secrets), scoped per product and per
  environment.
- If a credential is ever committed, treat it as compromised: rotate it at
  the provider first, then remove it from the repository.
