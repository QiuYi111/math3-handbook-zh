---
title: 练习
---

::: exercise exr:drot-quadratic {level=1}
不用本章的工具，直接对二次无理数$\alpha$证明罗特定理：证明对所有分数都有$\lvert\alpha - p/q\rvert > c/q^2$，其中$c > 0$依赖于$\alpha$。
:::

::: exercise exr:drot-index-example {level=1}
计算$(x - 1)^2(y - 1)$在$(1, 1)$处关于$d = (2, 1)$、$d = (1, 1)$和$d = (3, 3)$的指数。
:::

::: exercise exr:drot-three-power {level=1}
证明$\xi = \sum_{k\geq0}2^{-3^k}$是超越数，并且它不是刘维尔数。
:::

::: exercise exr:drot-epsilon-zero {level=1}
证明当$\varepsilon = 0$时，对每个代数无理数$\alpha$，@thm:drot-roth都不成立。
:::

::: exercise exr:drot-thue-equation {level=2}
证明$x^4 - 2y^4 = x + y$在整数范围内仅有有限多个解。
:::

::: exercise exr:drot-almost-all {level=2}
用第11章的辛钦定理证明：对几乎每个实数$\alpha$，不等式$\lvert\alpha - p/q\rvert < 1/(q^2\log q)$在$q \geq 2$时有无穷多个解，而$\lvert\alpha - p/q\rvert < 1/(q^2(\log q)^{1+\varepsilon})$对每个$\varepsilon > 0$都只有有限多个解。
:::

::: exercise exr:drot-count-one {level=2 lean=true}
直接证明$m = 1$时的@lem:drot-counting：对$d \geq 1$和$0 \leq \varepsilon \leq \frac12$，至多有$e^{-2\varepsilon^2}(d + 1)$个满足$0 \leq i \leq d$的整数$i$满足$i \leq (\frac12 - \varepsilon)d$。然后在Lean中证明它。

```lean
import Mathlib.Analysis.SpecialFunctions.Exp

example (d : ℕ) (hd : 1 ≤ d) (ε : ℝ) (h0 : 0 ≤ ε) (h1 : ε ≤ 1 / 2) :
    (((Finset.range (d + 1)).filter (fun i : ℕ => (i : ℝ) ≤ (1 / 2 - ε) * d)).card : ℝ)
      ≤ Real.exp (-2 * ε ^ 2) * (d + 1) := by
  sorry
```
:::

::: exercise exr:drot-chebyshev {level=2}
用切比雪夫不等式证明一个较弱的计数引理：对$\varepsilon > 0$，方框中满足$\sum_h i_h/d_h \leq m(\frac12 - \varepsilon)$的点的比例至多为$1/(4\varepsilon^2m)$。这对罗特定理的证明够用吗？
:::

::: exercise exr:drot-expansion {level=2}
设$P \in \mathbb{Z}[x_1, \dots, x_m]$在$x_h$中的次数至多为$d_h$，并设$r = (p_1/q_1, \dots, p_m/q_m)$。证明对每个$J$，$q_1^{d_1}\cdots q_m^{d_m}\partial_JP(r)$都是整数，并且$\lvert\partial_JP(r)\rvert \leq 2^{d_1+\dots+d_m}H(P)\prod_h\max(1, \lvert r_h\rvert)^{d_h}$。
:::

::: exercise exr:drot-derivative-index {level=2}
证明@prop:drot-index-rules中的规则3可以是严格不等式，例如$P = x^2 + y$在$(0, 0)$和$d = (2, 2)$处。证明在一元情形下，当零点的阶至少为$j$时，规则3是等式。
:::

::: exercise exr:drot-wronskian-three {level=2}
找出使$x$、$y$和$xy$在$\mathbb{Q}[x, y]$中的广义朗斯基行列式非零的多重指标。证明$x + y$、$x - y$和$x$的所有广义朗斯基行列式都是$0$。
:::

::: exercise exr:drot-char-p {level=2}
证明@lem:drot-wronskian在特征为$p > 0$的域上不成立。
:::

::: exercise exr:drot-lemma-one {level=2}
对于$m = 1$，证明罗特引理就是这种形式的高斯引理：若$(qx - p)^k$整除$P \in \mathbb{Z}[x]$，$P \neq 0$，且$\gcd(p, q) = 1$，则$q^k \leq H(P)$。证明$P = (qx - p)^k$与$0 \leq p \leq q$满足$q^k \leq H(P) \leq (2q)^k$，所以这个界在相差因子$2^k$以内是最优的。
:::

::: exercise exr:drot-ten-power {level=2}
用罗特定理证明$\sum_{k\geq1}10^{-\lfloor2.5^k\rfloor}$是超越数。为何罗特定理不足以处理$\sum_k10^{-\lfloor1.5^k\rfloor}$？
:::

::: exercise exr:drot-tower {level=3}
设$\alpha$是代数无理数，其收敛分数为$p_n/q_n$。证明对每个$\varepsilon > 0$，当$n$充分大时都有$\log\log q_n \leq \varepsilon n$。
:::

::: exercise exr:drot-decreasing-degrees {level=3}
证明当去掉假设2时，@thm:drot-roth-lemma对$m = 2$不成立：取$d_1 = d_2 = d$和$P = (x_1 - x_2)^d$，其他所有假设对分母$q$很大的分数$p/q$都可以成立，而指数为$1$。
:::

::: exercise exr:drot-window {level=4}
设$\alpha$是次数为$n \geq 2$的代数数，且$0 < \varepsilon \leq 1$。证明当$Q$相对于$\alpha$和$\varepsilon$足够大时，@eq:drot-roth在$Q \leq q \leq Q^k$且有最简形式的条件下至多有$1 + \log k/\log(1 + \varepsilon/2)$个解。然后设$\alpha$为代数整数。利用8.7节的证明，证明所有$q$充分大的解都落在至多$m - 1$个区间$[Q, Q^{2/\omega}]$中。
:::

::: exercise exr:drot-cube-root-compute {level=2 compute=true}
用8.9节的方法计算$\sqrt[3]2$的前$40$个部分商，前三个手算，其余用计算机算。然后由这些部分商，用@thm:dcfr-exponent求出相应收敛分数的指数，并与@fig:drot-convergents比较。
:::
