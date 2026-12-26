---
title: "SocraticLM"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/Ljyustc/SocraticLM"
category: "education-resourses/education-models-training"
tags: ["math-tutoring", "socratic-teaching", "synthetic-dialogue"]
previous_repo: ""
successor: ""
primary_language: "Python"
license: "Apache-2.0"
stars: 189
forks: 36
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API 快照、固定提交目录树及源码、论文与公开模型元数据。仅静态核验"
archived_reason: ""
docker_support: false
gpu_required: true
estimated_cpu: "最低需求未知，README 记录 15 vCPU 的作者环境"
estimated_memory: "未核实"
estimated_storage: "未核实，含基座、数据和检查点"
status: active
ratings:
  capability: 3
  usability: 2
  performance: 2
  code_quality: 3
  documentation: 3
  community: 2
  maturity: 2
  extensibility: 2
  security: 2
  recommendation: 3
overall_score: 2.4
sources:
  - "[GH:metadata] https://api.github.com/repos/Ljyustc/SocraticLM · 2026-12-27 快照。公开、未归档、Python、189 stars、36 forks、open_issues_count=2，license=null。main 最新提交 824eee381ca623162ecbb379c05abae433f28511，2025-03-11。开放 issue 有 2 条，PR 样本为空，Releases API 返回空数组。"
  - "[GH:issues] https://github.com/Ljyustc/SocraticLM/issues/1 与 https://github.com/Ljyustc/SocraticLM/issues/2 · 快照中均开放。#1 请求多轮采集代码，公开评论为另一用户附议。#2 报告单轮数据的 README 和 history 结构疑点，快照中无评论。"
  - "[GH:tree] https://github.com/Ljyustc/SocraticLM/tree/824eee381ca623162ecbb379c05abae433f28511 · `git ls-tree` 枚举固定提交。包含两个 SocraTeach JSON 路径、ChatGLM 训练和离线评测脚本及许可目录，未见数据采集入口、产品服务、测试目录、CI 或 Docker 文件。部分克隆缺源码对象，所引源码与文档通过固定提交的公开文本读取并按树记录的 Git blob 对象 ID 验证。"
  - "[GH:readme] https://github.com/Ljyustc/SocraticLM/blob/824eee381ca623162ecbb379c05abae433f28511/README.md · 两份 SocraTeach 数据的结构与作者统计，CentOS 7.7、15 vCPU、RTX 3090 和 CUDA 12.1 环境，ChatGLM3-6B tokenizer 替换、训练及四种评测入口，另链 Qwen 版。"
  - "[GH:split] https://github.com/Ljyustc/SocraticLM/blob/824eee381ca623162ecbb379c05abae433f28511/codes/data_preprocess.py#L16-L76 · `END` 过滤、逐轮扁平化、未设种子的 shuffle、切片及三段 ID 前缀训练集过滤。"
  - "[GH:train] https://github.com/Ljyustc/SocraticLM/blob/824eee381ca623162ecbb379c05abae433f28511/codes/train_chat.sh#L3-L36 · torchrun 示例为双 GPU、每卡 batch 4、累积 4 步、2 轮、学习率 0.02、128 个前缀位，解题数据参数默认注释。"
  - "[GH:main] https://github.com/Ljyustc/SocraticLM/blob/824eee381ca623162ecbb379c05abae433f28511/codes/main.py · L125–195 加载模型和检查点及半精度，L221–325 按历史构造输入并屏蔽上下文标签，L410–429 可拼接解题数据。L490–525 计算 ROUGE 与 BLEU，L598–641 导出预测和参考。"
  - "[GH:eval] https://github.com/Ljyustc/SocraticLM/blob/824eee381ca623162ecbb379c05abae433f28511/codes/single_evaluate.sh · 示例使用本机路径，默认已设置验证和测试文件，单轮和解题任务需要调整路径与列映射。"
  - "[GH:deps] https://github.com/Ljyustc/SocraticLM/blob/824eee381ca623162ecbb379c05abae433f28511/requirements.txt · linux-64 Conda 导出格式，列出 Python 3.10.15、PyTorch 2.4.0、Transformers 4.40.2 与 CUDA 相关条目。"
  - "[GH:license] https://github.com/Ljyustc/SocraticLM/tree/824eee381ca623162ecbb379c05abae433f28511/LICENSE · LICENSE 为 Apache-2.0，DATA_LICENSE 与 WEIGHT_DIFF_LICENSE 为 CC BY-NC 4.0。README 分别标明代码、数据和权重差分的范围。"
  - "[GH:advisories] https://api.github.com/repos/Ljyustc/SocraticLM/security-advisories · 2026-12-27 本仓库端点快照返回空数组，未执行依赖安全审计。"
  - "[Paper:SocraticLM] https://proceedings.neurips.cc/paper_files/paper/2024/file/9bae399d1f34b8650351c1bd3692aeae-Paper-Conference.pdf · NeurIPS 2024，§3–6、表 1–2、附录 F、G、J。合成流程、ChatGLM 教学和解题实验、人工盲评口径、切分描述及局限。"
  - "[HF:models] https://huggingface.co/THUDM/chatglm3-6b 与 https://huggingface.co/api/models/CogBase-USTC/SocraticLM · ChatGLM3-6B 模型卡将权重交由 MODEL_LICENSE 约束。Qwen 版公开 API 的版本为 f147de75d6b0b739f577947de2ff7617b8b38038，gated=auto，license=other，匿名读取模型卡正文返回 401。"
  - "[GH:comparison] https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/README.md 与 https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/config/eval/SocraticLM.yaml · 多轮 GRPO 定位，SocraticLM 评测配置指向 CogBase-USTC/SocraticLM。"
