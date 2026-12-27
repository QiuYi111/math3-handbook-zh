---
title: 答案与解法
---

## 自我检测

::: answer chk:cps-series
1. 是的，因为$|(1 + i)/2| = 1/\sqrt2 < 1$。和是$1/(1 - (1 + i)/2) = 1 + i$。
2. 对于$|z| \le 1$，各项满足$|z^n/(n^3 + |z|)| \le 1/n^3$，且$\sum 1/n^3$收敛。M 判别法适用。
3. 在$|z| \le r$上，各项至多为$M_n = (2r)^n$，且$\sum M_n$当且仅当$r < 1/2$时收敛。因此 M 判别法适用于$r < 1/2$的圆盘。
:::

::: answer chk:cps-disc
1. 这里 $|a_n|^{1/n} = 5/(n^2 + 1)^{1/n} \to 5$，所以半径是 $1/5$。
2. 令$w = z^2$后，当$|w| < 2$时收敛，当$|w| > 2$时发散，因此半径为$\sqrt2$。
3. 是的，由@ex:cps-boundary可知，因为$-i \ne 1$。
:::

::: answer chk:cps-holomorphic
1. 利用@thm:cps-holomorphic对$\sum z^n = 1/(1 - z)$求导：和为$1/(1 - z)^2$。
2. 逐项求二阶导数得 $f''(z) = \sum_{n \ge 1} z^{2n-2}/(2n - 2)! = \sum_{m \ge 0} z^{2m}/(2m)! = f(z)$。
3. 由@prop:cps-coefficients，$a_5 = f^{(5)}(0)/5!$，所以$f^{(5)}(0) = 5! \cdot 2^{-5} = 120/32$。
:::

::: answer chk:cps-exponential
1. $e^2 (\cos \frac{\pi}{3} + i \sin \frac{\pi}{3}) = 3.695 + 6.399 i$.
2. 我们需要$e^x = 2$和$e^{iy} = -1$，所以对整数$k$有$z = \ln 2 + i(2k + 1)\pi$。
3. 当$\operatorname{Im} z \ge 0$时，$|e^{iz}| = e^{\operatorname{Re}(iz)} = e^{-\operatorname{Im} z} \le 1$。
:::

::: answer chk:cps-trigonometric
1. $\cos i = (e^{-1} + e)/2 = \cosh 1 = 1.543$。由@eq:cps-addition，$\sin(\pi/2 + i) = \cos i = 1.543$。
2. 系数是实数，且共轭是连续的。
3. 令$w = e^{iz}$，则$w + 1/w = 6$，故$w = 3 \pm 2\sqrt2$，$z = 2\pi k \pm 1.763 i$。
:::

::: answer chk:cps-logarithm
1. $\operatorname{Log}(-3i) = \ln 3 - i\pi/2 = 1.099 - 1.571 i$ 和 $\operatorname{Log}(\sqrt3 + i) = \ln 2 + i\pi/6 = 0.693 + 0.524 i$。
2. 由@eq:cps-all-logs，对整数$k$有$w = \frac12 \ln 2 + i(\pi/4 + 2\pi k)$。
3. 分支$\ln|z| + i \arg_{\pi/2} z$（辐角在$(\pi/2, 5\pi/2)$中）在$-1$处的值为$i\pi$。
:::

::: answer chk:cps-powers
1. $2^i = e^{i \ln 2} = 0.769 + 0.639 i$。$1^{1/4}$的值为$1$、$i$、$-1$和$-i$。
2. $|z^a| = e^{\operatorname{Re}(a \operatorname{Log} z)}$ 和 $\operatorname{Re}(a \operatorname{Log} z) = \operatorname{Re} a \ln|z| - \operatorname{Im} a \operatorname{Arg} z$。
3. $\binom{i}{0} = 1$、$\binom{i}{1} = i$和$\binom{i}{2} = i(i - 1)/2 = -(1 + i)/2$。所以$(1 + z)^i = 1 + iz - \frac{1 + i}{2} z^2 + \cdots$。
:::

::: answer chk:cps-analytic
1. $\frac{1}{1 - z} = \sum_{k \ge 0} \frac{(z - i)^k}{(1 - i)^{k+1}}$，半径为$|1 - i| = \sqrt2$。
2. $b_k = \sum_{n \ge k} \binom{n}{k} \frac{b^{n-k}}{n!} = \frac{1}{k!} \sum_{n \ge k} \frac{b^{n-k}}{(n - k)!} = \frac{e^b}{k!}$，所以 $e^z = e^b \sum_k (z - b)^k/k!$ 对所有 $z$ 成立。
3. 是的，由@prop:cps-analytic-operations，因为$1 + z^2$是仅以$\pm i$为零点的多项式。
:::

