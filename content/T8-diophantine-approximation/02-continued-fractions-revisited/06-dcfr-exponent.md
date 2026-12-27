---
title: 无理数指数
---

对于$\xi = e$，最佳分数的误差略小于$1/q^2$。对于刘维尔数，其误差小于$1/q$的任意次幂（@def:aclo-liouville）。我们现在以$q$的幂次为尺度来衡量逼近程度。常数与对数在此尺度下消失。

::: definition def:dcfr-irrationality-exponent (无理数指数)
实数 $\xi$ 的**无理指数** $\mu(\xi)$ 是如下实数 $\nu$ 在 $[0, \infty]$ 中的最小上界：不等式 $0 < \lvert\xi - p/q\rvert < q^{-\nu}$ 有无穷多个既约解 $p/q$，且 $q \geq 1$。
:::

所以对于$\nu < \mu(\xi)$有无穷多解，对于$\nu > \mu(\xi)$有有限多解。对于$\nu = \mu(\xi)$两种情况都可能发生。

有理数满足$\mu(\xi) = 1$。设$\xi = a/b$是最简分数，且$b \geq 1$。若它不是$0$，则$\lvert\xi - p/q\rvert \geq \frac{1}{bq}$。当$\nu > 1$时，只剩有限个$q$。当$\nu < 1$时，贝祖恒等式给出无穷多个最简分数$p/q$，满足$aq - bp = 1$；当$q$足够大时，它们的误差为$\frac{1}{bq} < \frac{1}{q^{\nu}}$。由狄利克雷定理（@prop:cfr-dirichlet），无理数满足$\mu(\xi) \geq 2$。

::: pitfall pit:dcfr-exponent
不等式$\lVert q\xi\rVert < q^{-\nu}$在定义的意义下具有指数$\nu + 1$，因为$\lvert\xi - p/q\rvert = \lVert q\xi\rVert/q$。有些书籍以$\lVert q\xi\rVert$来定义指数。则典型值为$1$，代替$2$。
:::

## 由部分商得到的指数

::: theorem thm:dcfr-exponent (部分商中的指数) {lean="none: Mathlib has LiouvilleWith, but no irrationality exponent"}
设$\xi$为无理数，其部分商为$a_n$，收敛项为$p_n/q_n$。则
$$ \mu(\xi) = 2 + \limsup_{n\to\infty}\frac{\log a_{n+1}}{\log q_n} = 1 + \limsup_{n\to\infty}\frac{\log q_{n+1}}{\log q_n} . $$
:::

证明思路：为每个渐近分数指定各自的指数$\mu_n$，用准确的误差计算它，再用勒让德判别法说明其他分数都不起作用。

