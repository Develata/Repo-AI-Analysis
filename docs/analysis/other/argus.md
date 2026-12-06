---
title: "Argus"
created: 2026-12-06
updated: 2026-12-06
type: repository-analysis
repo_url: "https://github.com/Ray-lea/Argus"
category: "other"
tags: [windows, desktop, system-monitor, process-manager, task-manager, rust, gpui]
primary_language: "Rust"
license: "AGPL-3.0-or-later"
stars: 5107
forks: 181
last_checked: 2026-12-06
last_verified: 2026-12-06
evidence: "GitHub 元数据、发布与 issue 抽样、固定版本文档及源代码静态检查；未在 Windows 运行或独立跑基准"
docker_support: false
gpu_required: false
estimated_cpu: "无独立实测门槛；前台动画与后台监控负载不同"
estimated_memory: "未独立测量；需区分工作集与私有提交量"
estimated_storage: "v0.7.0 安装包约 8–9 MiB，免安装 EXE 约 27–31 MiB；不含安装后文件和历史数据"
status: active
ratings:
  capability: 4
  usability: 4
  performance: 3
  code_quality: 4
  documentation: 4
  community: 3
  maturity: 2
  extensibility: 3
  security: 3
  recommendation: 3
overall_score: 3.3
sources:
  - "[GH:api] https://api.github.com/repos/Ray-lea/Argus — 2026-12-06（UTC+8）快照：5107 stars、181 forks，2026-10-12 创建，默认 main、未归档、主语言 Rust，API SPDX 为 AGPL-3.0；REST open_issues_count=59，gh repo view 的 GraphQL 拆为 53 个 open issues 和 6 个 open PRs。"
  - "[GH:release] https://github.com/Ray-lea/Argus/releases/tag/v0.7.0 — 截至检查日最新非预发布版本，2026-11-28 02:35 UTC 发布；tag 对应 0aad356306f78e9660ea738799cc97614b830255。x64/ARM64 安装包分别为 9296675/8310693 B，免安装 EXE 分别为 32303104/28719616 B；另有 SHA256SUMS.txt。发行说明记录 ARM64 暂无内核传感器、安装版应用内下载和安装（安装与更新需管理员权限）、免安装版只提示更新；并记录内存转储、附加已登记的即时调试器、列菜单变化及 160 Hz 设置页重绘测试。此前 v0.6.0 于 2026-11-23 发布。"
  - "[Docs:stable] https://github.com/Ray-lea/Argus/tree/v0.7.0 — README.md 和 docs/start/install.md 记录 Windows 10 22H2（19045）/11、x64/ARM64、DirectX 11 与安装校验；tag 文件树、README、安装与构建文档未发现官方 Docker 用法；docs/guide/settings/kernel-sensors.md 记录可选 PawnIO 驱动、需先有特权服务、内核传感器默认关闭；docs/guide/settings/animation.md 记录 WARP CPU 渲染；docs/guide/history.md 记录历史默认每帧约 20 个进程、最多 2 GB 或 30 天；docs/guide/resident-mode.md 记录托盘、桌面和任务栏组件，docs/known-issues.md 记录每进程网络读数依赖 ETW 或已授权服务，以及受保护进程对文件占用查询的限制；guide/ 下按进程、性能、连接、历史与权限组织。README 说明测试签名已接入、正式发布未签 Windows Authenticode，应用内更新用 Minisign；tag 的 resources/app.json 中 updater 仅配置 pubkey。"
  - "[Local:arch] https://github.com/Ray-lea/Argus/tree/275b7812cd69e0f05e0a8fa2cf676ec992777b7c — 2026-12-06 浅克隆静态检查 main 和 v0.7.0；未构建、执行、下载 EXE 或测性能。main 的 Cargo.toml、crates/argus-view-logic/Cargo.toml 和 src-gpui/Cargo.toml 分出采集、应用编排、纯视图逻辑、特权服务与原生宿主，锁定 GPUI Kit 并覆写两个 vendored GPUI crate；crates/argus-core/src/collector.rs 定义可替换采集源 CollectorWith 与 SnapshotBuilder，crates/argus-app/src/ports.rs 定义宿主端口。docs/architecture/README.md 描述 Arc<Snapshot>、采样与绘制分节拍、后台准备连接数据；src-gpui/tests/ 有渲染与窗口回归用例。"
  - "[Docs:operation] https://github.com/Ray-lea/Argus/tree/275b7812cd69e0f05e0a8fa2cf676ec992777b7c/docs — guide/history.md 记载历史默认 30 天且最多 2 GB，先到为准；known-issues.md 记录受保护进程与文件占用查询限制、每进程网络依赖 ETW/已授权服务、厂商存储驱动下缺少温度及部分 NVMe 健康信息的限制、硬件读数差异及 Task Manager 替换触发安全软件提示；architecture/task-manager.md 解释系统入口变更及恢复。roadmap.md 将 macOS 应用与 ARM64 内核传感器列为待做。development/performance.md 区分前台、托盘、内存工作集/私有提交量并给出探针与对照方法。"
  - "[Docs:privacy] https://github.com/Ray-lea/Argus/blob/275b7812cd69e0f05e0a8fa2cf676ec992777b7c/PRIVACY.md — main 隐私政策称无行为遥测或自动崩溃上报，更新检查默认开启，可能回退到官方镜像与代理；可禁用自动检查或选择仅 GitHub。docs/guide/settings/ai-access.md 与 crates/argus-app/src/automation/mcp.rs 为 main 的可选同用户只读 MCP 桥接，使用文档明确默认关闭；v0.7.0 tag 无该文档，README 与宿主入口未检出 MCP；未做流量或客户端测试。"
  - "[Local:security] https://github.com/Ray-lea/Argus/tree/275b7812cd69e0f05e0a8fa2cf676ec992777b7c — docs/architecture/privileged-service.md 与 crates/argus-service/src/ 中的 security.rs、protocol.rs 描述调用者授权与受限命令；docs/development/security.md 记载 PID/创建时间复核、依赖审计与维护中的替换计划，区分 RustSec 维护公告和实际漏洞。src-gpui/src/update_signature.rs 对更新校验 Minisign，并在配置后量子公钥时加验 ML-DSA-65；不等同于 Windows Authenticode。"
  - "[GH:security] https://api.github.com/repos/Ray-lea/Argus/security-advisories — 2026-12-06 返回空数组，仅指本次未查到项目公开 GHSA；main 有 .github/SECURITY.md 私密报告指引、.github/CONTRIBUTING.md、issue 模板与第三方声明。"
  - "[Docs:license] https://github.com/Ray-lea/Argus/tree/275b7812cd69e0f05e0a8fa2cf676ec992777b7c — 顶层 LICENSE 为 GNU AGPL v3 正文；同修订 README.md 和 Cargo.toml 明示 AGPL-3.0-or-later，另有 THIRD-PARTY-NOTICES.txt 与 vendor/ 的第三方条款。"
  - "[GH:ci] https://github.com/Ray-lea/Argus/actions/runs/46096043322 — v0.7.0 对应修订的上游 release run 成功，Lint, test and build、x64/ARM64 构建与发布任务均 success。main 的 .github/workflows/check.yml 配置 Rust 测试、Clippy 与依赖审计，普通 push 不触发 Check；抽样 https://github.com/Ray-lea/Argus/actions/runs/47434089254 为 failure、jobs 列表空，不据此判断失败原因。main 同提交的 https://github.com/Ray-lea/Argus/actions/runs/47542784880 是 CodeQL 成功，并非完整 Windows 功能验证。"
  - "[GH:issues] 2026-12-06 样本：https://github.com/Ray-lea/Argus/issues/229（报告 v0.7.0 内存占用偏大，开放；Windows 10 build 17763.6189 低于文档支持范围）、https://github.com/Ray-lea/Argus/issues/213（多 GPU 历史图悬停读数串位，开放，有维护者回复）、https://github.com/Ray-lea/Argus/issues/124（系统集成失败，开放，有维护者回复）；https://github.com/Ray-lea/Argus/pull/224（StartAllBack 任务栏遮挡修复，贡献者 youxiaohou，已合并）、https://github.com/Ray-lea/Argus/pull/225（贴靠布局窄/矮窗口修复，贡献者 shteudguy，已合并）。报告不是独立复现。"
  - "[GH:contributors] https://api.github.com/repos/Ray-lea/Argus/contributors — 2026-12-06 抽样，贡献归属明显集中于 Ray-lea；计数口径是端点提交归属，不代表全部社区参与。"
  - "[GH:peers] https://github.com/winsiderss/systeminformer 与 https://github.com/DavidXanatos/TaskExplorer — 仅核对官方仓库定位：前者强调资源监控、软件调试和恶意程序检测，后者定位为 Windows/Linux 任务管理器。"
