---
title: 连通性与路径连通性
---

一个空间是连通的，是指它不能表示成两个不相交的非空开集的并集。一个空间在更强的意义下是连通的，是指它的任意两点都能由一条连续路径连接起来。N3 对度量空间同时给出了这两个概念，并且也给出了一个满足第一个性质而不满足第二个性质的空间：图@fig:tcon-opening中的拓扑学家的正弦曲线。

::: figure fig:tcon-opening {fig=g1-tcon-opening width=0.85}
拓扑学家的正弦曲线：函数$\sin(1/x)$在$0 < x \le 1$上的图像$G$，连同从$(0, -1)$到$(0, 1)$的线段$J$。这个空间是连通的，它有两个路径分支，$G$和$J$。
:::

本章将这些思想推广到拓扑空间。N3的定义和许多证明仅依赖于开集，因此在拓扑空间中无需改变即可使用。新的空间带来了新的问题。无限多个连通空间的乘积在乘积拓扑下是连通的，但在盒拓扑下则不是。一个空间可以分解为连通分量，也可以分解为拟连通分量，二者可能不同。一个空间可以是路径连通的，但仍存在某些点，其邻域不连通，例如梳状空间。本章以连通性作为工具，用来说明两个空间不互为同胚。

## 目标

学完本章后，你可以：

- 用既开又闭的集合或到$\{ 0, 1 \}$的映射来检验空间是否连通，并利用连通集的像、并集和闭包；
- 证明连通空间的乘积是连通的，并在盒拓扑中找出$\mathbb{R}^\omega$的一个分离；
- 求一个空间的连通分支、拟分支和路径分支；
- 借助梳状空间的例子，区分局部连通性与连通性；
- 利用连通性与割点来证明两个空间不互为同胚。

## 先决条件

从 N3 你需要：分离、连通集、连通分支、路径与割点（@def:mcon-separation、@def:mcon-connected、@def:mcon-component、@def:mcon-path-connected、@def:mcon-cut-point），以及$\mathbb{R}$的连通子集（@thm:mcon-intervals）和拓扑学家的正弦曲线（@prop:mcon-sine-curve）。从第1至第3章你需要：闭集、闭包、基、连续映射、同胚、子空间、积与商（@def:tsp-closed、@def:tsp-closure、@def:tsp-basis、@def:tmap-continuous、@def:tmap-homeomorphism、@def:spq-subspace、@def:spq-product、@def:spq-box、@def:spq-quotient）。
