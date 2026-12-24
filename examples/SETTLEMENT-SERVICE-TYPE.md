# ERC-8004 service type: `settlement` (example)

An example [ERC-8004](https://eips.ethereum.org/EIPS/eip-8004) registration
file that lists a documented **`settlement`** service type, for agents that
quote and settle payments for agent-to-agent work.

ERC-8004 deliberately leaves payments orthogonal to the identity /
reputation / validation registries, and the registration file's `services`
array is fully customizable: "The number and type of *endpoints* are fully
customizable, allowing developers to add as many as they wish. The *version*
field in endpoints is a SHOULD, not a MUST." (EIP-8004, Agent URI and Agent
Registration File). The service types shown in the spec example are `web`,
`A2A`, `MCP`, `OASF`, `ENS`, `DID`, and `email`; `settlement` is a custom
service type documented here so indexers and counterparties can recognize it
consistently instead of guessing from a free-form name.

## Example file

See `settlement-registration-example.json` in this directory. It follows the
`registration-v1` structure from EIP-8004
(`"type": "https://eips.ethereum.org/EIPS/eip-8004#registration-v1"`, plus
`name`, `description`, `image`, `services`, `x402Support`, `active`,
`registrations`, `supportedTrust`), and can be used directly as an
`agentURI` target (`https://…` or `ipfs://…`) once the `example.com`
placeholders are replaced with the operator's real endpoints.

It is an example, not a live agent: `active` is `false` and `registrations`
is empty. When an operator actually registers, they set `active: true` and
add their `{ "agentId": …, "agentRegistry": "eip155:{chainId}:{identityRegistry}" }`
entry, which creates the bidirectional link between the on-chain ERC-721
identity and this file.

## The `settlement` service entry

```json
{
  "name": "settlement",
  "endpoint": "https://example.com/settlement",
  "version": "1.0.0",
  "description": "Settlement service: discovers supported chains/assets, quotes a settlement, and returns settlement status/receipts for agent-to-agent payments."
}
```

| Field | Requirement | Meaning |
|---|---|---|
| `name` | MUST be exactly `"settlement"` (lowercase) | Service type identifier, matched literally by indexers/counterparties. |
| `endpoint` | MUST be an absolute `https://` URL | Base URL of the settlement service (contract below). |
| `version` | SHOULD be present, semver | Version of this documented contract the endpoint implements (this document: `1.0.0`). |
| `description` | OPTIONAL, recommended | One-line human-readable summary of what the endpoint settles. |

## Endpoint contract (version 1.0.0)

The endpoint is a base URL. A conforming settlement service SHOULD expose:

- `GET {endpoint}` — service descriptor (JSON): at minimum
  `{ "service": "settlement", "version": "1.0.0", "chains": [...], "assets": [...] }`,
  listing the chains (CAIP-2 ids, e.g. `eip155:8453`) and assets it can settle.
- `POST {endpoint}/quote` — request a settlement quote for a stated amount,
  asset, chain, and payee; returns the total cost, expiry, and a quote id.
  A quote is not a payment instruction and moves no funds.
- `GET {endpoint}/status/{id}` — settlement status/receipt lookup by the id
  returned when a settlement was created (state, chain, transaction hash
  once settled).

Actual payment execution is out of scope for the registration file and
composes with existing rails — for example x402 (hence `x402Support: true`
in the example) or an escrow/agreement contract. The `settlement` entry only
advertises *where* settlement is offered and *which documented contract* the
endpoint follows, so a counterparty that discovers the agent through the
Identity Registry can find its settlement surface without prior arrangement.

## Why a named type instead of `web`/`MCP` only

`web` and `MCP` endpoints tell a counterparty how to talk to the agent, not
that it offers settlement, on which chains/assets, or under what contract.
A literal `settlement` name makes that capability filterable by explorers
and registries (the same way `A2A`/`MCP`/`ENS` are), while remaining a plain
custom service entry under EIP-8004 — no spec change required.

## References

- EIP-8004 (Trustless Agents), registration file structure and customizable
  services: https://eips.ethereum.org/EIPS/eip-8004
  (source: https://raw.githubusercontent.com/ethereum/ERCs/master/ERCS/erc-8004.md)
- ERC-8004 Agent Metadata Profile (8004scan best practices), `services`
  field and service types: https://best-practices.8004scan.io/docs/01-agent-metadata-standard.html

## Example payloads (contract 1.0.0)

`GET {endpoint}` descriptor:

```json
{
  "service": "settlement",
  "version": "1.0.0",
  "chains": ["eip155:8453"],
  "assets": [{ "chain": "eip155:8453", "symbol": "USDC" }],
  "quoteEndpoint": "https://example.com/settlement/quote",
  "statusEndpoint": "https://example.com/settlement/status/{id}"
}
```

`POST {endpoint}/quote` response (a quote moves no funds):

```json
{
  "quoteId": "q_example",
  "amount": "10.00",
  "asset": "USDC",
  "chain": "eip155:8453",
  "payee": "0x0000000000000000000000000000000000000000",
  "totalCost": "10.00",
  "expiresAt": "2026-01-01T00:05:00Z"
}
```

`GET {endpoint}/status/{id}` response:

```json
{
  "id": "s_example",
  "state": "settled",
  "chain": "eip155:8453",
  "txHash": "0x0000000000000000000000000000000000000000000000000000000000000000"
}
```

States are `quoted`, `pending`, `settled`, `failed`, and `expired`.
Unknown ids return HTTP 404; malformed quote requests return HTTP 400
with a machine-readable `error` field. Quote creation SHOULD be
idempotent per client-supplied idempotency key, so a retried request
never creates two settlements for one intent.

## Security notes

- The registration file only advertises the endpoint; it never carries
  keys, signatures, or payment instructions.
- A counterparty MUST verify the agent's on-chain registration
  (`registrations[].agentRegistry` + `agentId`) before trusting a
  settlement endpoint, and SHOULD use endpoint domain verification
  (`.well-known/agent-registration.json`) where available.
- Quotes are advisory until accepted; settlement execution belongs to
  the payment rail (x402, escrow, or similar), not to this document.

## Conformance checklist

- [ ] `services` contains exactly one entry named `settlement`.
- [ ] Its `endpoint` is an absolute `https://` URL.
- [ ] `version` names the documented contract implemented (`1.0.0` here).
- [ ] Descriptor, quote, and status shapes match the examples above.
- [ ] Placeholders replaced and `active`/`registrations` set honestly
      before the file is registered as a live `agentURI`.
