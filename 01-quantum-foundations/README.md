# Project 01: Single-Qubit Experiments Using NumPy

## Overview

This project explores the fundamental concepts of quantum computing by simulating a single qubit using Python and NumPy.

The notebook demonstrates how quantum states are represented mathematically and how basic quantum gates transform these states. It also explores measurement probabilities and the probabilistic nature of quantum systems.

## Objectives

- Understand the representation of a qubit using state vectors.
- Explore computational basis states \(|0\rangle\) and \(|1\rangle\).
- Implement basic quantum gates using NumPy.
- Understand the Hadamard, Pauli-X and Pauli-Z gates.
- Calculate measurement probabilities.
- Observe how quantum gates transform qubit states.

## Concepts Covered

### 1. Qubit Representation

A qubit is the basic unit of quantum information. Its general state can be represented as:

\[
|\psi\rangle = \alpha|0\rangle + \beta|1\rangle
\]

where \(\alpha\) and \(\beta\) are complex probability amplitudes satisfying:

\[
|\alpha|^2 + |\beta|^2 = 1
\]

### 2. Quantum Gates

The project implements three fundamental quantum gates:

- **Hadamard (H):** Creates an equal superposition when applied to \(|0\rangle\).
- **Pauli-X (X):** Flips the computational basis states.
- **Pauli-Z (Z):** Changes the phase of the \(|1\rangle\) component.

### 3. Measurement Probabilities

The probability of measuring a qubit in state \(|0\rangle\) or \(|1\rangle\) is calculated using the squared magnitude of its probability amplitudes.

## Technologies Used

- Python
- NumPy
- Jupyter Notebook
- Visual Studio Code

## Experiments Performed

1. Representing computational basis states.
2. Creating and normalising a qubit state.
3. Applying the Hadamard gate.
4. Applying the Pauli-X gate.
5. Applying the Pauli-Z gate.
6. Calculating measurement probabilities.
7. Comparing the results of different quantum gate operations.

## Key Results

- Applying the Hadamard gate to \(|0\rangle\) produces an equal superposition:

\[
H|0\rangle = \frac{|0\rangle + |1\rangle}{\sqrt{2}}
\]

- Applying the Pauli-X gate to \(|0\rangle\) produces \(|1\rangle\).
- Applying the Pauli-Z gate changes the phase of the \(|1\rangle\) component.
- Measuring the Hadamard state gives a 50% probability of obtaining either 0 or 1.

## Repository Structure

```text
quantum-safe-cybersecurity/
│
└── 01-quantum-foundations/
    │
    ├── Quantum_Project_01_Single_Qubit_Experiments.ipynb
    └── README.md
```

## Learning Outcome

Through this project, I developed an understanding of single-qubit quantum states, state-vector representation, basic quantum gates and measurement probabilities.

This project establishes the mathematical and computational foundation for exploring multi-qubit systems, quantum circuits and quantum algorithms.

## Future Scope

The concepts learned in this project will be extended to:

- Multi-qubit quantum systems.
- Quantum entanglement.
- Quantum circuit simulation using Qiskit.
- Quantum computing applications in cybersecurity.

