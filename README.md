# Metaheuristic LoRA Tuning for Llama 3.1 (Unsloth)

This repository explores **metaheuristic hyperparameter tuning** for **LoRA fine-tuning** of **Llama 3.1** using **Unsloth**.  
Instead of picking LoRA settings manually (rank `r`, alpha `α`, dropout, learning rate, etc.), the project uses **search / optimization strategies** (for example: Genetic Algorithm, Particle Swarm Optimization, Simulated Annealing, Random Search) to find configurations that improve performance under a given compute budget.

---

## What this project does

- Fine-tunes **Llama 3.1** using **LoRA** adapters (efficient fine-tuning).
- Uses **Unsloth** for faster training and lower memory usage.
- Runs an **optimizer loop** that proposes hyperparameters → fine-tunes → evaluates → repeats.
- Tracks results and returns the **best configuration** based on an evaluation metric.

---

## Repository contents

- `Metaheuristic_LoRA_Tuning_Llama3_1_Unsloth.ipynb`  
  Main notebook containing the full pipeline:
  - dataset prep
  - model setup (Unsloth)
  - LoRA configuration
  - training loop
  - evaluation
  - tuning loop (metaheuristics)

> If your file names differ, update this section to match your repo.

---

## Quickstart

### 1) Clone the repo
```bash
git clone <YOUR_REPO_URL>
cd <YOUR_REPO_FOLDER>
