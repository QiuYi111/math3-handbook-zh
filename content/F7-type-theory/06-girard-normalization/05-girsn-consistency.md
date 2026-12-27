---
title: 一致性
---

通过 Curry–Howard 对应，类型为$\forall X.X$的闭项就是二阶命题逻辑中假的证明（@sec:sysf-logic）。本节说明这样的项不存在，然后问这个证明的代价是什么。

## 空类型的闭合项不存在

::: proposition prop:girsn-no-closed-normal (闭正规项)
每个闭的纯正规项都是抽象。
:::

::: proof
不是抽象的正规项是变量或应用。所以它具有$y\,P_1 \cdots P_k$的形式，其中$k \ge 0$，因为以$(\lambda z.Q)\,P_1$为头部的应用会是一个可约项。头部变量$y$是自由的，所以该项不是闭的。
:::

::: lean prop:girsn-no-closed-normal
:::

::: theorem thm:girsn-consistency (一致性)
系统 F 中，不论丘奇式还是柯里式，都没有类型为$\forall X.X$的闭项。所以二阶命题逻辑不能推出$\bot$：它是一致的。
:::

::: proof
类型为$\forall X.X$的丘奇式闭项擦除后，是类型相同的柯里式闭项。所以只需处理柯里式。设$\vdash M : \forall X.X$且$M$是闭的。由@thm:girsn-adequacy，对任意赋值$\rho$，不含变量的项满足$M \in [\![\forall X.X]\!]\rho$，而该集合是$\mathrm{N}_0$（@sec:girsn-interpretation）。所以$M \in \mathrm{SN}$，并且$M$的任何归约都不会以抽象结束。$M$的正规形是闭的，因为归约不增加自由变量，而且它不是抽象。这与@prop:girsn-no-closed-normal矛盾。二阶命题逻辑中无假设地推出$\bot = \forall X.X$的推导，会由@sec:sysf-logic给出该类型的一个闭项。
:::

::: lean thm:girsn-consistency
:::

该证明只用了一个赋值的充分性和最小候选项，不用归约策略。@sec:sysf-logic给出了另一条经由正规形的路线：类型为$\forall X.X$的闭正规项会是$\Lambda X.N$，其中$N$是类型为$X$的闭正规项，而这样的项不可能存在。由@thm:girsn-girard，这条路线也是完备的。

## 证明用到了什么

二阶算术$\mathsf{PA}_2$有数和数集的变量，它的公理是皮亚诺算术的公理（对每个集合的归纳公理）以及概括公理。对每个公式$\varphi(n)$（可以量化集合），集合$\{ n \mid \varphi(n) \}$存在。项用数编码，因此项的集合就是数的集合。候选项的定义是$\mathsf{PA}_2$中的一个公式。对固定类型$A$，集合$[\![A]\!]\rho$由概括存在，所用的公式量化所有候选项，所要定义的集合就在这些候选项之中。对一个固定的带类型项$M$，充分性的证明只用有限多个类型，并且$\mathsf{PA}_2$证明了$M$是强规范化的。如@sec:girsn-interpretation所指出的，对所有项的统一陈述需要同时解释所有类型，而这不是$\mathsf{PA}_2$中的公式。

这个限制无法消除。吉拉德 1971 年的论文和其学位论文把$\mathsf{PA}_2$解释到系统 F 中，类似于哥德尔把一阶算术 Dialectica 解释到系统 T 中。$\mathsf{PA}_2$的每个定理都变成关于系统 F 中项的陈述，而$0 = 1$的证明会给出一个其正规形不可能存在的项 [@girard1971; @girard1972]。这个论证可以在$\mathsf{PA}_2$中完成。

::: theorem thm:girsn-unprovable (吉拉德定理的强度) {lean="none: the statement needs second-order arithmetic and its consistency, which are not defined in Lean"}
$\mathsf{PA}_2$证明：如果系统 F 的每个项都强规范化，那么$\mathsf{PA}_2$是一致的。所以，如果$\mathsf{PA}_2$一致，它就不能证明@thm:girsn-girard。
:::

第一句是吉拉德的定理，这里不加证明 [@girard1972; @girard1989]。第二句由它和哥德尔第二不完备性定理推出。@thm:inc-second针对算术语言的理论陈述，但它的证明只用可推导性条件。这些条件对$\mathsf{PA}_2$成立（公式用数编码），因为$\mathsf{PA}_2$包含$\mathsf{PA}$，并且它的公理集是可判定的。在$\mathsf{PA}_2$中的规范化证明会给出在$\mathsf{PA}_2$中它自身一致性的证明。@fig:girsn-strength把这一结果与系统 T 和皮亚诺算术的相应结果放在一起。

::: figure fig:girsn-strength {fig=f7-girsn-strength width=1.0}
两个归约定理以及无法证明它们的理论。左侧是哥德尔的系统 T（@exr:stlc-tait1967），塔伊方法对系统 T 进行归约：皮亚诺算术能证明每个项的归约性，但不能证明所有项的归约性，因为系统 T 可以解释皮亚诺算术。右侧是系统 F：二阶算术能证明每个项的归约性，但不能证明所有项的归约性，因为系统 F 可以解释二阶算术。在每一列中，该理论都能证明：所有项的归约性蕴含该理论自身的一致性；因此根据哥德尔第二不完备性定理，它无法证明所有项的归约性。
:::
