---
title: "Omni-Edu"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/haolpku/Omni-Edu"
category: "education-resourses/education-models-training"
tags: ["k-12", "education-llm", "multimodal"]
previous_repo: ""
successor: ""
primary_language: "Python"
license: "Apache-2.0"
stars: 2066
forks: 323
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API + pinned code and docs + public Hugging Face file metadata + paper and PyPI, static only"
archived_reason: ""
docker_support: false
gpu_required: true
estimated_cpu: "未核实，客户端仅需能运行 Python"
estimated_memory: "主机内存和显存未实测，随模型、上下文、并发、图像变化"
estimated_storage: "原版 BF16 权重约 8.46–50.96 GiB，FP8 约 5.14–28.30 GiB，作者文件统计"
status: active
ratings:
  capability: 3
  usability: 3
  performance: 2
  code_quality: 3
  documentation: 4
  community: 3
  maturity: 2
  extensibility: 3
  security: 2
  recommendation: 3
overall_score: 2.8
sources:
  - "[GH:metadata] https://api.github.com/repos/haolpku/Omni-Edu · 2026-12-27 提供的快照。2066 stars、323 forks、Python、Apache-2.0、未归档。main 固定提交 0ab1c76e5f6504411d809ed628cb558021e42764（2026-12-05）。"
  - "[GH:activity] https://github.com/haolpku/Omni-Edu/pulls · 提供的快照记录 3 个已合并 PR、0 个 GitHub Release。PR #3 提交数据准备、SFT 入口和工具包。唯一开放 issue #1 是 Papers with Code 评测登记。"
  - "[GH:readme] https://github.com/haolpku/Omni-Edu/blob/0ab1c76e5f6504411d809ed628cb558021e42764/README.md · 两代模型、底模、原版 BF16/FP8 分片统计和兼容后端，Pro BF16/GGUF，SFT 与 PPO 样本数量宣称，三组任务及作者评测结果和适用界限。"
  - "[GH:tree] https://github.com/haolpku/Omni-Edu/tree/0ab1c76e5f6504411d809ed628cb558021e42764 · 固定 Git tree 含数据准备、SFT、SDK、评测清单、部分裁剪基准资源、Pro 汇总 JSON/CSV 和生成脚本。无权重、完整训练语料、Pro PPO 训练入口、CI 工作流或 Docker 交付。LICENSE 和 sdk/LICENSE 均为 Apache-2.0。"
  - "[GH:data-prep] https://github.com/haolpku/Omni-Edu/tree/0ab1c76e5f6504411d809ed628cb558021e42764/data_preparation · 六阶段含来源收集、确定性清洗与去污染、语义审计与改写、质量筛选、多样性选择和最终组装。common/llm.py 对接 OpenAI 兼容端点。stage6 README 列出组装和发布用 train.jsonl。"
  - "[GH:training] https://github.com/haolpku/Omni-Edu/tree/0ab1c76e5f6504411d809ed628cb558021e42764/training · README、run_training.sh 和 automation/train.py 提供全参数 LLaMA-Factory SFT，验证 JSONL、图像和默认样本数，支持 dry-run。4B/9B 一节点八卡，27B 两节点且默认每节点八卡，写 training/outputs 和 training/logs。"
  - "[GH:sdk] https://github.com/haolpku/Omni-Edu/blob/0ab1c76e5f6504411d809ed628cb558021e42764/sdk/README.md · 19 项可选提示、任务注册、OpenAI 兼容端点或 Transformers、JSONL 批推及断点续跑、benchmark summary.json、评判 JSONL 和 Markdown/JSON 报告。sdk/pyproject.toml 要求 Python ≥3.10，固定源码版本 0.1.0rc1。"
  - "[GH:sdk-code] https://github.com/haolpku/Omni-Edu/tree/0ab1c76e5f6504411d809ed628cb558021e42764/sdk · src/omniedu/api.py 组装文本、图片和消息列表并写批量 JSONL。两个后端和评测模块分开。transformers_backend.py 默认 BF16、device_map=auto、trust_remote_code=True，文件注释称此后端未在项目中验证 GPU 执行。tests 含 API、CLI、媒体和评测等测试。"
  - "[Package] https://pypi.org/pypi/omniedu/json · 2026-12-27 公开包索引返回 0.1.0，开发状态标为 Alpha。未安装或核对发布包与固定提交的对应关系。"
  - "[Paper] https://arxiv.org/html/2609.23088v1 · 原版数据构建、三轴评测及局限。作者报告 LongTutor 上原版 27B 的知识状态诊断准确率 54.04%。"
  - "[HF:weights] https://huggingface.co/api/models?author=lhpku20010120&search=Omni-Edu · 2026-12-27 对 README 所列 12 个模型逐一查 API，均 public、ungated、标注 Apache-2.0。原版三规模 BF16/FP8 有 safetensors。Pro 三规模有 BF16 safetensors 和独立 GGUF 仓库，GGUF 文件列 BF16、Q4_K_M、Q6_K、Q8_0 与 F16 mmproj。Pro 27B 模型卡固定 revision 9568699aea6f51facff79120b482865e93d33301，标明从原版 27B 做 PPO。Pro 4B 固定 revision 166903af312bfab60c250b115b1d1f839731e019 的权重匿名 HEAD 返回 302 和 x-linked-size，未跟随重定向。"
  - "[HF:base] https://huggingface.co/Qwen · 官方 Qwen3.5-4B-Base（1001bb4d826a52d1f399e183466143f4da7b741b）、Qwen3.5-9B-Base（68c46c4b3498877f3ef123c856ecfde50c39f404）、Qwen3.8-27B（37561816e66b5b9153b1b64c10968c18c1e6f4a0）各模型卡元数据均标 Apache-2.0。"
  - "[HF:sft] https://huggingface.co/datasets/lhpku20010120/Omni-Edu/tree/67b2607f7bd01185c2c47087aa7591e435b77ac6 · public、ungated，列 train.jsonl、images、数据字典及组装报告。数据卡称共 69,999 条，含 60,951 条教育及 9,048 条通用指令，license: other，逐来源条款继续适用。"
  - "[HF:ppo] https://huggingface.co/datasets/lhpku20010120/Omni-Edu-Pro/tree/b6a04d8a84e24b65fd18fd19298ab2134af4d865/data · public、ungated，列 11 个 Parquet 分片，数据卡只标 Apache-2.0。"
  - "[HF:ppo-size] https://datasets-server.huggingface.co/size?dataset=lhpku20010120%2FOmni-Edu-Pro · 2026-12-27 元数据报告默认 train 有 20,341 行，partial=false。未下载样本重算。"
  - "[GH:advisories] https://github.com/haolpku/Omni-Edu/security/advisories · 2026-12-27 提供的仓库 Security Advisories API 快照为空数组。"
  - "[Compare:educhat] https://github.com/ECNU-ICALK/EduChat/blob/fa30b6d5632c9364c67ba3ed726acfecc3f62eb7/README.md · 中英教育对话、作文反馈、启发式教学和情感支持。"
  - "[Compare:muduo] https://github.com/ERC-ITEA/MuduoLLM/blob/78aa7687ccd0b902501e21d4feca333e1eb28d95/README.md · 中国新课标、初中理科解题、答疑、出题和教案提示。"
