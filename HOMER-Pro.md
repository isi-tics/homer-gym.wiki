In this page will be explained more deeply the configurations needed to use HOMER Pro.

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#homer-pro">HOMER Pro</a>
      <ul>
        <li><a href="#what-is-homer-pro">What is HOMER Pro?</a></li>
        <li><a href="#general-configuration-workflow">General Configuration Workflow</a></li>
        <li><a href="#study-definition-design-tab">Study Definition (`Desing Tab`)</a></li>
        <li><a href="#economic-parameters-design-tab">Economic Parameters (`Desing Tab`)</a></li>
        <li><a href="#system-architecture">System Architecture</a></li>
        <li><a href="#component-parametrization">Component Parametrization</a></li>
        <li><a href="#core-execution-logic">Core Execution Logic</a></li>
        <li><a href="#time-resolution">Time Resolution</a></li>
        <li><a href="#enabling-external-control-custom-dispatch">Enabling External Control (Custom Dispatch)</a></li>
        <li><a href="#tariffs-and-economic-signals">Tariffs and Economic Signals</a></li>
        <li><a href="#what-homer-actually-delivers-to-the-controller">What HOMER Actually Delivers to the Controller</a></li>
      </ul>
    </li>
  </ol>
</details>


## HOMER Pro

### What is HOMER Pro?

HOMER Pro is a **simulation and optimization software** designed to model hybrid energy systems under realistic operational and economic conditions. It allows the user to represent components such as **photovoltaic systems, batteries, converters, and grid connections**, while evaluating their behavior over long time horizons.

Within Homer-Gym, HOMER Pro serves as the simulation backbone, responsible for reproducing the physical and economic dynamics of the energy system. While HOMER computes energy flows, constraints, and costs, the control logic can be handled externally.

### Requirements for MATLAB Co-Simulation

To enable integration with MATLAB, it is necessary to have:

- A valid [MATLAB 6 Installation](https://www.mathworks.com/help/install/ug/install-products-with-internet-connection.html)
- The HOMER-MATLAB Co-Simulation license ([`MATLAB Link`](https://homerenergy.com/homer-pro/matlab-link)), that is a module included in HOMER Pro depending on the [plan](https://homerenergy.com/homer-pro/pricing) you acquire

Without this license, the MATLAB Link functionality will not be available, and the co-simulation pipeline will not execute correctly.

### General Configuration Workflow

Configuring HOMER Pro for integration with external controllers requires building a consistent simulation scenario that captures both physical and economic aspects of the system. The process starts with defining the study context, then modeling the system architecture, and finally enabling interaction with external control logic.

### Study Definition (`Design Tab`)

The configuration begins in the Design tab, where the general information of the study is defined. This includes naming the project, optionally specifying authorship, and most importantly setting the geographical location through latitude, longitude, and time zone.

These parameters are not merely descriptive. They directly influence renewable generation profiles, such as solar irradiance, and ensure that any time-dependent elements—like tariffs—are aligned with the correct temporal context.

### Economic Parameters (`Design Tab`)

Once the study is defined, the next step is to establish the economic assumptions that will guide the simulation. This includes defining values such as the discount rate, inflation rate, project lifetime, and how the system should handle unmet demand.

These parameters form the basis for all financial calculations performed by HOMER Pro, including metrics like net present value and levelized cost of energy. As such, they play a central role in evaluating the performance of different control strategies.

### System Architecture

After defining the study context, the system itself must be constructed. This is done by adding components to the simulation environment, such as load profiles, renewable generation sources, storage systems, and grid connections.

A typical configuration includes a consumption profile representing demand, a photovoltaic system connected through a converter, and a battery energy storage system. Optionally, the system can be connected to the grid to enable import/export operations and tariff-based interactions.

This stage defines the physical structure of the problem that will later be controlled and optimized and must be done before enabling `Custom Dispatch` or exporting profiles to Simulink.

### Component Parametrization

Each component in the system must then be carefully parameterized to reflect realistic operating conditions. For the battery, this involves defining limits for state of charge, maximum charging and discharging power, and efficiency. The converter must be configured with its rated power, operational mode, and efficiency characteristics. The photovoltaic system requires information about installed capacity and derating factors, while the grid configuration includes tariffs, penalties, and possible incentives that is defined in the tab `Grid → Economics`.

These parameters collectively define the operational boundaries of the system and directly constrain the actions that any control strategy can take.

### Core Execution Logic 

For the system to work, HOMER must be configured so that it behaves as a time-stepped simulator controlled externally through the MATLAB Link.

Once properly configured, the execution flow is:

1. HOMER runs the simulation internally at 1-minute resolution
2. At each step, it interacts with MATLAB through the generated scripts
3. The current system state (energy, costs, constraints) is passed to MATLAB
4. The external controller (e.g., DRL agent) decides the action
5. HOMER applies the action to:
- Battery (charge/discharge)
- Inverter (power flow)
6. The simulation continues with updated system dynamics

The MATLAB integration relies on three scripts automatically generated by HOMER:

- `MatlabStartSimulation.m` → initializes the simulation and environment
- `MatlabDispatch.m` → executes control decisions at each timestep
- `MatlabFinishSimulation.m` → finalizes the simulation and handles outputs

These scripts must be correctly generated and accessible, as they form the communication bridge between HOMER and the external controller.

### Time Resolution

The first and most important configuration is setting the simulation timestep to `1 minute`.

This resolution defines:

- How often dispatch decisions are updated
- The temporal fidelity of battery and grid behavior
- The responsiveness of ancillary services

### Enabling External Control (Custom Dispatch)

To enable integration with external controllers such as MATLAB scripts or DRL agents, HOMER Pro provides a Custom Dispatch mode. This option can be activated in the system controller settings and allows the default internal dispatch logic to be overridden.

After setting the timestep, the next critical step is enabling:

`System → Controller → Custom Dispatch`

This step transfers control authority from HOMER to the external MATLAB interface.

Once enabled, HOMER uses the MATLAB Link to call the generated scripts at each timestep, allowing external logic to control the battery and inverter behavior.

<img width="600" alt="3401de84-f47a-467c-bfbf-c5382d4aa4fb" src="https://github.com/user-attachments/assets/e84d7080-2eee-4e6e-96e3-f5f3d4d5c3e9" />


### Tariffs and Economic Signals

The economic behavior of the system is strongly influenced by how tariffs and pricing mechanisms are defined. These are configured within the grid economics section, where it is possible to specify time-of-use tariffs, demand charges, and other financial parameters.

These signals are not only used for post-simulation analysis but also play a central role in shaping the objectives of external controllers. In learning-based approaches, they directly influence the reward function and guide the optimization process.

Define pricing structures in:

```bash
Grid → Economics
```

### What HOMER Actually Delivers to the Controller

Once everything is configured correctly, HOMER provides, at each timestep:

- Current energy balance
- Battery state (SOC)
- Load and generation values
- Cost signals (tariffs)
- Operational constraints

These variables are passed to MATLAB and subsequently to the controller, enabling closed-loop decision-making based on realistic system conditions.