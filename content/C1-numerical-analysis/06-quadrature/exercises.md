---
title: 练习
---

::: exercise exr:qdr-central-sin {level=1}
计算$\frac{\sin(1 + h) - \sin(1 - h)}{2h}$在$h = 0.1$、$0.01$和$0.001$时的中心差分，以及它相对于$\cos 1$的误差。验证误差接近$-\frac{h^{2}}{6} \cos 1$，与@prop:qdr-central-error的预测相符。
:::

::: exercise exr:qdr-midpoint-degree {level=1}
在$[a, b]$上的中点法则是$(b - a) f(\frac{a + b}{2})$。

1. 求其精确度。
2. 证明在变量代换至$[-1, 1]$后，它变为一个节点的高斯-勒让德公式。
:::

::: exercise exr:qdr-two-point-gauss {level=1}
两个节点的高斯-勒让德公式为 $f(-1/\sqrt{3}) + f(1/\sqrt{3})$。

1. 直接计算验证它对$1, x, x^{2}, x^{3}$成立。
2. 将其应用于$x^{4}$，并与$\int_{-1}^{1} x^{4} = \frac{2}{5}$进行比较。
3. 将它用于$e^{x}$，求误差。
:::

::: exercise exr:qdr-second-difference-step {level=2}
二阶差分$\frac{f(x + h) - 2f(x) + f(x - h)}{h^{2}}$近似$f''(x)$。

1. 在@prop:qdr-best-step和$\lvert f^{(4)} \rvert \le M_4$的假设下，证明计算值的误差最多为$\frac{M_4 h^{2}}{12} + \frac{4 \varepsilon M_0}{h^{2}}$。
2. 找出最佳步长和最小界限。证明该界限的量级为$\sqrt{\varepsilon}$。
3. 在双精度下，计算$e^{x}$在$1$处的值。
:::

::: exercise exr:qdr-open-two {level=2}
将$[a, b]$分成三段，每段宽$h$，以两个内点$a + h$和$a + 2h$为节点。

1. 求插值公式。证明它等于 $\frac{3h}{2} \bigl( f(a + h) + f(a + 2h) \bigr)$。
2. 求其精确度。
3. 求其在$[0, 3]$上的佩亚诺核（Peano kernel）的一阶核，证明它保持一正负号，并推导出$E(f) = \frac{3h^{3}}{4} f''(\xi)$。
:::

::: exercise exr:qdr-midpoint-kernel {level=2}
求中点法则在$[0, 1]$上的一阶佩亚诺核。证明当$t \le \frac{1}{2}$时它为$\frac{t^{2}}{2}$，当$t \ge \frac{1}{2}$时它为$\frac{(1 - t)^{2}}{2}$，且$\int_0^1 K = \frac{1}{24}$，由此推出$E(f) = \frac{1}{24} f''(\xi)$。
:::

::: exercise exr:qdr-simpson-kernel {level=2}
1. 对$[-1, 1]$上的辛普森法则，证明三阶核当$0 \le t \le 1$时为$K(t) = -\frac{(1 - t)^{3}(1 + 3t)}{72}$。
2. 证明$K$是偶函数，且$\int_{-1}^{1} K = -\frac{1}{90}$。
:::

::: exercise exr:qdr-bernoulli-small {level=2}
1. 使用@eq:qdr-bernoulli-recurrence计算$B_1, B_2, B_3, B_4$。
2. 由$B_4(x) = \sum_j \binom{4}{j} B_j x^{4 - j}$求出$B_4(x)$，并验证$\int_0^1 B_4 = 0$。
3. 继续递推，求出$B_6$。
:::

::: exercise exr:qdr-three-point-gauss {level=2}
1. 求$P_3(x) = \frac{1}{2}(5x^{3} - 3x)$的零点。
2. 利用对称性，由$1$和$x^{2}$的矩方程求出权重。
3. 将规则应用于$\int_{-1}^{1} e^{x} \, dx$，找出错误。
:::

::: exercise exr:qdr-gauss-weights {level=2}
@prop:qdr-gauss-weights-positive给出$w_j = \int \omega \ell_j^{2}$，插值型求积公式的定义给出$w_j = \int \omega \ell_j$。

1. 用$n = 2$检验两个高斯–勒让德公式。
2. 对$[-1, 1]$上的辛普森法则，计算$\int_{-1}^{1} \ell_0$和$\int_{-1}^{1} \ell_0^{2}$，其中$\ell_0$是节点$-1$的基函数。它们为什么不同？
:::

::: exercise exr:qdr-adaptive-hand {level=2}
手动或用计算器，按@alg:qdr-adaptive-simpson计算$\int_0^1 \sqrt{x} \, dx = \frac{2}{3}$，容差取$\mathit{tol} = 10^{-3}$，迭代两级。

1. 计算$S_1$和$S_2$在$[0, 1]$上的值，并判断是否需要再分。
2. 对$[0, \frac{1}{2}]$和$[\frac{1}{2}, 1]$做同样的计算，容差取$5 \cdot 10^{-4}$，并得出结果。
3. 比较真实误差与容差，并用@eq:qdr-adaptive-estimate解释二者的差别。
:::

