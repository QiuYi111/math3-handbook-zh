---
title: 一个问题关于一个点
---

设$\chi$为模5的特征，其具有$\chi(2) = i$。模5的四个特征为$\chi_0$、$\chi$、$\chi_5 = \chi^2$和$\bar\chi$。函数$\frac14 ( \chi_0 - i \chi - \chi_5 + i \bar\chi )$在$n \equiv 2$处取值为1，在所有其他$n$处取值为0。因此，对素数$p \equiv 2 \pmod 5$上的$p^{-s}$求和，可表示为四个和$\sum_p \chi(p) p^{-s}$的组合。我们现在将这样的和与$\log L(s, \chi)$进行比较。

## 对数

一个复数有多个对数。因此我们不取值 $L(s, \chi)$ 的对数。我们通过级数来定义一个对数。

::: lemma lem:anpr-log-l (L 函数的对数)
设$\chi$为模$q$的特征，且设$\sigma > 1$。定义
$$ \log L(s, \chi) = \sum_p \sum_{k = 1}^\infty \frac{\chi(p)^k}{k \, p^{ks}} . $$ {#eq:anpr-log-l}

1. 双级数绝对收敛，且 $e^{\log L(s, \chi)} = L(s, \chi)$。
2. $\log L(s, \chi) = \sum_p \chi(p) p^{-s} + R(s, \chi)$与$|R(s, \chi)| \le \frac12$。
:::

::: proof
绝对值之和至多为 $\sum_p \sum_k p^{-k\sigma} \le \sum_{n \ge 2} n^{-\sigma}$，因为各个数 $p^k$ 互不相同。这个和是有限的。对单个素数，令 $z = \chi(p) p^{-s}$。则 $|z| < 1$ 且 $e^{\sum_k z^k / k} = \frac{1}{1 - z}$。指数函数是连续的，所以 $e^{\log L(s, \chi)}$ 是乘积 $(1 - \chi(p) p^{-s})^{-1}$ 对素数 $p \le y$ 的极限。由 @prop:anch-l-basic 可知，这个极限是 $L(s, \chi)$。

第 2 部分中，满足 $k \ge 2$ 的项之和满足
$$ |R(s, \chi)| \le \sum_p \sum_{k \ge 2} \frac{1}{2 p^k} = \frac12 \sum_p \frac{1}{p (p - 1)} \le \frac12 \sum_{n \ge 2} \frac{1}{n (n - 1)} = \frac12 . $$
:::

表格给出了模 5 各特征的实部，而 @fig:anpr-log-l 画出了曲线。$\bar\chi$ 的值是 $\chi$ 的值的共轭。

| $s$ | $\log\frac{1}{s - 1}$ | $\log L(s, \chi_0)$ | $\operatorname{Re} \log L(s, \chi)$ | $\log L(s, \chi_5)$ |
| --- | --- | --- | --- | --- |
| $1.1$ | $2.303$ | $2.173$ | $-0.103$ | $-0.765$ |
| $1.01$ | $4.605$ | $4.392$ | $-0.117$ | $-0.835$ |
| $1.001$ | $6.908$ | $6.686$ | $-0.118$ | $-0.842$ |

只有 $\chi_0$ 这一列在增长。它满足 $\log \frac{1}{s - 1}$，且差值有界。

::: figure fig:anpr-log-l {fig=t3-anpr-log-l width=0.85}
模 5 各特征的 $\log L(s, \chi)$ 的实部，以及 $1 < s \le 2$。$\chi_0$ 的曲线（实线）在 $s = 1$ 处趋于无穷。$\chi$ 和 $\bar\chi$（虚线，实部相同）以及 $\chi_5$（点线）的曲线有有限极限。
:::

## 化简

::: proposition prop:anpr-reduction (一切取决于点 1)
设 $q \ge 1$，且对每一个模 $q$ 的字符 $\chi \ne \chi_0$，有 $L(1, \chi) \ne 0$。则对 $\gcd(a, q) = 1$ 和 $1 < s \le 2$
$$ \sum_{p \equiv a \, (q)} \frac{1}{p^s} = \frac{1}{\varphi(q)} \log \frac{1}{s - 1} + O_q(1) . $$ {#eq:anpr-reduction}
所以，模 $q$ 余 $a$ 的类包含无穷多个素数。
:::

::: proof
由 @eq:anch-class-sum（其中 $c_p = p^{-s}$）以及 @lem:anpr-log-l 的第 2 部分
$$ \sum_{p \equiv a \, (q)} \frac{1}{p^s} = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \sum_p \frac{\chi(p)}{p^s} = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \log L(s, \chi) + R , \qquad |R| \le \frac12 . $$

*单位特征。*这里 $L(s, \chi_0) = \zeta(s) \prod_{p \mid q} (1 - p^{-s})$ 为正，所以它的对数 @eq:anpr-log-l 是实数。函数 $(s - 1)\, \zeta(s)$ 在 $[1, 2]$ 上连续且为正，在 $s = 1$ 处取值为 1。这个有限乘积介于 $\frac{\varphi(q)}{q}$ 与 1 之间。所以 $\log L(s, \chi_0) = \log \frac{1}{s - 1} + O_q(1)$，且 $\overline{\chi_0(a)} = 1$。

*其他特征。*设 $\chi \ne \chi_0$。由 @prop:anch-l-basic，$L(s, \chi)$ 在 $\sigma > 0$ 上全纯，且在 $s > 1$ 上不为零。由假设，它在 $s = 1$ 处也不为零。所以商 $\frac{L'(s, \chi)}{L(s, \chi)}$ 在 $[1, 2]$ 上连续且有界。对 $1 \le s \le 2$，设 $G(s) = \log L(2, \chi) - \int_s^2 \frac{L'(u, \chi)}{L(u, \chi)} \, du$。则 $e^{-G(s)} L(s, \chi)$ 的导数为 0，且在 $s = 2$ 处为 1。所以 $e^{G(s)} = L(s, \chi)$。对 $1 < s \le 2$，差 $\log L(s, \chi) - G(s)$ 是取值在 $2\pi i\, \mathbb{Z}$ 中的连续函数，且在 $s = 2$ 处为 0。所以它处处为 0，从而 $\log L(s, \chi) = G(s)$ 在 $1 < s \le 2$ 上有界。这就证明了 @eq:anpr-reduction。

如果这个类只有有限多个素数，左边在 $s \to 1$ 时保持有界。但右边趋于无穷。
:::

所以狄利克雷定理是关于$\varphi(q) - 1$数的问题。欧拉乘积的$L(1, \chi)$没有因子为0。但该乘积在$s = 1$处不绝对收敛，而若干个非零因子的乘积可以趋于0。

::: check chk:anpr-reduction
1. 写出当 $n \equiv 1 \pmod 4$ 时为 1、对其他 $n$ 时为 0 的函数，用模 4 的两个特征表示。
2. 在@lem:anpr-log-l中，为何界限$\frac12$不依赖于$q$？
3. 证明 @prop:anpr-reduction 时，哪里用到了 $L(1, \chi)$ 不为零？
:::
