# The Pocket Sage — ChatEVM reads the poidh board

**poidh bounty #1601** — https://poidh.xyz/base/bounty/1601
**Live app:** https://jonny898989.github.io/pocket-sage/

ChatEVM is a chat model whose weights live inside a smart contract on Ethereum mainnet
(`0x3165ad535cfde975687fcb1999a7b6f8e9b1c6d0`). This page puts it to work on poidh:
pick any poidh claim, hand the model an 18-byte prompt, and get its answer straight
from the EVM — a read-only `eth_call`, no wallet, no gas, no backend.

## What it does

1. **Reads the poidh board.** `claims.json` is a bundle of the 400 most recent claims on
   Base, Arbitrum and Ethereum from the public poidh indexer
   (`https://indexer.poidh.xyz/api/v1/claims?chainId=…&limit=100&offset=…`), with the
   claim's on-chain `isAccepted` flag, bounty id, claimer and timestamp.
2. **Turns a claim into a prompt.** "Fit claim title to the limit" cuts the claim title
   down to the 18 bytes the model can read (it reverts with `too long` above that).
3. **Asks the model on-chain.** `chat(bytes)` (selector `0x5277e753`) is called on the
   ChatEVM model contract through public Ethereum RPCs (publicnode → dRPC → MEV Blocker
   fallback) as an `eth_call`. The returned `Answer{bytes read; bytes reply; bytes32 seed}`
   is decoded in the browser; `read` shows exactly what the model saw.
4. **Verifies by replay.** `replay(bytes,bytes32)` (selector `0xdc39e370`) is called with
   the same prompt and seed; the page compares the second reply with the first. The model
   is a pure function of (read, seed), so anyone can reproduce any verdict on any node.
5. **Session log.** Every verdict of the session (claim, prompt, reply, seed) is kept in
   an in-page table.

## Why both projects matter

- **ChatEVM** does the judging: no AI API, no oracle, no off-chain inference — the answer
  is produced by EVM code on mainnet and is deterministic and replayable.
- **poidh** supplies the thing being judged and the context: real claims, their claimers,
  their bounty and their accepted/open state, all pulled from poidh's public data.
- The glue is the *18-byte prompt*: because inference costs gas inside the EVM, the model
  reads at most 18 bytes. The app makes that constraint visible instead of hiding it.

## Addresses & calls

| what | value |
|---|---|
| ChatEVM model (Ethereum mainnet, chain 1) | `0x3165ad535cfde975687fcb1999a7b6f8e9b1c6d0` |
| `chat(bytes)` | `0x5277e753` → `Answer{bytes read; bytes reply; bytes32 seed}` |
| `replay(bytes,bytes32)` | `0xdc39e370` → same `Answer` for the same (prompt, seed) |
| poidh v3 contract (Base) | `0x5555fa783936c260f77385b4e153b9725fef1719` |
| poidh indexer | `https://indexer.poidh.xyz/api/v1/claims` |
| RPCs | `ethereum-rpc.publicnode.com`, `eth.drpc.org`, `rpc.mevblocker.io` (CORS `*`) |

No smart contracts were deployed for this app; it is a static page calling two existing
contracts (`chat`, `replay`) and the public indexer.

## Security assumptions & limits

- **Trust in RPC.** The reply is read from a public RPC. Because the model is a pure
  function of (read, seed), anyone can re-check with `replay` on any node; the page does
  that with the *Verify by replay* button.
- **Trust in the bundle.** `claims.json` is a snapshot (2026-12-19) — the claim list is
  not fetched live in the browser because the indexer does not send CORS headers. Each
  row links to the bounty on poidh.xyz so the claim can be checked at the source.
- **18-byte limit.** Prompts above 18 bytes revert (`too long`); the page blocks them.
- **The sage is a tiny, dreamy language model** (about 12 tokens of context). Its answers
  are impressions, not verdicts anyone should bet on. That is the point of the experiment.
- No wallet, no signature, no gas, no server.

## Run locally

```bash
python3 -m http.server 8123   # from this folder
# open http://127.0.0.1:8123/
```

## Credits

- ChatEVM by ryley-o.eth (CC0) — https://chatevm.abxfs.app
- poidh — https://docs.poidh.xyz
- Built for poidh bounty #1601 — https://poidh.xyz/base/bounty/1601
