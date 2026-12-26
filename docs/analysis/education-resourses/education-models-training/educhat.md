---
title: "EduChat"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/ECNU-ICALK/EduChat"
category: "education-resourses/education-models-training"
tags: ["education-llm", "socratic-tutoring", "essay-feedback"]
previous_repo: ""
successor: ""
primary_language: "Jupyter Notebook"
license: "NOASSERTION"
stars: 974
forks: 111
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API + pinned source review + public Hugging Face file metadata and paper, static only"
archived_reason: ""
docker_support: false
gpu_required: null
estimated_cpu: "未核实，旧版文档提及 CPU，所示推理实现使用 CUDA"
estimated_memory: "显存与主机内存未实测，旧 7B FP16 约 15 GB 显存为作者描述"
estimated_storage: "R1 8B/32B 的 safetensors 分片约 15.26/61.02 GiB，来自公开文件元数据"
status: active
ratings:
  capability: 3
  usability: 2
  performance: 2
  code_quality: 2
  documentation: 3
  community: 2
  maturity: 2
  extensibility: 2
  security: 2
  recommendation: 2
overall_score: 2.2
sources:
  - "[GH:metadata] https://api.github.com/repos/ECNU-ICALK/EduChat · 2026-12-27 提供的快照。974 stars、111 forks、未归档、Jupyter Notebook、许可证字段为 null。main 固定提交 fa30b6d5632c9364c67ba3ed726acfecc3f62eb7（2025-07-18）。"
  - "[GH:activity] https://github.com/ECNU-ICALK/EduChat/issues · 提供的快照有 4 个开放 issue、2 个已关闭 PR，其中 #21 合并两个 Notebook，0 个 GitHub Release。#27 报告在线注册收不到验证码，#28 询问本地解码，#17 与 #18 申请心理相关数据。四帖在快照均为 0 条评论。"
  - "[GH:tree] https://github.com/ECNU-ICALK/EduChat/tree/fa30b6d5632c9364c67ba3ed726acfecc3f62eb7 · 固定 Git tree 含两个 Notebook、三个 demo 入口、清洗工具、差分权重合并脚本 decrypt.py 和图片。未见权重、原始训练语料、完整训练入口、MCP 服务实现、依赖锁、测试、CI 或 Docker 交付。"
  - "[GH:readme] https://github.com/ECNU-ICALK/EduChat/blob/fa30b6d5632c9364c67ba3ed726acfecc3f62eb7/README.md · 模型和数据发布清单、R1 场景提示、产品描述、旧 7B FP16 与 A100/A800/CPU 声明、旧 API 请求示例、事实错误和偏见限制，以及研究用途与禁止商业用途声明。"
  - "[GH:license] https://github.com/ECNU-ICALK/EduChat/tree/fa30b6d5632c9364c67ba3ed726acfecc3f62eb7/LICENSE · LICENSE.txt 为 Apache 2.0，DATA_LICENSE.txt 为 CC BY-NC 4.0，MODEL_LICENSE.txt 为 GNU AGPL v3。DISCLAIMER 明写项目代码、数据和模型仅供研究且禁止商业用途。"
  - "[GH:demo-r1] https://github.com/ECNU-ICALK/EduChat/blob/fa30b6d5632c9364c67ba3ed726acfecc3f62eb7/demo/educhat-r1_web_demo.py · 模型路径占位，device_map=auto，未显式设置 dtype，Gradio 使用 TextIteratorStreamer，解析 think 标签并显示思考过程与回复。入口绑定 0.0.0.0 且 share=True。"
  - "[GH:demo-legacy] https://github.com/ECNU-ICALK/EduChat/tree/fa30b6d5632c9364c67ba3ed726acfecc3f62eb7/demo · educhat_gradio.py 使用 Llama 类、half().cuda()，写 educhat_query_record.txt，share=True。educhat_api.py 提供 FastAPI /chat、vLLM 单卡配置与可选联网查询逻辑，trust_remote_code=True，返回 response、空 inner_thought、status、time。"
  - "[GH:clean] https://github.com/ECNU-ICALK/EduChat/tree/fa30b6d5632c9364c67ba3ed726acfecc3f62eb7/clean_tool · README、get_emb.py、main.py 和 main-gpu.py 描述对 JSONL 提取嵌入、分块去重，用 SentenceTransformers 的 all-MiniLM-L6-v2，CPU/GPU 版本写出 MIX_<名称>.jsonl。"
  - "[HF:new] https://huggingface.co/api/models?author=ecnu-icalk&search=educhat · 2026-12-27 逐一查模型 API。R1 8B（93b09d557d8597a0ec82a30a3972b209b21e2b3a）、32B（0635ecdd930d35b5ff24714042bcc6246b9cb731）分别列 4 与 14 个 safetensors 分片，约 15.26 与 61.02 GiB，config.json 均为 Qwen3ForCausalLM、bfloat16。2.0 7B/32B 也有权重分片。上述四条记录均为 public、ungated，未见单独许可卡片或 LICENSE 文件。R1 8B 第一分片的匿名 HEAD 返回 302 和 x-linked-size，未跟随重定向。"
  - "[HF:legacy] https://huggingface.co/api/models?author=ecnu-icalk&search=educhat · EduChat 1.0 Qwen1.5 14B（11cd45c6116a026781a0ab0176469649d425f8cf）仅列 .gitattributes，1.8B/32B 列 safetensors。13B Baichuan SFT（09478f6ea5ba883ba9662345d108f996c34e93c6）索引要求六个分片，清单只有第六个。README 留空的 Baichuan 基座版（f8baa8c74489884cfc153fc0dfcc4629597e26b6）列齐六个分片。旧 LLaMA 系列四个卡片标 AGPL-3.0，旧 SFT 7B 及 base 7B/13B 的卡说明为 delta，SFT 13B 的 Hub 文件清单指向外部网盘且不含权重。网盘可取性未核实。"
  - "[HF:base] https://huggingface.co/Qwen · 所核对的 Qwen3-8B/32B 与 Qwen2.5-7B/32B 公开模型卡标 Apache-2.0。Qwen1.5-14B/32B 自带 Tongyi Qianwen LICENSE AGREEMENT，1.8B 自带 Tongyi Qianwen RESEARCH LICENSE AGREEMENT。Baichuan-13B-Base 官方卡为 Community License。旧 LLaMA delta 卡要求另取相应 LLaMA 原始权重。"
  - "[HF:data] https://huggingface.co/datasets/ecnu-icalk/educhat-sft-002-data-osm/tree/289618b953588bbd1b2a6e217cdd2c53e9cbcf49 · public、ungated，卡标 CC BY-NC 4.0，列 MIX_BELLE.jsonl、MIX_EN.jsonl、MIX_ZH-Others.jsonl。README 称约 400 万条。未核实这是 R1 的训练输入，公开组织列表中无单独发布的 R1 训练集。"
  - "[Paper] https://arxiv.org/html/2308.02773 · 早期 EduChat 论文描述教育对话、检索和教学提示，作者报告 C-Eval 平均 40.7，接入检索后 49.3。细分教育任务主要展示案例。这组数字不适用于 R1。"
  - "[Web:demo] https://www.educhat.top/ · 2026-12-27 对 README 主站和无 www 域名的匿名请求均连接被拒，仅为本次访问结果。"
  - "[GH:advisories] https://github.com/ECNU-ICALK/EduChat/security/advisories · 2026-12-27 提供的仓库 Security Advisories API 快照为空数组。"
  - "[Compare:omni] https://github.com/haolpku/Omni-Edu/tree/0ab1c76e5f6504411d809ed628cb558021e42764 · K–12 课程定位、图文解题与辅导模型，附数据准备、训练和评测代码。"
  - "[Compare:muduo] https://github.com/ERC-ITEA/MuduoLLM/blob/78aa7687ccd0b902501e21d4feca333e1eb28d95/README.md · 中国新课标初中理科与出题、答疑、教案任务。"
