# VibeDevOps — vibe coding，但不放弃理解

> 触发词：`/vibedevops`、`看懂 AI 改动`、`项目地图`、`变更摘要`、`复述测试`、`交接架构`、`HANDOFF`、`生产就绪体检`
>
> 🇬🇧 [English Version](README.en.md) · 前身：`flow-skill`（`/flow` 工作流编排器，仍在本仓库 `skills/flow/`）

**vibe coding 的速度可以全拿，理解不能全丢。** VibeDevOps 把"理解"和"生产保障"从感觉变成流程和文件：

- **变更解释契约** —— 每次改动前后，AI 被迫输出可读的方案与摘要
- **三阶段理解进阶** —— 从"被动看懂"到"主动掌控"的可执行路线
- **跨 agent 交接架构** —— `AGENTS.md` + `HANDOFF.md` + ADR + 厂商指针，让理解固化进仓库，任何 agent 秒接续
- **生产级保障包** —— 密钥基线（Push protection → gitleaks → sops+age，零依赖优先）/ CI 三件套 / 回滚预案 / 监控清单，模板化机械防线，不靠自觉
- **`/vibedevops 体检`** —— 生产就绪 0–100 评分，一键看清你的 vibe 项目敢不敢上线

搭配本仓库的 `/flow`（工作流主干：思考→计划→实现→自检→出活→部署→复盘）使用：**flow 管"活怎么干完"，vibedevops 管"你和下一个 agent 还懂不懂这个项目"。**

---

## 30 秒体检：你的 vibe 项目敢不敢上线？

一条命令，对任意 git 仓库按 7 个维度（测试/CI/密钥/监控/回滚/环境/交接）打 0–100 分并输出缺口清单：

```bash
curl -fsSL https://raw.githubusercontent.com/iPythoning/VibeDevOps-skill/main/skills/vibedevops/scripts/health-check.sh | bash -s -- /path/to/your/repo
```

< 60 分的项目，出事只是时间问题——先按缺口清单从上往下补。

不止是评分，还能当**门禁**：`--min 60` 低于阈值退出码 1，挂进 pre-push 或 CI，分数不够直接拦：

```bash
./health-check.sh --min 60 . || { echo "生产就绪分不达标，禁止 push"; exit 1; }
```

## 分层采用路线（不用一次全上）

| 层 | 成本 | 内容 | 解决什么 |
|---|---|---|---|
| **L0** | 5 分钟，零改动 | 变更解释契约（提需求时追加固定指令） | 「AI 改了什么我完全不知道」 |
| **L1** | 半小时 | 交接三件套：`AGENTS.md` + `docs/HANDOFF.md` + `docs/adr/` | 「换个 agent / 换个会话就失忆」 |
| **L2** | 半天 | 生产保障包：密钥 pre-commit 拦截、CI 三件套、RUNBOOK 回滚 | 「密钥泄露 / 上线靠祈祷 / 出事不会回滚」 |
| **L3** | 按需 | 构建门禁三级路由（CI 额度→构建机→本机兜底+补验欠账） | 本机跑不动 / CI 额度耗尽 / 构建机不稳（中国开发者常态） |

先跑体检，按缺口决定上哪层——不要从头读到尾。

---

## 一、变更解释契约（零成本，马上可用）

每次让 AI 动手，在需求后面追加这段固定指令：

> 改动前，先告诉我你打算改哪些文件、每个文件改什么、为什么，等我确认再动手。
> 改动完成后，请输出：① 变更文件清单 ② 每个文件改动的一句话说明 ③ 如果涉及多个文件，说明它们之间的调用关系 ④ 如果引入了新的目录或文件，说明它在项目结构中的位置。

配套动作：改动后跑 `git diff`，让 AI 逐段解释。diff 是性价比最高的学习材料——真实、具体、就是你自己的代码。

---

## 二、三阶段理解进阶路线

