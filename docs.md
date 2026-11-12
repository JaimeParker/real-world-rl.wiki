> Generated from `docs/README.md` at a8d48be; edit the file in the repository, not this page.

# Documentation Index

[中文文档入口](zh-docs) — 全部文档的完整中文译文、阅读顺序与操作速查。

## Tutorial

One Franka arm with a gripper, a GELLO leader arm read through the robot daemon and the keyboard,
from an empty robot PC to a deployed pick-and-place policy. Read in order.

- [0. Overview and safety](tutorial-00-overview)
- [1. Install](tutorial-01-install)
- [2. Configure the station](tutorial-02-station)
- [3. Start the daemon and check](tutorial-03-daemon)
- [4. Record demos](tutorial-04-record-demos)
- [5. Base policy: BC or ACT](tutorial-05-base-policy)
- [6. Intervening: the operator page](tutorial-06-intervening)
- [7. HIL training](tutorial-07-hil-training)
- [8. Deploy](tutorial-08-deploy)

## Concepts

How the methods and the intervention path work.

- [Residual RL with human intervention (`residual_hil_serl`)](residual)
- [HIL-RL (SiLRI)](silri)
- [Teleoperation: sources, the intervention wrapper, adding a device](teleop)
- [Two arms as one env (`real_robot_bimanual`)](bimanual)
- [HIL-SERL roadmap: what was ported and how it differs](hil-serl-roadmap)

## Reference

Flags, file formats and hardware details.

- [Repository README](Home#running-on-hardware): action contract, safety limits, deploy, the
  demo contract sidecar, the end-to-end try-out with the fake robot
- [GELLO leader arm: hardware, calibration, robot yaml](gello)
- [Recording demos: recorder flags and the pkl format](recording-demos)
- [`examples/presets/hil_single_arm.yaml`](https://github.com/JaimeParker/real-world-rl/blob/main/examples/presets/hil_single_arm.yaml): the single-arm env preset
- [rwrl: station command line](cli)
- [SpaceMouse commissioning: profiles, task-frame workspace, sessions](spacemouse-commissioning)
- [robot_infra: device layer, setup wizard, doctor, daemon](robot-infra)
- [Real-world experiments](real-world-experiments): durable uploads, recovery, outcomes,
  partial takeover, trajectory archives, tasks and observations
- [Arm control profiles](control-profiles): station gains, backend
  capabilities and effective settings
- [Known issues and deferred work](known-issues): what a first real run can hit, workarounds, planned
  fixes
- [Getting started on hardware](getting-started-hardware) (moved into the tutorial; kept for old links)

## Hardware test cases

- [Hardware session checklists](testing): English primary checklists,
  record CSV conventions and evidence requirements. Hardware results are filled in on site.

The GitHub Wiki is generated from these repository files by a GitHub Action; edit the files in the repository directly.
