> Generated from `docs/zh-CN/getting-started-hardware.md` at 8674326; edit the file in the repository, not this page.

<!-- English source: docs/getting-started-hardware.md -->

<a id="getting-started-on-hardware"></a>

# 真机入门

[中文入口](zh-docs) · [English](getting-started-hardware)

先读[总览与安全](zh-tutorial-00-overview)。默认 NUC 用 `real_robot.robot` 配置通过 franky 直接运行 recorder 或 HIL actor；独立 GPU learner 不需要机器人守护进程。目标操作路线为 50 Hz 笛卡尔 GELLO，待实现和后续页面迁移限制见总览。

```mermaid
flowchart TD
    A{Has this cell been commissioned?}
    A -->|No| B[Power on control box; release emergency stop; unlock joints]
    B --> C[Control-port cable or switch; persistent NUC IP; ping and route]
    C --> D[Desk: verify six conditions; record system and robot server versions]
    D --> E[Install project venv]
    E --> F[Wizard: station.yaml; per-arm hardware and GELLO calibration]
    A -->|Yes| G[Reuse station.yaml; request Desk control; confirm active FCI]
    F --> H[Run real doctor; resolve failed layers]
    G --> H
    H --> I[Review home, workspace and joint limits; prepare hil.yaml]
    I --> J{Where will the actor run?}
    J -->|NUC| K[Direct robot mapping; one hardware process]
    J -->|Another machine| L[NUC daemon; actor uses remote address]
    K --> M[Record demos; BC or ACT; HIL training; deployment]
    L --> M
```

| 阶段 | 指引 |
|---|---|
| 新工位：上电、网络、Desk | [01 步骤 1–3](zh-tutorial-01-install#1-power-on-the-cell) |
| 安装与真实握手 | [01 步骤 4–5](zh-tutorial-01-install#4-install-in-a-clean-venv) |
| 串口、键盘、USB 修复 | [01 步骤 6](zh-tutorial-01-install#6-fix-serial-and-keyboard-checks) |
| 已配置工位三项检查 | [别人已配置过的机器人](zh-tutorial-01-install#a-robot-someone-else-has-already-commissioned) |
| station、标定与限位 | [02 工作站](zh-tutorial-02-station) |
| 双臂独立 Desk / FCI | [02 多臂](zh-tutorial-02-station#multiple-arms) |
| 本地与远程 actor | [03 进程布局](zh-tutorial-03-daemon) |
| 目标操作按键与迁移状态 | [00 按键](zh-tutorial-00-overview#operator-keys) |
| 录制与学习 | [04 示范](zh-tutorial-04-record-demos)、[05 BC/ACT](zh-tutorial-05-base-policy)、[06 介入](zh-tutorial-06-intervening)、[07 HIL](zh-tutorial-07-hil-training) |
| 运行已训练策略 | [08 部署](zh-tutorial-08-deploy) |

配置页每个命令块注明机器、仓库工作目录和 venv。mock doctor 只查软件/配置，真实握手才确认 FCI。使用目标安装器和按键路线前，先看总览的交付依赖。
