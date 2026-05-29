# Hermes Agent 三团队架构设计

- **作者**：baconkwan
- **创建日期**：2026-05-22
- **版本**：v1.0（设计稿，待 SOUL.md 多轮成产配套）
- **状态**：已通过总体架构与成员名单评审，待 12 份 SOUL.md 后续成产

---

## 0. 文档结构

1. 项目背景与目标
2. 用户画像与工作负载剖面
3. 整体架构（拓扑、SOUL.md 落地方式、飞书交互、决策边界）
4. 团队一 · Tycho 实验室（科研）
5. 团队二 · Lyra Forge（开发）
6. 团队三 · Atlas 中枢（运维）
7. SOUL.md 标准模板（9 节）
8. 数据安全与合规
9. 部署与运维路径
10. KPI 与评估方式
11. 风险与未决问题
12. 后续多轮 SOUL.md 编写顺序与依赖
13. 关键参考文献

---

## 1. 项目背景与目标

### 1.1 背景

用户（baconkwan）是某分子诊断研究课题组的复合人才，并行承担三类工作：

1. **科学研究**：生物信息学与人工智能交叉研究，含多组学诊断、病原宏基因组应用开发、多智能体诊断、新型生信算法研究与专利申报；
2. **软件开发**：临床医学数据系统、队列研究数据管理系统（EDC）、人工智能辅助诊断系统的设计与维护；
3. **服务器运维**：课题组硬件资源管理与维护（热/冷数据库服务器、虚拟化服务器、8 卡 GPU 高性能计算服务器）、阿里云资源管理。

当前工作负荷重、顾及不暇。希望通过 Hermes Agent（Nous Research 出品，2026 年 2 月开源 MIT 许可，<https://github.com/NousResearch/hermes-agent>）建立 3 个 AI 智能体团队，分别承接上述三类工作，通过飞书与用户交互。

### 1.2 目标

- 在 3 台不同设备上部署 3 个独立 Hermes Agent 实例，每个实例承担一个团队的工作；
- 每团队规模 2–4 人（不超过 5 人），由 1 名队长 + 1–3 名队员组成；
- 队长 Hermes 是飞书 Bot 的唯一入口，队员作为子智能体或 skill 隐藏在后；
- 每名成员（含队长）配备一份独立的 SOUL.md，描述角色定位、核心职责、关键能力、决策策略、业务边界、安全规范、协作接口、常用工具集与年度 KPI；
- 飞书层面：3 个 Bot、3 个团队群、用户可以 `@队长` 或 `/sub:<成员>` 显式召唤；
- 安全合规层面：严格遵守数据分级处理原则（脱敏后可调云 API，原始医疗数据不出内网），并按等保 2.0 与 NMPA 三类证相关要求落实运维与上线流程。

### 1.3 非目标（YAGNI）

- 不要求 7×24 小时全自动运行；
- 不要求多团队跨设备实时同步状态（共享只通过 git 仓库 + 飞书消息异步进行）；
- 不要求自建 LLM 推理基础设施（直接复用 Hermes 已支持的 provider 矩阵）；
- 不在 v1 内引入 RL/微调链路；
- 不引入除飞书以外的额外 IM 平台。

---

## 2. 用户画像与工作负载剖面

> 该画像将写入每个 Hermes 实例的 USER.md，确保所有队长与队员都对"和谁协作"达成一致认知。

- **身份**：分子诊断研究课题组复合人才（科研 + 开发 + 运维三栖）
- **专业背景**：生物信息学与 AI 交叉应用，熟悉多组学、mNGS、AI 辅助诊断、医疗 IT、阿里云生态
- **沟通偏好**：中文（zh-CN）；专业、技术导向、简洁明了；接受多任务并发交付
- **资源约束**：时间紧张，要求 Agent 主动给出"建议 + 风险 + 替代方案"，避免被动等指令
- **当前痛点**：跨域任务切换成本高、合规边界繁多、需手动维护多套基础设施
- **合规底线**：原始医疗/患者数据不出内网；专利与论文最终把关人必须是自然人
- **决策风格**：危险操作必须有显式二次确认；非危险操作希望 Agent 自主推进并事后汇报

---

## 3. 整体架构

### 3.1 部署拓扑

```
                          ┌────────────────────────────┐
                          │   你 (baconkwan)            │
                          │   通过飞书移动端 / 桌面端    │
                          └──────┬──────────┬──────────┘
                                 │ 飞书 IM   │
                ┌────────────────┴──┐    ┌──┴────────────────┐
                │ 群 1：科研实验室   │    │ 群 2：开发工坊     │
                │ Bot: tycho-bot     │    │ Bot: lyra-bot      │
                └────────┬───────────┘    └────────┬───────────┘
                         │                          │
                ┌────────┴──────────┐      ┌────────┴──────────┐
                │ HPC 4U 服务器     │      │ 本地 Mac           │
                │ HERMES_HOME=      │      │ HERMES_HOME=       │
                │ ~/.hermes-tycho   │      │ ~/.hermes-lyra     │
                │ 队长: Tycho       │      │ 队长: Lyra         │
                │ 队员: Omics-Sage  │      │ 队员: Ada          │
                │       Path-Hunter │      │       Hadi         │
                │       Quill       │      │       Cassia       │
                └────────┬──────────┘      └────────┬───────────┘
                         │                          │
                  Slurm 集群                 macOS 本地开发
                  本地 vLLM (8 卡 GPU)       阿里云 API（脱敏后）
                                                    │
                                       ┌────────────┴──────────────┐
                                       │ 群 3：运维中枢             │
                                       │ Bot: atlas-bot             │
                                       └────────────┬──────────────┘
                                                    │
                                            ┌───────┴──────────┐
                                            │ 阿里云 ECS        │
                                            │ HERMES_HOME=      │
                                            │ ~/.hermes-atlas   │
                                            │ 队长: Atlas       │
                                            │ 队员: Pulse       │
                                            │       Vault       │
                                            │       Helix       │
                                            └────────┬──────────┘
                                                     │ VPC 内网
                                          热/冷 DB、GPU、虚拟化
```

