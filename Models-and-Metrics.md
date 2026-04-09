<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#learning-model">Learning Model</a></li>
    <li><a href="#learning-objective">Learning Objective</a></li>
    <li><a href="#reward-function">Reward Function</a></li>
    <li><a href="#metrics-and-logging">Metrics and Logging</a></li>
    <li><a href="#evaluation-perspective">Evaluation Perspective</a></li>
    <li><a href="#what-is-logged">What Is Logged</a></li>
    <li><a href="#why-it-is-used">Why It Is Used</a></li>
  </ol>
</details>

## Learning Model

The system uses a **Deep Q-Network (DQN)** as the learning algorithm responsible for decision-making.

Since the environment operates with a discrete action space of three possible actions, DQN is a natural choice. The model learns a policy by estimating the expected cumulative reward (Q-values) for each action given the current state.

At each step, the agent observes the environment, selects an action, and updates its internal representation based on the reward received and the next state. Over time, this process allows the agent to learn strategies that balance short-term gains with long-term performance.


## Learning Objective

The objective of the agent is to learn how to optimally operate the battery energy storage system under varying conditions of generation, demand, and pricing.

This includes:

- Charging when energy is cheap or abundant
- Discharging when energy is expensive or demand is high
- Respecting operational constraints such as SOC limits

The problem is inherently sequential, requiring the agent to anticipate future conditions rather than optimizing only immediate outcomes.


## Reward Function

The reward function defines what the agent is optimizing. In this system, it is primarily based on financial performance.

The core component is the `FinancialReward`, which evaluates the net economic result of each action based on energy intake, energy offtake, and current price signals.

This reward can be extended through a composite structure (`RewardFunction`) that allows multiple components to be combined. These may include incentives for arbitrage, penalties for constraint violations, or additional operational objectives.

The reward is also logged in a decomposed form, allowing detailed analysis of each contributing factor.


## Metrics and Logging

During training and evaluation, the system records a set of metrics that describe both agent behavior and system performance.

These include:

- Total reward and reward per component
- Selected actions and power setpoints
- Battery state of charge over time
- Energy flows, including PV generation, load, and grid usage
- Price signals and tariff periods

These metrics are generated at each step and can be used to monitor convergence, diagnose issues, and compare different strategies.


## Evaluation Perspective

The evaluation of the model goes beyond raw reward values. It also considers how the agent behaves under different conditions and whether its decisions are physically and economically consistent.

Key aspects include:

- Stability of the learned policy
- Ability to exploit tariff structures (energy arbitrage)
- Respect for system constraints
- Efficiency in balancing local generation and grid interaction

This broader perspective ensures that the learned policy is not only optimal in theory but also meaningful in practice.


## What Is Logged

At each timestep, WandB records information that reflects both the agent’s behavior and the system’s response. This includes the immediate reward, decomposed reward components, selected actions, battery state of charge, and power setpoints.

In addition to agent-specific data, the system logs energy-related variables such as photovoltaic generation, remaining load, grid usage, and current tariff conditions. These variables provide the necessary context to interpret the agent’s decisions.

Over time, this results in a complete trajectory of the training process, allowing detailed inspection of how the policy evolves.


## Why It Is Used

The use of WandB helps ensuring that experiments are reproducible, comparable, and interpretable. Since the system involves multiple interacting components - simulation, control logic, and learning - it becomes difficult to understand behavior without structured tracking.

By recording all relevant variables, WandB enables:

- Consistent comparison between different runs
- Identification of training instabilities
- Analysis of reward convergence and policy behavior

This is particularly important in reinforcement learning, where results can vary significantly depending on initialization and hyperparameters.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/f9f48df6-fe7b-48ac-be57-53e002e997d9" />
