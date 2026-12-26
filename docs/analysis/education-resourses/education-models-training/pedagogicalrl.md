---
title: "PedagogicalRL"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/eth-lre/PedagogicalRL"
category: "education-resourses/education-models-training"
tags: ["math-tutoring", "reinforcement-learning", "grpo"]
previous_repo: ""
successor: ""
primary_language: "Python"
license: "NOASSERTION"
stars: 57
forks: 13
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API 快照、固定提交目录树及源码、论文和公开 Hugging Face 卡片。仅静态核验"
archived_reason: ""
docker_support: false
gpu_required: true
estimated_cpu: "未核实，分布式服务和权重汇集会用到主机资源"
estimated_memory: "未核实，受权重同步路径影响"
estimated_storage: "未核实，含多个模型、权重同步副本及检查点"
status: active
ratings:
  capability: 3
  usability: 2
  performance: 2
  code_quality: 3
  documentation: 3
  community: 2
  maturity: 2
  extensibility: 3
  security: 2
  recommendation: 3
overall_score: 2.5
sources:
  - "[GH:metadata] https://api.github.com/repos/eth-lre/PedagogicalRL · 2026-12-27 快照。公开、未归档、Python、57 stars、13 forks、open_issues_count=0、license=null。main 最新提交 82178e3b621af00bb8b98d278129d918e520b092，2025-12-11。开放 issue 样本和 Releases API 为空。"
  - "[GH:pulls] https://github.com/eth-lre/PedagogicalRL/pull/1 与 https://github.com/eth-lre/PedagogicalRL/pull/4 · 两条已关闭的 PR。#1 Added code 于 2025-05-27 合并，#4 Develop to main 于 2026-01-19 关闭，单条 PR API 确认为未合并。"
  - "[GH:tree] https://github.com/eth-lre/PedagogicalRL/tree/82178e3b621af00bb8b98d278129d918e520b092 · `git ls-tree` 枚举，未见独立 LICENSE、测试目录、CI 或 Docker 文件。部分克隆缺源码对象，所引源码与文档通过固定提交的公开文本读取并按 Git blob 对象 ID 验证。"
  - "[GH:readme] https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/README.md · 声明 CC-BY-4.0，列出两份 TutorRL 模型、SFT/GRPO 入口、软硬惩罚、Python 3.11、API 与日志配置和 LightEval 示例。"
  - "[GH:technical] https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/technical.md · 权重逐阶段装卸、每节点 vLLM、共享内存或落盘同步，报告张量并行度为 4 时的共享内存问题。"
  - "[GH:env] https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/requirements.txt 与 https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/config/deepspeed/zero3_4GPU.yaml · 固定 vLLM 0.8.3 和 flash-attn 2.7.4.post1，部分依赖无版本约束。ZeRO-3 示例为单机四进程、BF16、禁用 CPU 执行。"
  - "[GH:launch] https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/start_rl_training.sh · 启动 vLLM 服务并循环访问 localhost:8005/docs，随后调用 Accelerate。该就绪循环无超时参数。"
  - "[GH:rlconfig] https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/config/train_rl/7b.yaml 与 https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/config/train_rl_model.py · 角色、模型数量、每题 rollout 数、题源、种子、评委规则和 LLM 采样次数。示例硬惩罚 λ=1.0，日志默认开启，推送模型关闭。"
  - "[GH:classroom] https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/src/classroom.py · L340–437 角色上下文及状态转移，L487–549 及 L1177–1195 解题均值和奖励，L768–785 切换判分方法，L819–1070 采样、裁判 JSON 重试和默认放行、复答与批次记录。"
  - "[GH:answer] https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/src/utils/utils.py#L108-L144 · 从最后一处 boxed 提取答案，去除两端空白并转小写后精确比较，符号等价检验被注释。"
  - "[GH:grpo] https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/train_rl.py#L114-L161 与 https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/src/grpo/trainer.py · 注册四项奖励，L986–1005 求和及同题归一，L1122–1124 使用导师 token 掩码，L257 加载 tokenizer 时开启 trust_remote_code。"
  - "[GH:data] https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/utils/data.py 与 https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/config/eval.py · 读取数据集拆分，按种子洗牌并抽取，评测默认 test、最多 500 题、种子 42、每题一条轨迹及八次前测和后测作答。"
  - "[GH:eval] https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/eval.py 与 https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/utils/pedagogical_reward.py · 逐题汇总前后解题均值及评委拒绝比例，另测 Ped-RM 的微平均和宏平均。"
  - "[GH:evalmodels] https://github.com/eth-lre/PedagogicalRL/tree/82178e3b621af00bb8b98d278129d918e520b092/config/eval · TutorRL.yaml 和 TutorRL-think.yaml 指定两个发布模型，使用 Llama 模拟学生与 Gemma-3-27B 裁判。SocraticLM.yaml 指向 CogBase-USTC/SocraticLM。目录另含远程模型评测配置。"
  - "[GH:sft] https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/config/train_sft/7b.yaml 与 https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/train_sft.py · 配置第 15 行字符串缺右引号，验证配置指向 test，训练入口直接对验证数据执行 map。训练支持 LoRA 开关并用 FlashAttention 2。"
  - "[GH:server] https://github.com/eth-lre/PedagogicalRL/blob/82178e3b621af00bb8b98d278129d918e520b092/vllm_server.py · FastAPI 监听 0.0.0.0，采样和奖励路由未见身份校验，记录轨迹至 W&B 的开关。src/inference_providers 目录有 Gemini 和 OpenRouter 客户端。"
  - "[GH:advisories] https://api.github.com/repos/eth-lre/PedagogicalRL/security-advisories · 2026-12-27 本仓库端点快照返回空数组，未执行依赖安全审计。"
  - "[Paper:PedagogicalRL] https://aclanthology.org/2025.emnlp-main.15/ · EMNLP 2025，§4–6、表 1–3、附录 A.1–A.2、Limitations 与 Ethics Statement。合成学生、GRPO 奖励、域内测试口径、跨模型判分、硬件记录和代码许可声明。"
  - "[HF:datasets] https://huggingface.co/datasets/rd211/Big-Math-RL-Verified-Filtered 与 https://huggingface.co/datasets/rd211/Pedagogical-SFT · 公开数据卡前置元数据。前者列 train 10000、test 500、all_test 1945，后者只列 train，两张卡均未声明 license 字段。"
  - "[HF:models] https://huggingface.co/eth-nlped/TutorRL-7B、https://huggingface.co/eth-nlped/TutorRL-7B-think 与 https://huggingface.co/eth-nlped/Qwen2.5-1.5B-pedagogical-rewardmodel · 两张 TutorRL 卡标 Apache-2.0，license_link 指向固定 GitHub 树中缺失的 LICENSE 路径。Ped-RM 卡标 CC-BY-4.0。"
  - "[GH:comparison] https://github.com/Ljyustc/SocraticLM/blob/824eee381ca623162ecbb379c05abae433f28511/README.md · 公开 SocraTeach、ChatGLM3-6B 微调及离线评测，另链接 Qwen 版。"
