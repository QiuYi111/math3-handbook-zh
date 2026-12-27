---
title: 答案与解法
---

## 自我检测

::: answer chk:unth-opening
1. 偶数次幂，因为 $\operatorname{N}(1 + \sqrt2) = -1$。我们有 $(1 + \sqrt2)^3 = 7 + 5\sqrt2$，其逆是 $5\sqrt2 - 7$。
2. $2 + \sqrt3$，其范数为$4 - 3 = 1$。
3. $\sqrt[3]3 - 1$是$(x + 1)^3 - 3$的根，因此其范数为$2$，它不是单位元。$\sqrt[3]9 - 2$是$(x + 2)^3 - 9$的根，因此其范数为$1$，它是单位元。
:::

::: answer chk:unth-log
1. $\operatorname{Log}_K(\eta) = (0.881\ldots, -0.881\ldots)$. $H$是直线$x_1 + x_2 = 0$，而$\Lambda_K$由该向量的所有整数倍构成。
2. 有一对复嵌入，所以 $\operatorname{Log}_K(1 + i) = 2\log\sqrt2 = \log2$。坐标之和是 $\log\lvert\operatorname{N}(\alpha)\rvert$，且仅当范数为 $\pm1$时才是 $0$。
3. 第一个不是群：对于$\alpha = 2$，像的负数将属于范数为$\pm2^{-n}$的整数。第二个是所有$\log\lvert x\rvert$满足$x \in \mathbb{Q}^{\times}$的集合。它在$\mathbb{R}$中稠密，因此不是离散的。
:::

::: answer chk:unth-dirichlet
1. 符号是$(2, 1)$、$(0, 2)$和$(n, 0)$。秩是$2$、$1$和$n - 1$。
2. 这里 $r = 0$，没有指数 $i \neq k$。该序列在任何地方都不必变小，并且同一理想的两个生成元的商是绝对值为 $1$的单位。
3. 例如，具有行$(1, -1)$和$(-1, 1)$的矩阵。在最后一步$\sum_ja_{ij} > 0$失败，而$x = (1, 1)$是$Ax = 0$的解。
:::

::: answer chk:unth-regulator
1. $R_K = \log(2 + \sqrt3) = 1.316\ldots$. 因为 $7 + 4\sqrt3 = (2 + \sqrt3)^2$，所以指数是 $2$。
2. 对数是 $kv_1 + v_2$ 和 $lv_1 + v_2$。系数行列式是 $k - l$。因此条件是 $k - l = \pm1$。
3. $(-0.809\ldots)(-0.220\ldots) - (0.588\ldots)(-0.588\ldots) = 0.178\ldots + 0.346\ldots = 0.525\ldots$，如前所述。
:::

::: answer chk:unth-finding
1. 范数是 $6$ 和 $-6$。商是 $\frac{4 + \sqrt{10}}{2 + \sqrt{10}} = \frac{(4 + \sqrt{10})(\sqrt{10} - 2)}{6} = \frac{1 + \sqrt{10}}3$，它不在环中。因此这两个理想不同。共轭 $2 - \sqrt{10}$ 的范数也是 $-6$，而 $\frac{4 + \sqrt{10}}{2 - \sqrt{10}} = -(3 + \sqrt{10})$ 是一个单位。
2. $(\sqrt[3]9 - 2)^{-1} = 4 + 3\sqrt[3]3 + 2\sqrt[3]9 = 12.48\ldots$这里 $A_K = (219/4)^{1/3} = 3.79\ldots$ 和 $A_K^2 = 14.41\ldots$ 更大。所以 $\sqrt[3]9 - 2$ 的逆是基本单位。
3. $A_K = 44^{1/3} = 3.53\ldots$、$A_K^2 = 12.4\ldots$和$A_K^3 = 44$。所以$k \leq 2$：单位$u$是$\varepsilon_1$或$\varepsilon_1^2$。
:::

::: answer chk:unth-cm
1. $\mathbb{Q}(\sqrt{-5})$与$K^+ = \mathbb{Q}$，$\mathbb{Q}(\zeta_7)$与$K^+ = \mathbb{Q}(\zeta_7 + \zeta_7^{-1})$，以及$\mathbb{Q}(\sqrt2, \sqrt{-3})$与$K^+ = \mathbb{Q}(\sqrt2)$。域$\mathbb{Q}(\sqrt[4]2)$有实嵌入。
2. $1 + \zeta_5 = \zeta_5^3(\zeta_5^{-3} + \zeta_5^{-2}) = \zeta_5^3 \cdot 2\cos(4\pi/5) = -\zeta_5^3\varphi$，因为 $2\cos(\pi/5) = \varphi$。
3. $m = 2$，指数是$2$，$\mathbb{Q}(\sqrt3)$的基本单位是$2 + \sqrt3$。由@eq:unth-cm-regulator得$R_K = \log(2 + \sqrt3) = 1.316\ldots$。
:::

