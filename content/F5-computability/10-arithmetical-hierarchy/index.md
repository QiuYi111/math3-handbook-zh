---
title: 算术层次
---

第九章表明，c.e. 集由一个前置的$\exists$加上一个有界公式来定义。全函数集$\mathrm{Tot}$需要$\forall \exists$。本章统计交替次数，将集合分为$\Sigma_n$和$\Pi_n$两类层级。另一把尺子统计谕示机所需的跳跃次数，波斯特定理表明这两把尺子一致。

::: figure fig:ahier-opening {fig=f5-ahier-opening width=1.0}
算术层级。$n$层左侧是$\Sigma_n$，右侧是$\Pi_n$；$\Delta_n$（同属两边的集合）位于它们下方。从每一类向上画线，连到包含它的类别。$K$位于$\Sigma_1$，$\mathrm{Tot}$位于$\Pi_2$，$\mathrm{Fin}$位于$\Sigma_2$，$\mathrm{Cof}$位于$\Sigma_3$。
:::

极限引理用猜测刻画$\Delta_2$集，而$\mathfrak{N}$中的真位于每一层之上。Go 包是`examples/F5/hier`。

## 目标

学完本章后，你可以：

- 定义$\Sigma_n$、$\Pi_n$和$\Delta_n$关系，并证明它们的闭包性质；
- 将$\mathrm{Tot}$、$\mathrm{Fin}$和$\mathrm{Cof}$置于层次结构中，并证明$\mathrm{Tot}$和$\mathrm{Fin}$是完备的。
- 定义谕示机、图灵可归约性和跳跃；
- 证明波斯特定理，并推导出该层次是严格的。
- 证明极限引理；
- 证明真理不是算术的。

## 先决条件

来自 F2：有界公式（@def:pa-delta-zero）、前束范式（@thm:fol-prenex）、可定义集（@def:dfn-definable）和塔斯基定理（@thm:inc-tarski）。来自第1至第6章：配对（@alg:rgm-pair）、克林谓词$T$（@def:murec-t-predicate）和 s-m-n 定理（@thm:halt-smn）。来自第7至第9章：归约（@def:rice-many-one）、c.e. 集（@thm:cenum-equivalent-forms）和$\Sigma_1$集（@thm:ginc-ce-sigma-one）。
