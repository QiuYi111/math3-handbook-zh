---
title: 受力的物体
---

## 物体内部的力

一个弹性体填充开集$U \subset \mathbb{R}^3$。在载荷作用下，点$x$移动到点$x + u(x)$。位移$u = (u^1, u^2, u^3)$很小，其导数也很小。

整个物体的平移不需要力，旋转也不需要力。消耗能量的是长度的变化。到一阶近似，$x$与$x + tq$之间的距离平方变化为$2t^2 \, (\nabla u \, q) \cdot q$。在这个乘积中，只有$\nabla u$的对称部分起作用。它就是*应变*。
$$ e(u) = \tfrac12 \big( \nabla u + (\nabla u)^T \big) , \qquad e(u)_{ij} = \tfrac12 ( \partial_i u^j + \partial_j u^i ) . $$ {#eq:esy-strain}
对于没有优先方向的材料，物体内的力由“应力”描述，它是一个依赖于应变的对称矩阵：
$$ \sigma(u) = \lambda \, (\operatorname{div} u) \, I + 2\mu \, e(u) . $$ {#eq:esy-stress}
$\lambda$和$\mu$是材料的*拉梅常数*。若密度为$f$的力作用在物体上，则力的平衡方程为$-\operatorname{div} \sigma(u) = f$，每行一个方程。这些是**线性弹性**方程。当$\lambda$和$\mu$为常数时，它们为
$$ -\mu \, \Delta u - (\lambda + \mu) \, \nabla \operatorname{div} u = f . $$ {#eq:esy-elasticity}

第一个方程是$-\mu \, \Delta u^1 - (\lambda + \mu) \, \partial_1 (\partial_1 u^1 + \partial_2 u^2 + \partial_3 u^3) = f^1$。它包含三个未知函数。我们无法先解这个方程再处理其他方程，除非$\lambda + \mu = 0$。

## 弱形式的系统

::: definition def:esy-system (散度形式的线性方程组)
设$U \subset \mathbb{R}^n$为开集。对于$u \colon U \to \mathbb{R}^N$，梯度$\nabla u$是$N \times n$矩阵，其第$\alpha$行第$i$列的元素为$\partial_i u^\alpha$。设$A_{ij}^{\alpha\beta}$（$1 \le i, j \le n$，$1 \le \alpha, \beta \le N$）是$U$上的有界可测函数。对每个$x$，它们定义$N \times n$矩阵上的一个线性映射$A = A(x)$，
$$ (A \xi)_i^\alpha = \sum_{j, \beta} A_{ij}^{\alpha\beta} \, \xi_j^\beta , \qquad |A \xi| \le a_1 |\xi| . $$ {#eq:esy-coefficients}
设$f \in L^2(U; \mathbb{R}^N)$，且设$F \in L^2(U; \mathbb{R}^{N \times n})$。函数$u \in H^1(U; \mathbb{R}^N)$是$-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$在$U$中的*弱解*，如果
$$ \int_U A \nabla u : \nabla \varphi \, dx = \int_U (f \cdot \varphi + F : \nabla \varphi) \, dx \qquad \text{for all } \varphi \in H_0^1(U; \mathbb{R}^N) . $$ {#eq:esy-weak}
分量形式为：对$\alpha = 1, \dots, N$，有$-\sum_{i, j, \beta} \partial_i \big( A_{ij}^{\alpha\beta} \, \partial_j u^\beta \big) = f^\alpha - \sum_i \partial_i F_i^\alpha$。
:::

若$A$满足@sec:esy-ellipticity中两个条件之一，我们称其为**椭圆系统**。当$N = 1$时，映射$A$就是@def:ewk-elliptic的矩阵，且只有一个方程。空间$H^1(U; \mathbb{R}^N)$由各分量都属于$H^1(U)$的函数组成。关于Sobolev空间的所有定理都逐分量成立。由@prop:ewk-dual可知，@eq:esy-weak的右端是$\varphi$的有界泛函。

::: example ex:esy-elastic-coefficients (弹性系数)
设$\xi$为满足$N = n$的矩阵，并设$\operatorname{sym} \xi = \frac12 (\xi + \xi^T)$，$\operatorname{tr} \xi = \sum_i \xi_i^i$。弹性方程为
$$ A \xi = \lambda (\operatorname{tr} \xi) I + 2\mu \operatorname{sym} \xi , \qquad A_{ij}^{\alpha\beta} = \lambda \, \delta_{i\alpha} \delta_{j\beta} + \mu \, ( \delta_{ij} \delta_{\alpha\beta} + \delta_{i\beta} \delta_{j\alpha} ) , $$ {#eq:esy-lame-coefficients}
其中$\delta_{ij}$在$1$成立时为$i = j$，否则为$0$。其形式为$A \xi : \xi = \lambda (\operatorname{tr} \xi)^2 + 2\mu |\operatorname{sym} \xi|^2$。若$u$和$\varphi$为位移，则$A \nabla u : \nabla \varphi = \sigma(u) : e(\varphi)$。
:::

如果我们将$\mathbb{R}$替换为$\mathbb{R}^N$，本书中的哪些工具仍然适用？表格是本章的纲要。

| 工具 | 一个方程 | 对于系统 |
| --- | --- | --- |
| 能量与Lax–Milgram | 第三章 | 可以，若该形式强制（@sec:esy-ellipticity，@sec:esy-elasticity） |
| Caccioppoli不等式、差商 | 第四章 | 可以（@sec:esy-linear） |
| 最大值原理 | 第五章 | 无（@exr:esy-no-maximum） |
| 冻结系数 | 第六章 | 可以（@sec:esy-linear） |
| Gehring与Meyers | 第七章 | 可以（@sec:esy-partial） |
| De Giorgi、Nash与Moser | 第九章 | 不可以，当$n \ge 3$时（@sec:esy-counterexample） |

::: check chk:esy-opening
1. 把平面情形$n = N = 2$下的@eq:esy-elasticity写成两个方程。
2. 平移$u(x) = b$的应变和应力是什么？$u(x) = \varepsilon x$的应变和应力又是什么？
3. 对于$N = 2$设$A \xi = \xi$。这个方程组由哪两个方程组成？
:::
