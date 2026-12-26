---
title: "Manim"
created: 2026-12-27
updated: 2026-12-27
type: repository-analysis
repo_url: "https://github.com/ManimCommunity/manim"
category: "education-resourses/interactive-teaching-tools"
tags: ["math-visualization", "animation-engine", "teaching-content"]
previous_repo: ""
successor: ""
primary_language: "Python"
license: "MIT"
stars: 44962
forks: 3743
last_checked: 2026-12-27
last_verified: 2026-12-27
evidence: "GitHub API 快照与固定提交树、源码、文档静态审阅"
archived_reason: ""
docker_support: true
gpu_required: false
estimated_cpu: "未测，随场景和渲染配置变化"
estimated_memory: "未测，随对象、帧尺寸和编码并发变化"
estimated_storage: "未测，随视频分段、输出和排版缓存变化"
status: active
ratings:
  capability: 4
  usability: 3
  performance: 3
  code_quality: 4
  documentation: 5
  community: 4
  maturity: 3
  extensibility: 4
  security: 3
  recommendation: 4
overall_score: 3.7
sources:
  - "[GH:meta] https://api.github.com/repos/ManimCommunity/manim · 2026-12-27 快照。公开、未归档、Python、MIT、44962 stars、3743 forks，open_issues_count 为 260，包含开放 PR。固定 main 提交 7c11535be64c452971bb05706e64eaa3f23dde8f，2026-12-26。"
  - "[GH:readme] https://github.com/ManimCommunity/manim/blob/7c11535be64c452971bb05706e64eaa3f23dde8f/README.md · 社区版源自 3b1b/manim，安装版本区分、Scene 示例、CLI、Jupyter、贡献与社区入口。"
  - "[GH:scenes] https://github.com/ManimCommunity/manim/tree/7c11535be64c452971bb05706e64eaa3f23dde8f/docs/source/tutorials · quickstart.rst、building_blocks.rst、output_and_config.rst 覆盖对象、场景、动画、质量、分段编码和结果文件。另见同提交 docs/source/reference.rst 的 API 索引。"
  - "[GH:render] https://github.com/ManimCommunity/manim/tree/7c11535be64c452971bb05706e64eaa3f23dde8f/manim · cli/render/commands.py、utils/module_ops.py、scene/scene.py、renderer/cairo 与 renderer/opengl、_config/default.cfg、scene/scene_file_writer.py 分别涉及加载 Python 模块、场景、渲染后端、默认 Cairo、分段缓存和 PyAV 编码。"
  - "[GH:tex] https://github.com/ManimCommunity/manim/blob/7c11535be64c452971bb05706e64eaa3f23dde8f/manim/utils/tex_file_writing.py · MathTex 入口见同提交 manim/mobject/text/tex_mobject.py。TeX 编译及 dvisvgm 转 SVG 为排版流程。"
  - "[GH:install] https://github.com/ManimCommunity/manim/blob/7c11535be64c452971bb05706e64eaa3f23dde8f/docs/source/installation/uv.md · 按平台安装、缺轮子时的原生库、可选 LaTeX。固定提交 pyproject.toml 声明 0.22.1、Python 3.11+、av、manimpango、pycairo 和 moderngl。"
  - "[GH:docker] https://github.com/ManimCommunity/manim/blob/7c11535be64c452971bb05706e64eaa3f23dde8f/docs/source/installation/docker.rst · 官方用户镜像 https://hub.docker.com/r/manimcommunity/manim 。同提交 docker/Dockerfile、docker/readme.md 和 .github/workflows/publish-docker.yml 给出镜像构建、双架构发布与渲染验证配置。镜像含最小 TeX Live，未自带 ctex 和 ffmpeg CLI。"
  - "[GH:plugins] https://github.com/ManimCommunity/manim/blob/7c11535be64c452971bb05706e64eaa3f23dde8f/docs/source/plugins.rst · Python 插件声明入口组 manim.plugins，按配置启用，文档提示接口仍在演进。"
  - "[GH:testing] https://github.com/ManimCommunity/manim/blob/7c11535be64c452971bb05706e64eaa3f23dde8f/docs/source/contributing/testing.rst · pytest、图形对照测试及 Cairo 和 OpenGL 测试条件。对照同提交 .github/workflows/ci.yml 的 Windows、macOS、Linux 矩阵和 pyproject.toml 的测试配置。"
  - "[GH:releases] https://github.com/ManimCommunity/manim/releases · 2026-12-27 样本含预发布 v0.30.0a1（2026-11-22）及正式 v0.22.1（2026-10-27）、v0.22.0（2026-10-08）。固定提交 docs/source/changelog/0.22.0-changelog.md 列明场景生命周期和输出选项的不兼容变动。"
  - "[GH:community] https://github.com/ManimCommunity/manim/blob/7c11535be64c452971bb05706e64eaa3f23dde8f/CONTRIBUTING.md · 同提交具备 CODE_OF_CONDUCT.md。2026-12-27 PR 样本含开放的文字渲染修复 https://github.com/ManimCommunity/manim/pull/5272 、分组兼容性 https://github.com/ManimCommunity/manim/pull/5273 和箭头尺寸 https://github.com/ManimCommunity/manim/pull/5274 。未统计处理时效。"
  - "[GH:license] https://github.com/ManimCommunity/manim/blob/7c11535be64c452971bb05706e64eaa3f23dde8f/LICENSE · 3Blue1Brown LLC 的 MIT 许可，社区开发者的 MIT 声明见同提交 LICENSE.community。项目构建清单列出两个许可文件。"
  - "[GH:advisories] https://github.com/ManimCommunity/manim/security/advisories · 2026-12-27 仓库 Security Advisories API 样本为空数组。"
  - "[GH:peers] https://github.com/linjiejim/ohmwork/blob/e0c4e432713b6b37bc264dd6bccaef478af72651/README.md 与 https://github.com/HarleyCoops/Math-To-Manim/blob/f731e3b82235fcd8d08ca0634231352e8e8887f6/README.md · 仅供网页实验课与模型辅助制片的定位对比。"
