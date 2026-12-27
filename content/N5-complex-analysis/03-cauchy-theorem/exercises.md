---
title: 练习
---

::: exercise exr:cint-compute-integrals {level=1}
1. 计算 $\int_{[0, 2 + i]} (z^2 + 1) \, dz$ 和 $\int_{[1, i]} \bar z \, dz$。
2. 计算 $\oint_{C(0, 2)} (z^3 - 4z + 1) \, dz$ 和 $\oint_{C(i, 1)} \frac{dz}{z - i}$。
3. 计算$\oint_\gamma \frac{dz}{z}$，其中$\gamma$是以$\pm 1 \pm i$为顶点的正方形的边界，沿逆时针方向走。用$\int_{-1}^{1} \frac{i \, dy}{1 + iy}$计算右侧边$[1 - i, 1 + i]$上的积分，并利用正方形的对称性处理其余三条边。
:::

::: exercise exr:cint-length-estimates {level=1}
1. 证明 $\big| \oint_{C(0, 2)} \frac{e^z}{z^2 + 1} \, dz \big| \le \frac{4\pi e^2}{3}$。
2. 证明 $\big| \int_{[i, 2 + i]} \frac{dz}{z^4} \big| \le 2$。
3. 设$S_R$是$C(0, R)$的上半部分，从$R$到$-R$。证明当$R \to \infty$时$\int_{S_R} \frac{dz}{z^2 + 4} \to 0$，并求出其速度。
:::

::: exercise exr:cint-indices-picture {level=1}
1. 画出曲线 $\gamma(t) = e^{it} + \frac12 e^{-it}$、$0 \le t \le 2\pi$，并求出 $n(\gamma, 0)$ 和 $n(\gamma, 2)$。
2. 画出蜗线$\gamma(t) = (1 + 2\cos t) e^{it}$，$0 \le t \le 2\pi$。根据@sec:cint-index的射线法则，从图中读出关于$0.5$、$2$和$-1$的指标。
3. 设$\gamma$绕$C(0, 1)$转两圈，反向绕$-C(2, \frac12)$转一圈。求$\mathbb{C} \setminus \gamma^*$中每一点的指标。
:::

::: exercise exr:cint-reverse-join {level=1}
设 $\gamma_1 = [0, 1]$、$\gamma_2 = [1, 1 + i]$ 和 $\gamma_3 = [1 + i, 0]$。

1. 计算$\int f$分别沿$\gamma_1 + \gamma_2$和沿$-\gamma_3$对$f(z) = z$与$f(z) = \bar z$的积分。
2. 解释为什么两个结果在$z$时一致，在$\bar z$时不同。
3. 求折线曲线$\gamma_1 + \gamma_2 + \gamma_3$的长度。
:::

::: exercise exr:cint-conjugate-area {level=2}
1. 证明 $\oint_{C(c, r)} \bar z \, dz = 2\pi i r^2$。
2. 设$\gamma$为区域$D$的边界，沿逆时针方向走，且格林公式对该区域适用（@thm:green-general）。证明$\oint_\gamma \bar z \, dz = 2i \operatorname{Area}(D)$，用到@prop:cint-green。
3. 用@sec:cint-goursat中求得的$i$值，在顶点为$0$、$1$和$i$的三角形上检验第2部分。
:::

::: exercise exr:cint-primitive-gauss {level=2}
1. 求$z e^{z^2}$在$\mathbb{C}$上的一个原函数，并计算其沿$C(0, 1)$上半部分从$1$到$-1$的积分。
2. 求曲线 $\gamma(t) = t + i t^2 (1 - t)$、$0 \le t \le 1$的 $\int_\gamma z e^{z^2} \, dz$。
3. 证明$e^{z^2}$在$\mathbb{C}$上有原函数，并且不存在形如$p(z) e^{z^2}$的原函数，其中$p$是多项式。
:::

::: exercise exr:cint-two-paths {level=2}
1. 用主对数沿$C(0, 1)$的右半部分，从$-i$到$i$计算$\int \frac{dz}{z}$，再用参数化沿左半部分计算。
2. 在沿正实轴剪开的平面上，求对数的一个分支$L$，满足$L(-1) = \pi i$。利用$L$再算一次左半部分的积分。
3. 设$\gamma(t) = e^{it}$在$[-\frac{\pi}{2}, \frac{5\pi}{2}]$上，从$-i$到$i$，绕$0$一圈半。计算$\int_\gamma \frac{dz}{z}$，并求出$\int \frac{dz}{z}$沿$\mathbb{C} \setminus \{0\}$中从$-i$到$i$的所有分段光滑曲线的值。
:::

