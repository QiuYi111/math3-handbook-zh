---
title: 练习
---

::: exercise exr:anch-mod-eight {level=1}
模$8$的特征标由$\chi(3)$和$\chi(5)$确定。

1. 写出所有模$8$的特征标，并找出哪些是依据@lem:anch-induced的本原特征标。
2. 模$16$有多少个本原特征标？用它们在$-1$和$5$处的取值描述它们。
:::

::: exercise exr:anch-values {level=1}
证明模$q$的特征标每个取值都是$0$或阶整除$\varphi(q)$的单位根。求最小的$m \ge 1$，使所有模$63$的特征标$\chi$和所有与$63$互素的$n$都有$\chi(n)^m = 1$，并与$\varphi(63)$比较。
:::

::: exercise exr:anch-two-m {level=1}
设$m$为奇数。证明模$2m$不存在本原特征。不要使用@eq:anch-primitive-count。
:::

::: exercise exr:anch-mean-square {level=1}
设$c_a$为剩余类$a$模$q$的复数。证明$\big| \sum_a c_a \chi(a) \big|^2$对模$q$的所有特征标$\chi$的平均值为$\sum_{\gcd(a, q) = 1} |c_a|^2$。由此推出：对于$N < q$，$|\sum_{n \le N} \chi(n)|^2$对模$q$的所有特征标的平均值至多为$N$。
:::

::: exercise exr:anch-primitive-count {level=2}
设$\varphi^*(q)$为模$q$的原始特征个数，且对所有$q$有$\sum_{d \mid q} \varphi^*(d) = \varphi(q)$。

1. 使用@thm:arf-mobius-inversion证明$\varphi^*$是乘性函数。
2. 求 $\varphi^*(p^k)$，并证明 @eq:anch-primitive-count。
:::

::: exercise exr:anch-gauss-induced {level=2}
设原始特征 $\chi^*$ 模 $f$ 诱导出 $\chi$ 模 $q$，且 $r = \frac qf$。证明 $g(\chi) = \mu(r) \chi^*(r) g(\chi^*)$。对于哪些 $\chi$，有 $g(\chi) = 0$？
:::

::: exercise exr:anch-power-solutions {level=2}
设$p$为素数，$k \ge 1$，且$d = \gcd(k, p - 1)$。

1. 证明恰好有$d$个模$p$的特征标满足$\chi^k = \chi_0$。
2. 证明对于$p \nmid a$，同余式$x^k \equiv a \pmod p$模$p$有$\sum_{\chi^k = \chi_0} \chi(a)$个解$x$。
3. 对于哪些 $a$ 模 $13$，$x^4 \equiv a$ 有解？
:::

::: exercise exr:anch-jacobi-sum {level=2}
对于模素数$p$的特征标$\chi$和$\psi$，令$J(\chi, \psi) = \sum_{n \bmod p} \chi(n) \psi(1 - n)$，这是雅可比和。

1. 设$\chi$、$\psi$和$\chi\psi$均不等于$\chi_0$。证明$J(\chi, \psi) = \frac{g(\chi) g(\psi)}{g(\chi\psi)}$和$|J(\chi, \psi)| = \sqrt p$。
2. 设 $p = 4k + 1$。证明 $p$是两个整数的平方和。
3. 计算$13$模的特征标在$\chi(2) = i$处的值$J(\chi, \chi)$，并检验第 2 部分。
:::

::: exercise exr:anch-lower-sum {level=2}
设$\chi$为模$q > 1$的本原特征标，且$S(t) = \sum_{n \le t} \chi(n)$。将$g(\chi)$写成$S(t)$在$[0, q]$上的积分，并证明存在某个$t$使$|S(t)| \ge \frac{\sqrt q}{2\pi}$成立。
:::

::: exercise exr:anch-l-one-odd {level=2}
设$\chi$为模$q$的奇本原特征标。利用函数方程和@prop:anch-continuation证明$L(1, \chi) = \frac{\pi i \, g(\chi)}{q^2} \sum_{a = 1}^q a \bar\chi(a)$。求$L(1, \chi_{-7})$。（T2 把$\chi_D$的和理解为类数。）
:::

::: exercise exr:anch-negative-values {level=2}
设$\chi$为模$q$的特征标，不论是否本原，并设$n \ge 0$为整数。

1. 证明：当$\chi(-1) = (-1)^n$时$L(-n, \chi) = 0$，但$n = 0$和$q = 1$除外。
2. 证明：当$\chi(-1) = (-1)^{n + 1}$且$n \ge 1$时，$L(-n, \chi) \neq 0$成立。
3. 找出满足$L(0, \chi) = 0$的奇特征标$\chi$。
:::

::: exercise exr:anch-pv-even {level=3}
设$\chi$为模$q > 1$的偶本原特征标，并设$S = \sum_{n \le N} \chi(n)$，其中$1 \le N < q$。

