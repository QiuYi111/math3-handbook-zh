---
title: 命题逻辑的可靠性与完备性
---

第一章通过真值定义了$\Gamma \models \varphi$：使$\Gamma$中所有公式为真的每个真值赋值，也使$\varphi$为真。第三章通过证明定义了$\Gamma \vdash \varphi$：存在一个自然演绎推导以$\varphi$结尾，且其未闭合假设都在$\Gamma$中。这两个定义乍看毫无共同之处。一个涉及从变量到$\{0, 1\}$的函数，另一个涉及公式的有限树。本章证明二者一致。第三章的@fig:pnd-opening展示了一个推导，@fig:psc-opening展示了二者一致的两个方向。

::: figure fig:psc-opening {fig=f2-psc-opening width=0.95}
本章的两个关系。左边是$\Gamma \vdash \varphi$：按第三章规则构建的公式有限树。右边是$\Gamma \models \varphi$：对所有真值赋值都成立的条件。可靠性从左到右（@sec:psc-soundness），完备性从右到左（@sec:psc-completeness）。紧致性（@sec:psc-compactness）由这两者推出，因为一个推导只用到有限个假设。
:::

从$\vdash$到$\models$的方向是可靠性：每条规则都保持真值，所以每个可导出的公式在假设为真的地方也为真。证明是对推导作一次归纳。从$\models$到$\vdash$的方向是完备性，它更难。对于$\varphi$不可导出的集合$\Gamma$，我们必须构造一个真值赋值，使$\Gamma$为真而$\varphi$为假。我们从这些公式本身出发构造它。把$\Gamma \cup \{\neg \varphi\}$扩展成对每个公式都做出判断的集合，再从该集合中读出这个赋值。

由此得到两个结论。从有限集合出发的可导出性可以用真值表判定。公式集合可满足，当且仅当它的每个有限子集都可满足：这就是紧致性定理。我们用关于无限树的一个引理——柯尼希引理——再证一次紧致性，并用它给无限地图着色，以及铺砌平面。第七章对一阶逻辑证明同样的定理，其证明一步步沿用本章的思路。

## 目标

学完本章后，你可以：

- 通过对推导的归纳证明可靠性定理，并利用一个真值赋值说明某个公式不可导出；
- 用三值表说明某个公式在直觉主义逻辑中不可导出；
- 运用一致集和极大一致集，并证明林登鲍姆引理；
- 通过真值引理证明完备性定理，并用真值表判定可导出性。
- 用完备性与康托尔引理两种方法证明紧致性定理。
- 将紧性应用于无限条件集合，例如无限地图的着色和平面的铺砖。

## 先决条件

你需要本书的第1章和第3章。第1章：真赋值及其对公式的扩展（@def:plf-truth-assignment, @thm:plf-valuation-extension）、可满足集（@def:plf-satisfiable）、语义推论（@def:plf-consequence, @prop:plf-consequence-unsat），以及公式上的归纳（@thm:plf-induction-formulas）。第3章：推导（@def:pnd-derivation, @def:pnd-derivable）、规则RAA、推导上的归纳（@lem:pnd-induction-derivations），以及@sec:pnd-derived-rules中关于推导的事实。从F1中，你需要可数集（@def:countable），以及第10章中F1的有限列表组成的可数集（@prop:card-finite-sequences）。第2章只用于@sec:psc-soundness的程序。
