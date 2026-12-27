---
title: 整数上的带无穷远点的直线
---

## 两条直线和一条规则

在域$k$上，射影直线的一个点是比值$(x_0 : x_1)$。若$x_0 \ne 0$，它由数$t = x_1/x_0$给出。若$x_1 \ne 0$，它由$u = x_0/x_1$给出。两者都非零时，$u = 1/t$。所以$\mathbb{P}^1$是两条直线在$t \ne 0$且$u \ne 0$处粘合而成（@ex:vspc-origins）。规则$u = 1/t$的系数在$\mathbb{Z}$中，所以它不需要域。

取$U_0 = \operatorname{Spec}\mathbb{Z}[t]$和$U_1 = \operatorname{Spec}\mathbb{Z}[u]$，即整数上的两条仿射直线（@sec:aff-points）。开集$D(t) \subseteq U_0$的环是$\mathbb{Z}[t, t^{-1}]$，$D(u) \subseteq U_1$的环是$\mathbb{Z}[u, u^{-1}]$。满足$u \mapsto t^{-1}$的环同构给出一个同构$D(t) \to D(u)$（@cor:aff-duality）。由@thm:lrs-glue-spaces，这两条直线粘合成一个局部环空间。这就是$\mathbb{Z}$上的*射影直线*，记作$\mathbb{P}^1_{\mathbb{Z}}$。

不在$D(t)$中的$U_0$的点是包含$t$的素理想。它们是$(t)$和$(p, t)$（$p$为素数）。所以$\mathbb{P}^1_{\mathbb{Z}}$由$U_1$组成，并在每个素数和$(0)$上方的纤维中各多一个点。

## 函数

$\mathbb{P}^1_{\mathbb{Z}}$上的函数是由多项式$f(t) \in \mathbb{Z}[t]$和多项式$g(u) \in \mathbb{Z}[u]$组成的一对，它们在重叠处相等，即
$$ f(t) = g(t^{-1}) \quad \text{in } \mathbb{Z}[t, t^{-1}] . $$
左边没有$t$的负幂，右边没有正幂。所以$f = g$是常数，$\mathbb{P}^1_{\mathbb{Z}}$上的全局函数是整数。如果$\mathbb{P}^1_{\mathbb{Z}}$是仿射的，它就同构于$\operatorname{Spec}\mathbb{Z}$（@cor:aff-canonical-map）。但它在$2$上的纤维不止一个点。所以它不是仿射的，不能用一个环来研究。

## 路径与它们的交点

设$a$和$b$是互素的整数。对素数$p$，它们在$\mathbb{F}_p$中不同时为$0$，所以$(a : b)$是$\mathbb{F}_p$上射影直线的一个点。这些点组成数$t = b/a$在@fig:schm-opening中的路径。整数$c$的路径是$(1 : c)$，$\infty$的路径是$(0 : 1)$。

两条路径$(a : b)$和$(c : d)$在$p$处经过同一个点，当且仅当两个向量在$\mathbb{F}_p^2$中成比例，即当且仅当
$$ p \ \text{ divides } \ ad - bc . $$ {#eq:schm-meet}
对于$0$和$2$，行列式为$1 \cdot 2 - 0 \cdot 1 = 2$，所以这两条路径只在$2$处相交。对于$3/5$和$\infty$，行列式为$5 \cdot 1 - 3 \cdot 0 = 5$。对于$3/5$和$2$，行列式为$5 \cdot 2 - 3 \cdot 1 = 7$。对于整数$c$和$\infty$，行列式为$1$，所以整数永远不会和$\infty$相交。

在域上，$\mathbb{P}^1$的两个不同点始终不同。在$\mathbb{Z}$上，两个不同有理数的路径可以在有限多个素数处相交，@sec:schm-computing用程序找出这些素数。在@sec:schm-projective-points中我们将看到，这条路径是一个态射$\operatorname{Spec}\mathbb{Z} \to \mathbb{P}^1_{\mathbb{Z}}$。

::: check chk:schm-opening
1. $4/9$的路径在$2$、$3$、$5$和$7$处分别经过哪些点？
2. $1/2$与$5/3$的路径在哪些素数上相交？
3. 沿$u = -1/t$将两条线粘合。求全局函数。结果是否同构于$\mathbb{P}^1_{\mathbb{Z}}$？
4. 你能用$u = 2/t$把两条线粘合起来吗？
:::
