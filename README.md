# BDH Live Brain

Interactive dashboard for exploring the internal behavior of the **Baby Dragon Hatchling (BDH)** model during generation.

### Features

- 🔬 Live byte-by-byte generation and inspection
- 📊 6-layer X/Y sparsity and active-neuron analysis
- 🎯 Next-byte probabilities, top-k predictions, and entropy
- 📈 Sparsity, entropy, activity, and prediction graphs
- 🧪 Sparsity vs. prediction-uncertainty analysis

### Status

> **Prototype phase.** This project is currently a visualization and experimentation prototype.

⚠️ **The dashboard currently uses test/synthetic data.** The displayed measurements are not real measurements from BDH and should not be treated as experimental results.

### Running

```bash
python3 -m http.server 8000