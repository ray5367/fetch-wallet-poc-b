# fetch-wallet-poc-b

Test page B (cross-origin iframe) for the Fetch.ai / ASI Alliance Wallet
bug-bounty PoC: cross-origin iframe origin confusion (H-1) and
zero-permission account enumeration (H-2).

- Live page: https://ray5367.github.io/fetch-wallet-poc-b/b.html
- Parent page A: https://suka-gaya69.github.io/fetch-wallet-poc-a/a.html
- Full brief: see the audit workdir (not public).
- Repo: https://github.com/ray5367/fetch-wallet-poc-b.git

No funds, no real wallet, test mnemonic only. The pages contain no
credentials and make no network requests except logging to the parent frame.
