---
title: 练习
---

::: exercise exr:phj-square-hamiltonian {level=1}
求$u_t + (u_x)^2 = 0$在$u(x, 0) = g(x)$下的特征线，以及沿特征线的$u$的值。对$g(x) = x^2$求解，并验证解。
:::

::: exercise exr:phj-quartic {level=1}
设$n = 1$和$H(p) = \frac{p^4}{4}$。求$L$，并用另一次取最大值验证能还原出$H$。
:::

::: exercise exr:phj-outside-disc {level=1}
用特征线法求解平面上的$|\nabla u| = 1$（定义域为$|x| > 1$），其中在单位圆上$u = 0$。在闭集$|x| \ge 1$上有多少个$C^2$类解？
:::

::: exercise exr:phj-parabola-data {level=1}
设 $H(p) = \frac12 p^2$ 和 $g(x) = x^2$。证明霍普夫-拉克斯公式给出 $u = \frac{x^2}{1 + 2t}$，尽管 $g$ 不是利普希茨连续的。验证该方程。
:::

::: exercise exr:phj-exponential {level=2}
在$x$轴附近求解$u_x^2 + u_y^2 = u^2$，满足$u(x, 0) = 1$。有多少个解？用$v = \log u$解释结果。
:::

::: exercise exr:phj-clairaut-plane {level=2}
设 $f \in C^2(\mathbb{R}^2)$，考虑 $u = xu_x + yu_y + f(u_x, u_y)$。

1. 证明平面 $u = ax + by + f(a, b)$ 是方程的解。
2. 求$f(a, b) = -\frac12 (a^2 + b^2)$和$f(a, b) = \sqrt{1 + a^2 + b^2}$的包络线。
:::

::: exercise exr:phj-smooth-duality {level=2}
用另一种方法证明@prop:phj-duality，针对$H \in C^2(\mathbb{R}^n)$：它对所有$p$和所有$w \ne 0$都满足$w \cdot D^2H(p)w > 0$，且是超线性的。证明$DH$是$\mathbb{R}^n$上的$C^1$双射，其逆为$P$，满足$DL = P$，并由此得出第3部分的结论。$D^2L$与$D^2H$之间有什么关系？
:::

::: exercise exr:phj-ellipse {level=2}
求椭圆$\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$（其中$a > b > 0$）的内部法线的焦曲线。第一个焦点在哪里？距离多远？与@fig:phj-opening比较。
:::

::: exercise exr:phj-lipschitz-slope {level=2}
设$u$和$u_1$是同一$H$和Lipschitz数据$g$和$g_1$的Hopf-Lax解。

1. 证明$g \le g_1$蕴含$u \le u_1$。
2. 设$H(p) = \frac12 |p|^2$，并设$g$的Lipschitz常数为$K$。证明每个极小点$y$都满足$|x - y| \le Kt$。当$\lambda > 0$很小时，比较$y$与$y + \lambda(x - y)$。
:::

::: exercise exr:phj-steps {level=3}
1. 用@eq:phj-steps证明：$u(x, t)$是$\sum_{k=1}^m \frac tm L\big( \frac{m}{t} (y_k - y_{k-1}) \big) + g(y_0)$在所有$y_0, \dots, y_{m-1}$上的最小值，其中$y_m = x$。
2. 现在设$n = 1$，$L(q) = (q^2 - 1)^2$（它不凸），以及$g(x) = 2|x|$。用这个$L$通过@eq:phj-hopf-lax定义$u$。证明$u(0, 1) = 1$，但两步各长$\frac12$时得到值$0$。解释这两步的路径。
:::

::: exercise exr:phj-stability {level=3}
设$u$和$v$是Lipschitz数据$g$和$g_1$的Hopf-Lax解，对应同一个凸且超线性的$H$。证明$\sup |u - v| \le \sup |g - g_1|$。然后举出数据、一类解和两种距离，使@thm:phj-unique表明@eq:phj-cauchy是适定的。
:::

