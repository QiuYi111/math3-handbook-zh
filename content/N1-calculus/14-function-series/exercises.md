---
title: 练习
---

::: exercise exr:fs-decide {level=1}
在给定集合上求点态极限，并判断收敛是否为一致收敛。

1. $f_n(x) = x^2/n$在$[0, 2]$上。
2. 在$f_n(x) = \dfrac{1}{1 + nx}$上，在$[0, 1]$上，也在$[1, 2]$上。
3. $f_n(x) = x^n - x^{n+1}$在$[0, 1]$上。
4. $f_n(x) = x/n$在$\mathbb{R}$上。
:::

::: exercise exr:fs-norms {level=1}
计算一致范数。

1. $\lVert x - x^3 \rVert_{[0, 1]}$.
2. $\lVert 1/(1 + x^2) \rVert_{\mathbb{R}}$.
3. $\lVert x^2 - x \rVert_{[-1, 1]}$.
:::

::: exercise exr:fs-two-limits {level=1}
1. 设 $a_{m,n} = \dfrac{m}{m + n}$。计算 $\lim_{m \to \infty} \lim_{n \to \infty} a_{m,n}$ 和 $\lim_{n \to \infty} \lim_{m \to \infty} a_{m,n}$。
2. 设 $f_n(x) = \dfrac{nx}{1 + nx}$在 $(0, \infty)$上。计算 $\lim_{n \to \infty} \lim_{x \to 0^+} f_n(x)$ 和 $\lim_{x \to 0^+} \lim_{n \to \infty} f_n(x)$。答案说明了在 $(0, 1]$上的一致收敛性吗？
:::

::: exercise exr:fs-tent-heights {level=1}
对于$c_n > 0$，设$G_n$是位于$[0, 1/n]$上的帐篷，其顶点$c_n$在$1/(2n)$，且$G_n = 0$在$[1/n, 1]$。

1. 证明：对$(c_n)$的任意取值，$G_n \to 0$在$[0, 1]$上逐点成立；并计算$\int_0^1 G_n$和$\lVert G_n \rVert_{[0, 1]}$。
2. 对于哪些$c_n$成立$\int_0^1 G_n \to 0$？对于哪些$c_n$收敛是一致的？用$c_n = \sqrt n$说明：积分可以趋向0，而不需要一致收敛。
:::

::: exercise exr:fs-m-test-apply {level=1}
用M检验证明在给定集合上一致收敛，并给出部分和$s_n$的误差界。

1. 在$[-1, 1]$上考虑级数$\sum_{k \ge 1} x^k/k^3$。证明$\dfrac{1}{k^3} < \dfrac12\left( \dfrac{1}{(k-1)k} - \dfrac{1}{k(k+1)} \right)$对$k \ge 2$成立，并推出界$1/(2n^2)$。
2. 在$[-1, 1]$上考虑级数$\sum_{k \ge 1} (x/2)^k$。
3. 在$[-2, 2]$上考虑级数$\sum_{k \ge 1} \dfrac{x^k}{k\,3^k}$。
:::

::: exercise exr:fs-sum-product {level=2}
设$f_n \to f$，$g_n \to g$，在$D$上一致。

1. 证明$f_n + g_n \to f + g$在$D$上一致成立。
2. 设$f_n(x) = g_n(x) = x + 1/n$在$\mathbb{R}$上。证明$f_n g_n$不一致收敛于$x^2$。
3. 证明：当$f$和$g$在$D$上有界时，$f_n g_n \to fg$一致成立。
:::

::: exercise exr:fs-dini-apply {level=2}
设 $f_n(x) = \dfrac{nx}{1 + nx}$。

1. 证明对$x \ge 0$有$f_n(x) \le f_{n+1}(x)$，并利用@prop:fs-dini证明$f_n \to 1$在$[1, 2]$上一致。
2. 直接计算 $\lVert f_n - 1 \rVert_{[1, 2]}$。
3. 在$[0, 1]$上，这个函数列仍然递增。哪一个@prop:fs-dini的假设在那里不成立？
:::

