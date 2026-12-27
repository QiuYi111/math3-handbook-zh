---
title: 多快？
---

遍历定理说明$A_N f$有极限，但没有说明$N$必须多大。本节中系统是遍历的，且$\int f \, d\mu = 0$，所以$A_N f \to 0$。

由@prop:bkh-coboundary可知，对所有$N$，存在$C$满足$\lVert A_N f \rVert_2 \le \frac CN$，当且仅当$f$是$L^2$中的上边界。没有函数$f \ne 0$能比这更好。

::: proposition prop:bkh-best-rate (没有比$\frac1N$更快的了)
若$f \in L^2(\mu)$且$N \lVert A_N f \rVert_2 \to 0$，则$f = 0$几乎处处成立。
:::

::: proof
由@eq:bkh-cocycle得$S_{N+1} f = f + (S_N f) \circ T$。所以$\lVert f \rVert_2 \le \lVert S_{N+1} f \rVert_2 + \lVert S_N f \rVert_2$，且右边趋于$0$。
:::

表格给出了第一章四个系统中基本函数的范数。这里$k \ne 0$，且$e_k$是波$e^{2 \pi i k \cdot x}$。

| 系统 | $f$ | $\lVert A_N f \rVert_2$ |
| --- | --- | --- |
| 由无理数$\alpha$产生的旋转 | $e_k$ | $\frac{\lvert \sin \pi N k \alpha \rvert}{N \lvert \sin \pi k \alpha \rvert}$ |
| 二倍映射 | $e_k$ | $\frac{1}{\sqrt N}$ |
| 猫映射 | $e_k$ | $\frac{1}{\sqrt N}$ |
| Bernoulli 移位 of $(\frac12, \frac12)$ | $x_0 - \frac12$ | $\frac{1}{2 \sqrt N}$ |

第一行是一个几何级数，形式如@eq:erg-rotation-sum。在其他行中，函数$f, f \circ T, f \circ T^2, \dots$正交且具有相等的范数。因此$\lVert S_N f \rVert_2^2 = N \lVert f \rVert_2^2$。对于硬币抛掷，我们还知道几乎处处的大小，由迭代对数定律（@prop:slaw-lil）可得，这一点P3中未予证明。令$b_N = \sqrt{\frac{\log \log N}{2N}}$。则$\lvert A_N f \rvert > (1 - \varepsilon) b_N$对无穷多个$N$成立，且从某个$N$开始有$\lvert A_N f \rvert < (1 + \varepsilon) b_N$。

@fig:bkh-speed比较了三种情况。

::: figure fig:bkh-speed {fig=n16-bkh-speed width=0.95}
在对数坐标上，$N \le n < 2N$的最大误差$\lvert A_n f \rvert$。绕$\frac{\sqrt5 - 1}{2}$旋转，区间长度为$\alpha$（上边界）和长度为$\frac12$，以及公平硬币抛掷。虚线的斜率为$-1$和$-\frac12$。
:::

## 并非所有函数都有速率

是否存在序列$a_N \to 0$，慢到我们任意想要的程度，使得对所有$f$都有$\lvert A_N f \rvert \le C_f \, a_N$？没有。Krengel 证明，对连续函数就已经不成立。我们陈述他的定理但不给证明。

::: theorem thm:bkh-krengel (Krengel 定理（陈述）)
设$T$是$[0, 1]$上保持勒贝格测度的可逆遍历映射，并设$a_N > 0$，其中$a_N \to 0$。则存在连续函数$f : [0, 1] \to \mathbb{R}$，使得
$$ \limsup_{N \to \infty} \frac{1}{a_N} \Big\lvert A_N f(x) - \int_0^1 f \, dm \Big\rvert = \infty \qquad \text{for almost every } x . $$
:::

来源是 [@krengel1978]。对无理旋转，可直接构造，且每一点处的上极限都是无穷（@exr:bkh-no-rate）。原因从下表中可以看出。如果$k\alpha$接近整数，则$e_k$沿轨道几乎不变，且$A_N e_k$长时间保持接近$e_k$。把系数很小的这类波相加，得到的是一个连续函数，它在无穷多个时刻都出现延迟。

关于速度的陈述需要对$f$以及系统做出假设。

## 一个零测集适用于所有频率

取 $\theta \in \mathbb{R}$，并以旋转因子考察其平均值，即 $\frac1N \sum_{n<N} e^{2 \pi i n \theta} f(T^n x)$。它们衡量轨道上数值是否包含频率 $\theta$。对固定的 $\theta$，几乎处处收敛。为证明这一点，将 @thm:bkh-birkhoff 应用于 $F(x, y) = f(x) \, e^{2 \pi i y}$ 在 $X \times \mathbb{T}$ 上，以映射 $(x, y) \mapsto (Tx, y + \theta)$ 为准，该映射保持 $\mu \times m$。旋转因子 $e^{2 \pi i y}$ 从求和中浮现出来，且对几乎每一个 $x$，极限存在。但零测集依赖于 $\theta$，而这样的 $\theta$ 有不可数多个。下一个定理消除了这一障碍。我们不给出证明。

::: theorem thm:bkh-wiener-wintner (Wiener–Wintner 定理（陈述）)
设 $f \in L^1(\mu)$。存在一个集合 $X' \in \mathcal{B}$，满足 $\mu(X') = 1$，使得对每个 $x \in X'$ 和每个 $\theta \in \mathbb{R}$，平均值 $\frac1N \sum_{n=0}^{N-1} e^{2 \pi i n \theta} f(T^n x)$ 都收敛。
:::

来源是 [@wienerwintner1941]。@exr:bkh-wiener-wintner对倍增映射证明了该定理。

::: check chk:bkh-speed
1. 设$f = e_1 + e_2$在圆上，$T = R_\alpha$具有无理数$\alpha$。$\lVert A_N f \rVert_2$趋向于$0$的速度是多少？
2. 对倍增映射，设$f = e_2 - e_1$。求$\lVert A_N f \rVert_2$。
3. 一个程序对所有$N$在$10^5$与$10^6$之间的值显示$\lvert A_N f(x) \rvert < 10^{-3}$。如果$\lvert f \rvert \le 1$，我们对$N = 10^7$知道什么？
:::
