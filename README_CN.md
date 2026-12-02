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

<p align="center"><a href="README.md">English</a> | <strong>简体中文</strong></p>

<p align="center">面向 RP_wd 四轮足机器人的强化学习训练与跨仿真验证框架。</p>

## 运动演示

<table>
  <tr>
    <td align="center"><strong>高台攀爬</strong><br><img src="https://raw.githubusercontent.com/HaoRan666666/Robocon_Wheeldog_2026/main/docs/media/platform_isaaclab.gif" width="360" alt="高台攀爬 · Isaac Lab · 演示 85 cm"><br>Isaac Lab · 演示 85 cm</td>
    <td align="center"><strong>无视觉台阶通行</strong><br><img src="https://raw.githubusercontent.com/HaoRan666666/Robocon_Wheeldog_2026/main/docs/media/stair25cm_isaaclab.gif" width="360" alt="无视觉台阶通行 · Isaac Lab · 25 cm 台阶"><br>Isaac Lab · 25 cm 台阶</td>
  </tr>
  <tr>
    <td align="center"><strong>后双轮行走</strong><br><img src="https://raw.githubusercontent.com/HaoRan666666/Robocon_Wheeldog_2026/main/docs/media/biped_turns_mujoco.gif" width="360" alt="后双轮行走 · MuJoCo Sim2Sim · 后双轮平衡行走"><br>MuJoCo Sim2Sim · 后双轮平衡行走</td>
    <td align="center"><strong>翻倒自主起身</strong><br><img src="https://raw.githubusercontent.com/HaoRan666666/Robocon_Wheeldog_2026/main/docs/media/recovery_supine_mujoco.gif" width="360" alt="翻倒自主起身 · MuJoCo Sim2Sim · 从仰面翻倒姿态起身"><br>MuJoCo Sim2Sim · 从仰面翻倒姿态起身</td>
  </tr>
</table>

## 项目概览

Dog_train 基于 Isaac Sim 上的 Isaac Lab 和 RSL-RL PPO，并行训练 RP_wd 运动策略，涵盖无视觉地形通行、高台攀爬、后双轮行走、翻倒起身和深度感知运动控制。仓库提供 TorchScript 和 ONNX 策略导出，并支持在 MuJoCo 中回放策略。

## 技术亮点

### 地形自适应奖励

高台任务以局部射线命中高度的第 95 与第 5 百分位差估计平坦度。高度差小于 **5 cm** 时判为平坦，并据此切换部分姿态和关节惩罚的系数。平坦时惩罚机身倾斜和关节偏离默认姿态。攀爬时放宽俯仰约束并调整关节惩罚，同时单独惩罚侧倾。 [高台配置](source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_platform_cfg.py) · [奖励函数](source/Dog/Dog/tasks/manager_based/RP_wd/mdp/rewards.py)

### Foxglove 状态可视化

MuJoCo 回放时，Foxglove 桥接器实时发布机器人位姿、关节状态、IMU 信号和接触点。

1. 在 MuJoCo 的 Python 环境安装 `foxglove-sdk`，运行回放命令时去掉 `--no-foxglove`。
2. 在 Foxglove Desktop 中选择 **Open connection → Foxglove WebSocket**，连接 `ws://127.0.0.1:8765`。
3. 在 **3D** 面板选择 `/scene` 和 `/contacts`，在 **Plot** 面板添加 `/joints/LF_HIP_JOINT.position` 或 `/imu/angular_velocity.z` 等字段。

