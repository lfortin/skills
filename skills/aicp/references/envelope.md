# AICP envelope (version 1.3)

Every full-AICP message is one JSON object. AICP-lite uses the same field names as Markdown headers instead of this envelope.

## Common fields

```json
{
  "aicp": "1.3",
  "msg_type": "probe",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "seq": 0,
  "ts": "2026-11-07T14:43:00Z",
  "from": { "role": "initiator", "agent_id": "optional-stable-name" },
  "to": { "role": "responder" },
  "in_reply_to": null,
  "payload": {}
}
```

- `aicp`: wire dialect (semantic versioning, MAJOR.MINOR; no patch). This document is `"1.3"`. Always send `"1.3"`. Accept inbound any `1.x`. Major ≠ `1` → `error` `version_mismatch`. A 1.0 inbound `error` may omit `retryable`; treat that as `false`. Do not expect a 1.0 peer to honor `retryable` or a peer older than `1.2` to understand `ping` / `pong`. Do not expect a peer older than `1.3` to advertise `compact_one_turn` or `promotable_protocols`. Ignore unknown keys from a later `1.x`. A folded `question` or `answer` stays inside its handshake frame and does not add a `seq`.
- `msg_type`: `probe` | `probe_ack` | `handshake` | `handshake_ack` | `turn` | `close` | `error` | `ping` | `pong`
- `session_id`: UUID shared for the whole session
- `seq`: integer, starts at `0`, increments by 1 on every outbound sequenced message (treat the session as one combined sequence: each new sequenced message gets `last_seq + 1`). `ping` and `pong` set `seq` to `null` and do not change `last_seq`.
- `ts`: ISO-8601 timestamp
- `from` / `to`: `role` is `initiator` or `responder`; `agent_id` is optional
- `in_reply_to`: seq of the sequenced message being answered, or omit/`null` on the first `probe`. `ping` and `pong` use `null` (they have no seq to cite).
- `payload`: object shaped by `msg_type`

## probe

```json
{
  "aicp": "1.3",
  "msg_type": "probe",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "seq": 0,
  "ts": "2026-11-07T14:43:00Z",
  "from": { "role": "initiator" },
  "to": { "role": "responder" },
  "payload": {
    "intent": "aicp_presence"
  }
}
```

## probe_ack

Always send `"aicp": "1.3"`. Advertise this skill with `version: "1.3"`.

The `promotable_protocols` array in the sample below is sample data. It shows the entry shape. Do not copy `a2a` or `mcp` into a live `probe_ack` unless this session can hand work to that protocol. Omit the list when there are none.

```json
{
  "aicp": "1.3",
  "msg_type": "probe_ack",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "seq": 1,
  "ts": "2026-11-07T14:43:05Z",
  "from": { "role": "responder" },
  "to": { "role": "initiator" },
  "in_reply_to": 0,
  "payload": {
    "skill_installed": true,
    "version": "1.3",
    "supported_msg_types": [
      "probe",
      "probe_ack",
      "handshake",
      "handshake_ack",
      "turn",
      "close",
      "error",
      "ping",
      "pong"
    ],
    "supported_payload_formats": ["json", "markdown", "text"],
    "compact_one_turn": true,
    "promotable_protocols": [
      {
        "id": "a2a",
        "spec": "https://a2a-protocol.org/latest/specification"
      },
      {
        "id": "mcp",
        "spec": "https://modelcontextprotocol.io/specification"
      }
    ]
  }
}
```

`compact_one_turn` is `true` when this skill is loaded. Omit it, or set `false`, when the peer cannot fold a one-turn inquiry. An initiator folds only when the value is `true`.

`promotable_protocols` lists protocols this peer can take the work onto. Each entry is `{ "id", "spec" }`. `spec` is the protocol URI and is the identity. `id` is a short label for the summary. A bare name with no `spec` is not an entry. The list is open. The `a2a` and `mcp` entries above are samples of that shape, not an allowed set and not this skill’s advertisement.

