## JK

Infrastructure engineer working on Solana validator operations, Linux networking and eBPF. Rust.

I ran a Solana testnet validator on bare metal for 117 days (6,904 blocks, 12 skipped) and built the tooling around it. The node is shut down now, and what it taught us is in the field notes. Currently I'm writing eBPF and XDP programs for validator networking.

- Field notes: [vyralabs.fun/logs](https://vyralabs.fun/logs)

### Shred tooling

Read the shreds reaching a validator, verify them, rebuild the blocks.

| Project                                               | What it does                                                                                                              |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| [shredcore](https://github.com/vyralabshq/shred-core) | Rust library. Feed it shred packets, get back verified slots and transactions                                             |
| [shredtap](https://github.com/jkrishnad/shred-tap)    | Live shred decoder and dashboard. Rebuilds FEC sets, checks Merkle proofs and leader signatures, turns shreds into blocks |
| [shredwire](https://github.com/jkrishnad/shred-wire)  | Verifies every shred off the wire and streams each transaction over gRPC the moment its batch completes                   |

### eBPF and XDP

| Project                                                       | What it is                                                                                                                                                                                                           |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [ebpf-lab](https://github.com/jkrishnad/ebpf-lab)             | Hand-written eBPF programs in Rust with Aya, one new idea each: XDP packet counters, a per-IP rate limiter that drops floods in XDP, and a tracepoint that measures how long Alpenglow's vote threads wait for a CPU |
| [packet_counter](https://github.com/jkrishnad/packet-counter) | eBPF packet counter                                                                                                                                                                                                  |

Wrote a series on how eBPF programs are actually built: [Aya project structure](https://jkrishna.xyz/blogs/deep-dive-into-aya-project-structure), [writing eBPF programs](https://jkrishna.xyz/blogs/learning-ebpf-chapter-2), [anatomy of eBPF programs](https://jkrishna.xyz/blogs/learning-ebpf-chapter-3).

### Validator tooling

Built for the validator I operated at [@vyralabshq](https://github.com/vyralabshq).

| Project                                                | What it does                                                                                                   |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| [preflight](https://github.com/vyralabshq/preflight)   | Read only preflight check for validator hosts. 40 checks, tells you what is wrong before you start the node    |
| [driftwatch](https://github.com/vyralabshq/driftwatch) | eBPF profiler for disk I/O on Solana validator nodes. Ran 82 hours in production with zero false alerts        |
| [agave-tap](https://github.com/vyralabshq/agave-tap)   | Reads Agave datapoint log lines and converts them to InfluxDB line protocol, roughly 100 measurements a second |
| [vyralabs](https://github.com/vyralabshq/vyralabs)     | The Vyra Labs site at [vyralabs.fun](https://vyralabs.fun) and the node's public dashboard                     |

### Systems work

| Project                                                                       | What it is                                                                          |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| [sol-indexer](https://github.com/vyralabshq/sol-indexer)                      | Solana indexer fed by a Yellowstone Geyser gRPC stream, through Redis into Postgres |
| [gossip-explorer](https://github.com/jkrishnad/gossip-explorer)               | Minimal Rust spy node that explores the Solana gossip network                       |
| [mini-validator](https://github.com/jkrishnad/mini-validator)                 | Simplified validator pipeline in Rust, built to see how the stages fit together     |
| [banking-jitter-harness](https://github.com/jkrishnad/banking-jitter-harness) | Measures Agave banking-stage timing against the Votor slot budget                   |
| [Event-Ingestion](https://github.com/jkrishnad/Event-Ingestion)               | High throughput, low latency event ingestion service                                |
| [matching-engine](https://github.com/jkrishnad/matching-engine)               | Real time order matching engine                                                     |
| [Token-Program](https://github.com/jkrishnad/Token-Program)                   | Reimplementation of a Token-2022 style program in Anchor                            |
| [QUIC-Implementation](https://github.com/jkrishnad/QUIC-Implementation)       | QUIC client and server, written to understand the transport Solana uses             |
| [SMTP](https://github.com/jkrishnad/SMTP)                                     | SMTP server in Rust                                                                 |

### Open source

Merged contributions in:

| Project                                                                     | What it is                               |
| --------------------------------------------------------------------------- | ---------------------------------------- |
| [solana-foundation/surfpool](https://github.com/solana-foundation/surfpool) | Local Solana development environment     |
| [otter-sec/anchor](https://github.com/otter-sec/anchor)                     | The Anchor framework for Solana programs |
| [boa-dev/boa](https://github.com/boa-dev/boa)                               | JavaScript engine written in Rust        |
| [gillsdk/gill](https://github.com/gillsdk/gill)                             | Solana JavaScript and TypeScript SDK     |
| [samui-build/samui-wallet](https://github.com/samui-build/samui-wallet)     | Open source Solana wallet                |
| [blueshift-gg/Scilla](https://github.com/blueshift-gg/Scilla)               | Interactive Solana CLI                   |
| [solana-rpc/superbank](https://github.com/solana-rpc/superbank)             | Solana ledger RPC stack                  |
