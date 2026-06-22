---
name: simulink-build-baseline
description: Use when building, editing, or generating MATLAB/Simulink models on R2016b or R2022b. Enforces team baseline conventions for signal/block naming, subsystem hierarchy, solver configuration, and approved library blocks. Always read the references in this skill before placing the first block, and confirm with the user when the rules are silent on a decision. Do NOT use this skill for explaining/parsing existing models (that is a separate read-only task), and do NOT depend on Simulink Agentic Toolkit, model_edit, model_read, or any R2023a+ API.
metadata:
  version: "0.1.0"
  author: Teller-Lu
---

# Simulink Build Baseline

Baseline conventions for building Simulink models in **R2016b / R2022b**.

> ⚠️ 当前版本 v0.1.0：骨架已建，**规则内容待填**。所有 references/*.md 目前是占位，触发本 skill 时若发现规则为空，**先暂停并向用户请示规则来源**，不要自行编造。

---

## When to Use

- 用户要求"搭建 / 创建 / 新建 / 修改 Simulink 模型"
- 用户给出控制策略或被控对象需求，需要落到 `.slx` 文件里
- 已有模型需要按团队规范**重构**（分层、命名、求解器对齐）

## When NOT to Use

- 只是**解读 / 解析**已有模型（用其它专用 skill 或直接调 matlab MCP 跑只读查询）
- 性能调优 / 求解器诊断（用 `matlab-simulink-skills:simulink-solver-profiler-analyzer`）
- 命令行调试单个时间步行为（用 `matlab-simulink-skills:simulink-debug-commandline`）

---

## Hard Boundary

1. **MATLAB 版本**：仅在 R2016b 或 R2022b 下工作，**不假定** R2023a+ 特性
2. **禁用工具**：不调 `simulink-agentic-toolkit` 的 `model_edit` / `model_read` / `model_check` 等 MCP 工具
3. **允许 API**：`find_system`、`get_param`、`set_param`、`add_block`、`add_line`、`LineHandles`、`PortConnectivity`、`Simulink.findBlocksOfType`（R2022b 起可用，R2016b 用 `find_system`）
4. **不污染源模型**：所有改动须先在副本上验证，原模型只在用户明确批准后修改

---

## Workflow

1. **读 references**：开工前**全部读完**本 skill 的 references 文档（清单见下方）。任何一条规则不清晰，**停下问用户**，不要猜。
2. **确认输入**：跟用户对齐三件事——
   - 目标 MATLAB 版本（R2016b 还是 R2022b）
   - 模型类型（控制器算法 / 被控对象 / 测试 harness / 其它）
   - 源模型 / init.m / 环境路径（如果是改造已有模型）
3. **规划结构**：按 `architecture-rules.md` 画出顶层 → 子系统层次草图，先发给用户确认再动手
4. **命名预审**：按 `naming-rules.md` 把所有计划用到的信号 / 块 / 子系统名先列清单，避免边搭边返工
5. **配置求解器**：按 `solver-config.md` 设求解器、步长、数据类型；用具名变量（model workspace 或 init.m），不硬编码
6. **搭建**：用 `add_block` / `add_line` 在脚本里建（不要靠 GUI 拖拽，否则不可复现）；每完成一个子系统跑一次 `find_system` 自检无未连端口
7. **lint 检查**：跑 `scripts/lint_model.m`（位于 plugin 根，路径相对 SKILL.md 为 `../../scripts/lint_model.m`）
8. **交付**：把 `.slx` + 配套的 `init.m` + lint 报告交给用户

---

## References（v0.1 阶段全部为占位）

读取这些 references 之前确认它们已被填充——若仍是 TBD，**先向用户请示规则**：

| 文件 | 用途 | 状态 |
|---|---|---|
| `references/naming-rules.md` | 信号 / 块 / 子系统 / 标定量命名 | 占位 |
| `references/architecture-rules.md` | 分层 / 子系统 / 引用模型 / 总线策略 | 占位 |
| `references/solver-config.md` | 求解器 / 步长 / 数据类型 | 占位 |
| `references/r2022b-r2016b-api.md` | 版本兼容 API 速查 | 占位（含初始示例） |
| `references/rule-provenance.md` | 每条规则的来源（学习模型 / 用户口头 / 官方约定）登记格式 | 占位 |

---

## Guardrails

- **绝不假设**：references 没说的，先问用户，不靠"工程常识"自行决定
- **绝不硬编码数值**：所有可标定量用变量名（如 `Kp_SpeedController` 而非 `0.5`），定义在 model workspace 或 `init.m`
- **绝不绕过 lint**：交付前 `lint_model.m` 必须通过；不通过先修，不要在 SKILL.md 里加豁免条款
- **命名安全字符**：信号 / 块 / 变量名仅用 `a-z A-Z 0-9 _`，不以数字开头，单段不超 32 字符（兼容代码生成）
- **每条规则可追溯**：新规则写入 references 时，必须在 `rule-provenance.md` 登记来源
