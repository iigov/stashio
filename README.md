# StashIO

StashIO is a JVM (Kotlin/Java) library for storing *bundles* (manifest + objects) in a depot,
indexed by a registry, and read back as typed projections with optional tiered caching.

> Status: Experimental (API will change). Not ready for production yet.

## Core Concepts

- **Bundle**: The unit of storage and retrieval. A bundle consists of:
  - **Manifest** (metadata/index fields)
  - **Objects** (payload(s), blobs, serialized entity, attachments, etc.)
- **Depot**: Physical storage backend for bundle objects (filesystem, S3/Azure, etc.).
- **Registry**: Index/catalog for bundles (supports queries over manifest fields).
- **Projection**: A typed view derived from a stored bundle (versioned).

## Non-goals (for now)

- Full database replacement
- Cross-language SDK compatibility guarantees
- Distributed transactions across registry + depot

## License

Apache-2.0 (see [LICENSE](./LICENSE)).
