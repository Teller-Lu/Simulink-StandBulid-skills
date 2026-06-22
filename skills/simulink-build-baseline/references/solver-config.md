# 求解器与仿真配置（Solver Config）

> **状态**：占位（v0.1）。规则待用户输入。
> **维护**：本文件 L1，改前向用户请示。

---

## TBD：求解器类型

> 待填：固定步长 vs 变步长选择标准；具体求解器（`ode4` / `ode45` / `FixedStepDiscrete` 等）。

## TBD：步长设置

> 待填：基础采样时间（base rate）、各子系统采样率、是否启用 multi-rate。

## TBD：数据类型策略

> 待填：定点（fixdt）vs 浮点（single / double）的选用规则；是否启用 Embedded Coder 的强类型约束。

## TBD：初始状态与启动

> 待填：是否允许 algebraic loop；初始状态写法约定；warm start vs cold start。

## TBD：仿真停止时间与日志

> 待填：默认 stop time、Signal Logging 配置、Scope 是否纳入提交版本。

## TBD：配置集（Configuration Set）

> 待填：是否用 `Simulink.ConfigSet` 引用同一配置；引用 `.mat` 文件路径约定。
