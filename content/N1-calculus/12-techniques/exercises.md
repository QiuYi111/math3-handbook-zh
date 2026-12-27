---
title: 练习
---

::: exercise exr:tech-table-practice {level=1}
利用@sec:tech-table的积分表以及扩展它的三条规则计算积分。

1. $\int_0^1 (e^x + 2x) \, dx$
2. $\int_0^{\pi/4} \cos 2x \, dx$
3. $\int_1^e \frac{\ln x}{x} \, dx$
4. $\int_0^1 2x \, e^{x^2} \, dx$
5. $\int_0^3 \frac{dx}{\sqrt{1 + x}}$
:::

::: exercise exr:tech-parts-practice {level=1}
用分部积分法计算积分。

1. $\int_0^1 x \, e^x \, dx$
2. $\int_1^e x \ln x \, dx$
3. $\int_0^\pi x^2 \sin x \, dx$
4. $\int_0^{\pi/2} e^x \cos x \, dx$
:::

::: exercise exr:tech-pf-practice {level=1}
用部分分式法计算积分。

1. $\int_2^3 \frac{dx}{x^2 - 1}$
2. $\int_0^1 \frac{x^2}{x + 1} \, dx$
3. $\int_1^2 \frac{dx}{x^2 (x + 1)}$
4. $\int_0^1 \frac{dx}{x^2 + x + 1}$。配方，并使用$\arctan \sqrt 3 = \pi/3$和$\arctan(1/\sqrt 3) = \pi/6$（@exr:elem-special-values）。
:::

::: exercise exr:tech-improper-practice {level=1}
判断每个广义积分是否收敛。当它收敛时，计算其值。

1. $\int_1^\infty \frac{dx}{x^3}$
2. $\int_0^1 \ln x \, dx$
3. $\int_0^\infty x \, e^{-x} \, dx$
4. $\int_2^\infty \frac{dx}{x \ln x}$
5. $\int_{-1}^{1} \frac{dx}{x^2}$
:::

::: exercise exr:tech-trig-powers {level=2}
用@eq:tech-half-angle计算积分。

1. $\int_0^{\pi/2} \sin^4 x \, dx$
2. $\int_0^{\pi/2} \cos^5 x \, dx$。写出$\cos^5 = (1 - \sin^2)^2 \cos$。
3. $\int_0^{\pi} \sin^2 x \cos^2 x \, dx$
:::

::: exercise exr:tech-weierstrass {level=2}
设$g(t) = 2 \arctan t$，其中$t \in \mathbb{R}$。

1. 证明$\cos g(t) = \frac{1 - t^2}{1 + t^2}$和$\sin g(t) = \frac{2t}{1 + t^2}$。使用$\cos 2\theta = \frac{1 - \tan^2 \theta}{1 + \tan^2 \theta}$和$\sin 2\theta = \frac{2 \tan \theta}{1 + \tan^2 \theta}$，它们由@prop:elem-addition推出。
2. 代入 $x = g(t)$求 $\int_0^{\pi/2} \frac{dx}{2 + \cos x}$。
3. 解释为什么这个代换把$\sin x$和$\cos x$的有理函数的积分，转化为$t$的有理函数的积分。
:::

::: exercise exr:tech-quadratic-recursion {level=2}
对每个整数 $k \ge 1$，令 $J_k = \int_0^1 \frac{dx}{(1 + x^2)^k}$。

1. 对$1 \cdot (1 + x^2)^{-k}$分部积分，并证明$2k \, J_{k+1} = 2^{-k} + (2k - 1) J_k$。
2. 计算$J_1$、$J_2$和$J_3$。将$J_2$与@ex:tech-tan-substitution比较。
3. 用同样的方法证明：$(1 + x^2)^{-k-1}$的一个原函数是$\frac{x}{2k (1 + x^2)^k}$加上$\frac{2k - 1}{2k}$乘以$(1 + x^2)^{-k}$的一个原函数。
:::

::: exercise exr:tech-sin-over-x {level=2}
1. 在$[1, b]$上分部积分，并证明$\int_1^\infty \frac{\sin x}{x} \, dx$收敛。
2. 证明$|\sin x| \ge \sin^2 x = \frac{1 - \cos 2x}{2}$，并推出$\int_1^\infty \frac{|\sin x|}{x} \, dx$发散。
3. 函数$\frac{\sin x}{x}$当$x \to 0^+$时趋于 1。解释为什么$\int_0^\infty \frac{\sin x}{x} \, dx$收敛，但不是绝对收敛。
:::

