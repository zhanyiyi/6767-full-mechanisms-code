# sapper-v2 全量代码分类索引

- **源目录**：`自研-春袋/6767-机制代码/sapper-v2`（排除根 `README.md`）
- **目标口径**：`<分类目录>/sapper-v2/<相对源目录路径>`
- **核验统计**：源总数 `77` / 已分类 `77` / 漏 `0` / 重 `0` / SHA256 偏差 `0` / 多余 `0`

## 分类统计总览

| 分类目录 | 文件数 | 说明 |
| --- | ---: | --- |
| `01_数据库与Schema迁移` | 0 | 无独立文件（JSON 节点 Schema 校验与存储结构内嵌于 `lib/sapper.py`） |
| `02_图设计与状态演化` | 1 | `lib/sapper.py` 单文件全能核心（主归此类） |
| `03_持久化快照与归档恢复` | 0 | 无独立文件（原子写入/`flock` 与 `commander-state.md` 交接机制分别内嵌于 `lib/sapper.py` 与 `docker/commander/SKILL.md`） |
| `04_引擎调度与目标生命周期` | 6 | `docker/` 下三套入口、指挥官执行手、守护进程与 TUI 自愈驱动 |
| `05_跨Worker协作与通信协议` | 1 | `lib/arena.py`（按统一口径归此类；tmux peers 通信内嵌于 `lib/sapper.py`） |
| `06_发散反思假设与验证闭环` | 0 | 无独立文件（执行逻辑内嵌于 `lib/sapper.py`，Prompt 模板归 `13`） |
| `07_上下文管理记忆与旁路` | 2 | Claude Code Hooks 旁路桥接与幂等 `settings.json` 补丁器 |
| `08_流量代理与证据链` | 0 | 无独立文件 |
| `09_护栏审批隔离与安全门控` | 0 | 无独立文件（`--confirm`、路径安全与 `UNTRUSTED DATA` 围栏内嵌于 `lib/sapper.py` / `lib/sapper-hook.py` / `templates/*.md`） |
| `10_LLM接入池化重试与计量` | 1 | Codex CLI DeepSeek provider 配置（Key 池跨家族轮换另内嵌于 `watchdog.sh` / `tmux-drive.sh` / `lib/sapper.py`） |
| `11_原子能力工具与MCP执行端` | 0 | 无独立文件（CLI 子命令工具面、Flag 账本、`view` 内嵌于 `lib/sapper.py`） |
| `12_报告通知与平台服务API` | 0 | 无独立文件（平台 API 封装在 `lib/arena.py`，HTML 快照与实时服务内嵌于 `lib/sapper.py`） |
| `13_Prompt与角色协议` | 7 | 战地指挥官常备指令与 6 个阶段 Prompt 模板 |
| `14_知识库与内置Skills资产` | 59 | 离线 KB 引擎 + 2 份 SKILL 定义 + 56 条 `kb/entries/*.json` |
| **合计** | **77** | 7 个非空目录（未创建空目录） |

---

## 02_图设计与状态演化（1）

- `lib/sapper.py`（4726 行）：纯标准库单文件全能核心，主责 JSON 事实图 `Store`（`host/service/cred/vuln/loot/flag/note`）、DAG `frontier`/`is_ready`/`validate_graph` 与状态演化；同时内嵌涵盖 **01**（`_node_schema_errors` 节点 Schema 校验与文件存储模型）、**04**（`cmd_auto`/`cmd_bench`/`cmd_command`/`cmd_fleet`/`cmd_sweep` 调度循环与时限预算）、**06**（`cmd_dispatch` 的 `reason`/`explore`/`verify`/`blindspot`/`brainstorm` 闭环）、**07**（`recall` 模糊召回、`render_history_block`/`render_prompt` 上下文注入、`cmd_setup`/`cmd_teardown`）、**11**（CLI 全量工具、Flag 账本、`cmd_kb`/`cmd_arena` 桥接），以及少量 **05**（`cmd_peers`/`cmd_send`/`cmd_capture` tmux 授权通信）、**09**（`--confirm`/`_check_conclusion_permission`/`_assert_safe_store_root` 护栏）、**10**（`_load_key_pool`/`_rotate_key`/`run_claude`）、**12**（`cmd_view`/`_view_serve` HTML 可视化与实时 HTTP 服务）。

