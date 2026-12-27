---
title: 两个圆上的束
---

@fig:vbd-opening的两族直线都是$2$维流形，并有一个映射到圆周上，映射的每个纤维都是一条带有向量空间运算的直线。

## 圆柱体与莫比乌斯带

::: example ex:vbd-cylinder (圆柱体)
设 $E_0 = S^1 \times \mathbb{R}$，带有投影 $\pi(p, v) = p$。纤维 $\pi^{-1}(p) = \{ p \} \times \mathbb{R}$是一条直线，且构成一个向量空间，具有 $(p, v) + (p, w) = (p, v + w)$ 和 $c(p, v) = (p, cv)$。映射 $s(p) = (p, 1)$在每个纤维中选取一个点，且该点永不为 $0$。
:::

::: example ex:vbd-mobius-band (莫比乌斯带)
在$\mathbb{R} \times \mathbb{R}$上，将$(t, v)$与$(t + 2\pi, -v)$对应，对每个整数$m$，依次将$(t + 2\pi m, (-1)^m v)$对应。设$E_1$为类$[t, v]$的集合，配备商拓扑，并令$\pi[t, v] = (\cos t, \sin t)$。这定义良好，因为角度$t$和$t + 2\pi m$在$S^1$中给出同一个点。过$p = (\cos t, \sin t)$的纤维是满足$v \in \mathbb{R}$的类$[t, v]$的集合，是一个直线。其运算为
$$ [t, v] + [t, w] = [t, v + w] , \qquad c[t, v] = [t, cv] . $$ {#eq:vbd-mobius-operations}
它们不依赖于命名点$t$的角$p$：角$t + 2\pi$将三条高线都翻转了，且$-v - w = -(v + w)$。
:::

$E_1$是开莫比乌斯带。它是G1（@fig:spq-mobius）带的高度无限延伸而成的带状结构。它也是N2的莫比乌斯带去掉边界后的结果。

在每个点附近，$E_1$是一个乘积。固定一个角度$t_0$，令$J$为所有满足$(\cos t, \sin t)$且具有角度$t_0 < t < t_0 + 2\pi$的点的弧，即去掉一个点的圆。每个类$[t, v]$关于$J$恰好有一个代表元，其角度落在区间$(t_0, t_0 + 2\pi)$内。所以
$$ \Phi_J[t, v] = \big( (\cos t, \sin t), \, v \big) , \qquad t_0 < t < t_0 + 2\pi , $$ {#eq:vbd-mobius-chart}
兰兰是$\pi^{-1}(J)$到$J \times \mathbb{R}$的双射。它在每一纤维上是线性的，由@eq:vbd-mobius-operations可知，且它是同胚映射，因为商映射在条带$(t_0, t_0 + 2\pi) \times \mathbb{R}$上是开映射。在$J$处，带状区域是乘积$J \times \mathbb{R}$，如同圆柱一样。

## 章节

$E_0$或$E_1$的一个截面是映射$s \colon S^1 \to E$，满足对每个$p$都有$\pi(s(p)) = p$，即在每个纤维中选出一个点。柱面有截面$p \mapsto (p, 1)$，并且它没有零点。带子没有截面。

::: example ex:vbd-mobius-section (每个乐队部分都消失了)
设$s \colon S^1 \to E_1$为一个连续的截面。对每个$t$，写出$s(\cos t, \sin t) = [t, f(t)]$，其中高度$f(t)$取在角度$t$处。在每个$t$附近，函数$f$是弧$J$对应向量$\Phi_J \circ s$的第二个分量，因此$f$是连续的。角度$t + 2\pi$对应同一个点，所以$[t + 2\pi, f(t + 2\pi)] = [t, f(t)] = [t + 2\pi, -f(t)]$。
$$ f(t + 2\pi) = -f(t) . $$
若$f(0) = 0$，则$s$在$(1, 0)$处为零。若不然，$f(0)$与$f(2\pi)$符号相反，且由中间值定理，$f$在$(0, 2\pi)$内有零点。两种情况下，$s(p) = 0$在某点$p$成立。在@fig:vbd-opening的（b）图中，$f(t) = 0.8\cos(t/2)$在$t = \pi$处为零。
:::

因此，圆柱面和带状区域虽然每一点附近看起来一样，但整体上是不同的。一个映射$F \colon E_0 \to E_1$满足$\pi \circ F = \pi$，若它在每条纤维上都是线性同构，就会把截面$(p, 1)$映成$E_1$上一个没有零点的截面。所以这样的映射不存在，即使只要求连续也不行。

## 圆周的切丛

第二章的切丛$TS^1$是覆盖在圆上的一族直线。由@ex:tgt-circle-bundle可知，映射$(p, c) \mapsto (p, c \, \partial_\theta|_p)$是$S^1 \times \mathbb{R}$到$TS^1$上的微分同胚，并且在每条纤维上是线性的。因此$TS^1$是圆柱面，而不是带状面。作为平面上的向量集合，$T_pS^1$是经过$p$且垂直于$p$的直线，而$\partial_\theta|_p$是$p = (x, y)$处的向量$(-y, x)$。

::: check chk:vbd-pictures
1. $[\pi, 2] = [-\pi, -2]$是否在$E_1$中？是否在$[\pi, 2] = [3\pi, 2]$中？
2. $f(t) = \sin(t/2)$和$f(t) = \sin t$中哪一个给出$E_1$的截面$[t, f(t)]$？这个截面在何处为零？
3. 在$p = (0, 1)$中，哪个数$c$使向量$(-3, 0)$等于$T_pS^1$的$c \, \partial_\theta|_p$？
:::
