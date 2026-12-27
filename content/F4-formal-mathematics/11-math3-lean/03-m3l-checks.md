---
title: 检查
---

对应关系承诺的不只是一个名字。在中学和本科阶段，对应的声明必须有一个完整的证明，且只使用@def:tac-standard-axioms中的三个标准公理。程序在每次修改时都会检查这一点。

## 公理与 sorry

程序`lake exe checkaxioms`导入各库，并收集包中每个声明的公理。如果某个声明使用了`propext`、`Classical.choice`和`Quot.sound`之外的公理，程序就会失败。公理`sorryAx`即`sorry`留下的痕迹，只允许出现在一处：在`Exercises`中不带标签的声明里，也就是占位实现（stub）中。

::: proposition prop:m3l-axioms-check (checkaxioms 接受什么) {lean="none: a fact about a tool, not a statement in Lean"}
设$d$是主库或`Solutions`中的一个声明。那么`checkaxioms`接受$d$，当且仅当`#print axioms d`列出的每个公理都是`propext`、`Classical.choice`和`Quot.sound`之一。
:::

::: proof
命令 `#print axioms`调用 Lean 的函数 `collectAxioms`，作用于 $d$，并打印结果。程序 `checkaxioms`在包含 $d$和 $d$所用全部内容的环境里，对 $d$调用同一个函数，所以得到相同的列表。当列表中含有不允许的公理 $a$时，它会拒绝 $d$。在 `Exercises`之外，$a$是允许的，当且仅当它是三个标准公理之一。因此，当且仅当打印出的列表中含有其他公理时，$d$被拒绝。
:::

测试库中有一个定理包含`sorry`，另一个定理则多了一个公理，程序据此报告了这些内容。

```text
Math3Test.double_ne_one (Math3Test) uses [Math3Test.fixtureAxiom]
Math3Test.fixtureAxiom (Math3Test) uses [Math3Test.fixtureAxiom]
Math3Test.open_case (Math3Test) uses [sorryAx]
checkaxioms: 26 declaration(s) checked, 3 use an axiom that is not allowed
```

公理依赖于自身，所以测试中的公理也会被报告。有些公理不那么明显。策略 `native_decide`运行编译好的代码并信任其结果，Lean 把这种信任记为一个公理。

```lean
theorem two_pow_ten : (2 : ℕ) ^ 10 = 1024 := by
  native_decide

#print axioms two_pow_ten
```

```text
'two_pow_ten' depends on axioms: [propext, two_pow_ten._native.native_decide.ax_1_1]
```

所以`checkaxioms`拒绝`native_decide`。策略`decide`在核中证明同一事实，唯一用到的公理是`propext`。

## 导入

程序`lake exe checkimports`读取每个文件的`import`行，并与`volumes.json`比对。它只读源代码，所以一秒内就能跑完，而且先于任何构建。一个文件可以导入 Lean、Mathlib、Core、它自己所在的分卷，以及该分卷直接或间接依赖的分卷。没有文件会导入全部`Mathlib`，也没有主库会导入`Exercises`或`Solutions`。测试中有三个故意违反这些规则的文件；程序在这些文件上报告了 8 个问题，其中包括下面这些。

```text
Math3/A1/Bad.lean: import Mathlib: import the narrow Mathlib modules, not `Mathlib`
Math3/A1/Bad.lean: import Math3.A2.Basic: A1 does not require A2 in volumes.json
Math3/Core/Bad.lean: import Math3.F1.Basic: Math3.Core imports only Lean, Std, Batteries and Mathlib
```

## 基准测试

程序`bookexport`本身也需要测试。*基准测试*在固定输入上运行程序，并把输出与仓库中保存的文件（基准文件）比对。输入是测试模块`Math3Test.Fixture`，其中每个状态各有一个声明；基准文件是`tests/golden/fixture.json`。程序不写时间戳，并会对其条目排序，所以相同的输入得到逐字节相同的文件。改动`bookexport`如果改变了输出，测试就会失败，直到有人在同一个拉取请求中特意更新基准文件。

## 检查的步骤

**持续集成**是指在每次提出变更时，合并之前，在一台干净的机器上运行该项目的全部检查。在 math3-lean 中，一个 Shell 脚本`scripts/ci.sh`按顺序运行所有检查，并在第一次失败时停止。GitHub 在每个拉取请求上运行该脚本，项目也会在服务器上手动运行同一脚本。@fig:m3l-ci展示了这些步骤。

::: figure fig:m3l-ci {fig=f4-m3l-ci width=1.0}
`scripts/ci.sh`的各步骤按顺序排列，以及在一次运行中每一步所用的秒数；这次运行在固定的提交上进行，并保留了之前运行的编译文件。第一步在主库和 Solutions 中搜索连字符，以及`sorry`、`axiom`和`native_decide`这类绕过检查的写法。公理检查和导入检查也会在必然失败的文件上各运行一次，这样检查本身坏了也不会悄悄通过。
:::

主库用`--wfail`构建，它把每个警告变成错误。因此含`sorry`的文件会构建失败，使用已弃用名称的文件（第 11.4 节）也会构建失败。

最后一步写入`book.json`。在@fig:m3l-ci的那次运行中，`checkaxioms`检查了 4948 个声明，脚本写出的`book.json`与手册中的副本逐字节相同。所以任何人只要用固定提交，就能重建本书所用的文件并比对。

::: check chk:m3l-checks
1. A1 中的一个定理用`native_decide`证明。脚本的哪些步骤会拒绝它？
2. 为什么脚本要在测试模块上运行`checkaxioms`，而它在那里必然失败？
3. 为什么`bookexport`必须不写时间戳？
:::