[启动命令与话题列表](sim2sim/README.md#foxglove)

## 支持的任务

| 任务 | 任务 ID | Actor 观测 | 状态 |
| --- | --- | --- | --- |
| 平地轮足运动 | `RP_wd_Walk_Flat` | 本体感知 | 支持训练和 MuJoCo 回放 |
| 无视觉台阶通行 | `RP_wd_Walk_Terrain` | 本体感知 | 已展示 25 cm 台阶仿真 |
| 高台攀爬与翻倒起身 | `RP_wd_Walk_Platform` | 本体感知 | 已展示 85 cm 攀爬与仰面起身仿真 |
| 后双轮行走 | `RP_wd_Walk_Biped` | 本体感知 | 已展示后双轮行走和转向仿真 |
| 深度感知台阶 | `RP_wd_Walk_Stair` | 本体感知 + 深度图 | 提供 MuJoCo 回放入口 |
| 深度感知平台 | `RP_wd_Walk_Platform_Depth` | 本体感知 + 深度图 | 实验阶段 |
| 深度感知跨沟 | `RP_wd_Walk_Gap_Depth` | 本体感知 + 深度图 | 实验阶段，收敛未确认 |

每个 RP_wd 训练 ID 均有对应的 `_Play` ID。本体感知 Actor 也接收速度指令和上一动作。 [完整任务注册和配置指南](docs/tasks.md)

## 安装

配置兼容的 Isaac Sim、Isaac Lab 和 PyTorch，使用 **Python ≥ 3.10** 和 **`rsl-rl-lib >= 3.0.1`**，然后在该环境中安装 `Dog`。 [Isaac Lab 安装文档](https://isaac-sim.github.io/IsaacLab/v2.3.2/source/setup/installation/index.html)

```bash
git clone https://github.com/HaoRan666666/Dog_train.git
cd Dog_train

python -m pip install -e source/Dog
```

日志和导出依赖见 [训练指南](docs/training.md)，MuJoCo 环境见 [Sim2Sim 指南](sim2sim/README.md)。

## 快速开始

先无界面检查资源加载，再运行两轮 PPO 测试训练链路。正式训练的任务、并行环境数和迭代次数参见 [训练指南](docs/training.md)。

```bash
python scripts/zero_agent.py --task RP_wd_Walk_Flat --num_envs 4 --headless

python scripts/rsl_rl/train.py --task RP_wd_Walk_Flat --num_envs 8 \
  --max_iterations 2 --logger tensorboard --headless
```

将 `/path/to/model.pt` 替换为本地训练 checkpoint。`play.py` 在回放时自动导出至 checkpoint 同级的 `exported/` 目录。MLP 导出 `policy.pt` 和 `policy.onnx`，深度策略将编码器与 Actor 分别导出为 ONNX。手柄控制可为 `keyboard_play.py` 添加 `--input gamepad`。

```bash
python scripts/rsl_rl/play.py --task RP_wd_Walk_Flat_Play --num_envs 1 \
  --checkpoint /path/to/model.pt --real-time

python scripts/keyboard_play.py --task RP_wd_Walk_Flat_Play \
  --checkpoint /path/to/model.pt

tensorboard --logdir logs/rsl_rl
```

[训练、恢复训练和命令参数](docs/training.md) · [已知问题](docs/troubleshooting.md)

## 跨仿真验证

```text
Isaac Lab Training → Policy Checkpoint → Policy Export → MuJoCo Sim2Sim
```

普通 MLP 运行器加载 **TorchScript `policy.pt`**。深度台阶运行器从**原始训练 `model_*.pt`** checkpoint 重建网络，并依赖 `raycaster_ext`。独立台阶 ONNX 工具可在仿真循环之外分模块导出并对比编码器和 Actor。MuJoCo 运行器的 `--input keyboard` 保持零速度指令，`--input gamepad` 可交互控制运动。

```bash
python sim2sim/lab2mujoco2.py --ckpt /path/to/exported/policy.pt \
  --input keyboard --no-foxglove

python sim2sim/lab2mujoco_stair.py --ckpt /path/to/stair/model.pt \
  --input keyboard --no-foxglove
```

[依赖、checkpoint 格式、模型切换和 Foxglove](sim2sim/README.md) · [深度策略导出接口](docs/perception.md)

## 仓库结构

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

## 关联仓库

- **Dog_train** 提供强化学习训练、策略导出和 MuJoCo 跨仿真验证。
- **Robocon_Wheeldog_2026** 包含完整四轮足机器人项目与运动演示。 [总项目仓库](https://github.com/HaoRan666666/Robocon_Wheeldog_2026)
- **Dog_deploy** 包含实机推理和部署代码。 [CM5 分支](https://github.com/HaoRan666666/Dog_deploy/tree/CM5)

## 致谢

[Isaac Lab](https://github.com/isaac-sim/IsaacLab) · [NVIDIA Isaac Sim](https://developer.nvidia.com/isaac/sim) · [RSL-RL](https://github.com/leggedrobotics/rsl_rl) · [MuJoCo](https://mujoco.org/)
