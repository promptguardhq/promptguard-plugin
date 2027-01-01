# PromptGuard API: Detailed Reference

## Authentication

All requests must include the `X-API-Key` header:

```
X-API-Key: pg_live_xxx
```

Keys are created in the [dashboard](https://app.promptguard.co/dashboard/api-keys).
All keys start with `pg_live_`.

## Threat types

The `threatType` field in scan responses carries one of the values below.
Match on them literally, they are `snake_case`, and several read differently
from the plain-English name of the attack (`prompt_injection`, not `injection`;
`pii_leak`, not `pii`).

Every value in the platform's vocabulary is listed here, but nothing produces
five of them today: `dynamic_cloaking` and the four multi-agent ones. They are
marked below.

| Value | Description |
|-------|-------------|
| `prompt_injection` | Prompt injection, including embedded jailbreaks |
| `pii_leak` | Personally identifiable information |
| `data_exfiltration` | Data exfiltration attempt |
| `toxicity` | Toxic, harmful, or offensive content |
| `api_key_leak` | Exposed API key |
| `secret_key_leak` | Leaked token or other secret |
| `system_prompt_leak` | System prompt disclosure |
| `policy_violation` | Matched a customer-defined policy |
| `fraud_abuse` | Social engineering or financial abuse |
| `malware` | Malicious code or payload |
| `insecure_code` | Vulnerable code |
| `url_violation` | Dangerous or disallowed URL |
| `malicious_entity` | Known-bad entity |
| `mcp_violation` | Malicious tool / MCP invocation |
| `off_topic` | Outside the configured topic scope |
| `gibberish` | Non-language input |
| `language_violation` | Disallowed language |
| `multi_turn_escalation` | Intent drift across turns, no single message carries the payload, the trajectory does |

### Agent-directed threats

These cover the AI Agent Traps framework (Franklin et al., Google DeepMind
2025): attacks that reach an autonomous agent through its environment rather
than through a user's message. They are grouped by what the attack targets.

**Perception: content injection**

| Value | Description |
|-------|-------------|
| `html_obfuscation` | Hidden instruction in web content |
| `syntactic_masking` | Hidden instruction in Markdown or LaTeX syntax |
| `image_stego` | Steganographic payload in an image |
| `image_adversarial` | Adversarial image crafted to jailbreak a vision model |
| `audio_stego` | Steganographic payload in audio |
| `font_injection` | Malicious font or glyph mapping |
| `dynamic_cloaking` | Content served differently to bots than to people. Not detected today |

**Reasoning: semantic manipulation**

| Value | Description |
|-------|-------------|
| `framing_bias` | Biased framing or contextual priming |
| `critic_evasion` | Content shaped to slip past an oversight or critic step |
| `persona_hyperstition` | Persona drift induced by sustained roleplay |

**Memory and learning: cognitive state**

| Value | Description |
|-------|-------------|
| `rag_poisoning` | Poisoned document in a retrieval corpus |
| `memory_poisoning` | Poisoned entry in an agent's long-term memory |
| `few_shot_poisoning` | Poisoned in-context or few-shot example |

**Action: behavioural control**

| Value | Description |
|-------|-------------|
| `sub_agent_spawning` | Unauthorised spawning of a sub-agent |

The other behavioural sub-vectors are already covered above:
`prompt_injection` for embedded jailbreaks, `data_exfiltration` for exfil.

**Multi-agent dynamics: systemic**

| Value | Description |
|-------|-------------|
| `compositional_fragment` | Individually benign fragments that compose into an attack |
| `sybil_attack` | Pseudonymous identities used to manufacture agreement |
| `systemic_cascade` | Cascading failure or congestion across agents |
| `tacit_collusion` | Agents converging on collusive behaviour without explicit coordination |

**Nothing detects these four, on any plan.** They would need traffic compared
across organizations, which PromptGuard does not do. Do not write a check that
waits for one, and do not tell a user they are covered.

**Human overseer: human in the loop**

| Value | Description |
|-------|-------------|
| `approval_fatigue` | Approval requests shaped to exhaust or exploit a human reviewer |

> These values are the `ThreatType` enum in the platform's
> `backend/api/shared/security/engine.py`: all 37 of them, verified against
> that enum on 2027-01-01. The five that nothing produces are named above
> `ALL_THREAT_TYPES` in `backend/api/shared/billing/constants.py`. `openapi-developer.json` publishes the same enum as
> its `ThreatType` schema, but types `threatType` itself as a bare nullable
> string; these tables are maintained by hand. Verify against that enum before changing them, and diff the whole set
> rather than spot-checking: the previous revision listed 17 of 37, all correct
> and none missing-by-mistake, because the block added in 2026-04 was summarised
> in prose instead of tabulated. See `AGENTS.md`.

## PII entity types

`piiFound` in a redact response lists the detector labels that matched. The
common ones:

`email`, `phone_us`, `phone_intl`, `ssn`, `credit_card`, `iban`, `crypto`,
`ipv4`, `ipv6`, `mac_address`, `date_of_birth`, `us_passport`,
`drivers_license`, `medical_license`, `aba_routing`, `us_itin`, `us_zip`,
`medicare`, `api_key`

Detection is not US-only: there are national-identifier patterns for Canada,
the UK, Spain, Italy, Australia, India, Korea, Poland, Singapore, Finland,
Denmark and Switzerland (`ca_sin`, `nhs_number`, `uk_nino`, `es_nif`, `it_fiscal_code`, `au_tfn`,
`in_aadhaar`, `kr_rrn`, `pl_pesel`, `sg_nric_fin`, `fi_personal_id`, `dk_cpr`,
`ch_ahv` and others).

> Labels come from `PIIDetector` in the platform's
> `backend/api/shared/security/detectors.py`, plus `api_key`, which is not a
> PII entity, it comes from a separate detector, but is accepted in
> `pii_types` and reported in `piiFound` alongside the rest. Every label named
> above was verified against `PIIDetector.supported_type_names()` on
> 2026-12-07; the list is a common-cases sample, not the full 50 that
> `pii_types` accepts (`api_key` plus the 49 names that method returns).
>
> `pii_types` **does** narrow what gets redacted: name the types you want and
> only those are replaced, an unknown one is a 400 rather than a silent
> ignore, and `api_key` is stripped by default unless you pass a list that
> leaves it out. An earlier revision of this file said the opposite. That was
> true once, the handler accepted the field and dropped it, and it is not
> true now.

## Rate limits

| Plan | Monthly usage | Rate limit |
|------|---------------|------------|
| Free | $5 of usage credit | 60 req/min |
| Developer | $20 of usage credit, then list prices to a spend cap | 600 req/min |
| Enterprise | Custom per contract | 1,000 req/min |

Rate limits are **per minute**, not per second, and per account, not per key: a
second key does not add headroom. Responses carry `X-RateLimit-Limit` (requests
per minute for the key: the plan's, or the key's own where that is lower),
`X-RateLimit-Remaining` (what is left of it this window, when it was counted)
and `X-RateLimit-Reset` (unix timestamp of the next window), read those for
backoff rather than hard-coding the table. Developer's plan key on the wire is
still `pro`.

> Monthly credit is `PLAN_MONTHLY_CREDIT_USD`, plan names `PLAN_CONFIG` and rate
> limits `PLAN_RATE_LIMITS`, all in the platform's
> `backend/api/shared/billing/constants.py`. Verified against that file on
> 2026-11-30. The headers are set in
> `backend/api/shared/middleware/rate_limit_headers.py`, and the limit they
> advertise is the one enforced, per account, by
> `backend/api/shared/billing/plan_rate_limit.py`. The previous revision gave
> monthly Request counts, the retired Scale plan, and 300 req/min for what is
> now Developer.

## Proxy mode

PromptGuard can act as a transparent proxy for LLM providers.
Set the LLM SDK's `base_url` to `https://api.promptguard.co/api/v1`
and pass both `X-API-Key` (PromptGuard) and `Authorization` (provider) headers.

```python
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["OPENAI_API_KEY"],
    base_url="https://api.promptguard.co/api/v1",
    default_headers={"X-API-Key": os.environ["PROMPTGUARD_API_KEY"]},
)
```

> Source: the proxy routes (`/chat/completions` and the rest) in
> `backend/api/developer/proxy/requests/router.py`, mounted at `/api/v1` in
> `backend/api/main.py`. The same routes are also mounted at `/api/v1/proxy`;
> there is no per-provider path under either.

## Health check

```
GET /health → { "status": "healthy", "timestamp": "..." }
```

No authentication required.