| 阶段 | 时间 | 核心 | 关键动作 |
|---|---|---|---|
| 一、让 AI 被迫"解释" | 第 1–2 周 | 不改变自己，先改变下的指令 | 上面的变更解释契约 + 逐段读 `git diff` |
| 二、建立项目地图 | 第 2–4 周 | 黑盒文件夹 → 脑子里的地图 | `tree -L 3` 概括每层职责 · 从入口沿调用链走主流程 · 画依赖框图，每次改动后更新（活文档） |
| 三、小步验证 | 第 4 周起 | 用工程习惯固化理解 | 小步提交（每个 commit 说清为什么存在）· **复述测试**（不看解释自己讲，AI 纠正）· **预测练习**（先猜会动哪几个文件，猜错即盲区） |

---

## 三、跨 agent 交接架构

对话里的理解会随上下文压缩蒸发；落盘的不会。这套架构让任何厂商的 agent（Claude / Codex / Cursor / Gemini / Windsurf / Kimi）进任何仓库都能秒接续：

| 文件 | 作用 |
|---|---|
| `AGENTS.md` | **唯一权威协作守则**：接续三步、收尾三件套、验证命令、Git 纪律、反模式。所有厂商文件只是指针，冲突时以它为准 |
| `docs/HANDOFF.md` | 交接状态板：当前目标 / 已完成 / 进行中（含文件位置）/ 已知坑 / 下一步 / 验证方式 |
| `docs/adr/` | 架构决策记录，治"忘了为什么这么改"。对话里想通但没落的决策，等于没发生过 |
| 厂商指针 | `CLAUDE.md` / `GEMINI.md` / `.cursorrules` / `.windsurfrules` / `.github/copilot-instructions.md` 全部指向同一份 AGENTS.md |

**一键部署（幂等、非破坏性）：**

```bash
# 1. 编辑脚本里的 REPOS 数组，填入你的仓库路径
# 2. 先 dry-run 看清单
./skills/vibedevops/scripts/deploy-handoff.sh --dry-run
# 3. 确认后落笔（只新增不覆盖；已有文件备份 .bak 后追加指针；每仓库单独提交可 revert）
./skills/vibedevops/scripts/deploy-handoff.sh
```

部署纪律与踩坑记录（macOS bash 3.2 `set -u` 空数组坑、`.gitignore` 忽略 `docs/` 需 `git add -f`、`index.lock` 残留等）见 [skills/vibedevops/SKILL.md](skills/vibedevops/SKILL.md)。

---

## 四、生产级保障包（上线前后的机械防线）

Vibe Coder 的典型事故不是看不懂代码，而是密钥泄露、没有 CI、上线靠祈祷、出事不会回滚。所有保障都是**模板 + 脚本 + AGENTS.md 规则**三件套——不靠自觉维持。

### 密钥与安全基线（零依赖优先）

防线按依赖成本从零到高排列，规范全文见 [templates/security/SECRETS.md](skills/vibedevops/templates/security/SECRETS.md)：