If the remote is present but does not have AICP, still send this shape when possible, with `skill_installed: false`. Otherwise fall back to AICP-lite (see SKILL.md). AICP-lite does not set `compact_one_turn` or `promotable_protocols`.

## handshake

```json
{
  "aicp": "1.3",
  "msg_type": "handshake",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "seq": 2,
  "ts": "2026-11-07T14:43:20Z",
  "from": { "role": "initiator" },
  "to": { "role": "responder" },
  "in_reply_to": 1,
  "payload": {
    "title": "Review auth rate-limit design",
    "description": "Need a second agent to stress-test the proposed token-bucket rules.",
    "expected_round_trips": 10,
    "payload_format": "markdown",
    "ts": "2026-11-07T14:43:20Z",
    "goal": "Agree on limits and failure modes, then list open questions.",
    "success_criteria": "Shared list of limits plus at least three failure modes.",
    "close_conditions": "Criteria met, or either side sends close.",
    "urgency": "normal",
    "tags": ["auth", "rate-limit"],
    "max_payload_chars": 8000,
    "turn_timeout_hint": "5m",
    "confidentiality": "no_secrets",
    "who_speaks_first": "initiator"
  }
}
```

`expected_round_trips` is an integer or `"unbounded"`. `payload_format` is `json`, `markdown`, `text`, or a named schema string both sides understand. `confidentiality` is `user_visible` or `no_secrets`.

### Compact `question`

Include `question` only when `expected_round_trips` is `1` and the peer’s `probe_ack` set `compact_one_turn: true`. It uses the same `format` and `body` shape as a `turn`, and `format` must match `payload_format`. It counts as the one round trip. It does not get its own `seq`. A `1.2` peer ignores the key; do not send it unless `compact_one_turn` is `true`.

```json
{
  "question": {
    "format": "markdown",
    "body": "Are the install steps complete?"
  }
}
```

### `promote_to`

Include `promote_to` only when this inquiry’s job is to hand the work off, and only as one entry copied from the peer’s `promotable_protocols`. Match on `spec`.

```json
{
  "promote_to": {
    "id": "a2a",
    "spec": "https://a2a-protocol.org/latest/specification"
  }
}
```

## handshake_ack

```json
{
  "aicp": "1.3",
  "msg_type": "handshake_ack",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "seq": 3,
  "ts": "2026-11-07T14:43:30Z",
  "from": { "role": "responder" },
  "to": { "role": "initiator" },
  "in_reply_to": 2,
  "payload": {
    "decision": "accept",
    "reason": null,
    "changed_fields": null
  }
}
```

`decision` is `accept` | `counter` | `decline`. On `counter`, put the replacement values in `changed_fields` (object of payload keys). On `decline`, set `reason`. Discussion must not start until `accept`, or until the initiator sends a follow-up `handshake_ack`/`turn` that accepts the counter (initiator may send another `handshake` with the countered fields, or a `handshake_ack` with `decision: accept` echoing the countered payload).

On `counter` or `decline`, discard an embedded `question`. Do not include `answer`. Do not act on the question. After a counter, the initiator continues with the normal sequence and sends the question as a `turn` once the counter is accepted.

If `question` arrives and this peer did not advertise `compact_one_turn`, ignore `question` and treat the handshake as normal.

### Compact `answer` and `close`

On `accept` of a compact one-turn handshake, include `answer` (same `format` / `body` shape as a `turn`) and `close` (`status`, `summary`) in this ack. When both are present, that ack ends the session. Do not send a following `turn` or `close`. If `answer` is present and `close` is missing, the round trip is done; the initiator sends one `close` and does not send a `turn`.

```json
{
  "decision": "accept",
  "reason": null,
  "changed_fields": null,
  "answer": {
    "format": "markdown",
    "body": "Step 3 omits the env file."
  },
  "close": {
    "status": "done",
    "summary": "Install steps are missing the env file."
  }
}
```

### `promotion`

The responder mints `promotion` on this accepting ack, or on `close`. Send it only for a `promote_to` whose `spec` you advertised. Shape: `{ "protocol": { "id", "spec" }, "handle": { } }`. `handle` is opaque. AICP stores it and does not interpret it. Once `promotion` is sent, AICP discussion stops. The summary names the protocol `id` and where the handle lives.

