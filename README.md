# Reinforcement Learning Project : Comparative Study of DQN, PPO, SAC and TD3

__Authors:__ Olympe Bulté, Jonas Hoecker, Riccardo Seccia, Tiphany Thai Duc
__Institute:__ École Polytechnique de Lausanne (EPFL), Physics Department
__Contact:__ (olympe.bulte, jonas.hoecker, riccardo.seccia, tiphany.thaiduc)@epfl.ch

This folder contains training and analysis scripts for comparing four reinforcement learning algorithms across classic Gymnasium environments:

- **DQN** — Deep Q-Network
- **PPO** — Proximal Policy Optimization
- **SAC** — Soft Actor-Critic
- **TD3** — Twin Delayed Deep Deterministic Policy Gradient

The used environments are:

- **Acrobot** - Discrete torque applied at a joint between two links {-1, 0, +1}
- **Cartpole** - Discrete force moving a cart to balance a pole upright {0, +1}
- **MountainCarContinuous** - Continuous engine force controlling acceleration to climb a hill [-1, +1]
- **Pendulum** - Continuous torque controlling the angle and stabilization of a pendulum

The project logs per-episode training metrics for each algorithm/environment pair, then uses separate plotting scripts to compare learning performance, computational cost, and wall-clock efficiency.

## Algorithms and environments

| Environment | Algorithms implemented |
|---|---:|---|
| `CartPole-v1` | DQN, PPO, SAC |
| `Acrobot-v1` | DQN, PPO, SAC |
| `MountainCarContinuous-v0` | PPO, SAC, TD3 |
| `Pendulum-v1` | PPO, SAC, TD3 |

## Output `.txt` files

Each training script writes its results to a `.txt` file. These files are used by the analysis scripts to compare the algorithms in terms of learning performance, computational cost, and wall-clock efficiency.

For example, running the DQN script on CartPole creates:

```text
dqn_cartpole_results.txt
```

The `.txt` files contain:
- `seed` - Random seed used for the run. Each algorithm is trained with several seeds, usually `0`, `1`, and `2`, to make the comparison more robust.
- `episode` - Episode number during training. One episode corresponds to one complete rollout in the environment, from reset until termination or truncation.
- `reward` - Total reward obtained during the episode. This is the main quantity used to evaluate learning performance. For environments with reward shaping, this column stores the true environment reward when specified in the script.
- `episode_time_seconds` - Wall-clock time, in seconds, required to complete the episode and the associated training updates.
- `memory_usage_mb` - Memory used by the Python process during training, measured in megabytes. This is used to compare the computational resource consumption of the algorithms.
- `episode_steps` - Number of environment steps taken during the episode.
- `total_steps` - Cumulative number of environment steps since the beginning of training for the current seed.
- `replay_buffer_size` - Size of the stored experience buffer or trajectory buffer. For off-policy methods such as DQN, SAC, and TD3, this corresponds to the number of transitions stored in replay memory. For PPO, this corresponds to the size of the current on-policy trajectory or rollout batch.

## Analysis scripts

The project contains three analysis scripts. These scripts do not train new agents. Instead, they read the `.txt` result files produced by the training scripts and generate plots used to compare the algorithms:

- `reward_episodes.py` - Plots the smoothed episode reward as a function of episode number.
- `reward_wallclock.py` - Plots the smoothed episode reward as a function of cumulative wall-clock time.
- `time_histogram.py` - Compares the average computation time per environment step for each algorithm and environment.

## Requirements

The scripts use Python with the following main packages:

```text
numpy
pandas
matplotlib
gymnasium
torch
tensorflow
tqdm
psutil
```




