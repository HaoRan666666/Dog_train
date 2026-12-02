<h1 align="center">Dog_train</h1>
<p align="center"><strong>Reinforcement Learning for Wheeled-Legged Locomotion</strong></p>

<p align="center">
  <a href="https://github.com/isaac-sim/IsaacLab"><img alt="Isaac Lab" src="https://img.shields.io/badge/Isaac%20Lab-344054?style=flat-square"></a>
  <a href="https://developer.nvidia.com/isaac/sim"><img alt="Isaac Sim" src="https://img.shields.io/badge/Isaac%20Sim-344054?style=flat-square"></a>
  <a href="https://pytorch.org/"><img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-344054?style=flat-square"></a>
  <a href="https://github.com/leggedrobotics/rsl_rl"><img alt="RSL-RL" src="https://img.shields.io/badge/RSL--RL-344054?style=flat-square"></a>
  <img alt="PPO" src="https://img.shields.io/badge/PPO-344054?style=flat-square">
  <a href="https://mujoco.org/"><img alt="MuJoCo" src="https://img.shields.io/badge/MuJoCo-344054?style=flat-square"></a>
  <a href="https://onnx.ai/"><img alt="ONNX" src="https://img.shields.io/badge/ONNX-344054?style=flat-square"></a>
</p>

<p align="center"><strong>English</strong> | <a href="README_CN.md">简体中文</a></p>

<p align="center">Reinforcement learning training and cross-simulator validation for the RP_wd four-wheeled legged robot.</p>

## Demonstrations

<table>
  <tr>
    <td align="center"><strong>Platform Climbing</strong><br><img src="https://raw.githubusercontent.com/HaoRan666666/Robocon_Wheeldog_2026/main/docs/media/platform_isaaclab.gif" width="360" alt="Platform Climbing · Isaac Lab · 85 cm shown"><br>Isaac Lab · 85 cm shown</td>
    <td align="center"><strong>Blind Stair Traversal</strong><br><img src="https://raw.githubusercontent.com/HaoRan666666/Robocon_Wheeldog_2026/main/docs/media/stair25cm_isaaclab.gif" width="360" alt="Blind Stair Traversal · Isaac Lab · 25 cm steps"><br>Isaac Lab · 25 cm steps</td>
  </tr>
  <tr>
    <td align="center"><strong>Bipedal Locomotion</strong><br><img src="https://raw.githubusercontent.com/HaoRan666666/Robocon_Wheeldog_2026/main/docs/media/biped_turns_mujoco.gif" width="360" alt="Bipedal Locomotion · MuJoCo Sim2Sim · rear-wheel balance and driving"><br>MuJoCo Sim2Sim · rear-wheel balance and driving</td>
    <td align="center"><strong>Fall Recovery</strong><br><img src="https://raw.githubusercontent.com/HaoRan666666/Robocon_Wheeldog_2026/main/docs/media/recovery_supine_mujoco.gif" width="360" alt="Fall Recovery · MuJoCo Sim2Sim · recovery from a supine pose"><br>MuJoCo Sim2Sim · recovery from a supine pose</td>
  </tr>
</table>

## Overview

Dog_train uses Isaac Lab on Isaac Sim to train RP_wd locomotion policies in parallel with RSL-RL PPO. It covers blind terrain traversal, platform climbing, rear-wheel locomotion, fall recovery and depth-based locomotion. It also supports TorchScript and ONNX export and policy replay in MuJoCo.

## Technical Highlights

### Terrain-Adaptive Reward

The platform task uses the difference between the 95th and 5th percentiles of local ray-hit heights. It classifies a patch as flat below **5 cm** and switches the scales of selected posture and joint penalties. On flat ground, it penalizes body tilt and deviation from the nominal pose. During a climb it allows more pitch and changes the joint penalties while keeping a separate roll penalty. [Platform configuration](source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_platform_cfg.py) · [Reward functions](source/Dog/Dog/tasks/manager_based/RP_wd/mdp/rewards.py)

### Foxglove Visualization

The Foxglove bridge streams robot poses, joint states, IMU signals and contact points during MuJoCo replay.

1. Install `foxglove-sdk` in the MuJoCo Python environment and run the replay command with `--no-foxglove` removed.
2. In Foxglove Desktop, select **Open connection → Foxglove WebSocket** and connect to `ws://127.0.0.1:8765`.
3. Add a **3D** panel for `/scene` and `/contacts`. Add a **Plot** panel for fields such as `/joints/LF_HIP_JOINT.position` or `/imu/angular_velocity.z`.

