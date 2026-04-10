# BESS Dispatch Environment with Hybrid Feature Builder

## Overview

The BESS Dispatch Environment is a reinforcement learning environment that models a Battery Energy Storage System (BESS) interacting with a power grid. When used with the Hybrid Feature Builder, the environment provides a normalized observation space suitable for RL algorithms and a discrete action space for controlling the BESS.

## Data Structure

### Observation Space (Hybrid Feature Builder)

The observation space is a 15-dimensional continuous vector where each feature is normalized to the range [-1, 1]. The features are:

| Index | Feature | Description | Normalization Range |
|-------|---------|-------------|-------------------|
| 0 | Time of Use | Current time-of-use period indicator | [-1, 1] |
| 1 | Holiday Flag | -1 if holiday, 1 if regular day | {-1, 1} |
| 2 | Year (normalized) | Normalized year of simulation | [-1, 1] |
| 3 | Month sin | Cyclical encoding of month (sin(2*$\pi$*month/12)) | [-1, 1] |
| 4 | Month cos | Cyclical encoding of month (cos(2*$\pi$*month/12)) | [-1, 1] |
| 5 | Day sin | Cyclical encoding of day of month (sin(2*$\pi$*day/31)) | [-1, 1] |
| 6 | Day cos | Cyclical encoding of day of month (cos(2*$\pi$*day/31)) | [-1, 1] |
| 7 | Hour sin (30-min steps) | Cyclical encoding of hour (30-min steps) sin(2*$\pi$*step/48) | [-1, 1] |
| 8 | Hour cos (30-min steps) | Cyclical encoding of hour (30-min steps) cos(2*$\pi$*step/48) | [-1, 1] |
| 9 | Day of week sin | Cyclical encoding of day of week (sin(2*$\pi$*day/7)) | [-1, 1] |
| 10 | Day of week cos | Cyclical encoding of day of week (cos(2*$\pi$*day/7)) | [-1, 1] |
| 11 | SOC Percent | Battery State of Charge percentage | [0, 100]% → [-1, 1] |
| 12 | PV Power Available | Available solar power | [0, battery_capacity] kW → [-1, 1] |
| 13 | Load Requested | Electrical load demand | [0, battery_capacity] kW → [-1, 1] |
| 14 | TOU Rate | Time-of-use electricity price | [TOU_OFF_PEAK, TOU_PEAK] → [-1, 1] |

**Implementation Details:**
- The observation space is defined as `gymnasium.spaces.Box(low=-1, high=1, shape=(15,), dtype=np.float64)`
- All 15 features are actively used in the observation vector
- All features are normalized using min-max scaling to [-1, 1] range (except cyclic features which are naturally in [-1, 1])

### Action Space

The action space is discrete with 3 possible actions:

| Action Code | Action Type | Description |
|-------------|-------------|-------------|
| 0 | NOTHING | No charging/discharging (idle) |
| 1 | CHARGE | Charge the battery from grid or excess PV |
| 2 | DISCHARGE | Discharge the battery to serve load |

**Implementation Details:**
- Defined as `gymnasium.spaces.Discrete(3)`
- Maps to `ActionSpace` enum: NOTHING(0), CHARGE(1), DISCHARGE(2)
- Each action corresponds to a specific `Action` subclass that computes the power setpoint

### Environment State

The environment maintains the following internal state:

| Attribute | Type | Description |
|-----------|------|-------------|
| `max_steps` | int | Maximum number of steps per episode |
| `reward_function` | RewardComponent | Function to calculate rewards |
| `feature_builder` | HybridFeatureBuilder | Builds observation features |
| `current_step` | int | Current step in episode |
| `effect` | Effect | Result of last action |
| `action` | Action | Last action taken |
| `done` | bool | Episode termination flag |
| `reward` | float | Reward from last step |
| `cumulative_reward` | dict[str, float] | Accumulated rewards by category |
| `action_space` | Discrete | Available actions (size=3) |
| `observation_space` | Box(15,) | Normalized observation features |

## Hybrid Feature Builder Details

### Constructor
```python
HybridFeatureBuilder(routine: Routine, tou_manager: TOUManager)
```
- `routine`: Contains timestamp and holiday information
- `tou_manager`: Manages time-of-use rates and periods

### Observation Building Process
The `build_features()` method creates the observation vector by:

1. Getting current simulation state from HOMER:
   - Battery SOC (absolute kWh and percentage)
   - PV power available
   - AC bus load requested

2. Calculating battery capacity from SOC values:
   ```
   battery_capacity_kwh = (100 * soc_absolute) / soc_percent if soc_percent > 0 else 100
   ```

3. Normalizing each feature to [-1, 1] range:
   - Time of use: Direct float value of TOU period
   - Holiday flag: -1 for holiday, 1 for regular day
   - Timestamp features: 9-dimensional cyclical encoding from routine.timestamp:
     * Year (normalized): [-1, 1]
     * Month sin/cos: [-1, 1] each
     * Day sin/cos: [-1, 1] each
     * Hour (30-min steps) sin/cos: [-1, 1] each
     * Day of week sin/cos: [-1, 1] each
   - SOC percent: Min-max normalized [0, 100]% → [-1, 1]
   - PV power: Min-max normalized [0, battery_capacity] → [-1, 1]
   - Load requested: Min-max normalized [0, battery_capacity] → [-1, 1]
   - TOU rate: Min-max normalized [TOU_OFF_PEAK, TOU_PEAK] → [-1, 1]