::: answer chk:unth-s-units
1. 有一个素理想在$2$上方，因为$x^3 - 2 \equiv x^3 \pmod 2$。模$5$时，多项式$x^3 - 2$是$(x - 3)$倍的一个不可约二次多项式，所以有两个素理想在$5$上方。秩是$1 + 3 = 4$。
2. $3$之上的素理想是$\mathfrak{p}_3 = (3, 1 + \sqrt{-5})$及其共轭$\bar{\mathfrak{p}}_3$。两者都不是主理想，因为$x^2 + 5y^2 = 3$无解。类数为$2$，所以$\mathfrak{p}_3^2$和$\mathfrak{p}_3\bar{\mathfrak{p}}_3 = (3)$是主理想。我们有$\mathfrak{p}_3^2 = (2 - \sqrt{-5})$：$2 - \sqrt{-5}$的范数是$9$，它属于$\mathfrak{p}_3$，因为$2 - \sqrt{-5} = 3 - (1 + \sqrt{-5})$，且不被$3$整除。$S$-单位的指数是$(k, l)$，其中$k + l$为偶数，且$(2, 0)$、$(1, 1)$是这些指数对的一组基。因此$-1$、$3$和$2 - \sqrt{-5}$是生成元。
3. 由$1 + 1 = 2$得方程@ex:unth-two的三个解。由$1 + 2 = 3$得$(\frac13, \frac23)$、$(\frac23, \frac13)$、$(3, -2)$、$(-2, 3)$、$(\frac32, -\frac12)$和$(-\frac12, \frac32)$。
:::

::: answer chk:unth-norm-equations
1. $E_1 = \{1, -1, i, -i\}$，因为非零元素的范数为正。范数为$5$的理想是$(2 + i)$和$(2 - i)$。因此有两个类，每类包含四个元素：$\pm(2 + i), \pm(1 - 2i)$和$\pm(2 - i), \pm(1 + 2i)$。
2. 不，因为平方模$3$永远不是$2$。理想$(1)$是范数为$1$的唯一理想。它对应于$x^2 - 3y^2 = 1$的一个类，对应于$x^2 - 3y^2 = -1$没有类。
3. $\varphi^2 = (3 + \sqrt5)/2$ 和 $\varphi^3 = 2 + \sqrt5$。所以 $k = 3$。
:::

## 练习题

::: solution exr:unth-ranks
$\mathbb{Q}(\zeta_7)$的次数为$6$，且没有实嵌入，因为实数域只含单位根$\pm1$。所以符号是$(0, 3)$和$r = 2$。$\mathbb{Q}(\sqrt[3]2)$的符号是$(1, 1)$和$r = 1$。$\mathbb{Q}(\sqrt2, \sqrt3)$的符号是$(4, 0)$和$r = 3$。
:::

::: solution exr:unth-minus-three
整数是 $u = (a + b\sqrt{-3})/2$与 $a \equiv b \pmod 2$的乘积，且范数 $(a^2 + 3b^2)/4$为正。因此 $u$是单位当且仅当 $a^2 + 3b^2 = 4$。解为 $a = \pm2$、$b = 0$和 $a = \pm1$、$b = \pm1$。这些是六个数 $\pm1$、$(\pm1 \pm \sqrt{-3})/2$。
:::

::: solution exr:unth-not-square
两个数的范数都是$1 - 2 = -1$，因为在二次域中$\operatorname{N}(-1) = 1$。平方$\beta^2$的范数是$\operatorname{N}(\beta)^2 \geq 0$。所以它们都不是平方。
:::

::: solution exr:unth-finite
由@thm:unth-dirichlet可知，单位群是有限的当且仅当$r_1 + r_2 = 1$。因此$(r_1, r_2)$是$(1, 0)$或$(0, 1)$，且次数$r_1 + 2r_2$是$1$或$2$。在第一种情况下$K = \mathbb{Q}$。在第二种情况下$K$没有实嵌入，是二次虚数域。
:::