[Launch command and topic list](sim2sim/README.md#foxglove)

## Supported Tasks

| Task | Task ID | Actor observation | Status |
| --- | --- | --- | --- |
| Flat locomotion | `RP_wd_Walk_Flat` | Proprioception | Training and MuJoCo replay supported |
| Blind stair traversal | `RP_wd_Walk_Terrain` | Proprioception | 25 cm stairs shown in simulation |
| Platform climbing and fall recovery | `RP_wd_Walk_Platform` | Proprioception | 85 cm climb and supine recovery shown in simulation |
| Rear-wheel locomotion | `RP_wd_Walk_Biped` | Proprioception | Rear-wheel driving and turning shown in simulation |
| Depth-based stairs | `RP_wd_Walk_Stair` | Proprioception + depth | MuJoCo replay path available |
| Depth-based platforms | `RP_wd_Walk_Platform_Depth` | Proprioception + depth | Experimental |
| Depth-based gaps | `RP_wd_Walk_Gap_Depth` | Proprioception + depth | Experimental, convergence unconfirmed |

Each RP_wd training ID has a corresponding `_Play` ID. Proprioceptive Actors also receive velocity commands and previous actions. [Full task registry and configuration guide](docs/tasks.md)

## Installation

Set up compatible Isaac Sim, Isaac Lab and PyTorch versions. Use **Python ≥ 3.10** and **`rsl-rl-lib >= 3.0.1`**, then install `Dog` in that environment. [Isaac Lab installation](https://isaac-sim.github.io/IsaacLab/v2.3.2/source/setup/installation/index.html)

```bash
git clone https://github.com/HaoRan666666/Dog_train.git
cd Dog_train

python -m pip install -e source/Dog
```

For logging and export dependencies, see the [training guide](docs/training.md). For MuJoCo, see the [Sim2Sim guide](sim2sim/README.md).

## Quick Start

Run a headless asset check and a two-iteration PPO smoke test. For a full training run, choose task-specific parallelism and iteration counts from the [training guide](docs/training.md).

```bash
python scripts/zero_agent.py --task RP_wd_Walk_Flat --num_envs 4 --headless

python scripts/rsl_rl/train.py --task RP_wd_Walk_Flat --num_envs 8 \
  --max_iterations 2 --logger tensorboard --headless
```

Set `/path/to/model.pt` to a local training checkpoint. `play.py` replays the policy and automatically exports beside the checkpoint in `exported/`. An MLP exports `policy.pt` and `policy.onnx`. A depth Actor exports its encoder and Actor as separate ONNX files. Add `--input gamepad` to `keyboard_play.py` to use a controller.

```bash
python scripts/rsl_rl/play.py --task RP_wd_Walk_Flat_Play --num_envs 1 \
  --checkpoint /path/to/model.pt --real-time

python scripts/keyboard_play.py --task RP_wd_Walk_Flat_Play \
  --checkpoint /path/to/model.pt

tensorboard --logdir logs/rsl_rl
```

[Training, resume and CLI options](docs/training.md) · [Known issues](docs/troubleshooting.md)

## Sim2Sim

```text
Isaac Lab Training → Policy Checkpoint → Policy Export → MuJoCo Sim2Sim
```

The MLP runner consumes **TorchScript `policy.pt`**. The depth-stair runner reconstructs the network from the original **training `model_*.pt`** checkpoint and requires `raycaster_ext`. The standalone stair ONNX tools export and compare a separate encoder and Actor outside the simulation loop. In the MuJoCo runners, `--input keyboard` holds a zero velocity command and `--input gamepad` enables movement.

```bash
python sim2sim/lab2mujoco2.py --ckpt /path/to/exported/policy.pt \
  --input keyboard --no-foxglove

python sim2sim/lab2mujoco_stair.py --ckpt /path/to/stair/model.pt \
  --input keyboard --no-foxglove
```

[Dependencies, checkpoint formats, model switching and Foxglove](sim2sim/README.md) · [Depth export interfaces](docs/perception.md)

## Repository Structure

```text
Dog_train/
├── source/Dog/Dog/
│   ├── assets/
│   ├── robots/
│   ├── tasks/manager_based/
│   ├── policies/
│   ├── sensor/
│   └── utils/
├── scripts/
├── sim2sim/
├── my_utils/
└── docs/
```

## Related Repositories

- **Dog_train** provides reinforcement learning training, export and MuJoCo validation.
- **Robocon_Wheeldog_2026** is the complete robot project and motion showcase. [Project repository](https://github.com/HaoRan666666/Robocon_Wheeldog_2026)
- **Dog_deploy** contains hardware inference and deployment code. [CM5 branch](https://github.com/HaoRan666666/Dog_deploy/tree/CM5)

## Acknowledgements

[Isaac Lab](https://github.com/isaac-sim/IsaacLab) · [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac/sim) · [RSL-RL](https://github.com/leggedrobotics/rsl_rl) · [MuJoCo](https://mujoco.org/)
