---
title: 魏尔斯特拉斯分解定理
---

设$a_1, a_2, \dots$为非零复数，且$|a_n| \to \infty$。是否存在一个整函数，它的零点恰好就是这些数？若$\sum 1/|a_n| < \infty$，则乘积$\prod (1 - z/a_n)$由@thm:ent-product-holomorphic可知是局部一致收敛的，并且它就是一个这样的函数。若$a_n = n$，则乘积在每个$z \ne 0$处都发散：它的因子在$z = -x < 0$时为正，并且$\sum x/n = \infty$。正弦乘积通过把$n$与$-n$配对而避免了这一问题。魏尔斯特拉斯找到了一种对每个序列都有效的方法。

## 基本因子

思路是给$1 - w$乘以一个指数项，使它的对数的前几项被抵消。由于$|w| < 1$时有$\operatorname{Log}(1 - w) = -w - \frac{w^2}{2} - \cdots$，因子$(1 - w) e^{w + w^2/2 + \cdots + w^p/p}$展开为$e$的幂级数时，从$w^{p + 1}$项开始。

::: definition def:ent-elementary-factor (基本因子)
**基本因子**是下面这些整函数
$$ E_0(w) = 1 - w , \qquad E_p(w) = (1 - w) \exp \Big( w + \frac{w^2}{2} + \cdots + \frac{w^p}{p} \Big) \quad (p \ge 1) . $$
:::

::: lean def:ent-elementary-factor
:::

每个$E_p$只有一个零点，位于$w = 1$，而且是单零点。在$w = 0$附近，$E_p(w)$与$1$相差一个$p + 1$阶的小量，并且在整个闭圆盘上都有界。