::: solution exr:unth-fundamental
由@thm:unth-dirichlet可知，晶格$\Lambda_K$具有基底$v_1, \dots, v_r$。选取单位$\varepsilon_i$满足$\operatorname{Log}_K(\varepsilon_i) = v_i$。则@eq:unth-form与$s = r$为所求结论。

现在设 $\varepsilon_1, \dots, \varepsilon_r$ 为任意单位，$w_i = \operatorname{Log}_K(\varepsilon_i)$。若每个单位都有形式 $\zeta\varepsilon_1^{k_1}\cdots\varepsilon_r^{k_r}$，则 $\operatorname{Log}_K$ 为 $\sum_ik_iw_i$，因此 $w_i$ 生成 $\Lambda_K$。反之，设 $w_i$ 生成 $\Lambda_K$。它们张成 $r$ 维空间 $H$，因此它们线性无关。对于单位 $u$，存在唯一的整数 $k_i$ 满足 $\operatorname{Log}_K(u) = \sum_ik_iw_i$。则 $\zeta = u\varepsilon_1^{-k_1}\cdots\varepsilon_r^{-k_r}$ 在 $\operatorname{Log}_K$ 的核 $\mu_K$ 中，且由 $u$ 和 $k_i$ 确定。
:::

::: solution exr:unth-regulator
设$w_1, \dots, w_r$为$M$的各行，设$N$为$(r + 1) \times (r + 1)$矩阵，其各行是$w_1, \dots, w_r$和$e = (1, \dots, 1)/\sqrt{r + 1}$。

第1部分和第3部分。选择一列$j$，并将其它所有列加到它上面。行列式$N$的值不变。每个$w_i$的坐标之和为$0$，因此第$j$列在前$r$行中现在是$0$，在最后一行中是$(r + 1)/\sqrt{r + 1} = \sqrt{r + 1}$。我们沿第$j$列展开，得到
$$ \lvert\det N\rvert = \sqrt{r + 1}\,\lvert\det M_j\rvert , $$
其中$M_j$是$M$去掉第$j$列。左边与$j$无关，这是第1部分。向量$e$的长度为$1$，且与$H$正交。因此$\lvert\det N\rvert$（即$w_1, \dots, w_r, e$的格胞体积）等于$w_1, \dots, w_r$在$H$中的格胞体积乘以$1$。这是第3部分。

第2部分。对于一组基本单位，$w_i$生成$\Lambda_K$，所以它们是$H$的一个基。添上$e$后，它们是$\mathbb{R}^{r+1}$的一个基。所以$\det N \neq 0$，且该数为正。若$w_1', \dots, w_r'$属于另一组基本单位，则两组都是自由阿贝尔群$\Lambda_K$的基。所以$M' = BM$，其中$B$是行列式为$\pm1$的整数矩阵（A3，@prop:fab-unimodular）。两边删去最后一列，得到$\lvert\det M_{r+1}'\rvert = \lvert\det B\rvert\lvert\det M_{r+1}\rvert = \lvert\det M_{r+1}\rvert$。
:::

::: solution exr:unth-minus-23
1. 由@prop:nrmd-trinomial取$n = 3$，$x^3 - x - 1$的判别式是$-(27 - 4) = -23$。它是无平方因子的，所以$\mathcal{O}_K = \mathbb{Z}[a]$，且$d_K = -23$（@cor:nrmd-squarefree）。由$a^3 - a = 1$得$a(a^2 - 1) = 1$，所以$a^2 - 1 = a^{-1}$。
2. 单位$\varepsilon$是实数且不是$\pm1$，因此它的次数为$3$。由于$d_K < 0$，其余共轭为$z$和$\bar z$，且$\varepsilon\lvert z\rvert^2$是范数。它为正数，所以它是$1$且$\lvert z\rvert = \varepsilon^{-1/2}$。迹为$s = \varepsilon + 2\operatorname{Re}z \geq \varepsilon - 2\varepsilon^{-1/2} > 1 - 2 = -1$。它是一个整数，因此$s \geq 0$。

多项式$g$的唯一实根是$\varepsilon$，因此当$y < \varepsilon$时$g(y) < 0$，当$y > \varepsilon$时$g(y) > 0$。现在$g(1) = t - s < 0$，所以$t \leq s - 1$。由$a^3 - 1 = a$可得
$$ g(a) = a - sa^2 + ta \leq a - sa^2 + (s - 1)a = -sa(a - 1) \leq 0 . $$
但$a \geq \varepsilon$给出$g(a) \geq 0$。所以$g(a) = 0$，且$a = \varepsilon$。因此没有单位严格介于$1$和$a$之间，且$a$是基本单位。
:::

