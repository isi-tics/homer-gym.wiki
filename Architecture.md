<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#overview">Overview</a></li>
    <li><a href="#execution-flow">Execution Flow</a></li>
    <li><a href="#environment-bessdispatchenv">Environment: BESSDispatchEnv</a></li>
    <li><a href="#state-representation">State Representation</a></li>
    <li><a href="#action-space">Action Space</a></li>
    <li><a href="#environment-dynamics">Environment Dynamics</a></li>
    <li><a href="#integration-with-homer">Integration with HOMER</a></li>
    <li><a href="#data-interface-schema">Data Interface (Schema)</a></li>
    <li><a href="#experiment-tracking-wandb">Experiment Tracking (WandB)</a></li>
       <ul>
           <li><a href="#where-it-fits-in-the-pipeline">Where It Fits in the Pipeline</a></li>
       </ul>
  </ol>
</details>

## Overview

The system is designed as a co-simulation pipeline where an external controller interacts with an energy simulation environment. The core of this interaction is the `BESSDispatchEnv`, which acts as the interface between the learning agent and the underlying simulation driven by HOMER.

Instead of embedding intelligence inside the simulator, the architecture separates responsibilities. HOMER is responsible for energy balance and economic consistency, while the environment and agent handle decision-making. This separation allows the system to remain modular, reproducible, and extensible.


## Execution Flow

At runtime, the system follows a closed-loop interaction between environment, agent, and simulator.

The process starts when the environment is reset, returning an initial observation. At each step, the agent selects an action based on the current state. This action is then translated into an `Effect`, which represents how the battery and grid should behave in that timestep.

The environment computes the reward, updates the simulation state, and notifies all observers. These observers are responsible for synchronizing with **HOMER** through the API, advancing time, logging data, and checking stopping conditions.

The loop continues until the simulation reaches its termination criteria.


## Environment: BESSDispatchEnv

The `BESSDispatchEnv` encapsulates the entire decision-making interface. It defines how observations are constructed, how actions are interpreted, and how rewards are computed.

Internally, it depends on:

- A feature builder, responsible for transforming raw simulation data into observations
- A reward function, responsible for evaluating the effect of each action
- A set of observers, which handle synchronization, logging, and control

This design allows the environment to remain flexible while maintaining a consistent interaction protocol with the agent.


## State Representation

The state returned to the agent is built dynamically through feature builders. These features encode both physical and temporal information about the system.

Typical elements of the state include:

- Battery state of charge
- Available photovoltaic power
- Current load demand
- Time-related features (hour, tariff period, holiday indicators)
- Energy price signals

The goal of this representation is to provide enough information for the agent to make informed decisions without exposing unnecessary internal complexity.


## Action Space

The environment operates with a discrete action space composed of three possible decisions:

Do nothing
Charge the battery
Discharge the battery

Each action is mapped to a structured `Effect`, which defines quantities such as power setpoint, energy intake, and energy offtake.

This abstraction allows the agent to operate at a high level, while the environment handles the detailed interaction with the simulation.


## Environment Dynamics

When an action is executed, the environment computes its outcome based on the current system state.

Charging decisions consider the availability of excess photovoltaic generation and the current battery state of charge. If local generation is insufficient, the system may draw energy from the grid to charge the battery.

Discharging decisions prioritize supplying the remaining load, constrained by the battery’s limits. If the demand exceeds the discharge capacity, the remaining energy is imported from the grid.

If no action is taken, the system evolves without direct battery intervention.

These rules ensure that all actions remain physically consistent and aligned with system constraints.


## Integration with HOMER

The environment does not simulate the system directly. Instead, it interacts with HOMER through an API, using a structured data exchange format.

At each step, the current simulation state is retrieved, processed, and then updated after the action is applied. This includes variables such as PV generation, load demand, battery state, and grid interactions.

Observers play a key role in this integration by handling:

- State synchronization
- API communication
- Time progression
- Logging and monitoring

This design ensures that the environment remains decoupled from the simulation engine while maintaining consistency.


## Data Interface (Schema)

The interaction between components relies on a structured JSON format representing the system state.

This includes information about:

- Photovoltaic generation
- Load demand and supply
- Battery state and limits
- Grid energy exchanges
- Current timestep

This schema acts as a contract between the environment, the simulator, and any external controller, ensuring consistent communication across the system.


## Experiment Tracking (WandB)

The system includes an experiment tracking layer responsible for monitoring, recording, and organizing all relevant data generated during training and evaluation. This role is fulfilled by Weights & Biases (WandB).

WandB is not part of the decision-making process, nor does it interfere with the simulation or control logic. Instead, it operates as an external observer that captures what happens at each interaction step between the agent and the environment.

### Where It Fits in the Pipeline

WandB is triggered during the execution loop, immediately after each environment step has been completed. At this point, the system already has access to the updated state, the computed reward, and a structured set of metrics describing the outcome of the action.

Within the architecture, this functionality is naturally integrated through the **Callback observer**. After each call to `env.step()`, the environment notifies its observers, and the callback is responsible for collecting the generated data and sending it to WandB.

This design ensures that logging remains decoupled from both the environment and the learning algorithm, preserving modularity while enabling full observability of the system.


To know more about the training process go to [Models and Metrics](https://github.com/isi-tics/homer-gym/wiki/Models-and-Metrics)