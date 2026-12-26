---
title: "MuduoLLM"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/ERC-ITEA/MuduoLLM"
category: "education-resourses/education-models-training"
tags: ["k-12", "education-llm", "curriculum-alignment"]
previous_repo: ""
successor: ""
primary_language: "未识别"
license: "NOASSERTION"
stars: 85
forks: 4
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API + pinned tree and README + public Hugging Face metadata and configs, static only"
archived_reason: ""
docker_support: false
gpu_required: null
estimated_cpu: "未核实，CPU 推理可用性未验证"
estimated_memory: "主机内存和显存未实测"
estimated_storage: "公开权重分片约 27.51 GiB，另需分词器和运行环境"
status: active
ratings:
  capability: 2
  usability: 2
  performance: 2
  code_quality: 1
  documentation: 3
  community: 1
  maturity: 2
  extensibility: 2
  security: 2
  recommendation: 2
overall_score: 1.9
sources:
  - "[GH:metadata] https://api.github.com/repos/ERC-ITEA/MuduoLLM · 2026-12-27 提供的快照。85 stars、4 forks、未归档、语言和许可证字段为 null。main 固定提交 78aa7687ccd0b902501e21d4feca333e1eb28d95，提交时间 2025-10-14。"
  - "[GH:activity] https://github.com/ERC-ITEA/MuduoLLM/issues/1 · 提供的快照有 1 个开放 issue、0 个 PR、0 个 GitHub Release。开放帖「训练数据」在 2026-08-27 有更新，快照记录 0 条评论。"
  - "[GH:tree] https://github.com/ERC-ITEA/MuduoLLM/tree/78aa7687ccd0b902501e21d4feca333e1eb28d95 · 固定 Git tree 可见 README、示例与评测图片、路线图及标志。无独立 LICENSE、训练脚本、评测脚本、数据、模型、测试或 Docker 交付。仅核对图片文件名。"
  - "[GH:readme] https://github.com/ERC-ITEA/MuduoLLM/blob/78aa7687ccd0b902501e21d4feca333e1eb28d95/README.md · §2.2–2.3 有 14B 基座、约 1TB 数据、继续预训练、SFT、DPO 及作者报告的训练环境。§3 有示例和作者评测表。§4 有 Python 3.10、Transformers ≥4.37.0、推理片段和三类场景提示词。许可章节声明 Apache 2.0 并称仅供研究。"
  - "[HF:weights] https://huggingface.co/api/models/ERC-ITEA/MuduoLLM/tree/9f3db926728b5b7fb69784291c3c0c29a63b343a · 2026-12-27 模型 API 显示 public、ungated。固定文件树列出 6 个 LFS safetensors 分片、匹配的索引、分词器和 mergekit 配置。按分片元数据相加约 27.51 GiB。六个分片的匿名 HEAD 均返回 302 和匹配的 x-linked-size，未跟随重定向或下载分片。"
  - "[HF:card] https://huggingface.co/ERC-ITEA/MuduoLLM/blob/9f3db926728b5b7fb69784291c3c0c29a63b343a/README.md · 卡片标注 Apache-2.0、Qwen/Qwen2.5-14B-Instruct 基座和中英文本生成。许可证段还写明研究用途。卡片使用完整 Hub ID。"
  - "[HF:config] https://huggingface.co/ERC-ITEA/MuduoLLM/blob/9f3db926728b5b7fb69784291c3c0c29a63b343a/config.json · Qwen2ForCausalLM、bfloat16、Transformers 4.51.3 配置来源、max_position_embeddings 32768。同 revision 的 model.safetensors.index.json 和 mergekit_config.yml 记录 mergekit 0.1.2 和引用两个本地检查点的 SLERP 配置。"
  - "[HF:base] https://huggingface.co/Qwen/Qwen2.5-14B-Instruct/tree/cf98f3b3bbb457ad9e2bb7baf9a0125b6b88caa8 · 上游模型 API 标注 Apache-2.0，文件树列有 LICENSE。"
  - "[HF:data] https://huggingface.co/api/datasets?author=ERC-ITEA · 2026-12-27 组织公开数据集列表为空。候选同名 dataset API 返回 401，只记录匿名查询结果。"
  - "[Web:demo] https://smartedu-bnu.tal.com/ · 2026-12-27 HTTP 200，页面标题为「师承万象大模型」。仅核验 HTML 入口。"
  - "[GH:advisories] https://github.com/ERC-ITEA/MuduoLLM/security/advisories · 2026-12-27 提供的仓库 Security Advisories API 快照为空数组。"
  - "[Compare:educhat] https://github.com/ECNU-ICALK/EduChat/blob/fa30b6d5632c9364c67ba3ed726acfecc3f62eb7/README.md · 中英教育对话、作文反馈、启发式教学和情感支持。"
  - "[Compare:omni] https://github.com/haolpku/Omni-Edu/tree/0ab1c76e5f6504411d809ed628cb558021e42764 · 课程定位、K–12 解题和辅导模型，有 SFT、数据准备和评测 SDK 源码。"
---

# MuduoLLM

> 面向中国基础教育新课标的 14B 文本模型，公开权重可用于研究，GitHub 提供项目说明和示例。
>
> **状态**: `active` · **总分**: 1.9/5 · **推荐度**: 2/5 · 固定提交与公开模型元数据审阅

## 一句话总结

面向初中理科的教育模型。

## 总体评价

本次核对了 GitHub 提交、模型卡、文件清单和小型配置。Hugging Face 的索引引用六个分片，清单六个均在。GitHub 交付以文档和图片为主，公开平台入口可达，实际对话、推理和训练未经验证。约 1TB 语料及新课标知识体系的可下载制品未查到 [GH:tree][GH:readme][HF:weights][HF:config][HF:data][Web:demo]。