::: solution exr:unth-sqrt-ten
由于$10 \equiv 2 \pmod 4$，$\mathcal{O}_K = \mathbb{Z}[\sqrt{10}]$。设$u = x + y\sqrt{10} > 1$为单位，则$\lvert u'\rvert = 1/u < 1$，因此$2x = u + u' > 0$且$2y\sqrt{10} = u - u' > 0$。故$x, y \geq 1$且$x^2 = 10y^2 \pm 1$。对于$y = 1$，这给出$x = 3$；对于更大的$y$，$x$也更大。所以$3 + \sqrt{10}$（范数为$-1$）是大于$1$的最小单位。它是基本单位，且$R_K = \log(3 + \sqrt{10}) = 1.818\ldots$。
:::

::: solution exr:unth-gauss-s-units
素数是$(1 + i)$、$(2 + i)$和$(2 - i)$，均为主理想。这里$r = 0$，所以秩为$3$，且$S$-单位是$i^k(1 + i)^a(2 + i)^b(2 - i)^c$，具有$0 \leq k \leq 3$和$a, b, c \in \mathbb{Z}$。

我们有$\operatorname{N}(3 + i) = 10$和$3 + i = (1 + i)(2 - i)$。此外$10 = 2 \cdot 5 = -i(1 + i)^2(2 + i)(2 - i)$。所以
$$ \frac{3 + i}{10} = \frac{1}{-i(1 + i)(2 + i)} = i\,(1 + i)^{-1}(2 + i)^{-1} . $$
:::

::: solution exr:unth-finite-index
设$\varepsilon_1, \dots, \varepsilon_r$为基本单位，设$\eta_i = \zeta_i\prod_j\varepsilon_j^{a_{ij}}$，其中$\zeta_i \in \mu_K$，并设$A = (a_{ij})$为整数矩阵。映射$\zeta\prod_j\varepsilon_j^{k_j} \mapsto (k_1, \dots, k_r)$是从$\mathcal{O}_K^{\times}$到$\mathbb{Z}^r$的同态，其核为$\mu_K$。它把$\mu_K\langle\eta_1, \dots, \eta_r\rangle$映到由$A$的行生成的群。因此，该子群的指数等于$A$的行群在$\mathbb{Z}^r$中的指数。

设$D$和$D_0$分别为$\eta_i$和$\varepsilon_j$的对数所成的行列式，均删去最后一列。第一个矩阵是第二个矩阵的$A$倍，因此$D = \det A \cdot D_0$且$\lvert D_0\rvert = R_K$。向量$\operatorname{Log}_K(\eta_i)$线性无关，由@prop:unth-regulator第3部分的计算得$D \neq 0$。故$\det A \neq 0$，指数为$\lvert\det A\rvert = \lvert D\rvert/R_K$（A3，@prop:fab-index-det）。
:::

::: solution exr:unth-artin
1. 实数$u \neq \pm1$是一个单位，因此不是有理数，其次数为$3$。所以$1, u, u^2$是$K$的一组基；由@thm:nrmd-index知，$\mathbb{Z}[u]$的指数有限，且为$\lvert\operatorname{disc}\mathbb{Z}[u]\rvert \geq \lvert d_K\rvert$。由于$d_K < 0$，其他共轭$z, \bar z$不是实数。范数$u\lvert z\rvert^2$为正，因此为$1$，且$\lvert z\rvert = u^{-1/2} = x^{-1}$。写成$z = x^{-1}e^{i\varphi}$。于是
$$ \lvert u - z\rvert^2 = x^4 - 2xc + x^{-2} = 2x(\xi - c), \qquad \lvert z - \bar z\rvert^2 = 4x^{-2}(1 - c^2) . $$
判别式是 $(u - z)^2(u - \bar z)^2(z - \bar z)^2$。它的绝对值是 $4x^2(\xi - c)^2 \cdot 4x^{-2}(1 - c^2) = 16(1 - c^2)(\xi - c)^2$。
2. 因为$x > 1$，所以$x^3 + x^{-3} > 2$，因此$\xi > 1$。设$g(c) = (1 - c^2)(\xi - c)^2$和$h(c) = 2c^2 - \xi c - 1$。那么
$$ g'(c) = -2c(\xi - c)^2 - 2(1 - c^2)(\xi - c) = 2(\xi - c)h(c) . $$
我们有$h(-\frac12) = \frac12(\xi - 1) > 0$、$h(0) = -1 < 0$和$h(1) = 1 - \xi < 0$。函数$h$的图像是开口向上的抛物线。因此$h$在$(-\frac12, 0)$内有一个零点$c_0$，在$[-1, c_0)$上为正，在$(c_0, 1]$上为负。故$g$在$c_0$处取最大值。在该处$\xi c_0 = 2c_0^2 - 1$，所以$(\xi - c_0)^2 = \xi^2 + 2 - 3c_0^2$且$c_0^2\xi^2 = 4c_0^4 - 4c_0^2 + 1$。由此得到
$$ g(c_0) = (1 - c_0^2)(\xi^2 + 2 - 3c_0^2) = \xi^2 + 1 - c_0^2 - c_0^4 . $$
3. 设 $c_1 = -\frac1{2x^3}$，是 $(-\frac12, 0)$ 中的一个数。则
$$ h(c_1) = \frac{x^{-6}}2 + \frac{1 + x^{-6}}4 - 1 = \frac34(x^{-6} - 1) < 0 . $$
所以$c_0 < c_1 < 0$，和$4c_0^2 > 4c_1^2 = x^{-6} = u^{-3}$。现在$16\xi^2 = 4(x^3 + x^{-3})^2 = 4u^3 + 8 + 4u^{-3}$。合起来
$$ \lvert d_K\rvert \leq \lvert\operatorname{disc}\mathbb{Z}[u]\rvert \leq 4u^3 + 24 + 4u^{-3} - 16c_0^2 - 16c_0^4 < 4u^3 + 24 . $$
:::