::: exercise exr:fs-sqrt-bound {level=2}
设$p_n$为@eq:fs-sqrt-iteration的多项式。

1. 计算 $p_3$，并验证 $p_3(1) = \tfrac{127}{128}$。
2. 证明对$x \in [0, 1]$有$0 \le \sqrt x - p_n(x) \le \sqrt x \left(1 - \tfrac{\sqrt x}{2}\right)^n$。
3. 证明对$y \in [0, 1]$有$y(1 - y/2)^n \le 2/(n + 1)$，并推出$\lVert \sqrt x - p_n \rVert_{[0, 1]} \le 2/(n + 1)$。这不用Dini定理就证明了一致收敛。
4. 推导出 $\lVert |t| - p_n(t^2) \rVert_{[-1, 1]} \le 2/(n + 1)$。
:::

::: exercise exr:fs-integral-limit {level=2}
设$f_n(x) = nx(1 - x^2)^n$在$[0, 1]$上。

1. 证明在$[0, 1]$上逐点有$f_n \to 0$。
2. 用原函数$-\dfrac{n(1 - x^2)^{n+1}}{2(n+1)}$和@thm:ftc-second计算$\int_0^1 f_n$，并求其极限。
3. 解释为什么这不与@thm:uniform-limit-integral矛盾。用伯努利不等式证明$f_n(1/n) \ge 1 - 1/n$，从而验证这一点。
:::

::: exercise exr:fs-termwise {level=2}
从@ex:fs-m-test出发，推导$|x| < 1$上的$\sum_{k \ge 1} k x^{k-1} = 1/(1 - x)^2$。

1. 证明对$|x| < 1$有$\sum_{k \ge 1} k^2 x^{k-1} = \dfrac{1 + x}{(1 - x)^3}$，并且在$[-r, r]$上一致，结果记为@cor:fs-termwise。
2. 推导$\sum_{k \ge 1} k/2^k = 2$和$\sum_{k \ge 1} k^2/2^k = 6$。
:::

::: exercise exr:fs-takagi-values {level=2}
设$T$为@def:fs-takagi定义的塔卡吉函数。

1. 证明对所有$x$成立$T(1 - x) = T(x)$。
2. 证明对$x \in [0, 1]$有$T(x/2) = x/2 + T(x)/2$。
3. 计算 $T(\tfrac16)$、$T(\tfrac38)$ 和 $T(\tfrac23)$。
:::

::: exercise exr:fs-one-sided-chords {level=2}
设$f(x) = x^2 \sin(1/x)$对$x \ne 0$成立且$f(0) = 0$，其中$\sin$来自第16章。设$u_n = 1/(2\pi n + \pi/2)$和$v_n = 1/(2\pi n - \pi/2)$。

1. 证明 $f'(0) = 0$。
2. 证明 $f(u_n) = u_n^2$ 和 $f(v_n) = -v_n^2$。
3. 证明 $\dfrac{f(v_n) - f(u_n)}{v_n - u_n} \to -\dfrac{2}{\pi}$。为什么这不与 @lem:fs-straddle矛盾？
:::

::: exercise exr:fs-bernstein-errors {level=2 compute=true}
使用包`examples/N1/bernstein`，或你自己的程序@alg:bernstein。

1. 对于$f(x) = |x - \tfrac12|$，在$n = 10, 40, 160, 640$的网格上计算$\lVert f - B_n f \rVert_{[0, 1]}$。与$1/\sqrt{2\pi n}$比较，并检验：阶数变为四倍时，误差减半。
2. 对于$f(x) = x^2$，将计算出的误差与@ex:fs-bernstein-small的$1/(4n)$进行比较。
3. 为了在对$f(x) = |x - \tfrac12|$时得到$\lVert f - B_n f \rVert < 0.01$，界@eq:fs-bernstein-bound要求$n$取多大？利用$M = \tfrac12$、$\varepsilon = 0.01$和$\delta = 0.005$。再与计算表明已足够的$n$比较。
:::

