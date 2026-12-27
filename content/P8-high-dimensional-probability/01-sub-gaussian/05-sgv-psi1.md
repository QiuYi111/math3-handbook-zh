---
title: 高斯变量的平方
---

高斯向量长度的平方是平方和。但标准高斯变量$g$的平方不是子高斯的。它的尾部为$\mathbb{P}(g^2 \ge t) = \mathbb{P}(|g| \ge \sqrt{t})$，按$e^{-t/2}$衰减。其矩生成函数$(1 - 2\lambda)^{-1/2}$在$\lambda \ge \frac{1}{2}$时为无穷大。所以@thm:sgv-equivalence的陈述 (4) 不可能对所有$\lambda$都成立。那么对小的$\lambda$，能成立什么？

## 第二范数

::: definition def:sgv-psi1 (次指数范数) {lean="none: Mathlib has no Orlicz norm"}
设$X$是实随机变量。$X$的**次指数范数**是
$$ \lVert X \rVert_{\psi_1} = \inf\Big\{ s > 0 : \mathbb{E}\exp\Big(\frac{|X|}{s}\Big) \le 2 \Big\} , $$
如果没有这样的$s$，其值为$\infty$。称$X$是次指数的，如果$\lVert X \rVert_{\psi_1} < \infty$。
:::

和前面一样，下确界为正且有限时能够达到。把$e^x$换成$e^{x^2}$，按@prop:sgv-norm的证明，$\lVert \cdot \rVert_{\psi_1}$是一个范数，$\lVert X - \mathbb{E}[X] \rVert_{\psi_1} \le 2\lVert X \rVert_{\psi_1}$成立，并且由$|X| \le M$得到$\lVert X \rVert_{\psi_1} \le M/\log 2$。

::: example ex:sgv-exponential (指数定律)
设$X$服从均值为1的指数分布。对于$s > 1$，得到$\mathbb{E}[e^{X/s}] = \int_0^\infty e^{-x(1 - 1/s)}\,dx = \frac{s}{s - 1}$，当$s = 2$时其值为2。因此$\lVert X \rVert_{\psi_1} = 2$。各阶矩为$\mathbb{E}[X^p] = \Gamma(p + 1)$，所以$\lVert X \rVert_{L^p}$的增长方式类似于$p/e$。
:::

::: proposition prop:sgv-psi1 (次指数尾部的四种描述) {lean="none: Mathlib has no Orlicz norm"}
设$X$为一个随机变量。对于$K > 0$考虑下列陈述

1. $\mathbb{P}(|X| \ge t) \le 2e^{-t/K}$ 对所有 $t \ge 0$；
2. $\lVert X \rVert_{L^p} \le Kp$ 对所有实数 $p \ge 1$ 成立；
3. $\mathbb{E}\exp(|X|/K) \le 2$，即 $\lVert X \rVert_{\psi_1} \le K$；
4. 对所有满足$|\lambda| \le \frac{1}{K}$的$\lambda$，有$\mathbb{E}[e^{\lambda X}] \le e^{K^2\lambda^2}$。\

这里，由（3）取$K$得（1），由（1）取$2K$得（2），由（2）取$2eK$得（3），由（1）取$3K$得（3）。若$\mathbb{E}[X] = 0$，则由（3）取$K$得（4）。若（4）在$K$时成立，则$\mathbb{E}[X] = 0$，且（1）在$\frac{5}{2}K$时成立。
:::

（1）、（2）、（3）之间的步骤就是@thm:sgv-equivalence中的步骤，只需用$t$代替$t^2$。从（3）到（4）的步骤有不同的证明，伯恩斯坦不等式正是以此为基础。

::: proof
若$\mathbb{E}[X] = 0$，则（3）可推出（4）。令$u = |X|/K$和$\tau = |\lambda|K \le 1$。在指数级数中，满足$k \ge 2$的幂项$\tau^k$均不超过$\tau^2$，所以
$$ e^{\lambda X} - 1 - \lambda X \le \sum_{k \ge 2} \frac{\tau^ku^k}{k!} \le \tau^2 \sum_{k \ge 2} \frac{u^k}{k!} \le \tau^2(e^u - 1) . $$
取均值。$\lambda X$项的均值为0，由（3）得$\mathbb{E}[e^u - 1] \le 1$。所以$\mathbb{E}[e^{\lambda X}] \le 1 + \tau^2 \le e^{\tau^2} = e^{K^2\lambda^2}$。

其他步骤见@exr:sgv-psi1-proof的解答。
:::

## 平方与乘积

::: lemma lem:sgv-product (平方与乘积) {lean="none: Mathlib has no Orlicz norm"}
设$X$和$Y$是同一个概率空间上的随机变量。则
$$ \lVert X^2 \rVert_{\psi_1} = \lVert X \rVert_{\psi_2}^2 , \qquad \lVert XY \rVert_{\psi_1} \le \lVert X \rVert_{\psi_2}\,\lVert Y \rVert_{\psi_2} , $$
如果右边的两个范数都是有限的。
:::

::: proof
第一个结论就是定义：$\mathbb{E}\exp(X^2/s^2) \le 2$说明$s$对$\lVert X \rVert_{\psi_2}$是可容许的，也说明$s^2$对$\lVert X^2 \rVert_{\psi_1}$是可容许的。对于第二个结论，设$a$和$b$分别是$X$和$Y$的范数。若其中一个是0，则$XY = 0$几乎必然成立。否则$\frac{|XY|}{ab} \le \frac{X^2}{2a^2} + \frac{Y^2}{2b^2}$，由柯西-施瓦茨不等式可得
$$ \mathbb{E}\exp\Big(\frac{|XY|}{ab}\Big) \le \mathbb{E}\Big[e^{X^2/(2a^2)}\,e^{Y^2/(2b^2)}\Big] \le \Big(\mathbb{E}\,e^{X^2/a^2}\Big)^{1/2}\Big(\mathbb{E}\,e^{Y^2/b^2}\Big)^{1/2} \le \sqrt{2}\,\sqrt{2} = 2 . $$
:::

该引理不要求独立性。例如，$\lVert g^2 \rVert_{\psi_1} = \frac{8}{3}$，而通过中心化可得$\lVert g^2 - 1 \rVert_{\psi_1} \le \frac{16}{3}$。

每个次高斯变量都是次指数的，因为$\lVert X \rVert_{\psi_1} = \lVert X \cdot 1 \rVert_{\psi_1} \le \lVert X \rVert_{\psi_2}/\sqrt{\log 2}$。反之不成立。像$g^3$这样的变量甚至不是次指数的。

::: check chk:sgv-psi1
1. 设$X$服从指数分布，其均值为$\mu$。求$\lVert X \rVert_{\psi_1}$和$\lVert \sqrt{X} \rVert_{\psi_2}$。
2. 设$g$和$g'$是相互独立的标准高斯变量。估计$\lVert gg' \rVert_{\psi_1}$和$\mathbb{P}(|gg'| \ge t)$的上界。
:::
