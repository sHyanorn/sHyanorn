# Aaron Yang

Recommendation and search algorithms, and backend systems in Go and C++. Each project below ships its tests in its repository, with its decision log or its pre-registration, and every number on [my site](https://shyanorn.github.io/) traces back to a project repository.

### Recommendation and search

- **[retrieval-lab](https://github.com/sHyanorn/retrieval-lab)** · [page](https://shyanorn.github.io/projects/retrieval-lab/)
  Hybrid retrieval in Go, BM25 and dense, on six BEIR datasets. BM25 matches Pyserini's published nDCG@10 and Recall@100 to all four decimals on all six, and exact dense search with BGE-base-en-v1.5 is within 0.0006 of Pyserini's nDCG@10 on all six.
- **[seqrec-lab](https://github.com/sHyanorn/seqrec-lab)** · [page](https://shyanorn.github.io/projects/seqrec-lab/)
  A pre-registered study of SASRec, BERT4Rec and gSASRec with equal tuning budgets and five to ten seeds per neural arm. In the leave-one-out analysis of three datasets, full cross-entropy beats BCE with one negative for SASRec by 26.5% to 39.7% (relative differences of mean log NDCG@10), and two published gaps reverse on Steam: SASRec-CE and gSASRec score above BERT4Rec, where the published sign has BERT4Rec ahead.
- **[recserve](https://github.com/sHyanorn/recserve)** · [page](https://shyanorn.github.io/projects/recserve/)
  A recommendation serving system in Go, small and on one machine: 25.6k items, every service on one 4-vCPU VM. It serves 550 requests/s with p99 ≤ 50 ms and at most 1% of responses degraded, replaying requests with the cache off. State kept from the event stream raises recall@10 on Musical_Instruments from 0.0200 to 0.0317, in an offline test registered before the test split was read.
- **[push-lab](https://github.com/sHyanorn/push-lab)** · [page](https://shyanorn.github.io/projects/push-lab/)
  An offline lab for push notification recommendation in which every result carries an evidence tier. On Duolingo's logs, a template bandit beats uniform choice by 0.00174 (0.00126 to 0.00221) in two-hour completion per notification, against 0.12950 (0.12924 to 0.12976) under uniform choice, for one notification given the logged histories (Tier A, randomized real data). Send volume, timing and gating are compared only in a simulator.
- **[vecindex](https://github.com/sHyanorn/vecindex)**
  An HNSW index in Go, imported by retrieval-lab, which measures recall@10 of 0.9265 at ef 40 against exact search on FiQA, with one graph. A hash test checks, on one configuration, that its float32 search and file format are unchanged bit for bit since v0.1.0, on amd64 and arm64. On one laptop thread its queries per second are 0.66 to 0.85 times hnswlib's at recall@10 0.90 and 0.95.

### Backend in Go and C++

- **[matching-engine](https://github.com/sHyanorn/matching-engine)** · [page](https://shyanorn.github.io/projects/matching-engine/)
  A limit order book matching engine in Go with a write-ahead command log: 6.25M to 8.88M commands/s in the matching core on one symbol, and p99 of 1.8 ms from order to trade push at 10k requests/s, on 4 vCPU cloud VMs. A test that kills the engine under load finds no acknowledged command lost.
- **[itch-l3](https://github.com/sHyanorn/itch-l3)** · [page](https://shyanorn.github.io/projects/itch-l3/)
  A C++20 library and program (v1.0.0) that rebuilds the order-by-order book of every symbol from a day of Nasdaq TotalView-ITCH 5.0. Its criteria were tagged before a held-out day was decoded, apart from one recorded test on a 2,000,000-byte copy of the start of its main-market file, and on that day's 423,285,709 main-market messages all were met: every Order Executed message named a live order at the best price of its side, and for ten symbols the top five levels agreed with two open-source implementations after every order message. On a laptop, one thread rebuilt that book at 7.30M messages/s, decompression not counted. On one rented container and the main file of 2019-12-30, itch-l3 was level with groovg/itch-book, and charles-cooper/itch-order-book, which keeps no queue of orders, ran 2.9 times as fast.

### Evaluation checks

- **[ope-checks](https://github.com/sHyanorn/ope-checks)** · [page](https://shyanorn.github.io/projects/ope-checks/)
  Pre-registered re-checks of published off-policy evaluation results on the Open Bandit Dataset. On the two confirmatory campaigns, the IPS estimate of Thompson sampling under its published prior, pooled over both, is 0.974 (0.915 to 1.036) of the on-policy click rate: no shortfall shown. A re-scoring reproduces two published estimator comparisons. One published claim, that the estimator BLUE "remains unbiased" on the Men's campaign, is contradicted at the full size of the data, with ten-minute blocks resampled and the reward model and the target fixed; the asymptotic claim is not tested.
- **[uplift-checks](https://github.com/sHyanorn/uplift-checks)**
  A pre-registered comparison of uplift models on Criteo Uplift v2.1, Lazada and Hillstrom. Simultaneous paired intervals separate 10 of the 36 pairs of nine tuned models on Criteo's 4,195,534 test rows (`visit`), and none on Lazada or Hillstrom; each deep model, as implemented here, is undecided against the best non-deep one on all three. A second registration, run from EFIN's authors' code on held-out Criteo rows, finds EFIN's gain over a neural T-learner, 0.0125 (0.00495 to 0.0201), within both test sets' sampling error of the published 0.0202.
- **[bidding-lab](https://github.com/sHyanorn/bidding-lab)** · [page](https://shyanorn.github.io/projects/bidding-lab/)
  A pre-registered study of whether better conversion models give better bids, replayed on the logged auctions of the Criteo Attribution dataset. As implemented here, ESMM against PROD (two DeepFM networks multiplied) is "undecided" in CTCVR AUC, -0.0006, and "within 3%" in bid utility without a budget, -1.1%; both networks are "higher" than logistic regression on both measures, and under daily budgets PID and dual pacing give more utility than no pacing for every model. The replay holds only auctions the logging bidder won, so it shows which won auctions to skip, never which lost ones to win.

### Earlier

[vault-share](https://github.com/sHyanorn/vault-share) (end-to-end encrypted file sharing) · [backtest-lab](https://github.com/sHyanorn/backtest-lab) (overfitting checks for backtests) · [local-ledger](https://github.com/sHyanorn/local-ledger) (an encrypted personal finance desktop app)