## 练习题

::: solution exr:cps-radii
1. $|a_n|^{1/n} = \sqrt2 / n^{1/n} \to \sqrt2$，所以半径是 $1/\sqrt2$。
2. $|a_n/a_{n+1}| = (n + 1)^{n+1} n! / ((n + 1)! \, n^n) = (1 + 1/n)^n \to e$，所以半径是 $e$（@prop:ps-ratio-radius）。
3. $z^{3n}$的系数是$2^n$，其他系数都是$0$。所以$\limsup |a_m|^{1/m} = \lim 2^{n/(3n)} = 2^{1/3}$，半径是$2^{-1/3}$。
4. $2^n - 1 \le |2^n + i^n| \le 2^n + 1$，所以 $|a_n|^{1/n} \to 1/2$，半径是 $2$。
:::

::: solution exr:cps-values
1. $e^{-1 + 3\pi i/4} = e^{-1}(-1 + i)/\sqrt2 = -0.260 + 0.260 i$. 由@thm:cps-exp-add，$e^{i\pi/2} e^{-i\pi/6} = e^{i\pi/3} = \frac12 + \frac{\sqrt3}{2} i = 0.500 + 0.866 i$。
2. $\sin i = (e^{-1} - e)/(2i) = i \sinh 1 = 1.175 i$. $\cos(\pi + i) = -\cos i = -\cosh 1 = -1.543$. $\sin(\frac{\pi}{2} + i \ln 2) = \cos(i \ln 2) = \cosh(\ln 2) = (2 + \frac12)/2 = 1.250$.
3. $\operatorname{Log}(1 - i) = \frac12 \ln 2 - i\pi/4 = 0.347 - 0.785 i$. $\operatorname{Log}(-3 - 4i) = \ln 5 + i(\arctan \frac43 - \pi) = 1.609 - 2.214 i$.
:::

::: solution exr:cps-all-values
1. $i^i$的值为$e^{i \cdot i(\pi/2 + 2\pi k)} = e^{-\pi/2 - 2\pi k}$，均为正实数。
2. 当$k = 0, 1, 2$时，值为$e^{\frac13 (i\pi + 2\pi i k)}$：主值$e^{i\pi/3} = \frac12 + \frac{\sqrt3}{2} i$，然后是$e^{i\pi} = -1$和$e^{5i\pi/3} = \frac12 - \frac{\sqrt3}{2} i$。
3. $1 + i$的对数为$\frac12 \ln 2 + i(\pi/4 + 2\pi k)$。乘以$1 + i$后，得到实部$\frac12 \ln 2 - \pi/4 - 2\pi k$和虚部$\frac12 \ln 2 + \pi/4 + 2\pi k$。因此，这些值是$\sqrt2 \, e^{-\pi/4 - 2\pi k} e^{i(\frac12 \ln 2 + \pi/4)}$，全部落在同一条射线上。主值（$k = 0$）为$0.274 + 0.584 i$。
:::

::: solution exr:cps-modulus-exp
1. 令$z = x + iy$，则@prop:cps-euler-formula给出$e^z = e^x(\cos y + i \sin y)$。因此$|e^z| = e^x$，且$\overline{e^z} = e^x (\cos y - i \sin y) = e^{x - iy} = e^{\bar z}$。
2. $|e^z| = e^{\operatorname{Re} z} \le e^{|z|}$，因为 $\operatorname{Re} z \le |z|$ 且实指数函数是递增的。当且仅当 $\operatorname{Re} z = |z|$ 时取等号，即当 $z$ 为实数且 $z \ge 0$。
3. $|e^{iz}| = e^{-\operatorname{Im} z} > 1$ 当且仅当 $\operatorname{Im} z < 0$。接下来是 $|e^{z^2}| = e^{x^2 - y^2}$，即 $1$ 当且仅当 $|x| = |y|$，在两条对角线上。
:::

