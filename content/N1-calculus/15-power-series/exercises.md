---
title: 练习
---

::: exercise exr:ps-radii {level=1}
求每个级数的收敛半径。

1. $\sum_{n=1}^\infty \frac{x^n}{n \, 3^n}$.
2. $\sum_{n=1}^\infty \frac{n!}{n^n} x^n$. 使用 $(1 + 1/n)^n \to e$（@def:euler-number）。
3. $\sum_{n=0}^\infty \frac{x^{3n}}{8^n}$.
4. $\sum_{n=0}^\infty \frac{(-1)^n x^{2n+1}}{(2n + 1)!}$.
:::

::: exercise exr:ps-interval-ends {level=1}
求收敛区间，并检验两端点。

1. $\sum_{n=1}^\infty \frac{(x + 1)^n}{\sqrt n}$.
2. $\sum_{n=1}^\infty n x^n$.
3. $\sum_{n=1}^\infty \frac{x^n}{n^2 \, 4^n}$.
:::

::: exercise exr:ps-coefficients {level=1}
使用@eq:ps-coefficient和一个已知级数，不进行求导计算。

1. 设 $f(x) = \frac{1}{1 + x^2}$。求 $f'''(0)$ 和 $f^{(10)}(0)$。
2. 设 $g(x) = \frac{x^2}{1 - x}$。求 $g^{(5)}(0)$。
:::

::: exercise exr:ps-differentiate-geometric {level=1}
1. 对$\sum x^n = \frac{1}{1 - x}$求导，再乘以$x$，证明当$|x| < 1$时$\sum_{n=1}^\infty n x^n = \frac{x}{(1 - x)^2}$。由此推出$\sum_{n=1}^\infty \frac{n}{2^n} = 2$。
2. 重复步骤以证明$\sum_{n=1}^\infty n^2 x^n = \frac{x(1 + x)}{(1 - x)^3}$，并求出$\sum_{n=1}^\infty \frac{n^2}{2^n}$。
:::

::: exercise exr:ps-artanh {level=2 compute=true}
1. 在$x$和$-x$处使用@eq:ps-log-series，可证明对于$|x| < 1$，
$$ L(x) - L(-x) = 2 \sum_{n=0}^\infty \frac{x^{2n+1}}{2n + 1} . $$
2. 用第16章的$L(x) = \ln(1 + x)$，将$x = \frac13$代入，得到$\ln 2 = 2 \sum_{n=0}^\infty \frac{1}{(2n + 1) \, 3^{2n+1}}$。
3. 证明从项$n = N$开始的余项至多为$\frac98 \cdot \frac{2}{(2N + 1) \, 3^{2N+1}}$。有多少项使得结果达到$\ln 2$，且误差小于$10^{-10}$？用程序计算该和，并与@ex:ps-ln2的前20项进行比较。
:::

::: exercise exr:ps-ratio-not-enough {level=2}
设 $c_n = (2 + (-1)^n)^n$，因此当 $n$为偶数时，有 $c_n = 3^n$；当 $n$为奇数时，有 $c_n = 1$。

1. 证明$c_{n+1}/c_n$不存在极限，因此@prop:ps-ratio-radius不适用。
2. 求半径为$\sum c_n x^n$，已知@thm:cauchy-hadamard。
3. 判断两端点处的收敛性。
:::

::: exercise exr:ps-cube-root {level=2 compute=true}
1. 验证$2 = \bigl(\frac54\bigr)^3 \bigl(1 + \frac{3}{125}\bigr)$，从而得到$\sqrt[3]{2} = \frac54 \bigl(1 + \frac{3}{125}\bigr)^{1/3}$。
2. 写出前五个系数$\binom{1/3}{n}$，并证明从$n = 1$起，级数在$x = \frac{3}{125}$处的各项符号交替、绝对值递减。
3. 求最少需要多少项，才能得到$\sqrt[3]{2}$，且误差已证明小于$10^{-11}$；并用精确分数计算该值。
:::

::: exercise exr:ps-ode {level=2}
1. 求所有收敛半径$R > 0$、满足$y' = y$和$y(0) = 1$的幂级数$y(x) = \sum c_n x^n$。使用@cor:ps-uniqueness。
2. 对$y'' = -y$取$y(0) = 0$和$y'(0) = 1$，对$y(0) = 1$取$y'(0) = 0$，做同样的事。第16章把这三个和命名为$\exp$、$\sin$和$\cos$，第17章证明这些方程没有其他解。
:::

::: exercise exr:ps-machin {level=2 compute=true}
运行`examples/N1/machin`中的`Pi`，或用你自己的程序实现@alg:machin，分别计算$n = 10$、$100$和$1000$位数字。

1. 报告$K_5$、$K_{239}$和$E$。证明$K_m \approx (n + g)/(2 \log_{10} m)$。
2. 解释为什么$g = 10$仍足以达到$n = 10^6$。
3. 仅使用$\arctan 1$的级数，需要多少项才能得到$n = 1000$位数字？
:::

::: exercise exr:ps-fibonacci {level=2}
设$F_1 = F_2 = 1$和$F_{n+2} = F_{n+1} + F_n$，且设$\varphi = (1 + \sqrt 5)/2$。

1. 使用$F_{n+1}/F_n \to \varphi$（@exr:seq-golden-ratio）求$\sum F_{n+1} x^n$的半径。
2. 证明$1/\varphi = (\sqrt 5 - 1)/2$是$1 - x - x^2$最靠近0的零点，并解释为什么@ex:ps-fibonacci的级数在该点处不能收敛。
:::

::: exercise exr:ps-binomial-end {level=3}
设当$|x| < 1$时，$B(x) = \sum \binom{1/2}{n} x^n = \sqrt{1 + x}$。

1. 证明该级数在$x = 1$处收敛，且其和为$\sqrt 2$。
2. 证明在$x = -1$处，除第一项外所有项都是负数。证明级数在该处收敛，并且
$$ 1 - \frac12 - \frac18 - \frac{1}{16} - \frac{5}{128} - \cdots = 0 . $$
:::

::: exercise exr:ps-log2-direct {level=3}
不用@thm:abel，从$\ln 2 = \int_0^1 \frac{dt}{1 + t}$出发证明$1 - \frac12 + \frac13 - \cdots = \ln 2$（第11章和第16章）。把$\frac{1}{1 + t}$写成有限几何和加一个余项，积分，并用$\frac{1}{n + 1}$估计余项的积分。
:::

::: exercise exr:ps-recenter {level=3}
设$f(x) = \sum c_n x^n$的半径为$R > 0$，且$|a| < R$。证明$f$在$a$处解析：对$|x - a| < R - |a|$，
$$ f(x) = \sum_{k=0}^\infty b_k (x - a)^k \qquad\text{with}\qquad b_k = \sum_{n=k}^\infty \binom{n}{k} c_n a^{n-k} . $$
再用@cor:ps-smooth得出结论：$b_k = f^{(k)}(a)/k!$。
:::

::: exercise exr:ps-harmonic-product {level=3}
设 $H_n = 1 + \frac12 + \dots + \frac1n$。

1. 证明$\sum H_n x^n$的收敛半径为1。使用$1 \le H_n \le n$。
2. 使用@ex:ps-product-examples和$\sum_{n \ge 1} x^n/n = -\ln(1 - x)$（第16章）求$\sum_{n=1}^\infty \frac{H_n}{2^n}$。
3. 对$\sum H_n x^n \cdot (1 - x)$求导，并利用@cor:ps-uniqueness以另一种方式验证第2部分的结果。
:::

::: exercise exr:ps-tauber {level=4 source=tauber1897}
设$f(x) = \sum c_n x^n$在$|x| < 1$内收敛，当$x \to 1^-$时$f(x) \to s$，且设$n c_n \to 0$。证明$\sum c_n$收敛，其和为$s$。然后找出一个满足$f(x) \to s$和$n c_n \not\to 0$但收敛的级数，说明该条件是充分的，但不是必要的。
:::

## 谈谈它

- 级数$\sum (-1)^n x^{2n}$在$|x| = 1$处停止，但它的和$1/(1 + x^2)$在$\mathbb{R}$上光滑。与同伴一起列出可能的原因，并在$1/(4 + x^2)$上检验它们；后者的级数收敛半径为2。
- 告诉朋友，用@fig:ps-abel说明为什么$1 - \frac12 + \frac13 - \cdots = \ln 2$需要阿贝尔定理，以及为什么$1 - 1 + 1 - \cdots$不等于$\frac12$，尽管级数$1/(1 + x)$趋近于$\frac12$。
- 一个小项目：编写一个程序，计算$\pi$，分别使用@alg:machin和莱布尼茨级数$1 - \frac13 + \frac15 - \cdots$。绘制两种方法的正确数字与项数之间的关系图。
