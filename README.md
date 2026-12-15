# Contextual and Non-Stationary Multi-Armed Bandits

**Course:** Reinforcement Learning for Big Data  
**Author:** Aiym Samakova

## Project Overview

This project implements and compares multi-armed bandit algorithms for dynamic content personalization. The main objective is to evaluate exploration, exploitation, and adaptation to changing user preferences.

## Implemented Algorithms

- Classical ε-Greedy (Baseline)
- Linear ε-Greedy
- LinUCB
- Linear Thompson Sampling

All algorithms were implemented from scratch using NumPy.

## Experimental Setup

- Content items (arms): 12
- Contextual features: 6 + intercept
- Interactions: 20,000
- Runs per setting: 5
- Environments: Stationary, Sudden Shift, Gradual Drift
- Regularization parameter: λ = 1

## Evaluation Metrics

- Cumulative Reward
- Cumulative Expected Regret
- Running Average Reward
- Rolling CTR (1,000 interactions)
- Mean and Standard Deviation

## Results

| Algorithm | Stationary CTR | Sudden Shift CTR | Gradual Drift CTR |
|---|---:|---:|---:|
| Classical ε-Greedy | 83.91% | 75.32% | 85.55% |
| Linear ε-Greedy | 85.89% | 79.75% | 88.82% |
| LinUCB | **88.28%** | **83.12%** | **90.59%** |
| Linear Thompson Sampling | 83.28% | 77.24% | 86.99% |

LinUCB achieved the highest average CTR and lowest cumulative expected regret in all three environments.

## Hyperparameter Analysis

The best-performing values among the tested settings were:

- Linear ε-Greedy: ε = 0.05
- LinUCB: c = 1.0
- Linear Thompson Sampling: v = 0.5

## Repository Structure

| File | Description |
|---|---|
| `RLBD1.ipynb` | Complete implementation and experiments |
| `synthetic_log.csv` | Generated contextual dataset |
| `RLBD1_Report.pdf` | Experimental report, visualizations, and conclusions |
| `README.md` | Project documentation |

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- tqdm
- Google Colab

## How to Run

1. Download or clone this repository.
2. Open `RLBD1.ipynb` in Google Colab or Jupyter Notebook.
3. Run all cells sequentially.
4. Review the generated results, tables, and visualizations.

## Conclusion

The experiments demonstrate that contextual information can improve content recommendation performance. LinUCB achieved the best overall results under the tested conditions. The findings also highlight the importance of balancing exploration and exploitation in non-stationary environments.