::: exercise exr:tech-gamma-recursion {level=2}
1. 证明对每个实数$x > 0$，$\Gamma(x + 1) = x \, \Gamma(x)$。在$[c, b]$上分部积分，取$0 < c < b$，并用@prop:exp-dominates-polynomials求$\infty$处的极限。
2. 计算 $\Gamma(\tfrac52)$ 和 $\Gamma(\tfrac72)$。
3. 证明对每个整数$n \ge 0$，$\Gamma(n + \tfrac12) = \frac{(2n)!}{4^n \, n!} \sqrt \pi$。
:::

::: exercise exr:tech-which-converge {level=2}
判断每个广义积分是否收敛。能算出值的，求其值。

1. $\int_1^\infty \frac{dx}{x \sqrt{1 + x}}$
2. $\int_0^1 \frac{dx}{x (1 + x)}$
3. $\int_0^\infty \frac{dx}{\sqrt x \, (1 + x)}$。作代换$x = u^2$。
4. $\int_0^1 \frac{\ln x}{\sqrt x} \, dx$
5. $\int_1^\infty \frac{\ln x}{x^2} \, dx$
6. $\int_0^{\pi/2} \frac{dx}{\sin x}$。对$x \ge 0$使用$\sin x \le x$。
:::

::: exercise exr:tech-tail-not-zero {level=2}
1. 构造$[1, \infty)$上的连续函数$f \ge 0$，对每个整数$n \ge 2$满足$f(n) = 1$，且$\int_1^\infty f$收敛。在每个$n$处放置一个高为 1、面积为$1/n^2$的三角形。
2. 证明：若$f \ge 0$在$[a, \infty)$上递减，且$\int_a^\infty f$收敛，则当$x \to \infty$时$f(x) \to 0$。比较$f(x)$与$\frac{2}{x - a} \int_{(a+x)/2}^{x} f$。
3. 证明：若$\int_a^\infty f$收敛，且当$x \to \infty$时$f(x)$趋于极限$L$，则$L = 0$。
:::

::: exercise exr:tech-zeta-tails {level=2}
使用 @eq:tech-tail-bounds。

1. 要使$\sum 1/k^2$的余项小于$10^{-6}$，需要多少项？
2. 证明$\sum_{k=1}^{n} \frac{1}{k^2} + \frac{1}{n + 1} \le \sum_{k=1}^{\infty} \frac{1}{k^2} \le \sum_{k=1}^{n} \frac{1}{k^2} + \frac1n$。当$n = 1000$时，这个界（括号）有多宽？
3. 要使$\sum 1/k^4$的余项小于$10^{-6}$，需要多少项？
:::

::: exercise exr:tech-harmonic-compute {level=2 compute=true}
使用@sec:tech-integral-test的程序，或自己编写程序。

1. 对$n = 10, 100, 1000, 10^4, 10^5, 10^6$打印$H_n - \ln n$，并检查误差$\varepsilon_n$是否接近$\frac{1}{2n}$。
2. 求满足$H_n \ge 10$的最小$n$，并与$e^{10 - \gamma}$比较。
3. 该程序从$k = n$到$k = 1$按逆序逐项相加。用 32 位浮点数按相反顺序对$n = 10^7$求和，并比较。解释两者的差异。
:::

::: exercise exr:tech-gaussian-moments {level=2}
1. 分部积分，并证明$\int_{-\infty}^{\infty} x^2 e^{-x^2} \, dx = \frac{\sqrt \pi}{2}$。
2. 证明对每个整数$n \ge 0$，$\int_0^\infty x^{2n} e^{-x^2} \, dx = \frac12 \Gamma(n + \tfrac12)$。作代换$t = x^2$。
3. 证明$\int_{-\infty}^{\infty} x^2 \frac{e^{-x^2/2}}{\sqrt{2\pi}} \, dx = 1$。在概率卷中，这说明@ex:tech-normal-density的正态分布方差为 1。
:::

::: exercise exr:tech-limit-comparison {level=2}
设$f$和$g$在$[a, \infty)$上连续且为正，且当$x \to \infty$时$f(x)/g(x) \to L$，其中$L > 0$。

1. 证明$\int_a^\infty f$收敛当且仅当$\int_a^\infty g$收敛。对大的$x$，使用@prop:improper-comparison以及$\frac L2 g \le f \le 2L g$。
2. 判断$\int_1^\infty \frac{dx}{\sqrt{x^3 + 1}}$与$\int_1^\infty \frac{x + 1}{x^2 + 5} \, dx$的收敛性。
3. 判断$\int_1^\infty \frac{\sqrt{x + 1} - \sqrt x}{x} \, dx$的收敛性。
:::

