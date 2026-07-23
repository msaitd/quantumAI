# A Quantum Cognitive Agent Architecture — reproducible proofs-of-concept
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Reproducible code for the two small, fully **classically simulable** computational proofs-of-concept
reported in *Toward a Quantum Cognitive Agent Architecture: From Quantum-Like Cognition to Hybrid
Quantum-Classical AI and Quantum-Native Cognitive Agents* — (i) a decision-layer **question-order (QQ)
equality** test and (ii) a few-qubit **variational quantum-circuit (VQC) policy** trained by the exact
parameter-shift gradient on a non-separable contextual-bandit task. Both run on a laptop with NumPy
alone; no quantum hardware, SDK, or external data is required.

> **Central claim.** A single quantum-information vocabulary — density operators, POVMs, completely
> positive trace-preserving maps, and parametrized quantum policies — can unify three largely
> disconnected literatures (quantum-like cognition, hybrid quantum-classical machine learning, and
> speculative quantum-mind proposals) into one epistemically disciplined, nine-layer reference
> architecture. The two proofs-of-concept **ground** the proposal rather than inflate it: the quantum
> decision layer reproduces the parameter-free QQ-equality to machine precision where a generic
> classical order model does not; and a two-qubit VQC policy learns a non-linearly-separable task. The
> framework makes **no** claim that the brain is a quantum computer, that quantum AI yields
> consciousness, or that it confers a general computational advantage.

---

## ⚠️ Scope and claims (read first)
**This repository contains code only — two self-contained classical simulations.** It is a
*proof-of-integration*, not a demonstration of quantum advantage. Specifically, the code shows that:
- the quantum decision layer satisfies the **QQ-equality** (q = 0) to machine precision, a
  parameter-free signature that a generic classical order-effect model violates; and
- a small **VQC policy** can be trained end-to-end by the analytic parameter-shift gradient on a task
  that is not linearly separable.

It does **not** show, and the accompanying manuscript does not claim, that the brain is a quantum
computer, that any of this yields consciousness, or that the architecture confers a general
computational speed-up. Speculative (Level-3, quantum-native) components of the architecture are
explicitly labelled as such in the paper and are **not** part of this code.

---

## Repository structure
```
simulation_qq.py   Decision-layer proof-of-concept (Python): tests the question-order (QQ)
                   equality of a quantum measurement model against a generic classical
                   order-effect model over random instances; writes fig_qq.{png,pdf}.
vqc_demo.py        Hybrid proof-of-concept (Python, Level 2 / layer L5): a two-qubit variational
                   quantum-circuit policy trained by the exact parameter-shift policy gradient on a
                   non-separable (XOR) contextual-bandit task; writes fig_vqc.{png,pdf}.
figures/           Generated figures (300 dpi PNG + vector PDF/EPS).
requirements.txt   Python dependencies.
```

## Installation
```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
Python 3.10+. The simulations use only NumPy; Matplotlib renders the figures. No quantum SDK or GPU is
required — every result is an exact classical statevector computation.

## Reproducing the results
Run each script from the repository root:
```bash
python simulation_qq.py     # decision-layer QQ-equality test  → fig_qq
python vqc_demo.py          # VQC contextual-bandit policy      → fig_vqc
```
Both scripts are **deterministic** (fixed random seeds). Expected output:
- **QQ-equality** — the quantum decision layer yields max|q| ≈ 8×10⁻¹⁶ (machine precision), whereas the
  generic classical order model yields a broad distribution with std(q) ≈ 0.28 and |q| > 0.05 in ~84%
  of random instances.
- **VQC policy** — expected reward rises from ~0.41 to the optimal 1.00 within the training budget.

## Reproducibility controls (design summary)
- **Fixed seeds** — both experiments are fully deterministic and reproducible run-to-run.
- **Exact classical simulation** — statevector arithmetic; no sampling or hardware noise model, so
  results are hardware-independent.
- **Parameter-free comparison** — the QQ-equality prediction has *no* free parameters; the classical
  baseline is a generic order-effect model, not a tuned strawman.
- **Analytic gradients** — the VQC is optimised with the exact parameter-shift rule, not finite
  differences.
- **Bounded claims** — the code demonstrates a falsifiable signature and trainable integration, never a
  quantum speed-up.

## Citation
> Dündar, M. S. (2026). *Toward a Quantum Cognitive Agent Architecture: From Quantum-Like Cognition to
> Hybrid Quantum-Classical AI and Quantum-Native Cognitive Agents.* Manuscript under review.

*(Will be updated with DOI/journal once available.)*

## License
Code is released under the [MIT License](LICENSE). This license covers **the code only**.

## Author
**Mehmet Sait Dündar**, Medical Imaging Techniques, Halil Bayraktar Health Services Vocational School,
Erciyes University, Kayseri, Türkiye.
ORCID: [0000-0002-0336-4825](https://orcid.org/0000-0002-0336-4825).

## Acknowledgement
No funding was received for this work. The proofs-of-concept rely only on open-source scientific Python
(NumPy, Matplotlib) and are fully classically simulable; no quantum hardware or proprietary data was
used.