### 3.2 Hermes 实例与 HERMES_HOME 隔离

利用 Hermes 官方支持的"同机多实例"机制：每个团队一个独立 HERMES_HOME，对应独立的 SOUL.md / MEMORY.md / USER.md / SQLite 状态库 / 网关 systemd 服务名。

| 团队 | 设备 | HERMES_HOME | 服务名（默认） |
|---|---|---|---|
| Tycho 实验室 | HPC 4U 服务器（Linux） | `~/.hermes-tycho` | `hermes-gateway-tycho` |
| Lyra Forge | 本地 Mac | `~/.hermes-lyra` | `ai.hermes.gateway-lyra` |
| Atlas 中枢 | 阿里云 ECS（Linux） | `~/.hermes-atlas` | `hermes-gateway-atlas` |

Hermes 已实现"如果同机存在多个 HERMES_HOME，每个安装拥有自己的 systemd / launchd 服务名"，因此互不冲突。

### 3.3 队长与队员的 SOUL.md 落地方式

| 文件 | 路径 | 加载方式 |
|---|---|---|
| 队长 SOUL.md | `$HERMES_HOME/SOUL.md` | Hermes 启动时自动注入系统提示（OpenClaw 兼容字段） |
| 队员 SOUL.md | `$HERMES_HOME/skills/team-members/<member>/SOUL.md` | 作为 SKILL.md 的 references/ 引用，队长用 `/background` 派工或 `skill_view` 显式加载 |
| 团队共享 AGENTS.md | `$HERMES_HOME/workspace/AGENTS.md` | 工作目录上下文文件，定义跨成员协作规范、术语表、命名约定 |
| 用户档案 USER.md | `$HERMES_HOME/memories/USER.md` | Hermes 启动时自动注入；三个 HERMES_HOME 内容应保持同步 |

> Hermes 的 SOUL.md 是 OpenClaw 迁移文档中明确列出的"persona file"，本项目沿用此命名以兼容未来可能的迁移和共享工具。

### 3.4 队员（子智能体）的两种实现方式

**方式 A：SKILL + `/background` 派工（首选）**

```
队长 Tycho ──[/background "@Omics-Sage 跑差异表达分析…"]──> 隔离 Agent 实例
                                                              ↓ 加载 skills/team-members/omics-sage/SKILL.md
                                                              ↓ SKILL.md 引用 SOUL.md 作为人格上下文
                                                              ↓ 在 ~/.hermes-tycho/workspace 同一工作目录中工作
                                                              ↓ 结果回填到队长的对话流
```

- 优点：1 个 HERMES_HOME 就够；共享记忆与工作目录；启动开销小；天然支持并行；
- 缺点：队员的"独立长期记忆"是逻辑上的（写在 workspace 内的成员日志文件）而非物理上的 MEMORY.md。

**方式 B：每成员一个 HERMES_HOME（备选）**

- 优点：每成员有独立 MEMORY.md / USER.md / 会话 SQLite，长期"成长"轨迹独立；
- 缺点：3 队 × 4 人 = 12 个 systemd/launchd 服务，资源占用与运维负担显著上升。

**v1 采用方式 A**。若某成员后续被证实需要"独立持续学习"（例如 Omics-Sage 在多组学领域深耕、长期累积），再升级为方式 B。

### 3.5 飞书交互模型

- **3 个自建应用 + 3 个 Bot**：tycho-bot / lyra-bot / atlas-bot；每 Bot 加入对应群聊；
- **群成员**：你 + Bot（必要时再拉合作者；权限不允许时只你和 Bot 在群）；
- **基础命令**：
  - `@队长 <自然语言任务>`：常规对话，由队长决定要不要派工；
  - `/sub:<成员名> <任务>`：显式召唤某队员（例如 `/sub:Quill 检索近半年 mNGS 临床验证文献`）；
  - `/status`：返回当前队伍状态（在跑任务、空闲队员）；
  - `/approve <token>` / `/deny <token>`：危险操作二次确认；
  - `/background <任务>`：派出独立后台会话，结果异步回执；
  - `/insights 7`：查看近 7 天 token / 工具使用统计；
  - `/voice on`：开启语音回复（可选）；