1. 证明$S = \frac{1}{2 g(\bar\chi)} \sum_{a = 1}^{q - 1} \bar\chi(a) \frac{\sin(\pi a m/q)}{\sin(\pi a/q)}$成立，其中$m = 2N + 1$。由此推出$|S| < \frac1\pi \sqrt q \log \frac{4q}{\pi}$。
2. 用$|\sin x| = \frac2\pi - \frac4\pi \sum_{k \ge 1} \frac{\cos 2kx}{4k^2 - 1}$和$\frac{\sin^2 lx}{\sin x} = \sum_{j = 1}^l \sin (2j - 1)x$，把此结果改进为带绝对常数的$|S| \le \frac{2}{\pi^2} \sqrt q \log q + O(\sqrt q)$。
:::

::: exercise exr:anch-gauss-squares {level=3}
设$p$为奇素数，对于$p \nmid c$，令$K(c) = \sum_{ab \equiv c} e(\frac{a + b}{p})$，其中$a$和$b$遍历模$p$的同余类，且满足$ab \equiv c$。

1. 证明 $\sum_\chi g(\chi)^2 = (p - 1) K(1)$，其中 $\chi$ 遍历模 $p$ 的所有字符。
2. 检查$p = 7$，其中$K(1) = 2.0489$。
3. 证明 $\sum_{c = 1}^{p - 1} |K(c)|^2 = p^2 - p - 1$。因此 $|K(c)| < p$对每一个 $c$成立。
:::

::: exercise exr:anch-hurwitz-functional {level=3}
这就给出了$L(s, \chi)$的函数方程，无需使用θ函数。设$0 < a \le 1$。

1. 证明：对于$-2 < \sigma < -1$，有$\zeta(s, a) = - \frac{s(s + 1)}{2} \int_0^\infty \tilde B_2(v - a) \, v^{-s - 2} \, dv$，其中积分是$[0, T]$当$T \to \infty$时的极限。
2. 可以用$\int_0^\infty v^{w - 1} e^{\pm iv} \, dv = \Gamma(w) e^{\pm \pi i w/2}$来证明$0 < \operatorname{Re} w < 1$的结论。代入级数$\tilde B_2(x) = \frac{1}{\pi^2} \sum_{n \ge 1} \frac{\cos 2\pi nx}{n^2}$，并证明：对于$-2 < \sigma < -1$，
$$ \zeta(s, a) = \frac{\Gamma(1 - s)}{(2\pi)^{1 - s}} \sum_{n = 1}^\infty \frac{e^{-\pi i (1 - s)/2} \, e(na) + e^{\pi i (1 - s)/2} \, e(-na)}{n^{1 - s}} . $$
3. 设$\chi$是模$q > 1$的本原特征。推出@eq:anch-l-asymmetric。
:::

::: exercise exr:anch-off-line {level=4 source=davenportheilbronn1936}
设$\chi$是模$5$的特征，且$\chi(2) = i$，并设$\kappa = \tan(\frac12 \arg W(\chi)) = 0.284079\ldots$。令$f(s) = \frac{1 - i\kappa}{2} L(s, \chi) + \frac{1 + i\kappa}{2} L(s, \bar\chi)$。

1. 证明：对模$5$的$n \equiv 1, 2, 3, 4, 5$，当$c_n = 1, \kappa, -\kappa, -1, 0$时有$f(s) = \sum c_n n^{-s}$；并证明$f$满足以$s$和$1 - s$为自变量的函数方程，类似于$L(s, \chi_{-4})$。
2. 用计算机求出$f$在$0.81 + 85.70 i$附近的一个零点。你有多大把握确定它不在临界线上？
3. 参阅达文波特与海布隆的论文。$f$不具备$L(s, \chi)$的哪一性质？
:::

::: exercise exr:anch-schur {level=4 source=schur1918}
阅读舒尔关于该不等式的笔记，或达文波特著作的第23章。然后用下面的简短方法，对模$q > 1$的本原特征$\chi$和$S = \sum_{n \le N} \chi(n)$证明该不等式。

1. 证明 $|S| \le \frac{2}{\sqrt q} \sum_{1 \le a < q/2} \frac{1}{\sin(\pi a/q)}$。
2. 用$\sin \pi x \ge 2x$代入$0 \le x \le \frac12$和$\frac1a < \log \frac{2a + 1}{2a - 1}$可得$|S| < \sqrt q \log q$。
:::

::: exercise exr:anch-compute {level=2 compute=true}
对于奇素数$p$，设$M(p)$为$\big| \sum_{n \le x} \big( \frac np \big) \big|$在$x$上的最大值。对所有奇素数$p \le 10^5$计算$r(p) = \frac{M(p)}{\sqrt p}$。比较素数$4k + 1$和$4k + 3$的平均值。你能解释这种差异吗？
:::

::: exercise exr:anch-lean {level=2 lean=true}
在 Mathlib 中，模 $q$的特征是一个 `DirichletCharacter ℂ q`，是定义在 `ZMod q`上的函数，主特征是 `1`。在 Lean 中证明：一个特征 $\chi \neq \chi_0$在一组完全剩余系上的和为 $0$，如同在 @thm:anch-orthogonality的证明中所示。
:::

## 谈一谈这个问题。

- 向朋友解释：为什么复数有助于统计末位为数字$7$的素数。
- 讲解特征的最小周期与导子的区别。
- 项目：对于某些 $q \le 50$，在平面上以路径的形式画出模 $q$的所有本原特征的部分和。比较偶特征和奇特征。
