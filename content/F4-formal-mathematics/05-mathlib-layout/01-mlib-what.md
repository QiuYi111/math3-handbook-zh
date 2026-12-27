---
title: 什么是 Mathlib
---

没有库的证明助手也可以检查证明，但每个用户都必须先自己定义实数，再从头建立线性代数。库把这项工作做一次，所有用户都可以用。

**Mathlib** 是 Lean 4 的数学库。它是 GitHub 上的一个仓库，由志愿者社区编写和审查，包含定义、带证明的定理和策略。本书的项目 math3-lean 依赖于 Mathlib 的一个固定版本，即锁定版本：标签 `v4.36.0`，2026-11-16 的提交 `fc4f59e5`。本章中的每个数字都是按这个锁定版本统计的。

## 它的规模有多大

Lean 程序可以读取环境，也就是导入的所有模块带来的声明表。下面的程序统计名字以`Mathlib`开头的模块中的声明数，并跳过 Lean 自己使用的名称，例如某个`match`的辅助定义：

```lean
open Lean in
#eval show CoreM Unit from do
  let env ← getEnv
  let mut thms := 0
  let mut defs := 0
  let mut other := 0
  for (n, c) in env.constants.map₁.toList do
    if n.isInternalDetail then continue
    let some i := env.getModuleIdxFor? n | continue
    unless (`Mathlib).isPrefixOf env.header.moduleNames[i.toNat]! do continue
    match c with
    | .thmInfo _ => thms := thms + 1
    | .defnInfo _ => defs := defs + 1
    | _ => other := other + 1
  IO.println s!"theorems {thms}, definitions {defs}, other {other}"
```

```text
theorems 272821, definitions 76734, other 13664
```

其他声明是归纳类型、构造函数、递归器和公理，实例也算作一个定义。环境共有 11125 个模块，其中 8713 个属于 Mathlib：即`Mathlib`文件夹中的 8712 个文件，以及导入所有其他文件的`Mathlib.lean`文件。这些文件共 2 368 060 行，包括注释和空行。截至锁定版本，Mathlib 的 git 历史中有 877 个作者名的提交。

## 它怎样增长

数学库始于2017年夏季，当时Lean 3系统的核心库从系统仓库中迁移到了一个新的仓库。最初由卡内基梅隆大学的马里奥·卡内罗和约翰内斯·霍尔兹领导[@mathlib2020]。两年后，该库拥有14万行代码（不含注释和空行），有73名贡献者和11名维护者。

Lean 4 与 Lean 3 不兼容，因此库必须迁移。社区编写了工具 mathport，把 Lean 3 文件翻译成 Lean 4，再由人们逐个文件修正它的输出。2022 年秋天，这项工作成为一项有组织的协作 [@baanen2025]，移植于 2023-07-16 宣告完成 [@mathlibport2023]。移植后，工作在 Mathlib 4 中继续，原来的 Lean 3 库改称 mathlib3 并已归档。@fig:mlib-growth展示了这两个库。

::: figure fig:mlib-growth {fig=f4-mlib-growth width=0.8}
mathlib3 和 Mathlib 4 中 Lean 代码的行数（含注释），从 2017 年到锁定版本，根据两个仓库的 git 历史每六个月统计一次。色带表示移植阶段。两条曲线在那里重叠，因为这些文件同时存在于两个库中。
:::

## 一个库

库可以是一个小核心，上面叠加许多独立项目。Mathlib 走了另一条路。Mathlib 第一篇文章的作者写道，数学家们没有在通用核心库上构建自己的项目，而是“把各自的项目彼此整合，并与 Mathlib 本身整合”[@mathlib2020]。关于群的新结果放进群的文件夹，而不是单独的包。

一家图书馆有成本与收益。成本是：每次变更必须确保全部8712个文件正确，而对基本文件的修改会使Lean重新检查成千上万个文件（第5.3节）。收益是：每个引理仅存在于一处且名称唯一，线性代数中的证明可以直接使用拓扑学的引理，无需在两个图书馆之间建立桥梁。第5.6节将再次提及这一原则。

## 如何一项改变得以实施

对 Mathlib 的修改沿@fig:mlib-review进行。作者在分支上工作，并在 GitHub 上发起拉取请求。持续集成程序（CI）会在改动存在时构建整个库，运行第 5.6 节的检查器，并运行测试。审阅者提出意见，作者修改分支，直到双方意见一致。然后由维护者批准。2025 年，Mathlib 约有 30 名维护者，每人负责某些领域 [@baanen2025]。最后一步由机器人 bors 完成：它在当前 master 分支上重新构建这次改动，只有构建成功才合并。

::: figure fig:mlib-review {fig=f4-mlib-review width=1.0}
修改进入 Mathlib 的流程。CI 在每个拉取请求版本上构建库，运行检查器和测试。审阅者要求修改时，作者回到分支。维护者批准后，机器人 bors 再次在 master 上构建这次改动，并合并。
:::

2025 年的论文统计，同时约有 1500 个未关闭的拉取请求 [@baanen2025]。每个请求都要等审阅者，所以遵循本章规范的小型拉取请求能更早被接受。

## 锁定版本

Mathlib 每天都在变，所以项目会固定一个版本，math3-lean 也是这样，用它的锁定版本，需要时再换到新版本。本书的代码清单在锁定版本上可以编译。用更新的版本时，大部分仍能编译，其余的会失败，报错信息里会点明变化（第 5.6 节）。

::: check chk:mlib-what
1. 为什么本节的程序跳过使`isInternalDetail`为真的名字？
2. 定理的数量约为定义数量的 3.5 倍。请根据数学库的构建方式给出一个理由。
3. CI 已经构建过一次，为什么 bors 还要再构建？
:::