4. Concatenating all 15 features into the observation vector in this order:
   - Index 0: Time of Use (from tou_manager)
   - Index 1: Holiday Flag (from routine)
   - Indices 2-10: Timestamp features (year_norm, month_sin, month_cos, day_sin, day_cos, hour_sin_30m, hour_cos_30m, dow_sin, dow_cos)
   - Index 11: SOC Percent
   - Index 12: PV Power Available
   - Index 13: Load Requested
   - Index 14: TOU Rate

### Feature Normalization
All continuous features use min-max normalization:
```
normalized = 2 * (value - min) / (max - min) - 1
```

This maps the input range [min, max] to [-1, 1].

## Environment Interface

### Reset
```python
reset(seed: int | None = None, options: dict[str, Any] | None = None) -> tuple[np.ndarray, dict[str, Any]]
```
- Resets environment to initial state
- Returns initial observation (15-dim np.ndarray) and empty info dict
- Sets `current_step = 0` and `done = False`

### Step
```python
step(action: int) -> tuple[np.ndarray, float, bool, bool, dict[str, Any]]
```
- Executes one time step in the environment
- **Parameters:**
  - `action`: Integer in {0, 1, 2} representing NOTHING, CHARGE, DISCHARGE
- **Returns:**
  - `observation`: 15-dim np.ndarray (empty array if done=True)
  - `reward`: Float reward from reward function
  - `terminated`: Bool indicating if episode ended (always False in this implementation)
  - `truncated`: Bool indicating if episode was truncated (always False)
  - `info`: Dict containing diagnostic information

### Info Dictionary
The `info` dict contains:
- `Agent/action`: Action taken (0, 1, 2)
- `Agent/Power_Setpoint`: Power setpoint in kW (negative=discharge, positive=charge)
- `Agent/SOC_percent`: Battery state of charge percentage
- `Energy/Excess_PV`: Excess PV power available (kW)
- `Energy/Remaining_Load`: Load not served by PV (kW)
- `Energy/Price`: Current TOU electricity price
- `Energy/Peak`: Current TOU period indicator
- Periodic reward summaries (every 48 steps): `Reward/{category}` keys

## Usage Example

```python
from src.engine.bess_dispatch_env import BESSDispatchEnv
from src.engine.feature_builder_strategies.hybrid_feature_builder import HybridFeatureBuilder
from src.engine.reward_functions.ctg_reward_function import CTGRewardFunction
from src.domain.entities.routine import Routine
from src.domain.entities.tou_manager import TOUManager

# Create components
routine = Routine(...)  # Initialize with timestamp/holiday data
tou_manager = TOUManager(...)  # Initialize with TOU schedule
feature_builder = HybridFeatureBuilder(routine, tou_manager)
reward_function = CTGRewardFunction()

# Create environment
env = BESSDispatchEnv(
    max_steps=1000,
    reward_function=reward_function,
    feature_builder=feature_builder
)

# Reset and run episode
observation, info = env.reset()
for step in range(1000):
    action = env.action_space.sample()  # Random action for example
    observation, reward, terminated, truncated, info = env.step(action)
    if terminated or truncated:
        break
```

## Integration Notes

### HOMER/MATLAB Integration
- The environment interfaces with HOMER simulation through `HOMERApplication.get_state()`
- When `done=True`, the environment returns an empty observation to prevent deadlock
- The HOMER simulation advances only during `reset()` and when `done=False` in `step()`

### Reward Function Compatibility
- Works with any `RewardComponent` implementation
- Expected to provide `calculate(effect: Effect) -> float` method
- May optionally provide `separated_rewards` attribute for detailed reward tracking

### Action Outcomes
Each action maps to a specific physical outcome:
- **NOTHING**: 0 kW power setpoint
- **CHARGE**: Charges battery (positive power setpoint) using:
  1. Excess PV power first
  2. Grid power if needed and SOC < SOC_MAX
- **DISCHARGE**: Discharges battery (negative power setpoint) to serve load when:
  1. Load > 0 and SOC > SOC_MIN
  2. Limited by max discharge power

## Configuration Requirements

The environment requires the following configuration in `config/settings.py`:
- `TOU_RATE_OFF_PEAK`: Minimum TOU rate for normalization
- `TOU_RATE_PEAK`: Maximum TOU rate for normalization
- `SOC_MIN`: Minimum state of charge percentage (e.g., 10)
- `SOC_MAX`: Maximum state of charge percentage (e.g., 90)

## Limitations and Considerations

1. **Observation Space**: Currently uses only 7 of 15 features; features 7-14 are zero-padded
2. **Action Space**: Limited to 3 discrete actions; no variable power levels
3. **Normalization**: Depends on accurate battery capacity estimation from SOC values
4. **HOMER Coupling**: Tightly coupled to HOMER simulation state through singleton service
5. **Reward Calculation**: Depends on external reward function implementation

## Extension Points

1. **Feature Engineering Enhancements**: Modify or enhance the 15-dimensional feature set (e.g., add weather forecasts, grid signals)
2. **Continuous Actions**: Replace Discrete action space with Box for variable power control
3. **Alternative Normalization**: Implement different feature scaling methods
4. **Multi-agent Support**: Extend to handle multiple BESS units
5. **Different Reward Structures**: Plug in various reward function implementations