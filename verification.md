# Verification

Back to [What works](features.md).

- Cross-built the Windows x64 compiler and the ARM9 runtime. All packaged
  example source files compiled through the checker. The SDK source used to build 1.0.12 was unchanged from its input archive.
- ARM emulation covered bytes and bytearray, NUL bytes, encodings, integer
  packing, shared memoryview writes, regex matching and substitution, typed
  collections, iterator adapters, combinations and permutations, and paths.
- A writable FatFs image covered binary SD I/O, ZIP operations, CRC
  verification, nested directory extraction, and rejecting a traversal
  entry. PYRIX read a ZIP written by CPython, and CPython verified a ZIP
  written by PYRIX. This included stored and Deflate data, empty entries,
  binary payloads, and UTF-8 names and content.
- All 13 existing language fixtures passed. The bundled data and helper
  core emulator suites also passed. Windows execution
  and physical 3DS hardware were not exercised.
- The bundled ARM runtime grew by about 382 KiB compared with 1.0.11.

## Style reference

The supplied AuroraOS source archive identifies commit
`5eef02cdc4b1e0f0b1bbbf3ac0833dd488e15882` (Beta 9 v0.1.8-Pulsar).
It is the reference for the layout of these docs. The results above describe
Pyxis 1.0.12 built with the earlier SDK, with no new console verification
against that commit.
