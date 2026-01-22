# Decentralized Wiki

A trust-based decentralized wiki protocol inspired by how Linux kernel development works - many forks, but curators decide what goes into their version.

## Core Idea

Instead of one canonical Wikipedia with edit wars and centralized control:

- **Content** is stored as content-addressed IPLD objects
- **Curators** maintain signed indices pointing to their chosen article versions
- **Trust** flows through delegation - curators can delegate topics to other curators
- **Readers** follow curators whose editorial judgment they trust
- **Hubs** (like WikiHub) provide convenience but aren't required

## Key Properties

| Property | How |
|----------|-----|
| Decentralized | Content-addressed, signed, no master |
| Censorship-resistant | Anyone can host, curate, fork |
| Multiple truths | Different curators, different views |
| Composable | Curators build on curators |
| Portable | Exit any hub, keep everything |
| Simple | No complex trust algorithms, just editorial decisions |

## The "Linus" Model

Like Linux kernel development:

- Linus maintains THE Linux kernel, but it's just his fork
- He pulls from trusted maintainers (networking, drivers, etc.)
- Maintainers pull from sub-maintainers
- Anyone can fork, but reputation determines what's "official"

For the wiki:

- Alice curates a science wiki, delegating physics to Bob
- Carol runs a meta-wiki, pulling from multiple curators
- Wikipedia exists as an upstream source anyone can fork from
- Readers choose which curator(s) to follow

## Architecture

```
Layer 5: WikiHub (optional)     - Hosting, UI, discovery
Layer 4: Replication            - Append-only logs, push to followers
Layer 3: Curation               - Signed indices, delegation
Layer 2: Content                - Articles as IPLD objects
Layer 1: Identity               - Keypairs (did:key)
```

## Documents

- [SPEC.md](SPEC.md) - Full protocol specification
- [SCHEMAS.md](SCHEMAS.md) - IPLD schema definitions

## Status

This is a design document / specification. No implementation yet.

## License

CC0 - Public Domain
