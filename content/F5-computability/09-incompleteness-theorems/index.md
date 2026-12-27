---
title: 哥德尔不完备定理
---

F2 用对角线引理——一句谈论自身的句子——证明了不完全性定理。本章从停机问题出发再次证明它们。停机集$K$是 c.e. 的，但不可判定。一个 c.e. 集由$\Sigma_1$公式定义，而$\mathsf{Q}$证明了每个真的$\Sigma_1$句子。所以，一个公理集为 c.e. 且能判定每个句子的一致理论将能判定$K$。@fig:ginc-opening把这两条路线并排列出。

::: figure fig:ginc-opening {fig=f5-ginc-opening width=1.0}
两条通向不完备性的路径。F2 经过$\beta$函数、可表示性以及对角引理，得到一个断言“我不可证”的句子。本章则通过$\Sigma_1$定义的可计算枚举集和$\Sigma_1$-完备性，到达第八章的不可分离集。两者最终都归于罗瑟尔形式的第一不完备定理。
:::

同样的工具也证明了F2中陈述的可表示性定理，并表明算术、整数和有理数的理论都是不可判定的。它们还给出了洛布关于可证性的定理，以及滕内鲍姆定理：$\mathsf{PA}$的模型都不是可计算的。

Go 包`examples/F5/arith`把寄存器程序转成描述其运行图的$\Sigma_1$公式，由一次运行构造并检验见证值，搜索短的$\Sigma_1$句子的见证值，并运行罗瑟赛跑。

## 目标

学完本章后，你可以：

- 定义$\Sigma_1$公式，并证明$\mathsf{Q}$能证明每一个真$\Sigma_1$句子。
- 把寄存器程序的一次运行写成$\Sigma_1$公式，并证明可计算枚举集就是$\Sigma_1$集；
- 证明每个可计算函数在$\mathsf{Q}$中可表示；
- 由递归不可分离集导出罗瑟形式的第一不完备定理，并证明算术的真句子集不是可计算枚举的；
- 证明$\mathsf{Q}$本质上不可判定，并通过解释将不可判定性传递到其他理论中；
- 由可证性条件导出洛布定理和第二不完备定理；
- 证明$\mathsf{PA}$的任何非标准模型的加法都不是可计算的。

## 预备知识

从 F2 部分你需要：有界公式（@def:pa-delta-zero、@prop:pa-delta-zero-absolute），$\mathsf{Q}$和$\mathsf{PA}$（@def:pa-robinson、@prop:pa-numerals），溢出原理（@thm:pa-overspill），哥德尔的$\beta$函数（@def:inc-beta、@thm:inc-beta），在$\mathsf{Q}$中的可表示性（@def:inc-representable），对角引理（@thm:inc-diagonal），可证性谓词（@def:inc-provability-predicate）以及解释（@def:dfn-interpretation）。从第六章你需要：$K$（@def:halt-halting-set）和通用程序（@alg:halt-universal）。从第八章你需要：可计算枚举集（@def:cenum-ce），补集定理（@thm:cenum-complement），理论（@thm:cenum-theories、@prop:cenum-complete-decidable）以及不可分离集（@thm:cenum-inseparable）。