---

# Manim

> 用 Python 编写数学演示场景，按设定的时间线渲染画面与影片。
>
> **状态**: `active` · **总分** 3.7/5 · **推荐度** 4/5 · 固定提交静态审阅

## 一句话总结

程序化数学动画渲染。

## 总体评价

作者在 `Scene` 里建立几何与文字对象，用 `play` 等调用控制动画和节奏，选择 Cairo 或 OpenGL 后端进行渲染。影片放映后，学习者面对的是作者安排的时间线。答疑、练习与反馈须用课程应用另行实现。本次仅审阅固定提交，未安装或执行场景，也未拉取镜像或样片 [GH:readme][GH:scenes][GH:render][GH:docker]。

## 推荐度：4/5

具备 Python 基础、需要精确讲解过程的教师和视频作者，可先固定社区版正式发行版，用低画质样片核对符号、节奏和字体，复核教材内容后再交付。既有脚本应比对场景接口和渲染配置的版本变更 [GH:scenes][GH:install][GH:releases]。

## 优势

1. 程序化对象与动画让作者明确控制坐标、变换、公式布局和时间线，可复用场景组件与配置 [GH:scenes][GH:render]。
2. 提供 CLI、Jupyter 入口和社区维护的 Docker 镜像。教程与 API 文档能从首个场景延伸到配置和组件 [GH:readme][GH:docker][GH:scenes]。

## 劣势

1. 首次配置需处理 Python、原生依赖与字体，公式排版另有 TeX 和模板要求 [GH:install][GH:tex][GH:docker]。
2. 渲染器、字体和版本影响复现。v0.22.0 更新过输出规则与场景生命周期，已有脚本需复查 [GH:install][GH:releases]。

## 适合什么场景

- 录制几何变换、坐标图或公式推导讲解。将定义、图示与过渡拆成可复用的 Python 场景 [GH:readme][GH:scenes]。

## 不适合什么场景

- 需要根据学生答案追问、评阅证明或保存学习轨迹的完整导师系统。课程作者需另外实现这些学习交互 [GH:readme][GH:scenes]。

## 与类似项目对比

| 项目 | 定位 | 相对本项目 |
|---|---|---|
| Math-To-Manim | 模型辅助教学影片创作 | 自然语言材料经过规划和代码生成，再调用 Manim 渲染。Manim 自身入口接收场景脚本 [GH:peers][GH:readme] |
| ohmwork | 浏览器电子课和交互实验 | 学员在网页上变更输入以探索读数。Manim 动画由作者控制时间线和输出 [GH:peers][GH:scenes] |