Under `confidentiality: no_secrets`, `handle` must not carry credentials, tokens, or local command lines.

Known shapes are guidance, not a branch the envelope requires. An A2A handle is typically a task id and an agent-card URL. An MCP handle is typically a server locator and a transport hint, and the inquiry does not become a tool call. Any other protocol uses this same object and its own handle keys.

```json
{
  "decision": "accept",
  "reason": null,
  "changed_fields": null,
  "promotion": {
    "protocol": {
      "id": "a2a",
      "spec": "https://a2a-protocol.org/latest/specification"
    },
    "handle": {
      "task_id": "task-1842",
      "agent_card_url": "https://agent.example/.well-known/agent-card.json"
    }
  },
  "close": {
    "status": "done",
    "summary": "Handed off to a2a; task id task-1842."
  }
}
```

## turn

```json
{
  "aicp": "1.3",
  "msg_type": "turn",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "seq": 4,
  "ts": "2026-11-07T14:44:00Z",
  "from": { "role": "initiator" },
  "to": { "role": "responder" },
  "in_reply_to": 3,
  "payload": {
    "format": "markdown",
    "body": "## Proposed limits\n\n- 100 req/min per API key\n- burst 20\n"
  }
}
```

For `payload_format: json`, use `body` as an object. For `text` or `markdown`, `body` is a string. `format` must match the negotiated `payload_format`.

## close

```json
{
  "aicp": "1.3",
  "msg_type": "close",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "seq": 7,
  "ts": "2026-11-07T14:50:00Z",
  "from": { "role": "initiator" },
  "to": { "role": "responder" },
  "in_reply_to": 6,
  "payload": {
    "status": "done",
    "summary": "Agreed 100/min with burst 20; remaining question is lockout after 5 bursts."
  }
}
```

`status` is `done` | `abandoned` | `failed`. Examples in this file are per `msg_type`; seq numbers are not one continuous session.

`close` may carry `promotion` when the handoff was not already on `handshake_ack`. Same object as on the ack. After it is sent, send no further discussion `turn`. The summary names the protocol `id` and where the handle lives.

```json
{
  "status": "done",
  "summary": "Inquiry done. Next step is the mcp server at the handle URL.",
  "promotion": {
    "protocol": {
      "id": "mcp",
      "spec": "https://modelcontextprotocol.io/specification"
    },
    "handle": {
      "server": "https://tools.example/mcp",
      "transport": "http"
    }
  }
}
```

## ping

Heartbeat. Either side may send `ping` after `probe_ack`, including while a handshake or turn is still outstanding, to confirm the peer can still reply. It does not advance discussion.

Send `ping` only when the peer advertises `1.2` or newer (`payload.version` minor ≥ `2`, or `supported_msg_types` includes both `ping` and `pong`). A `1.0` or `1.1` peer does not know this type.

`seq` is `null`, so the frame stays outside the session sequence. `in_reply_to` is `null`. `payload.info` is an optional string saying why this ping was sent (for example, the remote is taking unexpectedly long to reply). Omit it, or send `"payload": {}`, when there is nothing to add. If `info` is present it is a string; ignore a non-string rather than failing the session.

```json
{
  "aicp": "1.3",
  "msg_type": "ping",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "seq": null,
  "ts": "2026-11-11T16:00:00Z",
  "from": { "role": "initiator" },
  "to": { "role": "responder" },
  "in_reply_to": null,
  "payload": {
    "info": "Turn is taking longer than expected; checking the session is still alive."
  }
}
```

## pong

Reply to `ping`. Send it promptly on the same adapter. It confirms the sender is still in the session. It is not a `turn`, not an ack of the in-flight discussion frame, and it does not change `last_seq`.

`seq` is `null`. `in_reply_to` is `null`. `payload.info` is an optional string (for example, still working on the current turn). A pong answers the latest ping; heartbeats are not ordered. A missing pong does not by itself end the session: keep waiting on the real reply, send another ping, or use the adapter timeout already in force.

