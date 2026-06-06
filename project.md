---

## 🚀 Personal Project: Apply Quantum K-Means to Real Data

Now that you have understood and implemented the quantum K-Means pipeline on a synthetic `make_blobs` dataset, it is time to apply it to **real data** of your choice. Each student should pick **one dataset** from the catalogue below **and one analysis angle** from the list that follows, so that no two projects are identical.

### 📊 Dataset catalogue (scikit-learn)

All of these datasets are available directly from `sklearn.datasets` with no external download needed (except Olivetti Faces, which is fetched on first use). The qubit counts below follow the recipe **3 + ⌈log₂ d⌉** from the Exercise 4 discussion of P2, and the state-preparation cost is what dominates runtime in simulation.

| Dataset | Features $d$ | Padded $d$ | Data qubits | Total qubits | Feasibility | Link |
|---|---|---|---|---|---|---|
| **Iris** (flowers) | 4 | 4 | 2 | 5 | 🟢 Very fast, ideal starter | [load_iris](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html) |
| **Wine** (chemistry) | 13 | 16 | 4 | 7 | 🟢 Fast | [load_wine](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_wine.html) |
| **Breast Cancer** (diagnostic) | 30 | 32 | 5 | 8 | 🟡 Moderate (larger sample count) | [load_breast_cancer](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html) |
| **Digits** (handwritten 8×8) | 64 | 64 | 6 | 9 | 🟡 Moderate, state-prep starts to bite | [load_digits](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html) |
| **Olivetti Faces** (64×64 images) | 4096 | 4096 | 12 | 15 | 🔴 Slow (~minutes per iteration) | [fetch_olivetti_faces](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_olivetti_faces.html) |
| **Sentence embeddings** (e.g., MiniLM) | 384–768 | 512/1024 | 9–10 | 12–13 | 🔴 Slow + external dependency (`sentence-transformers`) | see note below |
| Overview of all sklearn toy datasets | — | — | — | — | — | [sklearn toy datasets](https://scikit-learn.org/stable/datasets/toy_dataset.html) |

**On text embeddings (768 features) — an honest assessment.** Yes, they are technically feasible: padding 768 to 1024 requires 10 data qubits, and the Aer simulator handles 13 total qubits trivially in memory. **However**, `prepare_state` for a generic dense 1024-dim vector generates a state-preparation sub-circuit with roughly $2^{10}$ gates, and this sub-circuit is invoked twice per distance call. With even a modest subset of samples and a few iterations, total runtime on Colab CPU easily reaches several hours. If you want to go this route, I recommend: **(i)** subsample the corpus aggressively (≤50 sentences), **(ii)** reduce shots to ~1024 for a first exploratory run, and **(iii)** budget a single overnight execution rather than interactive experimentation. A much more practical alternative is to apply dimensionality reduction (PCA to 8–16 components) to your embeddings before running quantum K-Means — this is also a legitimate project angle in itself (see angle D below).

### 🎯 Analysis angles (pick one)

Each angle is self-contained; combine it with any dataset from the catalogue above.

**A. Faithful replication.** Apply the exact P3 pipeline to your chosen dataset, tune `k_clusters` by inspection, and report: (1) side-by-side classical vs quantum centroid positions, (2) agreement rate between the two cluster assignments (how many points end up in the "same" cluster under both methods), (3) Adjusted Rand Index against the true labels from the dataset. *Goal: confirm that quantum K-Means is algorithmically equivalent to classical on real data, within the expected statistical tolerance.*

**B. Shot-budget study.** Fix a dataset and a value of $k$, then run quantum K-Means at several shot budgets (e.g., `shots ∈ [256, 1024, 4096, 16384]`). For each, record how many iterations are needed to converge and how many points are misclassified compared to the classical reference. *Goal: empirically quantify the shot–quality trade-off of P2 Eqs. (13)–(14) in a realistic clustering task, not on a single distance.*

**C. Noise and boundary sensitivity.** Replace the `MinMaxScaler` with controlled additive noise at varying levels and study when the quantum version starts to diverge from the classical one. Which points are most vulnerable to reassignment errors — interior points or boundary points? *Goal: understand the failure modes of quantum distance estimation in the regime where the overlap becomes too small, connecting back to the small-overlap discussion at the end of P2.*

**D. Dimensionality-reduction comparison.** Take a high-dimensional dataset (Breast Cancer, Digits, or even text embeddings) and compare three variants: (1) classical K-Means on the full feature vector, (2) classical K-Means on a PCA-reduced vector of $d' \in \{2, 4, 8\}$ components, (3) quantum K-Means on the same PCA-reduced vector. *Goal: investigate whether the natural preprocessing for quantum (reducing dimension to avoid prohibitive qubit and state-prep costs) also helps or hurts the classical baseline. This is a genuinely open question in practical QML.*

**E. Cluster-number exploration (the "elbow method"). **Fix a dataset and run both classical and quantum K-Means for $k \in \{2, 3, 4, 5, 6\}$. For each $k$, compute the inertia (sum of squared distances to closest centroid, which you can now compute either classically or quantumly). Plot inertia vs $k$ and discuss whether the classical and quantum elbow curves suggest the same optimal $k$. *Goal: check that the quantum distance oracle is good enough not only for assignment but for model-selection decisions on top of it.*

**F. Open proposal.** If you have a well-motivated idea that does not fit any of the above — a different dataset of your own, a different quantum ML primitive (nearest neighbour, quantum kernel classifier, etc.), or a cross-comparison with another quantum framework (PennyLane, Cirq) — **pitch it to the instructor before starting**. Original ideas are encouraged.

### 📝 Deliverables

Independent of the chosen dataset and angle, every project must include:

1. A Jupyter notebook with **reproducible code** (fixed random seeds, documented dependencies, version info).
2. A **short introduction** (≤1 page) stating the chosen dataset, chosen angle, and the specific research question.
3. **At least one informative plot** beyond the standard scatter (e.g., shot-budget curve, iteration trajectory, confusion matrix, elbow curve).
4. A **discussion section** (≤1 page) with honest conclusions, including what did *not* work and why. Referring back to the numbered equations of P2 (Eqs. (1)–(14)) in your reasoning is strongly encouraged.
5. Estimated **total execution time** on your hardware, broken down by quantum and classical phases.

### ⏱️ Time budget guideline

- Angles A, B, E on Iris/Wine/Breast Cancer: **2–4 hours** of work, runs in minutes.
- Angle C on any dataset: **3–5 hours**, runs in minutes.
- Angle D on Digits or higher: **4–6 hours** of work, runs in tens of minutes.
- Any angle on Olivetti Faces or text embeddings: **1 full day** of work, expect multi-hour single runs. Only recommended if you are confident in your Python/Qiskit workflow.

Start small (Iris + angle A is a perfectly respectable project). Scale up only after you have something working end-to-end.