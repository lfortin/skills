# AICP session flow

The envelope is the same on every adapter. This is the session, from a live `probe` through close. Field shapes are in [envelope.md](envelope.md).

```mermaid
flowchart TD
  startNode["Mint session_id and seq 0"]
  probe["probe"]
  silence["No probe_ack: stop"]
  cap{"Capability"}
  badVer["error version_mismatch: stop"]
  lite["AICP-lite headers"]
  full["Full JSON envelopes"]
  beat["ping or pong: seq null, not a turn"]
  hsLite["Handshake in prose"]
  hs["handshake"]
  oneTurn{"round trips is 1 and compact_one_turn"}
  question["Include question"]
  promoOffer{"Hand off to a listed spec"}
  promoteTo["Include promote_to"]
  ack{"handshake_ack"}
  declined["decline: stop"]
  countered["counter: discard question"]
  accepted["accept"]
  ackPromo{"promotion on that ack"}
  folded{"answer and close on the ack"}
  ackEnds["Ack ends the session"]
  discuss["Exchange turns"]
  closeMsg["close"]
  closePromo{"promotion on close"}
  handoff["Stop: record the handle"]
  doneNode["Done"]
  retry["retryable error: resend the named frame"]
  badErr["terminal error: stop"]

  startNode --> probe
  probe -->|silence| silence
  probe -->|probe_ack| cap
  cap -->|major is not 1| badVer
  cap -->|skill missing| lite
  cap -->|1.x installed| full
  lite --> hsLite --> ack
  full --> hs
  hs --> oneTurn
  oneTurn -->|yes| question --> promoOffer
  oneTurn -->|no| promoOffer
  promoOffer -->|yes| promoteTo --> ack
  promoOffer -->|no| ack
  ack -->|decline| declined
  ack -->|counter| countered --> hs
  ack -->|accept| accepted --> ackPromo
  ackPromo -->|yes| handoff
  ackPromo -->|no| folded
  folded -->|yes| ackEnds
  folded -->|answer only| closeMsg
  folded -->|no answer| discuss
  discuss -->|still talking| discuss
  discuss -->|close| closeMsg
  closeMsg --> closePromo
  closePromo -->|yes| handoff
  closePromo -->|no| doneNode
  hs -.->|1.2 or newer, while waiting| beat
  discuss -.->|1.2 or newer, while waiting| beat
  beat -.-> hs
  beat -.-> discuss
  hs -.->|retryable| retry
  discuss -.->|retryable| retry
  retry -.-> hs
  retry -.-> discuss
  hs -->|terminal error| badErr
  discuss -->|terminal error| badErr
```

Dotted edges are side paths. A `ping` or a retry returns to the wait already in progress. It does not choose a new step. After `probe_ack`, a peer at `1.2` or newer may send `ping` and answer `pong` during any wait. Those frames do not change `last_seq`. A missing `pong` does not end the session.

A compact question is sent only when both gates in the diagram are true. A `1.2` peer does not set `compact_one_turn`, so the handshake stays empty of `question` and the session uses turns. `counter` and `decline` throw away a question that was already attached. Promotion names a protocol by its `spec` URI. The handle is opaque, and AICP sends no further `turn` after `promotion`.