::: exercise exr:fs-integrable-limit {level=3}
设$f_n$在$[a, b]$上黎曼可积（@def:riemann-integral），且$f_n \to f$在$[a, b]$上一致。证明$f$黎曼可积，并且$\int_a^b f_n \to \int_a^b f$。用准则@thm:riemann-criterion和上、下和来证明。
:::

::: exercise exr:fs-derivative-mvt {level=3}
不假设$f_n'$连续，证明@thm:uniform-limit-derivative：设每个$f_n$在$[a, b]$上可导，$f_n' \to g$一致，并且$(f_n(c))$对某个$c \in [a, b]$收敛。

1. 将@thm:mean-value应用于$f_n - f_m$，可证明$(f_n)$一致收敛于某个$f$。
2. 固定$x$，证明差商$\dfrac{f_n(y) - f_n(x)}{y - x}$在$y \ne x$中当$n \to \infty$时一致收敛。推出$f'(x) = g(x)$。
:::

::: exercise exr:fs-takagi-modulus {level=3}
设$T$为塔卡吉函数，并设$|x - y| \le 2^{-m}$，其中$m \ge 1$。证明
$$ |T(x) - T(y)| \le m|x - y| + 2^{-m} \le (m + 1)\,2^{-m} . $$
对@def:uniformly-continuous中的每个$\varepsilon$，推出一个$\delta$。证明不存在对所有$x, y$都成立的界$|T(x) - T(y)| \le K|x - y|$。
:::

::: exercise exr:fs-bernstein-lipschitz {level=3}
设 $|f(x) - f(y)| \le K|x - y|$ 对于 $x, y \in [0, 1]$。证明 $\lVert f - B_n f \rVert_{[0, 1]} \le \dfrac{K}{2\sqrt n}$。与 @sec:fs-approximation 中 $|x - \tfrac12|$ 的误差相比较。
:::

::: exercise exr:fs-polynomials-on-r {level=3}
设$p_n$是在$\mathbb{R}$上一致收敛于函数$f$的多项式。证明$f$是多项式。由此推出，魏尔斯特拉斯逼近定理在$\mathbb{R}$上对$f(x) = |x|$不成立。
:::

::: exercise exr:fs-weierstrass-nowhere {level=4 source=duboisreymond1875}
设$0 < a < 1$，$b$为奇整数，且$ab > 1 + \tfrac{3\pi}{2}$。证明$W(x) = \sum_{k \ge 0} a^k \cos(b^k \pi x)$在$\mathbb{R}$上连续，但在任何点处都没有导数。这是魏尔斯特拉斯1872年的原始例子。哈代证明了在$ab \ge 1$时同样的结论成立[@hardy1916]。
:::

## 谈谈它

- 逐点收敛和一致收敛的定义用了相同的词，只是顺序不同。用量词写出这两个定义，和同伴讨论：哪个选择依赖于哪个变量。与第6章的连续性和一致连续性比较。
- 柯西在1821年相信：连续函数组成的收敛级数，其和也是连续的。找出他论证中需要一致收敛的那一步，并讨论1821年细心的读者怎样才能发现这个漏洞。
- 用@fig:fs-uniform-band向朋友解释：一个连续函数列如果始终位于其极限函数的每个带状邻域内，就不可能收敛到有跳跃的函数。
- 小项目：编写一个程序，画出塔卡吉函数的各个部分和，并在你选的一个$x$点处计算@thm:fs-takagi-nowhere的斜率$D_n$。试取$x = \tfrac13$、$x = \tfrac15$和一个随机的$x$，输出$D_1, \dots, D_{20}$，并描述你看到的现象。