---

# Argus

> 用 Rust / GPUI Kit 构建的 Windows 任务管理器与本地资源监视器。
>
> **状态**：`active` · **综合评分**：3.3/5 · **推荐度**：3/5
>
> **验证边界**：核对了 v0.7.0 发布物清单、上游 CI 记录和固定 main 修订的源码与文档。未在 Windows 安装或运行；未复测读数、后台开销、权限切换或签名验证，也未检查运行时流量或测试 MCP 客户端。[GH:release][GH:ci][Local:arch]

## 一句话总结

面向想把进程排查、托盘监控与历史曲线放进同一个 Windows 工具的用户；先把 Argus 当补充工具，而不是替换系统任务管理器。[Docs:stable][Docs:operation]

## 总体评价

最有辨识度的是能把「现在是谁占用资源」和「刚才发生了什么」连起来：用进程页定位当前负载，再到历史页回查峰值，不必一直盯着窗口。这比单纯换一套任务管理器皮肤更有价值。反面是 Windows 版本、硬件驱动、采样权限和系统集成都能改变结果；v0.7.0 的发布成功不能替代在目标机器上的兼容性验证。[Docs:stable][Docs:operation][GH:ci][GH:issues]

## 推荐度：3/5

适合愿意在个人 Windows 设备上用普通账户试用免安装版、保留原生任务管理器的用户。若只想看实时榜单、结束卡死程序，系统自带工具已足够；若确实需要本地历史和常驻读数，Argus 值得对照试用。没有正式 Authenticode 签名、需要提权的功能尚未独立验证，不建议默认开启替换、特权服务或内核传感器；改版分发前另查 AGPL 与第三方条款。[Docs:stable][Docs:operation][Docs:license]