::: proof
取$n$足够大，使$q_n \geq 2$。由$\lvert\xi - p_n/q_n\rvert = q_n^{-\mu_n}$定义$\mu_n$。由@thm:cfr-error，误差为$\frac{1}{q_n^2S_n}$，其中$S_n = x_{n+1} + q_{n-1}/q_n$，且$a_{n+1} < S_n < a_{n+1} + 2$。所以
$$ \mu_n = 2 + \frac{\log S_n}{\log q_n}, \qquad 0 < \log S_n - \log a_{n+1} < \log\frac{a_{n+1}+2}{a_{n+1}} \leq \log3 . $$ {#eq:dcfr-local-exponent}
因为$\log q_n \to \infty$，$\limsup\mu_n = 2 + \limsup\frac{\log a_{n+1}}{\log q_n}$。称这个数为$\theta \in [2, \infty]$。我们证明$\mu(\xi) = \theta$。

设$\nu < \theta$。则有无穷多个$n$使$\mu_n > \nu$成立，且每个这样的渐近分数都满足$0 < \lvert\xi - p_n/q_n\rvert < q_n^{-\nu}$。所以$\mu(\xi) \geq \nu$，从而$\mu(\xi) \geq \theta$。

现在设$\nu > 2$是一个满足定义中存在无穷多个$p/q$的数。对于每一个$q$，都只有有限个$p$，因此$q$在这些项中是无界的。对于$q^{\nu-2} \geq 2$，误差小于$\frac{1}{2q^2}$，且由@thm:cfr-legendre-criterion可知$p/q = p_n/q_n$与$q = q_n$。对这些无穷多个$n$，有$\mu_n > \nu$，所以$\theta \geq \nu$。因此$\mu(\xi) \leq \theta$。

第二种形式使用$a_{n+1}q_n \leq q_{n+1} \leq (a_{n+1}+1)q_n$表示$n \geq 0$。因此$\frac{\log q_{n+1}}{\log q_n}$与$1 + \frac{\log a_{n+1}}{\log q_n}$的差异最多为$\frac{\log2}{\log q_n}$。
:::

所以，较大的部分商只有与其前面的分母相比才有意义。

::: example ex:dcfr-exponent-e ($e$的指数)
由@thm:dcfr-e，对$n \geq 0$有$a_{n+1} \leq n + 2$。分母至少像斐波那契数那样增长，即$q_n \geq F_{n+1}$，因此当$n$很大时，有$\log q_n \geq cn$，其中$c > 0$是常数。故$\log a_{n+1}/\log q_n \to 0$且$\mu(e) = 2$。但部分商无界，所以$k(e) = 0$。单个渐近分数的指数$\mu_n$缓慢下降（@fig:dcfr-exponents）。对于$\frac{19}{7}$、$\frac{193}{71}$和$\frac{2721}{1001}$，它们分别是$2.838$、$2.459$和$2.319$。
:::

::: figure fig:dcfr-exponents {fig=t8-dcfr-exponents width=0.95}
渐近分数的指数$\mu_n$随$\log_{10}q_n$变化：左图是$e$，右图是$\pi$。对$e$，它们趋于$2$。对$\pi$，第3章给出了上极限的一个界，2026年的一篇预印本声称该极限为$2$[@openai2026h]。该预印本未经同行评审。两个高点分别是$\frac{22}{7}$和$\frac{355}{113}$。
:::

## 每一个指数都会出现

::: corollary cor:dcfr-every-exponent (从2开始的所有指数) {lean="none: Mathlib has LiouvilleWith, but no irrationality exponent"}
每一个$\mu \in [2, \infty]$都对应一个无理数$\xi$，满足$\mu(\xi) = \mu$。
:::

::: proof
对$\mu = 2$，取黄金比或$e$。对$2 < \mu < \infty$，取$a_0 = 0$、$a_1 = 2$，然后对$n \geq 1$令$a_{n+1} = \lfloor q_n^{\mu-2}\rfloor$。这是可行的，因为$q_n$只依赖于$a_0, \dots, a_n$。有$q_n \geq 2$，所以$a_{n+1} \geq 1$且$\frac12q_n^{\mu-2} < a_{n+1} \leq q_n^{\mu-2}$。因此$\log a_{n+1}/\log q_n \to \mu - 2$，并由@thm:dcfr-exponent得$\mu(\xi) = \mu$。对$\mu = \infty$，取$a_{n+1} = q_n^n$。则两个对数的商为$n$。
:::

对于$\mu = 3$，规则是$a_{n+1} = q_n$，分数是$[0; 2, 2, 5, 27, 734, 538783, \dots]$。分母是$1, 2, 5, 27, 734, 538783, \dots$，每个分母略大于前一个分母的平方。

给定的数具有什么指数？对次数为$d$的代数数，当$d \geq 2$时，刘维尔定理给出$\mu(\xi) \leq d$（@thm:aclo-liouville）。后面各章降低这个界，第8章的罗特定理给出$\mu(\xi) = 2$。

::: check chk:dcfr-exponent
1. 设 $a_n = n^2$ 对于 $n \geq 1$。求 $\mu(\xi)$ 和 $k(\xi)$。
2. 计算 $\pi$ 的渐近分数 $\frac{355}{113}$ 的 $\mu_n$。误差为 $2.668\cdot10^{-7}$。
3. 求$\mu(\xi)$，其中$a_{n+1} = 2^{q_n}$。
:::