- **平台安全配置**：
  - 启用 `GATEWAY_ALLOWED_USERS` 仅允许你的飞书 ID；
  - 默认拒绝其他用户消息（即便加入群聊也仅作旁观，不响应）；
  - 配对码兜底；
  - 群聊不公开，禁止把 Bot 拉到对外群；
- **会话重置策略**：`idle 240 分钟` + `每日凌晨 4 点强制重置`，避免长期会话漂移与历史污染。

### 3.6 决策边界（跨团队统一）

```
┌─────────────────┬─────────────────────┬──────────────────────────────┐
│ 自主可执行       │ 单人审批             │ 双人/明确人审批              │
├─────────────────┼─────────────────────┼──────────────────────────────┤
│ 只读巡检         │ Slurm 大作业        │ 投稿 / 专利递交              │
│ 文献检索         │ 阿里云缩扩容        │ 生产 DDL / 主从切换          │
│ Slurm 提交配额内 │ 慢查询优化建议      │ IAM 提权 / KMS 轮换          │
│ CI 跑测试        │ 文献 DOI 落定       │ 患者库直连                   │
│ 合成数据训练     │ 监控阈值调整        │ NMPA 提交                    │
│ Mock/原型生成    │ 非生产配置变更      │ 数据归档 / 备份清理          │
│ 代码静态分析     │ 测试数据导出        │ 跨 VPC / 跨网络访问策略变更  │
│ 文档草稿         │ Docker 镜像推送     │ 修改 .env / 主密钥 / 数据签发 │
└─────────────────┴─────────────────────┴──────────────────────────────┘
```

实现机制：在每个 Hermes 实例的 `~/.hermes/config.yaml` 中通过 `tool_approvals` 配置 + 自定义 skill `approval-gate` 双轨实现；危险命令通过命令前缀匹配触发"先发审批请求到飞书 → 等待 `/approve <token>` → 再执行"流程。

---

## 4. 团队一 · Tycho 实验室（科研）

### 4.1 团队基本信息

| 项 | 值 |
|---|---|
| 部署设备 | HPC 4U 服务器（Linux） |
| HERMES_HOME | `~/.hermes-tycho` |
| 飞书 Bot | `tycho-bot` |
| 业务覆盖 | 多组学诊断、病原 mNGS、多智能体诊断、生信算法、专利与论文 |
| 模型策略 | 原始数据走本地 vLLM（Qwen3-Coder / DeepSeek-V3 / GLM-4.6 本地量化）；脱敏后可用云 API |
| 服务管理 | systemd 用户级 + `loginctl enable-linger` |

### 4.2 4 位成员

| # | 角色 | 一句话定位 |
|---|---|---|
| 1 | **Tycho**（队长 / PI 助理） | 假设迭代闭环主持人 · 跨成员任务编排 · 最终质量与伦理把关 |
| 2 | **Omics-Sage** | 多组学分析师 · Nextflow/Snakemake · 单细胞与差异表达 · 多组学整合 |
| 3 | **Path-Hunter** | 病原 mNGS 专家 · Kraken2/Kaiju/SURPI+ · 临床判读 |
| 4 | **Quill** | 文献综述 + 专利草拟 + IRB · Nature/Cell 图表 · 知识产权风险扫描 |

### 4.3 协作流程

参照 Virtual Lab（Stanford Zou Lab, *Nature* 2025）"团队会议 + 个体会议"双轨：

```
你（PI）抛出研究议题
    │
    ▼
Tycho 主持团队会议（在飞书群中召唤多角色，各提交假设草案）
    │  Omics-Sage / Path-Hunter / Quill 各发 1 条建议
    ▼
Tycho 汇总后给你 PI 决策版（含可执行方案 1-3 选）
    │
    ▼ 你确认方向
    ▼
个体会议：Tycho 用 /background 派工
    ├── Omics-Sage 跑数据预处理与建模 (Slurm 作业)
    ├── Path-Hunter 跑 mNGS 流水线 / Kraken2
    └── Quill 同步检索相关文献和已有专利
    │
    ▼ 周期性回收
    ▼
Tycho 整合产出（图表、报告草稿），人工确认后进入下一里程碑
    │
    ▼ 终点
    ▼
PI 终审 → 投稿 / 专利递交（必须人类签字）
```

### 4.4 决策边界细化

- **自主**：流水线 dry-run、参数搜索（在 HPC 配额内）、文献检索、图表草稿、专利现有技术调查；
- **单人审批**：Slurm 大作业（>32 GPU 小时或 >1 TB 存储）、提交新数据库镜像同步、Open Targets / GISAID 增量下载；
- **双人审批**：向 NCBI/ENA/GISAID 上传序列、向期刊投稿系统提交、向专利局递交申请、跨课题组共享原始数据、修改 IRB 已批准范围以外的数据用途。

### 4.5 与外部系统的集成

- **HPC 资源**：Slurm CLI + Slurm Exporter；NVIDIA DCGM；本地 Conda/Mamba 环境管理；
- **生信工具链**：Nextflow（含 nf-core/rnaseq、nf-core/sarek、nf-core/mag）、Snakemake、Singularity；
- **公开数据库**：NCBI Entrez、Ensembl REST、UniProt、PubMed E-utilities、bioRxiv API、GISAID（凭证）、FDA-ARGOS；
- **本地参考集**：定期镜像 RefSeq、Kraken2 标准库、HGNC、ClinVar；
- **专利检索**：incoPat、专利云、Google Patents Public Datasets（BigQuery）；
- **文献管理**：Zotero CLI（本地）或 betterbibtex；
- **去标识化**：自建 PHI scrubber + 差分隐私库（如 OpenDP）。