---

# EduChat

> 面向中英教育对话研究，提供分场景提示、演示和多代公开权重，发布方声明仅供研究。
>
> **状态**: `active` · **总分**: 2.2/5 · **推荐度**: 2/5 · 固定提交与公开模型元数据审阅

## 一句话总结

教育对话模型及演示。

## 总体评价

GitHub 交付清洗、增量合并和推理演示，模型和混合数据实际托管在 Hugging Face。R1 与 2.0 均有权重文件清单，旧版部分链接缺分片或仅发布差分。README 同时介绍多款外围产品和 MCP 设想，固定 Git tree 未见它们的完整实现。本次静态核对，未运行推理、训练或测试，在线体验入口未连通 [GH:tree][GH:readme][HF:new][HF:legacy][HF:data][Web:demo]。

## 推荐度：2/5

面向有 GPU 资源、可用非敏感样本并能人工复核的教育模型研究者，可在厘清所选权重条款后评估 R1 的追问和作文反馈。发布方声明限研究用途，机构采购和商业分发前仍需书面澄清 [GH:readme][GH:license][HF:new]。

## 优势

1. R1 8B 和 32B 均列分片、索引、分词器及聊天模板，2.0 也有两个规模的分片 [HF:new]。
2. R1 演示按场景切换教学、教案、作文与支持性对话提示，CleanTool 提供嵌入去重的输入与产物约定 [GH:demo-r1][GH:clean]。

