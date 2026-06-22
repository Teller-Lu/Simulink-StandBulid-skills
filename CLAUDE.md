# CLAUDE - Simulink-StandBuild-skills

> 本文件是 AI 进入本项目的必读入口。
> 上游：Claude 根级 `D:\Lu.Yao7\VehicleTellerLu\Agent\Claude\CLAUDE.md`（需先读）。

---

## 一、项目目标

把团队 Simulink 建模规范沉淀成 Claude Code plugin，让 AI 在搭建 / 编辑 Simulink 模型时**先读规则、再动手**，根除"奇形怪状、没条理"的模型。

**版本约束**：MATLAB R2016b 与 R2022b。**禁止**依赖 `simulink-agentic-toolkit` / `model_edit` / `model_read` 等 R2023a+ API。

---

## 二、归属与位置

| 项 | 值 |
|---|---|
| 物理位置 | `D:\Lu.Yao7\VehicleTellerLu\Agent\Shared\skills-creator\Simulink-StandBuild-skills` |
| 多 AI 分工 | **归 Claude（CC系统Agent）维护**，与 Codex 项目无协同 |
| 同步机制 | 纯 git；本目录不在 Claude 工作区，**hooks 不触发**，无审计日志 |
| 远端仓库 | `https://github.com/Teller-Lu/Simulink-StandBuild-skills`（待首次 push 后生效） |

---

## 三、子 skill 索引

| skill | 路径 | 状态 |
|---|---|---|
| `simulink-build-baseline` | `skills/simulink-build-baseline/` | v0.1 骨架，规则待填 |
| `simulink-naming-rules` | （规划中） | 用户已有总结，将单独追加 |

将来扩展：`simulink-architecture` / `simulink-solver` / `simulink-lint` 等。

---

## 四、文件权限规则（适配版）

本项目继承 Claude 根级 §八 的权限分级思想，但**简化为两级**（无 L0，无 hooks 强制，仅 AI 行为约束）：

| 级别 | 含义 | 适用文件 | AI 操作要求 |
|---|---|---|---|
| **L1** | 指令 / 规则 / 元数据 | `CLAUDE.md`、`README.md`、`.claude-plugin/*.json`、`skills/*/SKILL.md`、`skills/*/references/*.md`、`scripts/*.m`、`templates/*`、`LICENSE`、`CHANGELOG.md` | 改前向用户请示，改后 git commit 注明变更要点 |
| **L2** | 学习记录 / 临时分析 | `docs/learning/*.md`、`docs/*` 其他、其他临时分析文档 | 可直接修改，git commit 留痕 |

**新增 L1 文件**：先告知用户、得到批准再建。
**删除 / 移动文件**：必须双确认 + `git tag pre-del-<时间戳>-<文件简称>` 兜底。

---

## 五、变更标记规范

`CLAUDE.md` / `README.md` / `SKILL.md` / `references/*.md` 这些**人会反复读**的文档，编辑遵循 Claude 根级 [变更标记规范](../../../Claude/md/变更标记规范.md)：

1. 编辑前：grep 锚点（`color:#228B22` / `color:#B8860B` / `color:#C0392B` / `[!success] 🟢` / `[!warning] 🟡` / `[!danger] 🔴`），**清掉上一轮标记**
2. 本轮改动按规范打标记（短语用 `<span>` / 大块用 callout / 删除用删除线）
3. 任何文件任何时刻最多只带最近一轮的标记

**不适用**：脚本（`.m` / `.ps1`）、模板、`CHANGELOG.md`、git 化的 json 配置。

---

## 六、规则获取流程（"从现有模型学规则"）

由于不能用 R2023a+ 的 `model_edit`，AI 学规则的标准流程：

```
用户给一个模型路径（如 D:\<some-project>\<model.slx>）+ 它的 init.m 和环境
       ↓
AI 用 matlab MCP（R2022b 下）：addpath + 运行 init + find_system / get_param 抽结构
       ↓
AI 在 docs/learning/<日期>-<模型名>.md 留学习过程档
       ↓
AI 在 docs/learning/_pending-rules.md 列"看上去稳定的规律"
       ↓
用户确认 / 修订 / 否决 → 通过的规则写进 skills/.../references/*.md，每条带来源（rule-provenance.md）
```

**禁忌**：不要把单个模型的偶然写法当作团队通用规则；不要绕过用户确认直接改 references。

---

## 七、Subagent 调用约定

继承 Claude 根级 §十二。涉及本项目的常见派活：

| 场景 | 派给 | 备注 |
|---|---|---|
| 新增子 skill / 新增规则文件 | `requirement-agent` → `design-agent` → `develop-agent` → `test-agent` | 走标准四阶段 |
| 解读现有模型抽规律 | `develop-agent`（含 matlab MCP 调用） | 输出 docs/learning |
| 写 lint 脚本 | `develop-agent` → `test-agent` | scripts/lint_model.m |
| skill 安装 / 卸载相关 | `skills-agent` | 维护 Claude 根的 md/Skills.md |

---

## 八、首次发布 checklist（v1.0 之前）

- [ ] `simulink-build-baseline` 至少 3 条经用户确认的规则
- [ ] `scripts/extract_model_summary.m` 在 R2022b 实测通过
- [ ] `scripts/lint_model.m` 能跑通至少 1 条规则的检查
- [ ] README 安装命令实测可用（push GitHub → `/plugin install` 跑通）
- [ ] `simulink-naming-rules`（用户总结版）至少作为草稿入库