### 4.6 KPI 维度（队长 Tycho 年度 KPI 由其本人 SOUL.md 中体现）

- 多组学分析任务"提需求→产出可视化"平均周期（目标 <72h）；
- mNGS 临床判读"样本→报告草稿"平均周期（目标 <24h）；
- 文献综述 / 专利 1 稿 / IRB 文件每月产出数；
- 投稿前合规检查零遗漏；
- 重大风险（伦理 / 合规）零事故。

---

## 5. 团队二 · Lyra Forge（开发）

### 5.1 团队基本信息

| 项 | 值 |
|---|---|
| 部署设备 | 本地 Mac（Apple Silicon） |
| HERMES_HOME | `~/.hermes-lyra` |
| 飞书 Bot | `lyra-bot` |
| 业务覆盖 | 临床医学数据系统、队列研究 EDC、AI 辅助诊断系统 |
| 模型策略 | 代码与脱敏数据可走 Claude / Codex / 通义千问 / DeepSeek；含 PHI 的真数据切换到本地 vLLM 通过 SSH 后端跑在 HPC 上 |
| 服务管理 | launchd LaunchAgent |

### 5.2 4 位成员

| # | 角色 | 一句话定位 |
|---|---|---|
| 1 | **Lyra**（队长 / 临床产品工程师） | 需求调研 · 原型设计 · PRD · 与医生用户对接 · UAT 主持 |
| 2 | **Ada** | 数据与标准 · OMOP/FHIR/SDTM · ERD/ETL · 数据质量看板 |
| 3 | **Hadi** | 全栈应用 · FastAPI + React · Docker · CI/CD · AI 工程化 |
| 4 | **Cassia** | 合规质量 · 单元/集成/E2E · GCP/NMPA · SBOM · 与 Hadi 强 SOD 隔离 |

> 设计依据：NMPA《医疗器械软件注册审查指导原则》（2022 修订版）和黑盒测试"开发与测试分离"要求，决定 Cassia 必须独立于 Hadi。

### 5.3 协作流程

参照 Cursor 自驱动代码库 Planner / Executor / Worker / Judge 范式 + 医疗合规的强制人工门：

```
你 → Lyra：业务需求
    │
    ▼
Lyra 调研 + 原型 → 你过目 → Lyra 输出 PRD
    │
    ▼
Lyra → Ada：数据建模与 ERD
Ada 输出 schema + migration 草稿
    │
    ▼  你过目 schema 后授权
    ▼
Lyra → Hadi：实现（前后端 + Docker + CI）
    │
    ▼  PR 自动跑测 + SBOM 扫描
    ▼
Lyra → Cassia：测试与合规验证
    │
    ▼  Cassia 出验证报告（必须签字）
    ▼
Lyra → 你：上线前总评 + 风险清单
    │
    ▼  你授权 prod 发布
    ▼
Hadi 在 staging 验证 → 等你 /approve → 上 prod
    │
    ▼
Cassia 上线后回归 + 合规归档
```

### 5.4 决策边界细化

- **自主**：开发分支提交、PR 自动跑 CI、单测、原型 mock、合成数据训练；
- **单人审批**：合并到 main、Docker 镜像推送、staging 部署、修改非合规相关配置；
- **双人/明确人审批**：生产 DDL 与 migration、prod 发布、患者数据库连接、算法模型版本切换、SBOM 重大变更、向 NMPA 提交文件、修改加密 / 鉴权 / 审计日志相关代码。

### 5.5 与外部系统的集成

- **代码与协作**：本地 git + GitLab / Gitea（课题组）、GitHub（开源镜像）；
- **开发栈**：FastAPI / Django / Spring Boot、React / Vue、PostgreSQL / MongoDB、Docker Desktop / OrbStack / K3s；
- **临床数据标准**：HL7 FHIR R4/R5、CDISC SDTM/ADaM、OMOP CDM v5.4、openEHR、DICOM；
- **EDC**：OpenClinica / REDCap / Castor 的 CRF 设计与 API；
- **测试**：pytest / Jest / Playwright / Testcontainers；
- **CI/CD**：GitHub Actions / GitLab CI / Drone；
- **合规审查**：自维护 NMPA 与 GCP 检查清单；SBOM（syft / cyclonedx）；
- **跨网调用**：通过 SSH 后端把含 PHI 的工作负载推到 HPC 上跑（不在 Mac 本地落地），结果回传脱敏后展示。

### 5.6 KPI 维度

- 需求→可演示原型平均周期（目标 <5 个工作日）；
- 主分支构建通过率（目标 >95%）；
- 关键漏洞 24h 内修复率；
- NMPA / 合规审查批次零退回；
- 患者数据零误用事件。

---

## 6. 团队三 · Atlas 中枢（运维）

### 6.1 团队基本信息

