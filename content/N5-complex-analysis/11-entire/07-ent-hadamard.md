---
title: 哈达玛因式分解定理
---

韦伊斯特拉斯定理中的因子$e^{g}$可以是任意无零点的整函数。对于有限阶函数，哈达玛证明了$g$是多项式，并且乘积可以取固定形式的初等因子。于是，零点确定该函数，只差有限个常数。

## 亏格

::: definition def:ent-genus (亏格)
设 $a_1, a_2, \dots$ 为非零复数，且具有 $|a_n| \to \infty$ 和有限的收敛指数。该序列的[亏格]{.idx}是满足 $\sum_n |a_n|^{-(p + 1)} < \infty$ 的最小整数 $p \ge 0$。该 $p$ 的乘积 $\prod_n E_p(z/a_n)$ 是该序列的[标准乘积]{.idx}。
:::

::: lean def:ent-genus
:::

由@thm:ent-weierstrass取所有$p_n = p$，标准乘积收敛且为整函数。若$\lambda$是收敛指数，则$p \le \lambda \le p + 1$。$\sin \pi z$除$0$外的零点亏格为$1$，$\cos \sqrt{z}$的零点亏格为$0$。

## 定理

::: theorem thm:ent-hadamard (哈达玛因式分解定理) {lean="none: the factorization theorem of Hadamard is not in Mathlib; the proof is long"}
设 $f$ 是有限阶的整函数，阶为 $\rho$，它在 $0$ 处有阶为 $m \ge 0$ 的零点，其余零点为 $a_1, a_2, \dots$，按其重数重复列出。设 $p$ 为具有 $p \le \rho < p + 1$ 的整数。则 $\sum_n |a_n|^{-(p + 1)} < \infty$，且
$$ f(z) = z^m e^{g(z)} \prod_{n} E_p \Big( \frac{z}{a_n} \Big) $$ {#eq:ent-hadamard}
其中$g$是次数不超过$p$的多项式。
:::

::: proof
设$f_0(z) = f(z)/z^m$。它是整函数，且$f_0(0) \ne 0$。在$|z| = r \ge 1$上，$|f_0| \le |f|$，所以$f_0$满足相同的界$M(r) \le e^{r^{\lambda}}$。固定$\lambda$，使$\rho < \lambda < p + 1$。由@prop:ent-zero-count，当$R$较大时$\sum |a_n|^{-(p + 1)} < \infty$，且$n(R) \le R^{\lambda}$。由@thm:ent-weierstrass取$p_n = p$，得$f_0 = e^{g} P$，其中$P = \prod E_p(z/a_n)$和$g$都是整函数。

第1步。由@prop:ent-elementary-bound的证明，得$E_p'(w)/E_p(w) = -w^p/(1 - w)$。因此在非零点处，@eq:ent-log-derivative给出
$$ \frac{f_0'}{f_0}(z) = g'(z) + \sum_n \frac{(z/a_n)^p}{z - a_n} . $$
每一项是$\frac{1}{z - a_n}$加上一个次数小于$p$的多项式。逐项求导$p$次（@cor:cif-series）：
$$ \Big( \frac{f_0'}{f_0} \Big)^{(p)}(z) = g^{(p + 1)}(z) + (-1)^p p! \sum_n \frac{1}{(z - a_n)^{p + 1}} . $$ {#eq:ent-hadamard-product}

第2步。固定$R$，使$|z| = R$上无零点，并如法@sec:ent-jensen令$\beta_a(z) = \frac{R(z - a)}{R^2 - \bar a z}$。如同@thm:ent-jensen的证明，$F = f_0 / \prod_{|a_n| < R} \beta_{a_n}$在以$R' > R$为半径、$D(0, R')$为圆心的圆盘内无零点，且在$|z| = R$上$|F| = |f_0|$。在其中写出$F = e^{H}$。对$H(Rz)$应用 Schwarz 公式（@prop:harm-schwarz-formula），当$|z| < R$时，
$$ H(z) = \frac{1}{2\pi} \int_0^{2\pi} \frac{Re^{it} + z}{Re^{it} - z} \log |f_0(Re^{it})| \, dt + i \operatorname{Im} H(0) . $$
在积分号下求导$p + 1$次（@prop:cif-integral-holomorphic）。另一侧，$H' = F'/F$等于$f_0'/f_0$减去$\beta_a'/\beta_a = \frac{1}{z - a} + \frac{\bar a}{R^2 - \bar a z}$在$|a_n| < R$上的和。代入@eq:ent-hadamard-product得
$$ \begin{aligned} g^{(p + 1)}(z) = {} & - (-1)^p p! \sum_{|a_n| > R} \frac{1}{(z - a_n)^{p + 1}} + p! \sum_{|a_n| < R} \frac{\bar a_n^{\, p + 1}}{(R^2 - \bar a_n z)^{p + 1}} \\ & + \frac{(p + 1)!}{\pi} \int_0^{2\pi} \frac{Re^{it}}{(Re^{it} - z)^{p + 2}} \log |f_0(Re^{it})| \, dt . \end{aligned} $$

第3步。固定$z$，令$R \to \infty$取极限，且$|z| = R$上无零点。取$R \ge 2|z|$。第一个和是收敛级数的尾项，因为当$|a_n| \ge 2|z|$时$|z - a_n| \ge |a_n|/2$。在第二个和中，$|R^2 - \bar a_n z| \ge R^2/2$且$|a_n| < R$，所以每一项至多为$(2/R)^{p+1}$。共有$n(R) \le R^{\lambda}$项，总和至多为$2^{p+1} R^{\lambda - p - 1} \to 0$。在积分中，该分式至多为$2^{p + 2} R^{-(p + 1)}$。记$u = \log |f_0(Re^{it})|$，$u^+ = \max(u, 0)$。则$|u| = 2u^+ - u$，$u^+$的积分至多为$2\pi R^{\lambda}$，且由@eq:ent-jensen得$-\int u \, dt \le -2\pi \log |f_0(0)|$。所以
$$ \int_0^{2\pi} |u| \, dt \le 4\pi R^{\lambda} - 2\pi \log |f_0(0)| , $$
积分项至多是常数乘以$R^{\lambda - p - 1} \to 0$。因此$g^{(p + 1)}(z) = 0$对每一个$z$成立，且$g$是次数不超过$p$的多项式。
:::

**哈达玛因式分解定理**把关于$f$的问题转化为关于其零点和多项式的问题。整数$p$至多为$\rho$，所以$g$的次数也至多为$\rho$。@exr:ent-hadamard-borel给出另一种证明，用 Borel–Carathéodory 引理代替 Schwarz 公式。

## 推论

正弦函数是第一个例子。由@prop:ent-order-examples，函数$\sin \pi z$的阶为$1$，且在整数处有单零点。这里$p = 1$，所以
$$ \sin \pi z = z e^{az + b} \prod_{n \ne 0} \Big( 1 - \frac{z}{n} \Big) e^{z/n} = z e^{az + b} \prod_{n \ge 1} \Big( 1 - \frac{z^2}{n^2} \Big) . $$
正弦函数和$z \prod (1 - z^2/n^2)$是奇函数，所以$e^{az + b}$是偶函数，且$a = 0$。当$z \to 0$时，除以$z$后，左侧趋于$\pi$，右侧趋于$e^{b}$。这是@thm:ent-sine-product的第二个证明。

对于$\cos \sqrt{z}$，阶为$\frac{1}{2}$，且$p = 0$。零点是$a_k = ((k - \frac{1}{2})\pi)^2$（$k \ge 1$），在$0$处的值为$1$，所以
$$ \cos \sqrt{z} = \prod_{k = 1}^{\infty} \Big( 1 - \frac{4z}{(2k - 1)^2 \pi^2} \Big) . $$
@fig:ent-hadamard展示了该函数及其在正实轴上的零点。在负实轴上，$\cos \sqrt{z} = \cosh \sqrt{|z|}$没有零点。

::: figure fig:ent-hadamard {fig=n5-ent-hadamard width=0.56}
函数$\cos \sqrt{x}$关于$-3 \le x \le 130$，是一个$\frac{1}{2}$阶的函数。它在正半轴上的零点为$((k - \frac{1}{2})\pi)^2$：$2.47$、$22.2$、$61.7$和$120.9$，均在此范围内。这些零点的增长速度类似于$k^2$，因此$n(r)$接近于$\sqrt{r}/\pi$，且当$s > \frac{1}{2}$时$\sum_k a_k^{-s} < \infty$恰好成立。
:::

次数为$d$的多项式$g$给出阶为整数$d$的$e^{g}$。因此，具有有限个零点的有限阶函数具有整数阶。由此可得以下结论。

::: corollary cor:ent-noninteger-order (非整数阶的函数) {lean="none: rests on thm:ent-hadamard"}
阶$\rho$为正且有限的整函数，如果有无穷多个零点，则它取遍每一个值$w \in \mathbb{C}$无穷多次。
:::

证明见@exr:ent-noninteger-proof。函数$\cos \sqrt{z}$就是一个例子。整数阶时推论不成立：$e^{z}$的阶为$1$，且不取$0$值。

没有零点的有限阶函数是$e^{g}$，其中$g$是多项式，由@eq:ent-hadamard所得（此时无乘积）。这给出了有限阶函数的皮卡小定理：非常数的有限阶整函数至多漏掉一个值。第5章的@exr:laur-little-picard给出了证明。

::: check chk:ent-hadamard
1. 将$\cos \pi z$写成@eq:ent-hadamard的形式。$m$、$p$和$g$是什么？
2. 阶为$\frac{3}{2}$的整函数没有零点。为什么这是不可能的？
3. 设$f$为整函数，阶为$1$，满足$f(0) = 1$且无零点。$f$可能是什么？
:::