## 优势

1. **从即时占用查到历史。** 发布文档把进程、性能、连接、历史和常驻监控放在同一套界面里，适合先定位、再看趋势。[Docs:stable][GH:release]
2. **产品与工程边界写得清楚。** 有安装版和免安装版，也说明哪些数据拿不到、哪些功能要提权、哪些系统改动需要恢复。[Docs:stable][Docs:operation]
3. **原生界面不是全部代码。** 采样、应用编排、视图逻辑和宿主拆开，纯视图逻辑可以独立于 GPUI 检查。[Local:arch]

## 劣势

1. **硬件读数与状态不是全覆盖。** ARM64 可运行，但 v0.7.0 未提供 ARM64 内核传感器；某些厂商存储驱动下不显示温度或 NVMe 健康信息。[GH:release][Docs:operation]
2. **常驻开销不能只看语言或安装包。** 有用户在低于官方支持范围的 Windows 版本上报告内存占用偏大，不能外推到受支持版本；本轮没有在同一机器上复测空闲、托盘与历史写入情景，不能断言比原生任务管理器更省资源。[GH:issues][Docs:stable][Docs:operation]
3. **系统集成有维护成本。** 替换入口可能被安全软件拦截；免安装不代表主动开启集成功能后仍无系统级改动。[Docs:operation][GH:issues]

