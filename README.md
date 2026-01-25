# ours.social

A decentralized social network where data belongs to the user, not the platform.

No one has the right to own a social network — it can only be shared.

> A nonfree program is a tool of unjust power.  
> — Richard Stallman[](https://www.gnu.org/philosophy/free-sw.html)

With software there are two models: either you use the program, or the program uses you.

## Why

Social networks are critical infrastructure: opinions are formed there, discussions are held, movements are born. It is unacceptable for this to be controlled by companies or governments.

**Goal:** create a free social network that will belong to users and function as infrastructure. Free from the power of companies, governments, and privileged groups.

## Core Principles

- **User-owned data** — content belongs to the author. No one can delete, hide, or monetize someone else's data
- **Immutable** — once published, forever on the network. Events are not deleted
- **Post-quantum cryptography** — identity must be preserved even after sufficiently powerful quantum computers are created
- **Federated** — nodes instead of a monolith
- **Transparency** — no hidden algorithms, shadow bans, or selling attention
- **Open source** — code is always open
- **No tracking** — the project does not collect user behavior data

---

## Architecture

### Nodes

Multiple processes, shared database.

Possible processes:
- **Web Node** — web interface, signature validation
- **Sync Node** — event synchronization between nodes
- **Attestation Node** — L0 attestations

**Web Node:**
- Fast response (< 100ms)
- `GET` — data requests, no authorization required
- `PUT` — signed events, requires valid signature

**Sync Node:**
- Maintains peer table (node_id = blake3(pk))
- Periodically synchronizes events
- Conflicts: last-write-wins by event_id

### Identity

**Login** — authentication method:
- Dilithium key (from seed phrase)
- zk login (Google, Apple) — see ZK_LOGIN.md
- ID = blake3(login_type || login_value)

**User** — profile:
- Created by CreateUser event
- Can have multiple Logins (different devices, authentication methods)
- username is not unique; for uniqueness — domain binding

**Binding a new Login to User:**
- QR scan from existing device
- Existing Login signs AddLoginEvent
- Recovery: seed phrase

### Events

Typed schema. Each event is signed by a Login:

```rust
struct Event {
    id: EventId,        // blake3(login_id || event_type || root_id || prev_id || blake3(payload))
    user_id: UserId,    // reference to user (and to CreateUser event)
    login_id: LoginId,  // who signed
    claimed_at: u64,    // client timestamp
    received_at: u64,   // node timestamp (validated for proximity to claimed_at)
    event_type: EventType,
    payload: BLOB,
    signature: Signature,
    root_id: BLOB,      // ID of shard root event
    prev_id: BLOB,      // ID of previous event in shard
}

enum EventType {
    // Identity
    CreateUser,
    AddLogin,       // bind Login to User
    
    // Content
    Post,
    EditPost,
    Reaction,
    Comment,
    DeletePost,
    
    // Reputation
    Attestation,
    AttesterVote,
}
```

**Sorting:** `ORDER BY event_id`

**Edit conflicts:** last-write-wins by event_id

```
Post (id=X)

EditPost A (prev=X, event_id=aaa)
EditPost B (prev=X, event_id=bbb)
     
Result: EditPost B (bbb > aaa)
```

**Idempotency:** achieved through event_id structure:

```
event_id = blake3(login_id || event_type || root_id || prev_id || blake3(payload))
```

If a user sends an event with the same content referencing the same previous event, we consider it a duplicate and return the stored one. This also guarantees that two nodes receiving the same event simultaneously will sync it without loss.

### Sharding

Events form chains to ensure causality:
- `root_id` — ID of the chain's root event
- `prev_id` — ID of the previous event in the chain

**Example: lifecycle of a post**

| # | Event | root_id | prev_id | Explanation |
|---|-------|---------|---------|-------------|
| 1 | CreateUser | — | — | Account creation |
| 2 | Post A | CreateUser.id | None | User's first post |
| 3 | Post B | CreateUser.id | Post A.id | Second post, continues the chain |
| 4 | EditPost B.1 | Post B.id | None | Edit — new chain from the post |
| 5 | EditPost B.2 | Post B.id | EditPost B.1.id | Next edit |
| 6 | DeletePost B | Post B.id | None | Deletion — separate chain |

Each post becomes a root for its own chains (edits, comments, reactions).

---

## Reputation & Governance

### Attestation System

Two-layer model for Sybil protection without KYC:

**Layer 0 — Self-evident (verified by node):**
- `ProofOfWork` — spent CPU, verified mathematically
- `WalletSignature` — proved address ownership
- `Domains` — proved web3/web2 domain binding
- `WebOfTrust` — vouches from users with reputation

**Layer 1 — External providers (voted):**
- GitHub, Orchid, custom services
- Added/removed by community vote

### Reputation Calculation (DRAFT)

```
1. L0_rep = sum(Layer 0 attestations)
2. attester_weight = sum(votes × voter_L0_rep) / total_L0_rep
3. total_rep = L0_rep + sum(L1_attestations × attester_weight)
```

No recursion — Layer 1 attesters affect reputation, but their weight is determined only by Layer 0.

### Voting

- **Quadratic Voting** — votes cost quadratically more
- **Web of Trust** — vouches from existing users
- **Liquid Democracy** — delegated voting, revocable

---

## Governance

### Constitution (immutable after launch)

Technical principles embedded in the architecture:

- Data belongs to the user
- Code is always open
- No central control over identity
- Encryption cannot be weakened
- Protocol is backward compatible

### Community Guidelines (mutable)

Moderation rules, evolving through voting. Different communities may have different guidelines.

---

## Technologies

| Component | Technology |
|-----------|------------|
| Language | Rust |
| Async runtime | Tokio |
| Web server | Axum (HTTP/2) |
| P2P transport | Quinn (QUIC) |
| Serialization | serde + CBOR (ciborium) |
| Database | Turso (libSQL) |
| Signature | Dilithium (post-quantum) |
| Hashing | BLAKE3 |

---

## Roadmap

### MVP
- [ ] Login/User identity model
- [ ] Basic events (post, reaction, comment)
- [ ] Web Node (GET/PUT)
- [ ] Sync Node (peer discovery, event sync)
- [ ] Layer 0 attestations (PoW)

### v1
- [ ] Domain binding (web2 DNS, web3 ENS/etc)
- [ ] Layer 1 attesters + voting
- [ ] Private/encrypted posts
- [ ] Chats and group chats
- [ ] Mobile/desktop app

### Future
- [ ] zk login
- [ ] Bridges to Nostr/ActivityPub
- [ ] Tips (ETH L2, Kaspa, Lightning?)
- [ ] DAO for governance

---

## License

Open source. AGPL v3 license.

---

## Contact

https://t.me/lev_roskoshin
lroskoshin@gmail.com
