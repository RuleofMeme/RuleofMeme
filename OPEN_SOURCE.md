# Open-source notes

The project builds on existing open-source software. The following packages are present in the current local source and are used for these narrow technical purposes:

| Project | Use in Rule of Meme | Upstream |
| --- | --- | --- |
| `@noble/curves` | secp256k1 signature verification | [noble-curves](https://github.com/paulmillr/noble-curves) |
| `@noble/hashes` | Keccak-256 hashing | [noble-hashes](https://github.com/paulmillr/noble-hashes) |
| `ws` | WebSocket support in the Node.js service | [ws](https://github.com/websockets/ws) |

The current package metadata identifies these packages as MIT licensed. Keep each upstream license and notice with any redistribution, and check the package version and license again when preparing a software release. This documentation repository does not redistribute their source code.

Design references and other third-party assets are reviewed separately before use. A reference link alone does not mean its code, artwork, or media is included in the service.
