---
title: 练习
---

::: exercise exr:acf-growth-small {level=1}
求每个数列的指数增长率，可使用@def:acf-growth-rate或@lem:acf-ratio。

1. $a_n = n^5 2^n + 3^n / n$.
2. $a_n = \binom{4n}{n}$.
3. $a_n = 2^n \cos(n\pi/3)$.
4. $a_n = n!/(2n)!$ 和 $a_n = (n!)^2/(2n)!$。
:::

::: exercise exr:acf-dominant-pole {level=1}
找出每个函数的主导奇点，并利用@thm:acf-rational-asymptotics求其系数的渐近形式。

1. $\dfrac{1}{1 - 3x + 2x^2}$.
2. $\dfrac{1 + x}{(1 - 2x)^3 (1 + 3x)}$.
3. $\dfrac{1}{(1 - x)(1 - x^2)}$，即把数分成1和2的划分数。与精确计数$\lfloor n/2 \rfloor + 1$比较。
:::

::: exercise exr:acf-factorial-bound {level=1}
1. 用@thm:acf-saddle-bound以及$A(r) = e^{r}$、$r = n/2$、$r = n$、$r = 2n$来给出$1/n!$的界，并比较关于$n = 10$的三个界。
2. 使用$A(r) = e^{2r}$来界$2^n/n!$，并找出最佳$r$。
3. 证明 $\binom{m}{n} \le (em/n)^n$ 与 $A(r) = (1 + r)^m \le e^{mr}$。
:::

::: exercise exr:acf-fibonacci-error {level=2 compute=true}
1. 用部分分式求出$1/(1 - x - x^2)$的系数的精确形式，并证明$F_{n+1} - \varphi^{n+1}/\sqrt5$等于$\pm \varphi^{-n-1}/\sqrt5$。
2. tribonacci数列的数列形式为$x/(1 - x - x^2 - x^3)$。用牛顿法求$1 - x - x^2 - x^3$的主导根，精确到六位数字，并求出@eq:acf-rational中的常数。
3. 将你的公式与精确的三阶斐波那契数列 $0, 1, 1, 2, 4, 7, 13, 24, \dots$ 对比，对于 $n \le 30$。最近的整数总是正确的吗？
:::

::: exercise exr:acf-surjections {level=2 compute=true}
1. 对于固定的$k$，满射$[n] \to [k]$的数量为$k! \, S(n, k)$。由包含与排除原理可得$k! \, S(n, k) \sim k^n$当$n \to \infty$成立。
2. 将$[n]$划分成每块至少含 2 个元素的有序集合分拆，其指数生成函数为$1/(2 + z - e^z)$。证明其主导奇点是$e^\rho = 2 + \rho$的正根$\rho \approx 1.14619$，并且该计数渐近于$n!/\bigl((1 + \rho)\rho^{n+1}\bigr)$。
3. 数值为 $1, 0, 1, 1, 7, 21, 141, 743, 5699, \dots$。将它们与 $n = 5$、$10$ 和 $20$ 的公式进行比较。
:::

::: exercise exr:acf-no-short-cycles {level=2}
1. 证明：长度为1或2的循环都不含的$[n]$的排列，其指数生成函数为$e^{-z - z^2/2}/(1 - z)$。
2. 设$a_n$为它们的数量。证明对每个$r > 1$都有$a_n / n! = e^{-3/2} + O(r^{-n})$，因此$a_n \sim n! \, e^{-3/2}$。$a_n$是不是$n! \, e^{-3/2}$最接近的整数，就像@prop:acf-derangements的错排那样？尝试$n = 5$和$n = 10$。
3. 推广到没有长度不超过 $m$ 的循环的排列。
:::

::: exercise exr:acf-bell-bound {level=2}
1. 使用@prop:acf-bell-bound，并用$r = \log n$代替鞍点，证明对$n \ge 2$有$B_n \le n! \, e^{n - 1}/(\log n)^n$。
2. 由@prop:acf-partition-lower的证明中的$\log n! \le \log n + n \log n - n + 1$，推导出$B_n \le n \, (n/\log n)^n$。
3. 将此界限与$B_{10} = 115975$比较，并与鞍点处的界限进行比较。
:::

::: exercise exr:acf-motzkin-growth {level=2}
1. 证明$M_n \le 3^n$，因为Motzkin路径是由三个字母组成的字。
2. 使用$M_n = \sum_k \binom{n}{2k} C_k$中的@eq:smb-motzkin，以及@ex:acf-catalan-growth和$\sum_k \binom{n}{2k} 4^k = \bigl(3^n + (-1)^n\bigr)/2$的下界，证明$M_n \ge (3^n - 1)/\bigl(2(n + 1)^2\bigr)$。
3. 得出增长率是3，并与@ex:acf-motzkin进行比较。
:::

::: exercise exr:acf-saddle-variance {level=3}
设$a_n \ge 0$，并且至少有两个非零系数；设$A(r)$在$0 < r < R$处收敛。

1. 证明@eq:acf-saddle-variance，并推导出$a(r)$是递增的。
2. 设$R = \infty$，且设$A$不是多项式。证明当$r \to \infty$时$a(r) \to \infty$，因此对每个$n$都存在鞍点。
3. 对于复系数，由@eq:acf-cauchy推出$\lvert a_n \rvert \le \max_{\lvert z \rvert = r} \lvert A(z) \rvert / r^n$。
:::

::: exercise exr:acf-central-binomial {level=3}
用鞍点法处理$\binom{2n}{n} = [z^n] (1 + z)^{2n}$，其中函数依赖于$n$。