::: solution exr:cps-cos-zeros
1. 由@eq:cps-addition，得$\cos z = \sin(\frac{\pi}{2} - z)$。由@prop:cps-trig-zeros可知，$\sin$的零点是$k\pi$，因此$\cos z = 0$当且仅当$\frac{\pi}{2} - z = k\pi$，即在进行变换$k \to -k$后为$z = \frac{\pi}{2} + k\pi$。
2. 由@eq:cps-addition，$\cos(x + iy) = \cos x \cosh y - i \sin x \sinh y$。所以$|\cos(x + iy)|^2 = \cos^2 x \cosh^2 y + \sin^2 x \sinh^2 y = \cos^2 x (1 + \sinh^2 y) + \sin^2 x \sinh^2 y = \cos^2 x + \sinh^2 y$。
3. 令$w = e^{iz}$，则方程变为$w + 1/w = -4$，所以$w = -2 \pm \sqrt3$。这两个值都是负数，并且满足$\operatorname{Log} w = \ln(2 \mp \sqrt3) + i\pi$。因为$\ln(2 - \sqrt3) = -\ln(2 + \sqrt3)$，所以解为$z = \pi + 2\pi k \pm i \ln(2 + \sqrt3) = \pi + 2\pi k \pm 1.317 i$。
:::

::: solution exr:cps-log-series
1. 这些系数的模分别为$1/n$和$n^{1/n} \to 1$，所以收敛半径为$1$。各项为$-(-z)^n/n$。由@ex:cps-boundary可知，$\sum w^n/n$在$|w| = 1$处收敛，也在$w \ne 1$处收敛，所以该级数在$|z| = 1$处收敛，也在$z \ne -1$处收敛。在$z = -1$处，该级数为$-\sum 1/n$，是发散的。
2. 由@prop:cps-log-series，得$\operatorname{Log}(1 + z) - \operatorname{Log}(1 - z) = \sum (-1)^{n-1} z^n/n + \sum z^n/n = 2 \sum_k z^{2k+1}/(2k + 1)$。数$1 \pm z$的实部为正，因此它们的主辐角位于$(-\pi/2, \pi/2)$。两个对数之差是$(1 + z)/(1 - z)$的对数，其虚部在$(-\pi, \pi)$内，故为此主对数。
3. 取$z = 1/3$，得$(1 + z)/(1 - z) = 2$，所以$\ln 2 = 2 \sum_k 3^{-(2k+1)}/(2k + 1)$。用五项计算得$0.6931460$，误差为$1.1 \times 10^{-6}$。用六项计算得$0.6931471$，误差为$1.1 \times 10^{-7}$，因此可以确定六位小数：$\ln 2 = 0.693147$。
:::

::: solution exr:cps-pythagoras
1. 由@thm:cauchy-product可知，$\cos^2 z$中$z^{2m}$的系数是
$$ \sum_{k + l = m} \frac{(-1)^{k+l}}{(2k)! \, (2l)!} = \frac{(-1)^m}{(2m)!} \sum_{k} \binom{2m}{2k} , $$
在$\sin^2 z$中它是
$$ \sum_{k + l = m - 1} \frac{(-1)^{k+l}}{(2k + 1)! \, (2l + 1)!} = \frac{(-1)^{m-1}}{(2m)!} \sum_{k} \binom{2m}{2k + 1} . $$
两者之和为$\frac{(-1)^m}{(2m)!} \sum_j (-1)^j \binom{2m}{j}$，正如前面所述。两个平方的奇数项系数都是$0$。
2. 当$m \ge 1$时，和$\sum_j (-1)^j \binom{2m}{j} = (1 - 1)^{2m}$等于$0$。常数项是$1$，因此由系数的唯一性可知$\cos^2 z + \sin^2 z = 1$。
3. 由@eq:cps-sin-cos-exp，
$$ \cos^2 z + \sin^2 z = \frac{e^{2iz} + 2 + e^{-2iz}}{4} - \frac{e^{2iz} - 2 + e^{-2iz}}{4} = 1 . $$
:::

::: solution exr:cps-sqrt-continuity
1. 在割平面中，$\sqrt z = e^{\frac12 \operatorname{Log} z}$是连续的，因为$\operatorname{Log}$在那里是连续的。在$0$处，我们有$|\sqrt z - \sqrt 0| = \sqrt{|z|} \to 0$。
2. 设 $r > 0$。则 $\sqrt{-r} = i\sqrt r$。点 $z_n = -r - i/n$ 趋于 $-r$，且 $\operatorname{Arg} z_n \to -\pi$，所以 $\sqrt{z_n} = \sqrt{|z_n|} \, e^{i \operatorname{Arg}(z_n)/2} \to -i \sqrt r \ne \sqrt{-r}$。
3. 对于割平面内的$h$，当$h \to 0$时，$|(\sqrt h - \sqrt 0)/h| = 1/\sqrt{|h|} \to \infty$。所以差商没有极限。
:::

