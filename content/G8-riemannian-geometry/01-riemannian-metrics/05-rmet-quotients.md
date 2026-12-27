---
title: 商空间由覆盖作用得到
---

若淹没的纤维是离散的，则$H_p = T_pM$，且黎曼淹没是局部等距。覆盖映射就是这种情况。@fig:rmet-opening的拼接正方形是$\mathbb{R}^2$在平移$x \mapsto x + 2\pi m$、$m \in \mathbb{Z}^2$下的商空间。

::: proposition prop:rmet-covering-metric (度量与覆盖)
1. 设$(M, g)$为黎曼流形，$\pi \colon \tilde{M} \to M$为覆盖映射，且$\tilde{M}$连通。则$\tilde{M}$上恰好存在一个光滑结构和一个度量，使得$\pi$是局部等距。每个覆叠变换都是$\tilde{M}$的等距变换。
2. 设$\Gamma$是连通黎曼流形$(M, g)$的等距变换群，其作用是覆盖空间作用。则$M/\Gamma$上恰好存在一个光滑结构和一个度量，使得$q \colon M \to M/\Gamma$是局部等距。
:::

::: proof
*第一部分.* 两个在$\tilde{M}$中有不同像的点具有不相交的邻域，这些邻域在$M$中的原像也是不相交的。像相同的两点位于不同的层中。因此$\tilde{M}$是豪斯多夫空间。

覆盖$M$的可数多个连通且均匀覆盖的坐标图域$U_1, U_2, \dots$。开集$U_i \cap U_j$有可数多个连通分支，且在每个分支上，每张$U_i$上的分支恰好与一张$U_j$上的分支相交。因此，从一张分支出发，仅能通过相邻分支的链到达可数多张分支。这些分支的并集是开集，其余所有分支的并集也是开集。由于$\tilde{M}$是连通的，这些就是所有的分支，因而$\tilde{M}$是第二可数的。

