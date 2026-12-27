---
title: 练习
---

::: exercise exr:hbm-half-space {level=1}
设$f$为$\mathbb{R}^n$中半空间$\{x_1 > 0\}$的指示函数。证明在$Q$上的平均振荡为$2 \theta (1 - \theta)$，其中$\theta$是$Q$在半空间中所占的比例。求$\lVert f \rVert_{\mathrm{BMO}}$。
:::

::: exercise exr:hbm-dilation {level=1}
设 $f \in \mathrm{BMO}(\mathbb{R}^n)$，$r > 0$ 和 $g(x) = f(rx)$。证明 $\lVert g \rVert_{\mathrm{BMO}} = \lVert f \rVert_{\mathrm{BMO}}$。$L^p$中的对应命题是什么？
:::

::: exercise exr:hbm-linear {level=1}
计算$f(x) = x$在每个区间上的平均振荡。$f \in \mathrm{BMO}(\mathbb{R})$吗？
:::

::: exercise exr:hbm-bounded {level=1}
设$f$为实值函数，且满足$a \le f \le b$。证明$\lVert f \rVert_{\mathrm{BMO}} \le \frac{b - a}{2}$。因此$\lVert f \rVert_{\mathrm{BMO}} \le \lVert f \rVert_\infty$。证明在直线上取$f = \operatorname{sgn}$时等号成立。
:::

::: exercise exr:hbm-absolute {level=2}
证明$\lVert \, |f| \, \rVert_{\mathrm{BMO}} \le 2 \lVert f \rVert_{\mathrm{BMO}}$。在直线上找一个实值函数$f$，使得$|f| \in \mathrm{BMO}$而$f \notin \mathrm{BMO}$。
:::

::: exercise exr:hbm-max {level=2}
设$f$和$g$为BMO中的实值函数。证明$\lVert \max(f, g) \rVert_{\mathrm{BMO}} \le \frac32 \big( \lVert f \rVert_{\mathrm{BMO}} + \lVert g \rVert_{\mathrm{BMO}} \big)$。
:::

::: exercise exr:hbm-drift {level=2}
设$Q \subseteq R$，其中是任意两个立方体，且$f \in \mathrm{BMO}(\mathbb{R}^n)$。证明
$$ |f_Q - f_R| \le 2^n \Big( 1 + \log_2 \frac{\ell(R)}{\ell(Q)} \Big) \lVert f \rVert_{\mathrm{BMO}} . $$
用$\log |x|$说明$\ell(R) / \ell(Q)$的增长不能更慢。
:::

::: exercise exr:hbm-complete {level=2}
证明 @prop:hbm-complete。
:::

::: exercise exr:hbm-growth {level=2}
设 $f \in \mathrm{BMO}(\mathbb{R}^n)$ 和 $s > 2$。证明
$$ \int_{\mathbb{R}^n} \frac{|f(x)|}{(1 + |x|)^n \, (\log (2 + |x|))^s} \, dx < \infty . $$
证明$s = 2$不足以成立。推得$|x|^a$不属于BMO，对于$a > 0$。
:::

::: exercise exr:hbm-polynomial {level=3}
设$P$是只有一个变量且系数为复数的多项式，次数为$d \ge 1$。证明$\log |P|$属于$\mathrm{BMO}(\mathbb{R})$。
$$ \lVert \log |P| \, \rVert_{\mathrm{BMO}} \le d \, \Big( 2 \lVert \log |x| \, \rVert_{\mathrm{BMO}} + \tfrac14 \log 2 \Big) . $$
因此这个界只依赖于次数，而不依赖于系数。
:::

::: exercise exr:hbm-distance {level=3}
1. 设$f \in \mathrm{BMO}(\mathbb{R}^n)$，又设$e^{c|f|}$在某个立方体上不可积，其中$c > 0$。证明对每个$g \in L^\infty(\mathbb{R}^n)$都有$\lVert f - g \rVert_{\mathrm{BMO}} \ge \frac{1}{2^n e \, c}$。
2. 当$f = \log |x|$时，函数$e^{c|f|}$对哪些$c > 0$在每个立方体上可积？第1部分对这个函数说了什么？
:::

