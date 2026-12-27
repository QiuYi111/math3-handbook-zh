---
title: 练习
---

::: exercise exr:hip-diagram {level=1}
设$g \in L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$和$Tf = f * g$。画出类型图中由@cor:hip-young给出的区域。
:::

::: exercise exr:hip-identity {level=1}
对所有$1 \le p, q \le \infty$，求$\mathbb{C}^n$上从$\ell^p$到$\ell^q$的恒等算子的范数。
:::

::: exercise exr:hip-three-values {level=1}
在直线上取$f = 2 \cdot 1_{[0, 3)} + 5 \cdot 1_{[3, 4)} + 1_{[4, 6)}$。求$d_f$、$f^*$、$\lVert f \rVert_1$和$\lVert f \rVert_{1,\infty}$。
:::

::: exercise exr:hip-hls-exponent {level=1}
设$n = 3$，$a = 2$和$p = \frac65$。求@thm:hip-hls中的$q$。证明$\iint \frac{|f(x)| |f(y)|}{|x - y|} \, dx \, dy \le C \lVert f \rVert_{6/5}^2$。
:::

::: exercise exr:hip-log-convex {level=2}
由霍尔德不等式证明@eq:hip-log-convex。对于$p_0 < p_1 < \infty$，再由@thm:hip-three-lines证明一次。
:::

::: exercise exr:hip-schur {level=2}
证明 @prop:hip-schur。
:::

::: exercise exr:hip-hardy {level=2}
用@prop:hip-schur证明哈代算子在$L^p(0, \infty)$、$1 < p < \infty$上的范数至多为$p'$。证明不存在更小的常数成立。
:::

::: exercise exr:hip-maximal {level=2}
对截断在$|f| > \lambda \alpha$，$0 < \lambda < 1$的极大函数，重复@thm:hip-marcinkiewicz的证明。选择最佳的$\lambda$，并证明$\lVert Mf \rVert_p \le p' (3^n p)^{1/p} \lVert f \rVert_p$。将$p \to 1$和$p \to \infty$时的行为与@ex:hip-maximal比较。
:::

::: exercise exr:hip-finite {level=3}
设 $1 < p < 2$，设 $\hat f$是 $\mathbb{Z}/N\mathbb{Z}$上 @eq:uncp-dft的变换。对计数测度使用 $\ell^p$范数，证明 $\lVert \hat f \rVert_{p'} \le N^{-1/p} \lVert f \rVert_p$。证明当且仅当 $f \ne 0$时等式成立，且此时存在子群 $H$满足 $f = c \, e^{2\pi i jm/N} 1_{a + H}$。
:::

::: exercise exr:hip-hls-ends {level=3}
1. 设$f \ge 0$有界且紧支，且不恒为$0$。证明$T_a f$不在$L^{n/(n-a)}$中。
2. 设$f(x) = |x|^{-a} (\log \frac{1}{|x|})^{-1}$，当$|x| < \frac12$时；在其余处$f = 0$。证明$f \in L^{n/a}$，且$T_a f$在$0$附近无界。
:::

::: exercise exr:hip-paley {level=3}
证明帕莱不等式：对于$1 < p \le 2$，存在一个常数$C$，使得
$$ \int_{\mathbb{R}^n} |\hat f(\xi)|^p \, |\xi|^{n(p-2)} \, d\xi \le C \int_{\mathbb{R}^n} |f|^p \, dx . $$
:::

::: exercise exr:hip-dual {level=3}
设$\mu$是$\sigma$-有限的且$1 < p < \infty$。证明$\int |fg| \, d\mu \le \lVert f \rVert_{p,1} \lVert g \rVert_{p',\infty}$。证明$L^{p,1}$上每个满足$|\ell(f)| \le K \lVert f \rVert_{p,1}$的线性泛函$\ell$都有形式$\ell(f) = \int fg \, d\mu$，其中$\lVert g \rVert_{p',\infty} \le p K$。
:::

::: exercise exr:hip-fourier-lorentz {level=3}
设$1 < p < 2$。证明$\lVert \hat f \rVert_{p',p} \le C \lVert f \rVert_p$在$\mathbb{R}^n$上。对于每个$t > 0$，把$f$截断在高度$f^*(\frac1t)$。为什么这比$\lVert \hat f \rVert_{p'}$的界更好？
:::

::: exercise exr:hip-lorentz-holder {level=3}
设$\frac1p = \frac{1}{p_1} + \frac{1}{p_2} \le 1$和$\frac1q = \frac{1}{q_1} + \frac{1}{q_2} \le 1$满足$p_1, p_2 < \infty$。证明$\lVert fg \rVert_{p,q} \le 2^{1/p} \lVert f \rVert_{p_1,q_1} \lVert g \rVert_{p_2,q_2}$。
:::

::: exercise exr:hip-beckner {level=4 source=beckner1975}
设$A_p(n)$为$\mathcal{F}$从$L^p(\mathbb{R}^n)$到$L^{p'}(\mathbb{R}^n)$的范数，$1 < p < 2$。证明$A_p(m + n) = A_p(m) A_p(n)$。贝克纳定理给出$A_p(1)$的什么值？为什么它对所有$n$给出$A_p(n)$？
:::

::: exercise exr:hip-zygmund {level=4 source=zygmund1956}
证明端点$1$处的界。设$\mu$是$\sigma$-有限的且$\nu(Y) < \infty$，并设$T$在$L^1(\mu) + L^r(\mu)$上是次线性的，弱型$(1, 1)$常数为$M_0$，弱型$(r, r)$常数为$M_1$，$1 < r < \infty$。证明
$$ \int_Y |Tf| \, d\nu \le 2 \nu(Y) + 2 M_0 \int_X |f| \log^+ |f| \, d\mu + \frac{2 M_1^r}{r - 1} \int_X |f| \, d\mu . $$
:::

::: exercise exr:hip-hilbert-compute {level=3 compute=true}
1. 证明@prop:hip-power的第3部分。
2. 计算矩阵在$\ell^p$上的范数，其元素为$\frac{1}{i + j - 1}$，$1 \le i, j \le N$，取$p = 2, 3$和$N = 10, 100, 300$，用`Power`。
3. 证明当$N \to \infty$时，范数增大到$\frac{\pi}{\sin(\pi/p)}$。
:::

::: exercise exr:hip-lean {level=2 lean=true}
陈述并用 Lean 证明：对实数 $a^{1-\theta} b^\theta \le (1 - \theta) a + \theta b$ 和 $a, b \ge 0$、$0 \le \theta \le 1$ 成立。本章在哪部分使用了它？
:::

::: lean exr:hip-lean
:::

## 讨论一下

- 给同学讲一讲：为什么类型图中的坐标是$\frac1p$和$\frac1q$。
- 讨论：线性算子用两个定理中的哪一个？上确界又用哪一个？
- 项目：在$p$的网格上计算大小为$3$的某些矩阵从$\ell^p$到$\ell^{p'}$的范数。寻找图像中的转折点。
