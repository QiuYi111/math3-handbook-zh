---
title: 近端算子方法
---

设$f(x) = \frac12 (x - c)^{\mathsf T} Q (x - c)$，其中$Q$是$2 \times 2$矩阵，其行是$(1, \frac12)$和$(\frac12, 1)$，且$c = (2, \frac12)$。在球$\lVert x \rVert_2 \le 1$上最小化$f$，最小值点是$(0.8858, 0.4640)$，两个分量都非零。在球$\lVert x \rVert_1 \le 1$上最小化$f$，最小值点是顶点$(1, 0)$：第二个分量恰好为零。1-范数的单位球有顶点，含 1-范数的问题，其最小值点往往落在这些顶点上。@fig:prox-opening展示了这两个问题。

::: figure fig:prox-opening {fig=c4-prox-opening width=1}
$c = (2, \frac12)$附近的等高线$f(x) = \frac12 (x - c)^{\mathsf T} Q (x - c)$，取值为$f^*$、$f^*/2$和$f^*/5$，其中$f^*$是球内的最小值。（a）球$\lvert x_1 \rvert + \lvert x_2 \rvert \le 1$。与球相交的最小等高线接触角点$x^* = (1, 0)$，此时$f^* = 7/8$。点$-\nabla f(x^*) = (\frac54, 1)$位于球的法锥内。（b）球$x_1^2 + x_2^2 \le 1$。等高线在$x^* = (0.8858, 0.4640)$处与球相切，此时$f^* = 0.6414$，该处边界光滑。
:::

稀疏解中许多条目等于零，这往往正是我们想要的。代价是，这个函数在我们关心的点上没有梯度，而第6章的梯度下降法需要梯度。

本章对光滑部分走出梯度步，对非光滑部分则通过每一步的小规模最小化精确处理，即使用近端算子。对1-范数来说，这个算子就是软阈值化，基于它的方法与第6章和第7章的方法一样快。

@sec:prox-subgradient给出了慢的子梯度法。@sec:prox-operator和@sec:prox-moreau定义了近端算子和 Moreau 包络。@sec:prox-gradient和@sec:prox-fista给出了近端梯度法和 FISTA，收敛速率分别为$O(1/k)$和$O(1/k^2)$。@sec:prox-admm介绍了 ADMM，@sec:prox-link-p2比较了 P2 中的 lasso 与岭回归。

程序存于`examples/C4/proximal/`。每个图形由`figs/C4/`中的程序绘制，该程序会检验其数值。

## 目标

学完本章后，你可以：

- 运行次梯度法，并选对步长，证明其收敛速率$RG/\sqrt{k}$；
- 计算指示函数、1-范数和二次函数的近端算子，并用子梯度条件检验候选解；
- 证明近端算子固非扩张（firmly nonexpansive），并计算函数的 Moreau 包络；
- 用近端梯度法和 FISTA 求解 lasso，通过回溯选择步长，并追踪 lasso 路径；
- 将问题分解以使用 ADMM，写出其缩放形式，并用原始残差和对偶残差来终止迭代；
- 在含有光滑部分和非光滑部分的问题中，选择这些方法之一。

## 预备知识

你需要第1章：闭凸集上的投影（@thm:cvxs-projection）及其非扩张性（@prop:cvxs-nonexpansive）。你需要第2章：指示函数（@def:cvxf-indicator），L-光滑和强凸函数（@def:cvxf-l-smooth、@def:cvxf-strongly-convex）以及下降引理（@thm:cvxf-descent-lemma），子梯度（@def:cvxf-subgradient）及其运算规则（@prop:cvxf-subdifferential-rules），还有共轭函数（@def:cvxf-conjugate）。你需要第4章：lasso 的对偶（@eq:ldual-lasso-dual）和 Fenchel 对偶（@thm:ldual-fenchel）。你需要第6章：投影梯度法（@def:gdes-projected-gradient）及其收敛速率（@thm:gdes-projected-rate）。你需要第7章：Nesterov 方法（@def:nest-accelerated）及其势函数（@prop:nest-lyapunov）。第9章介绍了增广拉格朗日函数和乘子法，@sec:prox-admm用到了这些内容；该节回顾了所需知识。从 A1 中你需要 Cholesky 分解。
