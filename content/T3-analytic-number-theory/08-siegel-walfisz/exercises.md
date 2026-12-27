---
title: 练习
---

::: exercise exr:ansg-range {level=1}
在$A = 2$且$x = 10^{10}$的条件下，定理@thm:ansg-siegel-walfisz允许的$q$最大是多少？$x$取哪些值时，模$1000$会落在这个范围内？
:::

::: exercise exr:ansg-upper-l-one {level=1}
证明：对每个模$q$的非主特征$\chi \neq \chi_0$，都有$|L(1, \chi)| \le \log q + 2$。
:::

::: exercise exr:ansg-small-class-numbers {level=1}
当$D = -7$、$-15$和$-23$时，$L(1, \chi_D)$的值分别是$1.187410$、$1.622311$和$1.965202$。求对应的类数。
:::

::: exercise exr:ansg-two-cases {level=1}
设$a = \sqrt 2^{\sqrt 2}$。分两种情况证明：存在无理数$u$和正无理数$v > 0$，使得$u^v$是有理数。你的证法得到哪一对数？
:::

::: exercise exr:ansg-local-factors {level=2}
由欧拉乘积证明@lem:ansg-four-factors的第 1 部分：对$\chi_1(p)$和$\chi_2(p)$的所有取值，求出$b(p^k)$。
:::

::: exercise exr:ansg-way-back {level=2}
设$C \le 1$，$\varepsilon > 0$，并假设对$L(s, \chi)$的每个实零点$\beta$以及每个模$q > 1$的实本原特征$\chi$，都有$\beta \le 1 - C q^{-\varepsilon}$。由此推导出对这样的$\varepsilon$，有@thm:ansg-siegel，其中常数是显式给出的。
:::

::: exercise exr:ansg-pi-form {level=2}
利用$\theta(x; q, a)$的公式，证明@eq:ansg-siegel-walfisz-pi。
:::

::: exercise exr:ansg-mobius {level=2}
证明@cor:ansg-mobius。
:::

::: exercise exr:ansg-cubefree {level=2}
有多少种方式把$n$写成一个质数加上一个不被任何$d^3 > 1$的立方整除的数？求主项，并在$n = 10^6$处与计数$73735$比较。
:::

::: exercise exr:ansg-totient-mean {level=2}
证明$\frac{\varphi(p - 1)}{p - 1}$在素数$p \le x$上的平均值趋近于$\prod_p \big( 1 - \frac{1}{p(p - 1)} \big)$。
:::

::: exercise exr:ansg-shifted-squarefree {level=2}
求满足“$p + 2$是无平方因子数”的素数$p \le x$的个数的主项。当$x = 10^6$时，这个数是$58692$。
:::

::: exercise exr:ansg-tatuzawa {level=3}
证明 @thm:ansg-tatuzawa。使用 $\delta = \frac{\varepsilon}{48}$ 和 @eq:ansg-value-from-zero。
:::

::: exercise exr:ansg-grh-class-number {level=3}
假设没有具有实特征的$L(s, \chi)$有实零点$\beta > \frac12$。证明对于基本判别式$D < 0$，存在一个可计算的常数$c > 0$，使得$h(D) \ge \frac{c \sqrt{|D|}}{\log |D|}$成立。
:::

::: exercise exr:ansg-heilbronn {level=3}
证明海布隆定理：若某个$L(s, \chi_1)$在$\rho$处有零点$\operatorname{Re} \rho > \frac12$，则$h(D) \to \infty$对$D \to -\infty$成立。对于$D < -4$，利用$r(n) = \sum_{d \mid n} \chi_D(d)$等于所有约化形式$(a, b, c)$中具有$a u^2 + b u v + c v^2 = n$的$(u, v)$的总数的一半。从两个角度研究$\sum_n \chi_1(n) r(n) n^{-\rho} e^{-n/|D|}$。
:::

::: exercise exr:ansg-class-number-sum {level=3}
证明：$\sum_{-X < D < 0} h(D) \sim \frac{c'}{3\pi} X^{3/2}$，其中 $c' = \prod_p \big( 1 - \frac{1}{p^2(p + 1)} \big)$ 是常数。对$L(1, \chi_D)$中不是平方数的那些项$n$，使用@thm:anch-polya-vinogradov。
:::

::: exercise exr:ansg-goldfeld {level=4 source=goldfeld1974}
本. 戈德菲尔德用一页纸证明了西格尔定理。设$\chi_1$有实零点$\beta$，并设$F$是四个函数的乘积。沿一条竖直线对$F(s + \beta) \frac{x^s}{s(s + 1) \cdots (s + 4)}$积分。不借助泰勒级数推导@thm:ansg-siegel。
:::

::: exercise exr:ansg-compute {level=2 compute=true}
对$-10^6 \le D < -4$中的判别式，找出$L(1, \chi_D) \log \log |D|$的十个最小值。你观察到了什么？
:::

::: exercise exr:ansg-lean {level=2 lean=true}
设对集合$I$中的所有$i$，都有$f(i) > 0$，并设$A$是一个命题。若$A$为真，则存在一个$C > 0$，使得对所有$i$都有$f(i) \ge C$。若$A$为假，则存在这样的$C$，使得除一个$i_0$外，对所有$i$都成立。在 Lean 中证明：存在$C > 0$，使得对所有$i$都有$f(i) \ge C$。证明中哪里用到了$A$的真假？
:::

## 谈谈它

- 你知道哪些定理说“存在一个常数”或“只有有限多个”？它们的证明能给出具体的数值吗？
- 若电脑在$[0.99, 1)$中对所有模$q \le 10^{10}$的实特征$\chi$都找不到$L(s, \chi)$的零点，本章哪些结论会变得更强？
- *项目：* 修改 Go 程序，使它统计把$n$写成一个质数加一个平方数乘以一个质数的方法数。猜测主项，并检验它。