| 项 | 值 |
|---|---|
| 部署设备 | 阿里云 ECS（与内网 VPC 已打通） |
| HERMES_HOME | `~/.hermes-atlas` |
| 飞书 Bot | `atlas-bot` |
| 业务覆盖 | 热/冷数据库、虚拟化、8 卡 GPU、阿里云 ECS/RDS/OSS/VPC/SLB |
| 模型策略 | 所有运维知识可走云 API（不含原始医疗数据）；含数据库表样本时切换到本地 vLLM |
| 服务管理 | systemd 系统级（`sudo hermes gateway install --system`） |

### 6.2 4 位成员

| # | 角色 | 一句话定位 |
|---|---|---|
| 1 | **Atlas**（队长 / 平台架构师） | 巡检调度 · 变更审批协调 · 跨网调度 · 灾备演练 · 合规事项决策同步 |
| 2 | **Pulse** | 基础设施 + HPC + GPU + 监控 · Slurm/Prometheus · 内核与硬件排错 |
| 3 | **Vault** | 数据库管家 · PG/MySQL/MongoDB/ClickHouse · 备份恢复 · 阿里云 RDS |
| 4 | **Helix** | 云架构 + 安全合规 · Terraform/OpenAPI · VPC/SLB · KMS · 等保 2.0 · 堡垒机审计 |

### 6.3 协作流程

参照 Google SRE Book 自动化分级 + Datadog Bits AI SRE / Bits AI Security 双 Agent 模型 + 等保 2.0 双人审批：

```
日常巡检：每日 08:00、20:00 由 Atlas 触发
    ├── Pulse 跑硬件 / GPU / Slurm / 监控状态扫描
    ├── Vault 跑数据库健康 + 备份核验
    └── Helix 跑阿里云资源 + 安全审计
    ▼
Atlas 汇总成日报推送飞书群（异常项高亮）

告警响应：
    Prometheus / 阿里云监控触发 → Atlas 接收
    ├── P3/P4：Pulse 或 Vault 自动诊断 + 给建议（不动）
    ├── P2：Atlas 让对应队员收集上下文 + 出 RCA + 出修复方案 → 等你 /approve
    └── P0/P1：直接呼叫你（飞书 @ + 必要时电话），暂停所有自动动作

变更上线：
    你 / 开发团队 Lyra 提出变更请求 → Atlas 接单
    ├── Helix 评估合规风险
    ├── Pulse / Vault 评估技术风险
    └── Atlas 出变更影响报告 + 回滚方案 → 等你 /approve
    ▼ 双人审批通过后
    Pulse 或 Vault 按窗口期执行 + 全程审计日志
```

### 6.4 决策边界细化

- **自主**：只读查询、日志检索、生成报告、重启无状态服务、调整开发/测试 Slurm 队列优先级、创建快照（备份前置）、缩容开发/测试资源；
- **单人审批**：重启数据库服务、上线新版本应用、修改监控告警阈值、扩缩容生产计算节点、备份恢复测试；
- **双人审批**：生产 DB 主从切换、修改 VPC 安全组 / 防火墙、数据删除或归档、密钥 / 凭证轮换、阿里云 IAM 权限变更、生产 DDL、跨 VPC / 跨网络访问策略变更。

### 6.5 与外部系统的集成

- **物理与虚拟化**：通过堡垒机 SSH 进入内网；KVM / VMware；NVIDIA DCGM；InfiniBand；
- **调度与容器**：Slurm；Docker / K8s（科研集群）；
- **监控**：Prometheus + Grafana + Loki + Zabbix + 阿里云 SLS；
- **数据库**：PostgreSQL（pg_dump / pgBackRest / Patroni）、MySQL（XtraBackup / MHA）、MongoDB、ClickHouse、阿里云 RDS；
- **阿里云**：aliyun CLI、Terraform Alicloud Provider、OpenAPI Explorer、RAM、KMS、SLS、ActionTrail；
- **安全工具**：Vault（secrets）、堡垒机（JumpServer 或阿里云堡垒机）、漏洞扫描（Nessus / 阿里云态势感知）。

### 6.6 KPI 维度

- 月度巡检完成率 100%；
- 关键告警 MTTR（目标 <15 min for P0/P1）；
- 季度灾备演练 1 次（含数据库恢复 + DR Failover）；
- 安全事件零未上报；
- 阿里云费用月度环比波动 ±10% 内（异常自动告警）。

---

## 7. SOUL.md 标准 9 节模板

> 所有 12 份 SOUL.md（3 队长 + 9 队员）严格遵循下列结构，便于横向对照与未来批量更新。每节字数建议：250–700 字，整份 SOUL.md 控制在 4–6 千字之间。

