# AICP examples

Short happy paths. Envelopes abbreviated where the shape is already in [references/envelope.md](references/envelope.md).

## Subagent — one round trip

User: “Ask a nested agent whether this README’s install steps are complete.”

1. Adapter: Subagent (whatever task/subagent tool the host provides). `session_id` minted. `seq` 0 `probe` with `"aicp": "1.3"` in the first spawn prompt.
2. Nested agent returns `probe_ack` with `"aicp": "1.3"`, `skill_installed: true`, `version: "1.3"`, `compact_one_turn: true`.
3. Resume the same nested agent with one `handshake`: title “README install completeness”, description “Confirm missing install steps”, `expected_round_trips`: `1`, `payload_format`: `markdown`, and `question.body` set to the README excerpt.
4. `handshake_ack` is `accept`, with `answer` listing the gaps and `close` `status: done` plus a one-line summary. That ack ends the session.

If `compact_one_turn` is missing or `false`, keep the full sequence: handshake, accept, a `turn` for the excerpt, a `turn` for the gaps, then `close`.

## Mailbox — ~10 round trips

User: “Work with the other agent via `./aicp-shared` on the rate-limit design.”

1. Adapter: Mailbox. Session dir `aicp/<session_id>/` under that shared root (or `./aicp/<session_id>/` if they did not name a root).
2. Append `probe` (`"aicp": "1.3"`) to `to-responder.jsonl`. After `probe_ack` appears on `to-initiator.jsonl`, continue. Always send `"aicp": "1.3"`; accept inbound any `1.x`.
3. Handshake: `expected_round_trips`: `10`, `payload_format`: `markdown`, `who_speaks_first`: `initiator`. Do not fold; this inquiry is not one round trip.
4. Ten `turn` pairs, each a new JSONL line, `seq` increasing, `in_reply_to` set.
5. If a turn runs long and the peer advertised `1.2` or newer, either side may append `ping` with `seq: null` and optional `payload.info`. The other side appends `pong` with `seq: null` and optional `payload.info`. Neither line changes `seq`.
6. Either side appends `close` when success criteria are met.

## Human-as-relay — compact one turn

User: “Paste this to the other chat and bring back one answer: is the install section complete?”

1. Adapter: human-as-relay. Show a fenced `probe` with `"aicp": "1.3"`. Wait for the pasted `probe_ack`.
2. `probe_ack` has `compact_one_turn: true` and `version` minor ≥ `3`.
3. Show one `handshake` with `expected_round_trips`: `1` and `question` set to the install question. That is the second block the user pastes to the other chat.
4. The pasted `handshake_ack` is `accept`, with `answer` and `close`. Show the user the summary. Do not ask for another paste.

That is four envelopes. A missing `compact_one_turn` flag means the full sequence instead.

## Human-as-relay — degraded AICP-lite

User: “I have another chat in a different product. Get it to review this error message.”

1. Adapter: human-as-relay. Show a fenced `aicp` `probe`. User pastes it over; pastes back a prose “yes I’m here” with no JSON.
2. Treat as `skill_installed: false`. Tell the user the session is AICP-lite. Do not fold and do not promote.
3. Send Markdown handshake headers (Title, Description, Expected round trips: `1`, Payload format: `text`, Timestamp).
4. After the other side agrees, send the error message as the first turn. User pastes the review back. `close` locally with summary; offer a `close` block to paste if the other side can take it.

## Promotion — handoff on close

User: “Ask the other agent to take this review, and if it speaks something heavier, move the work there.”

1. `probe_ack.promotable_protocols` includes `{ "id": "mcp", "spec": "https://modelcontextprotocol.io/specification" }`. The user asked for the handoff, so the handshake sets `promote_to` to that entry. Match on `spec`.
2. The responder accepts. The `close` carries `promotion`: the same `protocol`, plus an opaque `handle` such as `{ "server": "https://tools.example/mcp", "transport": "http" }`. The summary names `mcp` and that URL.
3. Stop. Do not send another AICP `turn`. Show the user the summary and the handle. Do not put a token or a local command in the handle.