::: solution exr:unth-cm
1. 设$w = u/\bar u$。数$\bar u = c(u)$也是单位，因此$w$是代数整数。对$K$的每个嵌入$\sigma$，由@eq:unth-conjugation知$\lvert\sigma(\bar u)\rvert = \lvert\overline{\sigma(u)}\rvert = \lvert\sigma(u)\rvert$。所以$w$的所有共轭的绝对值都是$1$，且$w$是单位根（@thm:nfld-kronecker）。
2. 由第1部分知，映射$\phi \colon E \to \mu_K$、$\phi(u) = u/\bar u$是同态。其核由满足$\bar u = u$的单位组成，这些单位都在$K^+$中，因此核为$E^+$。对$\zeta \in \mu_K$，有$\bar\zeta = \zeta^{-1}$，所以$\phi(\zeta) = \zeta^2$。故$\phi(\mu_KE^+) = \mu_K^2$。若对某个$\zeta \in \mu_K$有$\phi(u) = \zeta^2$，则$\phi(u\zeta^{-1}) = 1$，于是$u\zeta^{-1} \in E^+$且$u \in \mu_KE^+$。因此$\mu_KE^+$是所有满足“$\phi(u)$属于$\mu_K^2$”的$u$组成的集合。它是同态$E \to \mu_K/\mu_K^2$的核。群$\mu_K$是偶数阶循环群（@prop:nfld-roots-of-unity），所以$\mu_K/\mu_K^2$的阶为$2$。因此指数为$1$或$2$，且当且仅当有某个$\phi(u)$不在$\mu_K^2$中时，指数为$2$。
:::

::: solution exr:unth-cyclic-cubic
设$K$的所有嵌入都有相同的像。次数为奇数，所以存在实嵌入，三个嵌入都是实嵌入。若$\sigma_1$是其中之一，则其余两个是$\sigma_1\sigma$和$\sigma_1\sigma^2$。因此对按此顺序的$v = \operatorname{Log}_K(u) = (l_1, l_2, l_3)$，有$\operatorname{Log}_K(\sigma(u)) = (l_2, l_3, l_1) = Tv$，其中$T$是线性映射，且$T^3 = 1$。$K$中的单位根是$\pm1$，所以$v \neq 0$。

假设$v$和$Tv$线性相关。则$Tv = cv$，其中$c \in \mathbb{R}$；又$v = T^3v = c^3v$，所以$c = 1$。于是$l_1 = l_2 = l_3$，而求和$0$得$v = 0$，矛盾。因此它们线性无关，由@exr:unth-finite-index和$r = 2$得指数有限。$\sigma^2$也生成该群，结论同样成立。

在实二次域中 $u\sigma(u) = \pm1$。因此 $\operatorname{Log}_K(\sigma(u)) = -\operatorname{Log}_K(u)$，两者总是相关，例如对于 $u = 1 + \sqrt2$。
:::

