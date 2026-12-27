---
title: 中心单代数与布劳尔群
---

在$\mathbb{R}$上，中心单代数是$M_n(\mathbb{R})$和$M_n(\mathbb{H})$。按矩阵大小区分，一共有两种：$\mathbb{R}$和$\mathbb{H}$。张量积使它们的乘法像$\mathbb{Z}/2$中的乘法一样，其中$\mathbb{H} \otimes_{\mathbb{R}} \mathbb{H} \cong M_4(\mathbb{R})$（@fig:csa-opening）。本章以斯科伦-诺特定理和二重中心化子定理为工具，对每个域建立这个群，即布劳尔群。本章从四元数代数$(a, b)_k$讲起。

::: figure fig:csa-opening {fig=a6-csa-opening width=0.8}
$\mathbb{R}$的布劳尔群。每个点代表一类中心单代数：$[\mathbb{R}]$中是环$M_n(\mathbb{R})$，$[\mathbb{H}]$中是环$M_n(\mathbb{H})$。表格给出乘积$[A][B] = [A \otimes_{\mathbb{R}} B]$。
:::

## 目标

学完本章后，你可以：

- 在四元数代数中进行计算，并判断它是否是除环或$M_2(k)$；
- 证明每个中心单代数的自同构都是内自同构，并将$\mathbb{H}$的自同构表示为旋转；
- 用二重中心化子定理求中心化子和极大子域；
- 在布雷尔群中计算，并求出$\operatorname{Br}(\mathbb{R})$、$\operatorname{Br}(\mathbb{C})$和$\operatorname{Br}(\mathbb{F}_q)$；
- 证明有限除环是域，并用算法在$\mathbb{F}_p$上分裂一个四元数代数。

## 先决条件

需要第11章的单环与韦德伯恩定理（@def:artw-simple-ring，@thm:artw-matrix-simple，@thm:artw-wedderburn，@cor:artw-closed），第5章的代数张量积（@thm:tnsm-algebra，@thm:tnsm-free），以及第8章的克利福德代数（@def:talg-clifford-algebra）。从A4需要四元数（@sec:rng-examples），从A3需要类方程（@thm:act-class-equation）。13.2节用到$k$的代数闭包，见A5（@thm:aclo-existence）。
