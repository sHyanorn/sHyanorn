# Aaron Yang

I build recommendation and search systems, and tools for market data, in Go, Python and C++. These four are ready to use. Each result links to its source.

**[recserve](https://github.com/sHyanorn/recserve)** recommends items to a shop's customers from the shop's own orders. On a supermarket's past orders, customers who came back within four weeks bought [31 of every 100 items it picked](https://github.com/sHyanorn/recserve/blob/main/docs/BENCHMARKS.md#the-lists-of-060-on-orders-nobody-had-read-2026-12-28), mostly things they had bought before. The best sellers got 19 and BM25, a standard method, 26. A simple list of each customer's own purchases, weighted by how often an item is bought again, also got 31.
[Start from an export of your orders](https://github.com/sHyanorn/recserve#your-own-data)

**[vecindex](https://github.com/sHyanorn/vecindex)** finds the nearest vectors inside a Go program, without a server or cgo. It is about as fast as the C++ library hnswlib: [0.80 to 1.61 times](https://github.com/sHyanorn/vecindex#speed-and-recall) its queries per second on four public datasets, at recall 0.90 and 0.95 on one thread.
`go get github.com/sHyanorn/vecindex/store@latest`

**[gate](https://github.com/sHyanorn/retrieval-lab)** decides whether a new version of your search may go live: pass, fail, or your queries cannot tell. It blocked [1 of 180](https://github.com/sHyanorn/retrieval-lab/blob/main/docs/GATE.md#rules) versions that were significantly better. Of versions more than 5% worse, [at most 1.0%](https://github.com/sHyanorn/retrieval-lab/blob/main/docs/GATE.md#how-often-each-verdict-comes) got through on two shops' product searches, with 100 queries.
`go install github.com/sHyanorn/retrieval-lab/cmd/gate@gate-v0.5.0`

**[itch-l3](https://github.com/sHyanorn/itch-l3)** rebuilds the order book of every symbol from Nasdaq's daily files, in Python or C++. Over four files and 1.1 billion messages, [all but 23 of 23.3 million executions](https://github.com/sHyanorn/itch-l3#results) fall at the best price of its book.
`pip install itchl3`

### Also here

- **Which model, and can you trust the comparison?** [seqrec-lab](https://github.com/sHyanorn/seqrec-lab) compares simple and neural recommenders on a shop's orders. [ope-checks](https://github.com/sHyanorn/ope-checks) and [uplift-checks](https://github.com/sHyanorn/uplift-checks) test how policies and uplift models are evaluated. [push-lab](https://github.com/sHyanorn/push-lab) and [bidding-lab](https://github.com/sHyanorn/bidding-lab) study push notifications and ad bids on public logs.
- **Other software:** [matching-engine](https://github.com/sHyanorn/matching-engine), an order book in Go; [backtest-lab](https://github.com/sHyanorn/backtest-lab), overfitting checks for trading strategies; [vault-share](https://github.com/sHyanorn/vault-share), encrypted file sharing; [local-ledger](https://github.com/sHyanorn/local-ledger), a private finance app.

Articles and project pages: [shyanorn.github.io](https://shyanorn.github.io/)