1. 证明鞍点为$r = 1$，对应$b(1) = n/2$，且@eq:acf-saddle-estimate得出$4^n/\sqrt{\pi n}$。
2. 写出$\lvert (1 + e^{i\theta})/2 \rvert^{2n} = \cos^{2n}(\theta/2)$，并像证明@cor:acf-stirling一样证明该估计。
3. 同样地做$\binom{3n}{n} = [z^n](1 + z)^{3n}$。
:::

::: exercise exr:acf-involutions {level=3 compute=true}
设$t_n$为$[n]$的对合（对换）个数，设$r$为$r + r^2 = n$的正根。

1. 证明$r = \sqrt n - \tfrac12 + \tfrac{1}{8\sqrt n} + O(1/n)$。
2. 将 $r$ 代入 @eq:acf-saddle-estimate，并使用斯特林公式证明 $t_n \sim (n/e)^{n/2} e^{\sqrt n}/(\sqrt2 \, e^{1/4})$。
3. 计算此形式与$t_n$之比（针对$n = 10, 100, 1000$），并与@eq:acf-saddle-estimate的比值进行比较。
:::

::: exercise exr:acf-schroeder {level=3}
1. 用$\rho = 3 - 2\sqrt2$写出$1 - 6x + x^2 = (1 - x/\rho)(1 - \rho x)$。
2. 将@thm:acf-transfer应用于@eq:smb-schroeder，证明施罗德数$1, 2, 6, 22, 90, \dots$渐近于$c \, (3 + 2\sqrt2)^n n^{-3/2}$，其中$c = \sqrt{1 - \rho^2}/(4\rho\sqrt\pi) \approx 0.8099$。
3. 小施罗德数是这些数的一半，适用于$n \ge 1$。它们的形式是什么？
:::

::: exercise exr:acf-fubini-poles {level=3 compute=true}
@prop:acf-surjections的有序集合划分项更多。

1. 证明$1/(2 - e^z)$的每一个极点$z_k = \log 2 + 2\pi i k$都是单极点，具有$(1 - z/z_k) A(z) \to 1/(2 z_k)$。
2. 推导出极点$z_{\pm 1}$对$\mathrm{Re}\bigl(z_1^{-n-1}\bigr)$有贡献$a_n/n!$，并与$n \le 10$的@prop:acf-surjections误差进行比较。
3. 说明误差的符号以$\arg z_1 \approx 1.461$表示。
:::

::: exercise exr:acf-distinct-parts {level=3 compute=true}
设$q(n)$为将$n$划分为不同部分的方案数，其对应的级数为$Q(r) = \prod_m (1 + r^m)$。

1. 由于$\log(1 + e^{-xt})$在$x$中递减，故得$\log Q(e^{-t}) \le \int_0^\infty \log(1 + e^{-xt}) \, dx = \pi^2/(12t)$，利用$\sum_{k \ge 1} (-1)^{k+1}/k^2 = \pi^2/12$。
2. 推导 $q(n) \le e^{\pi\sqrt{n/3}}$。
3. 渐近形式为 $q(n) \sim e^{\pi\sqrt{n/3}}/(4 \cdot 3^{1/4} n^{3/4})$。与 $q(100) = 444793$ 比较。
:::

::: exercise exr:acf-flajolet-odlyzko {level=4 source=flajoletodlyzko1990}
弗拉若莱和奥德利茨科证明了对所有幂次$(1 - z)^{-\alpha}$以及$\log$因子成立的转移定理。

1. 阅读他们在 Delta 域中关于$A(z) = O\bigl((1 - z)^{-\alpha}\bigr)$的陈述，并解释为何圆盘不足以支持结论$a_n = O(n^{\alpha - 1})$。
2. 将该定理应用于$-\log(1 - z)/\sqrt{1 - z}$，并展开其系数。
3. 他们在论文中给出一个例子，其中奇点不是代数奇点，并说明了该例子的结果。
:::

::: exercise exr:acf-hayman {level=4 source=hayman1956}
海曼的论文将斯特林公式推广到一类函数上。

1. 写出@thm:acf-saddle-point对$e^{z + z^2/2}$的三个条件，结合$\delta(r) = r^{-4/5}$，并验证它们。
2. 证明$1/(1 - z)$不可接受，并用@eq:acf-saddle-variance说明其失败原因。
3. 海曼还证明了：可容许函数的系数经过适当归一化后服从正态分布律。陈述这个结果，并将其与 P1 中的中心极限定理联系起来。
:::

::: exercise exr:acf-erdos {level=4 source=erdos1942}
埃尔德什给出了@thm:acf-partition-log的一个初等证明。

1. 证明$n \, p(n) = \sum_{k=1}^n \sigma(k) \, p(n - k)$，对$P(x)$的乘积形式取对数导数。
2. 沿他的归纳法证明对大的$n$，有$p(n) \ge e^{(c - \varepsilon)\sqrt n}$，其中$c = \pi \sqrt{2/3}$。
3. 埃尔德什还证明了$p(n) \sim a \, e^{c\sqrt n}/n$，其中含有一个未知常数$a$。哈代和拉马努金求出的是哪个常数？
:::

::: exercise exr:acf-hardy-ramanujan {level=4 source=hardyramanujan1918}
哈代和拉马努金给出了$p(n)$的渐近级数，并用 P. A. MacMahon 的数值检验了它。

1. 写出该级数的第一项（其中$\frac{d}{dn} e^{C\lambda_n}/\lambda_n$，$\lambda_n = \sqrt{n - 1/24}$），并证明它推出@eq:acf-hardy-ramanujan。
2. 计算$n = 100$和$n = 200$的第一项，并与$p(100)$和$p(200)$进行比较。
3. 他们的级数中，有多少项能恰好得到$p(200)$？
:::
