# JUSTIFICATION — Three Routes to a Better Shop

## 1. What was held identical

All policies were evaluated using the same exact expected discounted return, starting with stock 5 and a discount factor of 0.95. The randomized routes used the same ten seeds, while value iteration was deterministic.

The shop parameters, scoring rule, demand distribution and legal ordering actions remained identical for all three methods within each experiment. During the sensitivity analysis, only the fixed delivery fee was changed.

## 2. Computational principles

### Order-up-to sweep

The sweep uses simulation to compare a restricted family of policies. It evaluates different target inventory levels and selects the best-performing candidate. It is easy to explain and implement, but even unlimited sampling cannot discover a policy outside that family.

### Value iteration

Value iteration uses the Bellman backup:

`Q(s,a) = R(s,a) + gamma * sum P(s'|s,a) V(s')`

It combines immediate expected reward with discounted expected future value. The driver takes the maximum over legal actions and repeats until convergence.

With a finite discounted Markov decision process and a correct model, the Bellman optimality operator is a contraction, supporting convergence to the optimal value function. The method uses no sampled days, but it requires a transition and reward model.

### Q-learning

Q-learning is a model-free reinforcement learning algorithm. Epsilon-greedy exploration samples legal actions or selects the best known action.

The update moves the selected Q entry toward:

`r + gamma * max Q(s',a')`

The supplied driver decreases the learning rate with visits. A calendar truncation is not a terminal shop state, so the update still includes future value.

Unlike value iteration, Q-learning does not require transition probabilities. However, finite experience does not guarantee convergence to the optimal policy.

## 3. Empirical evidence

### Original shop without delivery fees

| Route | Mean score (KZT) | Mean regret | Score SD | Days per run | Backups | Seconds per run |
|---|---:|---:|---:|---:|---:|---:|
| Order-up-to sweep | 8,460.2 | 0.0 | 0.0 | 33,000 | 0 | 0.72 |
| Value iteration | 8,460.2 | 0.0 | 0.0 | 0 | 25,476 | 0.02 |
| Q-learning | 8,421.0 | 39.2 | 41.5 | 100,000 | 100,000 | 4.58 |

The sweep selected level 4 in every run. Value iteration found the same policy: order up to 4 when stock is at most 3.

Q-learning reached the optimal score in its seed-0 run, but across the seeds its scores ranged from 8,341.5 to 8,460.2. A successful individual run therefore does not establish consistent optimality.

Value iteration achieved the optimal result without requiring sampled experience. The sweep also achieved the optimum, demonstrating that a simple restricted policy can be sufficient under favourable conditions.

### Changing the delivery fee

I selected a fixed delivery fee of 300 KZT because the sensitivity table showed a clear gap between the best order-up-to rule and the optimum while both scores remained positive. Only the delivery fee changed.

| Route | Mean score (KZT) | Mean regret | Score SD | Days per run | Backups | Seconds per run |
|---|---:|---:|---:|---:|---:|---:|
| Order-up-to sweep | 3,393.2 | 1,896.2 | 0.0 | 33,000 | 0 | 0.58 |
| Value iteration | 5,289.4 | 0.0 | 0.0 | 0 | 24,618 | 0.03 |
| Q-learning | 5,255.0 | 34.4 | 51.1 | 100,000 | 100,000 | 4.78 |

Value iteration now orders up to 6 only when stock is at most 1. This separates the reorder threshold from the target stock level, reducing the frequency of paying the delivery fee.

The sweep still selected level 4 and cannot express this separate threshold. Q-learning can represent such a policy because its action depends on the current state.

The fee experiment shows that the original tie was conditional on the shop configuration rather than evidence that the sweep is generally optimal.

At a delivery fee of 50 KZT, the best restricted policy had regret of 54.3 KZT, while at 400 KZT its regret increased to 2,864.5 KZT.

### Experience budget comparison

| Q-learning days | Q mean regret | Q SD | Q worst regret | Sweep actual days | Sweep mean regret | Sweep worst regret |
|---:|---:|---:|---:|---:|---:|---:|
| 1,000 | 749.4 | 438.9 | 1,506.4 | 2,200 | 1,973.0 | 2,434.2 |
| 3,000 | 367.9 | 322.0 | 1,122.5 | 2,200 | 1,973.0 | 2,434.2 |
| 10,000 | 302.5 | 337.0 | 958.3 | 9,900 | 1,919.3 | 2,126.4 |
| 30,000 | 79.2 | 60.1 | 194.8 | 29,700 | 1,896.2 | 1,896.2 |
| 100,000 | 34.4 | 51.1 | 163.5 | 99,000 | 1,896.2 | 1,896.2 |

Q-learning had lower mean regret at every tested budget in the shop with a delivery fee. Its mean regret decreased as the budget increased, although variability was not strictly decreasing.

The sweep approached the best policy in its restricted family but retained substantial regret.

The budgets are approximate rather than exactly matched because the sweep uses whole episodes and requires a minimum number of episodes. In particular, it used more days than Q-learning at the smallest budget.

Value iteration is not included in this sampled-day comparison because it uses the model rather than sampled experience.

## 4. Defence of the selected solution

I recommend value iteration for a shop manager who has a reliable transition model, known rewards and a stable demand distribution.

It is the strongest recommendation for this small, known Markov decision process because it reaches the benchmark score without sampled days and with low measured computation time.

In the original shop, value iteration achieved a score of 8,460.2 KZT. After introducing the delivery fee, it achieved 5,289.4 KZT, compared with 3,393.2 KZT for the sweep.

However, acquiring and validating a model can itself be expensive. If transition probabilities are unavailable or unreliable, Q-learning becomes a stronger candidate.

For a manager who only has experience and no reliable transition model, I recommend Q-learning, provided sufficient experience and safe exploration are available.

If a reliable simulator exists, the delivery fee is negligible, and the manager values simplicity, the order-up-to sweep may be preferable despite its restricted policy family.

Therefore, the appropriate algorithm depends not only on the final score but also on available information, computational resources, experience and operational requirements.

## 5. Limits and sensitivity of the conclusion

The comparison does not establish which algorithm is universally best.

The shop and prices are synthetic, demand is stationary, the state space is small, and the scoring function assumes a known model.

A real shop might have changing demand, delivery delays, uncertain costs and safety constraints. Real exploration may incur financial losses. The exact scoring model used for evaluation would not necessarily be available to a real manager.

The measured runtimes are specific to this Google Colab session and exclude the cost of obtaining the model or building a simulator.

Expected model backups and sampled Q-learning backups are not equivalent units of computational work. The final policy scores do not measure the cumulative cost of exploration during training.

The tested seeds and learning settings do not establish statistical significance or guarantee convergence in other environments.

A more flexible simulation-based policy search could also perform differently from the restricted order-up-to sweep tested here.

Consequently, the recommendation could change if demand becomes unpredictable, the state space increases significantly, the transition model becomes unreliable or the cost of collecting experience changes.

## AI-use declaration

During this assignment, I used ChatGPT as a supporting tool to clarify theoretical concepts, structure my work and receive programming guidance.

I worked through the notebook step by step in Google Colab, completed the required functions with AI assistance, executed the tests and conducted all the comparative experiments. I also managed my GitHub repository, maintained the required commit order and generated the results file.

ChatGPT helped me understand the differences between value iteration, Q-learning and the order-up-to sweep, resolve technical issues and interpret the experimental results. It also assisted with code implementation, the decomposition and the organization of the written justification.

All numerical results presented in this report were obtained from my own notebook execution. No experimental data were fabricated or generated by AI.

The use of AI supported the completion of the assignment and helped me connect theoretical concepts with practical implementation.