## 劣势

1. 1.0 的 Qwen1.5 14B 文件清单仅有 `.gitattributes`。Baichuan SFT 13B 的索引引用六个分片，Hub 只列一个。早期 LLaMA 权重路径还涉及原始基座及其条款 [HF:legacy][HF:base]。
2. 可查的约 400 万条混合数据缺少与 R1 训练的证据链。README 也记载事实性错误、偏见及多轮推理局限。完整复训和教学质量验证仍需补充资料 [GH:readme][GH:tree][HF:data]。

## 适合什么场景

- 用公开题目进行人工评分的小规模研究，审查提示泄露最终答案、追问质量和作文建议是否与原文相符 [GH:readme][GH:demo-r1]。
- 阅读早期教育对话的检索架构与指令数据去重设计 [Paper][GH:clean]。

## 不适合什么场景

- 给未成年人提供无人监督的心理疏导、正式评分、需要可靠事实与标准答案的辅导，或直接运行公开共享的 demo 处理真实学生信息 [GH:readme][GH:license][GH:demo-r1][GH:demo-legacy]。

## 与类似项目对比

| 项目 | 定位 | 相对本项目 |
|---|---|---|
| Omni-Edu | K–12 图文模型、数据准备与评测工具 | Omni-Edu 按课程定位、解题与辅导组织训练和测评，EduChat 按对话功能组织演示 [Compare:omni][GH:readme] |
| MuduoLLM | 中国新课标与初中理科文本任务 | MuduoLLM 聚焦课标解题、出题与教案。EduChat 还介绍写作反馈和情感支持场景 [Compare:muduo][GH:readme] |

表格仅比较同分类候选的定位，未做同条件评测。

## 它能做什么

3/5。R1 Gradio 入口构造多轮消息，按模式流式生成文本，解析生成内容中的 `<think>` 标记并可显示思考过程和回复。旧 `/chat` 脚本从请求消息构造历史并返回 `response`、空的 `inner_thought`、状态和时间。README 的另一个根路径样例含 `uid`，不可据此推定当前脚本提供该会话协议。CleanTool 输出去重后的 JSONL。教案和作文建议以生成文本交付，未见课堂工作流和评分校验 [GH:readme][GH:demo-r1][GH:demo-legacy][GH:clean][GH:tree]。

## 运行环境与资源占用

| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| R1 8B 或 32B Gradio | 未核实 | 显存未实测 | 分片约 15.26 或 61.02 GiB | Hub 配置是 BF16，脚本只设自动设备分配，实际推理 dtype 待测 [HF:new][GH:demo-r1] |
| 旧 LLaMA 7B 演示 | 文档提及 CPU | 作者示例称 FP16 约 15 GB 显存 | 另需原始权重和合并空间 | README 称可用 A100/A800，实际样例和旧 Gradio 使用 CUDA [GH:readme][GH:demo-legacy][HF:legacy] |
| CleanTool 去重 | 有 CPU 入口 | 未核实 | 随输入、嵌入及去重结果变化 | 也有 GPU 分块入口 [GH:clean] |

资源效率暂评 2/5。`gpu_required: null` 表示没有适用于各版本的统一结论。旧演示示例走 CUDA，CleanTool 有单独的 CPU 入口，R1 的 CPU 可用性及显存预算均待实测。未查到官方 Docker 镜像 [GH:tree][GH:readme][HF:new][GH:clean]。

## 上手体验

2/5。R1 脚本需要填写本地模型路径，配置支持 Qwen3 的 Transformers 和 Gradio。README 的 Python 3.8 及 Llama 示例来自较早工作流。旧 SFT 7B 卡说明需先合并差分，再加载。应按模型世代核对版本、聊天模板和权重清单 [GH:readme][GH:demo-r1][HF:new][HF:legacy]。

## 代码质量

2/5。清洗、API 和 Gradio 有独立入口，任务提示词与模型加载、历史处理及展示逻辑仍集中在示例脚本。固定树未见统一打包、测试、依赖锁或 CI [GH:tree][GH:clean][GH:demo-r1][GH:demo-legacy]。

## 可扩展性

2/5。可以改模板、生成参数和模型路径，也可接入现有 `/chat` 示例。更换后端或加入课程工具涉及修改代码。README 的 MCP 描述没有对应的服务实现可供本次核验 [GH:readme][GH:tree][GH:demo-r1][GH:demo-legacy]。

## 文档质量

3/5。发布列表、功能提示和部署示例较完整，旧例与 R1 并列会抬高版本核对成本。早期仓库请求样例与现有路由字段有差异，当前模型最低依赖、设备和显存未实测 [GH:readme][GH:demo-legacy][HF:new]。

## 社区与成熟度

| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 2/5 | 快照为 974 stars、111 forks。公开帖涉及注册、解码和语料无回复，曾合并 Notebook 贡献 [GH:metadata][GH:activity] |
| 成熟度 | 2/5 | Hub 多代权重仍有公开入口，GitHub 无 Release，固定提交停在 2025-07-18。在线状态和长期兼容性未核实 [GH:metadata][GH:activity][HF:new][Web:demo] |

## 安全与风险

2/5。GitHub API 无许可证字段，仓库分文件声明代码 Apache-2.0、数据 CC BY-NC 4.0、模型 AGPL v3，另有覆盖项目制品的研究与禁止商业用途声明。旧模型有 AGPL-3.0 卡片，R1 和 2.0 未见单独许可文本。所查 Qwen3、Qwen2.5 基座标 Apache-2.0，Qwen1.5、Baichuan 和旧 LLaMA 路径有各自条款。部署前需厘清这些声明的适用范围。R1 默认共享 Gradio 且可显示生成的思考段，旧页面把会话写入本地文件，旧 API 有联网逻辑且开启远程模型代码信任。未查到仓库已发布 GHSA，依赖和应用隐私未审计 [GH:metadata][GH:license][HF:new][HF:legacy][HF:base][HF:data][GH:demo-r1][GH:demo-legacy][GH:advisories]。

## 学习价值

可借旧版开放问答和 R1 场景提示研究检索证据、事实正确性、分层追问与反馈风格如何分别评审。早期论文作者报告 C-Eval 平均 40.7，加入检索后 49.3，适用于其早期设置。论文的教育功能案例不能替代 R1 的正确性和真实学习成效评估。本次未复现论文 [Paper][GH:readme][GH:demo-r1]。