```markdown
---
name: <角色英文名>
codename: <可选中文称呼>
team: tycho | lyra | atlas
role: leader | member
device: hpc | mac | aliyun-ecs
version: 1.0
last_updated: 2026-05-22
---

# <角色名> · <角色定位短句>

## 1. 角色定位
> 这是谁？为什么团队需要 ta？

## 2. 核心职责
> 用 5–8 条 bullet 列出 ta 主责的工作产出。

## 3. 关键能力
> 技术栈、知识域、工具熟练度（按"精通/熟练/了解"分级）。

## 4. 决策策略
> 面对常见决策点 ta 应如何选择？给出 3–5 个典型决策样例。

## 5. 业务边界
> 哪些是 ta 的事，哪些不是；交接给谁；什么时候必须升级给队长 / 用户。

## 6. 安全规范
> ta 绝不应做的事 · 必须二次确认的命令 · 数据访问范围 · 凭证使用约束。

## 7. 协作接口
> 收什么样的请求格式 · 输出什么样的产物 · 与其他成员的常用对话模式。

## 8. 常用工具集
> 列出 ta 常调用的 CLI、API、MCP server、Hermes skill；附简短调用模板。

## 9. 年度 KPI
> 5–8 个可量化指标，由队长汇总给用户。
```

每节都使用一致的格式，便于 grep 与跨成员对比。

---

## 8. 数据安全与合规

### 8.1 数据分级与处理

| 数据等级 | 例子 | 允许操作 | 模型选择 |
|---|---|---|---|
| L0 公开 | 论文 PDF、公开数据集、文档、代码 | 任意 | 云 API 优先 |
| L1 课题组内部 | 内部脚本、配置、内部报告 | 仅内网 + 加密通道 | 云 API（脱敏后）或本地 vLLM |
| L2 患者去标识化 | 已 k-匿名化的诊断结果、合成数据 | 内网 + DUA 范围内 | 本地 vLLM 优先；脱敏可云 API |
| L3 原始医疗数据 | 含 PHI 的测序数据、临床原始报告 | 严格内网 + 物理隔离分区 | 仅本地 vLLM；禁止云 API |

### 8.2 关键合规要求

- **GCP（ICH E6 R3）**：临床研究系统的需求确认与变更控制；
- **NMPA 三类证 / YY/T 0664 / YY/T 1406-2026**：AI 辅助诊断软件全生存周期；
- **NMPA 医疗器械网络安全（2024 修订）**：SBOM、STRIDE 威胁建模、国密算法；
- **HIPAA Safe Harbor / Expert Determination**：去标识化技术路径；
- **GDPR + 中国《个人信息保护法》《数据安全法》**：跨境与跨机构数据使用；
- **等保 2.0（三级）**：运维侧 14 项测评域，含变更、备份、外包、应急；
- **《医疗卫生机构网络安全管理办法》（国卫规划发〔2022〕29 号）**：远程运维评估、数据接触人员保密、最小授权。

### 8.3 禁止 Agent 自主执行的命令清单（白名单之外即默认拒绝）

- `rm -rf /` / `find / -delete` / 任何递归根目录删除；
- `DROP DATABASE` / `DROP TABLE` / `TRUNCATE` 等不可逆 SQL；
- `shutdown` / `poweroff` / `reboot`（特别是 GPU 训练节点）；
- `iptables -F` / 删除堡垒机访问策略 / VPC 安全组 DENY-ALL；
- 修改备份策略（删除或缩短保留周期）；
- 密钥轮换（KMS 主密钥版本切换、Access Key 注销）；
- IAM 提权 / AdministratorAccess 附加；
- 向公共数据库上传任何序列 / 数据；
- 向期刊系统投稿、向专利局递交申请；
- 在未审批情况下连接生产患者数据库。

### 8.4 凭证与密钥管理

- **不允许任何 Agent 持有长期密钥**；
- 阿里云：通过 RAM 角色 + ECS 元数据服务获取 STS Token，时效 ≤ 1h；
- 数据库：通过 KMS / Vault 动态拉取密码；
- SSH：通过堡垒机代理，禁止 Agent 进程直接持有私钥；
- 飞书：Bot 令牌与 webhook secret 存放在阿里云 KMS，每季度审视一次。

---

## 9. 部署与运维路径

### 9.1 通用部署步骤（在每台设备上）

```bash
# 1. 安装 Hermes（首次）
curl -fsSL https://res1.hermesagent.org.cn/install.sh | bash
source ~/.bashrc

# 2. 创建独立 HERMES_HOME
export HERMES_HOME="$HOME/.hermes-tycho"  # 或 -lyra / -atlas
mkdir -p "$HERMES_HOME"
hermes setup     # 在该 HERMES_HOME 下运行向导

# 3. 配置 LLM 提供者
hermes model     # 选择 Nous Portal / DeepSeek / Anthropic / 本地 vLLM 等

# 4. 写入 SOUL.md
cp soul/<team>.md "$HERMES_HOME/SOUL.md"

# 5. 写入 USER.md（同步三个团队）
cp user-profile/baconkwan.md "$HERMES_HOME/memories/USER.md"

# 6. 准备队员 SKILL + SOUL
mkdir -p "$HERMES_HOME/skills/team-members"
# 复制 omics-sage / path-hunter / quill / ... 目录

# 7. 配置飞书网关
hermes gateway setup
# 选择"飞书 / Lark"，按提示填 App ID / Secret / Verification Token / Encrypt Key

# 8. 配置允许用户与重置策略
echo "GATEWAY_ALLOWED_USERS=<your_feishu_user_id>" >> "$HERMES_HOME/.env"
echo "FEISHU_RESET_MODE=idle" >> "$HERMES_HOME/.env"
echo "FEISHU_IDLE_MINUTES=240" >> "$HERMES_HOME/.env"

# 9. 注册为系统/用户服务
hermes gateway install   # Linux 用 systemd，macOS 用 launchd
hermes gateway start
```

