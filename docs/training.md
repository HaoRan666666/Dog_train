# 训练与回放

[English README](../README.md) · [中文 README](../README_CN.md) · [任务配置](tasks.md)

## 环境与前置检查

先在同一个 Python 环境中准备 Isaac Sim、Isaac Lab、`isaaclab_rl`、`isaaclab_tasks`、PyTorch 和 RSL-RL。项目包元数据要求 Python ≥ 3.10，训练入口要求 `rsl-rl-lib >= 3.0.1`。`setup.py` 的运行依赖仅声明 `psutil`，构建依赖见 `pyproject.toml`。 [Isaac Lab 2.3.2 安装指引](https://isaac-sim.github.io/IsaacLab/v2.3.2/source/setup/installation/index.html) · [包元数据](../source/Dog/setup.py) · [构建配置](../source/Dog/pyproject.toml)

本次核对使用 Python 3.11、Isaac Sim 5.1.0、Isaac Lab v2.3.2、PyTorch 2.7.0 和 RSL-RL 3.1.2。零动作检查与 PPO 测试均进入环境初始化，随后因当前执行环境没有可用的 CUDA GPU 而中止。这组版本的任务级兼容性仍待完整验证。

在仓库根目录中安装和运行。若使用 Isaac Lab 自带解释器入口，可将命令中的 `python` 换成 `/path/to/IsaacLab/isaaclab.sh -p`。

```bash
python -m pip install -e source/Dog
python scripts/zero_agent.py --task RP_wd_Walk_Flat --num_envs 4 --headless
python scripts/random_agent.py --task RP_wd_Walk_Flat --num_envs 4 --headless
```

两个检查入口分别施加零动作和随机动作，适合排查资源加载、环境启动与动作接口。可用 `Ctrl+C` 结束检查。

按需在同一环境中安装日志查看与导出依赖。

```bash
python -m pip install tensorboard onnx
```

## 训练与配置

先以少量环境和迭代检查训练链路，再按 GPU 显存、期望采样量和实验预算扩大规模。以下为无视觉台阶实验示例。

```bash
python scripts/rsl_rl/train.py --task RP_wd_Walk_Terrain --num_envs 8 \
  --max_iterations 2 --headless

python scripts/rsl_rl/train.py --task RP_wd_Walk_Terrain --num_envs 1024 \
  --max_iterations 10000 --seed 42 --run_name terrain --logger tensorboard --headless
```

RP_wd 基础 Runner 每轮每环境采样 16 步，默认 `max_iterations=150`、`save_interval=500`。跨沟 Runner 改为 24 步、5000 轮、保存间隔 100 轮。基础 Actor 与 Critic 均使用 `[512, 256, 128]` 隐藏层和 ELU。PPO 的裁剪系数为 0.2、GAE λ 为 0.95、折扣因子为 0.99，学习率从 `1e-3` 起按目标 KL 自适应调整。命令中的迭代次数是运行预算，策略收敛需独立评估。 [RP_wd PPO 配置](../source/Dog/Dog/tasks/manager_based/RP_wd/agents/rsl_rl_ppo_cfg.py)

| 参数 | 作用 |
| --- | --- |
| `--task` / `--agent` | 任务 ID / Runner 注册键，默认 `rsl_rl_cfg_entry_point` |
| `--num_envs` / `--max_iterations` | 覆盖并行环境数 / 本次运行迭代数 |
| `--seed` | 指定随机种子，`-1` 随机选取种子 |
| `--headless` / `--device` | 关闭 GUI / 选择仿真设备，来自 Isaac Lab AppLauncher |
| `--distributed` | 启用多 GPU 分布式配置，按本地 rank 设置设备和种子 |
| `--run_name` | 为运行目录添加后缀 |
| `--logger` / `--log_project_name` | `tensorboard`、`wandb` 或 `neptune` / W&B 或 Neptune 项目名 |
| `--resume` / `--load_run` / `--checkpoint` | 恢复训练 / 匹配运行目录 / 匹配 checkpoint 文件 |
| `--video` / `--video_length` / `--video_interval` | 录制视频 / 每段步数 / 训练录像间隔，录像会自动启用渲染相机 |
| `--export_io_descriptors` | 导出 Manager-Based 环境的 I/O 描述 |
| `--experiment_name` | 已声明但当前未应用，使用下文的 Hydra 覆盖 |

完整参数见 `python scripts/rsl_rl/train.py --help` 和 `python scripts/rsl_rl/play.py --help`。可在命令末尾追加 Hydra 覆盖，例如 `agent.experiment_name=my_experiment`。显式 CLI 覆盖项以脚本更新逻辑为准。 [训练入口](../scripts/rsl_rl/train.py) · [共享参数](../scripts/rsl_rl/cli_args.py)

## 日志与恢复训练

```text
logs/rsl_rl/<experiment_name>/<timestamp>[_<run_name>]/
├── model_*.pt
├── params/
│   ├── env.yaml
│   └── agent.yaml
└── videos/
    ├── train/   # 训练启用 --video 时生成
    └── play/    # 回放启用 --video 时生成
```

```bash
tensorboard --logdir logs/rsl_rl
python scripts/tools/export_tb.py logs/rsl_rl/RP_wd_walk_terrain/ --list
python scripts/tools/export_tb.py logs/rsl_rl/RP_wd_walk_terrain/ -t track_lin_vel
```

标量导出脚本还支持 `--output` 指定 CSV 目录和 `--downsample` 控制抽样因子。运行复现时保留 `env.yaml`、`agent.yaml`、提交号、种子和对应 checkpoint。

恢复训练时，`--load_run` 和 `--checkpoint` 都在当前实验目录下匹配。替换示例中的运行目录和模型名，并保持模型结构、观测和动作空间兼容。

```bash
python scripts/rsl_rl/train.py --task RP_wd_Walk_Terrain --resume \
  --load_run '<run_directory>' --checkpoint 'model_1000.pt' \
  --num_envs 1024 --max_iterations 10000 --headless
```

## 回放、遥控与导出

回放时将 `--checkpoint` 指向本地原始训练 checkpoint。`play.py` 使用任务生成的指令，加载后会将推理文件导出到 checkpoint 同级的 `exported/`。可添加 `--video --video_length 400` 录制指定步数的回放。 [回放入口](../scripts/rsl_rl/play.py) · [各类导出格式](perception.md#导出接口)

```bash
python scripts/rsl_rl/play.py --task RP_wd_Walk_Terrain_Play --num_envs 1 \
  --checkpoint /path/to/model.pt --real-time

python scripts/keyboard_play.py --task RP_wd_Walk_Terrain_Play \
  --checkpoint /path/to/model.pt
```

| 键位 | 指令 |
| --- | --- |
| ↑ / ↓ | 前进 / 后退 |
| ← / → | 左移 / 右移 |
| Q / E | 左转 / 右转 |
| Space | 清零速度指令 |

键盘使用 Isaac Sim 图形窗口。Enter 会设置复位请求标志，当前主循环尚未处理该标志。添加 `--input gamepad` 可使用 Linux 手柄。遥控脚本支持 `--vx`、`--vy` 和 `--wz` 调整灵敏度，`--terrain-level` 可在生成地形中覆盖地形等级，`--record-torque <suffix>` 会将记录和图像写入 `scripts/torque_<suffix>/`。脚本会在检测到机身翻倒时自动复位，观察自主起身应采用符合跌倒初始姿态的环境回放。 [遥控入口](../scripts/keyboard_play.py)

## 深度跨沟实验

先检查地形、观测及仿真步进，再启动实验训练。较小的并行数可降低深度历史帧的显存开销。

```bash
python scripts/tools/check_gap_depth.py --headless --num_envs 2 --steps 50
python scripts/rsl_rl/train.py --task RP_wd_Walk_Gap_Depth --num_envs 256 \
  --max_iterations 5000 --headless
```

跨沟策略收敛尚未确认。 [实验配置与检查项](../source/Dog/Dog/tasks/manager_based/RP_wd/README_gap_depth.md) · [故障排查](troubleshooting.md)
