# 深度感知与策略导出

[English README](../README.md) · [中文 README](../README_CN.md) · [训练指南](training.md) · [Sim2Sim 指南](../sim2sim/README.md)

深度台阶、深度平台和深度跨沟使用仓库内的 `EncoderActorCritic`。跨沟继承深度平台观测，替换地形和任务相关逻辑。 [深度台阶](../source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_stair_cfg.py) · [深度平台](../source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_preceptive_platform_cfg.py) · [深度跨沟](../source/Dog/Dog/tasks/manager_based/RP_wd/walk_env_gap_depth_cfg.py)

## 传感器与时序

1. 分组射线投射相机以 50 Hz 生成 `64 × 48` 的图像平面深度，射线目标包括地形和机器人连杆，可模拟腿部自遮挡。
2. 米制深度进入随机退化流程，配置包括尺度扰动、双目融合空洞、随机卷积、Perlin 噪声和失效像素。固定预处理使用高斯模糊，将 `[0, 2] m` 的深度截断并映射到 `[0, 1]`。
3. 相机保存 37 帧噪声历史。观测每隔 5 个相机更新步取一帧，共取 8 帧，按从旧到新堆叠。观测项在复位时随机采样 0–1 帧延迟。

射线深度观测可在无界面下使用。渲染录像使用 `--video`，入口会自动启用渲染相机。 [传感器实现](../source/Dog/Dog/sensor/noisy_camera) · [延迟观测实现](../source/Dog/Dog/tasks/manager_based/RP_wd/mdp/observations/exteroception.py)

## CNN 与本体观测融合

| 分支 | 数据流 |
| --- | --- |
| Actor | `(N, 8, 48, 64)` 深度输入 → Conv2d、ReLU、池化和全连接层 → 128 维特征 → 与三帧标量观测拼接、归一化 → Actor MLP → 16 维动作 |
| Critic | 独立深度编码器 → 与 Critic 标量观测拼接、归一化 → Critic MLP → 价值估计。标量侧包含特权机身线速度和高度扫描 |

当前台阶 Actor 的标量历史为 159 维，包括关节状态、机身角速度、投影重力、速度指令和上一动作。CNN 特征拼接在标量历史之后，形成 287 维输入。深度观测通过嵌套 TensorDict 传入 Runner，训练和回放入口调用 `patch_rollout_storage()`。 [网络实现](../source/Dog/Dog/policies/encoder_actor_critic.py) · [PPO 配置](../source/Dog/Dog/tasks/manager_based/RP_wd/agents/rsl_rl_ppo_cfg.py) · [兼容处理](troubleshooting.md#深度-rollout-storage-兼容)

## 导出接口

| 入口 | 输入 | 产物 | 使用方式 |
| --- | --- | --- | --- |
| `scripts/rsl_rl/play.py`，MLP | 原始 `model_*.pt` | `exported/policy.pt`、`exported/policy.onnx` | 独立推理，MuJoCo MLP 入口接收 TorchScript 文件 |
| `scripts/rsl_rl/play.py`，深度任务 | 原始 `model_*.pt` | `exported/0-depth_image.onnx`、`exported/actor.onnx` | 两个模型的节点均命名为 `input` / `output`，模型按回放观测导出，单样本推理使用 `--num_envs 1` |
| `sim2sim/export_stair_onnx.py` | 匹配固定结构的深度台阶训练 checkpoint | `depth_encoder.onnx`、`actor.onnx` | 编码器 `depth_image → depth_feature`，Actor `obs → action`，配套 `run_stair_onnx.py` |

深度导出均将经验归一化打包在 Actor 内。先对预处理后的深度历史编码，再按训练顺序拼接标量历史和 CNN 特征，随后调用 Actor。原始 checkpoint 用于训练恢复或重建网络，TorchScript 和 ONNX 用于推理。

## 无需启动 Isaac Sim 的台阶导出与数值比较

在装有 PyTorch、NumPy、ONNX 和 ONNX Runtime 的环境中，从仓库根目录运行。

```bash
python sim2sim/export_stair_onnx.py --ckpt /path/to/stair/model.pt \
  --out /path/to/exported_onnx

python sim2sim/run_stair_onnx.py --ckpt /path/to/stair/model.pt \
  --onnx_dir /path/to/exported_onnx
```

对比脚本用同一组合成输入执行 PyTorch 和 ONNX 前向，对输出应用 `max_abs_diff < 1e-4` 检查。网络结构、观测顺序或维度改变时，需要同步调整固定模型重建工具。 [固定台阶网络](../sim2sim/encoder_policy.py) · [导出入口](../sim2sim/export_stair_onnx.py) · [对比入口](../sim2sim/run_stair_onnx.py)