---

# PedagogicalRL

> 用多轮模拟课堂和对话级奖励训练数学导师。
>
> **状态**: `active` · **总分** 2.5/5 · **推荐度** 3/5 · 固定提交静态审阅

## 一句话总结

用模拟学生训练数学导师。

## 总体评价

研究配方让导师与冻结的模拟学生在线生成多轮轨迹，由裁判检查泄题和教学行为，再按学生对当前题目的复答结果评分。仓库提供 RL、SFT 基线和评测入口。模拟学生的前后测反映固定模型在有无对话上下文时的同题作答表现，真实学生学习结果、延迟保持和迁移仍待验证。本次未执行训练、服务、推理或评测，未下载模型与数据 [GH:readme][GH:classroom][Paper:PedagogicalRL]。

论文表 2 以 500 道留出的 BigMath 题、Llama-3.1-8B-Instruct 模拟学生及 Gemma-3-27B 裁判评估。作者的软惩罚 λ=0.75 方案报告前后解题率差为 25.3 个百分点，泄题指标为 10.6%。带规划标签的硬惩罚 λ=1.0 方案报告 20.5 个百分点和 6.9%。表 3 的推理成绩来自 MMLU、GSM8K 与 MATH500 的指定 few-shot 设置。这些数字的适用范围是论文的题集、模型、提示与评分协议 [Paper:PedagogicalRL]。

## 推荐度：3/5

面向能运维多卡 CUDA 环境的研究者，可用公开数学题试验对话级奖励。采用前需固定数据和权重版本，先确认标注规则、判分失败路径与许可范围。仓库目前以 README 和论文声明代码许可，分发数据和模型时需逐项核对 [GH:readme][GH:classroom][GH:env][GH:tree][HF:datasets][HF:models]。

