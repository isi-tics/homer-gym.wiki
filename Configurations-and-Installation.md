This guide walks through the complete setup process required to run ```Homer-Gym```, including dependencies, configurations, and environment variables.

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#prerequisites">About Prerequisites</a>
      <ul>
        <li><a href="#wandb-configuration">WandB Configuration</a></li>
        <li><a href="#why-use-wandb">Why Use WandB?</a></li>
      </ul>
    </li>
    <li>
      <a href="#project-configuration-env_variablesenv">Project Configuration (env_variables.env)</a>
      <ul>
        <li><a href="#homer-pro-configuration">HOMER Pro Configuration</a></li>
          <ul>
             <li><a href="#enegy-model-file">Enegy Model File</a></li>
             <li><a href="#timing-parameters">Timing Parameters</a></li>
          </ul>
        <li><a href="#api-configuration">API Configuration</a></li>
          <ul>
             <li><a href="#required-variables">Required Variables</a></li>
          </ul>
        <li><a href="#ml-model-configuration">ML Model Configuration</a></li>
        <li><a href="#environment-configuration">Environment Configuration</a></li>
        <li><a href="#energy-tariff-tou-configuration">Energy Tariff (TOU) Configuration</a></li>
        <li><a href=#penalty-configuration">Penalty Configuration</a></li>
      </ul>
    </li>
    <li><a href="#install-requirements">Install Requirements</a></li>
  </ol>
</details>

## Prerequisites

Before starting, make sure you have the softwares bellow installed (click to follow each installation guide):

- [Homer Pro 3.18.4](https://homerenergy.com/docs/knowledgebase/article/download-install-and-license-homer-pro/)
- [Python 3.13](https://www.python.org/downloads/release/python-3130/)
- [MATLAB 6](https://www.mathworks.com/help/install/ug/install-products-with-internet-connection.html)
- WandB (```pip install wandb```)

```PS: The configuration process of WandB will be more specified in the next sections.```   

These tools are required to support:

1. Industrial-grade energy sismulation (HOMER Pro);
2. Control logic and scripting (Python);
3. Simulation orchestration (MATLAB);
4. Experiment tracking and reproducibility (WandB);

### WandB Configuration

Follow these steps to configure WandB:

1. Install WandB

```bash
pip install wandb
```

2. Login to your account

```bash
wandb login
```
You will be prompted to enter your API key, available at: https://wandb.ai/settings

3. 

### Why Use WandB?

Weights & Biases ```(WandB)``` is used to ensure experiment tracking, reproducibility, and analysis.   

In Homer-Gym, WandB allows you to:

- Track training metrics (reward, loss, convergence)
- Log system states, actions, and performance indicators
- 


## Project Configuration (```env_variables.env```)

### HOMER Pro Configuration 

1. Locate the executable path:

```bash
your_full_path/HOMER Energy/HOMER Pro x64/HomerPro.exe
```

2. Define your path in the ```.env``` file:

```bash
HOMER_APPLICATION_PATH="your_path/HOMER Energy/HOMER Pro x64/HomerPro.exe"
```

#### Enegy Model File

You must provide a ```.homer``` file:

```bash
ENERGY_MODEL_PATH="your_path/simulation.homer"
```

This file contains:

- System configuration (PV + BESS)
- Load profiles
- Economic parameters

#### Timing Parameters

```bash
HOMER_OPENING_TIME=15
HOMER_STARTING_TIME=15
```

These parameters control:

- Time delay for HOMER initialization
- Synchronization with the API and MATLAB


### API Configuration

The **REST API** connects:

- DRL Agent (Python)
- MATLAB
- HOMER Pro

#### Required Variables

```bash
API_NAME="Python-MATLAB Mediator"
API_ADDRESS="http://127.0.0.1:5000"
```

Make sure:

- The API server is running before training
- The address matches your local or remote setup


### ML Model Configuration

Defines how the DRL agent behaves:

```bash
MODEL_NAME="DQN"  # or "PPO"
YEARS_OF_SIMULATION=2
DAYS_OF_SIMULATION=365
STRATEGY_VERSION=1
```

**Explanation:**   
**MODEL_NAME** → Choose algorithm to be used (DQN or PPO)   
**YEARS_OF_SIMULATION** → Number of full simulation cycles   
**DAYS_OF_SIMULATION** → Episode length   
**STRATEGY_VERSION** → 


### Environment Configuration
Defines system constraints and simulation resolution:

```bash
STEPS_PER_DAY=48
PV_PEAK=50
SOC_MIN=20
SOC_MAX=90
```

**Explanation:**   
**STEPS_PER_DAY** = 48 → 30-minute intervals   
**PV_PEAK** → Installed PV capacity   
**SOC_MIN / SOC_MAX** → Battery operating limits   


### Energy Tariff (TOU) Configuration

Defines Time-of-Use pricing:

```bash
TOU_RATE_OFF_PEAK=0.610
TOU_RATE_INTERMEDIATE=0.913
TOU_RATE_PEAK=1.382
```
```bash
TOU_OFF_PEAK="21:30 - 16:00"
TOU_INTERMEDIATE="16:30 - 17:00 - 20:30 - 21:00"
TOU_PEAK="17:30 - 20:00"
```

**Purpose:**
- Enable energy arbitrage strategies
- Guide the DRL agent to:
1. Charge during low-cost periods
2. Discharge during peak pricing


### Penalty Configuration

```bash
PENALTY_WEIGHT=5.0
```

Controls how strongly the agent is penalized for:

- Violating battery constraints
- Unsafe or inefficient actions


## Install Requirements

After following and understanding the steps above, now it's time to install the requirements and run the project.

1. Clone the repo

```bash
git clone https://github.com/isi-tics/homer-gym.git
cd homer-gym
```

2. Activate Virtual Environnement

In this project, we use the package and project manager ```uv```. Then, to activate de virtual environnement, you will only need to do a few steps:

```bash
pip install uv              #if framework not installed yet

cd homer-gym
uv sync

source .venv/bin/activate   # Linux/Mac
.venv\Scripts\activate      # Windows
```

3. Install Dependencies

```bash
pip install -r requirements.txt
```

4. Configure your ```.env```

Follow the steps of [configuration](#project-configuration-env_variablesenv) and make sure everything is working properly.

5. Run project

Inside the ```homer-gym``` folder, do:

```bash
python main.py
```
