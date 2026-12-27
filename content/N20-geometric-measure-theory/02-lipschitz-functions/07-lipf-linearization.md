---
title: 把一个映射切成近似线性的小块
---

在$Df$存在的点附近，映射$f$看起来就像线性映射$Df(x)$。要测量$f$的像，我们需要更多：定义域中要有大块区域，使得同一个线性映射对所有点对都适用。误差因子是任取的数$t > 1$。第3章面积公式的证明就靠这个引理。

## 相差一个等距变换的线性映射

设$1 \le m \le N$，设$M$是一个$N$行$m$列的矩阵，作为从$\mathbb{R}^m$到$\mathbb{R}^N$的映射是单射。矩阵$M^{\mathsf T} M$是对称的，且对$v \ne 0$有$\langle v, M^{\mathsf T} M v \rangle = |Mv|^2 > 0$。由@thm:spec-square-root可知，它有一个正平方根$S$，即一个$m$阶对称矩阵，满足$S^2 = M^{\mathsf T} M$。所以
$$ |Sv|^2 = \langle v, S^2 v \rangle = \langle v, M^{\mathsf T} M v \rangle = |Mv|^2 \qquad \text{for all } v \in \mathbb{R}^m , $$ {#eq:lipf-square-root}
且$S$是正定的。就长度而言，映射$M$与从$\mathbb{R}^m$到自身的映射$S$一样好。具有有理数元素的对称正定矩阵构成这类映射的一个可数稠密集，我们把它们用作模型。

## 引理

::: lemma lem:lipf-linearization (近似线性的小块)
设$1 \le m \le N$，设$f \colon \mathbb{R}^m \to \mathbb{R}^N$为利普希茨映射，且设$t > 1$。使$f$可导且导数单射的点组成的集合$E$是博雷尔集。它是可数个互不相交的博雷尔集$E_1, E_2, \dots$的并，且具有如下性质：对每个$i$，存在一个$m$阶的对称正定矩阵$T_i$，使得
$$ \tfrac1t \, |T_i x - T_i y| \le |f(x) - f(y)| \le t \, |T_i x - T_i y| \qquad \text{for all } x, y \in E_i , $$ {#eq:lipf-linearization}
$$ \tfrac1t \, |T_i v| \le |Df(x) v| \le t \, |T_i v| \qquad \text{for all } x \in E_i \text{ and } v \in \mathbb{R}^m . $$ {#eq:lipf-linearization-derivative}
特别地，$f$在每个$E_i$上都是单射。
:::

::: proof
由@lem:lipf-borel可知，点集$D$以及映射$f$的可微点集$Df$均为贝尔集。可逆矩阵构成一个开集。因此$E$是一个贝尔集。

选取$\delta > 0$，使$\frac1t + \delta < 1 < t - \delta$成立。设$\mathcal{T}$为$m$阶、元素为有理数的对称正定矩阵的可数集合。对$T \in \mathcal{T}$和$k \in \mathbb{N}$，令$E(T, k)$为满足下述条件的点$x \in E$组成的集合：
$$ \big( \tfrac1t + \delta \big) |Tv| \le |Df(x) v| \le (t - \delta) |Tv| \qquad \text{for all } v \in \mathbb{R}^m , $$ {#eq:lipf-model-derivative}
$$ |f(y) - f(x) - Df(x)(y - x)| \le \delta \, |T(y - x)| \qquad \text{for all } y \text{ with } |y - x| < \tfrac1k . $$ {#eq:lipf-model-remainder}
由连续性，只需考虑有理坐标的向量$v$和点$y$。对固定的$v$和$y$，每个条件都描述一个博雷尔集。因此$E(T, k)$是博雷尔集。

*这些集合覆盖$E$。* 设$x \in E$且$M = Df(x)$，设$S$为@eq:lipf-square-root中的平方根。对$T \in \mathcal{T}$有$\big| |Mv| - |Tv| \big| = \big| |Sv| - |Tv| \big| \le |S - T| \, |T^{-1}| \, |Tv|$。若$T$趋于$S$，则$T^{-1}$趋于$S^{-1}$，且因子$|S - T| \, |T^{-1}|$趋于$0$。因此，对某个$T \in \mathcal{T}$，@eq:lipf-model-derivative成立。固定它。由于$|y - x| \le |T^{-1}| \, |T(y - x)|$，导数的定义给出：对大$k$，@eq:lipf-model-remainder成立。

*分块。* 把$\mathbb{R}^m$分成可数个互不相交的半开立方体$W$，每个的直径小于$\frac1k$。设$x, y \in E(T, k) \cap W$。则@eq:lipf-model-remainder适用；取@eq:lipf-model-derivative，对$v = y - x$成立，我们得到
$$ |f(y) - f(x)| \le |Df(x)(y - x)| + \delta |T(y - x)| \le t \, |T(y - x)| , $$
$$ |f(y) - f(x)| \ge |Df(x)(y - x)| - \delta |T(y - x)| \ge \tfrac1t \, |T(y - x)| . $$
因此集合$E(T, k) \cap W$具有这两个性质。它们共有可数多个，并且覆盖$E$。把它们编号为$E_1', E_2', \dots$，并令$E_i = E_i' \setminus (E_1' \cup \dots \cup E_{i-1}')$。由于$T_i$是单射，@eq:lipf-linearization表明$f$在$E_i$上是单射。
:::

因此像$f(E_i)$是平坦集合$T_i(E_i) \subset \mathbb{R}^m$的一个副本，每个距离的误差至多是因子$t$。这些小块是形状任意的博雷尔集。$Df$不是单射的集合被剩下。第3章我们证明，它的像在$m$维空间中测度为$0$。

::: example ex:lipf-bowl (碗形的十六块)
设$f(x) = \big( x_1, x_2, \frac12 |x|^2 \big)$在单位正方形上，取值于$\mathbb{R}^3$。对函数$h(x) = \frac12 |x|^2$，有$h(x) - h(y) = p \cdot (x - y)$，其中中点$p = \frac12(x + y)$时恰好成立。所以
$$ |f(x) - f(y)|^2 = |x - y|^2 + \big( p \cdot (x - y) \big)^2 , \qquad |Df(p) v|^2 = |v|^2 + (p \cdot v)^2 . $$
把正方形分成$16$个相等的小格。对中心为$c$的格子，令$T_c$为$Df(c)^{\mathsf T} Df(c) = I + c c^{\mathsf T}$的平方根。一个格子中两点的中点仍在该格内。所以引理的两个条件只需一个不等式：
$$ \tfrac1t |T_c v| \le \big( |v|^2 + (p \cdot v)^2 \big)^{1/2} \le t \, |T_c v| \qquad \text{for all } p \text{ in the cell and all } v . $$
按@sec:lipf-computing中的程序，对$16$个格子给出的最小$t$为$1.092$（四舍五入），所以$t = 1.1$足够。对$4$个格子，它给出$1.190$。@fig:lipf-linearization展示了这些格子。
:::

::: figure fig:lipf-linearization {fig=n20-lipf-linearization width=0.95}
(a) 单位正方形分成$16$个格子。(b) 格子上的曲面$x_3 = \frac12 (x_1^2 + x_2^2)$。在每个格子上，该映射与一个线性映射在所有距离上至多相差因子$t = 1.1$。平坦的小块（阴影）是各格子在线性映射下（取中心处的线性映射）的像。
:::

对于只满足利普希茨条件的映射，导数可能在一个稠密集上跳跃。该引理仍能找到小块，但它们不再是格子。

::: check chk:lipf-linearization
1. 设$f \colon \mathbb{R} \to \mathbb{R}^2$为利普希茨映射。矩阵$T_i$是什么？@eq:lipf-linearization-derivative在$|f'|$上说明了什么？
2. 为什么$\delta$必须同时满足$\frac1t + \delta < 1$和$1 < t - \delta$，且使用严格不等号？
3. 该引理对$m > N$成立吗？此时$E$是什么？
:::
