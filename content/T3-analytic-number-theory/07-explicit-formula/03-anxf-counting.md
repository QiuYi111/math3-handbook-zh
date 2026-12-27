---
title: 数零点
---

对于$T > 0$，令$N(T)$为$\zeta(s)$的满足$0 < \gamma_\rho \le T$的非平凡零点$\rho$的个数，按重数计。我们把它与一个光滑函数比较。

| $T$ | $N(T)$ | $\frac{T}{2\pi} \log \frac{T}{2\pi e} + \frac78$ | 差值 |
| --- | --- | --- | --- |
| $50$ | $10$ | $9.4228$ | $0.5772$ |
| $100$ | $29$ | $29.0023$ | $-0.0023$ |
| $200$ | $79$ | $79.1932$ | $-0.1932$ |
| $500$ | $269$ | $269.5867$ | $-0.5867$ |
| $1000$ | $649$ | $648.6162$ | $0.3838$ |

差值始终很小。在@fig:anxf-count中，阶梯状的$N(T)$绕着光滑曲线走。这个差值有含义：它是$\zeta(s)$沿路径的辐角变化。

::: figure fig:anxf-count {fig=t3-anxf-count width=0.85}
当$T \le 100$时，零点个数$N(T)$（阶梯状）及其光滑部分（虚线）随高度$T$的变化。每次跳跃都发生在某个零点的高度处。
:::

