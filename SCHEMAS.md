# IPLD Schemas

This document defines the IPLD schemas for the decentralized wiki protocol using [IPLD Schema language](https://ipld.io/docs/schemas/).

## Basic Types

```ipldsch
# Content Identifier (CID) link to another IPLD object
type Link &Any

# DID identifier string (e.g., "did:key:z6Mk...")
type DID string

# Unix timestamp (seconds since epoch)
type Timestamp int

# Base64-encoded Ed25519 signature
type Signature string

# Article name/title
type ArticleName string

# Delegation pattern (e.g., "Physics/*" or "*")
type DelegationPattern string
```

## Article

An article represents a single version of wiki content.

```ipldsch
type Article struct {
  type String               # "wiki/article/v1"
  title ArticleName         # Canonical title
  content Content           # Article body (inline or link)
  content_format optional String  # "markdown", "html", etc. (default: "markdown")
  aliases optional [String]       # Alternative titles
  categories optional [String]    # Category tags
  links optional [ArticleName]    # Internal links in content
  media optional {String:Link}    # Filename -> media blob CID
  parent optional Link            # Previous version CID (null for first)
  author DID                      # Author's DID
  timestamp Timestamp             # Creation time
  signature Signature             # Ed25519 signature
}

# Content can be inline string or link to large blob
type Content union {
  | String string
  | Link link
} representation kinded
```

### Example

```javascript
{
  "type": "wiki/article/v1",
  "title": "Quantum mechanics",
  "content": "**Quantum mechanics** is a fundamental theory in [[Physics]]...",
  "content_format": "markdown",
  "aliases": ["Quantum physics", "QM"],
  "categories": ["Physics", "Quantum_theory"],
  "links": ["Physics", "Wave_function", "Planck_constant"],
  "media": {
    "double_slit.png": { "/": "bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi" }
  },
  "parent": { "/": "bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi" },
  "author": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK",
  "timestamp": 1704067200,
  "signature": "base64encodedEd25519signature..."
}
```

## Index

A curator's index maps article names to specific versions.

```ipldsch
type Index struct {
  type String                          # "wiki/index/v1"
  curator DID                          # Curator's DID
  timestamp Timestamp                  # Last update time
  articles {ArticleName:Link}          # Article name -> article CID
  aliases optional {String:ArticleName}  # Alias -> canonical name
  delegations optional {DelegationPattern:Link}  # Pattern -> delegated index CID
  signature Signature                  # Ed25519 signature
}
```

### Example

```javascript
{
  "type": "wiki/index/v1",
  "curator": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK",
  "timestamp": 1704067200,
  "articles": {
    "Physics": { "/": "bafyArticle1..." },
    "Quantum_mechanics": { "/": "bafyArticle2..." },
    "Chemistry": { "/": "bafyArticle3..." }
  },
  "aliases": {
    "QM": "Quantum_mechanics",
    "Quantum_physics": "Quantum_mechanics"
  },
  "delegations": {
    "Biology/*": { "/": "bafyBiologyCuratorIndex..." },
    "*": { "/": "bafyWikipediaMirrorIndex..." }
  },
  "signature": "base64encodedEd25519signature..."
}
```

## Log Entry

Append-only log entry for replication.

```ipldsch
type LogEntry struct {
  type String              # "wiki/log/v1"
  seq Int                  # Sequence number
  prev optional Link       # Previous log entry CID (null for first)
  actions [Action]         # List of actions
  index Link               # Current index CID after actions
  author DID               # Curator's DID
  timestamp Timestamp      # Entry creation time
  signature Signature      # Ed25519 signature
}

type Action union {
  | UpdateAction "update"
  | DeleteAction "delete"
  | AliasAction "alias"
  | UnaliasAction "unalias"
  | DelegateAction "delegate"
  | UndelegateAction "undelegate"
} representation keyed

type UpdateAction struct {
  article ArticleName
  version Link
}

type DeleteAction struct {
  article ArticleName
}

type AliasAction struct {
  from String
  to ArticleName
}

type UnaliasAction struct {
  from String
}

type DelegateAction struct {
  pattern DelegationPattern
  to Link
}

type UndelegateAction struct {
  pattern DelegationPattern
}
```

### Example

```javascript
{
  "type": "wiki/log/v1",
  "seq": 47,
  "prev": { "/": "bafyPreviousLogEntry..." },
  "actions": [
    {
      "update": {
        "article": "Physics",
        "version": { "/": "bafyNewPhysicsArticle..." }
      }
    },
    {
      "alias": {
        "from": "Phys",
        "to": "Physics"
      }
    },
    {
      "delegate": {
        "pattern": "Math/*",
        "to": { "/": "bafyMathCuratorIndex..." }
      }
    }
  ],
  "index": { "/": "bafyCurrentIndex..." },
  "author": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK",
  "timestamp": 1704067200,
  "signature": "base64encodedEd25519signature..."
}
```

## Notification

Real-time update notification (for pubsub).

```ipldsch
type Notification struct {
  type String           # "wiki/notification/v1"
  curator DID           # Curator's DID
  seq Int               # Log sequence number
  log_entry Link        # Log entry CID
  timestamp Timestamp   # Notification time
  signature Signature   # Ed25519 signature
}
```

### Example

```javascript
{
  "type": "wiki/notification/v1",
  "curator": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK",
  "seq": 47,
  "log_entry": { "/": "bafyLogEntry..." },
  "timestamp": 1704067200,
  "signature": "base64encodedEd25519signature..."
}
```

## Well-Known Discovery

Response for `/.well-known/wiki` endpoint (not IPLD, just JSON).

```typescript
interface WellKnownWiki {
  did: string;              // Curator's DID
  index: string;            // Current index CID
  log_head: string;         // Latest log entry CID
  log_seq: number;          // Latest log sequence number
  hub?: string;             // Optional hub URL
  endpoints?: {
    subscribe?: string;     // WebSocket URL for updates
    publish?: string;       // URL for publishing (authenticated)
  };
}
```

### Example

```javascript
{
  "did": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK",
  "index": "bafyCurrentIndex...",
  "log_head": "bafyLatestLogEntry...",
  "log_seq": 47,
  "hub": "https://wikihub.com",
  "endpoints": {
    "subscribe": "wss://alice.wiki/subscribe",
    "publish": "https://alice.wiki/publish"
  }
}
```

## Resolution Algorithm

### Article Resolution

```
resolve(index, name):
  1. if index.articles[name] exists:
       return fetch(index.articles[name])
  
  2. if index.aliases[name] exists:
       return resolve(index, index.aliases[name])
  
  3. for pattern in index.delegations (sorted by specificity, most specific first):
       if matches(name, pattern):
         delegated_index = fetch(index.delegations[pattern])
         return resolve(delegated_index, name)
  
  4. return NOT_FOUND
```

### Pattern Specificity

```
specificity(pattern):
  if pattern == "*":
    return 0
  else:
    return length(pattern)  # Longer prefix = more specific
```

### Pattern Matching

```
matches(name, pattern):
  if pattern == "*":
    return true
  if pattern ends with "/*":
    prefix = pattern without "/*"
    return name starts with prefix + "/"
  return name == pattern
```

## Signature Verification

### Canonical CBOR Encoding

For signing and verification, objects are serialized to CBOR with:

1. Map keys sorted lexicographically
2. `signature` field excluded
3. Deterministic encoding (no optional CBOR features)

### Verification Steps

```
verify(object):
  1. Extract signature = object.signature
  2. Extract author = object.author (or object.curator)
  3. Remove signature field from object
  4. Serialize object to canonical CBOR
  5. Decode public key from DID
  6. Verify Ed25519(public_key, cbor_bytes, signature)
```

### DID Key Decoding

```
decode_did_key(did):
  1. Assert did starts with "did:key:"
  2. Extract multibase part (after "did:key:")
  3. Decode multibase (base58-btc, starts with 'z')
  4. Check multicodec prefix is 0xed01 (Ed25519 public key)
  5. Return remaining 32 bytes as public key
```