::: solution exr:unth-zeta-8
数$\zeta = (1 + i)/\sqrt2$是本原八次单位根，$K = \mathbb{Q}(\zeta)$的最小多项式为$x^4 + 1$。设$w$是$\mu_K$的阶。则$8$整除$w$，且欧拉函数的值$\varphi(w)$整除$4$（@prop:nfld-roots-of-unity），所以$w = 8$。$\lambda = 1 - \zeta$的范数是多项式$x^4 + 1$在$1$处的值，等于$2$，且$\lambda/\bar\lambda = -\zeta = \zeta^5$。

假设指数为$2$。由@prop:unth-cm，存在单位$u$，满足$u/\bar u = \zeta^k$，且$k$为奇数。则$\beta = u/\lambda$有$\beta/\bar\beta = \zeta^{k-5}$，其中指数$k - 5 = 2j$为偶数。所以$\gamma = \zeta^{-j}\beta$满足$\gamma = \bar\gamma$，且$\gamma \in K^+ = \mathbb{Q}(\sqrt2)$。因此$\operatorname{N}_{K/\mathbb{Q}}(\gamma) = \operatorname{N}_{K^+/\mathbb{Q}}(\gamma)^2$是有理数的平方。另一方面，来自$K$的范数为正，所以$\operatorname{N}_{K/\mathbb{Q}}(\gamma) = 1/\operatorname{N}_{K/\mathbb{Q}}(\lambda) = \frac12$。但这不是平方数，矛盾。因此指数为$1$。由@eq:unth-cm-regulator，取$m = 2$，得$R_K = 2\log(1 + \sqrt2) = 1.762\ldots$。
:::

::: solution exr:unth-two-three
设$x + y = 1$是一个解。写成$x = p/q$，$y = p'/q$，其中整数$p, p', q$两两互素。则$p + p' = q$，所以三者中任意两个互素。对每个素数$\ell \neq 2, 3$，有$v_\ell(p) = v_\ell(p') = v_\ell(q)$。因此这样的素数不能整除其中任何一个，每个数都是$\pm2^a3^b$的形式。在$p + p' - q = 0$中，绝对值最大的项等于另外两项绝对值之和。所以绝对值可以写成$A \leq B < C$，且$A + B = C$。

$A, B, C$中至多有一个被$2$整除，至多有一个被$3$整除。所以其中有一个是$1$，它等于$A$。若$B = 1$，则$C = 2$。若$B > 1$，则$B$和$C$是互素的数，形如$2^a3^b$，且都大于$1$。所以一个是$2^a$，另一个是$3^b$，其中$a, b \geq 1$，且$2^a - 3^b = \pm1$。

*情形* $2^a = 3^b + 1$。则$2^a \equiv 1 \pmod 3$，所以$a = 2c$是偶数，且$3^b = (2^c - 1)(2^c + 1)$。两个因数的差是$2$，它们都是$3$的幂。因此它们是$1$和$3$，且$4 = 3 + 1$。

*情形* $3^b = 2^a + 1$。当$a = 1$时，即为$3 = 2 + 1$。当$a \geq 2$时，$3^b \equiv 1 \pmod 4$，所以$b = 2c$是偶数，且$2^a = (3^c - 1)(3^c + 1)$。两个因数的差为$2$，它们都是$2$的幂。因此它们是$2$和$4$，且$9 = 8 + 1$。

所以$(A, B, C)$等于$(1, 1, 2)$、$(1, 2, 3)$、$(1, 3, 4)$或$(1, 8, 9)$。反之，由$A + B = C$可得这些解。
$$ \frac AC + \frac BC = 1, \qquad \frac CA - \frac BA = 1, \qquad \frac CB - \frac AB = 1 , $$
每项的次序各取一种。当$A \neq B$时，每个三元组有$6$个解。当$A = B = 1$时，第一个解在两种次序下相同，第二和第三个解相等，所以有$3$个解。一个解$(x, y)$在差一个公共符号的意义下确定$p, p', q$，从而确定三元组。总数为$3 + 3 \cdot 6 = 21$。
:::

