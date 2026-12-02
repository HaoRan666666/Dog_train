# RP_wd Sim2Sim 与 Foxglove

[English README](../README.md) · [中文 README](../README_CN.md) · [深度与导出接口](../docs/perception.md)

用 MuJoCo 回放 Isaac Lab 训练的 RP_wd 策略。两个运行器都使用仓库内的 [RP_wd MJCF](../source/Dog/Dog/assets/RP_wd/mjcf/RP_wd.xml)，物理步长为 `0.0025 s`，每 8 个仿真步推理一次，名义控制频率为 50 Hz。

## 依赖与策略格式

在能打开 MuJoCo viewer 的 Python 环境中准备 PyTorch、NumPy 和 MuJoCo。可选的 Foxglove 状态发布需要 `foxglove-sdk`。如需在深度台阶模式使用 `--debug-vis`，还需提供支持图形窗口的 OpenCV。

| 入口 | 接收的文件 | 用途 |
| --- | --- | --- |
| [lab2mujoco2.py](lab2mujoco2.py) | `play.py` 导出的 TorchScript `policy.pt` | 普通 MLP 策略闭环回放 |
| [lab2mujoco_stair.py](lab2mujoco_stair.py) | 原始深度台阶训练 `model_*.pt` | 重建固定台阶网络，使用 MuJoCo 射线深度闭环回放 |
| [export_stair_onnx.py](export_stair_onnx.py) | 同一结构的台阶训练 `model_*.pt` | 独立导出 `depth_encoder.onnx` 和 `actor.onnx` |
| [run_stair_onnx.py](run_stair_onnx.py) | 原始台阶训练 checkpoint 和上述两份 ONNX | 使用 ONNX Runtime 与 PyTorch 做数值对比 |

### 深度相机原生扩展