::: proposition prop:ent-elementary-bound (关于初等因子的上界) {lean="none: needs the signs of the Taylor coefficients of an elementary factor; the proof is long"}
对于$p \ge 0$和$|w| \le 1$，
$$ |1 - E_p(w)| \le |w|^{p + 1} . $$ {#eq:ent-elementary-bound}
:::

::: proof
对于$p = 0$成立等式。设$p \ge 1$和$q(w) = w + \cdots + w^p/p$。则$q'(w) = 1 + w + \cdots + w^{p-1}$和$(1 - w) q'(w) = 1 - w^p$，所以
$$ E_p'(w) = -e^{q(w)} + (1 - w) q'(w) e^{q(w)} = -w^p e^{q(w)} . $$
$e^{q(w)}$的幂级数系数非负，因为$q$的系数为正。因此$-E_p'(w) = \sum_{k \ge p} c_k w^k$包含所有$c_k \ge 0$。从$0$积分：得到$1 - E_p(w) = \sum_{k \ge p} \frac{c_k}{k + 1} w^{k + 1} = \sum_{j \ge p + 1} b_j w^j$并包含所有$b_j \ge 0$。在$w = 1$时得到$\sum_j b_j = 1 - E_p(1) = 1$。因此对于$|w| \le 1$，
$$ |1 - E_p(w)| \le \sum_{j \ge p + 1} b_j |w|^{j} \le |w|^{p + 1} \sum_{j} b_j = |w|^{p + 1} . $$
:::

@fig:ent-elementary 比较了三个第一因子在实数区间 $[-1, 1]$ 上的情况。在接近 $0$ 时，指数的每一项多获得一个 $|w|$ 的幂。

::: figure fig:ent-elementary {fig=n5-ent-elementary width=0.55}
$|1 - E_p(x)|$在对数尺度上的值（实线），对应$p = 0$、$1$和$2$以及$-1 \le x \le 1$，其边界为$|x|^{p+1}$的@eq:ent-elementary-bound（虚线）。在$x = 1/2$处，值为$0.5$、$0.176$和$0.066$，低于边界$0.5$、$0.25$和$0.125$。在$x = 1$处，所有值和边界均为$1$。
:::

## 具有给定零点的整函数

::: theorem thm:ent-weierstrass (魏尔斯特拉斯分解定理) {lean="none: rests on prop:ent-elementary-bound"}
1. 设$a_1, a_2, \dots$为非零复数，满足$|a_n| \to \infty$，其中一个数可重复出现，且设$m \ge 0$。设$p_1, p_2, \dots$为整数$p_n \ge 0$，其中
$$ \sum_{n} \Big( \frac{r}{|a_n|} \Big)^{p_n + 1} < \infty \qquad \text{for every } r > 0 . $$ {#eq:ent-weierstrass-condition}
那么
$$ P(z) = z^m \prod_{n=1}^{\infty} E_{p_n} \Big( \frac{z}{a_n} \Big) $$ {#eq:ent-weierstrass-product}
它在$\mathbb{C}$上局部一致收敛。它是一个整函数，在$0$处有$m$阶零点，在点$a_n$处的零点重数等于它出现的次数。取$p_n = n - 1$时，对每个这样的序列都有@eq:ent-weierstrass-condition成立。
2. 设$f \ne 0$为整函数，在$0$处有$m \ge 0$阶零点，其余零点为$a_n$，并按重数重复列出。则$f = e^{g} P$，其中$g$是整函数，$P$是第 1 部分中的乘积。
:::

::: proof
1. 固定$r > 0$。除有限多个$n$外，都有$|a_n| \ge r$，此时在$|z| \le r$上$|z/a_n| \le 1$。对这些$n$，由@prop:ent-elementary-bound得在$|z| \le r$上$|1 - E_{p_n}(z/a_n)| \le (r/|a_n|)^{p_n + 1}$。其余有限多个因子在圆盘上有界。因此@eq:ent-weierstrass-condition给出$\sum_n \sup_{|z| \le r} |1 - E_{p_n}(z/a_n)| < \infty$，并且对每个$r$，@thm:ent-product-holomorphic在$D(0, r)$上适用。因子$E_{p_n}(z/a_n)$恰有一个简单零点，位于$a_n$，所以@thm:ent-product-holomorphic的第 2 部分给出了零点及其阶数。对$p_n = n - 1$，除有限多个$n$外都有$|a_n| \ge 2r$，而对它们$(r/|a_n|)^{n} \le 2^{-n}$。

2. 函数$f/P$在$\mathbb{C}$上全纯，但在$P$的零点处除外。在每个零点处，$f$与$P$的阶相同，所以由@prop:cif-factor可知，该商有可去奇点，且在该点取非零值。所以$f/P$是没有零点的整函数。由@cor:cint-log-simply-connected知，它在$\mathbb{C}$上有对数$g$：$f/P = e^{g}$。
:::

**魏尔斯特拉斯乘积定理**这个名称也用来指@thm:ent-weierstrass。第 2 部分中的因子$e^{g}$一般不是唯一的：乘积依赖于$p_n$的选取，改变$p_n$会改变$g$。第@sec:ent-hadamard节的哈达玛定理为有限增长函数作出了标准选取。

有两种常见情况。若$\sum 1/|a_n| < \infty$，则取$p_n = 0$即可，且$P(z) = z^m \prod (1 - z/a_n)$。若$\sum 1/|a_n|^{2} < \infty$，则取$p_n = 1$即可，且
$$ P(z) = z^m \prod_{n=1}^{\infty} \Big( 1 - \frac{z}{a_n} \Big) e^{z/a_n} . $$
对于$a_n = n$和$a_n = -n$，这给出$z \prod_{n \ne 0} (1 - z/n) e^{z/n}$。$n$和$-n$的因子相乘得$1 - z^2/n^2$，所以这个乘积是$\sin(\pi z)/\pi$。

对于这些点$a_n = -n$，且没有其他零点，取$p_n = 1$可得
$$ G(z) = z \prod_{n=1}^{\infty} \Big( 1 + \frac{z}{n} \Big) e^{-z/n} , $$
这是一个整函数，在$0, -1, -2, \dots$处有单零点。第 12 章说明$1/\Gamma(z) = e^{\gamma z} G(z)$，其中$\gamma$是欧拉常数。对于缓慢的序列$a_n = \log(n + 1)$，没有常数$p$能成立，因为对每个$k$，都有$\sum (\log n)^{-k} = \infty$。取$p_n = n - 1$仍然可行（@exr:ent-weierstrass-proof）。

::: check chk:ent-weierstrass
1. 写出$E_1(w)$和$E_2(w)$，并验证$0$附近有$E_1(w) = 1 - \frac{w^2}{2} + \cdots$。
2. 取哪个$p$能使$\prod E_p(z/a_n)$在$a_n = n^{2/3}$时收敛？
3. 设$f$是整函数且没有零点。@thm:ent-weierstrass的第 2 部分对$f$说了什么？
:::