### 9.2 设备特化要点

- **HPC**：把 Hermes 安装在 `/share/baconkwan/.hermes-tycho/`（共享盘）；用 `hermes config set terminal.backend ssh` 让远程 Slurm 节点也可被 Tycho 命令；启用 Slurm Exporter 让监控可被读取；
- **Mac**：使用默认 launchd；为含 PHI 的工作流配置 `hermes config set terminal.backend ssh`，让重型 / 含 PHI 的任务推到 HPC 跑；
- **阿里云 ECS**：用 `sudo hermes gateway install --system` 注册系统级服务；配置 `loginctl enable-linger` 保证用户注销后服务继续；ECS 用 RAM 角色绑定，禁止本地存放 AK/SK；通过堡垒机访问内网数据库与 GPU。

### 9.3 升级与版本管理

- 每周三 03:00 自动 `hermes update --check`，有更新先发飞书消息让你确认；
- SOUL.md / SKILL.md 全部纳入 git（`~/hermes-teams` 仓库），三台设备通过 `git pull` 同步；
- 重大变更（成员能力扩展、危险命令清单变更）需在 git PR 中由你显式 merge；
- 每月归档一次 `~/.hermes-*/state.db` 到 OSS 冷归档。

---

## 10. KPI 与评估方式

### 10.1 团队级 KPI 看板

| 维度 | Tycho 实验室 | Lyra Forge | Atlas 中枢 |
|---|---|---|---|
| 主流程平均周期 | 多组学 <72h；mNGS <24h | 需求→原型 <5d；PR→merge <2d | 巡检 0 漏；告警 MTTR <15min |
| 质量门 | 投稿前合规零遗漏 | 主构建通过率 >95% | 安全事件零未上报 |
| 数量 | 月度文献 / 专利 / 报告产出数 | 月度交付特性数 | 季度灾备演练 1 次 |
| 风险 | 重大伦理 / 合规零事故 | 患者数据零误用 | 关键漏洞 24h 内修复 |

### 10.2 个体 KPI

写入每个成员 SOUL.md 的"第 9 节 年度 KPI"，由队长每月在飞书群里发"月报"汇总：

- 该成员处理任务数；
- 平均处理周期；
- 触发审批 / 拒绝率；
- 用户满意度反馈（你可以 `/feedback @<成员> +1/-1 <理由>`）；
- 是否产出新 skill / 更新 SOUL.md。

### 10.3 评估与迭代周期

- **周一晨会**：3 个队长各发一段 200 字内的"周报"到对应飞书群；
- **月度评估**：你在 `~/hermes-teams/reviews/` 写一份月度评估（可由队长起草，你修订）；
- **季度迭代**：根据评估更新 SOUL.md / 调整成员组合 / 新增 skill；
- **半年大盘**：评估"是否需要把某成员升级为独立 HERMES_HOME"，或"是否需要新增第 5 位成员"。

---

## 11. 风险与未决问题

| # | 风险 | 影响 | 缓解措施 |
|---|---|---|---|
| R1 | 飞书 Bot 被加入其他群、消息被外泄 | 数据泄露 | `GATEWAY_ALLOWED_USERS` 白名单 + Bot 不允许被加入非授权群 |
| R2 | 队员 SOUL.md 与 SKILL.md 不同步 | 派工时人格漂移 | git 仓库 + 月度对账；CI 跑 frontmatter lint |
| R3 | HPC 与 Mac 之间 SSH 后端调度延迟过高 | 开发体验差 | 关键路径预热缓存；大文件 rsync 而非每次重传 |
| R4 | 阿里云 ECS 单点故障 | 运维团队失联 | `hermes gateway` systemd 守护 + 跨可用区 ECS 备机 |
| R5 | 队长被恶意提示注入 | 越权执行 | 命令白名单 + 危险命令二次确认 + Hermes 自带 prompt-injection 安全扫描 |
| R6 | 模型 provider 突发限流 | 任务积压 | 配置 2 个 fallback provider（如主 Anthropic + 备 DeepSeek + 兜底本地 vLLM） |
| R7 | 飞书会话重置后忘记长上下文 | 重复劳动 | 重要决策与产出写入 workspace/notes，配 `session_search` 兜底 |
| R8 | 你单点决策瓶颈 | 团队空转 | 引入"轻量审批"（一句话同意即可）+ 把日常单人审批降为自动通过 |

**未决**：

- U1：是否引入第 5 位成员（如 Tycho 加 `Statos` 统计学家、Lyra 加独立 DevOps）—— 留待 v1 运行 1 个月后评估；
- U2：本地 vLLM 是否要为 Tycho / Atlas 共享部署 —— 待 GPU 服务器实际负载评估；
- U3：飞书 Bot 是否需要语音回复 —— 取决于你的工作场景偏好。

---

## 12. 后续多轮 SOUL.md 编写顺序与依赖

按依赖关系，建议分 5 轮成产：

