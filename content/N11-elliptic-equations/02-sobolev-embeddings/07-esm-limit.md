---
title: 极限情形
---

## $p = n$成立的条件是什么？

在极限情形下$p = n \ge 2$我们有$\frac1n - \frac1n = 0$，人们会猜测$q = \infty$。这个猜测是错误的。函数$\log \log \frac{e}{|x|}$关于@ex:esb-loglog在单位圆盘上的能量为$2\pi$，且无界。但@thm:esm-embedding将其包含在每一个$L^q$中，且满足$q < \infty$。必然存在介于“所有$q < \infty$”与“有界”之间的某种性质。为了找到它，我们询问当$q \to \infty$成立时，常数增长的速度如何。

设$\varphi$为定义在$U$上的检验函数。沿方向$\xi$从$x$趋向无穷远，并像@lem:esm-riesz-potential中所述对所有方向取平均。这得到
$$ |\varphi(x)| \le \frac{1}{n \omega_n} \int_U \frac{|\nabla \varphi(y)|}{|x - y|^{n-1}} \, dy . $$ {#eq:esm-representation}

::: lemma lem:esm-potential-growth (常数的增长)
设$n \ge 2$，设$|U| < \infty$是$U \subset \mathbb{R}^n$中的开集，设$f \in L^n(U)$，且$f \ge 0$，$n \le q < \infty$。则
$$ \lVert I_1 f \rVert_{L^q(U)} \le \omega_n^{1 - 1/n} \, q^{1 - 1/n + 1/q} \, |U|^{1/q} \, \lVert f \rVert_{L^n(U)} . $$ {#eq:esm-potential-growth}
:::

::: proof
设 $\frac1s = 1 - \frac1n + \frac1q$，则 $1 \le s < \frac{n}{n-1}$，并设 $k(z) = |z|^{1-n}$。我们记
$$ f(y) \, k(x-y) = \big( f(y)^n k(x-y)^s \big)^{1/q} \cdot \big( k(x-y)^s \big)^{1 - 1/n} \cdot \big( f(y)^n \big)^{1/n - 1/q} . $$
三个指数$\frac1q$、$1 - \frac1n$和$\frac1n - \frac1q$的和为$1$。三个因子的霍尔德不等式给出
$$ I_1 f(x) \le \Big( \int_U f(y)^n k(x-y)^s \, dy \Big)^{1/q} \Big( \int_U k(x-y)^s \, dy \Big)^{1 - 1/n} \lVert f \rVert_{L^n(U)}^{1 - n/q} . $$
设 $M$为 $x \in \mathbb{R}^n$上 $\int_U k(x-y)^s \, dy$的上确界。我们将不等式提升到幂 $q$，并利用托内利定理在 $x \in U$上积分。结果是
$$ \lVert I_1 f \rVert_{L^q(U)} \le M^{1/q + 1 - 1/n} \lVert f \rVert_{L^n(U)} = M^{1/s} \, \lVert f \rVert_{L^n(U)} . $$

*数$M$.* 设$B_R(x)$为以$|B_R| = |U|$为球心的球体。部分$U \setminus B_R(x)$与$B_R(x) \setminus U$具有相同的测度，且$k(x-y)$在第一部分上更小。因此$\int_U k(x-y)^s \, dy \le \int_{B_R} |z|^{-(n-1)s} \, dz$。由$n - (n-1)s = ns \big( \frac1s - 1 + \frac1n \big) = \frac{ns}{q}$和$R^n = |U| / \omega_n$可得
$$ M \le n \omega_n \frac{q}{ns} R^{ns/q} = \frac qs \, \omega_n^{1 - s/q} \, |U|^{s/q} . $$
由于$s \ge 1$，这个量的一次方 $\frac1s$ 至多为$q^{1/s} \, \omega_n^{1/s - 1/q} \, |U|^{1/q}$。这就是所需的结论。
:::

常数的主要部分是$q^{1 - 1/n}$。在$L^q$中的范数若像$q$那样增长，就对应一个可积的$e^{c|u|}$，因为$q^q$大约相当于$e^q \, q!$。这里增长更慢，因此$|u|$的更高次幂能放进指数函数里。

::: theorem thm:esm-trudinger (特鲁丁格不等式)
设 $n \ge 2$。存在仅依赖于 $n$的常数 $c > 0$ 和 $C$，具有如下性质：对每个有界开集 $U \subset \mathbb{R}^n$ 和每个满足 $\lVert \nabla u \rVert_{L^n(U)} \le 1$ 的 $u \in W_0^{1,n}(U)$，有 **Trudinger不等式**
$$ \int_U \exp \big( c \, |u|^{n/(n-1)} \big) \, dx \le C \, |U| . $$ {#eq:esm-trudinger}
:::

::: proof
思路：把指数函数写成级数，再用引理逐项估计。$q$的幂次与阶乘的阶数对应。

*检验函数。* 设 $n' = \frac{n}{n-1}$ 和 $A = \frac{1}{n \omega_n^{1/n}}$。对满足 $\lVert \nabla \varphi \rVert_{L^n} \le 1$ 的检验函数$\varphi$，@eq:esm-representation与引理给出
$$ \lVert \varphi \rVert_{L^q(U)} \le A \, q^{1 - 1/n + 1/q} \, |U|^{1/q} , \qquad q \ge n . $$ {#eq:esm-growth}
对整数$m \ge n - 1$，取$q = m n' \ge n$。则$q \big( 1 - \frac1n \big) = m$，从而
$$ \frac{1}{|U|} \int_U |\varphi|^{m n'} \, dx \le A^{m n'} (m n')^{m+1} . $$
由$m^m \le e^m m!$，$\exp(c |\varphi|^{n'})$的级数中第$m$项满足
$$ \frac{c^m}{m!} \cdot \frac{1}{|U|} \int_U |\varphi|^{m n'} \, dx \le n' m \, \big( c \, e \, n' A^{n'} \big)^m . $$
取 $c = \frac{1}{2 e n' A^{n'}}$。则各项至多为 $n' m 2^{-m}$，其和至多为 $2 n'$。当 $0 \le m < n - 1$ 时，有 $m n' < n$；由霍尔德不等式和作用于 $q = n$ 的 @eq:esm-growth，$|\varphi|^{m n'}$ 的均值被 $(A n)^{m n'}$ 控制。这些都是只依赖 $n$ 的有限项。级数的各项为 $\ge 0$，因此可以逐项积分（@thm:mct-monotone）。这就对 $\varphi$ 证明了结论。

*取极限。* 设 $\varphi_j \to u$ 在 $W^{1,n}(U)$ 中，使用的检验函数为$\varphi_j$。用 $1$ 和 $\lVert \nabla \varphi_j \rVert_{L^n}$ 的最大值除 $\varphi_j$，该最大值趋于 $1$。在每个子列上，新函数几乎处处收敛于$u$，法图引理（@thm:mct-fatou）给出关于$u$的结论。
:::

对一般的$u \in W_0^{1,n}(U)$，$u \ne 0$，只需对$u / \lVert \nabla u \rVert_{L^n}$用这个定理。

::: example ex:esm-trudinger-plane (平面上的常数)
当$n = 2$时，有$n' = 2$和$A^2 = \frac{1}{4\pi}$，所以$c = \frac{4\pi}{4e} = \frac\pi e = 1.156$。$m = 0$项为$1$，其余各项之和至多为$4$。因此$C = 5$。对$u \in H_0^1(U)$，其能量为$\int_U |\nabla u|^2 \, dx = 2\pi$，且$t > 0$时，对$u / \sqrt{2\pi}$用切比雪夫不等式，得到
$$ |\{ |u| > t \}| \le 5 \, |U| \, e^{-t^2/(2e)} . $$ {#eq:esm-gauss-tail}
单位圆盘上的函数$u = \log \log \frac{e}{|x|}$具有这个能量。这里$\{u > t\}$是半径为$e^{1 - e^t}$的圆盘，所以$|\{u > t\}| = \pi e^{2 - 2e^t}$。对大的$t$，这远小于那个上界，如@fig:esm-trudinger所示。
:::

::: figure fig:esm-trudinger {fig=n11-esm-trudinger width=0.8}
在对数尺度下，单位圆盘中满足$u > t$的部分，对应能量为$2\pi$、边界值为$0$的函数。实线：当$\log k = 1, 4, 9$时，$u = \log\log \frac{e}{|x|}$和$w_k = \min(\log \frac{1}{|x|}, \log k) / \sqrt{\log k}$的曲线。每条$w_k$的曲线在最大值$\sqrt{\log k}$处终止，端点落在虚线曲线$e^{-2t^2}$上。上方曲线是定理的界$5 e^{-t^2/(2e)}$。
:::

图中的函数$w_k$显示了两个极限。$|u|$的幂次不可能大于$\frac{n}{n-1}$（@exr:esm-trudinger-sharp）。在平面上，常数$c$不可能大于$4\pi$。莫泽证明了$c = 4\pi$是可以的，并求出了对每个$n$的最佳常数 [@moser1971]。

::: check chk:esm-limit
哪一个幂次出现在$|u|$的指数中，对应$n = 3$？对于$n \to \infty$，这个幂次发生了什么变化？
:::