## 适合什么场景

- 排查个人电脑偶发卡顿，回看 CPU、磁盘或 GPU 负载变化，再到进程页检查当前状态。[Docs:stable][Docs:operation]
- 想用托盘、桌面或任务栏查看常驻读数，同时保留 Windows 任务管理器作为独立入口。[Docs:stable][GH:release]
- 阅读 Rust 原生 Windows 桌面应用如何组织采样、窗口与系统操作。[Local:arch]

## 不适合什么场景

- 要部署到 Linux/macOS、集中监控远端机器，或把本机历史当作完整进程审计。v0.7.0 是 Windows 桌面发布；默认历史是有上限的、按热点进程保留的数据。[GH:release][Docs:operation]
- 企业受管设备、必须通过签名白名单的机器，或要把可选服务/驱动作为安全或诊断的唯一依赖。[Docs:stable][Docs:operation]

## 与类似项目对比

| 项目 | 定位 | 相对本项目 |
|---|---|---|
| System Informer | Windows 资源监控与进程诊断 [GH:peers] | 侧重深入检查与调试；Argus 把历史回看、实时图与常驻组件放在日常入口。 |
| TaskExplorer | Windows/Linux 任务管理器 [GH:peers] | 有跨平台定位；Argus 当前围绕 Windows 托盘、任务栏和系统任务管理器入口做集成。 |

仅比较同类桌面进程与系统监控工具的定位，未按同一套十维标准深审或实测对手。[GH:peers][Docs:stable][Docs:operation]

## 它能做什么

**评分 4/5。** 按 v0.7.0 文档，覆盖进程查找和管理、CPU/内存/磁盘/网络/GPU 性能视图、连接和服务/启动项查看、本地历史回看与常驻监控；发布说明还列出内存转储和连接已注册调试器。每进程网络读数依赖可用 ETW 或授权服务；受保护进程会限制文件占用查询，硬件传感器覆盖则取决于架构与设备。默认历史不是每个进程的连续日志。[Docs:stable][GH:release][Docs:operation]

## 运行环境与资源占用

**评分 3/5（缺少独立实测，不是高负载结论）。**

| 场景 | CPU | 内存 | 存储 | 说明 |
|---|---|---|---|---|
| 按需启动 | 未测 | 未测 | v0.7.0 安装包约 8–9 MiB；免安装 EXE 约 27–31 MiB | 发布资产体积，不是安装体积。[GH:release] |
| 常驻并记录历史 | 受采样、图表和监控组件影响，未测 | 工作集与私有提交量应分测 | main 文档默认最多 2 GB 或 30 天，先达到为准 | 本地记录上限，不是实测用量。[Docs:operation] |

官方要求 Windows 10 22H2（19045）或更新版本（含 Windows 11）、x64 或 ARM64，以及兼容 DirectX 11 的图形环境；支持 WARP CPU 绘制，布尔项 `gpu_required: false` 不表示无需图形环境。在 v0.7.0 安装、构建文档及文件树中未发现官方 Docker 使用路径；基础使用不要求 PawnIO。上游公布的是特定窗口条件下的重绘结果，不是与 Windows Task Manager 的等负载性能比较。[Docs:stable][GH:release][Docs:operation]

## 上手体验

**评分 4/5。** 发布页有两种架构、两种包装和 SHA-256 清单，免安装版适合低成本评估；它只提醒更新，安装版才支持应用内下载安装，需要管理员授权。先校对架构、从官方发布页取包并核对摘要，再用普通权限观察需要的读数。是否启用常驻、记录历史或系统集成，可以在初次试用后决定。未实际运行安装器。[GH:release][Docs:stable]

## 代码质量