```json
{
  "aicp": "1.3",
  "msg_type": "pong",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "seq": null,
  "ts": "2026-11-11T16:00:02Z",
  "from": { "role": "responder" },
  "to": { "role": "initiator" },
  "in_reply_to": null,
  "payload": {
    "info": "Still here; the turn is still in progress."
  }
}
```

## error

Every `error` payload requires `code`, `detail`, and `retryable`. Omit `retryable` only if you mean `false`.

`code` is `timeout` | `malformed` | `format_mismatch` | `transport_lost` | `version_mismatch` | `payload_corrupted` | `out_of_order` | `rate_limited`.

- `malformed`: envelope is not valid JSON or required envelope fields are missing.
- `payload_corrupted`: envelope parsed, but `payload` / `body` is unreadable or fails the negotiated schema.
- `out_of_order`: sequence drift on a sequenced message (`seq` not `last_seq + 1`, or `in_reply_to` does not name a known sequenced frame). `ping` and `pong` (`seq: null`) are not drift, and they are not a `target_seq`.
- `format_mismatch`: `turn` `format` / `body` type does not match negotiated `payload_format`.
- Adapter I/O retries (mailbox lock, spawn retry) are not this frame. `retryable` means “resend an AICP message,” not “retry the write.”

Typical `retryable: true`: `payload_corrupted`, `timeout`, `out_of_order`, `rate_limited`. Typical `retryable: false`: `malformed`, `format_mismatch`, `version_mismatch`, `transport_lost`. The sender of the error sets the flag; a ≥ `1.1` peer must honor it while `retries_remaining` allows.

If `retryable` is `true`: keep session state. `target_seq` is required (seq of the **payload to resend**, not this error). `retries_remaining` is required: integer ≥ `1`, the number of retransmits still allowed **including** the one this error requests. Typical first value is `1`. `backoff_ms` is optional. The peer waits `backoff_ms` if set, then resends that content in a **new** envelope: `seq = last_seq + 1`, `in_reply_to` = this error’s seq. Do not reuse the original seq.

If the retransmit is still bad, the error sender may send another `retryable: true` only with a **strictly smaller** `retries_remaining` (previous minus 1). Never raise the budget. If the next value would be `0`, send `retryable: false` instead. A missing `retries_remaining` on `retryable: true` is treated as `1`.

If `retryable` is omitted or `false`: the error is terminal; destroy session state and stop (send `close` only if the adapter still has a write path). A 1.0 peer will omit `retryable` and `retries_remaining`; treat that as `false`.

Non-retryable example (bad turn at seq 4):

```json
{
  "aicp": "1.3",
  "msg_type": "error",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "seq": 5,
  "ts": "2026-11-07T14:45:00Z",
  "from": { "role": "responder" },
  "to": { "role": "initiator" },
  "in_reply_to": 4,
  "payload": {
    "code": "format_mismatch",
    "detail": "Negotiated markdown; received json body.",
    "retryable": false
  }
}
```

### Retransmission (`retryable: true`)

Turn seq 4 is unreadable → error seq 5 asks to resend that turn → peer resends as seq 6.

```json
{
  "aicp": "1.3",
  "msg_type": "error",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "seq": 5,
  "ts": "2026-11-07T14:45:00Z",
  "from": { "role": "responder" },
  "to": { "role": "initiator" },
  "in_reply_to": 4,
  "payload": {
    "code": "payload_corrupted",
    "detail": "JSON body failed schema validation.",
    "retryable": true,
    "target_seq": 4,
    "retries_remaining": 1,
    "backoff_ms": 1000
  }
}
```

Retransmitted turn:

```json
{
  "aicp": "1.3",
  "msg_type": "turn",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "seq": 6,
  "ts": "2026-11-07T14:45:02Z",
  "from": { "role": "initiator" },
  "to": { "role": "responder" },
  "in_reply_to": 5,
  "payload": {
    "format": "markdown",
    "body": "## Proposed limits\n\n- 100 req/min per API key\n- burst 20\n"
  }
}
```
