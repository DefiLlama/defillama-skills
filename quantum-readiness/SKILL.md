---
name: quantum-readiness
description: >
  Assess how exposed a blockchain is to a future quantum attack, read from the
  signature and key exchange schemes it uses and the value those schemes protect.
  Use when the user asks "is X quantum safe", "post quantum readiness", "will a
  quantum computer break this chain", or wants to compare chains on quantum
  resistance.
---

# Quantum Readiness

Evaluate a chain's resistance to a quantum attacker by combining DefiLlama's
quantum readiness view with the value that would be at risk on that chain.

## Background

A large quantum computer breaks the schemes most chains rely on. Shor's
algorithm recovers a private key from a public key for ECDSA, EdDSA, Schnorr,
sr25519 and BLS, so the signatures that authorize transactions and blocks are
the real exposure. Grover's algorithm only halves the strength of a hash, and a
256 bit hash keeps a 128 bit margin, which is above the accepted floor, so
hashing is not the weak point. Readiness is therefore about signatures and key
exchange, not hashing. The risk is present now through harvest now and decrypt
later, since public keys already sit on open ledgers.

## Workflow

### Step 1 - Resolve the chain entity

If the chain slug is unknown or ambiguous, resolve it first.

```
defillama:resolve_entity
  entity_type: "chain"
  name: "<user-provided name>"
```

### Step 2 - Read the quantum readiness view

DefiLlama publishes a quantum readiness assessment per chain.

```
https://defillama.com/quantum-readiness/<slug>
```

Read it for the chain's standing and the schemes it uses for account signing,
consensus signing and key exchange.

### Step 3 - Size the exposure

Fetch the value the exposed schemes are protecting.

```
defillama:get_chain_metrics
  chain: "<slug>"
```

Use `tvl_base` as the value an exposed signature scheme guards. A higher figure
on a classical chain is a larger harvest now and decrypt later target.

### Step 4 - Classify the posture

Map what the chain uses onto a readiness band.

* classical, only quantum vulnerable schemes such as ECDSA, Ed25519 or BLS.
* partial, a quantum resistant scheme is offered but the classical one is still accepted.
* hybrid, a classical and a quantum resistant scheme are required together.
* post-quantum, only quantum resistant schemes such as ML-DSA, SLH-DSA or Falcon.

Account and consensus signatures carry the most weight, since a break there
forges transactions or blocks. Key exchange matters for recorded traffic.

### Step 5 - Report

State the readiness band, the signature and key exchange schemes behind it, the
value at risk from `tvl_base`, and whether a post quantum migration is live, in
progress or absent.

## Reference

An open methodology and a sourced per chain dataset for this assessment are
published at https://github.com/Quantova/pq-readiness under Apache 2.0.
