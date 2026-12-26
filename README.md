# XEPAY Improvement Proposals (XIP)

An XIP is a short, numbered document about a change to the protocol, a node feature, a tool or a process of XEPAY CHAIN. The process is in [XIP-0001](xip-0001.md), the format and the statuses are in [XIP-0002](xip-0002.md), and the rule for changes of consensus is in [XIP-0003](xip-0003.md).

**A proposal is not a rule.** Only code that is released and, for consensus, activated at a height changes the behaviour of the network. The status says which it is:

| Status | Meaning |
|---|---|
| Active | a process that is in use |
| Final | in the released code and in force |
| Implemented (not active) | the code is merged and tested, but switched off; it needs an activation height (XIP-0003) |
| Draft | open for discussion; nothing is built |
| Withdrawn, Rejected, Superseded | kept with their number and text |

The proposals 0001 to 0072 were written on 2026-12-25 from the documents and the code of version 0.3.0. Those marked `Final` describe what the code does today; the documents in `docs/` remain the detailed source.

To propose something, copy the structure of any file here, take the next free number from the maintainers, and open a pull request.

| XIP | Title | Type | Status |
|---|---|---|---|
| [XIP-0001](xip-0001.md) | XIP purpose and process | Process | Active |
| [XIP-0002](xip-0002.md) | XIP format, template and status lifecycle | Process | Active |
| [XIP-0003](xip-0003.md) | Consensus change process | Process | Active |
| [XIP-0004](xip-0004.md) | Versioning and closed release notes | Process | Active |
| [XIP-0005](xip-0005.md) | Rules for contributors and AI agents | Process | Active |
| [XIP-0006](xip-0006.md) | Coin units and supply schedule | Consensus | Final |
| [XIP-0007](xip-0007.md) | Account-based state with per-account nonce | Consensus | Final |
| [XIP-0008](xip-0008.md) | Xephash proof of work | Consensus | Final |
| [XIP-0009](xip-0009.md) | Block time and height-based retarget | Consensus | Final |
| [XIP-0010](xip-0010.md) | Uncle blocks and reward split | Consensus | Final |
| [XIP-0011](xip-0011.md) | Ed25519 signatures with automatic key rotation | Consensus | Final |
| [XIP-0012](xip-0012.md) | State root in block headers | Consensus | Final |
| [XIP-0013](xip-0013.md) | Fees, relay minimum and replace-by-fee | Networking | Final |
| [XIP-0014](xip-0014.md) | On-chain messages | Consensus | Final |
| [XIP-0015](xip-0015.md) | Checkpoints | Consensus | Final |
| [XIP-0016](xip-0016.md) | Address encoding | Wallet | Final |
| [XIP-0017](xip-0017.md) | ASERT difficulty rule | Consensus | Implemented (not active) |
| [XIP-0018](xip-0018.md) | Emergency difficulty options: evaluation | Informational | Draft |
| [XIP-0019](xip-0019.md) | Reorganization depth limit | Consensus | Implemented (not active) |
| [XIP-0020](xip-0020.md) | Median time past as a block rule | Consensus | Draft |
| [XIP-0021](xip-0021.md) | Falcon-512 signature upgrade path | Consensus | Draft |
| [XIP-0022](xip-0022.md) | Algorithm id dispatch for new signature schemes | Consensus | Draft |
| [XIP-0023](xip-0023.md) | Transaction expiry height | Consensus | Draft |
| [XIP-0024](xip-0024.md) | Miner signalling for rule changes | Consensus | Draft |
| [XIP-0025](xip-0025.md) | Multisignature accounts | Consensus | Draft |
| [XIP-0026](xip-0026.md) | Headers-first sync and relay | Networking | Final |
| [XIP-0027](xip-0027.md) | Encrypted P2P transport | Networking | Final |
| [XIP-0028](xip-0028.md) | NAT-PMP port mapping | Networking | Final |
| [XIP-0029](xip-0029.md) | DNS seed bootstrapping | Networking | Final |
| [XIP-0030](xip-0030.md) | Peer scoring and banning | Networking | Final |
| [XIP-0031](xip-0031.md) | Waiting-pool quotas for blocks and orphans | Networking | Final |
| [XIP-0032](xip-0032.md) | Transaction pool limits | Networking | Final |
| [XIP-0033](xip-0033.md) | Compact block relay | Networking | Draft |
| [XIP-0034](xip-0034.md) | Set reconciliation for transaction relay | Networking | Draft |
| [XIP-0035](xip-0035.md) | Storage engine facade: fjall and redb | Storage | Final |
| [XIP-0036](xip-0036.md) | Crash recovery and index repair | Storage | Final |
| [XIP-0037](xip-0037.md) | Optional address index | Storage | Final |
| [XIP-0038](xip-0038.md) | State snapshots | Storage | Final |
| [XIP-0039](xip-0039.md) | Block pruning | Storage | Draft |
| [XIP-0040](xip-0040.md) | Snapshot sync from a checkpoint | Storage | Draft |
| [XIP-0041](xip-0041.md) | Account proofs for light clients | RPC | Final |
| [XIP-0042](xip-0042.md) | Light client protocol | Networking | Draft |
| [XIP-0043](xip-0043.md) | RPC stability and error codes | RPC | Draft |
| [XIP-0044](xip-0044.md) | Event notifications | RPC | Draft |
| [XIP-0045](xip-0045.md) | Stratum mining server and client | Networking | Final |
| [XIP-0046](xip-0046.md) | Metrics and logging | Tooling | Final |
| [XIP-0047](xip-0047.md) | Wallet file encryption | Wallet | Final |
| [XIP-0048](xip-0048.md) | Deterministic (HD) wallet | Wallet | Withdrawn |
| [XIP-0049](xip-0049.md) | Web block explorer | Tooling | Withdrawn |
| [XIP-0050](xip-0050.md) | Release archives, platform matrix and vendored builds | Tooling | Final |
| [XIP-0051](xip-0051.md) | Testnet-first rollout of consensus changes | Process | Active |
| [XIP-0052](xip-0052.md) | Security reporting and audit notes | Process | Active |
| [XIP-0053](xip-0053.md) | Signed releases | Tooling | Draft |
| [XIP-0054](xip-0054.md) | Reproducible builds | Tooling | Draft |
| [XIP-0055](xip-0055.md) | Static Linux builds with musl | Tooling | Draft |
| [XIP-0056](xip-0056.md) | Android and Termux builds | Tooling | Draft |
| [XIP-0057](xip-0057.md) | Multi-architecture container images | Tooling | Draft |
| [XIP-0058](xip-0058.md) | Container image and compose files | Tooling | Final |
| [XIP-0059](xip-0059.md) | Regtest network | Networking | Final |
| [XIP-0060](xip-0060.md) | Known-answer test vectors | Tooling | Final |
| [XIP-0061](xip-0061.md) | Fuzz targets | Tooling | Final |
| [XIP-0062](xip-0062.md) | Benchmarks | Tooling | Final |
| [XIP-0063](xip-0063.md) | Python RPC client | Tooling | Final |
| [XIP-0064](xip-0064.md) | Manual pages and shell completions | Tooling | Final |
| [XIP-0065](xip-0065.md) | Operating-system packages | Tooling | Final |
| [XIP-0066](xip-0066.md) | Systemd unit and keepalive script | Tooling | Final |
| [XIP-0067](xip-0067.md) | Memory-hard key derivation for the wallet | Wallet | Draft |
| [XIP-0068](xip-0068.md) | Offline transaction signing | Wallet | Draft |
| [XIP-0069](xip-0069.md) | Node identity and authenticated peers | Networking | Draft |
| [XIP-0070](xip-0070.md) | Address manager hardening | Networking | Draft |
| [XIP-0071](xip-0071.md) | Proxy support for Tor and I2P | Networking | Draft |
| [XIP-0072](xip-0072.md) | Long-term fee market | Informational | Draft |