`lab2mujoco_stair.py` 需要 `raycaster_ext.RayCasterCamera`。本仓库包含 [Python 包装器](raycaster.py) 和 [pybind11 绑定](raycaster_ext/binding.cpp)，编译所需的 C++ 源码位于 [mujoco_ray_caster 的 raycaster_src](https://github.com/Albusgive/mujoco_ray_caster/tree/main/raycaster_src)。当前 [CMake 配置](raycaster_ext/CMakeLists.txt) 指定 **Python 3.12、pybind11 和 MuJoCo 3.5.0**，并硬编码作者机器上的 `RAYCASTER_SRC_DIR`。仓库未锁定上游射线投射源码的版本。普通 MLP 入口可使用独立的 MuJoCo 环境。

在本机配置 `RAYCASTER_SRC_DIR` 指向包含 `RayCaster.cpp` 和 `RayCasterCamera.cpp` 的源码目录，然后在对应 Python 3.12 环境中执行以下命令。`MJ_PY_PKG_DIR` 应使用该解释器导入的 MuJoCo 包路径，令扩展与 Python 使用同一份 MuJoCo 动态库。

```bash
cmake -S sim2sim/raycaster_ext -B /tmp/dogtrain-raycaster-build \
  -DPython3_EXECUTABLE="$(command -v python)" \
  -Dpybind11_DIR="$(python -m pybind11 --cmakedir)" \
  -DMJ_PY_PKG_DIR="$(python -c 'import mujoco; from pathlib import Path; print(Path(mujoco.__file__).parent)')"
cmake --build /tmp/dogtrain-raycaster-build
PYTHONPATH=sim2sim python -c 'from raycaster_ext import RayCasterCamera'
```

构建产物由 CMake 放在 `sim2sim/`。可单独使用 [台阶 ONNX 导出和对比工具](../docs/perception.md#无需启动-isaac-sim-的台阶导出与数值比较)，这两个工具只需要网络 checkpoint 和 Python 推理依赖。

## 运行策略

以下命令从仓库根目录执行。将示例路径替换为本机文件。默认 checkpoint 路径指向作者机器，MLP 入口始终要求平地策略加载成功。

```bash
python sim2sim/lab2mujoco2.py --ckpt /path/to/flat/exported/policy.pt \
  --input keyboard --no-foxglove

python sim2sim/lab2mujoco_stair.py --ckpt /path/to/stair/model.pt \
  --input keyboard --no-foxglove
```

MLP 入口可选加载另外三份独立训练的策略，使用手柄 Y 键在已成功加载的策略之间循环切换。加载顺序为 flat → biped → platform → step，切换时清除历史观测和上一动作。

```bash
python sim2sim/lab2mujoco2.py --ckpt /path/to/flat/exported/policy.pt \
  --biped-ckpt /path/to/biped/exported/policy.pt \
  --platform-ckpt /path/to/platform/exported/policy.pt \
  --step-ckpt /path/to/blind-stair/exported/policy.pt \
  --input gamepad --device /dev/input/js0
```

| 参数 | 默认值或用途 |
| --- | --- |
| `--input keyboard` | 默认模式，保持零速度指令 |
| `--input gamepad` / `--device` | 交互控制，Linux 手柄设备默认 `/dev/input/js0` |
| `--vx` / `--vy` / `--wz` | 前进、横移、转向灵敏度，当前两个入口均默认为 `2.0` |
| `--y-button` | 仅 MLP 入口，策略切换键的 Linux 按键索引，默认 `3` |
| `--debug-vis` / `--ray-vis` / `--ray-vis-stride` | 仅深度入口，分别打开深度图窗口、绘制射线和设置射线绘制的采样步长，步长默认 `2` |
| `--foxglove-host` / `--foxglove-port` | WebSocket 监听地址和端口，默认 `0.0.0.0` 和 `8765` |
| `--no-foxglove` | 关闭状态发布 |

手柄左摇杆前后控制前进和后退，左右控制横移，右摇杆左右控制偏航。当前映射按 8BitDo Ultimate 2C 校准，右摇杆横轴为 `ABS_Z`（js 轴 2）。如其他手柄出现轴不匹配，检查 `--device` 及 [手柄映射](gamepad_simple.py) 中的 `advance()`。

### 观测与动作对齐

两个运行器将 MuJoCo 的按腿排列关节顺序映射至训练侧按关节类型排列的顺序。IMU 陀螺仪提供局部角速度，世界系单位重力经四元数旋转至机体系。腿部位置减去默认姿态，并与投影重力、速度指令、关节速度及上一动作一起按观测项拼接 3 帧历史，得到 159 维输入。动作按训练缩放还原为 12 个腿关节位置目标和 4 个轮关节速度目标。

深度台阶入口以固定偏移从 37 帧缓存中采样 8 帧，并将深度截断和归一化，与 159 维标量历史一起送入策略。Isaac Lab 训练侧另有随机噪声和随机延迟。 [深度时序](../docs/perception.md) · [MuJoCo 深度包装器](raycaster.py)

## Foxglove

从仓库根目录启动本机回放，将 checkpoint 路径替换为已导出的 TorchScript 策略路径。桥接器会在每个控制步发布状态。

```bash
python -m pip install foxglove-sdk
python sim2sim/lab2mujoco2.py --ckpt /path/to/flat/exported/policy.pt \
  --input keyboard --foxglove-host 127.0.0.1 --foxglove-port 8765
```

在 Foxglove Desktop 中选择 **Open connection → Foxglove WebSocket**，连接 `ws://127.0.0.1:8765`。局域网访问时用 `--foxglove-host 0.0.0.0` 启动，并在客户端将连接地址换成运行 MuJoCo 的机器 IP。浏览器中的 HTTPS 页面可能拦截明文 `ws://`，局域网明文连接可使用桌面版。 [Foxglove 下载](https://foxglove.dev/download) · [桥接器实现](foxglove_bridge.py)

| Topic | Schema | 查看内容 |
| --- | --- | --- |
| `/tf` | `foxglove.FrameTransform` | 机身和 4 个轮足端位姿 |
| `/joint_states` | `foxglove.JointStates` | 16 关节状态数组 |
| `/joints/<NAME>` | `foxglove.JointState` | 单关节状态，例如 `/joints/LF_HIP_JOINT` 的 `position` |
| `/imu/orientation` | `foxglove.Quaternion` | 姿态四元数，顺序为 xyzw |
| `/imu/angular_velocity`、`/imu/linear_acceleration`、`/imu/projected_gravity` | `foxglove.Vector3` | 角速度、线加速度和机体系投影重力 |
| `/scene`、`/contacts` | `foxglove.SceneUpdate` | 简化机器人骨架及接触点 |

在 3D 面板选用 `/scene`、`/tf` 或 `/contacts`，在 Plot 面板绘制关节与 IMU 字段。Raw Messages 可检查具体报文。连接后没有数据时，确认 MuJoCo 主循环仍在运行。端口被占用时用 `--foxglove-port` 切换并更新客户端地址。 [其他已知问题](../docs/troubleshooting.md)