::: exercise exr:tech-euler-constant {level=3}
设$d_n = H_n - \ln n$和$\varepsilon_n = d_n - \gamma$，如@sec:tech-integral-test所示。对$k \ge 1$，设$t_k = \frac12 \big( \frac1k + \frac{1}{k + 1} \big) - \int_k^{k+1} \frac{dx}{x}$，即弦与$1/x$的图像之间的面积。

1. 证明$d_k - d_{k+1} = \frac12 \big( \frac1k - \frac{1}{k + 1} \big) - t_k$，并推出$\varepsilon_n = \frac{1}{2n} - \sum_{k \ge n} t_k$。
2. 利用凸性证明$t_k \ge 0$，以及$\int_k^{k+1} \frac{dx}{x} \ge \frac{2}{2k + 1}$（中点处的值）。推出$0 \le t_k \le \frac{1}{2k (k + 1)(2k + 1)}$。
3. 证明$\frac{1}{2k (k + 1)(2k + 1)} \le \frac18 \big( \frac{1}{k^2} - \frac{1}{(k + 1)^2} \big)$，并推出$\frac{1}{2n} - \frac{1}{8n^2} \le \varepsilon_n \le \frac{1}{2n}$。
4. 利用$H_{10} - \ln 10 \approx 0.6263832$，证明$0.5763 < \gamma < 0.5777$。
:::

::: exercise exr:tech-central-binomial {level=3}
设$W_n$为@eq:tech-wallis-integrals中的积分。

1. 证明对每个$n \ge 1$，$n \, W_n W_{n-1} = \frac\pi2$。
2. 证明 $W_{2n} = \frac\pi2 \binom{2n}{n} 4^{-n}$。
3. 利用$W_{2n+1} \le W_{2n} \le W_{2n-1}$证明
$$ \frac{4^n}{\sqrt{\pi (n + \frac12)}} \le \binom{2n}{n} \le \frac{4^n}{\sqrt{\pi n}} . $$
4. 当$\binom{20}{10} = 184756$时，检验$n = 10$的界限。
:::

::: exercise exr:tech-dirichlet-test {level=3}
设$f$在$[a, \infty)$上连续，设$F(x) = \int_a^x f$有界，且$|F| \le M$。设$g$在$[a, \infty)$上有连续导数，递减，并趋于 0。

1. 分部积分，并证明$\int_a^\infty f g$收敛。使用$|F g'| \le -M g'$和@prop:improper-comparison。
2. 推出对每个$p > 0$，$\int_1^\infty \frac{\sin x}{x^p} \, dx$都收敛。
3. 当$p > 0$取哪些值时，它绝对收敛？
:::

::: exercise exr:tech-stirling-bounds {level=4 source=stirling1730}
设$a_k = (k + \tfrac12) \ln(1 + \tfrac1k) - 1$，如@thm:stirling的证明中那样。

1. 证明比值$r_n = \frac{n!}{\sqrt{2\pi n} \, (n/e)^n}$等于$e^{\sum_{k \ge n} a_k}$。
2. 证明$a_k \le \frac{1}{12 k (k + 1)}$。
3. 推出对每个$n \ge 1$，$1 \le r_n \le e^{1/(12n)}$。
4. 计算$\sqrt{100\pi} \, (50/e)^{50}$和它乘$e^{1/600}$，并与$50! \approx 3.0414 \times 10^{64}$比较。哪个界更接近？
:::

## 讨论

- @sec:tech-table中的表格，每一行都有理由；@sec:tech-table的结尾是一些没有初等闭式原函数的积分。与同伴讨论“闭式”是什么意思，以及为什么$\ln$和$\arctan$算作闭式，而$\int_0^x e^{-t^2} \, dt$不算。
- 广义积分是积分的极限，无穷级数是和的极限。列出本章中在第4章有对应结果的那些，并向朋友解释哪些对积分不成立。
- 积分判别法从两个方向比较级数和积分。讨论为什么证明需要$f$递减，并找出一个函数$f \ge 0$，使得$\sum f(k)$收敛而$\int_1^\infty f$发散。
- 在@thm:stirling的证明中，常数$\sqrt{2\pi}$来自沃利斯乘积，而沃利斯乘积来自$\sin^n$的积分。讨论为什么一个关于阶乘的问题会引出数$\pi$。
- 一个小项目：编写一个程序，对$n = 1, \dots, 170$打印$n!$、斯特林近似值及其比值。在 64 位浮点数中，当$n = 170$之后会出什么错？对数如何解决这个问题？
