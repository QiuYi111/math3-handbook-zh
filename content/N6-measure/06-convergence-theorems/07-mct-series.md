---
title: 函数项级数
---

@prop:mct-series对非负函数项级数逐项积分，不需要任何条件。对正负项都有的级数，在支配收敛条件下有同样的规则。

::: corollary cor:mct-series-signed
设$g_1, g_2, \dots$可测，且$\sum_k \int |g_k| \, d\mu < \infty$。则对几乎每个$x$，级数$\sum_k g_k(x)$绝对收敛，其和可积，并且
$$ \int \sum_{k=1}^{\infty} g_k \, d\mu = \sum_{k=1}^{\infty} \int g_k \, d\mu . $$
:::

::: proof
设$G = \sum_k |g_k|$。由@prop:mct-series和$\int G = \sum_k \int |g_k| < \infty$，$G$可积，因而几乎处处有限（@prop:lint-finite-ae）。在$G(x) < \infty$处，级数绝对收敛。部分和$\sum_{k \le n} g_k$有包络$G$，所以由@thm:mct-dominated可以交换极限与积分。
:::

## 大二学生的梦想

认为$(a + b)^n = a^n + b^n$的学生是错的。但有一个看似犯同样错误、其实正确的等式：
$$ \int_0^1 x^{-x} \, dx = \sum_{n=1}^{\infty} n^{-n} = 1 + \frac14 + \frac1{27} + \frac1{256} + \cdots . $$
这被称为大二学生的梦想。@fig:mct-sophomore展示了两个方面。

::: figure fig:mct-sophomore {fig=n6-mct-sophomore width=0.95}
左：$x^{-x}$在$(0, 1]$上的图像。它从$1$出发，在$x = \frac1e$处达到最大值$e^{1/e} \approx 1.44$，再回到$1$。曲线下的面积是$1.29129$。右：$\sum_n n^{-n}$的部分和；六项之后，它与该面积相差不到$2 \cdot 10^{-6}$。
:::

::: proposition prop:mct-sophomore
$$ \int_0^1 x^{-x} \, dx = \sum_{n=1}^{\infty} \frac{1}{n^n} \approx 1.2912859971 . $$ {#eq:mct-sophomore}
:::

::: proof
在$(0, 1]$上，有$x^{-x} = e^{-x \ln x}$，且$-x \ln x \ge 0$。由指数级数得
$$ x^{-x} = \sum_{k=0}^{\infty} \frac{(-x \ln x)^k}{k!} , $$
一系列非负连续函数。因此 @prop:mct-series给出
$$ \int_0^1 x^{-x} \, dx = \sum_{k=0}^{\infty} \frac{1}{k!} \int_0^1 (-x \ln x)^k \, dx . $$
令$x = e^{-u}$，其中$u$从$\infty$到$0$，$dx = -e^{-u} \, du$。则$-x \ln x = u e^{-u}$；这些积分是非负连续函数的广义黎曼积分，与勒贝格积分一致（@thm:lint-improper）。再用$v = (k + 1) u$和伽马函数，
$$ \int_0^1 (-x \ln x)^k \, dx = \int_0^\infty u^k e^{-(k + 1) u} \, du = \frac{\Gamma(k + 1)}{(k + 1)^{k + 1}} = \frac{k!}{(k + 1)^{k + 1}} . $$
所以和是 $\sum_{k \ge 0} (k + 1)^{-(k + 1)} = \sum_{n \ge 1} n^{-n}$。
:::

该级数收敛很快。当$n > N$时，有$n^{-n} \le (N + 1)^{-n}$，所以前$N$项之后的余项不超过一个几何级数：
$$ \sum_{n > N} \frac{1}{n^n} \le \sum_{n > N} \frac{1}{(N + 1)^n} = \frac{1}{N (N + 1)^N} . $$ {#eq:mct-sophomore-tail}

::: algorithm alg:mct-sophomore (高二学生的梦想两边)
1. 给定项数$N$和条带数$M$时
2. 置$S = \sum_{n=1}^{N} n^{-n}$，$T = \frac{1}{N (N + 1)^N}$
3. 以中点$x_i = (i + \frac12) h$置$h = \frac1M$，$Q = h \sum_{i=0}^{M - 1} x_i^{-x_i}$
4. 返回$S$、对$\sum_n n^{-n} - S$的界$T$以及中点和$Q$
:::

$N = 1, \dots, 6$的部分和依次为$1$、$1.25$、$1.287037$、$1.290943$、$1.291263$、$1.291285$。取$N = 12$时，界$T$小于$10^{-14}$。中点和收敛更慢：当$M = 10, 100, 1000$时，它们的误差约为$2.0 \cdot 10^{-3}$、$2.9 \cdot 10^{-5}$和$3.8 \cdot 10^{-7}$。$x^{-x}$的导数在$0$处有对数奇点，所以$M$每扩大$10$倍，误差只缩小约$70$倍，而不是$100$倍。Go 程序包`limits`执行这些步骤，其测试把两边与$1.2912859970626636$对照。

## 博雷尔-坎托利引理一

对指标函数组成的级数积分，可给出 P1 中一个结果的简短证明（@thm:borel-cantelli-first）。对集合$A_1, A_2, \dots$，集合$\limsup_n A_n$由属于无穷多个$A_n$的点组成。

::: proposition prop:mct-borel-cantelli
设$A_1, A_2, \dots \in \mathcal{A}$，且$\sum_n \mu(A_n) < \infty$。则$\mu(\limsup_n A_n) = 0$：几乎每个点只属于有限个$A_n$。
:::

::: proof
设$C = \sum_n \mathbf{1}_{A_n}$。则$C(x)$数出包含$x$的集合$A_n$的个数，且$\limsup_n A_n = \{C = \infty\}$。由@prop:mct-series得$\int C \, d\mu = \sum_n \mu(A_n) < \infty$。所以由@prop:lint-finite-ae，$C < \infty$几乎处处成立。
:::

证明比 P1 给出更多：计数的积分$\int C \, d\mu$等于$\sum_n \mu(A_n)$。在概率测度下，它就是包含一个点的集合的平均个数。@fig:mct-borel-cantelli画出了两列在圆周$[0, 1)$上首尾相接的弧的计数。

::: figure fig:mct-borel-cantelli {fig=n6-mct-borel-cantelli width=0.95}
计数$C_K(x) = \sum_{n \le K} \mathbf{1}_{A_n}(x)$对应$K = 5, 20, 60$，用于在$[0, 1)$上首尾相接的弧$A_n$，第一段从$0$开始。左：弧长为$\frac{1}{n^2}$的弧。总长为$\frac{\pi^2}{6} \approx 1.64$，所以它们绕一圈后停止，且对每个$K$都有$C_K \le 2$。右：弧长为$\frac1n$的弧。总长为无穷，所以它们一圈接一圈地绕，每个点处$C_K$的增长与$\ln K$类似。
:::

::: check chk:mct-series
1. 用@cor:mct-series-signed把$\int_0^1 \sum_{k \ge 1} \frac{(-1)^k x^k}{k^2} \, dx$表成级数。
2. 要使误差小于$10^{-9}$，用界@eq:mct-sophomore-tail需要$\sum n^{-n}$的多少项？
3. 设$A_n = [0, \frac1n]$含于$[0, 1]$。$\sum_n m(A_n)$有限吗？求$\limsup_n A_n$及其测度。
:::
