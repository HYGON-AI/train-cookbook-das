# Skills

面向 HCU 训练的多场景 skill 库，覆盖环境检查、性能测试、训练优化与规模化验证等场景。

本目录下每个子目录是一个独立的 skill 仓库（以 git submodule 引入），仓库内的 `skills/<skill-name>/SKILL.md` 定义一个具体 skill。下面按仓库整理各 skill 的作用。

## 📋 Skill 清单

### hcu-train-bench-skill — 训练性能测试

在 HCU 集群上批量测试 Megatron-LM-das / Megatron-bridge-das / ms-swift 的训练性能，结果整理进 cookbook。流程分四步，每步由一个子 skill 负责，步骤之间只通过 `runs/` 下的文件交接。详见 [README](hcu-train-bench-skill/README.md)。

| Skill | 文件 | 作用 |
|:---|:---|:---|
| **hcu-bench**（主 skill） | [skills/SKILL.md](hcu-train-bench-skill/skills/SKILL.md) | 总流程：串起节点准备 → 测试计划 → 跑模型 → 结果入库；管理共享配置 `runs/site.json` 和中文运行日志 |
| hcu-node-prep | [skills/hcu-node-prep/SKILL.md](hcu-train-bench-skill/skills/hcu-node-prep/SKILL.md) | 用 hcu-envcheck 筛出可 ssh / 空闲节点、建测试容器，做 platform / resource 和单机+双机 RCCL 检查，生成 `healthy_hosts` |
| hcu-test-plan | [skills/hcu-test-plan/SKILL.md](hcu-train-bench-skill/skills/hcu-test-plan/SKILL.md) | 扫描各框架 example 生成用例目录 `catalog.json`，并按可用节点排测试列表 `matrix` |
| hcu-run-model | [skills/hcu-run-model/SKILL.md](hcu-train-bench-skill/skills/hcu-run-model/SKILL.md) | 在节点容器里跑单个模型（到指定步数自动停）或按测试列表批量执行，产出日志、状态和中文结论 |
| hcu-cookbook | [skills/hcu-cookbook/SKILL.md](hcu-train-bench-skill/skills/hcu-cookbook/SKILL.md) | 从训练日志解析 tflops / time per iter / tgs，按 cookbook 格式写入性能表、日志和 `all_experiments.csv` |

### HCU-TrainFlow — 训练全流程智能体协同

面向 HCU 大模型训练的全流程智能体工作流：给出模型、环境和目标，由主控 Agent 协调环境适配、性能分析与优化、规模扩展与长稳容错，按实际证据推进并经独立复核；适用于预训练、SFT、RL 以及 Torch 原生训练，也支持只检查环境、只分析性能或只诊断故障。详见 [README](HCU-TrainFlow/README.md)。

| Skill | 文件 | 作用 |
|:---|:---|:---|
| **hcu-trainflow**（主 skill） | [skills/hcu-trainflow/SKILL.md](HCU-TrainFlow/skills/hcu-trainflow/SKILL.md) | 统一编排训练适配、性能优化、大规模验证与持续容错；拆解并行 Agent 任务，协调依赖、消息与证据验收，处理看板指导 |
| hcu-train-check-and-adapt | [skills/hcu-train-check-and-adapt/SKILL.md](HCU-TrainFlow/skills/hcu-train-check-and-adapt/SKILL.md) | 检查 HCU 训练环境并准确适配预训练 / SFT / RL 模型；核对现场配方、容量、依赖和初始数值基线，定位启动及适配问题 |
| hcu-train-analyze-and-optimize | [skills/hcu-train-analyze-and-optimize/SKILL.md](HCU-TrainFlow/skills/hcu-train-analyze-and-optimize/SKILL.md) | 分析训练引擎及 Torch 原生训练瓶颈，推进系统、通信与算子优化，做局部回归和阶段 loss 验证；支持仅性能分析 |
| hcu-train-scale-and-stability | [skills/hcu-train-scale-and-stability/SKILL.md](HCU-TrainFlow/skills/hcu-train-scale-and-stability/SKILL.md) | 扩展训练规模、筛机并衔接既有容错，持续观测训练质量与稳定性；按证据诊断卡住、崩溃、内存和恢复故障 |
| hcu-trainflow-wiki-search | [skills/hcu-trainflow-wiki-search/SKILL.md](HCU-TrainFlow/skills/hcu-trainflow-wiki-search/SKILL.md) | 检索 HCU-TrainFlow-Wiki 的官方资料、通用环境经验和模型优化总结，核对版本与证据，必要时追查线上 PR 和源码 |
| hcu-trainflow-wiki-skill-update | [skills/hcu-trainflow-wiki-skill-update/SKILL.md](HCU-TrainFlow/skills/hcu-trainflow-wiki-skill-update/SKILL.md) | 维护 Wiki 与工作流 Skill、命令和解析器，验证后同步本机安装 |

## 🚀 使用方式

skill 仓库以 git submodule 管理，首次使用先初始化（同时初始化各仓库自己的子模块）：

```bash
# 新 clone：直接带子模块
git clone --recurse-submodules <本仓库地址>

# 已 clone 过：补初始化
git submodule update --init --recursive
```

初始化后在支持 Skill 的 Agent（如 Claude Code）里直接描述任务即可，Agent 会按各 skill 的 `description` / `when_to_use` 选用；也可以按各仓库的 README 和 SKILL.md 手动执行脚本。

## 📖 目录与格式

```
skills/
├── <skill-repo>/               # 一个独立的 skill 仓库（submodule）
│   ├── README.md               # 仓库整体说明
│   └── skills/
│       └── <skill-name>/
│           ├── SKILL.md        # 必需：frontmatter + 使用说明
│           ├── scripts/        # 可选：skill 用到的脚本
│           └── references/     # 可选：参考文档
└── readme.md                   # 本文件
```

`SKILL.md` frontmatter 字段：

| 字段 | 说明 |
|:---|:---|
| `name` | skill 名称，建议小写 + 连字符，与目录名一致 |
| `description` | 一句话说明这个 skill 做什么、能覆盖哪些场景 |
| `when_to_use` | 什么场景下使用（触发条件），可选但推荐 |

新增 skill：把仓库以 submodule 放到本目录下，再在上面的「Skill 清单」中补上对应条目。