---

# SocraticLM

> 用合成师生对话训练数学导师生成下一句引导。
>
> **状态**: `active` · **总分** 2.4/5 · **推荐度** 3/5 · 固定提交静态审阅

## 一句话总结

苏格拉底式数学习题对话。

## 总体评价

作者用 Dean、Teacher、Student 三个模型角色构造离线对话。Dean 在采集时审核和改写导师发言，学生角色通过六类设定模拟认知状态。训练脚本以题目、答案、解析及当前对话作为上下文，学习预测导师回复。仓库交付范围包括数据文件、微调和离线生成评测。本次未执行训练、推理或评测，未读取数据正文或模型权重 [GH:tree][GH:split][GH:main][Paper:SocraticLM]。

论文 §5 和表 1 在作者选取的对话上下文中安排 10 位标注者盲评成对回复，报告总体质量分为 0.62，GPT4 基准按该口径置为 0.50。该分数来自回复偏好。另四项分别检查错误识别、正确识别、解释和拒绝无关提问，每类抽取 100 条增广单轮样本。表 2 的完整方案在 GSM8K 和 MAWPS 上报告 0.606 和 0.814，ChatGLM3-6B 为 0.624 和 0.798。因此完整方案在 GSM8K 得分较低，在 MAWPS 得分较高。题源与教学数据构造相关，人工标注者评价的是生成内容，长期保持、迁移和真实学生学习增益未在这套实验中测量 [Paper:SocraticLM]。

## 推荐度：3/5

面向有 CUDA 环境的教育模型研究者，适合在非商业实验中阅读数据设计并建立一条带独立测试集的 ChatGLM 基线。开工前需保存自己的划分清单，核对基座权重的使用条款。SocraTeach 和权重差分标有非商业许可 [GH:split][GH:license][HF:models]。

## 优势

1. 多轮对话和单轮增广覆盖两种实验粒度。README 报告约 3.5 万条多轮对话和约 2.2 万条单轮增广样本，分别记录模拟学生类型和被训练的回复类型 [GH:readme][Paper:SocraticLM]。
2. 训练过程可检查输入历史、导师目标和损失屏蔽。评测脚本可输出逐条生成和参考文本，便于人工回看 [GH:main]。

## 劣势

1. 采集流程和论文评估协议主要由论文描述。固定提交中未见整套 Dean 监督采集或论文五维评分流水线，现有预处理器也未固定切分种子 [GH:tree][GH:split][GH:main][Paper:SocraticLM]。
2. 已设置的验证和测试路径会让单次评测脚本进入通用列映射分支。切换任务时需核对实际文件和列。#2 报告单轮数据的 `history` 结构疑点，本次未读取数据正文核实 [GH:eval][GH:issues]。

## 适合什么场景

- 对导师下一句的行为做人工分类、对比包含与省略某类单轮增广的训练方案，或对照论文分析解题样本对教学风格的影响 [GH:readme][GH:main][Paper:SocraticLM]。

## 不适合什么场景

- 直接接入学生账号、维护长期学习档案、用于升学成绩判断，或以论文回复偏好分估算真实教学成效 [GH:tree][Paper:SocraticLM]。

## 与类似项目对比

| 项目 | 定位 | 相对本项目 |
|---|---|---|
| PedagogicalRL | 在模拟师生多轮交互中训练导师的 GRPO 配方 | PedagogicalRL 使用在线采样与对话级奖励。SocraticLM 以预生成样本监督导师下一轮回复 [GH:comparison][GH:main] |

按 `education-resourses/education-models-training` 做定位级对比，未在共同硬件、数据划分和指标上实跑，也未在本表统一重审 10 个维度。PedagogicalRL 的 SocraticLM 配置使用另行发布的 CogBase Qwen 版 [GH:comparison][GH:readme]。

## 它能做什么

能力 3/5。预处理只保留末轮含 `END` 的对话，将每个导师回合扁平化为 `prompt`、`response` 和 `history`。ChatGLM 路径使用历史监督下一句导师回复，可选拼接用户另行准备的解题数据。论文另外描述先练对话再练解题、按任务使用不同指令、混用零样本和单样本解题提示的实验设置。默认训练脚本交付对话 P-Tuning 路径，不能据此确认论文完整训练配方已复现 [GH:split][GH:main][GH:train][Paper:SocraticLM]。

