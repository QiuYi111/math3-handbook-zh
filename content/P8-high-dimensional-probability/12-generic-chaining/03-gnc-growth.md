---
title: 上确界如何增长
---

从这里开始，$(X_t)_{t \in T}$是一个中心高斯过程，而$d$是它的标准度量（@def:gcp-canonical-metric）。对于一个非空集合$H \subseteq T$，我们记作
$$ F(H) = \mathbb{E} \sup_{t \in H} X_t , $$ {#eq:gnc-functional}
这里的@eq:gcp-sup-finite对无限集也成立。于是可得$F(\{t\}) = 0$，并且对$H \subseteq H'$有$F(H) \le F(H')$。苏达科夫不等式用"一个距离"从下方界定$F(T)$。我们需要一种形式，它也能看出每个点附近的情况。

::: example ex:gnc-clusters (一百个簇)
设$g_l$和$g_{l,j}$是相互独立的标准高斯变量，其中$l, j \le 100$。变量$X_{l,j} = g_l + 0.1 \, g_{l,j}$形成$100$个簇。对一个簇而言，有$\mathbb{E} \max_j X_{l,j} = 0.1 \cdot 2.51 = 0.25$；对中心而言，有$\mathbb{E} \max_l g_l = 2.51$。一个样本给出$\mathbb{E} \max_{l,j} X_{l,j} \approx 2.76$。这两个数相加。原因在于：一个簇中的最大值与其均值只相差大约$0.04$，所以$g_l$最大的那个簇也几乎拥有它全部的那一份$0.25$。
:::

@fig:gnc-growth展示了后面的陈述中的点和球。如同第6章一样，$B(t, \rho)$是$T$中的开球。

::: figure fig:gnc-growth {fig=p8-gnc-growth width=0.62}
集合$T$（浅色）及其分离的点$t_1, \ldots, t_6$。大虚线圆的半径为$a/2$。它们互不相交，因此这些点之间的距离至少为$a$。小圆盘的半径为$a/r$，且$H_l$是$t_l$周围圆盘中的任意非空子集。这里$r = 6$。
:::

::: proposition prop:gnc-growth (上确界的增长) {lean="none: it rests on thm:gcp-sudakov, which has no tie"}
存在通用常数$c > 0$和$r \ge 2$，具有如下性质。设$N \ge 2$和$a > 0$，设$t_1, \ldots, t_N \in T$对$l \ne m$满足$d(t_l, t_m) \ge a$，并设$H_l \subseteq B(t_l, a/r)$为非空集合。则
$$ F\Big( \bigcup_{l \le N} H_l \Big) \ge c \, a \sqrt{\log N} + \min_{l \le N} F(H_l) . $$ {#eq:gnc-growth}
:::

::: proof
由@eq:gcp-separated及其后几行的内容可知，存在通用常数$c_2 > 0$，使$\mathbb{E} \max_{l \le N} X_{t_l} \ge c_2 a \sqrt{\log N}$成立。我们可以取$c_2 \le 1$。我们来证明：$r = 2\pi/c_2$且$c = c_2/2$时@eq:gnc-growth成立。

*有限集合。* 设所有 $H_l$ 为有限集，且 $Y_l = \max_{s \in H_l} (X_s - X_{t_l})$。则 $\mathbb{E} Y_l = F(H_l)$。对于 $s \in H_l$，我们有 $X_s = X_{t_l} + (X_s - X_{t_l})$，所以
$$ \max_{l} \max_{s \in H_l} X_s = \max_l (X_{t_l} + Y_l) \ge \max_l X_{t_l} + \min_l \mathbb{E} Y_l - \max_l \lvert Y_l - \mathbb{E} Y_l \rvert . $$ {#eq:gnc-growth-split}
变量$X_s - X_{t_l}$、$s \in H_l$是单一标准高斯向量的线性函数，它们的标准差小于$a/r$。因此，$Y_l$是该向量的利普希茨函数，利普希茨常数为$a/r$。由@eq:cms-gauss-mgf应用于$Y_l$和$-Y_l$，可得$\mathbb{E} e^{\lambda (Y_l - \mathbb{E} Y_l)} \le e^{\sigma^2 \lambda^2 / 2}$对所有$\lambda \in \mathbb{R}$成立，且满足$\sigma = \frac{\pi a}{2r}$。对$2N$个变量$\pm(Y_l - \mathbb{E} Y_l)$应用@prop:sgv-maximum得
$$ \mathbb{E} \max_l \lvert Y_l - \mathbb{E} Y_l \rvert \le \sigma \sqrt{2 \log(2N)} \le 2 \sigma \sqrt{\log N} = \frac{\pi a}{r} \sqrt{\log N} , $$
因为 $2N \le N^2$。取 @eq:gnc-growth-split的平均值：
$$ F\Big( \bigcup_l H_l \Big) \ge \Big( c_2 - \frac{\pi}{r} \Big) a \sqrt{\log N} + \min_l F(H_l) = \frac{c_2}{2} \, a \sqrt{\log N} + \min_l F(H_l) . $$

*一般情形。* 设$M < \min_l F(H_l)$。每个$H_l$都有一个有限子集$H_l'$，使$F(H_l') > M$成立。因此$F(\bigcup_l H_l) \ge c a \sqrt{\log N} + M$。设$M$递增，趋于极限$\min_l F(H_l)$。
:::

数值上$\mathbb{E} \max_{l \le N} g_l / \sqrt{\log N}$在$N = 2$处最小，由此得到$c_2 = 0.479$和$r \approx 13$。

第12.4节仅使用了@eq:gnc-growth而未使用高斯定律，因此我们为这一性质命名。借助$N = 2^{2^n}$，根是$\sqrt{\log N} = \sqrt{\log 2} \cdot 2^{n/2}$。

::: definition def:gnc-growth (增长条件) {lean="none: a condition for this text, not in Mathlib"}
设$T$是带有距离$d$的集合，设$F$把$T$的非空子集映到$[0, \infty]$，并且对$H \subseteq H'$有$F(H) \le F(H')$。若对一切$n \ge 0$、$a > 0$和$N = 2^{2^n}$，下面这句话都成立，则称泛函$F$以常数$c_0 > 0$和$r \ge 2$满足**增长条件**：若$t_1, \ldots, t_N \in T$对$l \ne m$满足$d(t_l, t_m) \ge a$，且集合$H_l \subseteq B(t_l, a/r)$都非空，则
$$ F\Big( \bigcup_{l \le N} H_l \Big) \ge c_0 \, a \, 2^{n/2} + \min_{l \le N} F(H_l) . $$ {#eq:gnc-growth-condition}
:::

由@prop:gnc-growth可知，泛函@eq:gnc-functional以满足$c_0 = c \sqrt{\log 2}$和某个通用$r$的方式满足增长条件。

::: check chk:gnc-growth
1. 在@prop:gnc-growth中取$H_l = \{t_l\}$。第 8 章的哪条定理适用？
2. 设$r$足够小，使得一个集合$H$包含在所有球$B(t_l, a/r)$中，并对所有$l$取$H_l = H$。为何@eq:gnc-growth是错误的？
:::