::: exercise exr:cint-index-components {level=2}
1. 设$\gamma$为闭的分段光滑曲线，且$a \notin \gamma^*$。证明
$$ \frac{n(\gamma, a + h) - n(\gamma, a)}{h} = \frac{1}{2\pi i} \oint_\gamma \frac{dz}{(z - a - h)(z - a)} , $$
并且当$h \to 0$时，它趋于$\frac{1}{2\pi i} \oint_\gamma \frac{dz}{(z - a)^2}$。
2. 证明此极限为$0$，因此$a \mapsto n(\gamma, a)$在$\mathbb{C} \setminus \gamma^*$上有复导数$0$。
3. 由此得出，指标在$\mathbb{C} \setminus \gamma^*$的每个连通分支上为常数。再用@alg:cint-index中的程序，在@exr:cint-indices-picture的蜗线上检验。
:::

::: exercise exr:cint-exp-series {level=2}
1. 由$e^z$和@prop:cint-uniform-limit的幂级数求出$\oint_{C(0, 1)} \frac{e^z}{z} \, dz$。
2. 令$z = e^{it}$，写出该积分，并推出$\int_0^{2\pi} e^{\cos t} \cos(\sin t) \, dt = 2\pi$和$\int_0^{2\pi} e^{\cos t} \sin(\sin t) \, dt = 0$。
3. 用同样的方法，由$\oint_{C(0, 1)} \frac{e^z}{z^2} \, dz$求出$\int_0^{2\pi} e^{\cos t} \cos(t - \sin t) \, dt$。
:::

::: exercise exr:cint-trapezoid-compute {level=2 compute=true}
使用@alg:cint-trapezoid中的程序。

1. 取$N = 5, 10, 20, 40$，对$\oint_{C(0, 1)} \frac{dz}{z - 2}$计算$T_N$，并与精确误差$-2\pi i/(2^N - 1)$比较。
2. 取$N = 32$和$k = 0, \dots, 10$，对$\oint_{C(0, 1)} \frac{e^z}{z^{k+1}} \, dz$计算$\frac{1}{2\pi i} T_N$，并与$1/k!$比较，方法如@ex:cint-coefficients。
3. 取$\frac{1}{z - 1.1}$重复第1部分，并根据@eq:cint-trapezoid-error解释误差为什么下降得更慢。
:::

::: exercise exr:cint-lean {level=2 lean=true}
Mathlib 把沿$C(c, R)$的积分写作`∮ z in C(c, R), f z`。

1. 使用`circleIntegral.integral_sub_center_inv`证明对每个$c \in \mathbb{C}$都有$\oint_{C(c, 1)} \frac{dz}{z - c} = 2\pi i$。
2. 用`circleIntegral.integral_sub_zpow_of_ne`证明$\oint_{C(c, R)} (z - c)^2 \, dz = 0$，其中指数为整数。
3. 为什么第二个引理对$R$无需附加条件？
:::

::: lean exr:cint-lean
:::

::: exercise exr:cint-goursat-rectangle {level=3}
设$f$在开集$U$上全纯，且设$Q \subseteq U$为边与坐标轴平行的闭矩形。

1. 用过$Q$中心的直线把它切成四个矩形。证明沿$\partial Q$的积分等于沿各块边界的四个积分之和。
2. 参照@thm:cint-goursat的证法，证明$\oint_{\partial Q} f(z) \, dz = 0$。对三角形来说，哪两个数分别代替了直径和周长？
3. 利用@exr:cint-primitive-rectangles中的原函数，由矩形的结果推出三角形的结果。
:::

::: exercise exr:cint-primitive-rectangles {level=3}
设$f$在圆盘$D = D(c, R)$上连续，且对每个边与坐标轴平行的矩形$Q \subseteq D$，有$\oint_{\partial Q} f = 0$。

1. 对$z \in D$，设$\sigma_z$是从$c$出发、先水平走到$\operatorname{Re} z + i \operatorname{Im} c$再垂直走到$z$的路径。证明$\sigma_z$在$D$中，并定义$F(z) = \int_{\sigma_z} f$。
2. 对较小的实数$h$和纯虚数$h$，证明$F(z + h) - F(z) = \int_{[z, z + h]} f$。
3. 由柯西-黎曼方程（@thm:hol-cr-sufficient）推出$\partial F/\partial x = f$和$\partial F/\partial y = i f$，从而$F$全纯，且$F' = f$。
:::

::: exercise exr:cint-close-curves {level=3}
设$f$在开集$U$上全纯，设$\gamma_0, \gamma_1 \colon [0, 1] \to U$为闭的分段光滑曲线。设$\delta > 0$满足$D(\gamma_0(s), \delta) \subseteq U$对所有$s$成立，且假设$|\gamma_0(s) - \gamma_1(s)| < \delta$对所有$s$成立。

