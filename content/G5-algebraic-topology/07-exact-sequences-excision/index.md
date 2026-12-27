---
title: 正合序列与割补
---

第六章定义了奇异同调，并证明了它是同伦不变量，但只计算了少数几个空间的同调群。球面 $S^2$ 是两个在一条带状区域相交的圆盘之并，而圆盘没有任何同调。类 $H_2(S^2)$ 从哪里来？它来自这条带状区域：球面上的一个 $2$-循环沿带状区域切开后，在带状区域中留下一个 $1$-循环（@fig:exc-opening）。本章把这种切开变成正合序列，并用它们计算球面、曲面以及许多其他空间的同调。

::: figure fig:exc-opening {fig=g5-exc-opening width=0.8}
球面由两个帽组成。圆 $z = -\frac{1}{2}$ 上方的帽 $U$ 与圆 $z = \frac{1}{2}$ 下方的帽 $V$ 在带状区域 $U \cap V$ 中重叠。球面的一个 $2$-循环 $z$ 可分解为 $u + v$，其中 $u$ 在 $U$ 中，$v$ 在 $V$ 中，且 $\partial u = -\partial v$ 是带状区域中绕行一周的 $1$-循环。
:::

有两件工具来完成这项工作。一是代数：链复形的短正合序列给出同调中的长正合序列。二是几何：割补定理，它说明，从子空间中去掉一个远离其边界、完全在其内部的集合时，相对同调不变。其证明用重心细分把奇异单纯形切成小块。两者合起来给出 Mayer-Vietoris 序列、所有维数球面的同调，以及布劳威尔关于不动点、维数和开集的经典定理。

第7.1节回顾阿贝尔群的正合序列，并通过猜测计算 $S^2$ 的同调。第7.2节建立长正合序列，证明五项引理，并定义相对同调。第7.3节证明割补定理，引入好对，并证明单纯同调与奇异同调一致，正如第6.7节的预告。第7.4节计算 $\tilde{H}_k(S^n)$，并证明布劳威尔不动点定理和维数不变性。第7.5节建立 Mayer-Vietoris 序列，并计算曲面、楔和以及四点圆的同调。第7.6节引入局部同调，并证明 Jordan-Brouwer 分离定理和区域不变性。第7.7节把长正合序列与 A6 中的蛇引理作比较。

## 目标

学完本章后，你能够：

- 在正合序列图中追踪元素，构造连接同态，并使用五项引理；
- 写出对和三元组的长正合序列，并计算相对同调群；
- 陈述并使用割补定理，并用商空间代替好对；
- 计算球面、悬挂和楔和的同调，并证明布劳威尔关于收缩映射和不动点的定理；
- 用 Mayer-Vietoris 序列计算同调：对环面、克莱因瓶和曲面 $M_g$、$N_h$ 手算，对单纯复形用 Go 程序包 `mayervietoris` 计算；
- 用局部同调区分内点和边界点，并应用 Jordan-Brouwer 定理和区域不变性。

## 预备知识

第6章需要链复形、链映射和链同伦（@def:shom-chain-complex，@def:shom-chain-map，@prop:shom-chain-homotopy）。还需要奇异同调与约化同调（@def:shom-singular，@def:shom-reduced，@thm:shom-h0，@thm:shom-point），同伦不变性与棱柱算子（@prop:shom-prism，@thm:shom-homotopy-invariance），Hurewicz定理（@thm:shom-hurewicz）以及贝蒂数（@def:shom-betti）。第1章需要形变收缩、商空间上的同伦（@cor:htpy-quotient-homotopy），锥与悬垂（@prop:htpy-suspension-sphere），以及四点圆。第3章需要曲面的群（@prop:svk-surfaces）。A2和A4需要正合序列与分裂正合序列（@def:quo-exact-sequence，@thm:modh-split）。N3需要开覆盖的勒贝格数（@thm:cpt-lebesgue-number）。
