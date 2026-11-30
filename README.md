# Guarani Verify: AI code review and security verification

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16112/badge)](https://www.bestpractices.dev/en/projects/16112)
[![Test](https://github.com/guarani-llc/guarani-verify-action/actions/workflows/test.yml/badge.svg)](https://github.com/guarani-llc/guarani-verify-action/actions/workflows/test.yml)

Guarani Verify applies versioned policy rules to verification findings and returns `CLEARED` or `HOLD`. The same findings and policy produce the same verdict.

**Guarani AI is in private beta.** The official Private Beta clients are published on npm as [@guarani-ai/cli](https://www.npmjs.com/package/@guarani-ai/cli) and [@guarani-ai/sdk](https://www.npmjs.com/package/@guarani-ai/sdk), and on PyPI as [guarani-ai](https://pypi.org/project/guarani-ai/). Remote execution at [https://api.guarani-llc.com/v1](https://api.guarani-llc.com/v1) requires a `GUARANI_TOKEN` issued to a provisioned Private Beta workspace. Installing a client does not provision service access. This action fails if it cannot obtain a valid verification result.

## Official interfaces and status

- [Guarani AI website](https://guarani-llc.com/en/) and [documentation](https://guarani-llc.com/en/docs)
- [Guarani Verify on GitHub Marketplace, v1.0.2](https://github.com/marketplace/actions/guarani-verify-ai-security-pr-review)
- [OpenSSF Best Practices Passing](https://www.bestpractices.dev/en/projects/16112)
- [npm CLI: @guarani-ai/cli](https://www.npmjs.com/package/@guarani-ai/cli)
- [npm SDK: @guarani-ai/sdk](https://www.npmjs.com/package/@guarani-ai/sdk)
- [PyPI: guarani-ai](https://pypi.org/project/guarani-ai/)
- [OpenAPI 3.1 specification](https://guarani-llc.com/openapi.json)
- [System status](https://status.guarani-llc.com) and [status JSON](https://status.guarani-llc.com/status.json)

The organization's CI token exercises a transport fixture on the public API. Its wire response includes `execution_mode: ci_contract_fixture` and `analysis_performed: false`. Use a provisioned analysis tenant for release decisions.

## GitHub Action

The behavior described here applies to this revision. Marketplace v1.0.2 predates the analysis check. For a required release check, pin a reviewed commit that contains the check. The example below runs a copy of this action from the pull request's trusted base, once that base contains the fix. The action submits the pull request ref for analysis. In another repository, use the full action reference pinned to the reviewed commit.

Store the provisioned token as the `GUARANI_TOKEN` repository secret and define the selected profile in `guarani.yml`.

```yaml
name: Guarani release verification
on: pull_request

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.base.sha }}
          persist-credentials: false
      - uses: ./
        with:
          token: ${{ secrets.GUARANI_TOKEN }}
          profile: pull-request
```

The action uses an installed `guarani` CLI when available and otherwise calls REST. In the default `release` mode, the completed result must explicitly contain the JSON boolean `analysis_performed: true`. A fixture, simulation or dry-run execution mode prevents release approval, even when the flag is true. Older CLI projections may omit the flag or execution mode. In that case the action retrieves the same run from the configured API to recover evidence. If the stored run also lacks proof, the step fails and leaves the release outputs empty.

| Mode | Completed result | Step | Outputs |
| --- | --- | --- | --- |
| `release` | Confirmed analysis, `CLEARED` | Pass | `id`, `verdict=CLEARED`, `findings_count` |
| `release` | Confirmed analysis, `HOLD` | Fail | `id`, `verdict=HOLD`, `findings_count` |
| `release` | Fixture or unconfirmed analysis | Fail | Empty |
| `contract` | Valid completed API response | Pass | `id` only |

Configure `mode: contract` explicitly for a connectivity check with its own CI job name. Use the default release mode for branch protection or a deployment gate. Contract mode emits no findings or release verdict. An unavailable service, invalid result or authentication failure fails either mode.

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `token` | Yes | | Workspace access token (`GUARANI_TOKEN`). |
| `mode` | No | `release` | `release` enforces verified analysis. `contract` tests the integration. |
| `profile` | No | `pull-request` | Profile defined in `guarani.yml`. |
| `repo` | No | `${{ github.repository }}` | Repository in `owner/name` format. |
| `ref` | No | `${{ github.ref }}` | Git ref to verify. |
| `report` | No | `github` | Accepted for compatibility; external reports are not published. |
| `api_url` | No | `https://api.guarani-llc.com/v1` | REST API base URL. |

Confirmed analysis findings are emitted as GitHub Actions annotations in release mode. The token is sent to the configured API URL. HTTPS is required except for a local reference server.

REST requests require TLS 1.2 or later, OpenSSL security level 2 and valid server certificates. The action refuses to run with `NODE_TLS_REJECT_UNAUTHORIZED=0`. Both CLI invocations receive these TLS defaults through `NODE_OPTIONS` and certificate verification is enabled. Install only a trusted Node.js CLI that uses the standard TLS defaults; an external executable can override its own environment or connection options. Local HTTP is available only when explicitly selecting a loopback API URL for testing.

Run the tests with `node --test`. The HTTPS tests use the `openssl` command to create temporary certificates and check that weak keys, old protocols and invalid certificates are rejected before credentials reach the server.

## CLI example from the documentation

To inspect the raw response from the published CLI with a provisioned workspace token, run:

```sh
guarani verify --repo acme/core-api --ref HEAD --profile pull-request --json
```

The published beta CLI sets its exit status from the wire verdict. Use the action's release mode for a required check. Its evidence check also covers responses from the CLI.

Example configuration from the [documentation](https://guarani-llc.com/en/docs#configuration):

```yaml
# guarani.yml
version: 1
project: acme/core-api

profiles:
  pull-request:
    checks: [architecture, contracts, performance, security]
    tests: generate-missing
    hold_on: [blocking]
  release:
    checks: [architecture, contracts, performance, security, tests]
    mobile: checkout
    hold_on: [blocking, flaky-device]

budgets:
  latency_p95_ms: 450
  memory_mb: 512

mesh:
  policy: balanced  # latency | balanced | cost
  providers: [azure-openai, amazon-bedrock, google-gemini-enterprise, gpu-open-weight]
  residency: us     # us | eu
  daily_budget_usd:
    payments: 66
    search: 60

mobile:
  suites:
    checkout:
      framework: maestro
      path: e2e/checkout
  devices: [pixel-10, iphone-17, galaxy-s25]
  retries: 1
```

The configuration above is sample data and must be adapted to your workspace.

## Support

See [Guarani AI documentation](https://guarani-llc.com/en/docs) or contact sylvain@guarani-llc.com. Report bugs and request features through [GitHub Issues](https://github.com/guarani-llc/guarani-verify-action/issues). See the [contribution guidelines](https://github.com/guarani-llc/.github/blob/main/CONTRIBUTING.md) for the pull request process, and the [security policy](https://github.com/guarani-llc/.github/blob/main/SECURITY.md) for private vulnerability reports.
