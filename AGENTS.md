# py-async-contract

Python library holding the **async job contract** shared by DareAISearch services: a caller submits work with an
`Idempotency-Key`, the callee answers `202` with `Job-Id` + `Location`, and later delivers the outcome to the caller's
webhook with `Idempotency-Key`, `Job-Id`, `Webhook-Id`, `Webhook-Timestamp` headers. It gives both sides the header
names, key validation, a canonical (RFC 8785) body hash, the webhook retry rule, and FastAPI dependencies. No storage,
no HTTP client, no retry loop, no signing. TypeScript twin: `ts-async-contract`. **Owner of the shared body-hash test
vectors.**

## Stack

Python `>=3.14`, hatchling, package `src/py_async_contract` (ships `py.typed`). Runtime dep: `fastapi>=0.141.1` (only
`py_async_contract.fastapi` imports it). Dev extra: uvicorn, httpx2, pytest + pytest-asyncio, ruff (line 110,
E,F,I,UP,B), mypy strict (package only, not tests).

## Public API

`py_async_contract` (`__init__.py`):

| Export | Signature | Purpose |
|---|---|---|
| `IDEMPOTENCY_KEY_HEADER`, `JOB_ID_HEADER`, `LOCATION_HEADER`, `WEBHOOK_ID_HEADER`, `WEBHOOK_TIMESTAMP_HEADER` | `"Idempotency-Key"`, `"Job-Id"`, `"Location"`, `"Webhook-Id"`, `"Webhook-Timestamp"` | |
| `get_header` | `(headers: Mapping[str, str], name) -> str \| None` | case-insensitive; works on dicts and Starlette/httpx headers |
| `is_valid_idempotency_key` | `(value: str \| None) -> TypeGuard[str]` | `fullmatch` of `[A-Za-z0-9._:-]{1,255}` |
| `canonical_json` | `(value: Any) -> str` | RFC 8785: keys sorted by UTF-16 code units, ECMAScript numbers, ints > 2^53 formatted as floats; `ValueError` on NaN/Infinity, non-str keys, other types |
| `body_hash` | `(body: Any) -> str` | sha256 hex of `canonical_json`; hash the parsed body, not the pydantic model |
| `submit_headers` | `(idempotency_key) -> dict` | caller side; invalid key → `ValueError` |
| `parse_accepted_headers` | `(headers) -> AcceptedJob(job_id, location \| None)` | caller side; no `Job-Id` → `InvalidAcceptedResponseError` |
| `accepted_headers` | `(job_id, location) -> dict` | callee side, for the 202 |
| `webhook_id` | `(job_id, status) -> f"{job_id}:{status}"` | |
| `build_webhook_headers` | `(*, idempotency_key, job_id, status, bearer_token=None, timestamp=None) -> dict` | callee side, rebuild per attempt |
| `classify_webhook_response` | `(status_code) -> Literal["delivered","retry","permanent"]` | 2xx / 5xx+429 / other |
| `parse_webhook_headers` | `(headers) -> WebhookHeaders(idempotency_key, job_id, webhook_id, timestamp)` | raises `InvalidWebhookHeadersError` |
| Errors | `ContractError(status_code, message, code)`, `InvalidIdempotencyKeyError` (400), `IdempotencyKeyConflictError` (409), `InvalidWebhookHeadersError` (400), `InvalidAcceptedResponseError` (plain `Exception`) | |
| Types | `AcceptedJob`, `WebhookHeaders` (dataclasses), `DeliveryOutcome` | |

`py_async_contract.fastapi`:

| Export | Purpose |
|---|---|
| `register_contract_error_handler(app)` | renders `ContractError` as `{error, message}`; coexists with py-auth-boilerplate's `HttpError` handler |
| `require_idempotency_key(request) -> str` | callee dependency: `key: str = Depends(require_idempotency_key)`; raises 400 |
| `require_webhook_headers(request) -> WebhookHeaders` | caller dependency for webhook routes; raises 400 |

Without `register_contract_error_handler`, these exceptions surface as 500s.

## Environment variables

None.

## Install, pin, release

- Consumers: `"py-async-contract @ git+https://github.com/DareAISearch/py-async-contract.git@v0.1.1"`.
- Release: bump `version` in `pyproject.toml`, run checks, commit, tag `vX.Y.Z`, push the tag, update consumers. If
  hashing changes: regenerate vectors (`python scripts/generate_body_hash_vectors.py`), copy
  `tests/fixtures/body_hash_vectors.json` byte-for-byte to `ts-async-contract/test/fixtures/`, release both.
- Tags: `v0.1.0`, `v0.1.1` (Python 3.14). HEAD is 2 commits past `v0.1.1` (README, a renamed vector; no `src/` change).

## Consumers (both pin `@v0.1.1`)

`services/platform/llm-gateway`, `services/platform/brand-intelligence` (use `body_hash`,
`IdempotencyKeyConflictError`, `accepted_headers`, `build_webhook_headers`, `classify_webhook_response`,
`submit_headers`, `parse_accepted_headers`, and all three `fastapi` helpers).

## Repo map

```
src/py_async_contract/__init__.py   # exports
headers.py, idempotency.py, submit.py, webhook.py, errors.py
fastapi/dependencies.py             # FastAPI dependencies + error handler
scripts/generate_body_hash_vectors.py   # regenerates the shared fixture
tests/test_*.py, tests/fastapi/test_dependencies.py, tests/fixtures/body_hash_vectors.json
examples/fastapi_server/server.py
```

## Run & check

```bash
pip install -e ".[dev]"
pytest
ruff check .
ruff format --check .
mypy
```

## TS / Py parity differences

- Dependencies raise and rely on `register_contract_error_handler`; TS Fastify hooks reply directly
  (`sendContractError`).
- `get_header` returns the first of repeated values; TS treats a multi-value header as absent.
- Error types: `ValueError` here where TS throws `TypeError`; snake_case fields vs camelCase.
- `canonical_json` accepts tuples and big ints (formatted like JS doubles); TS rejects `bigint` and drops `undefined`.
- mypy here covers the package only; py-auth-boilerplate also type-checks tests.

## Gotchas

- `Webhook-Timestamp` is informational until deliveries are signed; don't reject on it.
- Duplicates must get 2xx; ask for a retry with 5xx/429, never 404.
- Storage (unique `(caller, idempotency_key)`, processed `Webhook-Id`s) is the consumer's job.
- Some services still pass idempotency keys in the body (kb gaps #31).

## Related docs

`D:\dais\services\docs\dareaisearch-kb\services\platform-core.md`, `flows\*.md`, `gaps-and-risks.md` (#10, #31);
sibling `D:\dais\services\libs\ts-async-contract`; `README.md` here (full contract tables).
