---
title: 本章小结
---

- Mathlib 是 Lean 4 的单一数学库。它包含 8712 个文件、240 万行代码和约 27.3 万个定理。Mathlib 最初于 2017 年为 Lean 3 开发，于 2023 年 7 月迁移到 Lean 4，并通过拉取请求持续增长，这些请求经 CI 检查、维护者审核后由机器人合并。
- 文件按学科放在33个顶层文件夹中。`Data`存放基本类型，`Basic`存放所有领域共用的对象，`Tactic`存放策略。模块的名称就是其文件的路径。
- 导入图中，每个文件都有一条指向它所导入的每个文件的边，而且没有环（@def:mlib-import-graph）。文件的深度是从它出发的最长路径的长度（@prop:mlib-depth），通过一次遍历每个文件的搜索算出（@alg:mlib-count）。在锚点处，平均深度为77.7。
- 窄导入比`import Mathlib`启动得快，但必须能让你用到所需的名称。修改一个底层文件会使数千个文件重新编译。
- 命名空间是名称的前缀（@def:mlib-namespace）。`open`以不同形式缩短名称，而`section`限定`open`和`variable`。点表示法`e.f`代表`C.f e`，其中`C`是`e`的类型头（@def:mlib-dot-notation），所以`h.le`就是`le_of_lt h`（@prop:mlib-dot-notation）。
- 命名约定根据一个命题生成名称（@def:mlib-naming-convention）：先写结论，再写`_of_`，最后写假设。定理用`snake_case`，类型和命题用`UpperCamelCase`，数据用`lowerCamelCase`。
- 检查器会检查文档字符串、行长度、未使用的参数，以及化简的标准形式。旧名称会作为已弃用的别名保留一段时间。每个事实只陈述一次，采用最一般的形式，放在能讲通的最底层文件中。
