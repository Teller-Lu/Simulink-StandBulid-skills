# Simulink-StandBuild-skills

> Claude Code plugin：把团队 Simulink 建模规范沉淀成 skill，让 AI 按规矩搭模型，不再"奇形怪状"。

---

## 解决什么问题

让 Claude 等 AI 代理在搭建 / 编辑 Simulink 模型时，**先读项目规则，再动手**。规则覆盖：

- 信号 / 块 / 子系统 / 标定量的**命名规范**
- 模型**分层与子系统/引用模型策略**
- **求解器、步长、数据类型**等仿真配置
- 准入**模块库白名单**
- 代码生成相关约束（如适用）

---

## 为什么不直接用官方 simulink-agentic-toolkit

- MathWorks 官方 `simulink-agentic-toolkit` 要求 **MATLAB R2023a 及以上**
- 本团队开发环境基于 **R2016b 和 R2022b**，无法直接使用其 `model_edit` / `model_read` 等 MCP 工具
- 因此本 plugin 自建一套**版本兼容**的规则与脚本，依赖 R2022b/R2016b 通用 API（`find_system` / `get_param` / `LineHandles` / `PortConnectivity` 等）

---

## 包含的 skill

| skill | 状态 | 用途 |
|---|---|---|
| `simulink-build-baseline` | v0.1 骨架 | 命名 + 分层 + 求解器三件套基线 |
| `simulink-naming-rules` | 规划中 | 单列命名规范（用户已有总结） |

将来按需扩展 `simulink-architecture` / `simulink-solver` / `simulink-lint` 等子 skill。

---

## 目录结构

```
Simulink-StandBuild-skills/
├── .claude-plugin/                # plugin 元数据
│   ├── marketplace.json
│   └── plugin.json
├── skills/
│   └── simulink-build-baseline/
│       ├── SKILL.md
│       └── references/            # 规则文档（命名/架构/求解器/API 速查/规则来源）
├── scripts/                       # 多 skill 共享的 MATLAB 脚本
├── templates/                     # 子系统 / init.m 模板
├── docs/learning/                 # "从现有模型学规则"过程留档
├── CLAUDE.md                      # AI 进入本项目必读
├── README.md / LICENSE / CHANGELOG.md
└── .gitignore
```

---

## 安装方法（用户）

待第一版稳定后 push 到 GitHub，然后在 Claude Code 中：

```
/plugin install Teller-Lu/Simulink-StandBuild-skills
```

随后 plugin 内所有 skill 以 `Simulink-StandBuild-skills:<skill-name>` 命名空间被触发。

---

## 维护与协作

- 本项目位于多 AI 共享目录，**由 Claude（CC系统Agent）负责维护**
- 版本控制：纯 git，不写本地 sync 脚本
- 文件分级：L1（指令/规则文件，改前请示用户）/ L2（普通工作文档）
- 文档变更标记：遵循 [变更标记规范](../../../Claude/md/变更标记规范.md)