::: solution exr:cps-exp-compute
`examples/N5/series`包提供了以下数值。相对误差以Go库函数`cmplx.Exp`为基准进行测量。

| $z$ | 折半次数 | 项数 | 上界 | 误差 |
| --- | --- | --- | --- | --- |
| $10i$ | 5 | 13 | $4.2 \times 10^{-13}$ | $3.0 \times 10^{-15}$ |
| $100i$ | 8 | 14 | $3.6 \times 10^{-12}$ | $1.1 \times 10^{-14}$ |
| $1000i$ | 11 | 15 | $3.0 \times 10^{-11}$ | $1.1 \times 10^{-13}$ |
| $20 + 20i$ | 6 | 14 | $8.9 \times 10^{-13}$ | $6.4 \times 10^{-15}$ |
| $-30$ | 6 | 14 | $8.9 \times 10^{-13}$ | $9.4 \times 10^{-16}$ |

1. 该上界在每种情况下都成立，并且约为真实误差的$100$倍。$1000i$的值为$0.562379076290622 + 0.826879540531934 i$。
2. 普通级数对$z = 30i$给出$0.154354 - 0.988034 i$，相对误差为$10^{-4}$。对$z = 100i$，普通级数给出$1.2 \times 10^{26}$；对$z = -30$，普通级数给出$6.1 \times 10^{-6}$，而这两个真实值的模分别为$1$和$9.36 \times 10^{-14}$。最大项的绝对值约为$e^{|z|}/\sqrt{2\pi |z|}$，大小为$2^{-53}$倍的舍入误差不会相互抵消。
3. 循环在第一次出现满足$|z|/2^k \le 1/2$的$k$时停止，因此当$|z| > 1/2$时$2|z| \le 2^k < 4|z|$成立。每次平方都会使相对误差加倍，因为$(1 + \varepsilon)^2 \approx 1 + 2\varepsilon$。所以总和的相对误差约被放大$2^k$倍，该倍数介于$2|z|$和$4|z|$之间。没有哪种方法能明显更好：把$z$舍入到相对误差$\delta$，会使$e^z$产生相对变化$|z| \delta$。
:::

::: solution exr:cps-lean
该引理`Function.Periodic.int_mul`将周期$c$转化为整数$n$的周期$n c$。

```lean
import Mathlib

example : Function.Periodic Complex.exp (2 * Real.pi * Complex.I) :=
  Complex.exp_periodic

example (n : ℤ) (z : ℂ) :
    Complex.exp (z + n * (2 * Real.pi * Complex.I)) = Complex.exp z :=
  (Complex.exp_periodic.int_mul n) z

example (z : ℂ) : Complex.exp z = 1 ↔ ∃ n : ℤ, z = n * (2 * Real.pi * Complex.I) :=
  Complex.exp_eq_one_iff

#check @Complex.log_exp
```

`Complex.exp_eq_one_iff`的陈述是@thm:cps-exp-periodic的第二个命题。引理`Complex.log_exp`说明$\log(e^x) = x$当$-\pi < \operatorname{Im} x \le \pi$时成立，即在@prop:cps-exp-strip的条带内成立。
:::

::: solution exr:cps-holomorphic-recentering
1. 设 $|h| \le \rho/2$。则$|f(b + h) - b_0 - b_1 h| = \left| \sum_{k \ge 2} b_k h^k \right| \le C |h|^2$，其中$C = \sum_{k \ge 2} |b_k| (\rho/2)^{k-2}$。这个和是有限的，因为关于$b$的级数在距离$\rho/2 < \rho$处绝对收敛。
2. 对于$0 < |h| \le \rho/2$，第一部分得到$\left| \frac{f(b + h) - f(b)}{h} - b_1 \right| \le C|h|$，它趋近于$0$。所以$f'(b) = b_1$。
3. 在公式@eq:cps-recentering中令$k = 1$，得到$b_1 = \sum_n n a_n (b - c)^{n-1}$。由第2部分，这就是在$z = b$处的@eq:cps-derived。该证明只用到二重级数，没有用到@thm:cps-holomorphic。
:::