::: exercise exr:phj-semiconcave-data {level=3}
设$H$凸且超线性，$g$Lipschitz且半凹，常数为$C$。证明对所有$t > 0$，$u(\cdot, t)$也半凹，且常数相同，为$C$。
:::

::: exercise exr:phj-oscillator {level=3}
设$n = 1$，$H(p, x) = \frac12 (p^2 + x^2)$。求解@eq:phj-hamilton，并在$u(x, 0) = 0$条件下求$u_t + H(u_x, x) = 0$在$0 \le t < \frac\pi2$范围内的解。在$t = \frac\pi2$处会发生什么？
:::

::: exercise exr:phj-many-solutions {level=3}
考虑$u_t + (u_x)^2 = 0$，其中$u(x, 0) = 0$。

1. 对每个$m > 0$，找出一个几乎处处以$0$、$m$、$-m$为斜率的Lipschitz解。
2. 证明每个几乎处处满足方程的Lipschitz解都满足$u \le 0$。
:::

::: exercise exr:phj-hamilton1828 {level=4 source=hamilton1828}
哈密顿1828年的论文从离开镜面的一族光线出发。设$\nu$是开球$U \subseteq \mathbb{R}^3$上的$C^1$单位向量场，表示这族光线的方向。

1. 证明：$\nu = \nabla V$对某个$V \in C^2(U)$成立，当且仅当矩阵$D\nu$是对称的。再证明此时$|\nabla V| = 1$，且沿$\nu(x)$方向过$x$的直线是特征线。
2. 设所有射线都从一点$O$出发，经光滑镜面$S$反射。设$V(x)$是从$O$经$S$到$x$的路径长度。证明$\nabla V$是$x$处反射光线的方向，其中$V$属于$C^1$类。反射定律指出：$e - e'$垂直于$S$，其中$e$和$e'$是反射前后的方向。
3. 阅读这篇论文的开头。哈密顿是如何陈述这个结果的？
:::

::: exercise exr:phj-hopf1965 {level=4 source=hopf1965}
霍普夫用平面构造解。设$H$凸且超线性，$g$凸、Lipschitz且属于$C^1$类，$G(p) = \sup_y (p \cdot y - g(y))$，它可能是$\infty$。

1. 验证对每个满足$G(p) < \infty$的$p$，$p \cdot x - G(p) - tH(p)$都是方程的解。
2. 证明Hopf-Lax解为$u(x, t) = \max_p \big( p \cdot x - G(p) - tH(p) \big)$。
3. 若$g$是凸的Lipschitz函数，则右边对每个连续$H$都有意义。查阅霍普夫的论文，看他证明了什么。
:::

::: exercise exr:phj-points {level=2 compute=true}
在单位正方形中，对$h = \frac{1}{20}, \frac{1}{40}, \frac{1}{80}, \frac{1}{160}$，计算三个点$(0.2, 0.3)$、$(0.8, 0.4)$、$(0.4, 0.9)$到@alg:phj-sweeping的距离。与精确距离比较。误差和迭代轮数如何变化？误差在哪里最大？
:::

::: exercise exr:phj-lean {level=2 lean=true}
在 Lean 中用 Mathlib，证明实内积空间中向量的杨不等式$p \cdot q \le \frac12 |p|^2 + \frac12 |q|^2$。
:::

## 谈谈它

- 开头中的火沿最短路径传播。人们说，光沿最快的路径传播。利用光线与界面交点处的极小值，推导斯涅尔定律。
- 一位朋友说：如果两个解在几乎所有点上都满足方程，它们就应该相等。用@fig:phj-two-solutions讨论错在哪里。
- 向本讲解Hopf-Lax公式，就像在规划送货：有许多货站$y$，各有等待时间$g(y)$，速度也有成本。
- 项目：拍摄灯在杯子或圆环中形成的亮曲线。计算平行光下圆的焦曲线，并加以比较。
