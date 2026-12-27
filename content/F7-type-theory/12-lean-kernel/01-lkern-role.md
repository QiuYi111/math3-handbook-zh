---
title: 内核的用途
---

F4 把 Lean 的可信基础集中在一个地方，即内核（@def:tac-proof-kernel），再加上三个公理（@def:tac-standard-axioms）。

## de Bruijn 准则

如果一个独立于系统其余部分的小程序检查系统接受的每一个证明，那么这个证明助手就满足 de Bruijn 准则（@rem:tac-de-bruijn）。Automath 最先满足这一准则[@debruijn1970]。Lean 用它的内核满足这一准则。策略、精化器和自动化机制构建一个项，内核检查这个项。所以策略中的错误会让证明失败，但不会让错误的陈述成为定理。

这个准则是一个关于规模的说明。在 Lean 的标签 `v4.36.0`中，目录 `src/kernel`包含 7,556 行 C++ 代码。同一版本的 Lean 源码，位于库目录 `Init`、`Std`和 `Lean`中，总计约有 70 万行代码。因此，内核仅占全部代码的约 1%，且是证明必须通过的唯一部分。

## 精化器可以做什么

两部分的接口是类型`Lean.Declaration`的一个值，它有七个构造子：`axiomDecl`、`defnDecl`、`thmDecl`、`opaqueDecl`、`quotDecl`、`mutualDefnDecl`和`inductDecl`。精化器的函数`addDecl`把一个声明交给内核。内核检查它，并返回一个新的环境，或返回一个指出失败规则名称的错误（@fig:lkern-opening）。

在此之前，精化器可以用任何办法寻找项：通过合一求解元变量，搜索实例，运行策略和`simp`，以及运行编译后的代码。这些都不需要正确，因为内核会拒绝类型不符合所声明类型的项。

解释器不能在没有内核的情况下把声明放入环境。有两条路径会破坏这条规则。选项`debug.skipKernelTC`会关闭这项检查，Lean 中对它的说明警告说，这“可能损害可靠性”。元程序也可以调用环境中跳过内核的那些函数。策略`native_decide`保留了这条规则，但转移了信任：解释器运行编译后的代码，内核把它的结果当作一条新公理（@sec:lkern-trust）接受下来。

## 核知道什么

内核没有记号，没有隐式参数，没有类型类，没有强制转换，也没有策略。它知道@sec:lkern-expressions的表达式和环境，以及第九章的归纳类型规则。它也知道商集的四个常数（@sec:lkern-quotients）和少数针对数字与字符串的加速操作（@sec:lkern-checking）。它不知道哪些公理是标准的：`propext`、`Quot.sound`和`Classical.choice`是声明在`Init`中的普通公理。

所以，内核只回答一个问题：每个声明在它之前的环境中是否具有正确的类型？语句是否是你想表达的意思，以及它使用了哪些公理，是另外两个问题。命令`#print axioms`回答第二个问题（@sec:lkern-print-axioms）。

::: check chk:lkern-role
1. Mathlib 中的一个策略有错误，返回了类型错误的项。是@fig:lkern-opening中的哪一部分发现了这个错误？
2. 为什么内核的大小比解释器的大小更重要？
:::
