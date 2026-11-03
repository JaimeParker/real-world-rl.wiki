<a id="documentation-index"></a>

# 文档索引

[中文入口](https://github.com/JaimeParker/real-world-rl/wiki/Home) · [English](https://github.com/JaimeParker/real-world-rl/blob/main/docs/README.md)

[中文文档入口](https://github.com/JaimeParker/real-world-rl/wiki/Home) — 全部文档的完整中文译文、阅读顺序与操作速查。

<a id="tutorial"></a>

## 教程

使用一台带夹爪的 Franka 机械臂、一套由机器人守护进程读取的 GELLO 主臂和键盘，从尚未配置的机器人 PC 开始，最终部署抓取放置策略。请按顺序阅读。

- [0. 总览与安全](https://github.com/JaimeParker/real-world-rl/wiki/zh-tutorial-00-overview)
- [1. 安装](https://github.com/JaimeParker/real-world-rl/wiki/zh-tutorial-01-install)
- [2. 配置工作站](https://github.com/JaimeParker/real-world-rl/wiki/zh-tutorial-02-station)
- [3. 启动守护进程并检查](https://github.com/JaimeParker/real-world-rl/wiki/zh-tutorial-03-daemon)
- [4. 录制示范](https://github.com/JaimeParker/real-world-rl/wiki/zh-tutorial-04-record-demos)
- [5. 基础策略 BC 或 ACT](https://github.com/JaimeParker/real-world-rl/wiki/zh-tutorial-05-base-policy)
- [6. 人工介入操作员指南](https://github.com/JaimeParker/real-world-rl/wiki/zh-tutorial-06-intervening)
- [7. HIL 训练](https://github.com/JaimeParker/real-world-rl/wiki/zh-tutorial-07-hil-training)
- [8. 部署](https://github.com/JaimeParker/real-world-rl/wiki/zh-tutorial-08-deploy)

<a id="concepts"></a>

## 概念

各方法与人工介入路径的工作原理。

- [带人工介入的残差 RL（`residual_hil_serl`）](https://github.com/JaimeParker/real-world-rl/wiki/zh-residual)
- [HIL-RL（SiLRI）](https://github.com/JaimeParker/real-world-rl/wiki/zh-silri)
- [遥操作：输入源、介入包装器与新增设备](https://github.com/JaimeParker/real-world-rl/wiki/zh-teleop)
- [将两条机械臂组合成一个环境（`real_robot_bimanual`）](https://github.com/JaimeParker/real-world-rl/wiki/zh-bimanual)
- [HIL-SERL 路线图：已移植的能力与差异](https://github.com/JaimeParker/real-world-rl/wiki/zh-hil-serl-roadmap)

<a id="reference"></a>

## 参考

参数、文件格式和硬件细节。

- [仓库 README](https://github.com/JaimeParker/real-world-rl/wiki/zh-project-readme#running-on-hardware)：动作约定、设备限制、部署、示范约定 sidecar，以及 fake 机器人端到端演练。
- [GELLO 主臂：硬件、标定与机器人 YAML](https://github.com/JaimeParker/real-world-rl/wiki/zh-gello)。
- [示范录制：recorder 参数与 pkl 格式](https://github.com/JaimeParker/real-world-rl/wiki/zh-recording-demos)。
- [`examples/presets/hil_single_arm.yaml`](https://github.com/JaimeParker/real-world-rl/blob/main/examples/presets/hil_single_arm.yaml)：单臂环境预设。
- [robot_infra：设备层、配置向导、doctor 与守护进程](https://github.com/JaimeParker/real-world-rl/wiki/zh-robot-infra)。
- [真机实验](https://github.com/JaimeParker/real-world-rl/wiki/zh-real-world-experiments)：持久上传、恢复、结果、局部接管、轨迹归档、任务与观测。
- [机械臂控制配置](https://github.com/JaimeParker/real-world-rl/wiki/zh-control-profiles)：工作站增益、后端能力与生效设置。
- [已知问题与延期工作](https://github.com/JaimeParker/real-world-rl/wiki/zh-known-issues)：首次真机运行可能遇到的问题、临时处理方式和计划修复。
- [硬件入门](https://github.com/JaimeParker/real-world-rl/wiki/zh-getting-started-hardware)（已迁入教程，保留旧链接）。

<a id="hardware-test-cases"></a>

## 真机测试案例

- [双臂 Franka 与 GELLO 单机接管测试](https://github.com/JaimeParker/real-world-rl/wiki/zh-testing-bimanual-franka-gello-smoke)：设备侧独立按键、单次尝试录制、操作指南及 CSV 记录表。真机结果在现场填写。
