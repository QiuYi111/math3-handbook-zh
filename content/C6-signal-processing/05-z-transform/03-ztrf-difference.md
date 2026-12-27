---
title: 差分方程
---

取 $y[n] = x[n] + y[n-1] - \frac14 y[n-2]$，输入脉冲。手算可得 $1, 1, \frac34, \frac12, \frac{5}{16}$。它们就是 @ex:ztrf-inversion 的数值 $(n+1)\, 2^{-n}$。不靠猜测，怎样看出这一点？

## 一个具有零历史的递推关系

固定数 $b_0, \dots, b_M$ 和 $a_1, \dots, a_N$，考虑
$$ y[n] = \sum_{k=0}^{M} b_k\, x[n-k] + \sum_{j=1}^{N} a_j\, y[n-j] \qquad (n \in \mathbb{Z}) . $$ {#eq:ztrf-recursion}
这是带输入的线性差分方程（@thm:lmm-difference-equation 对应 $x = 0$ 的情形）。它有多个解 $y$，如 @rem:ltis-many-solutions 所示，而零过去可选出其中一个。设对所有 $n < n_0$，$x[n] = 0$。那么恰好有一个解，对所有 $n < n_0$ 满足 $y[n] = 0$，因为方程给出 $y[n_0]$，再给出 $y[n_0 + 1]$，依此类推。这个解对 $x$ 线性依赖，平移的输入给出平移的解。所以，递推关系在零过去的信号上定义了一个 LTI 系统，且该系统是因果的。

其脉冲响应 $h$ 最多按几何级数增长。取 $L = \max(1, \sum_j |a_j|)$，令 $m_n$ 为 $|h[k]|$ 在 $k \le n$ 上的最大值。当 $n > M$ 时，输入已经结束，因此 $|h[n]| \le \sum_j |a_j|\, |h[n-j]|$ 给出 $m_n \le L\, m_{n-1}$。所以 $h$ 的变换至少在 $|z| > L$ 时收敛。

::: definition def:ztrf-transfer-function (传递函数)
设一个线性时不变系统具有脉冲响应$h$，且其收敛域非空。该系统的**传输函数**是$h$的z变换$H(z) = \sum_n h[n]\, z^{-n}$，并附带收敛域。
:::

::: lean def:ztrf-transfer-function
:::

对于递推关系，将$x = \delta$代入@eq:ztrf-recursion并进行变换。延迟$j$步相当于一个因子$z^{-j}$，所以
$$ H(z) = \frac{B(z)}{A(z)} , \qquad B(z) = \sum_{k=0}^{M} b_k\, z^{-k} , \qquad A(z) = 1 - \sum_{j=1}^{N} a_j\, z^{-j} . $$ {#eq:ztrf-quotient}
各系数（抽头）出现在分子中，过去的输出出现在分母中，符号相反。在单位圆上它是 @eq:ltis-rational。本节开头的递推关系有 $H(z) = \frac{1}{1 - 1/z + 1/(4z^2)} = \frac{1}{(1 - 0.5/z)^2}$，这就解释了这些数值。

## 极点与幂

$A$和$B$都是关于$w = \frac1z$的多项式。我们说$H = B/A$是最简形式，如果$b_M \ne 0$，如果$a_N \ne 0$或$N = 0$，且$A$与$B$没有公共零点。$A$的常数项是$1$，所以
$$ A(z) = \prod_{i=1}^{\ell} \Big( 1 - \frac{p_i}{z} \Big)^{m_i} , \qquad m_1 + \dots + m_\ell = N , $$ {#eq:ztrf-factored}
其中 $p_i \ne 0$，且各不相同。我们总用极点 $p_i$ 在 $z$ 平面中的位置来称呼它，而不是用 $A$ 在 $w$ 中的零点 $\frac{1}{p_i}$。

::: theorem thm:ztrf-rational (递推关系的脉冲响应) {lean="none: the impulse responses of a recursion as sums of polynomials times powers of the poles need partial fractions for rational functions, which Mathlib does not have in this form"}
设$H = B/A$为最简形式，其中$A$如@eq:ztrf-factored所示，设$h$为递推式@eq:ztrf-recursion在零初始条件下的脉冲响应。

（a）存在多项式 $q_1, \dots, q_\ell$，其中 $q_i$ 恰好是 $m_i - 1$ 次，使得
$$ h[n] = \sum_{i=1}^{\ell} q_i(n)\, p_i^n \qquad \text{for all } n \ge 0 \text{ with } n > M - N . $$ {#eq:ztrf-powers}
对于$0 \le n \le M - N$，存在满足$h[n] = s_n + \sum_i q_i(n)\, p_i^n$的数$s_n$，且$s_{M-N} \ne 0$。

（b）$h$的收敛区域是$|z| > \max_i |p_i|$。若$N = 0$，则为$\mathbb{C} \setminus \{0\}$。

（c）在$\mathbb{C} \setminus \{0\}$中，$H$的极点是$p_i$，其阶数为$m_i$。在$0$处，若$M > N$，则函数$H$有$M - N$阶极点；若$M < N$，则有$N - M$阶零点；若$M = N$，则其所取的值不是$0$。
:::

::: proof
对于$N = 0$，我们有$h[n] = b_n$，其余结论随之成立。设$N \ge 1$。$A$在$w$中的零点是$\frac{1}{p_i}$，其阶数为$m_i$。由@cor:laur-partial-fractions
$$ \frac BA = \sum_{n=0}^{M-N} s_n w^n + \sum_{i=1}^{\ell} \sum_{l=1}^{m_i} \frac{A_{il}}{(w - 1/p_i)^l} , \qquad A_{i m_i} \ne 0 . $$
第一个和是$B$除以$A$的商。它的次数是$M - N$，且当$M < N$时它为$0$。对于$|w| < \min_i \frac{1}{|p_i|}$，我们展开每个分式。由于$w - \frac{1}{p} = -\frac1p (1 - pw)$，
$$ \frac{1}{(w - 1/p)^l} = \frac{(-p)^l}{(1 - pw)^l} = (-p)^l \sum_{n \ge 0} \binom{n + l - 1}{l - 1}\, p^n w^n . $$
二项式系数是关于$n$的$l - 1$次多项式。因此，极点$p_i$对应的各项之和为$\sum_n q_i(n) p_i^n w^n$。$q_i$的次数为$m_i - 1$，因为只有$l = m_i$对应的项达到这个次数，且它的系数$A_{i m_i}$不为$0$。$h$的变换是幂级数$\sum_{n \ge 0} h[n] w^n$，并且在$w = 0$附近等于$B/A$。其系数是唯一的，这就得到（a）。

（b）展开式在$|w| < \min_i \frac{1}{|p_i|}$时收敛。更大的收敛区域会包含点$p_i$，且$H$在该点全纯。但$B(p_i) \ne 0 = A(p_i)$，所以$H$在$p_i$附近无界。

（c）各$p_i$处的阶由@eq:ztrf-factored和$B(p_i) \ne 0$得出。当$z \to 0$，即$|w| \to \infty$时，商$B/A$的变化类似于$-\frac{b_M}{a_N} w^{M-N}$，并带有一个不为$0$的因子。
:::

每个极点对应一种运动。极点$0 < p < 1$产生衰减；实递推关系的一对共轭简单极点$re^{\pm i\theta}$产生$r^n$倍的音调，频率为$\theta$。位于$0$的极点只改变前$M - N + 1$个样本。

::: example ex:ztrf-double-pole (一个二重极点和两个例外样本)
设$y[n] = x[n] + x[n-3] + y[n-1] - \frac14 y[n-2]$。这里$M = 3$，且$N = 2$。对于$n \ge 0$取$g[n] = (n+1) 2^{-n}$，得到$h[n] = g[n] + g[n-3]$。当$n \ge 3$时，这是$\frac{n+1}{2^n} + \frac{8(n-2)}{2^n} = \frac{9n - 15}{2^n}$，即$1$次多项式乘以$0.5^n$。该定理说明，这个公式对$n > M - N = 1$已经成立。在$n = 2$处，它给出$\frac34 = g[2]$。在$n = 0$和$n = 1$处，它给出$-15$和$-3$，但样本值为$1$和$1$。因此$s_0 = 16$，且$s_1 = 4$，而$1 + w^3$除以$1 - w + \frac14 w^2$的商为$16 + 4w$。
:::

::: example ex:ztrf-fibonacci (斐波那契数)
递推式$y[n] = x[n] + y[n-1] + y[n-2]$对脉冲的响应是$1, 1, 2, 3, 5, 8, \dots$，即斐波那契数。它的传递函数是$H(z) = \frac{1}{1 - 1/z - 1/z^2}$。极点是方程$z^2 - z - 1$的根，即$\varphi = \frac{1 + \sqrt5}{2} = 1.618$和$\psi = \frac{1 - \sqrt5}{2} = -0.618$。由定理$h[n] = c\, \varphi^n + d\, \psi^n$，对$n \ge 0$有$h[0] = h[1] = 1$，因此$h[n] = \frac{1}{\sqrt5} (\varphi^{n+1} - \psi^{n+1})$。收敛区域为$|z| > 1.618$，不包含单位圆。该滤波器不稳定：在时刻$0$敲击一次，输出为$h[50] = 20\,365\,011\,074$。
:::

::: check chk:ztrf-difference
1. 求$y[n] = 2x[n] - x[n-1] + 0.9\, y[n-1]$的传递函数，及其极点和零点。
2. 求$h[n]$在$H(z) = \frac{1}{(1 - 1/z)(1 - 0.5/z)}$和区域$|z| > 1$下的表达式。用两种方法计算前四个样本。
3. 一个因果递推关系的传递函数为$H(z) = \frac{1}{1 + 0.81/z^2}$。它的极点是什么？$h$的符号模式以什么为周期变化？
:::
