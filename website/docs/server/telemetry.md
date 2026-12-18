# Enterprise telemetry

Multi-tenant deployments stream sensor telemetry over Kafka using a privacy-classified
envelope (v1). The full specification, with its Avro schema and signed examples, ships with the
product.

## Topology

```
sensor (victim container, mTLS client cert bound to CID)
  └─ local JSONL durability ──▶ Kafka producer (key = cid)
                               topics: bluesink.telemetry.v1
                                        bluesink.alerts.v1
                                        bluesink.evidence.v1
                                 └─ consumers (console):
                                      per-tenant Postgres (dedup on (cid, event.id))
                                      cross-tenant indicator service (shareable.* only)
                                      usage meter (token burn / CID)
                                      DLQ: bluesink.dlq.v1
```

| Topic | Key | Retention | Notes |
|---|---|---|---|
| `bluesink.telemetry.v1` | `cid` | 7 d hot → object storage | bulk stream |
| `bluesink.alerts.v1` | `cid` | 30 d | high-signal kinds only |
| `bluesink.evidence.v1` | `cid` | 3 d hot → encrypted object store | capped payloads |
| `bluesink.dlq.v1` | `cid` | 14 d | anything unparseable/unsigned |

Delivery semantics: **at-least-once**; consumers dedup on `(cid, event.id)` — the event `id`
is a UUIDv7, time-ordered. Ordering is per-tenant via the Kafka key.

## The envelope

```json
{
  "v": 1,
  "meta": {
    "cid": "cus_7f3a2b",
    "sid": "sensor_acme-edge-04",
    "sw":  "v17.0.0+9c1e",
    "ts":  1730572800.123,
    "seq": 1042,
    "n":   3
  },
  "auth": {
    "alg": "hmac-sha256",
    "sig": "9f86d0…"
  },
  "events": [ /* 1..100 events */ ]
}
```

- Canonical form is JSON with sorted keys and no whitespace — the same bytes on every
  platform, and that's what `auth` signs. The HMAC adds end-to-end integrity that survives
  broker persistence, fan-out, and cold archives on top of mTLS transport.
- Hard ceiling **256 KiB per envelope**; producers split batches.
- `cert↔CID` binding is enforced at the ingress gateway: a compromised sensor cannot write
  into another tenant's stream.

## The privacy contract (the enterprise core)

Every `data` field is machine-classified at the sensor before it ever touches the wire:

| Class | Rule | Examples |
|---|---|---|
| `raw` | passes unchanged | counts, ports, paths, enums, IPs |
| `hash` | value → `{"sha256":…, "len":…}` | anything keyed password/secret/token/flag/credential/api_key/private/auth/cookie |
| `trunc` | 512-byte cap + marker | attacker text (tool arguments, notes) |
| `drop` | field omitted | env values, prompts, history, raw bodies, attachments |

**Consequence:** credential and flag *values* never leave a sensor in the clear — the wire
carries digests. Cross-tenant intelligence (the `shareable` block) is hash-only by
construction, so tenant evidence cannot leak through the indicator exchange. Nothing above
`raw` exists for your DLP to worry about.

## The request ledger on the wire

The [request ledger](../guide/request-ledger.md) travels as `HTTP_REQUEST` records — audit
records, never events: they are counted, shown and exported, and never feed detection. A
record carries the request line, what was served, who asked, and its **facts**: at most
eight short named statements the decoy made about the request — the persona it was being,
the class of call, the model it named — each a key from one declared vocabulary and a value
of at most 64 characters, scrubbed and capped like every ledger field. Raw request bodies
are dropped under the privacy contract and `Cookie` is hashed; a fact passes as `raw` only
because a value that cannot be proven clean is withheld. A record also carries its **hunts** —
what the request was testing for: at most five rule matches, each with the evidence it matched,
scrubbed and capped like every ledger field — and whether the request was examined at all. The
fields, their limits and the vocabulary are part of the specification that ships with the product.

## Security model

- **Enrollment** — a sensor obtains `(CID, sensor secret, mTLS client cert)`; the cert SAN
  binds `sid`; key rotation via `auth.kid`-style versioning.
- **Broker ACLs** — sensors produce only to `bluesink.*.v1` for their CID partition (or via
  an ingress gateway that owns broker credentials); the console consumer group is the only
  consumer principal. Tenants never hold broker credentials.
- **Verification is mandatory** — consumers verify `auth` before persisting;
  unsigned/mismatched payloads go to the DLQ with a reason.
- **Replay-safe** — retention windows plus idempotent consumers; the dedup table is the
  source of truth, Kafka is transport.