**评分 4/5。** `argus-core` 采集与建模，`argus-app` 编排采样和用例，`argus-view-logic` 组织表格与展示逻辑，`src-gpui` 管窗口、托盘等宿主功能；特权服务另处维护。采集源和宿主端口的拆分提供测试缝；窗口回归测试、发布工作流实绩有正面证据。维护两份 vendored GPUI crate、Windows 原生调用和权限路径会增加适配成本，且普通 push 不触发 Check，其中一次抽样失败未返回任务详情、无法归因。发布与 CodeQL 的成功不代表持续 Windows 功能测试或跨硬件交互覆盖，本次也未独立审计覆盖率。[Local:arch][GH:ci][GH:issues]

## 可扩展性

**评分 3/5。** 内部可替换采集源、宿主端口和纯视图逻辑便于源码级改动，但本次未找到面向第三方的通用插件契约。所检 main 另有默认关闭的同用户只读 MCP 查询面，与 v0.7.0 下载包分开看；它不是插件 ABI、远程监控接口，也不是进程控制接口。[Local:arch][Docs:privacy]

## 文档质量

**评分 4/5。** 安装决策、按页面划分的用法、已知限制、架构和性能测量均有落点；既能解释何时读不到某个指标，也能帮助开发者找到对应模块。使用时应先看目标版本文档：main 的 AI 查询说明与发行版并不等价，开发文档的性能数字也不应直接套到自己的设备。[Docs:stable][Docs:operation][GH:release][Docs:privacy]

## 社区与成熟度

| 维度 | 评分 | 依据 |
|---|---|---|
| 社区活跃度 | 3/5 | 截至 2026-12-06（UTC+8）快照有 5107 stars、181 forks、53 个 open issues 和 6 个 open PRs；可看到维护者回应及外部合并，但贡献集中，关注度不是使用质量或生态成熟的证据。[GH:api][GH:contributors][GH:issues] |
| 成熟度 | 2/5 | 建仓不足两个月，已发布 x64/ARM64 安装版与免安装版，但仍在快速变更的 0.x 阶段；从 v0.6.0 到 v0.7.0 已有列菜单操作变化和 ARM64 升级注意事项，也还有集成与显示问题报告。[GH:api][GH:release][GH:issues] |

## 安全与风险

**评分 3/5。** 常规监控不需要把权限全部打开。可选特权服务、PawnIO 内核驱动和任务管理器替换扩大了系统影响面；文档及源码静态检查显示有调用者授权、命令限制与目标身份复核设计，未独立验证旁路防护和卸载恢复。在受管机器上保留原生入口，不关闭安全软件以换取兼容性。[Docs:stable][Docs:operation][Local:security]

v0.7.0 README 区分应用内 Minisign 和 Windows Authenticode，正式发布仍未用后者签署；主分支支持配置后加验 ML-DSA-65，不能反推稳定版已启用。发布摘要用于核对下载一致性，并不替代签名者身份验证。本次项目 GHSA 端点未发现公开公告，未独立审计依赖、二进制和驱动。[Docs:stable][GH:release][Local:security][GH:security]

main 隐私策略称不内置行为遥测或自动崩溃上报，但更新检查默认开启并允许镜像/代理回退；关闭自动检查或只选 GitHub 更符合对外连可控的需求。即使 MCP 是只读，AI 客户端也可能把查询结果交给外部模型，敏感机保持关闭。主代码为 `AGPL-3.0-or-later`（GitHub API 简写 `AGPL-3.0`）；分发改版、提供远程交互的修改版本或重用第三方组件时，核对各自源码与许可义务。[Docs:privacy][Docs:license][GH:api]

## 学习价值

值得看两条线：一是 `CollectorWith` 和不可变快照如何把慢采样与高刷新率界面分开，再在视图层做排序、分组和展示；二是普通权限宿主如何与可选服务划界，以及厂商传感器不可用时如何降级。也适合用上游文档的方法设计自己的对照实验：同机分别测窗口可见、托盘常驻与历史写入，别把一个静止页面的数字当成全应用表现。[Local:arch][Local:security][Docs:operation]
