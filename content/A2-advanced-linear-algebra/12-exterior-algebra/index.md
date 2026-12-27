---
title: 多重线性代数与外代数
---

平面内的两个向量$u$和$v$张成一个平行四边形，$\det[u \; v]$是它带符号的面积。空间中的两个向量也能张成一个平行四边形，但在A1中没有行列式能给出它的面积。本章将建立一种对象$u \wedge v$，即$u$和$v$的楔积，它记录了这个平行四边形：它所在的平面、它的面积以及转动的方向。@fig:wedge-opening在平面内展示了它，其中$u \wedge v$是数$\det[u \; v]$乘以一个固定元素$e_1 \wedge e_2$。

::: figure fig:wedge-opening {fig=a2-wedge-opening width=0.95}
两个平面向量的楔积。（a）$u = (2, 0.5)$和$v = (0.7, 1.6)$张成一个面积为$2.85$的平行四边形，从$u$到$v$的转向是逆时针的，因此$u \wedge v = 2.85\, e_1 \wedge e_2$。（b）若按相反的顺序，转向是顺时针的，故$v \wedge u = -u \wedge v$。
:::

楔积遵循行列式的规则：它是多重线性的，也是交错的。外幂$\Lambda^k V$与交错映射的关系，正如第11章中的张量积与双线性映射的关系。它的元素是楔积$v_1 \wedge \dots \wedge v_k$的和，当$\dim V = n$时，它的维数为$\binom{n}{k}$。

当$k = n$时，空间$\Lambda^n V$是一条直线，线性映射$T$通过数$\det T$作用于它。这给出了不依赖坐标的行列式。一个$k$维子空间可用$\Lambda^k V$中的一个元素按比例刻画，这个元素的坐标就是普鲁克坐标。在$V$上给定内积，就会在$\Lambda^k V$上诱导出一个内积，其中楔积的长度就是体积，而霍奇星包含了A1中的叉积。最后一节构造对称幂，其元素是多项式。

## 目标

学完本章后，你可以：

- 处理多重交错映射，并掌握$\Lambda^k V$的泛性质；
- 用$[v_1 \; \cdots \; v_k]$的$k \times k$阶子式，把$v_1 \wedge \dots \wedge v_k$在基$e_S$下写出来；
- 通过算子对$\Lambda^n V$的作用来定义其行列式，并据此证明乘积法则和柯西-比奈公式；
- 用一个楔积检验向量的线性无关性，用普鲁克关系检验二向量；
- 计算$k$维体积及$\mathbb{R}^n$中的霍奇星运算；
- 构造空间的对称幂，并求其维数。

## 预备知识

从第11章起，你需要张量积及其泛性质（@def:tp-tensor-product、@thm:tp-universal）和它的基（@thm:tp-basis）。从第2章起，你需要商空间及其泛性质（@def:quo-quotient-space、@thm:quo-universal），从第3章起你需要对偶空间（@def:dual-space）。从第1章起，你需要任意域上的基与维数，以及线性映射在基上的值可以任意指定这一事实（@thm:fld-free-on-basis）。

从A1部分起，你需要行列式：它的规则（@def:determinant）、用排列表示的公式（@thm:det-formula）和乘积法则（@thm:det-product）。你还需要排列的符号（@def:permutation-sign）、叉积（@def:cross-product）、内积和标准正交基，以及由$A^{\mathsf T} A$得到的体积（@prop:lsq-gram-determinant）。