::: solution exr:cps-periods-subgroup
1. 若$w \in P$，取$z = 0$，则$e^w = 1$。反过来，$e^w = 1$由@thm:cps-exp-add可得$e^{z + w} = e^z e^w = e^z$。若$e^{w_1} = e^{w_2} = 1$，则$e^{w_1 + w_2} = 1$且$e^{-w_1} = 1/e^{w_1} = 1$，所以$P$是子群。
2. 对于$|w| \le 1/2$，
$$ |e^w - 1 - w| \le \sum_{n \ge 2} \frac{|w|^n}{n!} \le |w| \sum_{n \ge 2} \frac{2^{1-n}}{n!} = 2|w| (e^{1/2} - \tfrac32) \le 0.3 |w| , $$
所以 $|e^w - 1| \ge 0.7 |w| \ge |w|/2$。所以 $e^w \ne 1$对于 $0 < |w| \le 1/2$。
3. 由$e^w = 1$得$e^{\operatorname{Re} w} = |e^w| = 1$，所以$\operatorname{Re} w = 0$。设$G \subseteq i\mathbb{R}$是这样的子群，满足$G \ne \{0\}$。设$t$为所有满足$is \in G$的$s > 0$的下确界。则$t \ge 1/2$。假如$t$不在$G$中，那么存在$is_1, is_2 \in G$满足$t < s_1 < s_2 < t + 1/2$，而$i(s_2 - s_1) \in G$就是$D(0, 1/2)$中除$0$以外的另一个点。所以$it \in G$。对$is \in G$，写成$s = mt + r$，其中$m \in \mathbb{Z}$且$0 \le r < t$。则$ir = is - m \cdot it \in G$，所以由$t$的选取得$r = 0$。因此$G = it\mathbb{Z}$。对$G = P$，由@prop:cps-euler-formula可知，$e^{is} = 1$成立当且仅当$\cos s = 1$且$\sin s = 0$。满足条件的最小$s > 0$是$2\pi$（@prop:elem-periodic），所以$t = 2\pi$。
:::

::: solution exr:cps-no-sqrt
1. $h$是连续函数的乘积，所以$h(t)^2 = g(e^{it})^2 e^{-it} = e^{it} e^{-it} = 1$，从而$h(t) = \pm 1$。
2. $[0, 2\pi]$是连通的，$h$连续，且取值在集合$\{1, -1\}$中，所以$h$是常数（@prop:mcon-constant）。但$h(2\pi) = g(1) e^{-i\pi} = -g(1) = -h(0)$，且$h(0) \ne 0$。这导致矛盾。
3. 如果$L$是某个对数的分支，则$e^{L/2}$连续且$(e^{L/2})^2 = e^{L} = z$。包含单位圆的开集上的一个分支会给出单位圆上的连续平方根，而这与第2部分相矛盾。
:::

::: solution exr:cps-recentering-radius
1. $\frac{1}{1 - z} = \frac{1}{(1 - b) - (z - b)} = \sum_{k \ge 0} \frac{(z - b)^k}{(1 - b)^{k+1}}$ 对于 $|z - b| < |1 - b|$，半径由根值判别法得到为 $|1 - b|$。由于 $|1 - b| \ge 1 - |b|$，当且仅当 $b$ 是非负实数时取等号，因此承诺的半径恰好在 $b \in [0, 1)$ 时为真实半径。
2. 级数的收敛半径为$1$，因为它的系数是$0$和$1$。对于$n \ge m$，我们有$\eta^{2^n} = 1$，所以$f(t\eta) = \sum_{n < m} (t\eta)^{2^n} + \sum_{n \ge m} t^{2^n}$。第一个和式被$m$所限制，第二个和式当$t \to 1$时趋于$\infty$。现在令$g$为关于$b = r\eta$的$f$的级数之和，假设其收敛半径为$\rho > 1 - r$。由@thm:cps-recentering可知，$g = f$在$|z - b| < 1 - r$上成立，其中包含点$t\eta$（当$r \le t < 1$时）。点$\eta$位于圆盘$|z - b| < \rho$内，因此$f(t\eta) = g(t\eta) \to g(\eta)$，矛盾。
3. @ex:cps-log-analytic的级数$F$的系数为$(-1)^{n-1}/(n c^n)$，所以其收敛半径为$|c|$。当$\operatorname{Re} c < 0$时，从$c$到割线的距离是$|\operatorname{Im} c| < |c|$，且$F$的圆盘穿过割线。和$F$是连续的，而$\operatorname{Log}$跨过割线时发生跳跃，所以在割线另一侧$F \ne \operatorname{Log}$。在那里，$F$是分支$\operatorname{Log} + 2\pi i$；当$c = -1 + \frac{i}{10}$和$z = -1 - \frac{i}{10}$时，它给出$0.005 + 3.241 i$。
:::

