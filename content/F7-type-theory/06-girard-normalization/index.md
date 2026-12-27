---
title: 系统 F 的强规范化
---

第2章用泰特方法证明了每个简单类型项的归约都会终止。第5章对系统 F 留下了同样未解决的问题，而那里的三个结果都取决于这个问题的答案。它们是：$\mathrm{Bool}$的闭项是$\mathrm{true}$和$\mathrm{false}$；类型$\forall X.X$没有闭项，因此二阶命题逻辑是一致的。本章证明吉拉尔定理：系统 F 的每个项都是强规范化的。证明沿用泰特的方案，只做一处改动。一个类型被解释为具有三条封闭性质的项集，即可归约性候选，而类型$\forall X.A$被解释为所有候选的交集（@fig:girsn-opening）。

::: figure fig:girsn-opening {fig=f7-girsn-opening width=1.0}
本章的计划分五个框。可归约性候选（@sec:girsn-candidates）给出类型的解释（@sec:girsn-interpretation）。充分性把每个带类型的项放入其类型的解释中，因此它是强规范化的（@sec:girsn-girard）。一致性随之成立（@sec:girsn-consistency）。最后一个框是代价：证明对所有项集量化，因此二阶算术无法完成它。
:::

这一改动是有代价的。该定义对所有项集量化，所以证明所用的数学超过了二阶算术所能提供的；而由哥德尔第二不完备性定理，它又不可能用得更少。同样的强度也体现在系统 F 能计算什么上：二阶算术能证明其为全函数的每个函数，其中包括阿克曼–彼得函数。Go 包`examples/F7/girsn`用记忆表计算项的最长归约长度，并在有限项集上检验候选的条件。Lean 把这些条件写成类型`Prop`的谓词，其非直谓性使证明得以通过。

## 目标

学完本章，你能够：

- 说明为何泰特的可归约性定义中没有处理$\forall X.A$的情形；
- 陈述条件 CR1、CR2 和 CR3，在一组项上检验它们，并求出最小的候选；
- 用候选定义类型的解释，并证明其替换性质；
- 证明系统 F 的每个项都是强规范化的，并推出二阶命题逻辑的一致性；
- 解释为何该证明不能在二阶算术中完成，并在系统 F 中定义阿克曼–彼得函数；
- 在 Lean 中写出候选的条件，并指出其中哪里对`Prop`使用了非直谓性。

## 先决条件

从第2章你需要泰特方法（@sec:stlc-tait）：集合$\mathrm{Red}_A$、条件 CR1 至 CR3（@prop:stlc-reducible-sn）以及关于抽象的引理（@lem:stlc-abstraction）。从第5章你需要 Church 与 Curry 两种风格的系统 F 规则（@def:sysf-typing）、擦除映射，以及编码的闭合正规项（@prop:sysf-booleans）。从第1章你需要强规范化项和$\nu(M)$（@def:ulc-normalizing）。从 F2 你需要第二不完备性定理（@thm:inc-second），从 F5 你需要阿克曼–彼得函数（@def:prec-ackermann）。