::: exercise exr:hbm-dyadic {level=3}
1. 证明$f = 1_{\{x > 0\}} \log x$满足$\lVert f \rVert_{\mathrm{BMO}_d} \le \lVert \log |x| \, \rVert_{\mathrm{BMO}}$。因此，带二进半范数的空间比BMO大。
2. 设 $\lVert f \rVert_\tau$ 是在 @lem:hmx-shifted-grids 的平移网格 $\mathcal{D}^\tau$ 的立方体上定义的半范数。证明 $\lVert f \rVert_{\mathrm{BMO}} \le 2 \cdot 6^n \max_\tau \lVert f \rVert_\tau$，其中 $\tau$ 遍历 $\{0, \frac13\}^n$。
:::

::: exercise exr:hbm-commutator-converse {level=3}
证明@prop:hbm-commutator-converse。设$I$是以$0$为中心、长度为$\ell$的区间，并设$Sf = b \, Hf - H(bf)$。先用@eq:hbm-commutator-x证明：对几乎每个$x \in I$，
$$ \frac{\ell}{\pi} \, (b(x) - b_I) = x \cdot S(1_I)(x) - S(y 1_I)(x) . $$ {#eq:hbm-converse}
:::

::: exercise exr:hbm-maximal {level=3}
设$f \in \mathrm{BMO}(\mathbb{R}^n)$，并设$Mf(x_0) < \infty$对某一点$x_0$成立，其中$M$是以$x$为中心的球上的极大函数。证明$Mf \in \mathrm{BMO}$且$\lVert Mf \rVert_{\mathrm{BMO}} \le C \lVert f \rVert_{\mathrm{BMO}}$，其中$C$只依赖于$n$。当$x$在立方体$Q$中时，把半径至多为$\ell(Q)$的球与更大的球分开处理。
:::

::: exercise exr:hbm-compact-converse {level=4 source=uchiyama1978}
设$b \in \mathrm{BMO}(\mathbb{R})$，并设$[b, H]$是$L^2(\mathbb{R})$上的紧算子。设$I_k$为一列区间，满足$|I_k| \to 0$，或满足$|I_k| \to \infty$，或长度落在固定区间$[a, a'] \subset (0, \infty)$内且中心趋于$\infty$或$-\infty$。证明$b$在$I_k$上的平均振荡趋于$0$。
:::

::: exercise exr:hbm-small-cubes {level=4 source=sarason1975}
设$f \in \mathrm{BMO}(\mathbb{R}^n)$，并设$\eta(a)$为$f$在所有满足$\ell(Q) \le a$的立方体$Q$上的平均振荡的上确界。证明：当$a \to 0$时，$\eta(a) \to 0$成立，当且仅当$f$是BMO中一致连续函数在BMO中的极限。将$f$与一个磨光函数作卷积。
:::

::: exercise exr:hbm-compute-levels {level=2 compute=true}
把$[0, 1)$等分成$64$个区间，给每个区间随机赋一个值$1$或$-1$，令$f$为由此得到的周期为$1$的函数。在$2^{16}$个点上计算希尔伯特变换$Hf$。求它的二进半范数，以及$[0, 1)$中满足$|Hf| > \alpha$的点的比例（其中$\alpha = 1, 2, 3, 4$）。把这些比例与@eq:hbm-john-nirenberg比较。它们衰减得多快？为什么？
:::

::: exercise exr:hbm-lean {level=2 lean=true}
设$\mu$为有限测度，$f$为可积实函数，均值为$m$，$c$为实数。在Lean中证明$\int |f - m| \, d\mu \le 2 \int |f - c| \, d\mu$。是否需要$\mu \ne 0$？
:::

::: lean exr:hbm-lean
:::

## 讨论

- 向朋友解释：为什么取值在$1$和$10^{100}$之间的函数的对数，可以在BMO中具有很小的半范数？这对水平集说明什么？
- 讨论：本章哪些证明将函数分为靠近立方体的部分和远离立方体的部分？在这些证明中，常数是如何被抵消的？
- 项目：将一张灰度图片视为数字表，标出均振幅最大的$\mathcal{D}(Q)$的正方形。你在这些正方形中看到了什么？
