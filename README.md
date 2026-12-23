# trust-engine-mcp

Free MCP server from [Trust Engine AI](https://agenttrustapi.com). It answers questions agents otherwise search the web for:

- **Which AI models does this code use, and are any being retired?** `scan_for_models` finds the model ids in the
  working directory (read-only, on your machine) and checks them against the calendar. The same scan runs as a
  command (`trust-engine-mcp check`) and as a GitHub Action, without an agent.
- **Is a model we use being retired, and when?** Verified dates for Anthropic, OpenAI, Google Gemini API and Vertex AI,
  AWS Bedrock and Mistral. Each date has its official source URL and the date it was checked.
- **Why do our agents cost so much?** It reads an OpenAI or Anthropic usage/cost export **locally** and shows spend by
  model, cost drivers and the fixes you can make yourself.
- **Is a cheaper model good enough?** You get our public benchmark numbers, a savings estimate for the model pairs we
  measured, and a ready request for a free pilot on your own tasks.

Read-only. No key, no account, no telemetry. The server only sends GET requests to `agenttrustapi.com` (the
unreleased `check_payment` below also sends one POST to `api.agenttrustapi.com` when an agent calls it), with the
User-Agent `trust-engine-mcp/<version> (mcp|cli|action)` so we can count use per channel; links to agenttrustapi.com
in answers carry `?ref=mcp`, `?ref=cli` or `?ref=action` for the same reason. Nothing else is recorded or sent.

> **Honesty notes.** The retirement data is copied from vendor pages, so follow `source_url` before you act on a date.
> The benchmark is one coding agent on 27 public exercises: it compares the models fairly, but it does not predict
> results on your tasks. Savings estimates exist only for pairs we measured; for any other pair the tool gives no
> number. Nothing is sent for you: `request_pilot` drafts an e-mail that a person sends.

## Connect with one command

Needs Python 3.10+ and [`uv`](https://docs.astral.sh/uv/).

```bash
# Claude Code
claude mcp add --transport stdio trust-engine -- uvx trust-engine-mcp

# Codex CLI
codex mcp add trust-engine -- uvx trust-engine-mcp
```

Claude Desktop, Cursor and other stdio clients use this config (`claude_desktop_config.json`, `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "trust-engine": { "command": "uvx", "args": ["trust-engine-mcp"] }
  }
}
```

Claude Desktop can also install the one-file bundle `trust-engine-mcp-<version>.mcpb` from the GitHub releases.
Without uv, run `pip install trust-engine-mcp` and use the command `trust-engine-mcp`.

## Try this first

> Are we using any deprecated AI models in this repo?

> Use the trust-engine tools. We use claude-sonnet-4-5, gpt-4o and gemini-2.5-flash. Which of them are being
> retired, on which platform, and by when must we re-test? Cite the sources.

> Here is our usage export (CSV). Why are our agents so expensive? List the quick fixes we can do ourselves this week.

> Is Claude Sonnet good enough instead of Opus for coding work? Show the benchmark numbers and what we would save on
> a $4,000 monthly bill. Then tell me how to test this on our own tasks.

## Tools

| Tool | Answers |
|---|---|
| `scan_for_models(path?, texts?)` | Finds every model id from the calendar in the working directory (or in `texts` you pass) as a whole token, with `file:line` for each, plus the `check_my_models` result for those models. `path` must be inside the working directory. Limits: 20,000 files / 50 MB; single files over 1 MB (data dumps, bundles) are skipped and listed, not read; code and config files are read first, prose next. Skips `.git`, `node_modules`, `venv`, `.venv`, `dist`, `build`, `__pycache__`, `.next`, `.nuxt`, `coverage`, `.cache`, `target` and test caches, lockfiles and binaries. Never opens `.env` or `.env.*` (only `.env.example`, `.env.sample`, `.env.template`); skipped ones are listed by name |
| `check_my_models(models)` | For each model your agent uses: retirement date per platform, days left, the vendor's replacement, the source, and what to do before the date |
| `model_retirements(provider?, model?, before_date?, include_past?, text_models_only?)` | Upcoming retirements and deprecations, filtered, with sources |
| `analyze_usage(csv_text? \| rows?)` | Spend by model, top-model share, models on the retirement calendar, cost drivers, next steps. Runs offline; nothing is uploaded |
| `benchmark_results()` | Public Aider benchmark for Claude Opus, Sonnet and Haiku 5.5: tasks solved, cost per solved task, failed tasks, method and raw data |
| `estimate_switch_savings(monthly_bill_usd, from_model, to_model)` | Measured cost ratio and the arithmetic, for measured pairs only |
| `prepare_pilot_tasks(csv_text?, use_case?)` | The pilot task format (CSV template), how to pick 20-30 tasks, how to mask personal data, and an offline check of a draft |
| `request_pilot(company?, use_case?, models?, task_count?, monthly_bill_usd?, notes?)` | A draft e-mail and `mailto:` link to hello@agenttrustapi.com for a person to send |
| `pricing()` | Published prices (US$, valid from 12 Nov 2026), incl. the fixed-price 7-day test ($1,390), 24/7 watch and Bulgarian review |

What the scan does not see: model ids built at runtime (from environment variables or string concatenation), models
that are not on the calendar, and ids written in a form the calendar does not list. Aliases such as `gpt-4.1` match
the dated snapshot on the calendar (`gpt-4.1-2025-04-14`); the answer says so, because an alias can point to a newer
snapshot.

## `check_payment` — unreleased (pending owner decision 22.11)

> Not on PyPI or the MCP registry. This section describes a branch only. 22.11 gate: release only after the
> AuthZEN projection below (done 23.12); the owner's release decision is still pending.

Before an agent pays, `check_payment` asks [Agent Trust API](https://agenttrustapi.com) one question: **may this agent
make exactly this payment?** It sends one `POST https://api.agenttrustapi.com/v1/authority/payment/match` with a
`payment-authority-match-input/v1` body and returns:

| Field | Meaning |
|---|---|
| `verdict` | `ALLOW` (the delegated authority covers exactly this payment), `BLOCK` (it does not, the evidence is invalid, or `agent_id` is not the authority's subject), `REVIEW` (no complete answer: payment required, timeout, network error, unexpected response, offline mode) |
| `pay_now` | `true` only for `ALLOW`; always `false` for `BLOCK` and `REVIEW` |
| `authzen` | the same verdict as an [AuthZEN 1.0](https://openid.net/specs/authorization-api-1_0.html) Access Evaluation response (`decision` + `context`), see below |
| `reasons` | reason codes, e.g. `AUTHORITY_MATCHED`, `AUTHORITY_NOT_MATCHED`, `REQUEST_CONSTRAINT_LIMIT_EXCEEDED`, `EVIDENCE_EXPIRED`, `PAYMENT_REQUIRED_FOR_CHECK` |
| `api_result` | the API's `payment-authority-profile/v1` answer, unchanged |
| `payment_required` | on HTTP 402: the x402 v2 requirements (`scheme`, `network`, `asset`, `amount`, `pay_to`, `max_timeout_seconds`) |

Inputs: `evidence` (the normalized `authority-evidence/v1` object with its `evidence_id`, from your authority adapter,
passed unchanged), `resource` (payee/resource), `amount` (decimal string such as `"10.00"`), `asset`, `network`
(e.g. `eip155:8453`), optional `bindings` `[{kind, value}]`, `additional_constraints` `[{name, value}]`, `agent_id`
and `payment_signature`.

**Paid, and this server pays nothing.** Each check costs 0.01 USDC (10000 atomic USDC on Base, `eip155:8453`) via
x402. The tool holds no key. The first call returns `status: payment_required` with the requirements; if the owner
allows it, the agent pays with its own wallet and calls again with `payment_signature` (the base64
`PAYMENT-SIGNATURE` value). The signature is sent only as that header and is never logged, stored or returned.
Invalid evidence (HTTP 422) is not charged.

**What the verdict is.** The endpoint returns `matched: true/false` with reason codes; it does not emit
ALLOW/REVIEW/BLOCK. This tool projects the verdict with the authority rule of Agent Trust API's payment preflight
(ATA-016) and says so in `verdict_source`. It checks the delegated authority only: not raw credentials, the payee,
the asset or the payment itself; no legal guarantee, no insurance.

**AuthZEN projection.** Every result also has an `authzen` object, so a policy enforcement point that speaks
AuthZEN 1.0 can use it directly. The existing fields stay.

| `verdict` | `authzen` | What the caller must do |
|---|---|---|
| `ALLOW` | `{"decision": true}` | may pay (`pay_now: true`) |
| `BLOCK` | `{"decision": false}` | a BLOCK **MUST** stop the payment; `pay_now` is always `false` |
| `REVIEW` | `{"decision": true, "context": {"obligations": [{"id": "require_human_approval", "reason": "...", "reason_codes": [...]}]}}` | do not pay until a human approves; `pay_now` stays `false` |

Example (`REVIEW` after HTTP 402):

```json
"authzen": {
  "decision": true,
  "context": {
    "obligations": [
      {
        "id": "require_human_approval",
        "reason": "No complete authority answer (PAYMENT_REQUIRED_FOR_CHECK). Do not pay until a human approves this payment.",
        "reason_codes": ["PAYMENT_REQUIRED_FOR_CHECK"]
      }
    ]
  }
}
```

AuthZEN 1.0 defines only `decision` (boolean) and an optional free-form `context` in the response. `obligations`
is this tool's convention inside `context`, not a core AuthZEN field: a client that ignores `context` sees
`decision: true` for `REVIEW`, so it must also honour `pay_now: false` (or read the obligation) before paying.

With `TRUST_ENGINE_OFFLINE=1` it sends nothing and returns `REVIEW`. `TRUST_ENGINE_API_BASE_URL` overrides the API
host (default `https://api.agenttrustapi.com`) for testing.

## Check a repository without an agent

### Command line

```bash
uvx trust-engine-mcp check            # scan the current folder
uvx trust-engine-mcp check src --days 90
```

It prints each model found, its dates, replacement and source, and where it is used. Exit code `1` if a model found
retires within `--days` days (default 60; a date that has already passed counts), otherwise `0`.
`trust-engine-mcp` with no arguments still starts the MCP server.

### GitHub Action

```yaml
# .github/workflows/model-retirements.yml
name: model retirements
on:
  pull_request:
  schedule:
    - cron: "17 6 * * 1"   # Mondays
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: DinevDecor/trust-engine-mcp/check@v1
        with:
          days: "60"                  # default 60
          # path: "."                 # default: the whole repository
          # fail-on-retiring: "true"  # default false: warnings only
```

It adds a warning on each line that uses a model retiring within `days` and a table to the job summary. It needs no
token and posts no comments. By default the step never fails; set `fail-on-retiring: "true"` to fail it.

### Usage exports `analyze_usage` reads

Column names are matched loosely; case, spaces and separators are ignored. Only a model column is required.

- model: `model`, `model_name`, `model_id`, `snapshot_id`, `line_item` (e.g. "gpt-4o-2024-08-06, input")
- cost: `cost`, `cost_usd`, `amount`, `amount_value`, `spend`, `total_cost`
- requests: `requests`, `num_model_requests`, `n_requests`, `request_count`
- tokens: `input_tokens`, `prompt_tokens`, `n_context_tokens_total`, `uncached_input_tokens`, `output_tokens`,
  `completion_tokens`, `cache_read_input_tokens`, `input_cached_tokens`, `cache_creation_input_tokens`
- reliability: `errors`, `error_count`, `status`, `status_code`, `retries`
- other: `batch`, `service_tier`, `date`, `start_time`, `bucket_start`

## Data sources

| Data | URL | License |
|---|---|---|
| Model retirement calendar | <https://agenttrustapi.com/retirements.json> ([schema](https://agenttrustapi.com/retirements.schema.json), [Atom](https://agenttrustapi.com/retirements.atom), [page](https://agenttrustapi.com/retirements/)) | CC BY 4.0 |
| Aider model-diet benchmark | <https://agenttrustapi.com/benchmarks/aider-model-diet.json> ([report](https://agenttrustapi.com/reports/model-diet-aider/), [protocol](https://agenttrustapi.com/reports/model-diet-aider/protocol.md), [raw CSV](https://agenttrustapi.com/reports/model-diet-aider/results.csv)) | as on the report |
| Pilot task template | <https://agenttrustapi.com/pilot/tasks_template.csv> | — |

The server caches each file for 6 hours with a 10-second timeout. The package includes a snapshot of both files. If
the site is unreachable, the server uses that snapshot and says so in every answer.

## Environment

| Variable | Default | Meaning |
|---|---|---|
| `TRUST_ENGINE_OFFLINE` | `0` | `1`: never fetch; use the bundled snapshot only |
| `TRUST_ENGINE_BASE_URL` | `https://agenttrustapi.com` | data host (for testing against a local copy) |
| `TRUST_ENGINE_API_BASE_URL` | `https://api.agenttrustapi.com` | API host for `check_payment` (unreleased) |

## Development

```bash
pip install -e ".[dev]"
pytest && ruff check .
```

The tests use fixtures and a fake site. They make no network calls.

## License

Code MIT © 2026 Trust Engine AI. Retirement data CC BY 4.0. Contact: hello@agenttrustapi.com

<!-- Official MCP Registry ownership marker -->
mcp-name: io.github.DinevDecor/trust-engine-mcp