| 复现环节 | 固定提交中的实现及边界 |
|---|---|
| 划分 | 扁平样本键洗牌后取 `[:100]` 为测试、`[1000:2000]` 为验证、`[2000:]` 为训练候选，训练候选排除与验证或测试共用前三段 ID 前缀者。脚本没有固定种子，未在验证集与测试集之间执行同样的前缀排除。建议以固定种子、原题分组和输出清单另建可复查划分 [GH:split] |
| 论文协议 | §5 描述从多轮数据取 1,000 条单轮上下文做总体质量盲评，附录 G 将这组写为 1,000 条多轮对话，另列 400 条单轮能力样本及剩余数据 90% 训练、10% 验证。§6 说明从训练中剔除测试所涉题目的对话。具体 1,000 条的计数单位未能统一，公开脚本的切片不能锁定论文测试集 [Paper:SocraticLM][GH:split] |
| 仓库指标 | ROUGE-1/2/L 使用 jieba 分词后计算 F 值，BLEU-4 按字符计算并用 NLTK 平滑，最后取样本均值。解题任务入口仍调用这个 `compute_metrics`，未在该函数中实现论文的解题正确率或教学五维评分 [GH:main][GH:eval][Paper:SocraticLM] |

`history` 是当前样本携带的历史。模拟学生认知类型用于合成数据，固定提交未见账号级知识状态或跨课持久化。ChatGLM 输入辅助函数可将 `tools` 描述编码进系统提示，训练评测路径未见外部工具执行循环。Dean 的审阅属于数据生成时调用模型 [GH:tree][GH:main][GH:split][Paper:SocraticLM]。

## 运行环境与资源占用

| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 训练及生成评测 | 最低需求未知，作者环境记录 15 vCPU | 未核实 | 未核实，需留出基座、数据和检查点空间 | README 记录 CentOS 7.7、CUDA 12.1、RTX 3090。训练脚本使用 2 张 GPU，单次评测脚本选择 1 张 GPU [GH:readme][GH:train][GH:eval] |

资源效率 2/5。P-Tuning 将更新范围集中在模型前缀，文档路径仍需加载 6B 基座并依赖 CUDA。论文附录 G 给出实验服务器共有 6 张 RTX 3090，未给出每次训练需占用 6 张卡的结论。本次未实测吞吐、显存和时间，未核实官方 Docker 镜像 [GH:main][GH:train][GH:tree][Paper:SocraticLM]。

## 上手体验

2/5。README 写 `pip install -r requirements.txt`，清单内容为带构建号的 linux-64 Conda 导出格式。可从清单的 Python 3.10、PyTorch 2.4.0 和 Transformers 4.40.2 版本信息着手重建环境。还需准备兼容的 ChatGLM3-6B 基座，按文档替换 tokenizer，并修改脚本中的数据和权重路径 [GH:deps][GH:readme][GH:train][GH:eval]。

## 代码质量

3/5。切分、参数、collator 和 trainer 已分文件，模型加载、任务判断和指标仍集中在 `main.py`，部分评测分支由文件名决定。固定提交未见仓库级测试或 CI，本次未验证脚本的端到端行为 [GH:tree][GH:main]。

## 可扩展性

2/5。可改数据列、前缀长度和检查点，也可提供解题 JSON 文件。tokenizer 和训练入口与 ChatGLM 绑定。README 链出的 Qwen 实现作为另一个分发入口，平台接口和训练移植仍需自行确认 [GH:readme][GH:main][GH:train][HF:models]。

## 文档质量

3/5。README 给出数据字段、训练和评测入口，论文补充实验设置。依赖安装说明与清单格式存在落差，论文采集和评估流程缺少可直接串起的仓库说明 [GH:readme][GH:deps][GH:tree][Paper:SocraticLM]。

## 社区与成熟度

| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 2/5 | 快照为 189 stars、36 forks。2 条开放 issue 涉及数据采集和单轮格式，所查讨论未见维护者回应，PR 样本为空 [GH:metadata][GH:issues] |
| 成熟度 | 2/5 | 公开未归档，固定主分支提交日期为 2025-03-11，Releases API 为空。证据支持将其视为论文代码，活跃维护与稳定版本承诺待核实 [GH:metadata][GH:tree] |

## 安全与风险

2/5。模型加载启用 `trust_remote_code=True`，旧式 `.bin` 前缀可经 `torch.load` 读取。复现时应固定并审阅模型源码和检查点，隔离训练环境，避免将真实学生对话写入预测文件。代码为 Apache-2.0，数据及权重差分为 CC BY-NC 4.0，ChatGLM3-6B 基座权重另有条款。另行分发的 CogBase Qwen 版 API 标为 `license=other` 且要求访问登记，完整条款未核实。快照的仓库 GHSA 端点返回空数组，依赖安全未查 [GH:main][GH:license][HF:models][GH:advisories]。

## 学习价值

适合研究如何把师生轨迹拆成带历史的监督样本，以及为什么应按原题分组审计切分。可并列记录导师回复文本相似度、人工教学行为评议和模型解题正确率，为每项指标保留独立的样本清单 [GH:split][GH:main][Paper:SocraticLM]。
