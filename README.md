# Inventory-q-learning
tabular 98.3% optimal
# Inventory Restocking Optimization with Q-Learning

## Overview

This project uses **reinforcement learning (Q-learning)** to develop an intelligent inventory restocking policy for a warehouse. The goal is to maximize long-term profit by teaching an agent when and how much inventory to reorder based on current stock levels and incoming inventory.

The agent learns through repeated interactions with an inventory simulation environment, receiving rewards based on its restocking decisions and their impact on warehouse profitability.

## Problem Description

The warehouse must make inventory decisions while accounting for:
- Current inventory levels.
- Units already in transit from previous orders.
- Restocking costs and delayed inventory arrivals.
- Uncertain customer demand.

The agent observes the current inventory state and chooses among three possible actions: ordering 0, 5, or 10 units. It receives rewards based on the resulting inventory and financial outcomes.

## Methodology

A tabular Q-learning algorithm was implemented to learn an effective restocking policy.

Key components include:
- **State representation:** 63 possible states based on current stock and units in transit.
- **Action space:** Three possible restocking decisions (0, 5, or 10 units).
- **Q-learning:** Updated action-value estimates using rewards and the maximum estimated value of the next state.
- **Exploration strategies:** Compared greedy selection, constant epsilon, decaying epsilon, and an exploration-function approach.
- **Hyperparameter experiments:** Evaluated different learning rates and discount factors to understand their effects on policy performance.

## Results

The Q-learning agent was trained over 2,000 episodes using a decaying epsilon exploration strategy.

| Metric | Result |
|---|---:|
| Learned policy average 30-day profit | $470.38 |
| Optimal policy average 30-day profit | $478.63 |
| Percentage of optimal profit | 98.3% |
| Policy agreement with optimal | 92% |

The learned policy achieved approximately **98.3% of the optimal policy's profit**, demonstrating that Q-learning can discover effective inventory management decisions.

Experiments also showed that a learning rate of 0.1 and discount factor of 0.9 produced strong results. Decaying epsilon provided a useful balance between exploration and exploitation.

## Technologies

- Python
- NumPy
- Reinforcement Learning
- Q-Learning
- Inventory Optimization

## Key Takeaways

This project strengthened my understanding of reinforcement learning, Markov Decision Processes, exploration versus exploitation, and hyperparameter tuning. It also demonstrated how an agent can learn cost-effective operational decisions through repeated interaction with a simulated environment.