1. 设 $\eta = \delta - \max_s |\gamma_0(s) - \gamma_1(s)|$。选取 $n$，使得两条曲线在每个区间 $[\frac{j}{n}, \frac{j + 1}{n}]$ 上的移动量均小于 $\eta / 2$。证明在此区间上，两条曲线的各段都位于圆盘 $D(\gamma_0(\frac{j}{n}), \delta)$ 内。
2. 利用$f$在这些圆盘上的原函数，证明$\oint_{\gamma_0} f = \oint_{\gamma_1} f$。
3. 设$a \notin \gamma_0^*$，并设$\delta$是$a$到$\gamma_0^*$的距离。推出：若$|\gamma_0(s) - \gamma_1(s)| < \delta$对所有$s$成立，则$n(\gamma_0, a) = n(\gamma_1, a)$。再把它应用于由光滑闭曲线上的$N$个点构成的多边形。
:::

::: exercise exr:cint-square-root {level=3}
设$U$为单连通区域，$f$是$U$上的无零点全纯函数。

1. 根据@cor:cint-log-simply-connected，证明在$U$上存在全纯函数$h$，满足$h^2 = f$。证明这样的函数恰好有两个。
2. 区域$\mathbb{C} \setminus [-1, 1]$不是单连通的。证明$z^2 - 1$在此区域上仍具有全纯平方根，即$z \sqrt{1 - 1/z^2}$，其为主平方根。首先证明$1 - 1/z^2$在$z \notin [-1, 1]$上不会取到$(-\infty, 0]$中的任何值。
3. 证明$z$在$\mathbb{C} \setminus \{0\}$上没有全纯平方根。若$h^2 = z$，比较$\oint_{C(0, 1)} \frac{h'(z)}{h(z)} \, dz$，即$2\pi i$乘以曲线$h \circ C(0, 1)$关于$0$的指数，与$\frac12 \oint_{C(0, 1)} \frac{dz}{z}$。
:::

::: exercise exr:cint-fresnel {level=3}
沿扇形$\{ re^{i\theta} : 0 \le r \le R, \ 0 \le \theta \le \frac{\pi}{4} \}$的边界对$e^{-z^2}$积分。

1. 证明沿弧段的积分当$R \to \infty$趋于无穷时趋近于$0$，在$[0, \frac{\pi}{4}]$上满足$\cos 2\theta \ge 1 - \frac{4\theta}{\pi}$，且其界比长度估计更紧。
2. 推导出 $\int_0^\infty e^{-i t^2} \, dt = \frac{\sqrt{\pi}}{2} e^{-i\pi/4}$。
3. 得出$\int_0^\infty \cos(t^2) \, dt = \int_0^\infty \sin(t^2) \, dt = \frac12 \sqrt{\frac{\pi}{2}}$，菲涅尔积分。
:::

::: exercise exr:cint-dixon {level=4 source=dixon1971}
本题延续狄克森对@thm:cint-general的证明。设$f$在$U$上全纯，$\Gamma$是位于$U$中的一个环路，且满足$n(\Gamma, a) = 0$在$a \notin U$上成立。利用第四章关于圆盘的结果。

1. 设 $g(z, w) = \frac{f(z) - f(w)}{z - w}$ 对于 $z \ne w$ 和 $g(w, w) = f'(w)$。证明 $g$ 在 $U \times U$ 上连续。
2. 设 $V = \{ w \notin \Gamma^* : n(\Gamma, w) = 0 \}$。定义 $h(w) = \oint_\Gamma g(z, w) \, dz$ 对于 $w \in U$，定义 $h(w) = \oint_\Gamma \frac{f(z)}{z - w} \, dz$ 对于 $w \in V$。证明两个公式在 $U \cap V$ 上一致，并且 $U \cup V = \mathbb{C}$。
3. 证明$h$是整函数，并在无穷远处趋于$0$，因此由利奥维尔定理得$h = 0$。推导出积分公式$n(\Gamma, w) f(w) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(z)}{z - w} \, dz$，然后将它应用于$(z - w) f(z)$，得到@eq:cint-general。
:::

::: exercise exr:cint-pringsheim {level=4 source=goursat1900}
兰兰1900年的论文使用了正方形，普林施海姆[@pringsheim1901]给出了使用三角形的证明。

1. 古尔萨引理：证明对每个$\varepsilon > 0$，正方形$Q \subseteq U$都可分割成有限个小正方形$Q_j$，使得每个$Q_j$上存在一点$z_j$，对所有$z \in Q_j$满足$|f(z) - f(z_j) - f'(z_j)(z - z_j)| < \varepsilon |z - z_j|$。用嵌套正方形反证。
2. 由第1部分推出$\oint_{\partial Q} f = 0$，并证明在边长为$s_j$的每个小正方形上有界$4\varepsilon \, \operatorname{diam}(Q_j) \, s_j$。
3. 说明@thm:cint-goursat的三角形证明为何避免了第1部分的覆盖论证，以及三角形为何更契合@cor:cint-primitive-star中的原函数。
:::
