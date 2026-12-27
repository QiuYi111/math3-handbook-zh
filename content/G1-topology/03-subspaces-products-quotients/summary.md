---
title: 本章小结
---

- $A \subseteq X$上的子空间拓扑具有$U \cap A$类开集，这些开集在$X$中是$U$的（@def:spq-subspace）。它的闭集是闭集的迹。$B$在$A$中的闭包是$\overline{B} \cap A$。映射到$A$的函数在映射到$X$时连续（@thm:spq-subspace-universal），嵌入是到子空间的同胚。
- $\prod_i X_i$上的积拓扑是投影的初始拓扑，其基本开集为$\prod_i U_i$，它们仅对有限多个坐标加以限制（@def:spq-product）。到积空间的映射连续，当且仅当它的各个坐标映射连续（@thm:spq-product-universal）。积空间的闭包是各因子闭包的积（@prop:spq-product-closure），且投影是开映射（@prop:spq-projection-open）。
- 盒拓扑允许所有开集的乘积（@def:spq-box）。对无限乘积，盒拓扑更细，且映射$t \mapsto (t, t, \dots)$到$\mathbb{R}^\omega$在盒拓扑下不连续（@prop:spq-box-fails）。
- $X/{\sim}$上的商拓扑使一类等价类组成的集合成为开集，当且仅当它们的并是开集（@def:spq-quotient）。商映射就是具有该性质的满射（@def:spq-quotient-map）。在各类上取常值的连续映射可下降到商空间（@thm:spq-quotient-universal）。连续满射若为开映射或闭映射，则是商映射（@prop:spq-closed-surjection）。
- 将$[0, 1]$的两端粘合得到圆周（@prop:spq-circle）。粘合正方形的对边可得到环面、克莱因瓶、射影平面和莫比乌斯带，把圆盘的边界收缩为一点可得到球面。
- 楔和将两个空间在一点处粘合（@def:spq-wedge），而附着空间沿一个映射粘合（@def:spq-adjunction）。带两个原点的直线是两条直线的商空间，其中某个序列有两个极限（@prop:spq-two-origins）。
- 一个拓扑群具有连续的乘法和逆运算（@def:spq-topological-group）。群作用的轨道空间是商空间（@def:spq-orbit-space），其商映射是开映射（@prop:spq-orbit-open）。例子是 $\mathbb{R}/\mathbb{Z} \cong S^1$（@ex:spq-r-mod-z）和 $\mathbb{R}P^n = S^n/\{ \pm 1 \}$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\prod_i X_i$ | 空间$X_i$的乘积 | @sec:spq-products |
| $X/{\sim}$ | $X$关于关系$\sim$的商 | @sec:spq-quotients |
| $X/A$ | 将$X$的子集$A$收缩为一点 | @sec:spq-quotients |
| $X \vee Y$ | $X$与$Y$的楔和 | @sec:spq-gluing |
| $X \sqcup Y$ | $X$与$Y$的不相交并集 | @sec:spq-gluing |
| $X/G$ | 群$G$作用在$X$上的轨道空间 | @sec:spq-groups |
| $\mathbb{R}P^n$ | $n$维实射影空间 | @sec:spq-groups |