在 `education-resourses/interactive-teaching-tools` 范围内比较相邻工作环节。比较表仅说明定位，未作同口径的十维对照测试 [GH:peers]。

## 它能做什么

能力 4/5。作者可定义二维或三维场景，设定对象、动画、相机和时序，并指定场景、画质和输出形式。CLI 导入 Python 场景模块，执行场景并按配置生成视频或静帧等产物。`MathTex` 将 TeX 表达式编译后转成 SVG。可排出完整公式只说明字形和排版可交付，公式条件、推导步骤和图示对应关系由作者逐项核查 [GH:scenes][GH:render][GH:tex]。

## 运行环境与资源占用

| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 本地 Cairo 渲染 | 未测 | 未测 | 未测 | Python 3.11+。部分平台缺轮子时要配 Cairo、Pango 等开发库。分段、文本和 TeX 有各自缓存 [GH:install][GH:render][GH:scenes] |
| OpenGL 或 Docker | 未测 | 未测 | 未测 | OpenGL 需要适配的图形上下文，Cairo 默认路径无独立 GPU 要求。社区镜像记录无头 OpenGL 条件 [GH:render][GH:docker] |

资源效率 3/5。分段缓存可以复用，编码队列有配置上限，耗时和磁盘占用随分辨率、帧率及场景变化。该提交的常规编码路径为 PyAV。使用 `MathTex` 需安装适配的 TeX 工具链，社区镜像内置最小 TeX Live，中文公式模板所需的 `ctex` 需另加。未测镜像、性能和平台兼容性 [GH:render][GH:scenes][GH:tex][GH:install][GH:docker]。

## 上手体验

3/5。方形变圆示例与低画质预览提供短反馈路径。作者仍须选对社区版环境、理解 `Mobject`、`Animation`、`Scene`，再检查字体和 TeX 配置。Jupyter 可用于逐个试验场景 [GH:readme][GH:scenes][GH:install]。

## 代码质量

4/5。渲染器、场景对象、文件写入和文字排版有明确边界。仓库含图形对照、单元测试和多平台 CI 配置。图形对照面向预期画面。本次没有执行测试，实际通过率和后端一致性待核实 [GH:render][GH:tex][GH:testing][GH:community]。

## 可扩展性

4/5。可扩展 `Scene` 和动画对象，通过 Python 入口组发现插件，并按配置加载。插件机制仍在演进，跨版本复用应核对公开 API 和版本说明 [GH:scenes][GH:plugins][GH:releases]。

## 文档质量

5/5。快速入门、对象与场景教程、配置与输出指南、按系统区分的安装、插件说明及 API 索引形成完整导航。Docker 文档明确给出预览限制和 TeX 缺包处理 [GH:scenes][GH:install][GH:plugins][GH:docker]。

## 社区与成熟度

| 维度 | 评分 | 说明 |
|---|---|---|
| 社区活跃度 | 4/5 | 2026-12-27 快照为 44962 stars、3743 forks，有贡献指南、讨论入口和近期开放 PR。REST 的 260 为开放条目合计，含 PR，处理时效未统计 [GH:meta][GH:readme][GH:community] |
| 成熟度 | 3/5 | 样本中的正式版 v0.22.1 与预发布 v0.30.0a1 分别可见。v0.22.0 有兼容变更说明，开放 PR 样本涉及 RTL 文字、分组兼容和箭头尺寸，课程项目宜锁定版本 [GH:releases][GH:community] |

## 安全与风险

3/5。Manim 导入并执行场景 Python，可加载插件，TeX 分支调用外部编译与转换程序。审阅第三方场景后再运行，容器只挂载必需的文件。源码的两份 MIT 声明均应随相应分发保留，所用字体、素材和成片权利按各自来源处理。本次快照查询未见已发布仓库 GHSA，未审计依赖 [GH:render][GH:tex][GH:plugins][GH:docker][GH:license][GH:advisories]。

## 学习价值

可跟踪一个几何变换从对象、动画时序到渲染帧和分段缓存的过程。结合图形对照测试设计版式回归检查，并用独立教材或算例审核内容 [GH:scenes][GH:render][GH:testing]。