::: solution exr:cps-fejer
1. 令$W_k = \sum_{j=1}^{k} w^j$，于是$|W_k| = |w(1 - w^k)/(1 - w)| \le 2/|1 - w|$。分部求和得到
$$ \sum_{k=1}^{p} \frac{w^k}{k} = \frac{W_p}{p} + \sum_{k=1}^{p-1} W_k \left( \frac1k - \frac{1}{k + 1} \right) , $$
所以模至多为$\frac{2}{|1 - w|} \left( \frac1p + 1 - \frac1p \right) = \frac{2}{|1 - w|}$。
2. $V_n(w) = \sum_{k=1}^{n} w^k/k - \sum_{k=1}^{n} w^{n+k}/k$。对$p \le n$，部分和为$\sum_{k \le p} w^k/k$，由第1部分可知其模至多为$\min(H_n, 2/|1 - w|)$。对$p = n + q$且$1 \le q \le n$的情形，部分和为$L_n(w) - w^n \sum_{k \le q} w^k/k$，其模至多为$\min(2H_n, 4/|1 - w|)$。
3. 每个系数的模不超过$\varepsilon_j/k \le 1$，因此收敛半径至少为$1$。$z^{m_j + 1}$的系数是$\varepsilon_j e^{-i\alpha_j}$，其模为$1/j^2$，且$(1/j^2)^{1/(m_j + 1)} \to 1$。所以半径为$1$。设$|z| = 1$和$w_j = z e^{-i\alpha_j}$。由第2部分，部分和的每个完整块或部分块$j$的模都不超过$4\varepsilon_j/|1 - w_j|$。因此，当$\sum_j \varepsilon_j/|1 - w_j| < \infty$时，根据柯西准则，级数收敛。对于$z \ne 1$，有$|1 - w_j| = |e^{i\alpha_j} - z| \to |1 - z| > 0$，所以当$j$足够大时，各项至多是$1/j^2$的常数倍。对于$z = 1$，$|1 - w_j| = 2\sin(\alpha_j/2) \ge 2\alpha_j/\pi$，因为在$[0, \pi/2]$上$\sin x \ge 2x/\pi$。于是$\varepsilon_j/|1 - w_j| \le \frac{\pi}{2} j^{-3/2}$，这些项也是可求和的。
4. 在$z = e^{i\alpha_j}$处，我们有$w_j = 1$。级数中次数从$m_j + 1$到$m_j + n_j$的各项之和为$\varepsilon_j H_{n_j} \ge \varepsilon_j \ln n_j \ge \varepsilon_j j^2 = 1$。因此，部分和在圆周上不是一致柯西的。
:::

::: solution exr:cps-exp-unique
1. 设$h(z) = f(z) e^{-z}$。则$h' = f' e^{-z} - f e^{-z} = 0$在$\mathbb{C}$上成立，所以由@thm:hol-zero-derivative可知$h$是常数，且$h(0) = 1$。于是，利用$e^z e^{-z} = 1$得$f(z) = e^z$。
2. 因为 $(n + 1)! \, j! \le (n + 1 + j)!$，
$$ \left| \sum_{k > n} \frac{z^k}{k!} \right| \le \frac{|z|^{n+1}}{(n + 1)!} \sum_{j \ge 0} \frac{(n + 1)! \, |z|^j}{(n + 1 + j)!} \le \frac{|z|^{n+1}}{(n + 1)!} e^{|z|} . $$
3. 第2部分给出了$p_n$在$C = e/(n + 1)!$上满足$|z| \le 1$时的界。设$p$是另一个这样的多项式，且$q = p - p_n = \sum_{k \le n} q_k z^k$。则对小的$|z|$，有$|q(z)| \le C' |z|^{n+1}$。若$q \ne 0$，令$q_k$为其第一个非零系数。则当$z \to 0$时$|q(z)|/|z|^k \to |q_k| > 0$，但同时有$|q(z)|/|z|^k \le C' |z|^{n+1-k} \to 0$。所以$q = 0$。
4. $g(0) = g(0)^2$，所以$g(0)$只能是$0$或$1$。若$g(0) = 0$，则对一切$z$都有$g(z) = g(z) g(0) = 0$，这是被排除的情形。所以$g(0) = 1$，并且
$$ \frac{g(z + h) - g(z)}{h} = g(z) \frac{g(h) - g(0)}{h} \to a \, g(z) . $$
所以$g' = a g$。如同第1部分，$g(z) e^{-az}$的导数为$0$，在$0$处的值为$1$，因此$g(z) = e^{az}$。
:::
