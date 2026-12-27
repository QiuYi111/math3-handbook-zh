---
title: 还可能出什么问题
---

de Bruijn 准则把信任从整个 Lean 缩小到内核和三个公理，但并没有消除信任。

## 内核中的错误

2026年7月，在Lean 4内核中发现的两个错误，展示了内核错误的典型样子。每个错误都在报告后一天内修复，Lean 4.36.0已包含这两个修复。

在 Lean 4 仓库的议题 14484 中，Hulin 指出，内核没有像检查定义和定理那样，检查`opaque`声明的值中是否有自由变量。一个元程序可以先让内核在其缓存中记录一个自由变量的类型，然后添加一个类型为`False`的不透明常量，其值是那个自由变量。修复方案（拉取请求 14498）让内核也检查不透明值。修复说明指出，导出格式无法表示自由变量，因此@sec:lkern-print-axioms的独立检查器不受影响。

在议题 14576 中发现了一个不使用公理的`False`证明，它是在检查 Lean 中一个声称的 Collatz 猜想证明时发现的。内核接受了一个结构与其投影值不匹配的投影，此前它接受了一个参数类型错误的嵌套归纳类型。修复方案（拉取请求 14577）让内核检查每个嵌套出现的参数，而嵌套类型的翻译（@def:indt-declaration）此前忽略了这一点。Carneiro 报告了第三个错误，是在他编写`lean4lean`时发现的 [@carneiro2024]。

## 绕过内核的路径

属性`implemented_by`告诉编译器用一个函数代替另一个函数运行。内核看到的是原来的定义，而编译后的代码运行另一个函数，内核从不把它与原来的定义比较。这只在证明运行编译后的代码时才有关，`native_decide`就是这样。

::: proposition prop:lkern-native-decide (`native_decide`添加一个公理) {lean="none: the statement is about the axioms that a tactic adds, which a statement in Lean cannot express"}
在 Lean 4.36.0 中，设`c`为一个定理，其陈述$p$有`Decidable`实例，并由`native_decide`证明。该策略编译`decide p`并运行它；若结果为`true`，就添加公理`c._native.native_decide.ax_1_1 : decide p = true`，并用`of_decide_eq_true`作用于该公理来证明$p$。因此`#print axioms c`会列出这个公理。
:::

::: proof
我们在 Lean 4.36.0 中检查了这一点。对于`theorem nd : (12345 : Nat) * 6789 = 83810205 := by native_decide`，`#print axioms nd`给出`[nd._native.native_decide.ax_1_1]`，该公理的类型是`decide (12345 * 6789 = 83810205) = true`，而`nd`的值是`of_decide_eq_true`作用于该公理。
:::

当`implemented_by`为假时，该公理可以为假，Lean 4.36.0 随即接受`False`的证明（@exr:lkern-native-decide）。`#print axioms`会显示这个新公理，math3-lean 的`checkaxioms`则拒绝它（@prop:m3l-axioms-check）。参考手册说，这些公理追踪的是依赖整个编译器的证明，而不只是依赖内核的证明 [@leanreference2026]。

公理`sorryAx : (α : Sort u) → Bool → α`给出每个类型的一个元素。展开器会在缺少证明的地方填入它，即在`sorry`一词之后或出现在错误之后。Lean 会警告该声明使用了`sorry`，`#print axioms`会列出`sorryAx`。它是一个能证明一切的公理，完成的证明中不能使用它。

有些路径不留下任何公理：@sec:lkern-role的选项`debug.skipKernelTC`、不检查就添加声明的函数`addDeclWithoutChecking`，以及在内存中修改环境的元程序。正因为这样，才需要`leanchecker`和@sec:lkern-print-axioms的外部检查器，它们会在新进程中或根据导出重新检查结果。

## 编译器与机器

Lean 的内核是用 C++ 编写的，由 C++ 编译器编译，其中@prop:lkern-nat-literals的算术由 GMP 库完成。编译器、GMP 或硬件中的错误可能使内核接受错误的项。独立检查器降低了对代码的信任，从而降低了这种风险：`nanoda`和`con-ron`用 Rust 编写，因此经过不同的编译器运行。`con-leche`和`lean4lean`用 Lean 编写，共用 Lean 的编译器。@fig:lkern-trust显示了这些层次。

::: figure fig:lkern-trust {fig=f7-lkern-trust width=1.0}
用 Lean 检查一个证明时的信任层次，从底部的硬件到顶部的命题。阴影标出的内核和三个公理，是 de Bruijn 准则要求我们信任的部分；它们下方是 C++ 编译器、GMP、操作系统和硬件。独立检查器与内核并排，构成第二列，各有自己的编译器。两列都实现了 Lean 的类型理论，即它们上面的一层。
:::

## 类型理论

最后，规则本身也可能有错：即使内核没有错误，只要类型理论能证明它，内核仍可能接受对`False`的一个证明。Carneiro 完整地给出了 Lean 3 的类型理论，并证明了以下结论 [@carneiro2019]。

::: theorem thm:lkern-carneiro (Carneiro 之后的 Lean 类型理论) {lean="none: the statement needs the set model of Lean and the undecidability of its definitional equality, which are long"}
对于 Lean 3 的类型理论，加上三个公理：

1. Lean 是相容的，如果对每个$n$，ZFC 加上$n$个不可达基数都是相容的（推论 6.8）；
2. 一个项在定义相等性下只有一个类型（定理4.1）；
3. 定义相等性，因此类型检查是不可判定的；
4. 内核所做的检查是一个可判定的测试，它蕴含定义相等性，但它判定的关系不具有传递性，而且对这个关系，归约不保持类型。
:::

第 1 部分用集合中的模型证明，即@thm:lkern-quot-sound模型；其中每个宇宙都是对应不可达基数$\kappa$的集合$V_\kappa$（@sec:univ-sizes）。

该定理针对 Lean 3。Lean 4 在内核中加入了结构的 η 规则、带算术的字面量以及嵌套归纳类型。对于 Lean 4，`lean4lean`在 Lean 中证明了内核的部分正确性 [@carneiro2024]，`con-leche`陈述了一个定理：它所接受的任何环境都不能证明`False`（@sec:lkern-print-axioms）。

::: check chk:lkern-trust
1. 为什么`#print axioms`会显示`native_decide`的证明，却不会显示用`debug.skipKernelTC`添加的证明？
2. @thm:lkern-carneiro的哪一部分说明内核可以拒绝类型正确的项？
:::
