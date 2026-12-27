---
title: 练习
---

::: exercise exr:tay-polynomial-practice {level=1}
求每个函数在给定点处的泰勒多项式$T_3$。

1. $x^4$在$a = 1$处。
2. $1/x$在$a = 1$。
3. $\sqrt x$在$a = 4$。
4. $(1 + x)^{-2}$在$a = 0$。
:::

::: exercise exr:tay-cbrt-bound {level=1}
1. 求$\sqrt[3]{1 + x}$在0处的$T_2$。
2. 用@cor:tay-bound估计用$T_2(0.1)$近似$\sqrt[3]{1.1}$的误差。
3. 将误差界限与真实误差进行比较。计算器给出$\sqrt[3]{1.1} = 1.0322801\ldots$。
:::

::: exercise exr:tay-second-test-practice {level=1}
求每个函数的临界点，并用@thm:second-derivative-test判断哪些是局部极大值、哪些是局部极小值。说明在哪些点该判别法给不出结论。

1. $x^4 - 4x^3 + 4x^2$.
2. $x^3 - 3x$.
3. $x^5$.
4. $x^4$.
:::

::: exercise exr:tay-o-practice {level=1}
判断哪些命题在$x \to 0$时为真，并说明理由。

1. $x^3 + x^4 = o(x^2)$.
2. $x^2 = O(x^3)$.
3. $x^2/(1 + x) = O(x^2)$.
4. $|x|^{3/2} = o(x)$.
5. $o(x^2) + o(x^3) = o(x^3)$.
:::

::: exercise exr:tay-sin-cubic {level=2 source=spivak2008}
使用第16章中关于$\sin$的导数。

1. 证明：当$|x| \le 0.5$时，$|\sin x - (x - x^3/6)| \le 0.5^5/120 < 2.7 \times 10^{-4}$。
2. 计算器给出$\sin 0.5 = 0.4794255\ldots$。将$0.5$处的真实误差与误差界比较。
3. 为何界值使用五次方而非四次方？
:::

::: exercise exr:tay-limits {level=2}
用泰勒多项式和@thm:taylor-peano求极限。使用第16章中关于$\exp$、$\sin$和$\cos$的导数。

1. $\displaystyle\lim_{x \to 0} \frac{\sin x - x}{x^3}$.
2. $\displaystyle\lim_{x \to 0} \frac{1 - \cos x}{x^2}$.
3. $\displaystyle\lim_{x \to 0} \frac{\exp(x) - 1 - x}{x^2}$.
4. $\displaystyle\lim_{x \to 0} \frac{\sqrt[3]{1 + x} - 1 - x/3}{x^2}$.
:::

::: exercise exr:tay-derivatives-from-series {level=2}
1. 设$f(x) = 1/(1 + x^2)$。用@ex:tay-uniqueness求$f^{(10)}(0)$和$f^{(11)}(0)$。
2. 设$g(x) = x^2/(1 - x^3)$。用@prop:taylor-uniqueness求$g$在0处的泰勒多项式$T_9$，并求$g^{(8)}(0)$。
:::

::: exercise exr:tay-inequalities {level=2}
使用第16章中关于$\exp$、$\sin$和$\cos$的导数，用@thm:taylor-lagrange证明不等式。

1. 对所有实数$x$，有$\exp(x) \ge 1 + x$，仅当在0处取等号。
2. 对所有实数$x$，有$\cos x \ge 1 - x^2/2$。
3. 对所有$x \ge 0$，有$\sin x \ge x - x^3/6$。
:::

::: exercise exr:tay-compute-e {level=2 compute=true}
编写一个程序，计算$e$到小数点后50位，并给出已证明的误差界。

1. 计算精确分数$s_n = \sum_{k=0}^{n} 1/k!$，例如使用 Python 中的`fractions.Fraction`。
2. 使用@eq:tay-e-error求出最小的$n$，满足$3/(n+1)! < 10^{-51}$。
3. 打印$s_n$和$s_n + 3/(n+1)!$的小数，读出这两个数共同的$e$的前50位小数。
4. 说明为什么一般说来，误差界$3/(n+1)! < 10^{-50}$不足以确定第50位小数。
:::

::: exercise exr:tay-higher-test {level=3}
设$n \ge 2$，$f$在包含$c$的开区间上$n - 1$次可导，且设$f^{(n)}(c)$存在。设$f'(c) = f''(c) = \dots = f^{(n-1)}(c) = 0$和$f^{(n)}(c) \ne 0$。

1. 若$n$为偶数且$f^{(n)}(c) > 0$，证明$f$在$c$处有严格局部极小值。
2. 若$n$为偶数且$f^{(n)}(c) < 0$，证明$f$在$c$处有严格局部极大值。
3. 若$n$为奇数，证明$f$在$c$处没有极值。
4. 在 0 处对 $x^5 - x^4$ 和 $x^3 + x^5$ 应用该检验。
:::

::: exercise exr:tay-e-irrational {level=3}
这是傅里叶给出的证明：证明$e$是无理数。

1. 设 $s_n = \sum_{k=0}^{n} 1/k!$。证明对每个 $n$，$n!\, s_n$均为整数。
2. 用@eq:tay-e-error证明$0 < n!\,(e - s_n) < 3/(n + 1)$。
3. 设$e = p/q$，其中$p, q \ge 1$为整数。取$n = \max(q, 2)$代入2，得出矛盾。
:::

::: exercise exr:tay-log-series {level=3}
使用第16章中的对数$\ln$，知道$\ln 1 = 0$和$\ln'(x) = 1/x$（$x > 0$）。设$f(x) = \ln(1 + x)$定义在$(-1, \infty)$上。

1. 证明：当$k \ge 1$时，$f^{(k)}(x) = (-1)^{k-1} (k - 1)!\, (1 + x)^{-k}$，并求$T_n$在0处的表达式。
2. 用拉格朗日余项证明：当$0 \le x \le 1$时，$R_n(x) \to 0$（$n \to \infty$）。由此推出$\ln 2 = 1 - \tfrac12 + \tfrac13 - \tfrac14 + \cdots$。
3. 说明用这种论证，拉格朗日余项对$x = -0.9$不能给出$R_n(x) \to 0$。
4. 用柯西余项证明：当$-1 < x < 0$时$|R_n(x)| \le |x|^{n+1}/(1 + x)$，因而$R_n(x) \to 0$。
:::

::: exercise exr:tay-bump {level=3}
设$g(x) = \exp(-1/x)$（$x > 0$），且设$g(x) = 0$（$x \le 0$）。使用第16章中关于$\exp$的事实。

1. 证明$g$在$\mathbb{R}$上光滑，且对所有$k$有$g^{(k)}(0) = 0$。遵循@ex:tay-flat。
2. 证明$h(x) = g(x)\, g(1 - x)$在$(0, 1)$上光滑、正值，并在$(0, 1)$之外为零。
3. 证明$H(x) = g(x)/\big(g(x) + g(1 - x)\big)$光滑，且在$(-\infty, 0]$上$H = 0$，在$[1, \infty)$上$H = 1$，在$(0, 1)$上$0 < H < 1$。
:::

::: exercise exr:tay-borel {level=4 source=borel1895}
设$(a_k)_{k \ge 0}$为任意一列实数。证明存在一个在$\mathbb{R}$上光滑的函数$f$，使得对所有$k$都有$f^{(k)}(0) = a_k$。这是博雷尔于1895年提出的定理。函数$f$在0处的泰勒级数可能对所有$x \ne 0$都发散，例如$a_k = (k!)^2$的情况。
:::
