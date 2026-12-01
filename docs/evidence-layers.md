# Evidence layers and claim boundaries

```mermaid
flowchart TD
 A[Observed blocks] --> B[Identity and ancestry]
 B --> C[Canonical replay and orphan invalidation]
 C --> D[Lineage digest]
 D --> E[PostgreSQL transaction]
 E --> F[Restart and rollback controls]
 G[Local Anvil] --> H[Pinned ABI decoder]
 H --> B
```
| Layer | Proof | Limit |
|---|---|---|
| V0 core | Reorg and missing ancestor controls | Fixture policy, not consensus |
| V0.2 | PostgreSQL recovery and rollback | Local tested configuration |
| V0.3 | Local Anvil snapshot/revert and pinned contract | No public-RPC completeness or live-tail readiness |

Run `cargo run --bin chain-evidence -- fixtures/reorg.json artifacts/reorg-report.json`. [CI](../.github/workflows/ci.yml) also generates replay, recovery and local adapter evidence. [Core](ARCHITECTURE.md) · [PostgreSQL](POSTGRES_RECOVERY.md) · [EVM](LOCAL_EVM_ADAPTER.md). Digest identifies evidence; it does not prove finality.
