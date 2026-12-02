# 兼容性与故障排查

[English README](../README.md) · [中文 README](../README_CN.md) · [训练指南](training.md) · [Sim2Sim 指南](../sim2sim/README.md)

## 找不到 Isaac Lab 或 Dog

确认当前 Python 来自 Isaac Lab 环境，并已在其中执行 `python -m pip install -e source/Dog`。训练入口会检查 `rsl-rl-lib >= 3.0.1`。基础版本检查通过后，仍需用实际任务核对 Isaac Sim、Isaac Lab、PyTorch 和 RSL-RL 的接口兼容性。若初始化时报 `No CUDA GPUs are available`，检查 NVIDIA 驱动和 PyTorch CUDA 设备可见性。

## 任务列表缺失

`scripts/list_envs.py` 仍按 ID 是否包含 `Template-` 筛选。Dog 自定义任务以注册文件及任务表为准。 [筛选脚本](../scripts/list_envs.py) · [完整任务列表](tasks.md)

## 部分 Play 任务绑定平地 Runner

`RP_wd_Walk_Terrain_Play` 和 `RP_wd_Walk_Platform_Play` 当前使用平地 Runner 配置，自动搜索 checkpoint 时会进入 `logs/rsl_rl/RP_wd_walk_flat`。`keyboard_play.py` 的默认搜索目录也固定在该目录。用 `--checkpoint /path/to/model.pt` 指定与任务匹配的本地原始训练 checkpoint，并检查观测维度和网络结构。 [任务注册](../source/Dog/Dog/tasks/manager_based/RP_wd/__init__.py) · [遥控入口](../scripts/keyboard_play.py)

## experiment_name 参数未生效

`--experiment_name` 已声明，配置更新函数当前未应用。可调整 Runner 的 `experiment_name`，或在训练命令末尾追加 Hydra 覆盖 `agent.experiment_name=my_experiment`。 [CLI 参数实现](../scripts/rsl_rl/cli_args.py)

## 深度 Rollout Storage 兼容

深度环境以嵌套 TensorDict 输出分项观测。`patch_rollout_storage()` 会按张量叶节点分配含时间维的缓冲，并保留嵌套层级。训练、回放和遥控入口已在 Runner 初始化前调用补丁。复用 Runner 编写本地入口时应保留这一步。深度 Actor 与平地 MLP 的完整 checkpoint 结构不同，恢复时需匹配策略与观测配置。 [兼容补丁](../source/Dog/Dog/policies/rsl_rl_compat.py)

深度任务显存不足时，先减少 `--num_envs`，再检查录像和相机调试可视化开销。

## MuJoCo 默认模型绝对路径

MuJoCo 运行器默认 checkpoint 指向作者机器。MLP 用 `--ckpt` 传入本地 TorchScript 文件，可选模式使用各自的 `--biped-ckpt`、`--platform-ckpt` 和 `--step-ckpt`。默认平地策略必须加载成功。深度台阶入口的 `--ckpt` 需传入原始训练 checkpoint，且需要可导入的 `raycaster_ext`。 [MuJoCo 运行与依赖](../sim2sim/README.md)

## 不同 ONNX 工具的接口差异

`play.py` 的深度导出默认命名为 `0-depth_image.onnx` 和 `actor.onnx`，节点为 `input/output`。独立的台阶导出工具使用 `depth_encoder.onnx` 和 `actor.onnx`，节点名称也不同。使用与导出入口配套的消费代码，核对文件名、输入维度、观测拼接顺序和归一化。 [导出接口对照](perception.md#导出接口)

## 训练与回放地形分布不同

`RP_wd_Walk_Terrain_Play` 当前只保留 `inv` 倒金字塔地形，初始地形等级上限为 15，并关闭课程和机身接触终止。`RP_wd_Walk_Platform_Play` 保留双层坑和平地，初始地形等级上限为 0，并关闭课程和 `base_fallen` 终止。上述 Play 配置也关闭 Actor 观测扰动。复现实验时，记录并核对训练和评估所用的地形分布、初始等级、终止条件与观测噪声。 [Terrain Play 配置](../source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_terrain_cfg.py) · [Platform Play 配置](../source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_platform_cfg.py)