## 优势

1. 轨迹中区分师生轮次、裁判结论、学生重答和奖励分量。GRPO 按同题的多条轨迹比较，损失应用导师 token 掩码 [GH:classroom][GH:grpo]。
2. 评测分别输出有无导师时的解题率、裁判拒绝比例和逐轮教学评分。论文用不同家族的模型作训练裁判与留出集裁判，为判断结果对裁判的依赖提供线索 [GH:eval][GH:evalmodels][Paper:PedagogicalRL]。

## 劣势

1. 默认答案判分在 `boxed` 提取后做字符串匹配，等值异写可能计为错误。裁判 JSON 重试用尽时补 `OK`，格式失败可能压低统计中的拒绝比例 [GH:answer][GH:classroom][GH:eval]。
2. SFT 示例配置有缺失闭合引号的字段，且请求数据卡未列出的 `test` 拆分。验证数据缺失时，训练入口仍直接调用 `.map`。两处均待处理后实跑验证 [GH:sft][GH:data][HF:datasets]。

## 适合什么场景

- 在离线数学题上对比不同 λ、裁判规则或模拟学生设置，记录泄题率、同题复答率和生成成本 [GH:rlconfig][GH:classroom][GH:eval]。

## 不适合什么场景

- 直接接入真实学生数据、跟踪跨课掌握情况，或用模拟学生的同题增益评定实际课程成效 [GH:tree][GH:classroom][Paper:PedagogicalRL]。

## 与类似项目对比

| 项目 | 定位 | 相对本项目 |
|---|---|---|
| SocraticLM | 基于合成教学对话的导师监督微调配方 | SocraticLM 的 GitHub 路径训练 ChatGLM 预测下一轮导师回复。PedagogicalRL 以当前导师策略在线采样完整轨迹并赋予奖励 [GH:comparison][GH:readme][GH:grpo] |

按 `education-resourses/education-models-training` 做定位级对比，本表未按同一 10 维度重审，也未用统一条件实跑。论文基线配套的 `SocraticLM.yaml` 指向 CogBase 的 Qwen 版，版本边界需在引用比较结果时保留 [GH:evalmodels][GH:comparison][Paper:PedagogicalRL]。

## 它能做什么

能力 3/5。课堂状态机从单题出发，可由导师发问或由学生先给解题尝试，生成到终止标记或达到轮数、长度限制。裁判以提示词读取对话并返回 JSON 结论。标签规划可从学生可见内容中剥离。裁判、复答模型和可选的 API 推理是训练或评测编排的一部分。固定提交未见导师外部工具执行协议。当前对话历史和本次批次轨迹承载实验状态，仓库未见真实学生档案或跨会话学习状态 [GH:classroom][GH:rlconfig][GH:server][GH:tree]。

| 复现环节 | 固定提交中的实现及边界 |
|---|---|
| 数据划分 | 默认从 `rd211/Big-Math-RL-Verified-Filtered` 读取 train 和 test，分别对应公开卡的 10,000 与 500 题。加载器用种子 42 洗牌，评测上限 500，默认每题一条对话。题源版本及题目清单仍需保存，采样推理的逐次一致性未经验证 [GH:rlconfig][GH:data][HF:datasets] |
| Rollout 奖励 | 7B 示例为每批 16 题、每题 8 条轨迹。默认 `Answer` 奖励以学生读取对话后 8 次采样的正确比例为基础。每条裁判规则默认请求 2 次判定，任一 `REJECT` 标记失败。软模式继续复答并减 λ。硬模式可提前结束，由解题奖励分量返回 −λ。训练再相加思考标签、终止标记和长度项，组内相对优势只用于导师损失 [GH:rlconfig][GH:classroom][GH:answer][GH:grpo] |
| 评测指标 | 默认在无导师条件及对话后各采样 8 次作答，逐题汇总前后解题率及其差值。泄题和偏离教学原则各自按每条轨迹的裁判拒绝比例再汇总。另有独立的 Ped-RM 对导师发言打分，以对话宏平均和发言微平均汇总。论文将此 Ped-RM 用于评估 [GH:data][GH:eval][GH:classroom][Paper:PedagogicalRL] |

## 运行环境与资源占用

| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 多轮 GRPO 训练 | 未核实 | 未核实，权重同步涉及 CPU 内存 | 未核实，含模型与检查点 | ZeRO-3 示例单机 4 GPU。论文附录 A.1 报告实验使用 4 张 A100 80 GB，每次约 48 小时 [GH:env][GH:rlconfig][GH:technical][Paper:PedagogicalRL] |
| 配置化评测 | 未核实 | 未核实 | 未核实 | 本地评测按配置加载导师、学生、裁判及可选 Ped-RM。每实例 1 卡是部分 YAML 配置值，整条链路最低显存未测 [GH:evalmodels][GH:data][GH:eval] |

资源效率 2/5。Python 3.11 配合 PyTorch、vLLM 0.8.3、FlashAttention、Accelerate 和 DeepSpeed。批量生成与权重装卸用于控制显存。技术说明记录张量并行度为 4 时共享内存加载有问题，可调低并行度或改用磁盘同步。实测吞吐、主机内存、最低显存和多节点稳定性未知，未核实官方 Docker 镜像 [GH:readme][GH:env][GH:technical][GH:tree]。

## 上手体验

2/5。README 提供 SFT、RL 和评测入口。RL 启动器依赖先拉起本地 vLLM，再开始训练，健康检查循环没有超时。模型、数据、权重缓存、API 与默认开启的 W&B 需要提前配置，SFT 示例还需修正配置和验证集来源 [GH:readme][GH:launch][GH:rlconfig][GH:sft][HF:datasets]。

## 代码质量

3/5。训练器、数据加载、模板、评测和推理服务分文件。核心状态管理与批处理集中在 `classroom.py`，失败处理和奖励计算需合读实现。示例配置与数据卡存在差异，固定提交未见 CI 或测试目录，本次未执行测试 [GH:tree][GH:classroom][GH:sft][HF:datasets]。

## 可扩展性

3/5。Hydra 配置可替换导师、学生、裁判、提示模板和惩罚强度。答案评分、裁判状态和奖励函数有明确入口，接入新的答案验证器或跨题学习信号仍需改代码 [GH:rlconfig][GH:classroom][GH:answer][GH:grpo]。

## 文档质量

3/5。README 说明主要运行入口，`technical.md` 说明模型同步和已知问题。硬惩罚参数在 7B YAML 的注释与 README 和代码的含义不一致，`ignore_rejected_judge=false` 按实现会提前结束失败轨迹。完整复现仍需核对源码和外部依赖版本 [GH:readme][GH:technical][GH:rlconfig][GH:classroom][GH:env]。

## 社区与成熟度

| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 2/5 | 快照为 57 stars、13 forks、开放 issue 为零。可见的两条 PR 已关闭，其中 #1 合并，后续社区回应情况待核实 [GH:metadata][GH:pulls] |
| 成熟度 | 2/5 | GitHub 未归档，主分支最新提交为 2025-12-11，2026-01-19 有一条未合并即关闭的 PR。Releases API 为空，训练及 API 兼容性承诺待核实 [GH:metadata][GH:pulls] |

## 安全与风险

2/5。RL 用 FastAPI 接收题目、答案并提供奖励接口，服务监听 `0.0.0.0`，路由未见身份校验。训练启用远程模型代码信任，默认 W&B 设置可记录完整对话表，部分评测可发往远程推理服务。适合在隔离网络用公开题运行，真实学生数据需要独立的权限和隐私流程。快照的仓库 GHSA 端点为空，依赖安全未审计 [GH:server][GH:grpo][GH:rlconfig][GH:evalmodels][GH:advisories]。

README 和论文声明代码为 CC BY 4.0，固定树缺独立许可文件，GitHub 许可元数据为空。两张 TutorRL 权重卡标 Apache-2.0，所指 GitHub 许可文件未见，Ped-RM 卡单独标 CC BY 4.0。论文说明原始 BigMath 的 MIT 许可，公开过滤版和 SFT 数据卡均未声明许可证字段。可分发范围需要按代码、训练数据、基座和衍生权重逐项确认 [GH:tree][GH:metadata][GH:readme][Paper:PedagogicalRL][HF:datasets][HF:models]。

## 学习价值

可把同题的对话轨迹、学生复答、裁判信号和格式奖励逐项记录，观察奖励重设是否让模型钻空子。单独加上延迟迁移题和真实参与者研究后，才能检验另一个层面的学习问题 [GH:classroom][GH:grpo][Paper:PedagogicalRL]。
