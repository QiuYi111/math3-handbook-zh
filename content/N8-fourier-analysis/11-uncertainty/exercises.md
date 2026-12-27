---
title: 练习
---

::: exercise exr:uncp-moved {level=1}
设$f(x) = e^{10\pi i x} e^{-\pi (x - 3)^2}$。求$f$和$\hat f$的平均值与离散程度。比较@eq:uncp-heisenberg的两边和@eq:uncp-heisenberg-spread的两边。
:::

::: exercise exr:uncp-box {level=1}
计算$\mathbf{1}_{[-1, 1]}$的变换。证明该变换可延拓成整函数，并求它的指数型和零点。
:::

::: exercise exr:uncp-evens {level=1}
求$\{0, 2, 4, 6\}$和$\{0, 1\}$在$\mathbb{Z}/8\mathbb{Z}$中的指示函数的支撑，以及它们变换的支撑。将这些乘积与$8$比较。
:::

::: exercise exr:uncp-triangle {level=2}
设 $f(x) = \max(0, 1 - |x|)$。证明 $\Delta(f) \Delta(\hat f) = \sqrt{\frac65} \cdot \frac{1}{4\pi}$。
:::

::: exercise exr:uncp-hermite-spread {level=2}
证明 $\Delta(h_n) \, \Delta(\hat h_n) = \frac{2n + 1}{4\pi}$。写出 $x h_n$ 和 $h_n'$，使用 $C h_n$ 和 $D h_n$。
:::

::: exercise exr:uncp-type {level=2}
1. 设$F$和$G$的指数型分别为$\sigma$和$\tau$。证明$FG$的指数型为$\sigma + \tau$，$F'$的指数型为$\sigma$。
2. 设 $n \ge 1$。求最小的 $M$，使得 $\big( \frac{\sin \pi x}{\pi x} \big)^n$ 的变换在 $[-M, M]$ 外部等于 $0$。
:::

::: exercise exr:uncp-dimension {level=2}
设 $f \in \mathcal{S}(\mathbb{R}^n)$。证明 $n \lVert f \rVert_2^2 \le 4\pi \, \lVert |x| f \rVert_2 \, \lVert |\xi| \hat f \rVert_2$，且 $e^{-\pi |x|^2}$ 取等号。
:::

::: exercise exr:uncp-recovery {level=2}
信号 $f$ 在 $\mathbb{Z}/12\mathbb{Z}$ 上的非零值最多为 $2$ 个。

1. 若任意丢失$\hat f$的两个值，则$f$由$\hat f$确定。
2. 找出两个这样的信号，其变换仅在$k = 0, 4, 8$处不同。
:::

::: exercise exr:uncp-window {level=2}
设$f(t) = e^{i\pi c t^2}$，其中$c > 0$，并设$g(t) = (2a)^{1/4} e^{-\pi a t^2}$。求$|V_g f|^2$。哪些$a$使沿直线$\xi = cx$的条带最窄？
:::

::: exercise exr:uncp-heisenberg-hermite {level=3}
这证明了@thm:uncp-heisenberg的一个更强形式。设$m \ge 0$，且设$f \in \mathcal{S}(\mathbb{R})$垂直于$h_0, \dots, h_{m-1}$。证明$\lVert xf \rVert^2 + \lVert \xi \hat f \rVert^2 \ge \frac{2m + 1}{2\pi} \lVert f \rVert^2$。等号在什么情况下成立？
:::

::: exercise exr:uncp-donoho-equality {level=3}
说明@prop:uncp-subgroups的逆命题：若@thm:uncp-donoho-stark中等式成立，则$f$是该命题中某个函数的倍数。
:::

::: exercise exr:uncp-benedicks {level=3}
本内迪克斯加强了@prop:uncp-compact-support[@benedicks1985]。设$f \in L^1(\mathbb{R})$，且$\{f \ne 0\}$和$\{\hat f \ne 0\}$的测度有限。证明$f = 0$几乎处处成立。

1. 化为$\{f \ne 0\}$的测度小于$1$的情形。
2. 对几乎每一个$\xi$，证明$x \mapsto \sum_{k} f(x + k) e^{-2\pi i (x + k) \xi}$是一个三角多项式，在一个正测度的集合上满足$0$。
:::

::: exercise exr:uncp-bernstein {level=3}
证明@thm:uncp-paley-wiener的一种形式，无需复分析。设$f \in L^2(\mathbb{R})$和$M > 0$。证明$\hat f = 0$在$[-M, M]$之外几乎处处成立，当且仅当$\xi^k \hat f \in L^2(\mathbb{R})$和$\lVert \xi^k \hat f \rVert \le M^k \lVert f \rVert$对所有$k \ge 1$成立。该条件对$f$的导数有何说明？
:::

::: exercise exr:uncp-half-plane {level=3}
设$F$的指数型为$\tau$，且对$x \in \mathbb{R}$有$|F(x)| \le 1$。证明对所有实数$x, y$都有$|F(x + iy)| \le e^{\tau |y|}$。
:::

::: exercise exr:uncp-hardy-polynomial {level=4 source=hardy1933}
哈代的论文允许多项式因子。设$m \ge 0$为整数，且设$|f(x)| \le K (1 + |x|)^m e^{-\pi x^2}$和$|\hat f(\xi)| \le K (1 + |\xi|)^m e^{-\pi \xi^2}$。证明$f$几乎处处等于一个次数不超过$m$的多项式乘以$e^{-\pi x^2}$。
:::

::: exercise exr:uncp-half-line {level=4 source=paleywiener1934}
帕莱和维纳的书讨论半直线。设$f \in L^2(\mathbb{R})$。证明：$\hat f = 0$在$(-\infty, 0)$上几乎处处成立，当且仅当存在上半平面上的全纯函数$F$，满足$\sup_{y > 0} \int |F(x + iy)|^2 \, dx < \infty$，且当$y \to 0$趋于0时，$F(\cdot + iy) \to f$在$L^2(\mathbb{R})$中。
:::

::: exercise exr:uncp-compute {level=2 compute=true}
用@alg:uncp-spreads计算高斯函数的$\Delta(f) \Delta(\hat f)$；用$e^{-|x|}$计算三角形的@exr:uncp-triangle和$h_1$。将每一项与$\frac{1}{4\pi} = 0.0795775$比较。
:::

::: exercise exr:uncp-lean {level=2 lean=true}
在Lean中陈述：当$\operatorname{Re} b > 0$时，$e^{-\pi b x^2}$的变换是$b^{-1/2} e^{-\pi \xi^2 / b}$。用Mathlib给出证明。
:::

## 谈谈它

- 向朋友解释：为什么鼓没有明确的音高，而长笛有？用@eq:uncp-tone说明。
- 与小组讨论：本章中哪个原理涉及平均值？哪个涉及无穷？哪个涉及支撑？
- 用自己的话讲解11.3节的主要思想：为什么最低特征值能给出乘积的不等式？
- 项目：录制一段旋律，用短窗和长窗分别计算其频谱图，并说明每张图片更清晰地展示了什么内容。