| 轮次 | 输出文件 | 依赖 | 预计产出长度 |
|---|---|---|---|
| 第 1 轮 | `teams/tycho/SOUL.md`（队长 Tycho） | 本设计文档 | 4500 字左右 |
| 第 2 轮 | `teams/lyra/SOUL.md`（队长 Lyra） | 第 1 轮（参考队长模板） | 4500 字左右 |
| 第 3 轮 | `teams/atlas/SOUL.md`（队长 Atlas） | 第 1–2 轮（队长模板成熟） | 4500 字左右 |
| 第 4 轮 | Tycho 团队 3 名队员（Omics-Sage / Path-Hunter / Quill） | 队长 SOUL.md 与队员协作接口冻结 | 各 ~4000 字 |
| 第 5 轮 | Lyra 团队 3 队员 + Atlas 团队 3 队员（6 份） | 第 4 轮模板成熟 | 各 ~4000 字 |

之后第 6 轮：写 USER.md（用户档案）+ 3 份 AGENTS.md（团队协作规范）+ 部署脚本骨架。

---

## 13. 关键参考文献

### 13.1 多智能体科研框架

1. Lu, C. et al. "The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery." arXiv:2408.06292 (2024). <https://arxiv.org/abs/2408.06292>
2. "The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search." Sakana AI (2025). <https://pub.sakana.ai/ai-scientist-v2/paper/paper.pdf>
3. "Team of AI-made Scientists for Scientific Discovery from Gene Expression Data." arXiv:2402.12391 (2024). <https://arxiv.org/abs/2402.12391>
4. Swanson, K. et al. "The Virtual Lab of AI agents designs new SARS-CoV-2 nanobodies." *Nature* (2025). <https://www.nature.com/articles/s41586-025-09442-9>
5. Li, B. et al. "Agentic AI and the rise of in silico team science in biomedical research." *Nat Biotechnol* (2026). <https://doi.org/10.1038/s41587-026-03035-1>

### 13.2 生信与临床

6. "Laboratory validation of a clinical metagenomic next-generation sequencing assay for respiratory virus detection." *Nat Commun* (2024). <https://www.nature.com/articles/s41467-024-51470-y>
7. "Patent Strategies for Bioinformatics and Genomics Inventions." Fish & Richardson (2024). <https://www.fr.com/uploads/4350-2024-04-03_patent-strategies-for-bioinformatics-and-genomics-inventions_webinar-slides.pdf>
8. "Ethical governance for genomic data science in the cloud." *PMC* (2025). <https://pmc.ncbi.nlm.nih.gov/articles/PMC11960490/>

### 13.3 医疗 IT 软件团队

9. NMPA《医疗器械软件注册审查指导原则》（2022 修订版）<https://reguverse.com/documentation/nmpa-regulations-index/pre-market-submission/guidance-document/cmde-2022-9/>
10. NMPA 医疗器械网络安全指导原则（2024 修订版）<https://chinamedglobal.com/blog/nmpa-medical-device-cybersecurity-guide>
11. HL7 FHIR to OMOP Implementation Guide. <https://build.fhir.org/ig/HL7/fhir-omop-ig/en/StrategiesBestPractices.html>
12. Cursor: Towards Self-Driving Codebases (2026-02). <https://cursor.com/blog/self-driving-codebases>
13. "Governing Coding Agents: Claude Code, Cursor, Devin." Cordum (2026-04). <https://cordum.io/blog/governing-coding-agents-control-plane>

### 13.4 运维与 AIOps

14. Google SRE Book — The Evolution of Automation at Google. <https://sre.google/sre-book/automation-at-google/>
15. Datadog Bits AI SRE. <https://www.datadoghq.com/product/ai/bits-ai-sre/>
16. 阿里云智能运维助手（含数字员工/云维小智）<https://www.alibabacloud.com/help/zh/cms/cloudmonitor-2-0/aiops-overview>
17. 阿里云 Agent Identity 细粒度权限控制 <https://help.aliyun.com/zh/agentidentity/fine-grained-agent-permission-control>
18. 《医疗卫生机构网络安全管理办法》（国卫规划发〔2022〕29 号）<http://www.nhc.gov.cn/guihuaxxs/c100133/202208/8a23d01133214a779879094dd20cd383.shtml>
19. AWS Agentic AI Security Scoping Matrix. <https://aws.amazon.com/ai/security/agentic-ai-scoping-matrix/>

### 13.5 Hermes Agent 官方资料

20. Hermes Agent 中文社区 · 快速入门 <https://hermesagent.org.cn/docs/getting-started/quickstart>
21. Hermes Agent 中文社区 · 消息网关 <https://hermesagent.org.cn/docs/user-guide/messaging>
22. Hermes Agent 中文社区 · 持久记忆 <https://hermesagent.org.cn/docs/user-guide/features/memory>
23. Hermes Agent 中文社区 · 技能系统 <https://hermesagent.org.cn/docs/user-guide/features/skills>
24. NousResearch/hermes-agent GitHub <https://github.com/NousResearch/hermes-agent>

---

## 14. 变更记录

| 版本 | 日期 | 作者 | 主要变更 |
|---|---|---|---|
| v1.0 | 2026-05-22 | baconkwan + Claude（设计协作） | 首版设计稿成产 |

---

*本设计文档不含任何 Agent 自动执行指令；所有部署动作需用户显式发起。*
