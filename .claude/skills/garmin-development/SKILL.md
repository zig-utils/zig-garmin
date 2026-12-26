---
name: garmin-development
description: Develop zig-garmin — Garmin GFDI Bluetooth protocol primitives, ML negotiation, CRC16 framing, FIT transfer state machine, WASM codec, and dependency-free TypeScript session client. Use when editing src/root.zig, src/session.zig, src/transfer.zig, src/wasm.zig, bindings/, or scripts/build.ts.
---

# zig-garmin development

`zig-garmin` (exported module `garmin`, minimum Zig `0.16.0`, pinned Zig
`0.17.0-dev.1441+d5181a9c9` in `deps.yaml`) implements Garmin GFDI Bluetooth
framing, session/transfer state, and FIT download verification in Zig, compiled
both natively and to WASM for mobile/browser TypeScript hosts.

## 1. Source map

- Protocol & framing: [`src/root.zig`](../../../src/root.zig) (`crc16`, `encode`, `decode`, `frame`, `max_frame`, `Error`)
- Session & historical transfer state: [`src/session.zig`](../../../src/session.zig), [`src/transfer.zig`](../../../src/transfer.zig)
- Portable WASM bridge: [`src/wasm.zig`](../../../src/wasm.zig)
- TypeScript bindings & tests: [`bindings/`](../../../bindings/), [`test/`](../../../test/), [`scripts/build.ts`](../../../scripts/build.ts)

## 2. Invariants

- **Protocol accuracy:** Preserve Garmin ML negotiation, GFDI response sequence
  ordering, and CRC16/checksum validation across both native Zig and WASM builds.
- **Zero-dependency TypeScript client:** Keep `bindings/` dependency-free and
  keep immutable release package archives intact.
- **Honest hardware claims:** Clearly distinguish simulated wire vectors from
  verified physical watch transfers (initial target: Garmin Enduro 3).

## 3. Commands

```bash
zig build test --summary all           # protocol boundaries and wire vectors
zig build wasm                         # portable WASM codec
bun run build                          # bun scripts/build.ts
bun test ./test                        # TypeScript host tests
```

## 4. Commit conventions

- Push small conventional commits directly to `origin/main` as the human author,
  with no `Co-Authored-By` trailers.
