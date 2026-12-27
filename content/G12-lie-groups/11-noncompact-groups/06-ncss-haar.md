---
title: 哈尔测度
---

群 $G$是单模的（@prop:lhaa-unimodular），因此它只有一个哈尔测度（相差一个正因子），且该测度同时左不变和右不变。三个群 $K$、$A$ 和 $N$ 拥有各自的哈尔测度。我们需要连接它们与 $\mu_G$ 的密度。

设 $dk$ 是 $K$ 的左哈尔测度。设 $da$ 和 $dH$ 是 $\mathfrak{a}$ 的勒贝格测度，经 $\exp$ 搬到 $A$ 上。设 $dn$ 是幂零群 $N$ 的哈尔测度，该群也是单模的。

::: theorem thm:ncss-haar (因子中的哈尔测度) {lean="none: the proof needs the Iwasawa decomposition, which this library has not stated yet"}
1. $G$的哈尔测度为
$$ \int_G f \, d\mu_G = \int_K \int_A \int_N f(kan) \, e^{2\rho(\log a)} \, dn \, da \, dk $$ {#eq:ncss-haar-kan}
对所有非负的博雷尔函数 $f \ge 0$ 和所有可积函数 $f$，有
2. 设 $Z(G)$ 有限。存在常数 $c > 0$，使得
$$ \int_G f \, d\mu_G = c\int_K \int_{\mathfrak{a}^+} \int_K f(k_1\exp(H)k_2) \prod_{\alpha \in \Phi^+} \sinh(\alpha(H))^{m_\alpha} \, dk_1 \, dH \, dk_2 . $$ {#eq:ncss-haar-kak}
:::

对 $SL(n, \mathbb{R})$，函数 $e^{2\rho(\log a)}$ 是各数值 $a_i/a_j$（其中 $i < j$）的乘积。这是 @eq:mahl-kan 的密度，在那里称为 $\rho(a)$。

::: proof
*第一部分.* 设$\omega$是$G$上的最高阶左不变形式。由@eq:lhaa-velocities可知，在某些坐标下，$|\omega|$的密度等于左速度的行列式。由@eq:ncss-moved可知，$kan$处的左速度为$\operatorname{Ad}(an)^{-1}(U + H + \operatorname{Ad}(a)X)$，其中$U$和$H$是$K$与$A$中的左速度，而$X$是$N$中的右速度。由于$G$是单模群，故有$|\det\operatorname{Ad}(an)^{-1}| = 1$（@prop:lhaa-modular）。映射$(U, H, X) \mapsto U + H + \operatorname{Ad}(a)X$的行列式是$\operatorname{Ad}(a) = e^{\operatorname{ad}\log a}$在$\mathfrak{n}$上的行列式的常数倍。该行列式为$e^{2\rho(\log a)}$。映射$(k, a, n) \mapsto kan$是微分同胚，因此没有集合丢失。

*第二部分，映射。* 现在$K$是紧致的。设$M = Z_K(\mathfrak{a})$是闭子群，其李代数为$\mathfrak{m}$。考虑映射$F \colon K/M \times \mathfrak{a}^+ \times K \to G$，其中$F(k_1M, H, k) = k_1\exp(H)k_1^{-1}k$。设$g = F(k_1M, H, k)$。由嘉当分解，$g$确定了$\operatorname{Ad}(k_1)H$和$k$，又由@cor:ncss-kak知它确定了$H$。若$\operatorname{Ad}(k_1')H = \operatorname{Ad}(k_1)H$，则$l = k_1^{-1}k_1'$固定$H$。由于$H$是正则的，$\operatorname{Ad}(l)$保持了$\mathfrak{p}$中与$H$交换的元素的集合$\mathfrak{a}$。因此，它通过$W$中一个固定某个室的点的元素作用在$\mathfrak{a}$上。该元素是$1$，并且$l \in M$。因此$F$是单射。

*微分。* 空间$\mathfrak{k}$是$\mathfrak{m}$与满足$E \in \mathfrak{n}$的向量$U = E + \theta E$的和。因此$K/M$的维数是$\mathfrak{n}$，而$F$是维数相同的流形之间的映射。将各因子沿$k_1\exp(sU)$、$H + sH'$和$\exp(sV)k$，借助$V \in \mathfrak{k}$移动。如同@eq:ncss-moved中，$F$的导数为$\operatorname{Ad}(\exp(-H))U - U + H' + \operatorname{Ad}(k_1^{-1})V$，至多相差平移。对于$E \in \mathfrak{g}_\alpha$，有$\operatorname{Ad}(\exp(-H))E = e^{-\alpha(H)}E$和$\operatorname{Ad}(\exp(-H))\theta E = e^{\alpha(H)}\theta E$。因此
$$ \operatorname{Ad}(\exp(-H))(E + \theta E) = \cosh\alpha(H)\,(E + \theta E) - \sinh\alpha(H)\,(E - \theta E) . $$ {#eq:ncss-hyperbolic}
位于$\mathfrak{p}$中的部分是$-\sinh\alpha(H)(E - \theta E) + H'$，而$V$只给出$\mathfrak{k}$中的一部分。因此，行列式是$\prod_{\alpha \in \Phi^+}\sinh(\alpha(H))^{m_\alpha}$的常数倍，符号至多相差一个。它不恒为$0$于$\mathfrak{a}^+$上，并且$F$是到某个开集上的微分同胚。

*其余部分的测度为$0$。* 由@cor:ncss-kak知，像外的点形如$k_1\exp(H)k_1^{-1}k$，对某个$\alpha \in \Phi^+$满足$\alpha(H) = 0$。这些点位于有限多个流形$K/M \times \ker\alpha \times K$的像中，这些流形的维数为$\dim G - 1$。它们的测度为$0$（@prop:pou-mini-sard）。

*公式。* 于是$\int_G f \, d\mu_G$是$f \circ F$以该密度在$K/M \times \mathfrak{a}^+ \times K$上的积分。被积函数是$k_1M$的函数，而$M$是紧的，所以由@eq:lhaa-weil知，我们可以将积分扩展到$k_1 \in K$上，至多相差一个因子。固定$k_1$，令$k = k_1k_2$。由此得到@eq:ncss-haar-kak。
:::

::: remark rem:ncss-other-orders (其他顺序)
由$n' = ana^{-1}$得$dn' = e^{2\rho(\log a)} \, dn$，因此对$g = kna$，密度为$1$。群$K$是幺模的，因为$\operatorname{Ad}(K)$是紧的。因此$g \mapsto g^{-1}$保持$\mu_G$以及测度$dk$、$da$和$dn$不变。它将$kan$变为$n^{-1}a^{-1}k^{-1}$，因此对$g = nak$，密度为$e^{-2\rho(\log a)}$。
:::

::: example ex:ncss-ball ($SL(2, \mathbb{R})$中的球)
这里$\log a = \operatorname{diag}(t, -t)$，唯一正根为$\alpha(\log a) = 2t$，且$2\rho = \alpha$。因此$d\mu_G = e^{2t} \, dk \, dt \, dx$，至多相差一个因子。我们取@eq:mahl-hyperbolic中的因子：$K$的质量为$1$，且$d\mu_G = dk\,\frac{dx\,dy}{y^2}$时$y = e^{-2t}$。

设$\lVert g \rVert$是$|gv|$在$|v| = 1$时的最大值，并设$B_r = \{g : \log\lVert g \rVert \le r\}$。若$g = k_1\exp(H)k_2$，其中$H = \operatorname{diag}(t, -t)$且$t \ge 0$，则$\lVert g \rVert = e^t$。由第 2 部分，$B_r$的体积是$\int_0^r\sinh(2t) \, dt = \sinh^2r$的常数倍。集合$B_r$由使$i$移动距离至多$2r$的那些$g$组成。由于$g^{-1}(i) = -x + iy$，其体积是半径为$2r$的双曲圆盘的面积。因此
$$ \mu_G(B_r) = 2\pi(\cosh 2r - 1) = 4\pi\sinh^2r . $$ {#eq:ncss-ball}
对于$r = 1, 2, 3$，这是$17.36$，$165.30$和$1261.13$。当$r$较大时，它按$\pi e^{2r}$增长（@fig:ncss-volume）。
:::

::: figure fig:ncss-volume {fig=g12-ncss-volume width=0.72}
$SL(2, \mathbb{R})$中球$B_r$的体积，采用对数坐标。虚线是$\pi e^{2r}$。点线是$\mathbb{R}^3$中球的体积$\frac43\pi r^3$。
:::

对于中心有限的一般群，其密度远离室的壁时表现为$e^{2\rho(H)}$。因此形式$\rho$给出了增长率。

::: check chk:ncss-haar
1. 求$2\rho$以及$SL(2, \mathbb{C})$的两个密度。
2. @eq:ncss-haar-kak对紧群$G$说了什么？
3. 为什么第二部分需要有限中心？
:::