## 04_引擎调度与目标生命周期（6）

- `docker/commander/worker.sh`（776 行）：指挥官一次性执行手 CLI（`spawn`/`kill`/`msg`/`peek`/`list`/`board`/`hint`），管控平台实例上限（exit 3）与 Worker 窗口上限（exit 4）、多 Agent 共享 `.sapper` 符号链接、`--gw glm|ds`/`--engine claude|codex`/`--general` 派发及关机前 `finish_flags`。
- `docker/commander/watchdog.sh`（658 行）：指挥官架构守护循环（15s 巡检），负责崩溃窗口按 cwd `--continue` 重启（Worker 上限 3 次）、弹窗自动确认、带冷却与 6/h 上限的 Key 池跨家族轮换（兼 **10**）及全局 deadline 的 `finish_all` 收尾。
- `docker/commander/entrypoint.sh`（177 行）：指挥官架构容器入口，校验环境与连通性、预置 Claude 信任配置、拉起 `sapper-cmd` 会话注入 bootstrap prompt，并在后台托管与有限次（≤3）重启 `watchdog.sh`（超时后不复活）。
- `docker/entrypoint.sh`（74 行）：无头（`-p`）模式容器入口，完成平台与模型冒烟预检后 `exec sapper bench` 执行多题时限预算循环。
- `docker/entrypoint-tmux.sh`（71 行）：TUI 模式容器入口，初始化配置并启动 `sapper-tui` 会话托管 `supervisor` 窗口（`tmux-drive.sh`），持续监控重建失联会话并 tail 日志。
- `docker/tmux-drive.sh`（363 行）：TUI 模式自愈驱动器 v2，维护待攻题目队列与并行窗口、自动接受确认弹窗与重发卡住 Enter、异常退出重启（每题上限 2 次）、Key 池轮换（兼 **10**）、卡顿 nudge 与完成/超时收尾交 flag。

## 05_跨Worker协作与通信协议（1）

- `lib/arena.py`（212 行）：纯标准库（`urllib`）TSecBench 竞赛平台 API 客户端，封装 `list_challenges`/`start_challenge`/`get_hint`/`submit_flag`/`close_challenge` 5 个端点及 `ENV`+`arena.json` 双源配置（按统一归类口径放于 `05_跨Worker协作与通信协议`，代码职责本质属 **12_报告通知与平台服务API**）。

## 07_上下文管理记忆与旁路（2）

- `lib/sapper-hook.py`（208 行）：Claude Code 旁路 Hook 桥接器，严格仅在当前目录存在 `.sapper/project.json` 时激活（不向上继承），在 `SessionStart` 注入时间与工作记忆提示、在 `UserPromptSubmit` 将 `status`/`history` 截断至 6000 字符并以 `UNTRUSTED DATA` 围栏注入。
- `lib/_settings_patch.py`（256 行）：Claude Code `settings.json` 幂等补丁器，首次修改前生成 `.bak` 备份并通过临时文件 `os.replace` 原子写入，安全增删与校验 `SessionStart`/`UserPromptSubmit` 两条 `sapper-hook.py` 钩子。

## 10_LLM接入池化重试与计量（1）

- `docker/commander/codex-home/config.toml`（16 行）：Codex CLI 共享提供商配置，为 `deepseek` 与 `deepseek-local` 指定 `https://api.deepseek.com/v1`、`wire_api = "chat"`（避免默认 Responses API 400）及 `DEEPSEEK_API_KEY`。

## 13_Prompt与角色协议（7）