坐标图必须与$V$上的坐标图$x$相容，即$x \circ \pi|_V$在$U$上是光滑的，并且各集合两两不相交。坐标变换就是$M$的坐标变换。度量必须是$\pi^*g$。覆叠变换$\varphi$在两张坐标图上局部是$(\pi|_{V'})^{-1} \circ \pi|_V$。所以它是光滑的，且$\varphi^*\pi^*g = (\pi \circ \varphi)^*g = \pi^*g$。

*第二部分.* 由@thm:covr-orbit知，$q$是覆盖映射，且是开映射。因此$M/\Gamma$是第二可数的。我们证明它是豪斯多夫的。设$x, y \in M$位于不同轨道中。存在$\epsilon > 0$，使得在$y$的半径为$\epsilon$的球$V$上，集合$\gamma V$两两不相交（@thm:tlie-distance-metrizes）。因此，$x$的轨道至多有一个点落在$V$中，且$\delta = \inf_\gamma d(\gamma x, y) > 0$。设$B_x$、$B_y$分别是$x$和$y$的半径为$\frac{\delta}{2}$的球。若$\gamma B_x$与$\gamma' B_y$有公共点，则$d(\gamma'^{-1}\gamma x, y) < \delta$，这不可能。因此$q(B_x)$与$q(B_y)$是不相交的开集。

$M/\Gamma$的坐标图必须为$x \circ (q|_V)^{-1}$，其中$V$是$M$的坐标图$x$的定义域，且集合$\gamma V$两两不相交。在每个点附近，映射$(q|_{V'})^{-1} \circ q|_V$是某个$\gamma \in \Gamma$的作用，而它是光滑的。所以这些坐标图构成光滑图册，且$q$是局部微分同胚。它的纤维就是$\Gamma$的轨道。由@thm:rmet-quotient-metric，恰好存在一个度量使得$q$是黎曼淹没，即是局部等距。
:::

## 射影空间与透镜空间

群$\{ 1, -1 \}$在$S^n$上自由地、以等距方式作用，所以该作用是覆盖空间作用（@lem:covr-finite-free）。因此$\mathbb{R}P^n$有一个局部上与$S^n$的度量相同的度量。$[x]$与$[y]$的距离是$\arccos |x \cdot y|$，即$x$到$y$和到$-y$的两个距离中较小的一个。原因在于：$\mathbb{R}P^n$中的曲线可提升为从$x$到$y$或到$-y$的同长曲线。

设$\zeta = e^{2\pi i/p}$，且$q$与$p$互素。$(z_1, z_2) \mapsto (\zeta z_1, \zeta^q z_2)$是$S^3$的等距变换，生成一个阶为$p$的群，其作用是覆盖空间作用（@prop:covr-lens）。因此透镜空间$L(p, q)$有一个局部上与$S^3$的度量相同的度量。

## 平坦环面

设$v_1, \dots, v_n$是$\mathbb{R}^n$的一组基。集合$\Lambda = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_n$是$\mathbb{R}^n$中的格。给定的球中只有有限多个$\Lambda$的点，因为它们在该基下的坐标是有界整数。因此$\Lambda$有最短的非零向量。若$\ell$是它的长度，$V$是半径为$\frac{\ell}{2}$的球，则集合$\lambda + V$，$\lambda \in \Lambda$，两两不相交。因此，沿$\Lambda$的平移是覆盖空间作用。

::: definition def:rmet-flat-torus (平坦环面)
$n$维的**平坦环面**是由格$\Lambda$所得的$\mathbb{R}^n/\Lambda$，带有@prop:rmet-covering-metric的度量。
:::

把标准基映到$v_1, \dots, v_n$的线性映射给出从$\mathbb{R}^n/\mathbb{Z}^n$到$\mathbb{R}^n/\Lambda$的微分同胚。所以同维的平坦环面都微分同胚，但长度可以区分它们。$\mathbb{R}^n/\Lambda$中的闭曲线提升为从点$x$到$x + \lambda$的曲线，其中$\lambda \in \Lambda$，且它可缩当且仅当$\lambda = 0$（@thm:covr-orbit）。它的长度至少为$|\lambda|$，线段时取等。因此最短的不可缩闭曲线的长度等于$\Lambda$的最短非零向量的长度。

::: example ex:rmet-square-hexagon (正方形与六边形环面)
正方形格$\mathbb{Z}^2$的最短长度是$1$。六边形格由两条长度同为$s$、夹角为$\frac{\pi}{3}$的向量张成。它的基本格面积为$\frac{\sqrt3}{2} s^2$，对$s = \sqrt{2/\sqrt3} = 1.07457$取值得到$1$。因此这两个环面面积相同，但不等距（@fig:rmet-tori）。
:::

::: figure fig:rmet-tori {fig=g8-rmet-tori width=0.95}
两个格，基本格面积都为$1$，以及它们的最短非零向量。（a）正方形格有四条长度为$1$的向量。（b）六边形格有六条长度为$1.07457$的向量。
:::

::: proposition prop:rmet-flat-tori (平坦环面何时等距)
两个扁平环面$\mathbb{R}^n/\Lambda$和$\mathbb{R}^n/\Lambda'$是等距的，当且仅当存在一个正交矩阵$A \in O(n)$满足$A\Lambda = \Lambda'$。
:::

::: proof
设$q, q'$是两个商映射。若$A\Lambda = \Lambda'$且$A \in O(n)$，则$q(x) \mapsto q'(Ax)$是良定义的双射。它局部是$q' \circ A \circ q^{-1}$，因此是等距。

反之，设$F \colon \mathbb{R}^n/\Lambda \to \mathbb{R}^n/\Lambda'$是等距。由于$\mathbb{R}^n$单连通，$F \circ q$有一个提升$\tilde{F} \colon \mathbb{R}^n \to \mathbb{R}^n$，满足$q' \circ \tilde{F} = F \circ q$（@cor:covr-simply-connected-lift）。设$\tilde{E}$是$F^{-1} \circ q'$的一个提升，满足$\tilde{E}(\tilde{F}(0)) = 0$。则$\tilde{E} \circ \tilde{F}$与恒等映射都是$q$的提升，且在$0$处相等，所以它们相等。同理$\tilde{F} \circ \tilde{E}$也是恒等映射。所以$\tilde{F}$是双射，并且它是局部等距，因为$q$、$q'$和$F$都是。因此它是$\mathbb{R}^n$的等距，保持距离。

令$b = \tilde{F}(0)$，$A(x) = \tilde{F}(x) - b$。则$A$保持距离，且$A(0) = 0$。由$2 \, x \cdot y = |x|^2 + |y|^2 - |x - y|^2$可知$A$保持点积。因此$A(e_i)$构成标准正交基，而$A(x) \cdot A(e_i) = x_i$说明$A$是线性的。于是$A \in O(n)$。

对$\lambda \in \Lambda$，有$q'(\tilde{F}(\lambda)) = F(q(\lambda)) = F(q(0)) = q'(\tilde{F}(0))$。所以$A\lambda = \tilde{F}(\lambda) - \tilde{F}(0) \in \Lambda'$。对$\tilde{E}$也成立，其线性部分是$A^{-1}$。因此$A\Lambda = \Lambda'$。
:::

矩阵$A$可以有行列式$-1$，所以一个格和它的镜像给出等距的环面。

在$2$维时，可用计算判定。称$\Lambda$的基$a, b$为约化基，如果
$$ 0 \le 2 \langle a, b \rangle \le |a|^2 \le |b|^2 . $$ {#eq:rmet-reduced}

::: algorithm alg:rmet-lattice (平面格的一个约化基)
1. 输入：格的一组基$a, b$
2. 如果$|b| < |a|$，交换$a$和$b$
3. 令$m$是最接近$\frac{\langle a, b \rangle}{|a|^2}$的整数，并令$c = b - ma$
4. 如果 $|c| < |b|$，则将 $b$ 替换为 $c$，并执行第 2 步。
5. 如果 $\langle a, b \rangle < 0$，则将 $b$ 替换为 $-b$
6. 返回 $a, b$
:::

每次回到步骤2，$|a|^2 + |b|^2$都会变小。长度小于给定向量的格点向量只有有限个，所以循环会结束。于是$|c| \ge |b|$，从而$2|\langle a, b \rangle| \le |a|^2$，且@eq:rmet-reduced成立。函数`Reduce`在`examples/G8/metrics`中把$(4, 1), (7, 4)$变成$(-1, 2), (-4, -1)$，满足$|a|^2 = 5$、$\langle a, b \rangle = 2$和$|b|^2 = 17$。

$|a|^2, \langle a, b \rangle, |b|^2$决定环面的等距类。设$k, l$为满足$l \ne 0$的整数。由@eq:rmet-reduced，
$$ |ka + lb|^2 \ge (k^2 - |kl| + l^2) |a|^2 + l^2 (|b|^2 - |a|^2) \ge |b|^2 , $$ {#eq:rmet-lattice-minima}
因为$k^2 - |kl| + l^2 \ge 1$。所以$|a|$是非零向量的最短长度，而$|b|$是使长度不超过$\rho$的格点向量张成平面的最小数$\rho$。再结合正方形$|a|^2|b|^2 - \langle a, b \rangle^2$的面积，就确定了$\langle a, b \rangle \ge 0$。因此，三个数由格点决定。反过来，若两个格点的这三个数相同，则把一个约化基映到另一个约化基的线性映射是正交的，由@prop:rmet-flat-tori知两个环面等距。

::: check chk:rmet-quotients
1. 由$(1, 0), (0, 2)$张成的格点与由$(1, 0), (1, 2)$张成的格点所对应的环面是否等距？
2. 计算由$(2, 0)$和$(1, 1)$张成的格点的约化数。它对应哪个环面？
:::
