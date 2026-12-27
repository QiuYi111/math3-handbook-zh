---
title: 一个方程导出两个导数
---

## 恒等式以及缺失的部分

对于一个函数$u \in C_c^\infty(\mathbb{R}^n)$，两次分部积分会移动导数：
$$ \int \partial_{ij} u \, \partial_{ij} u \, dx = -\int \partial_{j} u \, \partial_{iij} u \, dx = \int \partial_{jj} u \, \partial_{ii} u \, dx . $$
$i$与$j$的和是
$$ \int |D^2 u|^2 \, dx = \int (\Delta u)^2 \, dx . $$ {#eq:edq-identity}
@lem:ewk-hessian把这一点推广到所有$u \in H_0^2(U)$。@fig:edq-opening给出了一个例子。现在设$u$是$-\Delta u = f$的弱解，且满足$f \in L^2(U)$。我们希望从右向左读@eq:edq-identity，并得出$D^2 u \in L^2$。这里缺少三样东西。

1. *导数。* 这个恒等式对具有二阶导数的函数成立。我们的$u$只有一个导数。我们必须证明二阶导数存在，而包含二阶导数的公式无法证明这一点。
2. *紧支集。* 解在$\partial U$附近不消失。我们必须进行截断，而截断会引入包含$u$和$\nabla u$的新项。
3. *边界。* 在$\partial U$之前我们完全无法截断。在那一点，边界形状起决定作用。

@sec:edq-quotients、@sec:edq-caccioppoli和@sec:edq-boundary依次回答这些要点。

## 一元情况

在维度$1$中，方程本身包含唯一的二阶导数。让$-u'' = f$在$(0, 1)$上以弱意义成立，且满足$f \in L^2$。这说明$-f$是$u'$的弱导数，因此$u \in H^2(0, 1)$。当有系数时，已有值得注意之处。

::: example ex:edq-jump (发生跃变的系数)
@ex:ewk-wall的温度$u$在$(0, 1)$上满足$-(A u')' = 0$，其中左半部分$A = 1$，右半部分$A = 4$。通量$A u' = -1.6$是常数，因而尽可能光滑。但$u'$在$x = \frac12$处从$-1.6$跳到$-0.4$。有跳跃的函数在$L^2$中没有弱导数，所以$u \notin H^2$。

一般地，$u' = \frac{q}{A}$，其中$q$是常数。因此，若$A$是利普希茨的，则$u' \in H^1(0, 1)$，因为此时$\frac1A$也是利普希茨的（@prop:esb-lipschitz）。$u$的导数与$A$一样光滑，不会更光滑。
:::

因此，对系数施加条件是必要的。@sec:edq-interior中的定理要求系数是利普希茨的。

## 证明的思路

先假设$u$是光滑的，并令$\zeta$为截断函数。将$v = -\partial_k (\zeta^2 \partial_k u)$代入弱方程$\int \nabla u \cdot \nabla v \, dx = \int f v \, dx$，并把$\partial_k$移到另一个因子上。左边变为
$$ \int \nabla \partial_k u \cdot \nabla (\zeta^2 \partial_k u) \, dx = \int \zeta^2 |\nabla \partial_k u|^2 \, dx + 2 \int \zeta \, \partial_k u \, \nabla \partial_k u \cdot \nabla \zeta \, dx . $$
右边的第一项正是我们想要的。第二项中二阶导数只出现一次，因此可以用第一项的一小部分来吸收它。整个计算就是这些。

对弱解来说，这个$v$是不允许的，因为它含有$u$的两个导数，而应少一个导数。办法是把$\partial_k$换成步长为$h$的差商。这样$v$就是带有光滑因子的$u$的平移副本之和，和$u$一样好。计算过程不变，且界与$h$无关。

::: check chk:edq-opening
1. 对于$u = x^2 - y^2$我们有$\Delta u = 0$和$|D^2 u|^2 = 8$。为什么这不与@eq:edq-identity相矛盾？
2. 计算正方形$(0, 2\pi)^2$上$u = \sin x \, \sin 2y$的@eq:edq-identity两边。尽管$u$没有紧支集，为什么恒等式仍然成立？
3. 在$(-1, 1)$上设$A(x) = 1 + \sqrt{|x|}$，并设$(A u')' = 0$且$u' \ne 0$。是否有$u \in H^2(-1, 1)$？
:::
