---
title: 具有密度的集合
---

设$\mu$是$\mathbb{R}^n$上的 Radon 测度，并设$s \ge 0$。回顾@def:hcov-density的上密度$\Theta^{*s}(\mu, x)$和下密度$\Theta_*^s(\mu, x)$。分母为$\omega_s r^s$。对于测度有限的集合$E$，其测度为$\mathcal{H}^s$，上密度在$E$的几乎每个点处都介于$2^{-s}$与$1$之间（@cor:hcov-density-bounds）。

## 正则集合

若 Borel 集$E$满足$0 < \mathcal{H}^s(E) < \infty$，则当它满足下列条件时，称它在 Besicovitch 意义下是*正则的*：
$$ \Theta_*^s(\mathcal{H}^s \llcorner E, x) = \Theta^{*s}(\mathcal{H}^s \llcorner E, x) = 1 \qquad \text{for } \mathcal{H}^s\text{-almost every } x \in E . $$ {#eq:mdns-regular}
由于上密度几乎处处至多为$1$，所以$E$是正则的，当且仅当下密度几乎处处至少为$1$。

由@thm:rcfb-tangent可知，每个$m$-可求长的 Borel 集$E$，若满足$0 < \mathcal{H}^m(E) < \infty$，就是正则的。因此，有限条光滑曲线的并集对$s = 1$是正则的。在曲线的端点处密度为$\frac12$，但这样的点构成零测集。

@def:rcfb-four-corner中的四边形集合满足$s = 1$，它不是正则的。我们在@sec:mdns-computing和@exr:mdns-four-corner中计算它的商。所以，整数维本身不足以保证密度存在。

## 自相似集的下密度

$F$是相似映射$f_1, \dots, f_q$的不变集，相似比为$r_i \in (0, 1)$；它是唯一满足$F = \bigcup_i f_i(F)$的非空紧集（@thm:cmap-hutchinson）。它的相似维数$s$满足$\sum_i r_i^s = 1$。

::: proposition prop:mdns-self-similar (自相似集中的球)
设$F$是$\mathbb{R}^n$中的相似映射的不变集，其相似比为$r_1, \dots, r_q$，设$s > 0$是它们的相似维数，并假设$\mathcal{H}^s(F) > 0$。设$r_{\min}$是最小的相似比。那么$F$的直径为正，并且对每个$x \in F$和$0 < r < \operatorname{diam} F$
$$ \mathcal{H}^s(F \cap \overline{B}(x, r)) \ge \Big( \frac{r_{\min}}{\operatorname{diam} F} \Big)^s \mathcal{H}^s(F) \, r^s . $$
所以，在每一个$x \in F$处，下密度$\Theta_*^s(\mathcal{H}^s \llcorner F, x)$为正。
:::

::: proof
由@thm:haus-self-similar可知，测度是有限的。当$s > 0$时，单点的测度为$0$，因此$\operatorname{diam} F > 0$。由$F = \bigcup_i f_i(F)$可得下标$i_1, i_2, \dots$，使得$x$落在每个集合$F_k = f_{i_1} \circ \dots \circ f_{i_k}(F)$中。集合$F_k$是$F$按比例$\varrho_k = r_{i_1} \cdots r_{i_k}$缩放的副本。

设$k$是满足$\varrho_k \operatorname{diam} F \le r$的第一个下标。由于$r < \operatorname{diam} F$，我们有$k \ge 1$，并且由$k$的选择得到$\varrho_k \operatorname{diam} F > r_{\min} \, r$。集合$F_k$包含$x$，其直径至多为$r$，因此$F_k \subset F \cap \overline{B}(x, r)$。由@prop:haus-scaling
$$ \mathcal{H}^s(F \cap \overline{B}(x, r)) \ge \mathcal{H}^s(F_k) = \varrho_k^s \, \mathcal{H}^s(F) \ge \Big( \frac{r_{\min} \, r}{\operatorname{diam} F} \Big)^s \mathcal{H}^s(F) . $$
:::

在开集条件下，假设$\mathcal{H}^s(F) > 0$成立，这由@thm:haus-self-similar的第二部分给出。对康托集，该命题给出下密度的下界$6^{-s} = 0.3229$；在$x = 0$处，真实值为$0.4170$。

## 康托集的另一个点

$\frac14 = 0.020202\ldots$写成$3$进制后的数属于$C$，并且不是任何区间的端点。

::: example ex:mdns-quarter (点$\frac14$处的商)
$C$的第一个映射把$\frac34$送到$\frac14$，而反射$x \mapsto 1 - x$交换这两个点。所以在$\frac14$附近，集合$C$是它自身按比例$\frac13$的反射副本，而该点保持不动。$\frac13$右侧的间隙止于$\frac23 = \frac14 + \frac{5}{12}$。因此，当$3r < \frac54$时$q(\frac14, r) = q(\frac14, 3r)$，所以只需研究一个周期，即$\frac{5}{36} \le r \le \frac{5}{12}$。

当$\frac14 \le r \le \frac{5}{12}$时，球包含$C$的左半部分，不含其他质量，因此$q = \frac12 (2r)^{-s}$。这个值在$r = \frac14$处最大，为$\frac12 \cdot 2^s = 2^{s-1} = 0.7743$。

对$\frac{5}{36} \le r \le \frac14$，令$t = \frac14 - r$，于是$0 \le t \le \frac19$。球在右侧越过$\frac13$，在左侧漏掉$[0, t]$中测度为$F(t)$的部分。因此$q = (\frac12 - F(t))(2r)^{-s}$，其中$2r = \frac12 (1 - 4t)$。

*上方.* 我们证明$\frac12 - F(t) \le 2^{s-1} (2r)^s = \frac12 (1 - 4t)^s$。由@eq:mdns-extremes得$F(t) \ge 2^{-s} t^s$。函数$2^{-s} t^s$是凹函数，$\frac12 (1 - (1 - 4t)^s)$在$[0, \frac19]$上是凸函数。它们在$t = 0$处相等；在$t = \frac19$处，前者为$\frac14 \cdot 2^{-s} = 0.1614$，后者为$\frac12 (1 - (\frac59)^s) = 0.1549$。所以在这个区间上，前者不小于后者。

下方所示，最小值出现在$t = \frac19$，即出现在$r = \frac{5}{36}$。有$F(\frac19) = \frac14$和$2r = \frac{5}{18}$，因此$q = \frac14 (\frac{18}{5})^s = \frac12 (\frac65)^s = 0.5610$。为验证其为最小值，使用$F(t) \le t^s$，代入$\varphi(t) = \frac12 - t^s - \frac12 (\frac35)^s (1 - 4t)^s$。则得$\varphi(\frac19) = \frac14 - \frac12 \cdot 3^{-s} = 0$。函数$\varphi$是凸函数，且$\varphi'(\frac19) = s(-\frac94 + \frac95) < 0$。所以$\varphi \ge 0$在$[0, \frac19]$上成立，且在$q \ge \frac12 (\frac65)^s$处取得。对于$r \ge \frac14$，最小值出现在$r = \frac{5}{12}$，且该数值相同。
:::

@fig:mdns-point展示了两条曲线。在$\frac14$处，商介于$0.5610$和$0.7743$之间。在几乎每个点处，由@exr:hcov-cantor-densities知上密度为$(\frac34)^s = 0.8340$。由@exr:mdns-lower-upper知，下密度几乎处处不超过$4^{-s}$，因此商在那里至少以$2$的倍数振荡。

::: figure fig:mdns-point {fig=n20-mdns-point width=0.95}
在$x = \frac14$和$x = 0$处，康托测度相对于$\log_3 r$的商$q(x, r)$。各水平线都是精确的极值。
:::

::: check chk:mdns-density
1. 如果$E$是正方形的边界，那么$\mathcal{H}^1 \llcorner E$在正方形角点处的密度是多少？
2. @prop:mdns-self-similar的证明在哪里用到了$x$是$F$上的点这一事实？
3. @prop:mdns-self-similar的下密度能否在一个正测度集上大于$1$？
:::
