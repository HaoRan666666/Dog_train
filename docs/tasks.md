# 任务注册与环境配置

[English README](../README.md) · [中文 README](../README_CN.md) · [训练指南](training.md)

任务 ID 区分大小写。训练任务和回放任务取自各机器人目录的 `gym.register` 定义。

## RP_wd 四轮足

| 训练任务 ID | 回放任务 ID | 实验目录 `logs/rsl_rl/…` | 环境与策略 |
| --- | --- | --- | --- |
| `RP_wd_Walk_Flat` | `RP_wd_Walk_Flat_Play` | `RP_wd_walk_flat` | 平地，三帧本体 Actor。[环境配置](../source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_cfg.py) |
| `RP_wd_Walk_Terrain` | `RP_wd_Walk_Terrain_Play` | `RP_wd_walk_terrain` | 无视觉台阶，Critic 额外使用高度扫描和机身线速度，按位移调整地形等级。[环境配置](../source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_terrain_cfg.py) |
| `RP_wd_Walk_Platform` | `RP_wd_Walk_Platform_Play` | `RP_wd_walk_platform` | 双层坑攀爬与平地混合训练，本体 Actor、地形自适应奖励和平地翻倒恢复。[环境配置](../source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_platform_cfg.py) |
| `RP_wd_Walk_Biped` | `RP_wd_Walk_Biped_Play` | `RP_wd_walk_biped` | 后双轮平衡行走，限制横向指令，使用沿朝向的前进跟踪和世界系偏航跟踪。[环境配置](../source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_biped_cfg.py) |
| `RP_wd_Walk_Stair` | `RP_wd_Walk_Stair_Play` | `RP_wd_walk_stair` | 深度台阶，CNN + MLP，提供深度 MuJoCo 回放入口。[环境配置](../source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_stair_cfg.py) |
| `RP_wd_Walk_Platform_Depth` | `RP_wd_Walk_Platform_Depth_Play` | `RP_wd_walk_platform_depth` | 深度平台，CNN + MLP，实验阶段。[环境配置](../source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_preceptive_platform_cfg.py) |
| `RP_wd_Walk_Gap_Depth` | `RP_wd_Walk_Gap_Depth_Play` | `RP_wd_walk_gap_depth` | 深度跨沟，独立场景和 Runner，尚未确认收敛。[环境配置](../source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_gap_depth_cfg.py) · [实验说明](../source/Dog/Dog/tasks/manager_based/RP_wd/README_gap_depth.md) |

上表的日志目录为训练绑定值。Terrain 和 Platform 的 `_Play` 绑定平地 Runner，回放时显式指定 checkpoint。 [RP_wd 注册](../source/Dog/Dog/tasks/manager_based/RP_wd/__init__.py) · [排查说明](troubleshooting.md)

无视觉地形任务默认 2048 个并行环境，物理步长为 `0.0025 s`，`decimation=8`，名义控制频率为 **50 Hz**。Actor 输出 16 维动作。12 个腿部关节使用相对默认姿态的目标位置，ABAD 缩放为 `0.125`，HIP 和 KENN 缩放为 `0.25`。4 个轮关节使用目标速度，缩放为 `5.0`。 [场景与动作配置](../source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_cfg.py) · [执行器与延迟配置](../source/Dog/Dog/robots/RP_wd.py)

无视觉台阶地形生成器配置 `0.02–0.25 m` 台阶。平台生成器混合双层坑和平地，`pit_depth_range=(0.1, 0.8)` 为生成器参数。演示中的高度及验证状态见首页。 [台阶生成器](../source/Dog/Dog/assets/terrain/step_terrain.py) · [平台生成器](../source/Dog/Dog/assets/terrain/platform_terrain.py)

范例评估时明确记录地形类型、等级、动作指令、终止条件和 checkpoint。Terrain Play 仅保留倒金字塔地形，并关闭课程和机身接触终止。Platform Play 保留双层坑和平地，并关闭课程和 `base_fallen` 终止。 [训练与回放差异](troubleshooting.md#训练与回放地形分布不同)

## 其他机器人

| 机器人 | 训练任务 ID | 平地回放任务 ID | 地形回放任务 ID | 配置 |
| --- | --- | --- | --- | --- |
| RPMini | `RPMini_Walk_Flat` | `RPMini_Walk_Flat_Play` | — | [环境](../source/Dog/Dog/tasks/manager_based/RPMini/walk_env_cfg.py) · [注册](../source/Dog/Dog/tasks/manager_based/RPMini/__init__.py) |
| L1 | `L1_Walk_Flat-v0` | `L1_Walk_Flat-v0_Play` | `L1_Terrain_Play-v0` | [环境](../source/Dog/Dog/tasks/manager_based/L1/walk_env_cfg.py) · [注册](../source/Dog/Dog/tasks/manager_based/L1/__init__.py) |
| BPX | `BPX_Walk_Flat-v0` | `BPX_Walk_Flat-v0_Play` | `BPX_Terrain_Play-v0` | [环境](../source/Dog/Dog/tasks/manager_based/bpx/walk_env_cfg.py) · [注册](../source/Dog/Dog/tasks/manager_based/bpx/__init__.py) |
| RCdog | `RCdog_Walk_Flat-v0` | `RCdog_Walk_Flat-v0_Play` | `RCdog_Terrain_Play-v0` | [环境](../source/Dog/Dog/tasks/manager_based/rcdog/walk_env_cfg.py) · [注册](../source/Dog/Dog/tasks/manager_based/rcdog/__init__.py) |

## 常用配置入口

| 修改目标 | 入口 |
| --- | --- |
| 机器人模型、初始姿态、执行器 | [robots/](../source/Dog/Dog/robots) |
| 台阶、平台和跨沟地形生成 | [assets/terrain/](../source/Dog/Dog/assets/terrain) |
| 奖励、终止、随机化、复位和课程 | 各任务目录的 `mdp/` 和环境配置，例如 [RP_wd MDP](../source/Dog/Dog/tasks/manager_based/RP_wd/mdp) |
| PPO 超参数和实验目录 | 各任务目录的 `agents/rsl_rl_ppo_cfg.py`，例如 [RP_wd PPO](../source/Dog/Dog/tasks/manager_based/RP_wd/agents/rsl_rl_ppo_cfg.py) |
| 新任务注册 | 各机器人任务目录的 `__init__.py` |