::: exercise exr:qdr-midpoint-euler-maclaurin {level=3}
设$M_n(f) = h \sum_{k = 0}^{n - 1} f(a + (k + \frac{1}{2})h)$为带有$h = (b - a)/n$的复合中点法则。

1. 证明$M_n = 2T_{2n} - T_n$。
2. 利用@thm:qdr-euler-maclaurin证明
$$ M_n(f) - \int_a^b f = \sum_{k = 1}^{m} \frac{(2^{1 - 2k} - 1) B_{2k}}{(2k)!} \, h^{2k} \bigl( f^{(2k - 1)}(b) - f^{(2k - 1)}(a) \bigr) + R , $$
其中$\lvert R \rvert \le 3 C_m (b - a) h^{2m} \max \lvert f^{(2m)} \rvert$。
3. 推导可知，中点法则和梯形法则的主导误差符号相反，且前者是后者的二分之一。
:::

::: exercise exr:qdr-no-degree-2n {level=3}
1. 证明：在$[a, b]$上，任何以正权函数$\omega$加权的$n$节点求积公式$\sum_{j = 1}^{n} w_j f(x_j)$都不能对所有次数不超过$2n$的多项式精确。
2. 证明：若一个$n$节点求积公式对次数不超过$2n - 1$的多项式精确，则其节点多项式$\prod_j (x - x_j)$与所有次数小于$n$的多项式正交，所以该公式是高斯求积公式。
:::

::: exercise exr:qdr-golub-welsch-weights {level=3}
证明@prop:qdr-golub-welsch中的权重公式。

1. 对$k, l < n$中的$\pi_k \pi_l$应用高斯求积公式，并证明元素为$P_{kj} = \sqrt{w_j} \, \pi_k(x_j)$的矩阵$P$满足$P P^{T} = I$。
2. 推导出$P^{T} P = I$，从而得到$w_j \sum_{k = 0}^{n - 1} \pi_k(x_j)^{2} = 1$。
3. 由此对单位特征向量$v^{(j)} = \pi(x_j)/\lVert \pi(x_j) \rVert$推出$w_j = (\int \omega) (v^{(j)}_1)^{2}$。
:::

::: exercise exr:qdr-complex-step-error {level=3}
设$f$在圆盘$\lvert z - x \rvert < r$内解析，在那里满足$\lvert f \rvert \le M$，并在实轴上取实值。

1. 证明：当$0 < h < r$时，$\operatorname{Im} f(x + ih)/h = f'(x) - \frac{h^{2}}{6} f'''(x) + \frac{h^{4}}{120} f^{(5)}(x) - \dots$。
2. 利用柯西估计$\lvert f^{(k)}(x) \rvert \le M k!/r^{k}$，证明误差至多为$\frac{M h^{2}}{r^{3}(1 - h^{2}/r^{2})}$。
:::

::: exercise exr:qdr-gauss-vs-cc-source {level=4 source=trefethen2008}
阅读特雷费滕关于高斯求积与克伦肖–柯蒂斯求积的论文。用混叠解释为什么对在伯恩斯坦椭圆内解析的函数，克伦肖–柯蒂斯求积几乎和高斯求积一样精确，并用$\rho$给出两种求积公式的误差界。
:::

::: exercise exr:qdr-jacobi-source {level=4 source=golub1969}
阅读戈卢布与韦尔施的论文。写出$[0, \infty)$上拉盖尔权$e^{-x}$和实轴上埃尔米特权$e^{-x^{2}}$的雅可比矩阵，并计算它们在$n = 10$时的高斯求积公式。解释为什么只需用特征向量的第一个分量。
:::

::: exercise exr:qdr-compute-gauss-cc {level=2 compute=true}
运行包`quad`的 Go 示例。它打印$\int_{-1}^{1} \frac{dx}{1 + 16x^{2}} = \frac{1}{2} \arctan 4$用$n$节点高斯–勒让德求积和$n + 1$点克伦肖–柯蒂斯求积的误差。

1. 将表格延伸至$n = 64$和$128$。
2. $f$的极点在$\pm i/4$。求经过这些极点的伯恩斯坦椭圆的参数$\rho$，并比较两种误差按$\rho^{-2n}$和$\rho^{-n}$的衰减。
:::

## 讨论

- 朋友说：“辛普森法则对三次多项式是精确的，两节点高斯求积对三次多项式也是精确的，所以它们一样好。”你怎么回答？
- 为何一个在每一道测试积分题上都正确的自适应程序仍无法提供保证？什么证据会使你相信它的答案？
- 有限差分会损失一半的有效数字，而复步法不会损失任何有效数字。为什么复步法不被普遍使用？
- 小项目：编写一个自适应高斯–克朗罗德程序，使用 7 节点与 15 节点的一对公式，并维护一个全局区间列表，节点和权重取自已发表的数据表。用 Go 测试中的五个积分和@fig:qdr-spike-miss中的尖峰，把它与自适应辛普森法进行比较。