## 推荐度：2/5

面向具备本地模型部署条件、能组织学科复核的研究者，可把公开检查点用于新课标初中理科的受控实验。授权澄清、材料公开和端到端可复现性仍制约机构采用 [GH:readme][HF:card][HF:weights][HF:data]。

## 优势

1. 公开清单包含匹配索引的六个 safetensors 分片、模型配置和分词器，可据此规划权重评估 [HF:weights][HF:config]。
2. 作者将知识点、题型、题目与解析准确性、素养导向分别列入出题评测，并给出具体的提示词 [GH:readme]。

## 劣势

1. GitHub 缺少训练与评分实现。Hub 的合并配置引用无法从发布物取得的本地检查点，约 1TB 语料也缺少可核实的公开位置 [GH:tree][GH:readme][HF:config][HF:data]。
2. 作者表格里出题解析准确性为 83.67、教案内容准确性为 79.48，属于该项目自报的各项得分。仓库未交付试题、样本级评分或评测脚本以支持复算或判断迁移效果 [GH:readme][GH:tree]。

## 适合什么场景

- 成人研究者用经过审校的非敏感样本，比较初中数理化追问、出题或教案草稿的约束遵守情况 [GH:readme][HF:card]。

## 不适合什么场景

- 复现原训练、自动批阅正式考核或直接对学生发布生成试题和答案 [GH:tree][GH:readme][HF:data]。

## 与类似项目对比

| 项目 | 定位 | 相对本项目 |
|---|---|---|
| EduChat | 中英教育对话、写作反馈和情感支持 | EduChat 的组织单位是对话技能。MuduoLLM 围绕中国新课标和初中理科任务 [Compare:educhat][GH:readme] |
| Omni-Edu | K–12 课程定位、图文解题和教学辅导 | Omni-Edu 附数据准备、SFT 和评测工具。MuduoLLM 的可用核心制品是文本检查点与提示词 [Compare:omni][HF:weights][GH:readme] |

表格仅比较同分类候选的定位，未做同条件评测。

## 它能做什么

2/5。文档的 Transformers 片段解析生成的文本。出题提示要求输出 `<题目>`、`<解析>`、`<答案>` 三段并避免依赖图片的题目。答疑用逐轮追问和最终揭晓的提示约束，教案要求输出文本草稿。这些约束由模型执行，仓库未交付格式校验、学生知识状态管理或自动保障正确性的应用代码 [GH:readme][GH:tree][HF:card]。

## 运行环境与资源占用

| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| Hub 权重推理 | 未核实 | 未核实 | 分片约 27.51 GiB | 配置为 BF16，样例使用 `torch_dtype="auto"` 和 `device_map="auto"`，显存另受缓存及上下文影响 [HF:config][HF:weights][HF:card] |
| 作者训练环境 | 未核实 | 32 张 A800 80 GB | 原始语料约 1 TB，作者自报 | 4 台服务器、BF16 混合精度、约 10 天为作者描述 [GH:readme] |

资源效率暂评 2/5。14B BF16 的分片占用对本地试用有实质门槛。`gpu_required: null` 表示推理的 GPU 前置条件未知。CPU 可用性、量化、吞吐、最低显存和官方 Docker 镜像均待核实。模型配置中的 4.51.3 为保存版本，README 的 4.37.0 下限未实测 [HF:config][HF:card][GH:readme][GH:tree]。

## 上手体验

2/5。GitHub 示例变量为 `MuduoLLM`，与下载目录不同。Hub 模型卡给出完整 ID。使用者仍需安装 PyTorch、Transformers 及自动放置所需依赖，查明实际设备和加载精度。在线公测页的服务功能和准入未核实 [GH:readme][HF:card][Web:demo]。

## 代码质量

1/5。评分范围是公开实现的可审查程度。GitHub 只有 README 代码片段可读。Hub 另有合并和模型配置，未见可维护的训练、服务和评测工程或测试 [GH:tree][HF:weights][HF:config]。

## 可扩展性

2/5。Transformers 检查点和提示词可作为应用接入面。复现作者模型合并需要配置里的原始检查点，课堂管理和反馈评测需另行实现 [GH:tree][GH:readme][HF:config]。

## 文档质量

3/5。README 写明训练方法、模型任务、提示词和分项结果，Hub 卡补足完整加载 ID。训练到发布权重的可复现说明、数据字典、评测协议和部署验证仍欠缺 [GH:readme][GH:tree][HF:card][HF:data]。

## 社区与成熟度

| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 1/5 | 快照为 85 stars、4 forks，公开的训练数据询问未见回复，0 个 PR [GH:metadata][GH:activity] |
| 成熟度 | 2/5 | GitHub 最新固定提交在 2025-10-14，快照无 Release。公开检查点仍有可访问清单，未见兼容性承诺或维护节奏 [GH:metadata][GH:activity][HF:weights] |

## 安全与风险

2/5。GitHub README 和模型卡均声明 Apache-2.0，另写仅供研究。GitHub 无独立 LICENSE 文件，API 许可证字段为空。上游 Qwen2.5-14B-Instruct 明示 Apache-2.0。checkpoint 的商业再用条款需向发布方核实，训练数据未查到公开制品和适用授权。课堂输入应脱敏，尤其要对生成答案、实验方案及学生反馈进行人工检查。本次仓库 GHSA 查询未见已发布公告，依赖与公测平台隐私处理未审计 [GH:tree][GH:readme][GH:metadata][HF:card][HF:base][HF:data][GH:advisories][Web:demo]。

## 学习价值

适合研究如何把知识点、年段、输出格式与辅导结束条件写入任务提示，并区分出题匹配度、解答准确性和引导质量。配置可用于了解作者公开的合并参数 [GH:readme][HF:config]。