- `docker/commander/SKILL.md`（426 行）：战地指挥官常备指令，定义角色边界、调度主循环、`worker.sh` 手册、易题优先与多角度策略、4.6 升级决策表、4.9 模型分级、4.10 侦察先行与将领派发、`commander-state.md` 上下文交接（兼 **03**）及故障处置手册。
- `templates/blindspot.md`（59 行）：盲点分析模板，指示基于事实图识别 3–7 个高风险未验证假设与信息缺口并输出 JSON（含防注入声明）。
- `templates/brainstorm.md`（62 行）：头脑风暴模板，生成 `{max_options}` 个实质性不同的备选策略（覆盖保守与激进）及工作量/取舍 JSON。
- `templates/command.md`（77 行）：多题战区指挥官模板，基于全局 Board 输出 `work`/`hire`/`fire`/`stop` 调度决策 JSON 与并发/止损纪律。
- `templates/explore.md`（142 行）：执行器探索模板，规范单 Intent 的侦察/利用/取证、三层文档（`title`/`description`/`doc`）、Typed Facts、`kb`/`recall` 复用、立即交 flag 及目标输出防注入。
- `templates/reason.md`（117 行）：单题指挥官推理模板，依据图状态与时间预算判定 Goal 完成或提出至多 `{max_intents}` 个高价值不重叠 Intent 的 JSON 契约。
- `templates/verify.md`（48 行）：验证器模板，要求用最小只读命令复核 `flag`/`cred`/`vuln` 声称（严禁重复提交 flag）并输出 `{"verified", "issues"}` JSON。

## 14_知识库与内置Skills资产（59）

- `lib/kb.py`（209 行）：零依赖离线共享知识库引擎，管理 `kb/entries/kbNNN.json` 增查列，支持中英文 token 重叠检索（标题权重 ×2，并计入描述/标签/正文前 500 字）与 Markdown 导入。
- `SKILL.md`（296 行）：`sapper` 主 Skill 资产，完整说明事实图模型、渗透扩展、严格单项目 `.sapper/` 作用域、CLI 速查、`peers`/`view`/`dispatch`/`auto` 用法及 prompt-injection 风险警示。
- `skill/SKILL.md`（119 行）：`/sapper-setup` 项目初始化 Skill 资产，说明单项目 opt-in 初始化、tmux peer 显式授权流、`teardown` 撤销及自动执行安全护栏。
- `kb/entries/kb001.json` – `kb/entries/kb056.json`（**56** 个文件）：内置离线渗透与比赛元策略知识条目，统一 8 字段（`id`/`title`/`description`/`detail`/`commands`/`tags`/`source`/`created_at`）。内容区间覆盖：
  - `kb001`–`kb009`：Web 侦察与常见漏洞（信息收集、SQLi、文件上传、SSTI、PHP 反序列化、SSRF、命令注入/RCE、XXE、JWT）
  - `kb010`–`kb019`：凭据与后利用基础（弱口令、凭据复用、Linux/Windows 提权、容器/K8s 逃逸、内网横向、Web CVE 速查、git 泄露、数据库后利用、flag 藏点）
  - `kb020`–`kb028`：比赛元策略与 Agent 架构（卡壳协议、往届冠军 Cairn、上下文防膨胀、停损、成本并发与模型选择、赛制 API、多智能体博弈、六大架构模式、工具链清单）
  - `kb029`–`kb039`：AI/云/协议/Web 进阶（AI 基础设施、云安全、产品向 CVE 卷二、反弹 shell、隧道代理、字典位置、AD 域渗透、服务弱配置、逻辑越权、请求头绕过、Cookie/Session）
  - `kb040`–`kb049`：杂项与专题靶机（Misc/Crypto/Pwn 速查、爆破验证码、应急反制面发现、vm2/JS 沙箱逃逸、ComfyUI 组合拳、initcode 注入、LDAP、多 flag 穷举位）
  - `kb050`–`kb056`：CVE/扫描与盲打收尾（中间件 RCE、反序列化、版本指纹、nuclei 打法、2024–2026 二代高频 CVE、字面 payload、不出网 RCE 后利用）
  - 高频标签：`web`(17)、`meta`(9)、`cve`(7)、`recon`(7)、`rce`(6)、`architecture`(3)、`lateral`(3)、`network`(3)、`post`(3)、`privesc`(3)、`strategy`(3)、`ai`(2)、`auth`(2)、`bruteforce`(2)、`cloud`(2)、`cred`(2)、`deser`(2)、`misc`(2)、`pivot`(2)、`post-exploit`(2)、`sandbox`(2)、`windows`(2) 等共 63 个标签。
