# DECOMPOSITION — Three Routes to a Better Shop

## 1. The subproblems

The main objective is to identify an effective inventory ordering policy by comparing three computational strategies under identical evaluation conditions.

I divide the task into seven subproblems:

**1. Shop environment and configuration**

Define the inventory states, legal ordering actions, demand distribution, costs and rewards using the supplied shop environment.

**2. Order-up-to sweep**

Evaluate different target inventory levels through simulation and select the best candidate policy.

**3. Value iteration**

Use the transition probabilities and expected rewards to calculate state values and derive an optimal ordering policy.

**4. Q-learning**

Learn state-action values through interaction with the environment without using its transition model.

**5. Common evaluation**

Evaluate the three policies using the same expected discounted return. Compare their performance and calculate regret relative to the optimal policy.

**6. Sensitivity and computational budget analysis**

Change the delivery fee while keeping the other shop parameters constant. Investigate how the results change when the available experience budget is limited.

**7. Recommendation and reporting**

Collect the experimental results, explain the differences between the methods, identify their limitations and recommend a suitable approach.

These subproblems cover the entire workflow without duplicating responsibilities. Policy generation is separated from policy evaluation so that no method receives an unfair scoring advantage.

## 2. Inputs, outputs and data flow

| Subproblem | Inputs | Outputs |
|---|---|---|
| Environment | Shop parameters, demand probabilities, random seed | Environment, legal actions and rewards |
| Order-up-to sweep | Simulator, candidate stock levels, simulation budget | Selected target level and inventory policy |
| Value iteration | Transition table P, reward table R, discount factor | State-value vector and optimal policy |
| Q-learning | Observed states, actions, rewards, learning parameters and seeds | Q-table and learned policy |
| Evaluation | Three policies, shop configuration and discount factor | Policy scores, regret and performance statistics |
| Sensitivity analysis | Modified delivery fee and experience budgets | Comparative results under different conditions |
| Reporting | Experimental measurements and algorithmic principles | Results file and written recommendation |

The shop contains 11 possible inventory states and 11 potential ordering actions. However, the legal actions depend on the current inventory level.

The value vector has shape (11,), the Q-table has shape (11, 11), and the transition probability table has shape (11, 11, 11).

Data flow:

1. Configure the original shop environment.
2. Generate ordering policies independently using the three strategies.
3. Pass the generated policies to the common evaluation function.
4. Record the scores and regret values.
5. Modify the delivery fee and repeat the comparison.
6. Compare the experience-based methods under equal day budgets.
7. Export the measurements and prepare the final recommendation.

Invalid actions must be excluded. If an algorithm fails to converge or an invalid policy is produced, its result must be checked before evaluation. Missing or unsuccessful experiments must not be reported as valid measurements.

## 3. Constraints, assumptions and the reason for the split

### Constraints

- All methods must use the same shop configuration during each experiment.
- The discount factor must remain at 0.95.
- Randomized experiments must use the same ten seeds.
- Ordering actions must respect the storage capacity.
- Q-learning must learn from experience without accessing the transition model.
- Value iteration may use the supplied transition probabilities and rewards.
- All final policies must be evaluated using the same scoring rule.
- During sensitivity analysis, only the delivery fee should change.
- All reported numerical results must come from the executed notebook.

### Assumptions

The environment is assumed to be a stationary Markov decision process. Demand follows a fixed probability distribution, orders arrive immediately, and unmet demand is lost rather than carried forward.

The supplied simulator is assumed to represent the shop correctly. The common evaluation function is assumed to calculate comparable expected discounted returns.

### Alternative decomposition

An alternative approach would be to divide the task into three independent experiments, one for each algorithm, with separate implementation and evaluation procedures.

I rejected this approach because it could introduce inconsistent evaluation settings and duplicate experimental logic. Separating policy generation from common evaluation makes the comparison more reliable, reproducible and easier to verify.

The most important assumption is that the shop model accurately represents the environment. If demand patterns or delivery conditions change unpredictably, the optimal policy calculated from the original model may no longer be optimal in practice.

The selected decomposition makes it possible to distinguish algorithmic performance from the effects of environmental conditions and computational limitations.
