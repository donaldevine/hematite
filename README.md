![Hematite banner](assets/banner.png)

<div align="center">
<h1>Hematite</h1>
<p>Esplora and Electrum server for Bitcoin, written in Blood</p>
</div>

Hematite reads blocks from Bitcoin Core, or from Bitcoin Knots for XBT, keeps its own index and serves wallets and explorers over the [Esplora REST API](https://github.com/Blockstream/esplora/blob/master/API.md) and the Electrum protocol. It is a single program written in [Blood](https://github.com/anomalyco/blood), with no other dependencies and no database.

> [!WARNING]
> This is an experiment. Blood is pre-alpha, and Hematite has only been tested on regtest and on the first 200,000 mainnet blocks, not on the full chain. Don't use it with real money.

## Getting started

### Requirements

- [Blood](https://github.com/anomalyco/blood) 0.0.23
- [Bitcoin Core](https://bitcoincore.org), not pruned (`txindex` is not needed)
- For mainnet, about 400 GB of fast disk on top of Bitcoin Core's own data. This is an estimate, because Hematite has not indexed the full chain yet.

Hematite keeps no copy of old blocks. It reads them from Bitcoin Core's `blocks` folder, so run both on the same machine, let Hematite read that folder and leave its files in place. With `--jsonrpc-import` it keeps its own copy instead, which takes about 800 GB more.

### 1. Build

```bash
blood build
```

### 2. Run

```bash
./hematite --network regtest --daemon-dir ~/.bitcoin --db-dir ./db
```

| Service | Address |
| --- | --- |
| Esplora REST | `127.0.0.1:3000` |
| Electrum | `127.0.0.1:50001` |
| Metrics | `127.0.0.1:4224` |

The options are named as in Blockstream's electrs. `./hematite --help` lists them.

### 3. Try it

```bash
curl http://127.0.0.1:3000/blocks/tip/height
```

### XBT

`--chain xbt` serves XBT from Bitcoin Knots with the BLAKE2b fork. The default is `--chain btc`. Point it at the Knots node, for example:

```bash
./hematite --chain xbt --daemon-dir /var/lib/bitcoin-knots --daemon-rpc-addr 127.0.0.1:8432 --db-dir ./db
```

- One Hematite serves one chain. To serve both, run two, each with its own `--http-addr`, `--electrum-rpc-addr` and `--monitoring-addr`.
- The XBT index is kept in its own folder (`./db/mainnet-xbt`), and Hematite refuses to start when bitcoind follows the other chain.
- From the fork on, block headers are 164 bytes, in REST and Electrum replies too. Electrum wallets made for Bitcoin may not accept them.

XBT has been tested on regtest and against a sample of mainnet blocks, not by indexing the mainnet chain.

An index built by an earlier version of Hematite has to be deleted and built again.

### Going public

Put a proxy such as nginx or HAProxy in front for TLS and limits per IP address, and run Hematite under something that restarts it, such as systemd.

## Benchmark

Compared with [Blockstream's electrs](https://github.com/Blockstream/electrs) (`ef44179`) on the same machine and the same chain.

| | electrs | Hematite |
| --- | ---: | ---: |
| Time to build the index | 55.3 s | **2.8 s** |
| CPU time to build the index | 109 s | **8.3 s** |
| Peak memory while building | 6,872 MB | **1,536 MB** |
| Index on disk | 2,542 MB | **764 MB** |
| Memory with 1,800 Electrum clients | 882 MB | **25 MB** |
| New block reaches all 1,800 clients | 84 ms | **21 ms** |

| Requests per second | electrs | Hematite | |
| --- | ---: | ---: | ---: |
| Transaction | 121,000 | **198,000** | 1.6× |
| Merkle proof | 7,460 | **21,800** | 2.9× |
| Address | 179,000 | **223,000** | 1.2× |
| Address transactions | 68,900 | **142,000** | 2.1× |
| Busy address | **204,000** | 190,000 | 0.9× |
| Electrum history | 165,000 | **224,000** | 1.4× |
| Electrum balance | 168,000 | **225,000** | 1.3× |
| Electrum balance, busy script | 182,000 | **195,000** | 1.1× |

electrs is slightly ahead on busy addresses because it stores their totals after the first request. Hematite only does that above 10,000 entries.

<details>
<summary>All requests and how this was measured</summary>

<br />

| Requests per second | electrs | Hematite | |
| --- | ---: | ---: | ---: |
| REST: transaction | 121,000 | 198,000 | 1.6× |
| REST: merkle proof | 7,460 | 21,800 | 2.9× |
| REST: address | 179,000 | 223,000 | 1.2× |
| REST: address transactions | 68,900 | 142,000 | 2.1× |
| REST: address UTXOs | 185,000 | 223,000 | 1.2× |
| REST: busy address | 204,000 | 190,000 | 0.9× |
| REST: busy address transactions | 7,930 | 23,600 | 3.0× |
| REST: busy address UTXOs | 36,300 | 38,300 | 1.1× |
| REST: block transactions | 10,300 | 26,400 | 2.6× |
| REST: tip height | 218,000 | 229,000 | 1.0× |
| Electrum: transaction | 183,000 | 225,000 | 1.2× |
| Electrum: merkle proof | 7,500 | 21,900 | 2.9× |
| Electrum: balance | 168,000 | 225,000 | 1.3× |
| Electrum: history | 165,000 | 224,000 | 1.4× |
| Electrum: history, hundreds of entries | 16,900 | 75,700 | 4.5× |
| Electrum: unspent, hundreds of entries | 83,800 | 93,200 | 1.1× |
| Electrum: balance, busy script | 182,000 | 195,000 | 1.1× |

- **Machine:** Apple M4, 10 cores, 16 GB, macOS. One server under test at a time, with nothing else heavy running. The numbers of electrs were measured earlier than those of Hematite.
- **Chain:** generated regtest chain of 1,500 blocks and 2.9 million transactions, 672 MB. It fits in memory, so mainnet with a cold disk will look different.
- **Index:** median of 3 runs. Hematite's index is without the blocks themselves, which it reads from Bitcoin Core's files. While it is being built, it briefly takes about a third more disk space.
- **Clients:** each subscribed to headers and 20 scripts, with empty blocks. Median of 3 runs.
- **Requests:** 32 connections, warm, median of 4 to 6 runs of one second. Differences of 10% are noise.

</details>

## Compatibility

Checked against electrs, not counting the order of lists. Every difference has a known reason.

| Chain | Answers compared | Different |
| --- | ---: | ---: |
| Two regtest chains | 138,044 | 16 |
| Mainnet, blocks 0 to 200,246 | 25,467 | 40 |

On mainnet, all 40 are about two coinbases: the genesis one, which electrs doesn't serve in the light mode used here, and one that was mined twice, where Hematite names the later block, as Bitcoin Core does. The mainnet index was killed four times while it was being built.

What to expect:

- Mempool transactions are listed in the order they arrived.
- Electrum histories follow the order the protocol asks for, so status hashes can differ from electrs.
- `/address-prefix` and `/block-template` are off.
- Some low-level error texts and status codes differ.

## Development

```bash
blood check
blood test
```
