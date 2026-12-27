---
title: 练习
---

::: exercise exr:irrt-cubic {level=1}
设 $f = x^3 - 2x + 7$。

1. 列出可能的有理根，并证明其中没有一个根。由此得出$f$在$\mathbb{Q}$上不可约。
2. 再通过模 5 约化证明$f$不可约。
3. 证明$f$模 2 和模 3 都有根，所以这两个素数没有帮助。
:::

::: exercise exr:irrt-eisenstein-check {level=1}
证明$3x^5 + 15x + 10$在 5 处是艾森斯坦多项式。解释它为何在 2 和 3 处不是。它在$\mathbb{Z}[x]$中不可约吗？
:::

::: exercise exr:irrt-f2-quartic {level=1}
在$\mathbb{F}_2$上：

1. 证明$x^4 + x + 1$不可约；
2. 分解$x^4 + x^2 + 1$；
3. 分解$x^4 + x^3 + x + 1$。
:::

::: exercise exr:irrt-x4-plus-1-q {level=2}
不使用艾森斯坦判别法证明$x^4 + 1$在$\mathbb{Q}$上不可约。证明它没有有理根。然后假设$x^4 + 1 = (x^2 + ax + b)(x^2 + cx + d)$，其中$a, b, c, d$是整数，比较系数，导出矛盾。为什么可以假设系数是整数？
:::

::: exercise exr:irrt-artin-schreier-root {level=2}
设$p$是素数，$a \in \mathbb{F}_p$满足$a \neq 0$。证明$x^p - x - a$在$\mathbb{F}_p$中没有根。由此得出$x^2 + x + 1$在$\mathbb{F}_2$上不可约，$x^3 - x - 1$在$\mathbb{F}_3$上不可约。
:::

::: exercise exr:irrt-cubics-f3 {level=2}
通过找根，列出$\mathbb{F}_3$上的首一不可约三次多项式。检查共有$N_3(3) = 8$个。由@prop:irrt-frobenius-product，它们的乘积是$(x^{27} - x)/(x^3 - x)$。检查次数相符。
:::

::: exercise exr:irrt-quintic {level=2 compute=true}
设 $f = x^5 - 5x + 12$。

1. 证明$f$没有有理根。
2. 证明$f$在任何素数处都不是艾森斯坦多项式。
3. 将$f$模 3 约化，并分解所得结果。解释为什么素数 3 不能证明不可约性。
4. 用包中的函数`FactorDegrees`证明$f$模 7 不可约，并得出$f$在$\mathbb{Q}$上不可约。
:::

::: exercise exr:irrt-phi9 {level=2}
设 $\Phi_9(x) = x^6 + x^3 + 1 = \Phi_3(x^3)$。

1. 计算$\Phi_9(x + 1)$，并证明它在 3 处是艾森斯坦多项式。
2. 证明对每个素数$p$和$k \geq 1$，都有$\Phi_{p^k}(x) = \Phi_p(x^{p^{k-1}})$，且$\Phi_{p^k}(x + 1) \equiv x^{\varphi(p^k)}$模$p$。
3. 证明 $\Phi_{p^k}(1) = p$，并得出 $\Phi_{p^k}$在 $\mathbb{Q}$上不可约。
:::

::: exercise exr:irrt-non-monic-mod-p {level=2}
1. 通过模 2 约化证明$5x^3 + 8x^2 + 3x + 15$在$\mathbb{Q}$上不可约。
2. 多项式$3x^2 + 7x + 2$是可约的。将它因式分解，模 3 约化，并解释为什么@thm:irrt-mod-p不适用。
3. 设$f$是本原的，假设$p$整除$f$的首项系数，且$\overline{f}$是不可约的$\deg f - 1$次多项式。证明$f$不可约，或有一个一次因式。
:::

::: exercise exr:irrt-degree-patterns {level=2}
$\mathbb{Z}[x]$中一个 7 次首一多项式$f$，模 2 的因式次数为$3, 4$，模 3 为$1, 6$，模 5 为$1, 2, 4$。

1. 证明 $f$ 是不可约的。
2. 如果只知道模 2 和模 5 的数据，那么$f$的因式可能的次数是多少？
3. 给出一个 4 次首一多项式模两个素数的因式次数，使得每个素数单独都不能证明它不可约，但两个合起来能证明。
:::

::: exercise exr:irrt-eisenstein-domain {level=3}
设$R$是一个唯一分解整环，其分式域为$K$，设$\pi$是$R$中的素元。

1. 陈述并证明$R[x]$中$f = a_n x^n + \dots + a_0$在$\pi$处的艾森斯坦判别法。用整环$R/(\pi)$代替$\mathbb{F}_p$。
2. 设$F$是一个域。证明对任意$n \geq 1$，$x^n - y$在$F[x, y] = (F[y])[x]$中不可约。
3. 证明$x^2 + y^2 - 1$在$\mathbb{Q}[x, y]$中不可约。使用$\mathbb{Q}[y]$中的素元$y - 1$。
:::

::: exercise exr:irrt-count-formula {level=3}
莫比乌斯函数满足$\mu(1) = 1$；当$d$是$k$个不同素数的乘积时，为$\mu(d) = (-1)^k$；否则为$\mu(d) = 0$。莫比乌斯反演是说：若对所有$n \geq 1$都有$g(n) = \sum_{d \mid n} h(d)$，则$h(n) = \sum_{d \mid n} \mu(d) g(n/d)$。