::: definition def:anxf-argument (辐角函数)
设 $T > 0$，且 $\zeta(s)$ 的任意零点的高度不超过 $T$。沿从 $2$ 到 $2 + iT$ 的线段连续追踪 $\log \zeta(s)$，再沿该线段追踪到 $\frac12 + iT$，初始值为实数 $\log \zeta(2)$。设追踪结束时 $\arg \zeta(\frac12 + iT)$ 的虚部为该值。**幅角函数**是
$$ S(T) = \frac1\pi \arg \zeta\big( \tfrac12 + iT \big) . $$ {#eq:anxf-argument}
如果$T$是零点的高度，那么$S(T)$是$S(T')$当$T' \to T$从右侧趋近时的极限。
:::

路径是定义的一部分。路径上没有零点：在$\sigma = 2$上，我们有$|\zeta(s) - 1| \le \zeta(2) - 1 < 0.65$，因此在$\operatorname{Re} \zeta(s) > 0$上也成立。位于$1$的极点不在路径上，因为$T > 0$。要得到**黎曼–冯·曼戈尔特公式**，还需要黎曼的@eq:gz-hardy-z的函数$\vartheta(T)$。用$\log\Gamma$在@thm:anzf-stirling中的分支表示，它是$\vartheta(T) = \operatorname{Im} \log \Gamma(\frac14 + \frac{iT}{2}) - \frac T2 \log \pi$。

::: theorem thm:anxf-riemann-von-mangoldt (黎曼-冯·曼戈尔特公式)
1. 对于每一个$T > 0$，我们有$N(T) = 1 + \frac{\vartheta(T)}{\pi} + S(T)$。
2. 对于$T \ge 1$，有（其中常数是绝对常数），
$$ N(T) = \frac{T}{2\pi} \log \frac{T}{2\pi e} + \frac78 + S(T) + O\Big( \frac1T \Big) . $$ {#eq:anxf-riemann-von-mangoldt}
:::

::: proof
我们用辐角原理计算$\xi(s)$在矩形内的零点个数，而$\xi$的对称性把工作量减半。先设$T$不是零点的高度。

*第一步：矩形。* @eq:anzf-xi的整函数$\xi$的零点就是非平凡零点。设$\mathcal{R}$是满足$-1 \le \sigma \le 2$和$0 \le t \le T$的矩形。在实轴上，$\xi$是实数。它在那里没有零点，因为在$(0, 1)$上$\zeta(\sigma) < 0$由@eq:anzf-negative给出。于是由@thm:argp-argument-principle，$\arg \xi$绕$\mathcal{R}$的变化为$2\pi N(T)$，底边贡献为$0$。

*第二步：取一半。* 设$L$为从$2$到$2 + iT$再到$\frac12 + iT$的路径。函数方程和$\xi(\bar s) = \overline{\xi(s)}$给出$\xi(1 - \bar s) = \overline{\xi(s)}$。映射$s \mapsto 1 - \bar s$把$L$映到路径的另一半，方向相反。复共轭改变辐角的符号，方向反过来也改变符号。因此两半给出相同的变化，且$\pi N(T)$是$\arg \xi$沿$L$的变化。

*第三步：各因子。* 我们有$\xi(s) = \frac12 s (s - 1) \cdot \pi^{-s/2} \cdot \Gamma(\frac s2) \cdot \zeta(s)$。在$s = 2$处，所有因子都为正。在$s = \frac12 + iT$处，数$s$和$s - 1$关于虚轴对称，所以$\arg s + \arg (s - 1) = \pi$。$\arg \pi^{-s/2}$的变化是$-\frac T2 \log \pi$；$\Gamma(\frac s2)$的变化是$\operatorname{Im} \log\Gamma(\frac14 + \frac{iT}{2})$，$\zeta(s)$的变化是$\pi S(T)$。总和为$\pi + \vartheta(T) + \pi S(T)$。这就是第一部分。

*第4步：斯特林公式。* 设 $T \ge 1$ 和 $z = \frac14 + \frac{iT}{2}$。则 $\log z = \log\frac T2 + \frac{\pi i}{2} - \frac{i}{2T} + O(T^{-2})$，且
$$ \operatorname{Im} \Big( \big( z - \tfrac12 \big) \log z - z \Big) = \frac T2 \log \frac T2 - \frac\pi8 - \frac T2 + O\Big( \frac1T \Big) . $$
其余的 $R(z)$ 在 @eq:anzf-stirling 中等于 $O(\frac1T)$ 由 @eq:anzf-stirling-bound。因此
$$ \vartheta(T) = \frac T2 \log \frac{T}{2\pi e} - \frac\pi8 + O\Big( \frac1T \Big) , $$ {#eq:anxf-theta}
以及$1 - \frac18 = \frac78$。

*第五步：零点的高度。* 函数$N(T)$右连续，因为我们按$\gamma_\rho \le T$计数。函数$S(T)$由定义也右连续。对于这样的$T$，两个公式都由取极限得到。
:::

在$m$阶零点的高度处，$N(T)$和$S(T)$都向上跳$m$。在两个高度之间，$S(T)$是下降的，因为光滑部分在增长。@fig:anxf-argument显示了这种锯齿形。

::: figure fig:anxf-argument {fig=t3-anxf-argument width=0.95}
当$0 < T \le 200$时，函数$S(T)$。它在79个高度中的每一个处向上跳$1$，并在它们之间下降。
:::

到$T = 1000$为止，$S(T)$的值介于$-1.146$与$1.172$之间。这个界的证明用到了巴克伦德的一个技巧：辐角的变化超过$\pi$就必须有实部的零点。

::: proposition prop:anxf-s-bound (S(T) 的大小)
对于$T \ge 2$我们有$S(T) = O(\log T)$。
:::

::: proof
由右极限，可设$T$不是零点的高度。在线段从$2$到$2 + iT$上，$\zeta(s)$的实部为正，所以$|\arg \zeta(2 + iT)| < \frac\pi2$。设$m$为$\operatorname{Re} \zeta(\sigma + iT)$在$\frac12 \le \sigma \le 2$中的零点个数。这些零点把线段分成至多$m + 1$段。在每一段上，$\zeta$的值保持在一个闭半平面内，所以辐角的变化至多为$\pi$。由此得到$|S(T)| \le m + \frac32$。

为了估计$m$，考虑函数
$$ g(z) = \tfrac12 \big( \zeta(z + iT) + \zeta(z - iT) \big) . $$ {#eq:anxf-backlund}
对于实数$z = \sigma$，两个值互为共轭，所以$g(\sigma) = \operatorname{Re} \zeta(\sigma + iT)$。当$T \ge 2$时，$g$的极点与点$2$的距离为$\sqrt{1 + T^2} > 2$。所以$g$在$|z - 2| \le \frac74$上是全纯的。在那里有$|g(z)| \le C T^C$，其中$C$是绝对常数（@cor:anzf-polynomial-growth，而在高度较小时，函数在离开极点一定距离处有界）。在中心处有$g(2) \ge 1 - (\zeta(2) - 1) > 0.35$。

选择半径 $R$，使得 $\frac{13}{8} \le R \le \frac74$ 满足 $g$ 在圆 $|z - 2| = R$ 上无零点。根据 Jensen 公式（@thm:ent-jensen），$g$ 在圆盘内的零点 $z_k$ 满足
$$ \sum_k \log \frac{R}{|z_k - 2|} \le \log (C T^C) - \log 0.35 . $$
我们所计的零点位于$[\frac12, 2]$内，距离$2$至多为$\frac32$。每个零点至少贡献$\log \frac{13}{12}$。因此$m = O(\log T)$。
:::

结合该定理，我们得到$N(T) = \frac{T}{2\pi} \log \frac{T}{2\pi e} + O(\log T)$，对所有$T \ge 2$成立。在高度$T$附近，零点的密度为每单位长度$\frac{1}{2\pi} \log \frac{T}{2\pi}$。

## L函数的零点

设$\chi$为模$q > 1$的原特征。若$\chi$是复的，则$L(s, \chi)$的零点不关于实轴对称。因此我们在两边计数：$N(T, \chi)$是满足$|\gamma_\rho| \le T$的非平凡零点的个数，按重数计。

::: theorem thm:anxf-count-l (L函数的零点个数)
设$\chi$为模$q > 1$的原特征，并设$T \ge 2$。$L(s, \chi)$的满足$-T \le \gamma_\rho \le T$的非平凡零点个数是
$$ N(T, \chi) = \frac T\pi \log \frac{qT}{2\pi e} + O(\log qT) . $$ {#eq:anxf-count-l}
该常数与$q$和$\chi$无关。
:::

::: proof
两边都右连续，因此可假设没有零点的高度为$\pm T$。取@eq:anch-xi的整函数$\xi(s, \chi)$，以及矩形$-1 \le \sigma \le 2$、$|t| \le T$。由@prop:anch-zeros，它的零点就是非平凡零点，并且满足$0 \le \sigma \le 1$。所以绕矩形的辐角变化为$2\pi N(T, \chi)$。由@eq:anch-xi-reflection，$\xi(s, \chi)$是$\overline{\xi(1 - \bar s, \chi)}$的常数倍。和前面一样，路径在$\sigma = \frac12$左侧的一半与右半给出相同的变化。所以$\pi N(T, \chi)$是从$\frac12 - iT$到$2 - iT$到$2 + iT$到$\frac12 + iT$的路径上的变化。

因子$(\frac q\pi)^{(s + a)/2}$给出$T \log \frac q\pi$。伽马因子由斯特林公式得到$2 \operatorname{Im} \log\Gamma(\frac14 + \frac a2 + \frac{iT}{2}) = T \log \frac T2 - T + O(1)$。这两个量的和为$T \log \frac{qT}{2\pi e} + O(1)$。

还需证明$\arg L(s, \chi)$的变化为$O(\log qT)$。在$\sigma = 2$上，有$\operatorname{Re} L(s, \chi) > 0$，所以这一边至多给出$\pi$。对于高度$T$处的边，我们用$g(z) = \frac12 \big( L(z + iT, \chi) + L(z - iT, \bar\chi) \big)$，它对实数$z = \sigma$满足$\operatorname{Re} L(\sigma + iT, \chi)$。对于$|z - 2| \le \frac74$，有$\sigma \ge \frac14$，而@eq:anch-l-tail给出$|g(z)| \le 4q (T + 4)$。还有$g(2) > 0.35$。@prop:anxf-s-bound的证明其余部分不变。高度$-T$处的边与$\bar\chi$相同。
:::

对于实特征，零点关于实轴对称。如果$L(s, \chi)$在带内没有实零点，则有$\frac12 N(T, \chi)$个零点满足$0 < \gamma_\rho \le T$。实零点的高度为$0$，所以$N(T, \chi)$把它计入，而这个数不计入。对于$L(s, \chi)$的定理在实轴两侧都计数，这就是两个定理之间相差因子$2$的原因。

| $\chi$ | $T$ | $N(T, \chi)$ | $\frac T\pi \log \frac{qT}{2\pi e}$ |
| --- | --- | --- | --- |
| $\chi_{-4}$ | $30$ | $20$ | $18.62$ |
| $\chi_{-4}$ | $100$ | $100$ | $100.38$ |
| $\chi_{-3}$ | $30$ | $16$ | $15.87$ |
| $\chi_{-3}$ | $100$ | $92$ | $91.22$ |

::: check chk:anxf-counting
1. $T = 30$处的光滑部分是$3.5647$，和$N(30) = 3$。从定理第二部分中求出$S(30)$，不包含误差项。
2. $S(T)$在两个相邻高度$\gamma_1 < \gamma_2$之间如何变化？
3. 大约有多少个零点，使得 $L(s, \chi)$ 在模 $1009$ 下的原始 $\chi$ 与 $|\gamma_\rho| \le 10$ 有零点？
:::
