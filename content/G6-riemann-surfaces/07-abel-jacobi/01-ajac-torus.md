---
title: 再次来看环面
---

第5章用群律描述了环面上的主除子。本节用$dz$的积分表达同样的内容，这种形式对每个紧致曲面都有意义。

## 点作为积分

设$\Lambda \subset \mathbb{C}$为一个格，且$X = \mathbb{C}/\Lambda$。固定一个基点$p_0 = [z_0]$。设$\gamma$是从$p_0$到某点$p$的一条路径。它在$\mathbb{C}$上的提升从$z_0$出发，终止于某个$z$，且满足$[z] = p$，并有$\int_\gamma dz = z - z_0$。另一条从$p_0$到$p$的路径给出另一条提升，其终点相差$\Lambda$中的一个元素。因此，该类
$$ A(p) = \int_{p_0}^p dz \bmod \Lambda $$ {#eq:ajac-torus-map}
与路径无关，且在群$\mathbb{C}/\Lambda$中为元素$A(p) = p - p_0$。当$p_0 = [0]$时，映射$A$是$X$上的恒等映射。

现在设$D = \sum_i n_i [a_i]$是$X$上次数为$0$的除子。由@prop:divl-torus-classes可知，它是主除子当且仅当$\sum_i n_i a_i = 0$在$\mathbb{C}/\Lambda$中成立。由@eq:ajac-torus-map可知这意味着
$$ \sum_i n_i \int_{p_0}^{[a_i]} dz \in \Lambda . $$ {#eq:ajac-torus-abel}
基点无关，因为 $\sum_i n_i = 0$。集合 $\Lambda$ 也是积分集合：它是函数 $dz$ 沿闭合路径的周期构成的集合（@ex:sdf-torus-periods）。因此，@eq:ajac-torus-abel 只涉及函数 $dz$ 的积分。

## 亏格$g$的情形下的问题

设$X$为亏格为$g$的紧黎曼面，设$\omega_1, \dots, \omega_g$为$\Omega(X)$的一个基（@thm:hodg-dimension）。对于路径$\gamma$，我们取向量$\big( \int_\gamma \omega_1 , \dots , \int_\gamma \omega_g \big) \in \mathbb{C}^g$。具有相同端点的两条路径给出的向量之差是一个闭路径的向量。由@thm:sdf-period-map可知，闭路径的向量只依赖于它在$H_1(X, \mathbb{Z}) \cong \mathbb{Z}^{2g}$中的同伦类。这就剩下三个问题。

1. 闭路径的向量应在$\mathbb{C}^g = \mathbb{R}^{2g}$中构成一个格。第7.2至7.4节证明这一点。
2. 次数为$0$的除子应是主除子，当且仅当对应的向量和属于这个格。这就是第7.5节的阿贝尔定理。
3. $\mathbb{C}^g$中每个向量模这个格后，应是某个次数为$0$的除子的向量。这是雅可比反演问题，第7.6节解决了它。

当$g = 0$时，不存在非零的全纯微分，$\mathbb{C}^0$是一个点，所有条件都自然成立。在$\mathbb{P}^1$上，每个次数为$0$的除子都是主除子（@prop:divl-sphere-classes），正如第二个问题所预测的那样。

::: example ex:ajac-half-periods ($y^2 = x^5 - 1$上的半周期)
设$X$为亏格为$2$的曲面$y^2 = x^5 - 1$，具有$\omega_1 = dx/y$和$\omega_2 = x \, dx/y$。设$\zeta = e^{2 \pi i/5}$，并设$p = (1, 0)$和$q = (\zeta, 0)$为两个分歧点。把从$1$到$\zeta$的线段提升为曲面$X$上从$p$到$q$的路径$\gamma$。该线段的另一条提升是$\sigma \circ \gamma$，其中$\sigma(x, y) = (x, -y)$。由于$\sigma^* \omega_j = - \omega_j$，我们有$\int_{\sigma \circ \gamma} \omega_j = - \int_\gamma \omega_j$。因此，沿$\gamma$前进再沿$\sigma \circ \gamma$返回的闭路径，其积分为$2 \int_\gamma \omega_j$，对$j$同时成立。这符合第二个问题，因为$2q - 2p$是$(x - \zeta)/(x - 1)$的除子。除子$q - p$不是主除子，因为存在只有一个单极点的函数只可能在$\mathbb{P}^1$上（@cor:brc-simple-pole）。
:::

下一节利用这样的闭合路径，在两个分支点之间的线段上构建$H_1(X, \mathbb{Z})$的基础。

::: check chk:ajac-torus
1. 设$\Lambda = \mathbb{Z} + i \mathbb{Z}$且$D = [\frac{1}{2}] + [\frac{i}{2}] - 2 [a]$。对哪些$a$，$D$是主除子？
2. 为什么@eq:ajac-torus-abel中的和不依赖于$p_0$？当考虑次数为$1$的除子时，会发生什么变化？
3. 对于点@ex:ajac-half-periods，求一个除子为$5q - 5p$的函数，或证明不存在这样的函数。
:::
