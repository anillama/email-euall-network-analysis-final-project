# Email Communication Network Analysis — SNAP email-EuAll

> **A graph mining and network analysis project exploring centrality, community structure, and node embeddings in a large-scale real-world email network.**

---

## 👉 Start here: [`main_notebook.ipynb`](./main_notebook.ipynb)

🎥 **Project Video:** [https://www.youtube.com/watch?v=f-sZwP_UEis]

---

## Project Overview

This project analyzes the **email-EuAll** dataset from the Stanford SNAP repository — a directed email communication network from a large European research institution. With 265,214 users and 420,045 directed email interactions, the dataset offers a rich window into real-world communication patterns.

Using both course-taught techniques (PageRank, centrality measures, community detection) and an external method (node2vec graph embeddings), this project investigates which nodes are structurally "important," how users cluster into communities, and whether learned embeddings capture structure that centrality scores miss.

---

## Research Questions

| # | Question | Technique |
|---|----------|-----------|
| **RQ1** | Do centrality measures (degree, betweenness, closeness, PageRank) agree on which nodes are "important"? | Course — Graph centrality analysis |
| **RQ2** | What community structure exists in the network, and which algorithm (Louvain vs. Label Propagation) finds it best? | Course — Community detection |
| **RQ3** | Do node2vec embeddings cluster nodes differently from raw centrality features? | External — Node embeddings + k-means |

---

## Key Results

- **RQ1:** PageRank and degree centrality correlate moderately (Spearman ρ = 0.60), but betweenness centrality diverges significantly (ρ ≈ 0.40), identifying structurally different "broker" nodes. Top-10 overlap between betweenness and degree centrality is only 2/10.
- **RQ2:** Louvain community detection achieves a modularity of **Q = 0.773** (86 communities), substantially outperforming Label Propagation (Q = 0.675, 2,284 communities). The network exhibits strong community structure — ~5,870× more clustered than a random graph of the same density.
- **RQ3:** node2vec embeddings produce more cohesive clusters (higher silhouette score) than raw centrality features, suggesting that structural neighborhood context captured by random walks adds value beyond point-level metrics.

---

## Dataset

| Property | Value |
|----------|-------|
| Name | email-EuAll |
| Source | [Stanford SNAP](https://snap.stanford.edu/data/email-EuAll.html) |
| Type | Directed, unweighted graph |
| Nodes | 265,214 (email users) |
| Edges | 420,045 (sender → receiver) |
| Density | ~6 × 10⁻⁶ (highly sparse) |
| Degree distribution | Power-law / scale-free |

**The dataset is automatically downloaded** by the notebook from the SNAP URL — no manual download needed.

**Preprocessing steps:**
1. Parse the edge list, ignoring comment lines
2. Build a directed graph with NetworkX
3. Extract the Largest Weakly Connected Component (LCC) — 224,832 nodes (84.8% of the full graph) — for analyses that require connectivity (closeness centrality, community detection)

---

## How to Reproduce

This project was built and run in **Google Colab** (Python 3.12).

1. Open [`main_notebook.ipynb`](./main_notebook.ipynb) in Google Colab
2. Run all cells from top to bottom — the notebook downloads the dataset automatically
3. For the node2vec cells, the `node2vec` package is installed inline via `!pip install node2vec`

To run locally, install dependencies from the requirements file:

```bash
pip install -r requirements.txt
```

---

## Key Dependencies

| Package | Version |
|---------|---------|
| Python | 3.12 |
| networkx | 3.6.1 |
| numpy | 2.0.2 |
| pandas | 2.2.2 |
| scikit-learn | 1.6.1 |
| node2vec | 0.4.6 |
| matplotlib | 3.10.0 |

Full dependency list: [`requirements.txt`](./requirements.txt)

---

## Repo Structure

```
email-euall-network-analysis/
│
├── main_notebook.ipynb          # 👈 Main deliverable — curated final analysis
├── README.md                    # This file
├── requirements.txt             # Full Colab environment snapshot
├── .gitignore
│
└── checkpoints/
    ├── checkpoint_1.ipynb       # CP1 — Dataset exploration & EDA
    └── checkpoint_2.ipynb       # CP2 — Research question formation & pilot runs
```

---

## References

- Leskovec, J. & Krevl, A. (2014). *SNAP Datasets: Stanford Large Network Dataset Collection.* http://snap.stanford.edu/data
- Grover, A. & Leskovec, J. (2016). node2vec: Scalable Feature Learning for Networks. *KDD 2016.* https://arxiv.org/abs/1607.00653
- NetworkX Documentation: https://networkx.org/documentation/stable/
- scikit-learn Documentation: https://scikit-learn.org/stable/