1. 证明 $N_p(n) = \frac{1}{n} \sum_{d \mid n} \mu(d) p^{n/d}$。
2. 用公式计算$N_2(12)$和$N_3(6)$。
3. 推导出对每个素数$p$，$\sum_{d \mid n} \mu(d) p^{n/d}$都能被$n$整除。这对素数$n$说明了什么？
:::

::: exercise exr:irrt-biquadratic {level=3}
设$f = x^4 - 10x^2 + 1$，这是以$\sqrt 2 + \sqrt 3$为根的多项式。

1. 证明$f$在$\mathbb{Q}$上不可约。先排除有理根，再分解$(x^2 + ax + b)(x^2 + cx + d)$$\mathbb{Z}$上的因式。
2. 证明 $f = (x^2 - 1)^2 - 8x^2 = (x^2 + 1)^2 - 12x^2 = (x^2 - 5)^2 - 24$。
3. 证明$f$对每个素数都可约。对$2$、$3$和$6$这些数使用@lem:irrt-squares。
:::

::: exercise exr:irrt-artin-schreier {level=3}
设$p$是素数，$a \neq 0$在$\mathbb{F}_p$中，且$f = x^p - x - a$。

1. 设$\alpha$是$f$在包含$\mathbb{F}_p$的域$K$中的根（@cor:rquo-root-exists）。证明对每个$c \in \mathbb{F}_p$，$\alpha + c$都是根，且$f = \prod_{c \in \mathbb{F}_p} (x - \alpha - c)$在$K[x]$中成立。
2. 假设$f = gh$代入$\mathbb{F}_p[x]$，其中$g$为次数为$k$的首一多项式，$1 \leq k < p$。考察$g$中$x^{k-1}$的系数，并证明$\alpha \in \mathbb{F}_p$。
3. 得出@exr:irrt-artin-schreier-root可知$f$在$\mathbb{F}_p$上不可约。因此$x^5 - x - 1$对模5不可约。
:::

::: exercise exr:irrt-schonemann {level=4 source=schonemann1846}
施诺伦在艾森斯坦之前四年就发现了这一判别法，当时他在研究模素数幂的同余。

1. 设$f \in \mathbb{Z}[x]$为首一多项式，次数为$n$，且有$f = (x - a)^n + pF$，其中$\deg F < n$和$p \nmid F(a)$。证明$f(x + a)$在$p$处是艾森斯坦多项式。反之，证明每一个首一艾森斯坦多项式都具有这种形式，其中$a = 0$。
2. 证明施诺伦的一般形式。设$f \in \mathbb{Z}[x]$为首一多项式，设$\varphi \in \mathbb{Z}[x]$为首一多项式，且$\overline{\varphi}$在模$p$下不可约。假设$f = \varphi^n + pF$，其中$\overline{\varphi}$不能整除$\overline{F}$。则$f$在$\mathbb{Q}$上不可约。将一个因式写为$g = \varphi^s + pG$。
3. 把第2问应用于$f = (x^2 + 1)^2 + 3x$，取$p = 3$。
:::

::: exercise exr:irrt-lemniscate {level=4 source=eisenstein1850}
艾森斯坦提出了他对高斯整数$\mathbb{Z}[i]$以及对$\mathbb{Z}$的判别法，因为他需要用这个判别法来处理把双纽线分成等长弧的方程。利用@exr:irrt-eisenstein-domain的结果，以及$\mathbb{Z}[i]$是唯一分解整环这一事实（第四章）。

1. 证明$x^n - (2 + i)$在$\mathbb{Q}(i)$上不可约，对每一个$n \geq 1$成立。
2. 证明$x^4 + 1$在$\mathbb{Z}[i]$上可约。然后检验平移后的多项式$x^4 + 4x^3 + 6x^2 + 4x + 2$在高斯素元$1 + i$处不是艾森斯坦多项式，尽管它在$2$处关于$\mathbb{Z}$是艾森斯坦多项式。
3. 证明$x^2 - 3$在$\mathbb{Q}(i)$上不可约，使用关于高斯素数的艾森斯坦论证。
:::

::: exercise exr:irrt-count-compute {level=2 compute=true}
1. 使用`CountIrreducible`和`GaussCount`，对$n \leq 16$计算$N_2(n)$，对$n \leq 9$计算$N_3(n)$。这两个函数一致吗？
2. 对每种情况，计算$n N_p(n) / p^n$，并与@cor:irrt-exists的界限进行比较。
3. `CountIrreducible`的运行时间随$n$如何增长？估计$N_2(24)$的运行时间。
:::

## 讨论

- 对$p$取模将关于无限环$\mathbb{Z}[x]$的问题转化为一个有限问题。和朋友讨论其他在$\mathbb{Z}$上问题通过取模素数来解决的例子。
- 艾森斯坦判别法看起来像是个技巧。在通过约化给出证明之后，向朋友解释它为什么是自然的，以及@fig:irrt-eisenstein-newton所描绘的图景说明了什么。
- 多项式$x^4 + 1$在每个素数模下都能因式分解，但在$\mathbb{Q}$上不能。讨论这说明模素数计算有哪些局限，以及扎森豪斯因式分解算法如何应对这种情况。
- 一个小项目：计算$x^5 - x - 1$、$x^5 - 5x + 12$和$x^4 + 1$对不超过1000的所有素数的因式次数，并统计每种模式出现的次数。寻找频率中的规律。
