[中文版](README_cn.md) | [English](README.md)

# MimicLite

MimicLite 是一个高效、通用的人形机器人动作跟踪系统，可在 8 张 RTX 4090 上用 3 小时训练出可部署策略，同时保持有竞争力的跟踪效果。在统一的 MuJoCo 评测中，MimicLite 的全局根节点跟踪优于 SONIC，局部跟踪精度与其相当。同一策略已支持 Unitree G1 真机上的低延迟 Pico 实时遥操作和高动态动作跟踪。

技术报告位于 [`mimic-lite.pdf`](mimic-lite.pdf)。

## 项目组件

本仓库集中管理 MimicLite 的训练与部署源码。

| 组件 | 位置 | 内容 |
| --- | --- | --- |
| MimicLite | [`mimic-lite/`](mimic-lite/) | 训练、评测、策略导出、任务配置和学习代码。 |
| 训练框架 | [`active-adaptation/`](active-adaptation/) | 仿真后端、分布式启动器、环境和共享基础设施。 |
| 动作数据工具 | [`EGalahad/any4hdmi`](https://github.com/EGalahad/any4hdmi) | 动作转换、验证、可视化和数据集工具。 |
| 部署运行时 | [`sim2real/`](sim2real/) | ONNX 推理、MuJoCo sim2sim、Pico 遥操作和 Unitree G1 部署。 |

请在 `active-adaptation/` 下执行训练命令。启动器使用的 `active-adaptation/projects/mimic-lite` 路径链接到本仓库的训练源码。

## 已发布 Checkpoint

以下发布的策略均为 Finetune 阶段的 ROA student。G1 使用 MimicLite v1.1，
其他条目为对应机器人训练的 student。

| 机器人 | Checkpoint |
| --- | --- |
| G1 | [Google drive link](https://drive.google.com/drive/folders/1lrPyiiy7anyG3P4wHNIQQQlydboLPd9e) |
| H2 | [Google drive link](https://drive.google.com/open?id=1eHO5DXvlHnfT_6QD0Q2NI1cK0xv6NGhA) |
| A3 | [Google drive link](https://drive.google.com/open?id=10Lthw5p7hrLtIBB47xXPm3vHToAH2-1F) |
| RP1, 28 DoF | [Google drive link](https://drive.google.com/open?id=10nzo4O9ZFJTLf0283RKns_Xmm4YxhjL1) |
| RP1, 24 DoF | [Google drive link](https://drive.google.com/open?id=1QSMEzhPz_YJ29LB0LP6VC3V9lR73sDwP) |

各机器人的动作数据、模型版本和下载包内容见
[机器人配置与 checkpoint 说明](mimic-lite/docs/checkpoints.md)。
A3 发布版本使用 LAFAN / 100style / seed mixture，环境数为 8 × 4,096。
G1 v1.1 和 RP1 使用 8 × 8,192 个环境；这些策略的 Train / Adapt / Finetune
分别训练 4,000 / 1,000 / 2,000 updates；
H2 发布版本保留原始训练配置。

下方对比图仅展示 **G1 评测结果**。

![统一 cross-codebase 跟踪评测](assets/mimic_lite_cross_codebase_tracking_eval.png)

为了公平比较，我们报告每个 policy 所需的 motion-lookahead latency，并将其定义为最远 future reference frame 对应的时间。所有数值均采用统一的 50 Hz reference-motion contract。

| Policy | MimicLite-v1.1 | MimicLite-Huge | MimicLite-Base | BFM-Zero | SONIC | SONIC-v1.1 | SONIC low-latency | HoloMotion | TeleopIT | Humanoid-GPT | HEFT | TWIST2 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Motion-lookahead latency | 0.08 s | 0.08 s | 0.08 s | 0.12 s | 0.90 s | 0.90 s | 0.18 s | 0.20 s | 0.00 s | 0.02 s | 0.12 s | 0.00 s |

## 训练数据

已公开的训练数据集统一收录在 [`any4hdmi` Hugging Face collection](https://huggingface.co/collections/elijahgalahad/any4hdmi)。唯一的例外是 [`BONES-SEED` 数据集](https://huggingface.co/datasets/bones-studio/seed)：为遵守其许可证和再分发条款，用户需要从原始来源获取数据；[`EGalahad/any4hdmi`](https://github.com/EGalahad/any4hdmi) 只提供对应的转换脚本和处理工具。

## 部署支持

[`sim2real`](sim2real/) 提供模块化 observation 接口，将各策略特有的输入构造与共享部署运行时分离。接入新策略只需要实现对应的 observation class 和 YAML 配置，推理、仿真器与机器人接口均保持不变。同一条公共路径已支持 MimicLite、HEFT、TeleopIT、Humanoid-GPT、BFM-Zero、SONIC 和 TWIST2 的 MuJoCo 集成评测与真机执行。Policy 推理通过可替换的 MuJoCo 和 Unitree G1 真机 backend 与机器人 I/O 解耦。

## 许可证

本集成仓库采用 GPL-3.0-or-later。各组件目录保留自身许可证文件；重新分发前需要分别确认数据集和组件许可证。
