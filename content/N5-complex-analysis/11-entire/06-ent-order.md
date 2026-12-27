---
title: 整函数的阶
---

由@prop:cif-polynomial-growth可知，对于大$|z|$，满足$|f(z)| \le C |z|^d$的整函数是多项式。其他所有整函数的增长速度都快于$|z|$的每一幂次。这种增长的尺度为$e^{|z|^{\lambda}}$，右端指数$\lambda$称为阶。始终有$M(r) = \max_{|z| = r} |f(z)|$。

## 顺序

::: definition def:ent-order (整函数的阶)
一个整函数$f$具有**有限阶**当且仅当存在一个$\lambda \ge 0$使得
$$ M(r) \le e^{r^{\lambda}} \qquad \text{for all large } r . $$
所有此类 $\lambda$ 的下界 $\rho$ 是整个函数 $f$ 的**阶**。如果不存在 $\lambda$，则 $f$ 的阶为 $\rho = \infty$。
:::

::: lean def:ent-order
:::

对于$f$不为常数，$M(r) \to \infty$由利奥维尔定理，其阶为
$$ \rho = \limsup_{r \to \infty} \frac{\log \log M(r)}{\log r} . $$ {#eq:ent-order-limsup}
确实，$M(r) \le e^{r^{\lambda}}$说明了$\log \log M(r) \le \lambda \log r$。因此，当$r$较大时，$\log \log M(r)$相对于$\log r$的顺序等于斜率，正如@fig:ent-order所示。

::: proposition prop:ent-order-examples (某些整函数的阶数) {lean="none: needs a separate growth estimate for each of the functions; the proof is long"}
1. 一个多项式具有$0$阶。
2. 对于每个整数$k \ge 1$，函数$e^{z^k}$的阶为$k$。函数$\sin z$和$\cos z$的阶为$1$。
3. 函数$\cos \sqrt{z} = \sum_{n \ge 0} \frac{(-1)^n z^n}{(2n)!}$是整函数，且阶为$\frac{1}{2}$。
4. 函数$e^{e^z}$的阶为$\infty$。
:::

::: proof
1. 若在$|z| = r$上$|p(z)| \le C r^d$，则$\log \log M(r) \le \log(\log C + d \log r)$，它除以$\log r$后趋于$0$。

2. 在$|z| = r$上，$|e^{z^k}| = e^{\operatorname{Re} z^k} \le e^{r^k}$，且等号在$z = r$处取到。因此$M(r) = e^{r^k}$，且$\rho = k$。对于正弦函数，在$|z| = r$上$|\sin z| \le \frac{1}{2}(|e^{iz}| + |e^{-iz}|) \le e^{r}$成立。在$z = ir$处，当$r \ge 1$时$|\sin z| = \sinh r \ge e^{r}/4$成立。当$\lambda < 1$且$r$较大时，这比$e^{r^{\lambda}}$大，所以$\rho = 1$。余弦函数同理。

3. 该级数的收敛半径为$\infty$，因此函数是整函数。在$|z| = r$上，其值最多为$\sum r^n/(2n)! = \cosh \sqrt{r} \le e^{\sqrt{r}}$。在$z = -r$处，每一项均为正，且值为$\cosh \sqrt{r} \ge e^{\sqrt{r}}/2$。所以$\rho = \frac{1}{2}$，如同第2部分所述。

4. 在$z = r$处的值为$e^{e^{r}}$，它大于每个$\lambda$和大$r$对应的$e^{r^{\lambda}}$。
:::

::: figure fig:ent-order {fig=n5-ent-order width=0.52}
对于$e \le r \le e^5$，$e^z$、$\sin z$和$\cos \sqrt{z}$的$\log \log M(r)$关于$\log r$的值。前两个的斜率为$1$，第三个的斜率为$\frac{1}{2}$。在$r = 100$处，三个值分别为$4.605$、$4.598$和$2.231$。
:::

存在各个阶$\rho \in [0, \infty]$的整函数。超越函数可以具有阶$0$：乘积$\prod_{n \ge 1} (1 - z/2^n)$就是一个例子（@exr:ent-zeros-order）。阶数更小的函数的和与积不改变阶（@exr:ent-order-sum-product）。

## 零点与增长

Jensen 公式对有限阶函数的零点给出了界限。

::: definition def:ent-exponent-convergence (收敛指数)
设$a_1, a_2, \dots$为非零复数，且满足$|a_n| \to \infty$。序列的**收敛指数**$\lambda$是满足$\sum_n |a_n|^{-s} < \infty$的数$s > 0$的下界。当不存在这样的$s$时，它为$\infty$；当序列有限时，它为$0$。
:::

::: lean def:ent-exponent-convergence
:::

$\sin z$的零点（即满足$k \ne 0$的点$k\pi$）的收敛指数为$1$。$\cos \sqrt{z}$的零点$((k + \frac{1}{2})\pi)^2$的收敛指数为$\frac{1}{2}$，因为$\sum k^{-2s}$恰好在$s > \frac{1}{2}$时收敛。数$\log n$的收敛指数为$\infty$。

::: proposition prop:ent-zero-count (有限阶函数的零点) {lean="none: needs a count of the zeros by the formula of Jensen and a sum by parts; the proof is long"}
设$f$是阶为$\rho$的有限阶整函数，且$f(0) \ne 0$，其零点为$a_1, a_2, \dots$，按重数重复排列。设$\varepsilon > 0$。则：

1. $n(r) \le r^{\rho + \varepsilon}$ 对所有大的 $r$ 成立；
2. 对每个$s > \rho$，都有$\sum_n |a_n|^{-s} < \infty$。

零点的收敛指数至多为$\rho$。
:::

::: proof
1. 取$\lambda = \rho + \frac{\varepsilon}{2}$，则当$r$较大时$M(2r) \le e^{(2r)^{\lambda}}$成立。函数$n$递增，所以$\int_r^{2r} \frac{n(t)}{t} \, dt \ge n(r) \log 2$。由@eq:ent-jensen-counting取半径$2r$，得：
$$ n(r) \log 2 \le \int_0^{2r} \frac{n(t)}{t} \, dt \le \log M(2r) - \log |f(0)| \le (2r)^{\lambda} - \log |f(0)| . $$
对于大的$r$，右边小于$r^{\rho + \varepsilon} \log 2$。

2. 取$\varepsilon$，使$\rho + \varepsilon < s$。当$j$较大时，满足$2^j \le |a_n| < 2^{j+1}$的零点至多有$n(2^{j+1}) \le 2^{(j + 1)(\rho + \varepsilon)}$个，且每个都满足$|a_n|^{-s} \le 2^{-js}$。因此它们对和的贡献至多为$2^{\rho + \varepsilon} \, 2^{-j(s - \rho - \varepsilon)}$，这是收敛几何级数的项。$D(0, 1)$中有限个零点再贡献一个有限量。
:::

@fig:ent-counting展示了$\sin z$的计数函数。它的增长速度如同$\frac{2r}{\pi}$，即$r$的一次幂，与阶$1$相符。

::: figure fig:ent-counting {fig=n5-ent-counting width=0.52}
$\sin z$的零点$k\pi$的计数函数$n(r)$，是在$\pi, 2\pi, 3\pi, \dots$处跳跃量为$2$的阶梯函数。还有直线$\frac{2r}{\pi}$，其中$0 \le r \le 20$。在$r = 20$处，$n(20) = 13$，而$\frac{40}{\pi} = 12.73$。
:::

不等式$\lambda \le \rho$可以是严格的：$e^{z}$的阶为$1$且无零点，因此$\lambda = 0$。下一节将表明，只有当$\rho$为整数时，$\lambda < \rho$才可能成立。

::: check chk:ent-order
1. 求$z^3 e^{2z}$、$e^{z^2} + z$和$\sin(z^2)$的阶。
2. 求序列 $n^2$、$n^{1/3}$ 和 $2^n$ 的收敛指数。
3. 一个整函数$f$满足$f(0) = 1$，对所有$r$都有$M(r) \le e^{r^2}$。证明$f$在$D(0, r)$中至多有$4r^2/\log 2$个零点。
:::