::: solution exr:unth-remak
1. 设$\varepsilon > 1$为基本单位，因此$R = R_K = \log\varepsilon$和$\varepsilon' = \pm\varepsilon^{-1}$。由于$\mathcal{O}_K = \mathbb{Z}[(d_K + \sqrt{d_K})/2]$，我们可以将$\varepsilon = (x + y\sqrt{d_K})/2$表示为整数$x, y$。则$y\sqrt{d_K} = \varepsilon - \varepsilon' > 0$，所以$y \geq 1$和
$$ \sqrt{d_K} \leq \varepsilon - \varepsilon' \leq \varepsilon + \varepsilon^{-1} = 2\cosh R . $$
等号成立当且仅当 $y = 1$ 和 $\varepsilon' = -\varepsilon^{-1}$。然后 $\operatorname{N}(\varepsilon) = (x^2 - d_K)/4 = -1$ 和 $d_K = x^2 + 4$，其中 $x = \varepsilon + \varepsilon' > 0$。反过来，设 $d_K = x^2 + 4$ 且 $x \geq 1$。则 $\eta = (x + \sqrt{d_K})/2$ 是一个单位，且满足 $\eta + \eta^{-1} = \sqrt{d_K}$。每一个单位 $u > 1$ 均满足 $u + u^{-1} \geq u - u' \geq \sqrt{d_K}$ 如前所述，且 $t + t^{-1}$ 随 $t \geq 1$ 增加。因此 $\eta$ 是基本单位，等号成立。例子是 $d_K = 5, 8, 13, 29$。
2. 设$\varepsilon > 1$为实嵌入中的基本单位。则$r = 1$和$R_K = \log\varepsilon$，以及@lem:unth-artin给出$\lvert d_K\rvert < 4\varepsilon^3 + 24 = 4e^{3R_K} + 24$。
3. 设 $K_q = \mathbb{Q}(\sqrt2, \sqrt{-q})$。它是CM域，实子域为 $\mathbb{Q}(\sqrt2)$，其调节子为 $\log(1 + \sqrt2)$。由 @eq:unth-cm-regulator取 $m = 2$ 可知，其调节子为 $2\log(1 + \sqrt2)$ 或 $\log(1 + \sqrt2)$。$K_q$的二次子域为 $\mathbb{Q}(\sqrt2)$、$\mathbb{Q}(\sqrt{-q})$和 $\mathbb{Q}(\sqrt{-2q})$。因此，不同的 $q$ 对应不同的域 $K_q$。由埃尔米特定理（@thm:geon-hermite），对每个 $X$，只有有限多个域满足 $\lvert d_K\rvert \leq X$。所以它们的判别式无界，尽管调节子有界。
:::

::: solution exr:unth-pure-table
用 @alg:unth-cubic 搜索，除 $23$ 和 $29$ 外，对每个 $m$ 都给出了单位。对这两个数，我们用另一种方法找到了单位，并在下文验证它不是某个幂的幂次。取 $\theta = \sqrt[3]m$ 时，结果如下。

| $m$ | $\varepsilon$ | $R_K$ |
|---|---|---|
| $2$ | $1 + \theta + \theta^2$ | $1.347\ldots$ |
| $3$ | $4 + 3\theta + 2\theta^2$ | $2.524\ldots$ |
| $5$ | $41 + 24\theta + 14\theta^2$ | $4.811\ldots$ |
| $6$ | $109 + 60\theta + 33\theta^2$ | $5.789\ldots$ |
| $7$ | $4 + 2\theta + \theta^2$ | $2.441\ldots$ |
| $10$ | $(23 + 11\theta + 5\theta^2)/3$ | $3.148\ldots$ |
| $11$ | $89 + 40\theta + 18\theta^2$ | $5.587\ldots$ |
| $12$ | $55 + 24\theta + \tfrac{21}2\theta^2$ | $5.105\ldots$ |
| $13$ | $94 + 40\theta + 17\theta^2$ | $5.642\ldots$ |
| $14$ | $29 + 12\theta + 5\theta^2$ | $4.465\ldots$ |
| $15$ | $5401 + 2190\theta + 888\theta^2$ | $9.692\ldots$ |
| $17$ | $324 + 126\theta + 49\theta^2$ | $6.879\ldots$ |
| $19$ | $(14 + 5\theta + 2\theta^2)/3$ | $2.629\ldots$ |
| $20$ | $11 + 4\theta + \tfrac32\theta^2$ | $3.493\ldots$ |
| $21$ | $1705 + 618\theta + 224\theta^2$ | $8.539\ldots$ |
| $22$ | $793 + 283\theta + 101\theta^2$ | $7.774\ldots$ |
| $23$，见下文 | $2166673601 + 761875860\theta + 267901370\theta^2$ | $22.595\ldots$ |
| $26$ | $9 + 3\theta + \theta^2$ | $3.283\ldots$ |
| $28$ | $(10 + 4\theta + \theta^2)/6$ | $1.654\ldots$ |
| $29$ | 见下文 | $40.270\ldots$ |
| $30$ | $811 + 261\theta + 84\theta^2$ | $7.796\ldots$ |