---

# Omni-Edu

> 把课程定位、图文解题与引导式辅导纳入同一套模型和评测工具，提供可检查的 SFT 路径。
>
> **状态**: `active` · **总分**: 2.8/5 · **推荐度**: 3/5 · 固定提交与公开制品元数据审阅

## 一句话总结

面向 K–12 的图文模型。

## 总体评价

GitHub 交付可读的数据准备、训练入口和测评实现。Hugging Face 分别发布原版与 Pro 权重、SFT 数据和 Pro 数据制品。复现 SFT 仍需安装外部框架并获取所需资源。公开的 Pro 数据行数与 README 有差异，固定提交未见 PPO 训练入口。本次仅审阅源文件与元数据，未运行 SDK、评测、推理或训练 [GH:tree][GH:training][HF:weights][HF:sft][HF:ppo][HF:ppo-size][GH:readme]。

## 推荐度：3/5

面向有本地推理或可信模型端点、能做学科复核的教育研究团队，适合在脱敏样本上试验知识点定位、错因识别和逐步提示。复用或分发训练数据前需落实来源授权，投入课堂前需单独验证正确性和教学效果 [GH:sdk][HF:sft][GH:readme][Paper]。

## 优势

1. SFT 过程可从六阶段数据准备追踪到训练入口。SDK 另提供图文推理、批量产物、判分和报告，从而可分别审查候选回答与评分 [GH:data-prep][GH:training][GH:sdk][GH:sdk-code]。
2. 4B、9B、27B 原版均可查到 BF16 与 FP8 分片，Pro 各规模可查到 BF16 和 GGUF，还列有视觉投影文件 [HF:weights][GH:readme]。