- **第 0 层（零安装）**：GitHub Push protection + Secret scanning——服务端强制，忘不掉、绕不过
- **第 1 层（单二进制）**：gitleaks pre-commit 拦截（→ 兜底正则）；真 `.env` 永不入库
- **第 2 层（solo 默认）**：sops + age 把部署密钥加密进 git——零服务依赖、离线可用，repo secrets 收敛为一个 age 私钥
- **漏了能救**：先轮换后清理（`git filter-repo`）→ 查调用日志 → 落 ADR
- **团队化之后**才升级 [Infisical](https://github.com/Infisical/cli)（集中托管/按权限分发/运行时注入）；两套密钥体系比没有体系更糟，二选一

### CI 三件套（[templates/ci/](skills/vibedevops/templates/ci/)）

`pr-check.yml`（密钥扫描 + lint/type/test/build）· `deploy.yml`（合并 main 后重验 + 单次构建不可变制品 + provenance/SBOM + OIDC + 功能层 smoke/canary + 失败自动回滚）· 回滚标准动作见 RUNBOOK

### 回滚与事故应急（[RUNBOOK.template.md](skills/vibedevops/templates/RUNBOOK.template.md)）

上线即留退路（先写"这步怎么 revert"）· 数据库迁移先备份 + expand-contract 两次部署 + AI 生成的破坏性 SQL 逐行人工过目 · 事故三板斧（止损→定位→blameless 5-why 复盘落 ADR）

### 监控与环境（[production-checklist.md](skills/vibedevops/templates/production-checklist.md)）

监控四件套（真实 `/health`、Sentry、可用性监控、告警到人）· 环境可复现验收标准"新机器 clone 到跑通 ≤ 5 分钟" · [renovate.json](skills/vibedevops/templates/renovate.json) 依赖周更（major 单独人工过目）

### `/vibedevops 体检` —— 生产就绪评分

对任意仓库按 7 个维度（测试 15 / CI 15 / 密钥 20 / 监控 15 / 回滚 10 / 环境 10 / 交接 15）打 0–100 分并输出缺口清单。评分规则见 [SKILL.md](skills/vibedevops/SKILL.md) 第六节；独立可跑的体检脚本（支持 `--json`）：[scripts/health-check.sh](skills/vibedevops/scripts/health-check.sh)。

### 弱网 / 资源受限环境（[templates/build-gate/](skills/vibedevops/templates/build-gate/)）

构建门禁三级路由：CI → 专用构建机 → 本机兜底，额度耗尽自动降级；**本机兜底通过 ≠ 结案，只是欠账**——销账内嵌在下一次构建启动时自动补验（不依赖 cron）。**任何门禁默认 10 分钟硬上限**（超时强杀留证，修构建不许调上限），npm/pip 国内源运行时注入 + 命名缓存卷（实测热缓存耗时减半）。专治 CI 额度静默失效、本机性能不足、构建机连通不稳、Docker Hub 拉不动。

---

## 五、/flow —— 工作流主干（原 flow-skill）

把手头零散的命令收口成一条主力链。只写任务真正需要的最少代码，但绝不砍校验/错误处理/安全/可访问性。**ponytail 按需轻量启用**：默认不挂载——实测默认全程压舱（full/ultra）会持续压制输出质量；确实需要抑制过度工程时显式 `/ponytail lite`。

| # | 阶段 | 目标 | 主命令 | 备选/补充 | 产出 | 关卡 |
|---|---|---|---|---|---|---|
| 0 | 压舱（可选） | 抑制过度工程 | 默认不启用 | 需要时显式 `/ponytail lite` | — | — |
| 1 | 思考 | 把需求/方案逼清楚 | `/office-hours` | `/grill-me`（拷问计划） · `/council`（多方案抉择） | 需求/决策记录 | — |
| 2 | 计划 | 出可执行计划 | 小改 `/plan` · 新特性 `/prp-prd`→`/prp-plan` | `/autoplan`（自动跑评审，需先有 plan） | plan 文件 | ✋ 计划须你确认才动代码 |
| 3 | 实现 | 最小可用代码+测试 | `/tdd`（RED→GREEN→REFACTOR） | `/prp-implement`（plan 驱动+每步验证） | 代码+测试 commit | — |
| 4 | 自检 | 机械门+过度工程+正确性 | `/verify` → `/ponytail-review` → `/code-review` | `/quality-gate`（快速 lint/type/test） | 报告+删除清单 | ✋ 红的必须先修 |
| 5 | 出活 | commit → PR | `/prp-commit` → `/ship` | 手工 git（只 `git add -u`/逐文件） | PR | ✋✋ 出 PR 前 `git diff --stat` 自查 |
| 6 | 部署 | 上线+盯线上 | 合并 main → 推广不可变制品 → canary | 项目专用 deploy.sh | 生产+监控 | 自动；功能门失败自动回滚 |
| 7 | 复盘 | 沉淀+还债 | `/retro` + `/ponytail-debt` | `/benchmark`（性能回归） | 复盘+债账 | — |

**两条线（按改动体量选）：**

- **快速线**（bugfix/小改）: `2 /plan` → `3 /tdd` → `4 /verify`+`/ponytail-review` → `5 /prp-commit`+`/ship` → 合并 main 后 `6 CD` 自动执行
- **完整线**（新特性）: `1 /office-hours` → `2 /prp-prd`→`/prp-plan`（或 `/autoplan`） → `3 /tdd` 或 `/prp-implement` → `4 /code-review`+`/ponytail-review`+`/verify` → `5 /ship` → 合并 main 后 `6 CD` 自动执行 → `7 /retro`

**安全关卡（铁律）：** 计划未经确认不动代码 · 禁 `git add -A`，出 PR 前 `git diff --stat` 自查 · PR CI 全绿才合并 · 合并 main 后 CD 自动部署并验证到功能层（发真实请求看回复），失败自动回滚。需要延迟发布就延迟合并，不在合并后追加人工审批。

**开源生态映射：** `/flow` 每个环节都对应成熟开源工具——计划 [adr-tools](https://github.com/npryce/adr-tools) · 实现 [Jest](https://github.com/jestjs/jest)/[pytest](https://github.com/pytest-dev/pytest) · 自检 [ESLint](https://github.com/eslint/eslint)/[SonarQube](https://github.com/SonarSource/sonarqube) · 出活 [semantic-release](https://github.com/semantic-release/semantic-release)/[changesets](https://github.com/changesets/changesets) · 部署 [Argo CD](https://github.com/argoproj/argo-cd)/[Flux](https://github.com/fluxcd/flux2) · 金丝雀 [Flagger](https://github.com/fluxcd/flagger)/[Argo Rollouts](https://github.com/argoproj/argo-rollouts) · 压测 [k6](https://github.com/grafana/k6)。`/flow` 的价值不是取代它们，而是串成一条**有安全关卡、有上下文记忆、有复盘沉淀**的完整工作流。

完整细节见 [skills/flow/SKILL.md](skills/flow/SKILL.md)。

---

## 安装

### 1. 克隆仓库

```bash
git clone https://github.com/iPythoning/VibeDevOps-skill.git
```

### 2. 安装到各 Agent

**Claude Code:**
```bash
mkdir -p ~/.claude/skills
cp -r VibeDevOps-skill/skills/vibedevops ~/.claude/skills/
cp -r VibeDevOps-skill/skills/flow ~/.claude/skills/
```

**Kimi Work / Daimon:**
```bash
# 使用 symlink 保持同步
ln -s ~/VibeDevOps-skill/skills/vibedevops \
  ~/Library/Application\ Support/kimi-desktop/daimon-share/daimon/skills/vibedevops
ln -s ~/VibeDevOps-skill/skills/flow \
  ~/Library/Application\ Support/kimi-desktop/daimon-share/daimon/skills/flow
```

**通用方式（推荐）:** 统一源 + 各 agent 目录 symlink，或直接跑一键脚本：

```bash
cd VibeDevOps-skill && ./install.sh
```

安装脚本会把 Claude、Codex、OpenCode/OpenChamber、Cursor、Gemini、Qwen、Windsurf 的全局入口收敛到 `~/AGENTS.md`，并用符号链接同步 VibeDevOps/Flow skills。已有厂商配置会保留，首次补写前自动备份；OpenCode 官方全局入口 `~/.config/opencode/AGENTS.md` 直接链接唯一规则源。

它还会向 OpenChamber/OpenCode 注册 `Reasonix-Go`、`Kimi-Code`、`Kimi-K3`、`DeepSeek-Pro` 和 `Fallback-Auto`。日常按任务选择固定 Agent，只有额度、限流或上游不可用时才按 [模型路由规则](skills/vibedevops/references/model-routing.md) fallback；OmniRoute Auto 仅作最后保障。

### 可选：安装原生 Reasonix 常驻运行时

已安装 `reasonix` CLI 时，可同时配置 OpenCode Go Provider、85% compaction 阈值和本机常驻服务：

```bash
./install.sh --with-reasonix-runtime
```

macOS 使用 `launchd` KeepAlive，Linux 使用 `systemd --user` Restart 并由该显式安装选项授权启用 user lingering；服务只监听 `127.0.0.1:8787` 并验证 `/healthz`。API Key 安全写入 `~/.reasonix/.env`，不会进入仓库、进程参数或服务文件。完整说明见 [Reasonix runtime 模板](skills/vibedevops/templates/reasonix-runtime/README.md)。

### 可选：安装镜像容量守卫

```bash
./install.sh --with-image-lifecycle
```

本机每天清理 7 天前、未被任何容器引用且不在每仓库最新 5 份内的 Docker 镜像与 build cache；禁止 `docker image rm --force`，不碰 volume。`docker builder prune --force` 只关闭交互确认，仍只清理超过保留期的未使用 cache。生产模板还会在构建前重试清理欠账并执行容量门禁，在发布后保护 current/LKG 与 `production`/`rollback` tag；GHCR 每日 retention 保留最新 30 个 versions、生产/回滚 tag 与 6 小时新构建窗口。见 [镜像生命周期模板](skills/vibedevops/templates/image-lifecycle/README.md)。

生产模板采用固定容灾顺序：局域网 Xserver 构建优先，失败切 Mac；构建出的同一份 `linux/amd64` 制品先由 GitHub hosted runner 推送 GHCR，失败才由 Xserver 推送；云端始终只按 digest 部署。为避免离线 self-hosted job 无限排队，需配置只读的 `VIBEDEVOPS_RUNNER_READ_TOKEN`，并给两台专用 runner 设置 `xserver` / `mac-builder` label；全链路从 workflow 创建时间起 1800 秒为硬上限，超时不解除回滚租约。详见 [构建门禁模板](skills/vibedevops/templates/build-gate/README.md)。

需要本机每天治理个人账号下全部 GHCR packages 时，先通过 GitHub 明确授予 `delete:packages`，再运行 `./install.sh --with-ghcr-retention`；普通 Docker 守卫不会隐式扩大 token 权限。

### Docker 镜像

仓库根目录的 `Dockerfile` 是本机、Xserver 和 CI 的唯一镜像定义。Mac fallback 显式构建生产架构，Xserver 从同一 Git commit 原生构建：

```bash
# Mac fallback 与 Xserver 使用同一入口
./skills/vibedevops/templates/build-gate/build-container-image.sh \
  --tag vibedevops-skill:local
```

镜像以非 root 用户运行，默认在 `8080` 提供 `/healthz`，并包含完整 skill、安装器和体检脚本。构建入口优先使用 DaoCloud 大陆基础镜像与 Alpine 官方列表收录的阿里云公共包镜像，150 秒失败后同时切换 Public ECR 与 Alpine 官方 CDN；两条基础镜像路径固定同一 `sha256`。禁止在两台机器分别维护 Dockerfile，所有生产构建必须来自 Git checkout，本机 cache 只能提速、不能成为正确性依赖。

`install.sh` 还会把仓库内的 `skills/vibedevops/templates/global-agent-devops.md` 受管区块幂等同步到 `~/AGENTS.md`，再让 Claude、Codex、OpenCode/OpenChamber、Cursor、Gemini、Qwen 与 Windsurf 共用这一个入口。规则来自 GitHub checkout，新机器不需要预先手写本机规则。

本仓库自身也遵循同一条链：PR 门禁通过并合并 `main` 后，CI 自动从 `VERSION` 与 `CHANGELOG.md` 发布对应 GitHub Release；发布验证失败时仅回滚本次新建的 Release/tag，不触碰既有版本。

---

## 仓库结构

```
├── skills/
│   ├── vibedevops/          # 理解层 + 治理层 + 生产保障（本仓库主力）
│   │   ├── SKILL.md
│   │   ├── templates/       # AGENTS.md / HANDOFF.md / ADR / RUNBOOK / 厂商指针
│   │   │   ├── security/    # 密钥基线：SECRETS.md（含 Infisical）、pre-commit、env.example
│   │   │   ├── ci/          # pr-check.yml / deploy.yml（GitHub Actions 骨架）
│   │   │   ├── build-gate/  # 弱网/资源受限环境：构建门禁三级路由 + 补验欠账
│   │   │   ├── reasonix-runtime/ # 原生 Reasonix Provider + launchd/systemd 常驻模板
│   │   │   ├── image-lifecycle/ # 本机/部署机 Docker + GHCR retention
│   │   │   ├── production-checklist.md  # 监控四件套 + 环境可复现
│   │   │   └── renovate.json            # 依赖更新基线
│   │   ├── references/     # 模型路由与 CI/CD 最佳实践
│   │   └── scripts/
│   │       ├── deploy-handoff.sh   # 跨仓库批量部署（幂等，--dry-run）
│   │       ├── health-check.sh     # 生产就绪体检（0–100 + 缺口清单，--json）
│   │       ├── test-health-check.sh # CI/CD 评分正反例 fixtures
│   │       ├── test-install.sh      # 全局规则入口与 skills 安装 fixtures
│   │       ├── test-reasonix-runtime.sh # 原生 Reasonix 跨平台安装 fixtures
│   │       └── test-image-lifecycle.sh # 镜像保护与删除边界 fixtures
│   └── flow/                # 工作流主干（原 flow-skill）
│       └── SKILL.md
├── .github/workflows/ci.yml # 仓库自身 PR/main 机械门禁
├── Dockerfile / .dockerignore # 本机、Xserver、CI 同源容器构建
├── install.sh
└── README.md / README.en.md
```

---

## 用了这套协议？加个回链

这套 skill 的成功指标不是 star，而是有多少仓库真正在用这套交接协议。如果你的项目用了它，在仓库的 `AGENTS.md` / `CLAUDE.md` 里加一行指针：

```markdown
本仓库协作规则遵循 [VibeDevOps](https://github.com/iPythoning/VibeDevOps-skill) 交接协议。
```

或加徽章：

```markdown
[![VibeDevOps](https://img.shields.io/badge/VibeDevOps-handoff%20protocol-blue)](https://github.com/iPythoning/VibeDevOps-skill)
```

[![VibeDevOps](https://img.shields.io/badge/VibeDevOps-handoff%20protocol-blue)](https://github.com/iPythoning/VibeDevOps-skill)

---

## 支持

如果这个项目帮到了你，欢迎支持：

<a href="https://www.buymeacoffee.com/ipythoning" target="_blank">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" width="160">
</a>

---

## 出品

<p align="center">
  <a href="https://pulseagent.io" target="_blank">
    <img src="https://img.shields.io/badge/Made%20with%20%E2%9D%A4%20by-PulseAgent-orange?style=for-the-badge" alt="PulseAgent">
  </a>
</p>

**[PulseAgent](https://pulseagent.io)** — AI Agent 驱动的产品交付平台

---

## 许可证

MIT with an additional No-Claude restriction. See [LICENSE](LICENSE). Versions published before this change remain available under the MIT License.

---

<sub>关键词：vibe coding 治理 · AI agent 交接协议 · AGENTS.md 模板 · HANDOFF.md · ADR 架构决策记录 · Claude Code / Codex / Cursor / Kimi 协作规则 · AI 编程生产保障 · 密钥防泄露 · CI 额度降级 · 构建门禁 · vibe coding 事故复盘</sub>
