# Hybrid Cryptographic E-Voting System (National-Scale Prototype)

An end-to-end verifiable, privacy-preserving electronic voting prototype combining **Paillier Additive Homomorphic Encryption**, **$(3,5)$ Shamir Secret Sharing**, **RSA Blind Signatures**, **Constituency-Partitioned Poseidon Merkle Trees**, a **Merged ZKP Gate**, and a **Lightweight 8-Round Feistel SPN Cipher** for ballot sealing.

---

## Key Architectural Highlights

- **Phase 1 — Setup & Partitioned Registry:** Initializes Paillier threshold keys and $(3,5)$ Shamir secret shares, RSA blind signing keys, ZKP keys, and Feistel-8 cipher keys. Partitions voter commitments into constituency-level Merkle trees so tree depth scales with $\lceil \log_2(V_{\text{const}}) \rceil$ rather than a single global tree.
- **Phase 2 — Authentication & Center Validation:** Validates voter eligibility (`Unused` status) and assigned polling center in $O(1)$ time before issuing a session token and Merkle inclusion proof.
- **Phase 3 — Multi-Candidate Encryption & Blind Signing:** Encrypts a $k$-candidate one-hot vote vector under Paillier homomorphic encryption and obtains an unlinkable RSA blind signature over the encrypted vector digest.
- **Phase 4 — Merged ZKP Gate, Sealing & Zeroization:** Verifies nullifier uniqueness (preventing double voting), checks a single merged ZKP proof statement (Merkle membership + one-hot validity), seals the ballot with an 8-round Feistel SPN cipher and integrity signature, appends it to the ballot box, and zeroizes volatile EVM secrets (`s_v` and `_volatile`).
- **Phase 5 — Parallel Tallying & Public Audit:** Uses multi-worker MapReduce aggregation to homomorphically sum ciphertexts overall and per polling center, reconstructs the secret key via 3-of-5 threshold decryption, and verifies published ballot receipts.

---

## Experimental Runtime Benchmark ($V=500, k=4, \text{Constituencies}=10$)

Measured on a Python prototype using standard libraries:

| Metric | Measured Value | Notes / Interpretation |
| :--- | :--- | :--- |
| **Phase 1 Setup Time** | `228.38 ms` | Partitioned Merkle trees across 10 constituencies |
| **Phase 1 Peak Memory** | `277.77 KB` | Measured via `tracemalloc` |
| **Phase 2 Avg Auth Latency** | `0.0104 ms / voter` | Near-instant validation |
| **Phase 3 Avg Enc + Blind Latency** | `3.0768 ms / voter` | $k=4$ Paillier encryptions + RSA blind signing |
| **Phase 4 Avg ZKP + Seal Latency** | `0.5055 ms / voter` | Merged ZKP check, nullifier update, Feistel-8 seal & zeroization |
| **End-to-End Per-Vote Latency** | `3.5943 ms` (`StdDev: 1.1610 ms`) | Full per-voter pipeline latency |
| **Single-Node Throughput** | `278.22 votes/sec` | Per-node processing capacity |
| **Phase 5 Parallel Tally (4 workers)** | `180.03 ms` (`500/500` verified) | Full unsealing, homomorphic tally & 3-of-5 decryption |

---

## Exact Cryptographic Operation Count ($V=100, k=4, C=5$)

Empirical operation counts confirming theoretical asymptotic complexity:

| Primitive / Operation | Exact Count | Asymptotic Scaling |
| :--- | :--- | :--- |
| `Poseidon_Hash` | `1002 ops` | $O(V \log V)$ (partitioned by constituency in scale mode) |
| `Paillier_Enc` | `400 ops` | $O(V \cdot k)$ |
| `Paillier_Homomorphic_Mul` | `400 ops` | $O(V \cdot k)$ |
| `RSA_ModExp` | `400 ops` | $O(V)$ ($O(1)$ blind-sign overhead per voter regardless of $k$) |
| `Feistel8_BlockOp` | `100 ops` | $O(V)$ |
| `ZKP_Verify` | `100 ops` | $O(V)$ (single merged proof verification per voter) |

---

## National-Scale Projection (240 Million / 24 Crore Voters)

Assuming an **80% voter turnout** (**192 million votes**) cast over an **8-hour voting window** (**28,800 seconds**):

- **Target Average Throughput:** $\frac{192,000,000}{28,800} \approx \mathbf{6,667\text{ votes/sec}}$
- **Estimated Parallel Verification Nodes:** **~24 nodes** at baseline average load (`6,667 / 278.22 ≈ 23.96`), and **~35–40 nodes** recommended in deployment to absorb peak-hour surges and provide fault redundancy.
- **Scaling Bottlenecks & Mitigations:** Use constituency-level Merkle trees, a distributed in-memory nullifier store (e.g., Redis Cluster) for $O(1)$ duplicate checks, and parallel MapReduce workers for post-election tallying.

---

## Repository Structure

```text
Hybrid-Crypto-EVM-Voting/
├── README.md                 # Architecture, benchmarks, complexity & scaling guide
├── evoting_prototype.py      # 5-phase simulation & national-scale benchmark
└── benchmark_complexity.py   # Exact cryptographic operation counter

How to Run
Requires Python 3.8+ (pure Python standard library—no external dependencies required):
python evoting_prototype.py
python benchmark_complexity.py