## 劣势

1. README 记载 Pro PPO 数据 20,714 条。模型卡链接的数据集在 Hub 上有 11 个公开 Parquet 分片，数据查看服务报告 20,341 行。本次无法确认差额对应的过滤、版本或未发内容 [GH:readme][HF:weights][HF:ppo][HF:ppo-size]。
2. 作者报告 Pro 27B 的辅导组合分为 72.05/100。依照 README 的口径，该数值是 MathTutorBench Overall、TutorBench 与 LongTutor 三项结果的等权平均，依赖样本、评判协议与模型版本。原版论文中的 LongTutor 27B 知识状态诊断准确率为 54.04%，提示诊断仍需人工抽查。两项结果均未复现，课堂学习增益待测 [GH:readme][Paper]。

## 适合什么场景

- 批量比较课程知识点映射、图文试题求解和逐步提示，为教育评测保留模型原始预测和评分产物 [GH:readme][GH:sdk]。
- 具备合法数据来源和多卡环境的团队审阅数据组装与原版 SFT [GH:data-prep][GH:training][HF:sft]。

## 不适合什么场景

- 把生成文本直接用作正式评分、学生能力判定或课程标准认证。独立复刻 Pro 的完整训练还缺公开实现与一致的数据版本说明 [Paper][GH:readme][GH:tree][HF:ppo-size]。

## 与类似项目对比

| 项目 | 定位 | 相对本项目 |
|---|---|---|
| EduChat | 中英教育对话、作文反馈和情感支持 | EduChat 按对话技能组织演示。Omni-Edu 提供课程定位、学科解题和辅导的评测工具 [Compare:educhat][GH:sdk] |
| MuduoLLM | 面向中国新课标的初中理科和文本教学任务 | MuduoLLM 聚焦新课标试题、答疑和教案。Omni-Edu 的模型和工具覆盖图文试题及课程对齐 [Compare:muduo][GH:readme] |

表格仅比较同分类候选的定位，未做同条件评测。

## 它能做什么

3/5。SDK 能接收文本、图片和调用方提供的历史消息，输出模型回答，按任务选用系统提示。批量模式写预测 JSONL 并支持续跑。评测生成 `summary.json`，开放题可生成评判 JSONL，汇总为 Markdown 或 JSON。仓库的 `data/` 有作者聚合结果，评测目录含部分清洗资源，完整训练数据和权重需从 Hub 获取。SFT 入口预检 JSONL 与图像引用，并规划写出训练检查点及日志 [GH:sdk][GH:sdk-code][GH:tree][GH:training][HF:sft][HF:weights]。

## 运行环境与资源占用

| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| Python SDK 调用端点 | 未核实 | 未核实 | 未核实 | Python ≥3.10，算力由模型端承担 [GH:sdk][GH:sdk-code] |
| 原版本地推理 | 未核实 | 显存未实测 | BF16 8.46–50.96 GiB，FP8 5.14–28.30 GiB 的权重文件 | Transformers 或 vLLM，FP8 需兼容后端和设备 [GH:readme] |
| Pro 本地推理 | 未核实 | 显存未实测 | 随规模和量化变化 | Hub 提供 BF16 safetensors、BF16 或量化 GGUF，图文路径另有 mmproj [HF:weights] |
| 原版全参数 SFT | 未核实 | 最低显存未核实 | 外部数据、基座及输出检查点 | 4B/9B 示例一节点八卡，27B 默认每节点八卡、两节点 [GH:training] |

资源效率暂评 2/5。`gpu_required` 指文档主推的本地训练和 BF16/FP8 服务。远端客户端无此要求，GGUF 的 CPU 和多模态路径未测试。Transformers 可能解压 FP8 权重，实际显存还受 KV 缓存、上下文、图像和并发影响。未核实官方 Docker 镜像 [GH:readme][GH:tree][HF:weights]。

## 上手体验

3/5。可从 Python SDK 连接 OpenAI 兼容端点，或选配 Transformers 后端。PyPI 发布 0.1.0，固定提交清单为 0.1.0rc1。自建服务需确保 Qwen3.5 架构支持，原版推理按文档保持 `enable_thinking=False`。训练准备需按固定提交的环境说明配置外部 LLaMA-Factory、基座和完整媒体 [Package][GH:sdk][GH:readme][GH:training]。

## 代码质量

3/5。SDK 分出请求组装、后端、批推 I/O、评测和报告，有 API、CLI、媒体和评测测试源码。固定树未见 CI 工作流，后端源码注明项目内未验证 Transformers 路径的 GPU 执行 [GH:sdk-code][GH:tree]。

## 可扩展性

3/5。可注册任务提示、传系统指令，或将 SDK 指向自有兼容端点。数据处理脚本可分阶段阅读和改造。加入新评测、替换数据源或调整训练集群需处理基准注册、格式及外部依赖 [GH:sdk][GH:sdk-code][GH:data-prep][GH:training]。

## 文档质量

4/5。顶层 README、阶段 README、SDK 与训练说明覆盖主要名词、模型版本、输入、输出、选择路径和 SFT 入口。Pro 数据、公示数字和 PPO 代码之间的对应关系仍缺完整说明 [GH:readme][GH:tree][GH:sdk][GH:training][HF:ppo][HF:ppo-size]。

## 社区与成熟度

| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 3/5 | 2026-12-27 快照 2066 stars、323 forks，有合并的实质代码贡献与公开评测登记交流 [GH:metadata][GH:activity] |
| 成熟度 | 2/5 | GitHub 无 Release，存在 Hub 制品和 PyPI 包。PyPI 标为 Alpha，未验证版本兼容性和长期维护 [GH:activity][HF:weights][Package] |

## 安全与风险

2/5。仓库、所核对的 Hub 权重和三个上游基座标 Apache-2.0。SFT 混合数据标 `other`，逐来源条款继续适用。Pro Parquet 数据卡标 Apache-2.0，卡片很简短，仍需核查样本来源及相应权利。基准和第三方材料需分别核实。远端推理、语义审计和模型评判会向配置端点传入相应材料，本地 Transformers 后端默认信任远程模型代码。机构试验要固定模型版本并审查远程代码与数据留存。仓库公告快照未见已发布 GHSA，依赖安全及学生信息处理未经审计 [GH:tree][HF:weights][HF:base][HF:sft][HF:ppo][GH:sdk][GH:sdk-code][GH:data-prep][GH:advisories]。

## 学习价值

可学习如何把知识点定位、答题正确性和辅导行为分别设计为训练标签与评测维度，并把预测、模型评判和聚合表分开保留，便于审查指标与实际需求间的差距 [GH:data-prep][GH:sdk][Paper]。