其余四个数对应的域已在表中出现，因为$\sqrt[3]4 = \sqrt[3]2^{\,2}$、$\sqrt[3]9 = \sqrt[3]3^{\,2}$、$\sqrt[3]{18} = \sqrt[3]{12}^{\,2}/2$和$\sqrt[3]{25} = \sqrt[3]5^{\,2}$。最小的调节数是$1.347\ldots$，对应$m = 2$和$m = 4$。最大的调节数是$40.270\ldots$，对应$m = 29$。

对于 $m = 23$，搜索需要 $267901370$ 步；对于 $m = 29$，约需 $10^{16}$ 步。那里我们使用格。对 $s \geq 0$，给 $\alpha \in \mathcal{O}_K$ 指定长度
$$ q_s(\alpha) = e^{-2s}\alpha^2 + 2e^s\lvert\sigma_2(\alpha)\rvert^2 . $$
由算术-几何平均不等式，对 $\alpha \neq 0$ 有 $q_s(\alpha) \geq 3\lvert\operatorname{N}(\alpha)\rvert^{2/3} \geq 3$。对于 $s = \log\varepsilon$，我们有 $q_s(\varepsilon) = 3$，所以 $\varepsilon$ 是最短向量。让 $s$ 小步增长。对新的 $q_s$ 重新约化上一步的基，并检验范数为 $1$ 的短向量。对于 $m = 29$，这样经过约 $160$ 步、步长 $1/4$ 就得到
$$ \varepsilon = 102866541757601689 + 33481749309704842\,\theta + 10897883001448120\,\theta^2 . $$

表中 $m = 23$ 对应的数 $\varepsilon$ 来自同样的方法。还需证明这两个单位都是基本单位，先证 $m = 29$。若 $\varepsilon = \varepsilon_1^k$，则 $k \leq \log\varepsilon/\log A_K = 13.9\ldots$。因此只需证明 $\varepsilon$ 不是任何素数 $n \leq 13$ 处的 $n$ 次幂。如同 @ex:unth-pure-cubics，我们取素数 $p \equiv 1 \pmod n$ 和整数 $t$，满足 $t^3 \equiv 29 \pmod p$。映射 $\theta \mapsto t$ 把 $\varepsilon$ 送到模 $p$ 的类 $w$。若 $w^{(p-1)/n} \not\equiv 1$，则 $\varepsilon$ 不是 $n$ 次幂。

| $n$ | $2$ | $3$ | $5$ | $7$ | $11$ | $13$ |
|---|---|---|---|---|---|---|
| $p$ | $5$ | $7$ | $11$ | $71$ | $23$ | $53$ |
| $t$ | $4$ | $1$ | $6$ | $40$ | $8$ | $40$ |
| $w$ | $2$ | $2$ | $7$ | $2$ | $8$ | $4$ |
| $w^{(p-1)/n}$ | $4$ | $4$ | $5$ | $30$ | $18$ | $44$ |

对于 $m = 23$，$\varepsilon$ 的范数是 $1$，且 $\log\varepsilon/\log A_K = 8.28\ldots$。所以素数 $n \leq 7$ 就够了，现在取 $t^3 \equiv 23 \pmod p$。

| $n$ | $2$ | $3$ | $5$ | $7$ |
|---|---|---|---|---|
| $p$ | $11$ | $31$ | $11$ | $29$ |
| $t$ | $1$ | $12$ | $1$ | $25$ |
| $w$ | $2$ | $3$ | $2$ | $20$ |
| $w^{(p-1)/n}$ | $10$ | $25$ | $4$ | $7$ |

界 $\varepsilon \leq A_K^2$ 立即证明该单位对 $m = 2, 3, 4, 7, 9, 14, 19, 20, 26, 28$ 是基本单位。最接近的情形是 $m = 3$，其中 $\varepsilon = 12.48\ldots$，$A_K^2 = 14.41\ldots$。对其余的 $m$，我们需要搜索的论证或模 p 的剩余检验。
:::

::: solution exr:unth-lean
```lean
import Mathlib.NumberTheory.Zsqrtd.Basic

example (k : ℕ) : IsUnit ((⟨1, 1⟩ : ℤ√2) ^ k) := by
  have h : (⟨1, 1⟩ : ℤ√2) * ⟨-1, 1⟩ = 1 := by
    ext <;> simp
  exact (IsUnit.of_mul_eq_one _ h).pow k
```
:::
