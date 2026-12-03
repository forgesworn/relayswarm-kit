# RelaySwarmKit

Swift libraries for session signalling and signed-media consumption. Session wire version 3 uses Nostr relays for rendezvous and pairwise NIP-44 for every signal; the transport product opens WebRTC data channels using libdatachannel. `RelaySwarmMedia` verifies application-authorised segment commitments and receives bounded, hash-verified media. It is a library only: no player, no origin, no hosted relay or backend. The application chooses sources, relays and network policy. Peer admission defaults to deny all, and trust, expiry and revocation checks must never be relaxed or bypassed. Session and media protocols are experimental.

**Needs:** Swift on macOS 14+ or iOS 16+ (transport binary macOS arm64 only). Nostr relays chosen by the app, and Nostr keys. No money, no ForgeSworn-hosted server.

## Build & Test

| Command | Purpose |
|---------|---------|
| `scripts/verify-xcframework.sh` | Verify the bundled data channel archive (CI step) |
| `scripts/verify-core-bindings.sh` | Verify released core bindings and fixtures (CI step) |
| `swift test --jobs 4` | Run the test suite (CI step; SwiftPM resolves dependencies) |

There is no separate lint or typecheck command. CI runs the three commands above, in that order, on macos-15 (Swift 6 toolchain).

## Structure

```
Package.swift          SwiftPM manifest (tools 5.9, macOS 14 / iOS 16)
Sources/
  RelaySwarmSignalling/  signed Nostr events, NIP-44, session v3 presence/signals
  RelaySwarmMedia/       schemas 1/2/3, whole-object reception, piece transfer/serving
  RelaySwarmCore/        bindings to the released Rust core
  RelaySwarmTransport/   libdatachannel host/guest connections, MediaDataChannel
  RelaySwarmTestSupport/ in-process relay for application tests
Tests/                 per-product test targets and Interop (relayswarm-interop fixture)
build/                 DataChannel xcframework, core binding provenance and checksums
docs/                  core-integration, datachannel-build, signed-media
scripts/               verify and build scripts
```

## Conventions

- British English in prose and comments.
- Session v3 only: no signal `v` tag, plaintext fallback or automatic downgrade. An answer reuses the offer's request ID and transport.
- Applications supply peer and ticket policy; the kit never admits peers by default.
- The peer never supplies the expected hash, context or trust policy for signed media.
- Public-relay tests are opt-in and skipped by default; keep it that way.

## Key Files

| File | Purpose |
|------|---------|
| `Package.swift` | Products, targets, binary targets and platforms |
| `docs/signed-media.md` | Media contract, limits and key-handling boundary |
| `docs/core-integration.md` | Shared core interfaces and platform boundaries |
| `docs/datachannel-build.md` | How the data channel binary is built |
| `build/DataChannel.provenance` | Source, dependency and checksums of the transport binary |
| `build/CoreBindings.provenance` | Provenance of the retained generated core wrapper |
| `build/CoreBindings.sha256` | Checksum the core bindings script verifies |

## Common Pitfalls

- The checked-in transport binary is macOS arm64 only. Do not claim iOS, Intel, physical-device or public-NAT support.
- The core wrapper and `build/` binaries are retained byte-for-byte with provenance. Do not hand-edit them; the verify scripts will fail.
- CI notes that macos-14 defaults to Swift 5.10, which cannot resolve the secp256k1 dependency (tools 6.0). Use a Swift 6 toolchain.
- Do not weaken verification before requesting bytes or at EOF, and do not infer trusted authors from ephemeral peer keys.
- Absence from a supplied revocation snapshot does not prove no revocation exists elsewhere.
