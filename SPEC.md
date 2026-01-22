# Decentralized Wiki Protocol Specification

Version 0.1.0 (Draft)

## Overview

This document specifies a decentralized wiki protocol where:

- Content is stored as content-addressed IPLD objects
- Curators maintain signed indices of their chosen article versions
- Replication happens via append-only logs pushed to followers
- Optional hubs provide convenience features (hosting, discovery, UI)

## Layer 1: Identity

Identities are Ed25519 keypairs, represented as `did:key` identifiers.

```
did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK
```

The public key is embedded in the DID itself, making verification self-contained.

### Key Generation

- Algorithm: Ed25519
- Encoding: Multibase (base58-btc) with multicodec prefix
- Reference: [did:key specification](https://w3c-ccg.github.io/did-method-key/)

## Layer 2: Content (Articles)

Articles are IPLD objects stored in IPFS/IPLD.

### Article Schema

```javascript
{
  "type": "wiki/article/v1",
  "title": "Quantum mechanics",
  "content": "Quantum mechanics is a fundamental theory...",
  "content_format": "markdown",
  "aliases": ["Quantum physics", "QM"],
  "categories": ["Physics", "Quantum_theory"],
  "links": ["Physics", "Wave_function", "Schrodinger_equation"],
  "media": {
    "diagram.png": { "/": "bafyImageCID" }
  },
  "parent": { "/": "bafyPreviousVersionCID" },
  "author": "did:key:z6Mk...",
  "timestamp": 1704067200,
  "signature": "base64..."
}
```

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| type | string | yes | Schema identifier |
| title | string | yes | Canonical article title |
| content | string or link | yes | Article body (inline or CID link if >100KB) |
| content_format | string | no | Format of content, default "markdown" |
| aliases | string[] | no | Alternative titles |
| categories | string[] | no | Category tags |
| links | string[] | no | Internal wiki links found in content |
| media | object | no | Map of filename to CID for embedded media |
| parent | link | no | CID of previous version (null for first version) |
| author | string | yes | DID of the author |
| timestamp | integer | yes | Unix timestamp |
| signature | string | yes | Ed25519 signature |

### Content Format

Articles use Markdown with wiki-link extensions:

```markdown
**Quantum mechanics** is a fundamental theory in [[Physics]].

See also: [[Wave_function|wave functions]]

![Feynman diagram](media:diagram.png)
```

Link syntax:
- `[[Article_name]]` - internal link
- `[[Article_name|display text]]` - internal link with custom text
- `![alt](media:filename)` - embedded media from article's media map
- Standard markdown links for external URLs

### Large Content

If content exceeds 100KB, store as separate blob:

```javascript
{
  "content": { "/": "bafyLargeContentCID" },
  ...
}
```

### Media

Media files are stored as separate IPLD blobs, referenced in the `media` map:

```javascript
{
  "media": {
    "photo.jpg": { "/": "bafyImageCID" },
    "diagram.svg": { "/": "bafySvgCID" }
  }
}
```

## Layer 3: Curation (Index)

A curator's index is a signed mapping of article names to specific versions.

### Index Schema

```javascript
{
  "type": "wiki/index/v1",
  "curator": "did:key:z6Mk...",
  "timestamp": 1704067200,
  "articles": {
    "Physics": { "/": "bafyArticleCID" },
    "Chemistry": { "/": "bafyArticleCID" },
    "Quantum_mechanics": { "/": "bafyArticleCID" }
  },
  "aliases": {
    "QM": "Quantum_mechanics",
    "Quantum_physics": "Quantum_mechanics"
  },
  "delegations": {
    "Biology/*": { "/": "bafyOtherCuratorIndexCID" },
    "History/*": { "/": "bafyHistoryCuratorIndexCID" },
    "*": { "/": "bafyWikipediaMirrorIndexCID" }
  },
  "signature": "base64..."
}
```

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| type | string | yes | Schema identifier |
| curator | string | yes | DID of the curator |
| timestamp | integer | yes | Unix timestamp |
| articles | object | yes | Map of article name to CID |
| aliases | object | no | Map of alias to canonical name |
| delegations | object | no | Map of pattern to delegated index CID |
| signature | string | yes | Ed25519 signature |

### Article Resolution

When resolving an article name:

1. Check `articles[name]` - if found, return that CID
2. Check `aliases[name]` - if found, resolve the canonical name
3. Check `delegations` for matching pattern (most specific wins)
4. If delegation matches, fetch that index and recurse

### Delegation Patterns

Patterns use glob-style matching:

- `Physics/*` - matches "Physics/Quantum", "Physics/Relativity", etc.
- `*` - matches anything (fallback)

Specificity rules (most specific wins):
1. Exact match in `articles` beats everything
2. Longer prefix beats shorter (`Physics/*` beats `*`)
3. Explicit pattern beats wildcard

### Curator Operations

Curators can:

1. **Override** - Set a specific version in `articles`
2. **Delegate** - Point a pattern to another curator's index
3. **Alias** - Map alternative names to canonical names
4. **Merge** - Combine changes from multiple sources into a new version

## Layer 4: Replication (Log)

Curators maintain an append-only log of changes, enabling followers to sync.

### Log Entry Schema

```javascript
{
  "type": "wiki/log/v1",
  "seq": 47,
  "prev": { "/": "bafyPreviousLogEntryCID" },
  "actions": [
    { "action": "update", "article": "Physics", "version": { "/": "bafyArticleCID" } },
    { "action": "delete", "article": "Old_article" },
    { "action": "alias", "from": "QM", "to": "Quantum_mechanics" },
    { "action": "delegate", "pattern": "Biology/*", "to": { "/": "bafyIndexCID" } }
  ],
  "index": { "/": "bafyCurrentIndexCID" },
  "author": "did:key:z6Mk...",
  "timestamp": 1704067200,
  "signature": "base64..."
}
```

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| type | string | yes | Schema identifier |
| seq | integer | yes | Sequence number (monotonically increasing) |
| prev | link | no | CID of previous log entry (null for first) |
| actions | array | yes | List of actions in this entry |
| index | link | yes | CID of current index after these actions |
| author | string | yes | DID of the curator |
| timestamp | integer | yes | Unix timestamp |
| signature | string | yes | Ed25519 signature |

### Action Types

| Action | Fields | Description |
|--------|--------|-------------|
| update | article, version | Set article to specific version |
| delete | article | Remove article from index |
| alias | from, to | Create alias |
| unalias | from | Remove alias |
| delegate | pattern, to | Delegate pattern to another index |
| undelegate | pattern | Remove delegation |

### Replication Flow

**Publisher (curator):**
1. Make changes (edit articles, update delegations)
2. Create new log entry with actions + updated index
3. Sign and publish to IPLD
4. Notify followers via pubsub or push

**Subscriber (follower):**
1. Receive notification of new log entry
2. Fetch log entry, verify signature
3. Optionally fetch and pin the new index + changed articles
4. Update local pointer to latest log entry

**Catch-up (after offline):**
1. Know last seen log entry CID and seq
2. Fetch curator's current log head
3. Traverse `prev` links back to last seen entry
4. Process all missed entries in order

### Push Notification

Real-time updates via IPFS pubsub:

Topic: `wiki/curator/{did}`

Message:
```javascript
{
  "type": "wiki/notification/v1",
  "curator": "did:key:z6Mk...",
  "seq": 47,
  "log_entry": { "/": "bafyLogEntryCID" },
  "timestamp": 1704067200,
  "signature": "base64..."
}
```

## Layer 5: Hub (Optional)

Hubs provide convenience services but are not required for the protocol.

### Hub Services

- **Hosting** - Store and serve curator indices and articles
- **Caching** - Keep content available when curators are offline
- **Forwarding** - Push updates to followers
- **Discovery** - Find curators, search articles
- **UI** - Web interface for reading and editing
- **Key custody** - Optional key storage for web users

### Hub API

#### REST Endpoints

```
GET /curators/{id}/index
    → Returns current index CID and metadata

GET /curators/{id}/log/latest
    → Returns latest log entry

GET /curators/{id}/log/{seq}
    → Returns log entry at sequence number

GET /curators/{id}/article/{name}
    → Returns article content (resolves through index)

GET /articles/{cid}
    → Returns article by CID (or redirects to IPFS gateway)

POST /curators/{id}/publish
    → Curator publishes new log entry (authenticated)
```

#### WebSocket

```
WS /curators/{id}/subscribe
    → Pushes new log entries as they occur
```

Message format:
```javascript
{
  "type": "log_entry",
  "seq": 47,
  "cid": "bafyLogEntryCID"
}
```

### Naming / Discovery

Multiple resolution methods, tried in order:

1. **URL with well-known** - `https://alice.wiki/.well-known/wiki`
2. **DNS TXT record** - `_wiki.alice.wiki TXT "did=did:key:...;hub=https://..."`
3. **Hub lookup** - `https://wikihub.com/curators/alice`
4. **Direct DID resolution** - IPNS or known endpoints

#### Well-known Response

```javascript
{
  "did": "did:key:z6Mk...",
  "index": "bafyCurrentIndexCID",
  "log_head": "bafyLatestLogEntryCID",
  "log_seq": 47,
  "hub": "https://wikihub.com",
  "endpoints": {
    "subscribe": "wss://alice.wiki/subscribe",
    "publish": "https://alice.wiki/publish"
  }
}
```

## Signatures

All signed objects use Ed25519 signatures over canonical CBOR encoding.

### Signing Process

1. Serialize object to CBOR with sorted keys (excluding `signature` field)
2. Sign the CBOR bytes with Ed25519 private key
3. Base64-encode the signature
4. Add `signature` field to object

### Verification Process

1. Extract and remove `signature` field
2. Serialize remaining object to CBOR with sorted keys
3. Base64-decode the signature
4. Verify Ed25519 signature against CBOR bytes using author's public key

### Key Extraction

The public key is extracted from the `did:key` identifier:

1. Parse the DID to get the multibase-encoded key
2. Decode multibase (base58-btc)
3. Remove multicodec prefix (0xed01 for Ed25519)
4. Remaining bytes are the 32-byte public key

## Merging

Articles support three-way merge, similar to git.

### Merge Process

Given:
- Base version (common ancestor)
- Ours (local changes)
- Theirs (remote changes)

1. Find common ancestor by traversing `parent` links
2. Compute diff between base and ours
3. Compute diff between base and theirs
4. Apply both diffs to base
5. If conflicts, mark with conflict markers

### Conflict Markers

```markdown
<<<<<<< ours
Our version of this paragraph.
=======
Their version of this paragraph.
>>>>>>> theirs
```

Curator resolves conflicts manually, publishes clean merged version.

## External Sources

External wikis (Wikipedia, etc.) can participate via bridges.

### Bridge Responsibilities

1. Watch upstream wiki for changes
2. Convert format (e.g., wikitext to markdown)
3. Publish as IPLD articles
4. Maintain an index
5. Push updates to followers

### Using External Sources

Curators can delegate to external source indices:

```javascript
{
  "delegations": {
    "*": { "/": "bafyWikipediaMirrorIndexCID" }
  },
  "articles": {
    "Physics": { "/": "bafyMyBetterVersionCID" }
  }
}
```

This creates a wiki that defaults to Wikipedia but overrides specific articles.

## CLI Reference

### Setup

```bash
# Initialize new curator
wiki init

# Follow a curator
wiki follow alice.wiki

# Set default delegation
wiki delegate "*" wikipedia-mirror
```

### Reading

```bash
# Read an article
wiki read "Physics"

# Show article history
wiki log "Physics"

# Compare versions
wiki diff "Physics" upstream:Physics
```

### Writing

```bash
# Edit an article
wiki edit "Physics"

# Publish changes
wiki publish

# Merge from upstream
wiki merge "Physics" upstream:Physics
```

### Administration

```bash
# Show current index
wiki index

# Show log
wiki log

# Export everything
wiki export ./backup/
```

## Bootstrapping

### New Curator (CLI)

```bash
wiki init                           # Generate keypair, empty index
wiki follow wikipedia-mirror        # Subscribe to Wikipedia
wiki delegate "*" wikipedia-mirror  # Default to Wikipedia
wiki publish                        # Sign and publish
```

### New Curator (WikiHub)

1. Create account on WikiHub
2. WikiHub generates keypair (browser-side)
3. Choose upstream sources
4. Start editing

### Importing Existing Wiki

```bash
wiki import --format mediawiki ./dump.xml
wiki publish
```

## Security Considerations

### Key Management

- Private keys should be stored securely
- Browser-based keys use Web Crypto API with non-extractable keys
- Hardware wallet support recommended for high-value curators

### Signature Verification

- Always verify signatures before trusting content
- Verify the full chain: log entry → index → article
- Cache verification results, re-verify on fetch

### Hub Trust

- Hubs can filter/censor but cannot forge content
- Content is verifiable regardless of source
- Users can switch hubs without losing data

## Future Considerations

- Reputation systems (optional layer)
- Incentive mechanisms (tokens, payments)
- Full-text search indexing standards
- Rich media support (video, interactive)
- Real-time collaborative editing
