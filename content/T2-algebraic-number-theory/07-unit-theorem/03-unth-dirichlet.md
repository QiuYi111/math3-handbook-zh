---
title: 狄利克雷定理
---

格点群至多有$r$个独立方向。现在我们证明它恰好有$r$个。我们需要单位，而我们唯一拥有的元素来源是闵可夫斯基定理。该定理给出范值较小的整数，而非单位。从第一个到第二个的转化是一个老技巧：范值较小的理想只有有限多个。因此，在无穷多个范值较小的整数中，必有两个生成相同的理想，它们的商就是一个单位。

## 长而细的盒子

固定一个嵌入 $\sigma_k$。我们寻找一个单位，在 $\sigma_k$处较大，在其他所有嵌入处较小。因此我们使用在方向 $k$上较长、在其他方向上较窄的长方体，且所有长方体体积相同，如 @fig:unth-boxes所示。

::: figure fig:unth-boxes {fig=t2-unth-boxes width=0.85}
面积为$K = \mathbb{Q}(\sqrt2)$的盒子。点$(\alpha, \alpha')$是$\alpha \in \mathbb{Z}[\sqrt2]$的点。每个盒子比前一个更薄且更长，并且包含除$0$外的一个格点。这些点的范数被面积所限制，因此仅存在有限多个理想。
:::

::: lemma lem:unth-one-large (一个在某个嵌入中较大的单位)
设$r \geq 1$和$1 \leq k \leq r_1 + r_2$。存在一个单位$\varepsilon$的$K$，其中
$$ \lvert\sigma_i(\varepsilon)\rvert < 1 \quad \text{for all } i \neq k , \qquad \lvert\sigma_k(\varepsilon)\rvert > 1 . $$
:::

::: proof
设 $C = (2/\pi)^{r_2}\sqrt{\lvert d_K \rvert}$。首先证明：对每一个非零 $\alpha \in \mathcal{O}_K$，存在一个非零 $\beta \in \mathcal{O}_K$，使得
$$ \lvert\sigma_i(\beta)\rvert < \lvert\sigma_i(\alpha)\rvert \ \text{ for all } i \neq k , \qquad \lvert\operatorname{N}(\beta)\rvert \leq C . $$ {#eq:unth-next}
$i \neq k$取$c_i = \frac12\lvert\sigma_i(\alpha)\rvert$。其中这些数都是正数。选择$c_k > 0$，使得对于具备$e_i$的@def:unth-log，有$\prod_i c_i^{e_i} = C$成立。由@prop:geon-box可知，对于范数为$1$的理想$\mathcal{O}_K$，存在$\beta \neq 0$∈$\mathcal{O}_K$，使得对所有$i$都有$\lvert\sigma_i(\beta)\rvert \leq c_i$。于是对$i \neq k$，有$\lvert\sigma_i(\beta)\rvert < \lvert\sigma_i(\alpha)\rvert$，并且$\lvert\operatorname{N}(\beta)\rvert = \prod_i\lvert\sigma_i(\beta)\rvert^{e_i} \leq C$。

从$\alpha_1 = 1$开始，重复这一步。得到$\mathcal{O}_K$中的非零元素序列$\alpha_1, \alpha_2, \dots$。在每个满足$i \neq k$的$\sigma_i$处，它们的绝对值递减，并且$\alpha_2, \alpha_3, \dots$的范数的绝对值至多为$C$。理想$(\alpha_j)$的范数是$\lvert\operatorname{N}(\alpha_j)\rvert$（@prop:idfn-norm-principal），而范数至多为$C$的理想只有有限个（@prop:idfn-finite）。所以对某个$j < l$有$(\alpha_j) = (\alpha_l)$。于是$\varepsilon = \alpha_l/\alpha_j$是一个单位，并且对所有$i \neq k$都有$\lvert\sigma_i(\varepsilon)\rvert < 1$。乘积$\prod_i\lvert\sigma_i(\varepsilon)\rvert^{e_i} = \lvert\operatorname{N}(\varepsilon)\rvert$等于$1$。因为$r \geq 1$，至少有一个指标$i \neq k$，所以$\lvert\sigma_k(\varepsilon)\rvert > 1$。
:::

::: lean lem:unth-one-large
:::

## 秩

该引理给出$r + 1$个单位，每个$k$对应一个。在这些单位的对数构成的矩阵中，对角元素为正，其余元素均为负。这样的符号分布已经足够。

::: lemma lem:unth-dominant (行和为正的矩阵)
设$A = (a_{ij})$是一个实$m \times m$矩阵，满足对$i \neq j$有$a_{ij} \leq 0$，且对每个$i$有$\sum_j a_{ij} > 0$。则$\det A \neq 0$。
:::

::: proof
假设$Ax = 0$，其中$x \neq 0$。取绝对值最大的坐标$x_i$，再用它除$x$。于是$x_i = 1$，并且对所有$j$有$x_j \leq 1$。对$j \neq i$，有$a_{ij}x_j \geq a_{ij}$，所以得到
$$ 0 = \sum_j a_{ij}x_j \geq \sum_j a_{ij} > 0 , $$
矛盾。
:::

::: lean lem:unth-dominant
:::

::: theorem thm:unth-dirichlet (狄利克雷单位定理)
设$K$是符号为$(r_1, r_2)$的数域，且$r = r_1 + r_2 - 1$。则$\Lambda_K = \operatorname{Log}_K(\mathcal{O}_K^{\times})$由实向量空间$H$的一组基生成。所以它是秩为$r$的自由模，并且
$$ \mathcal{O}_K^{\times} \cong \mu_K \times \mathbb{Z}^r . $$
:::

::: proof
由@prop:unth-discrete，$\Lambda_K = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_s$，其中$v_i \in H$线性无关，且$s \leq r$。若$r = 0$，则$s = 0$，无需再证。设$r \geq 1$。对$k = 1, \dots, r$，令$\varepsilon_k$为@lem:unth-one-large中的单位，令$A$为$r \times r$矩阵，其第$k$行由$\operatorname{Log}_K(\varepsilon_k)$的前$r$个坐标组成。它的非对角元素为负。全部$r + 1$个坐标之和为$0$，所以前$r$个坐标之和等于最后一个坐标的相反数。最后一个坐标为负，因为$k \neq r + 1$。于是$A$的每一行之和为正，由@lem:unth-dominant得$\det A \neq 0$。因此$\Lambda_K$中的向量$\operatorname{Log}_K(\varepsilon_1), \dots, \operatorname{Log}_K(\varepsilon_r)$线性无关。这就证明了$s \geq r$。所以$s = r$，且$v_1, \dots, v_r$是$H$的一组基。

这个同构是@eq:unth-form：单位$\zeta\varepsilon_1^{k_1}\cdots\varepsilon_r^{k_r}$映到$(\zeta, k_1, \dots, k_r)$，其中现在$\operatorname{Log}_K(\varepsilon_i) = v_i$。
:::

::: lean thm:unth-dirichlet
:::

这就是**狄利克雷单位定理**。数$r$是$K$的*单位秩*。它只取决于符号，与域的其他性质无关。@fig:unth-table列出了次数至多为$4$的情形。

::: figure fig:unth-table {fig=t2-unth-table width=0.8}
次数至多为$4$的每种符号的单位秩$r = r_1 + r_2 - 1$，每种符号给出一个域。实心点表示一个实嵌入，圆圈表示一对复嵌入。秩比标记数少 1。
:::

::: example ex:unth-ranks (四个域)
1. 实二次域的$r = 1$。它的单位是$\pm\varepsilon^k$，其中$\varepsilon$是一个单位，正如我们在$\mathbb{Q}(\sqrt2)$中看到的。
2. $\mathbb{Q}(\sqrt[3]2)$的符号为$(1, 1)$，所以仍有$r = 1$。所有单位都是$\pm\varepsilon^k$。
3. 多项式$f = x^3 + x^2 - 2x - 1$的取值分别为$f(-2) = -1$、$f(-1) = 1$、$f(0) = -1$和$f(2) = 7$。所以它有三个实根。域$\mathbb{Q}(a)$（其中$f(a) = 0$）的符号为$(3, 0)$，且$r = 2$。
4. 第三章遇到过范数为$1$的数$s - t\theta$，其中$\theta$是$x^3 - 9x - 2$（@eq:idfn-thue）的根。该多项式在$-3$处为负，在$-1$处为正，在$0$处为负，在$4$处为正。所以三个嵌入都是实的，且$r = 2$。范数为$1$的单位是$\varepsilon_1^{k}\varepsilon_2^{l}$，其中$\varepsilon_1, \varepsilon_2$是两个范数为$1$的单位。要解@eq:idfn-thue，必须找出指数$k, l$，使得$\theta^2$的系数为$0$。这是一个更难的问题，本定理并不能解决它。
:::

这个证明不是好的计算方法。它没有说明要等多久才会出现两个相等的理想$(\alpha_j)$，而且$\varepsilon_k$未必能生成模$\mu_K$的单位群。@sec:unth-finding会回到这个问题。

::: check chk:unth-dirichlet
1. 求$\mathbb{Q}(\sqrt[4]2)$、$\mathbb{Q}(\zeta_5)$以及次数为$n$的全实域的单位秩。
2. 对于$K = \mathbb{Q}(\sqrt{-5})$，@lem:unth-one-large的证明在哪里失效？
3. 给出一个实$2 \times 2$矩阵，非对角元素为负，各行和为$0$，但行列式为$0$。@lem:unth-dominant的证明中哪一步失效？
:::
