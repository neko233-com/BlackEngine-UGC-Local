---
name: blackengine-ugc-local
description: Verify and publish local BlackEngine UGC revision metadata using the exact UGC Core and existing AssetLibrary/CAS adapter. Never access arbitrary user paths.
---

Read README.md and AGENTS.md. Use Wang1.1.0 CWANG=0, exact installed v3 Core lock, no repin. Application's trusted adapter verifies manifest/path-to-GUID/object mapping, imported AssetLibrary object closure and actual held payload windows before supplying those bytes. Begin an asset, verify each actual chunk via AcceptChunk, end it, prepare only complete count and digest. If checksum fails retry same offset; if root mismatch retire. Never store another CAS here.

Prepare only controlled stable ordinary receipt directories in sandbox, then pass exact existing verified canonical WAL1 bytes to PublishPrepared. AlreadyExists and uncertain errors need explicit bounded ReconcilePrepared; never overwrite/delete/race an existing record. Receipt is metadata, not proof of contents from arbitrary caller or commerce authority.

For validation use separate pure and IO tiny test files in freshly isolated project sandbox for each backend, document exact selected cases and unsupported behavior. No actual user projects, permissions or data, no upload/network service. Clean only owned scratch. Do not claim full local import/export or crash-safe multi-object journal from this slice.

For wire composition use CreateLocalManifestImport with exact lock 1ea25b9f9f128a4fbe9d090bdc42ed6c32806754, FeedManifest exact cursor, inspect pending chunk and SupplyChunk with trusted caller-owned actual bytes. Wrong bytes leave the same request; no new input while a chunk is pending. Finish only at trusted EOF; no receipt before both reader and Local transaction verify. The receipt text is metadata only; this composition has no storage or publication method. No duplicate parser/CAS or real user files.
