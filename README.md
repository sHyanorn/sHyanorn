# Aaron Yang

Recommendation and search algorithms, and backend systems in Go and C++. Each project ships its tests with its decision log or pre-registration, and every number on [my site](https://shyanorn.github.io/) traces back to a project repository.

### Start here

- **Check a search change before release:** [retrieval-lab](https://github.com/sHyanorn/retrieval-lab)'s `cmd/gate` (main, no release yet) compares a candidate's rankings with those serving now, query by query. On NQ, a reranker raising mean nDCG@10 by 0.1123 [made 549 of 3,452 queries worse, 83 by 0.5 or more](https://github.com/sHyanorn/retrieval-lab/blob/f0a7a7fe21280096b3281c8efef4cd7b9c44263b/cmd/gate/main_test.go#L251-L284), and the gate blocks it. It does not fit a search without judged queries.
- **Serve recommendations:** [recserve](https://github.com/sHyanorn/recserve) (main, no release yet) [served 550 requests/s with p99 ≤ 50 ms and at most 1% of responses degraded](https://github.com/sHyanorn/recserve/blob/78c90640ee7026ab5311862faf2c65a73bea20b5/docs/BENCHMARKS.md#L262-L266), replaying a dataset's requests on one 4-vCPU VM with the cache off. It does not fit sizing a multi-machine deployment: every service shared that VM.
- **Rebuild an order book from Nasdaq TotalView-ITCH 5.0:** [itch-l3](https://github.com/sHyanorn/itch-l3), a C++20 library and program, reads day files and does not take a live feed. Release v1.0.0 [met every criterion on its held-out day, 2020-01-30](https://github.com/sHyanorn/itch-l3/blob/v1.0.0/README.md#L11-L12). Main, not yet released, adds a second held-out day, 2025-11-28, where one criterion was not met: [23 of 8,342,301 Order Executed messages were not at the best price of their side](https://github.com/sHyanorn/itch-l3/blob/ee0ae63eb4ec169b7912396ba82761829c11986b/README.md#L5), all on symbols outside the ten compared, so no reference could check them.

### Recommendation and search

- **[retrieval-lab](https://github.com/sHyanorn/retrieval-lab)** · [page](https://shyanorn.github.io/projects/retrieval-lab/)
  Hybrid retrieval in Go, BM25 and dense, on six BEIR datasets. BM25 matches Pyserini's published nDCG@10 and Recall@100 to all four decimals on all six, and exact dense search with BGE-base-en-v1.5 is within 0.0006 of Pyserini's nDCG@10 on all six.
- **[seqrec-lab](https://github.com/sHyanorn/seqrec-lab)** · [page](https://shyanorn.github.io/projects/seqrec-lab/)
  A pre-registered study of SASRec, BERT4Rec and gSASRec with equal tuning budgets and five to ten seeds per neural arm. In the leave-one-out analysis of three datasets, full cross-entropy beats BCE with one negative for SASRec by 26.5% to 39.7% (relative differences of mean log NDCG@10), and two published gaps reverse on Steam: SASRec-CE and gSASRec score above BERT4Rec, where the published sign has BERT4Rec ahead.
- **[recserve](https://github.com/sHyanorn/recserve)** · [page](https://shyanorn.github.io/projects/recserve/)
  State kept from the event stream raises recall@10 on Musical_Instruments from 0.0200 to 0.0317, in an offline test registered before the test split was read.
- **[push-lab](https://github.com/sHyanorn/push-lab)** · [page](https://shyanorn.github.io/projects/push-lab/)
  An offline lab for push notification recommendation in which every result carries an evidence tier. On Duolingo's logs, a template bandit beats uniform choice by 0.00174 (0.00126 to 0.00221) in two-hour completion per notification, against 0.12950 (0.12924 to 0.12976) under uniform choice, for one notification given the logged histories (Tier A, randomized real data). Send volume, timing and gating are compared only in a simulator.
- **[vecindex](https://github.com/sHyanorn/vecindex)** · [page](https://shyanorn.github.io/projects/vecindex/)
  An HNSW index in Go, imported by retrieval-lab, which measures recall@10 of 0.9265 at ef 40 against exact search on FiQA, with one graph. A hash test checks, on one configuration, that its float32 search and file format are unchanged bit for bit since v0.1.0, on amd64 and arm64. On one laptop thread its queries per second are 0.66 to 0.85 times hnswlib's at recall@10 0.90 and 0.95.

### Backend in Go and C++

- **[matching-engine](https://github.com/sHyanorn/matching-engine)** · [page](https://shyanorn.github.io/projects/matching-engine/)
  A limit order book matching engine in Go with a write-ahead command log: 6.25M to 8.88M commands/s in the matching core on one symbol, and p99 of 1.8 ms from order to trade push at 10k requests/s, on 4 vCPU cloud VMs. A test that kills the engine under load finds no acknowledged command lost.
- **[itch-l3](https://github.com/sHyanorn/itch-l3)** · [page](https://shyanorn.github.io/projects/itch-l3/)
  On one rented container and the main file of 2019-12-30, itch-l3 was level with groovg/itch-book, and charles-cooper/itch-order-book, which keeps no queue of orders, ran 2.9 times as fast.

### Evaluation checks

- **[ope-checks](https://github.com/sHyanorn/ope-checks)** · [page](https://shyanorn.github.io/projects/ope-checks/)
  Pre-registered re-checks of published off-policy evaluation results on the Open Bandit Dataset. On the two confirmatory campaigns, the IPS estimate of Thompson sampling under its published prior, pooled over both, is 0.974 (0.915 to 1.036) of the on-policy click rate: no shortfall shown. A re-scoring reproduces two published estimator comparisons. One published claim, that the estimator BLUE "remains unbiased" on the Men's campaign, is contradicted at the full size of the data, with ten-minute blocks resampled and the reward model and the target fixed; the asymptotic claim is not tested.
- **[uplift-checks](https://github.com/sHyanorn/uplift-checks)** · [page](https://shyanorn.github.io/projects/uplift-checks/)
  A pre-registered comparison of uplift models on Criteo Uplift v2.1, Lazada and Hillstrom. Simultaneous paired intervals separate 10 of the 36 pairs of nine tuned models on Criteo's 4,195,534 test rows (`visit`), and none on Lazada or Hillstrom; each deep model, as implemented here, is undecided against the best non-deep one on all three. A second registration, run from EFIN's authors' code on held-out Criteo rows, finds EFIN's gain over a neural T-learner, 0.0125 (0.00495 to 0.0201), within both test sets' sampling error of the published 0.0202.
- **[bidding-lab](https://github.com/sHyanorn/bidding-lab)** · [page](https://shyanorn.github.io/projects/bidding-lab/)
  A pre-registered study of whether better conversion models give better bids, replayed on the logged auctions of the Criteo Attribution dataset. As implemented here, ESMM against PROD (two DeepFM networks multiplied) is "undecided" in CTCVR AUC, -0.0006, and "within 3%" in bid utility without a budget, -1.1%; both networks are "higher" than logistic regression on both measures, and under daily budgets PID and dual pacing give more utility than no pacing for every model. The replay holds only auctions the logging bidder won, so it shows which won auctions to skip, never which lost ones to win.

### Earlier

[vault-share](https://github.com/sHyanorn/vault-share) (end-to-end encrypted file sharing · [page](https://shyanorn.github.io/projects/vault-share/)) · [backtest-lab](https://github.com/sHyanorn/backtest-lab) (overfitting checks for backtests · [page](https://shyanorn.github.io/projects/backtest-lab/)) · [local-ledger](https://github.com/sHyanorn/local-ledger) (an encrypted personal finance desktop app · [page](https://shyanorn.github.io/projects/local-ledger/))
