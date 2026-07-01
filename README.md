# Quantum-phase-Estimation-over-qiskit
# Quantum Phase Estimation (QPE) — Qiskit Implementation

An implementation of the **Quantum Phase Estimation (QPE)** algorithm using Qiskit. QPE is a foundational quantum algorithm that estimates the phase (eigenvalue) associated with an eigenvector of a unitary operator, and serves as a key subroutine in Shor's algorithm, quantum chemistry simulations, and HHL (linear systems solver).

---

## Table of Contents

- [Overview](#overview)
- [Algorithm](#algorithm)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Results](#results)
- [How It Works](#how-it-works)
- [References](#references)

---

## Overview

Given a unitary operator $U$ and one of its eigenvectors $|\psi\rangle$ such that:

$$U|\psi\rangle = e^{2\pi i \theta}|\psi\rangle$$

QPE estimates the phase $\theta \in [0, 1)$ to $n$ bits of precision using $n$ counting qubits and controlled applications of $U$.

**Circuit components:**
1. **Counting register** — $n$ qubits initialized to $|0\rangle$, put into superposition via Hadamard gates.
2. **Eigenstate register** — holds $|\psi\rangle$.
3. **Controlled-$U^{2^k}$ operations** — apply powers of $U$ controlled on each counting qubit.
4. **Inverse Quantum Fourier Transform (QFT†)** — decodes the phase into a binary fraction on the counting register.
5. **Measurement** — the counting register collapses to an $n$-bit binary approximation of $\theta$.

---

## Requirements

```
python >= 3.9
qiskit >= 1.0
qiskit-aer
matplotlib
numpy
```

---

## Installation

```bash
git clone https://github.com/saksham966/quantum-algorithms-qiskit.git
cd quantum-algorithms-qiskit/qpe

python -m venv venv
source venv/bin/activate    # On Windows: venv\Scripts\activate

pip install qiskit qiskit-aer matplotlib numpy
```

---

## Usage

Run the demo script (estimates the phase of a T-gate, $\theta = 1/8$):

```bash
python qpe.py
```

Or use the function directly in your own code:

```python
from qpe import qpe_circuit
from qiskit_aer import AerSimulator
from qiskit import transpile

# 3 counting qubits, T-gate as the unitary (theta = 1/8)
qc = qpe_circuit(n_counting_qubits=3, theta=1/8)

sim = AerSimulator()
result = sim.run(transpile(qc, sim), shots=1024).result()
counts = result.get_counts()
print(counts)
```

---

## Project Structure

```
qpe/
├── qpe.py              # Core QPE circuit construction
├── qft.py              # QFT and inverse QFT building blocks
├── utils.py            # Helper functions (binary-to-decimal phase conversion, plotting)
├── examples/
│   ├── t_gate_demo.py     # theta = 1/8 (exact, 3 qubits)
│   ├── arbitrary_phase.py # Estimating an arbitrary/irrational phase
│   └── shor_subroutine.py # QPE as used inside order-finding
└── README.md
```

---

## Results

For an exact phase like $\theta = 1/8$ with $n = 3$ counting qubits, QPE returns the correct bitstring `100` (= 1/8) with ~100% probability, since the phase is exactly representable in 3 bits.

For phases that aren't exactly representable in $n$ bits (e.g., $\theta = 1/3$), the output is a probability distribution peaked around the closest binary approximation — increasing $n$ improves precision at the cost of circuit depth.

| Counting Qubits (n) | Precision | Success Probability (exact phase) |
|---|---|---|
| 3 | 1/8 | ~100% |
| 5 | 1/32 | ~100% |
| 8 | 1/256 | ~100% |

---

## How It Works

1. **Initialization** — Apply $H^{\otimes n}$ to the counting register, prepare $|\psi\rangle$ (eigenstate) in the target register.
2. **Controlled unitaries** — For each counting qubit $k$ (0-indexed), apply $CU^{2^k}$ controlled on qubit $k$, entangling phase information into the counting register via phase kickback.
3. **Inverse QFT** — Apply $QFT^\dagger$ to the counting register to transform the phase-encoded state into a measurable computational basis state.
4. **Measurement & decoding** — Measure the counting register; convert the resulting bitstring $b_1b_2...b_n$ to a decimal phase estimate:

$$\theta \approx \sum_{k=1}^{n} b_k \cdot 2^{-k}$$

---

## References

- Nielsen & Chuang, *Quantum Computation and Quantum Information*, Chapter 5.
- [Qiskit Textbook — Quantum Phase Estimation](https://qiskit.org/textbook)
- IBM Quantum Documentation

---

## Author

**Saksham** — B.Tech (Integrated M.Tech), Applied Geophysics, IIT (ISM) Dhanbad
GitHub: [@saksham966](https://github.com/saksham966)
