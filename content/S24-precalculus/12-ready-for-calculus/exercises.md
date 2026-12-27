---
title: 练习
---

::: exercise exr:rfc-sketch-xex {level=1}
借助表格画出$y = x e^{-x}$，表格中取$x = -1, 0, 0.5, 1, 2, 3, 5$。
:::

::: exercise exr:rfc-sketch-rational {level=2}
画出 $y = \frac{x}{x^2 + 1}$。证明它是奇函数，两端趋于 0，且满足 $|y| \le \frac12$，仅在 $x = \pm 1$ 处取等。
:::

::: exercise exr:rfc-domain-hunt {level=2}
@sec:nfo-domain-hunt 求出了 $f(x) = \frac{\ln(4 - x^2)}{x - 1}$ 的定义域。完成草图：找出 $f$ 的零点及其符号，并分析其在 $x = -2$、$x = 1$ 和 $x = 2$ 附近的行为。
:::

::: exercise exr:rfc-ellipse-hyperbola {level=1}
借助表格画出$\frac{x^2}{9} - \frac{y^2}{4} = 1$，表格中取$x = 3, 4, 5, 6$，并与@fig:rfc-ellipse比较。
:::

::: exercise exr:rfc-bisect-cubic {level=1}
证明$x^3 = x + 1$在$[1, 2]$中有解，并进行五步二分法计算。
:::

::: exercise exr:rfc-steps {level=1}
在$[0, 4]$上用二分法，多少步能保证中点距离零点不超过$10^{-4}$？不超过$10^{-8}$？
:::

::: exercise exr:rfc-count-roots {level=2}
$e^x = 3x$有多少个解？找出长度为$0.1$的区间，使这些解包含在其中。
:::

::: exercise exr:rfc-iterate {level=2}
方程$x e^x = 1$可写作$x = e^{-x}$。从$x_0 = 0.5$开始，迭代$x_{n+1} = e^{-x_n}$六步。各项是从哪一侧趋近于$0.567$？请用蛛网图说明。
:::

::: exercise exr:rfc-secant-3x {level=1}
计算$h = \pm 0.1$和$h = \pm 0.01$时的割线斜率$\frac{3^h - 1}{h}$。$y = 3^x$在0处的斜率介于哪两个数之间？
:::

::: exercise exr:rfc-secant-sym {level=2}
证明对称斜率$\frac{2^h - 2^{-h}}{2h}$是$s(h)$与$s(-h)$的平均值。计算$h = 0.1$中的值。为何它更接近$\ln 2$而非任一值？
:::

::: exercise exr:rfc-area-x2 {level=2}
利用$1^2 + 2^2 + \cdots + n^2 = \frac{n(n + 1)(2n + 1)}{6}$求出曲线$y = x^2$在$[0, 1]$上的右端点和$R_n$，并求它的极限。然后用割线斜率验证面积函数$A(x) = \frac{x^3}{3}$的斜率为$x^2$。
:::

::: exercise exr:rfc-area-ex {level=3}
证明：曲线$y = e^x$在$[0, 1]$上、分成$n$条时的左端点和为$\frac{e - 1}{n\left(e^{1/n} - 1\right)}$。利用@thm:rfc-five说明它趋于$e - 1$。
:::

::: exercise exr:rfc-approx-mental {level=1}
用线性近似法估算，并与计算器结果比较：$\sqrt{4.2}$，$\sqrt{8.9}$，$1.003^{10}$，$e^{-0.02}$，$\ln 0.97$，$\sin 0.05$。
:::

::: exercise exr:rfc-cube-root {level=2}
把$1 + \frac{x}{3}$立方，证明在0附近$(1 + x)^{1/3} \approx 1 + \frac{x}{3}$。用它估计$\sqrt[3]{28}$和$\sqrt[3]{1.06}$。
:::

::: exercise exr:rfc-tangent-at-4 {level=2}
求$\sqrt{x}$在$x = 4$处的线性近似。证明：对$h \ge 0$，当$x = 4 + h$时，它的误差不超过$\frac{h^2}{64}$，并用它估计$\sqrt{4.41}$。
:::

::: exercise exr:rfc-rule-70 {level=3}
钱每年增长$r\%$。70法则指出，它大约在$\frac{70}{r}$年后翻倍。使用@thm:rfc-five的第5部分，说明真正的翻倍时间$n = \frac{\ln 2}{\ln(1 + r/100)}$满足$\frac{69.3}{r} \le n \le \frac{69.3}{r} + 0.7$。验证该结果适用于$r = 2, 5, 10$。
:::

::: exercise exr:rfc-hump-general {level=3}
设$k \ge 1$为一个整数。证明$x^k e^{-x}$在$[0, k]$上递增，在$[k, \infty)$上递减，因此在$x \ge 0$上的最大值为$\frac{k^k}{e^k}$。在同一坐标系中画出$k = 1, 2, 3$的曲线。
:::

::: exercise exr:rfc-log-area {level=4}
在点$1, q, q^2, \ldots, q^n = 2$处把$[1, 2]$分成$n$条带，其中$q = 2^{1/n}$。证明：以$y = \frac1x$为顶、取右端高度所得的各矩形，面积之和为$n\left(1 - 2^{-1/n}\right) = s(-\tfrac1n)$；取左端高度所得的各矩形，面积之和为$s(\tfrac1n)$。由此推出：$\frac1x$从 1 到 2 下方的面积是$\ln 2$。
:::

## 讨论

1. 绘图程序一秒就能画出$x^2 e^{-x}$。手绘草图能提供什么屏幕没有的东西？
2. 二分法永远不会失败，而迭代法有时会失败。为何人们还要使用迭代法？
3. 工程师写出 $\sin\theta \approx \theta$ 下方 $10^\circ$。这个误差小吗？

项目：画出曲线 $y = x^x = e^{x\ln x}$ 对应 $x > 0$。绘制其草图，通过表格找出最低点（位于 $x = \frac1e$，函数值为 $0.6922$）。用二分法求解 $x^x = 2$，用矩形估算区间 $[0, 1]$ 上的面积（约为 $0.78343$），并估算在点 $x = 1$ 处的斜率。
