---
title: 模群
---

设$G = SL(n, \mathbb{R})$，$\Gamma = SL(n, \mathbb{Z})$。本节描述$n = 2$时的$G/\Gamma$，并计算余体积。我们需要先在$G$上取一组使哈尔测度容易计算的坐标，并且对所有$n$一起取这组坐标。设$K = SO(n)$，令$A$是对角矩阵$a = \operatorname{diag}(a_1, \dots, a_n)$（满足$a_i > 0$且$\det a = 1$）构成的群，令$N$是对角线上全为$1$的上三角矩阵群。

::: lemma lem:mahl-kan ($KAN$坐标下的哈尔测度) {lean="none: the proof is long and is left to a later pass"}
每个$g \in SL(n, \mathbb{R})$都能唯一地写成$g = kan$，其中$k \in K$，$a \in A$，$n \in N$。映射$(k, a, n) \mapsto kan$是从$K \times A \times N$到$G$的同胚。$G$的一个哈尔测度是
$$ d\mu_G(kan) = \rho(a) \, dk \, da \, dn , \qquad \rho(a) = \prod_{i < j} \frac{a_i}{a_j} , $$ {#eq:mahl-kan}
其中$dk$和$da$分别是$K$和$A$的哈尔测度，且$dn = \prod_{i < j} dn_{ij}$。
:::

::: proof
设$v_1, \dots, v_n$是$g$的各列。Gram-Schmidt过程给出标准正交向量$k_1, \dots, k_n$和数$a_i > 0$、$n_{ij}$，使得
$$ v_j = a_jk_j + \sum_{i < j} a_in_{ij}k_i . $$ {#eq:mahl-gram}
这就是$g = kan$。各因子唯一确定，并且连续依赖于$g$。另外，$\det k = \pm 1$的符号与$\det g = 1$相同，所以$k \in K$，$\det a = 1$。

设$B = AN$。群$K \times B$通过$(k, b)\cdot g = kgb^{-1}$作用在$G$上。由第一部分可知，这个作用是传递的，并且只有单位元有不动点，所以在$G$上不变Radon测度在差一个常数倍的意义下是唯一的。群$G$是单模的（@prop:lhaa-unimodular），所以$\mu_G$就是这样的测度。下面证明$\rho(a) \, dk \, da \, dn$也是一个。它在$K$下不变。右乘$n' \in N$把$n$变为$nn'$。新元素$n_{ij} + n'_{ij} + \sum_{i < l < j} n_{il}n'_{lj}$等于$n_{ij}$加上同一行中更靠近对角线的元素的一个函数，所以$dn$不变。右乘$a' \in A$得到$kana' = k(aa')(a'^{-1}na')$。元素$n_{ij}$乘上因子$a'_j/a'_i$，所以$dn$乘上因子$\rho(a')^{-1}$，而$\rho(aa') = \rho(a)\rho(a')$恰好把它消去。
:::

数$t_i = a_i/a_{i + 1}$（其中$1 \le i < n$）是$A$上的坐标。它们把$A$等同于$n - 1$个群$(0, \infty)$的乘积，所以可以取$da = \prod_i dt_i/t_i$。在$\rho$中，数$t_l$针对每一对$i \le l < j$各出现一次，所以$\rho(a) = \prod_l t_l^{l(n - l)}$。

现在令 $n = 2$。写出 $x = n_{12}$ 和 $y = a_2/a_1 = 1/t_1$。由于 $a_1a_2 = 1$，我们有 $a_1 = y^{-1/2}$ 和 $a_2 = y^{1/2}$。因此
$$ d\mu_G = t_1 \, dk \, \frac{dt_1}{t_1} \, dx = dk \, \frac{dx \, dy}{y^2} , $$ {#eq:mahl-hyperbolic}
其中$K$的总质量为$1$。基是$v_1 = y^{-1/2}k_1$，$v_2 = y^{-1/2}(xk_1 + yk_2)$。如果把向量看作复数，那么$v_2/v_1 = x + iy$。所以上半平面中的点$\tau(g) = v_2/v_1$就是这个基的形状，而$K$使它旋转。

设 $\gamma = \begin{pmatrix} p & q \\ r & s \end{pmatrix} \in \Gamma$。矩阵 $g\gamma$的列是 $pv_1 + rv_2$ 和 $qv_1 + sv_2$，所以
$$ \tau(g\gamma) = \frac{s\,\tau(g) + q}{r\,\tau(g) + p} . $$ {#eq:mahl-moebius}
因此，映射$\tau \mapsto (s\tau + q)/(r\tau + p)$在上半平面中的轨道就是格$g\mathbb{Z}^2$的形状。每个这样的$\Lambda$对应一个轨道；问题在于从每个轨道中选出一个点。@fig:mahl-modular画出了这个选择。

::: theorem thm:mahl-modular (模群是格) {lean="none: Mathlib has the fundamental domain, but not its finite measure"}
设 $\mathcal{F} = \{ \tau : \operatorname{Im}\tau > 0, \; |\tau| \ge 1, \; |\operatorname{Re}\tau| \le \frac12 \}$。

1. 上半平面中每个$SL(2, \mathbb{Z})$的轨道都与$\mathcal{F}$相交。
2. 若$\tau$是$\mathcal{F}$的内点，且它在$\gamma \in SL(2, \mathbb{Z})$下的像位于$\mathcal{F}$中，则$\gamma = \pm I$。
3. $\mathcal{F}$关于测度$dx \, dy/y^2$的面积是$\pi/3$。
4. $SL(2, \mathbb{Z})$是$SL(2, \mathbb{R})$中的格。关于测度@eq:mahl-hyperbolic，它的余体积是$\pi/6$。这个格不是余紧的。
:::

::: figure fig:mahl-modular {fig=g12-mahl-modular width=0.86}
定义域$\mathcal{F}$（深色部分）及其在$SL(2, \mathbb{Z})$作用下的部分像。箭头显示了$\mathcal{F}$的边界如何粘合：侧边粘合$\tau \mapsto \tau + 1$，弧边粘合$\tau \mapsto -1/\tau$。
:::

::: proof
1\. 设$\Lambda = g\mathbb{Z}^2$，并设$w_1$是$\Lambda$的最短非零向量。它是本原的，所以它是$\Lambda$的一组基$w_1, w_2$的第一个向量（这一点在@lem:gexp-discrete的证明中给出）。若定向为负，改变$w_2$的符号。然后给$w_2$加上$w_1$的一个倍数，使$\tau' = w_2/w_1$具有$|\operatorname{Re}\tau'| \le \frac12$。由于$|w_2| \ge |w_1|$，我们有$|\tau'| \ge 1$，故$\tau' \in \mathcal{F}$。$\Lambda$的两个正基相差$SL(2, \mathbb{Z})$中的一个元素。

2\. 设$v_1 = 1$和$v_2 = \tau$。由于$|\tau| > 1$和$|\operatorname{Re}\tau| < \frac12$，对整数$m$和$k \ne 0$，我们有
$$ |m + k\tau|^2 = m^2 + 2mk\operatorname{Re}\tau + k^2|\tau|^2 > m^2 - |mk| + k^2 \ge 1 . $$ {#eq:mahl-form-bound}
所以$\pm 1$是格$\mathbb{Z} + \mathbb{Z}\tau$仅有的最短向量。设$w_1, w_2$是由$\gamma$给出的基，满足$\tau' = w_2/w_1 \in \mathcal{F}$。对形状$\tau'$把$>$换成$\ge$做同样的计算，可知向量$w_1$是最短向量。因此$w_1 = \pm 1$。于是$w_2 = \pm(\tau + m)$，其中$m \in \mathbb{Z}$，并且$\tau' = \tau + m$。由$|\operatorname{Re}\tau| < \frac12$和$|\operatorname{Re}\tau'| \le \frac12$得到$m = 0$。所以$\gamma = \pm I$。

3\. 该面积为
$$ \int_{-1/2}^{1/2} \int_{\sqrt{1 - x^2}}^\infty \frac{dy}{y^2} \, dx = \int_{-1/2}^{1/2} \frac{dx}{\sqrt{1 - x^2}} = 2\arcsin\tfrac12 = \frac\pi3 . $$ {#eq:mahl-area}

4\. 令$F = \{ g : \tau(g) \in \mathcal{F} \}$。由第1部分，它与每个陪集相交。由第2部分，形状不在$\mathcal{F}$或其像的边界上的陪集与$F$恰好交于两点$\pm g$。边界及其可数多个像的测度为$0$。因此@lem:mahl-count给出$\operatorname{covol}(\Gamma) = \mu_G(F)/2 = \pi/6$。

如果$G/\Gamma$是紧的，就会存在紧集$C$，使$C\Gamma = G$。（有限个闭包紧的开集的像足以覆盖商空间。）满足$g \in C$和$v \in \mathbb{Z}^2 \setminus \{0\}$的数$|gv|$有下界$c > 0$，因为$|gv| \ge |v|/\lVert g^{-1} \rVert$。于是每个余体积为$1$的格，其所有非零向量的长度都$\ge c$。但$\operatorname{diag}(1/t, t)\mathbb{Z}^2$有一个长度为$1/t$的向量。
:::

::: example ex:mahl-special-points (两种特殊形状)
正方形格$\mathbb{Z}^2$的形状是$\tau = i$。旋转$90°$给出$SL(2, \mathbb{Z})$中一个阶为$4$、固定$i$的元素。*六角格*的形状是$\tau = \frac12 + \frac{\sqrt3}{2}i$，即$\mathcal{F}$的角点。旋转$60°$给出一个阶为$6$的元素。另一个角点$-\frac12 + \frac{\sqrt3}{2}i$是同一个格换了一组基。$\mathcal{F}$的其他点上只有$\pm I$固定该点（@exr:mahl-hexagonal）。
:::

第12.1节中的随机格现在有了确切含义。$X_2$上的不变概率测度是测度$\lambda$的$6/\pi$倍。它的形状在$\mathcal{F}$上的密度为$\frac{3}{\pi} \, dx \, dy/y^2$，并且方向是均匀的，与形状无关。

::: check chk:mahl-modular
1. 在@eq:mahl-moebius中求$\tau \mapsto \tau + 1$和$\tau \mapsto -1/\tau$的矩阵。
2. 所有格点中，哪一部分的形状满足$\operatorname{Im}\tau > 2$？
3. 第2部分的证明在哪里需要$|\tau| > 1$，而不只是需要$|\tau| \ge 1$？
:::
