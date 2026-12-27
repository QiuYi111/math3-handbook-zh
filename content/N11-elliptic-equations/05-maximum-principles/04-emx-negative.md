---
title: 当 c 为负数时
---

## 一个正超解就够了

@ex:emx-sine中的函数$\sin x$说明该原理在$c < 0$时如何失效，也说明如何补救。在较短的区间$(\delta, \pi - \delta)$内，这个解直到两端都为正，我们可以用它作除式。

::: proposition prop:emx-supersolution (一个正的超解)
设$U$有界，且$L$在非发散形式下是均匀椭圆的，系数有界，$c$可正可负。假设有函数$w$在$U$上属于类$C^2$，并在$\bar U$上连续，满足$w > 0$在$\bar U$上成立，且$Lw \ge 0$在$U$内成立。设$u$在$U$上属于类$C^2$，并在$\bar U$上连续。若$Lu \le 0$在$U$内成立，且$u \le 0$在$\partial U$上成立，则$u \le 0$在$U$内成立。
:::

::: proof
设$v = u / w$，则$u = vw$。由乘积法则及$A$的对称性
$$ \frac{L(vw)}{w} = -\sum_{i,j} a_{ij} \, \partial_{ij} v + \Big( b - \frac2w A \nabla w \Big) \cdot \nabla v + \frac{Lw}{w} \, v . $$ {#eq:emx-quotient}
右边是算子$\tilde L$作用在$v$上。其最后一个系数$Lw / w$非负，且$\tilde L v \le 0$。在$U$的每个紧子集上，它的漂移项有界，但在$\partial U$附近可能无界。

假设$v$在$\bar U$上有最大值$M > 0$。由于在$\partial U$上$v \le 0$，开集$V = \{ x \in U : v(x) > \frac M2 \}$的闭包包含于$U$。在那里漂移项有界。由@thm:emx-weak第 2 部分得$M = \max_{\bar V} v \le \max_{\partial V} v_+ = \frac M2$。矛盾。
:::

在图中：将超解的倍数 $Mw$ 降低，直到它触及 $u$（@fig:emx-contact）的图像。商 $u/w$ 在接触点处取得最大值。差值 $Mw - u$ 在该点等于 $0$，因此 $c$ 的符号无关紧要。

::: figure fig:emx-contact {fig=n11-emx-contact width=0.95}
(a) 函数$u$（实线）位于正函数$w$的倍数$Mw$（虚线）下方，两者在一点相切。(b) 商$u / w$，在同一点取得最大值$M$。这里在$(0, 1)$上$w = \cos(2.6 (x - \frac12))$且$u = 4 x (1 - x) (\frac12 + x)$，所以在$x = 0.763$处$M = 1.179$。
:::

::: example ex:emx-threshold (区间上的精确界)
在$U = (0, 1)$上令$Lu = -u'' - \mu u$。对于哪些$\mu$，该命题的结论成立？

设$0 < \mu < \pi^2$。函数$w = \cos \big( \sqrt\mu \, (x - \frac12) \big)$满足$Lw = 0$。它在$[0, 1]$上为正，因为$\sqrt\mu \, |x - \frac12| \le \frac12 \sqrt\mu < \frac\pi2$。所以该原理成立；对$\mu \le 0$，由@thm:emx-weak知它也成立。对$\mu \ge \pi^2$，函数$u = \sin \pi x$在两端为$0$，在内部为正，且$Lu = (\pi^2 - \mu) \sin \pi x \le 0$。所以该原理不成立。界为$\mu = \pi^2 = 9.8696$，即$-u''$的第一个特征值。第 8 章指出，对每个算子$L$都存在这样的数。
:::

## 细域

::: proposition prop:emx-narrow (细域中的最大值原理)
设$U$有界，并位于两个相距$d$的平行平面之间。设$L$为非散度形式的均匀椭圆算子，系数有界，且$c \ge -\gamma$，其中数$\gamma \ge 0$。若
$$ \gamma \, \big( e^{kd} - 1 \big) < a_0 , \qquad k = 1 + \frac{\lVert b \rVert_\infty}{a_0} , $$ {#eq:emx-narrow}
则@prop:emx-supersolution的结论成立：若在$U$中$Lu \le 0$，且在$\partial U$上$u \le 0$，则在$U$中$u \le 0$。
:::

::: proof
设$0 < x_1 < d$在$U$中。函数$z$在@eq:emx-barrier中满足$L_0 z \ge 1$和$0 \le z \le C$，其中$C = (e^{kd} - 1) / a_0$。由假设$\gamma C < 1$。设$w = 1 + sz$，其中$s = \gamma / (1 - \gamma C) \ge 0$。则在$\bar U$上$w \ge 1$，且$Lw \ge s - \gamma w \ge s - \gamma (1 + sC) = 0$。现在用@prop:emx-supersolution。
:::

当$b = 0$时，余弦给出更好的条件$d < \pi \sqrt{a_0 / \gamma}$；对$-\Delta - \gamma$，这个条件是精确的（@exr:emx-narrow，@fig:emx-narrow）。

::: figure fig:emx-narrow {fig=n11-emx-narrow width=0.95}
(a) 位于平面$x_1 = 0$和$x_1 = d$之间的集合$U$。(b) 当$\gamma = 4$时函数$w = \cos \big( \sqrt\gamma \, (x_1 - \frac d2) \big)$，因此$\pi / \sqrt\gamma = 1.571$。当$d = 1.2$时（实线），它在带内为正；当$d = 2$时（虚线），它在两侧附近为负。
:::

## 小区域

一个壳或一组细管的网络体积很小，但在任何方向上都不薄。对于算子$-\Delta + c$，体积小就足够了。能量取代了比较函数。

::: lemma lem:emx-volume (带体积的庞加莱不等式)
设$U$有界且$v \in H_0^1(U)$。则
$$ \lVert v \rVert \le C_n \, |\{ v \ne 0 \}|^{1/n} \, \lVert \nabla v \rVert , \qquad C_1 = 1 , \quad C_n = \frac{n - 1}{n \sqrt n} \ \ (n \ge 2) . $$ {#eq:emx-volume}
:::

::: proof
用$0$延拓$v$。设$E = \{ v \ne 0 \}$。由@lem:esb-truncation，在$E$外几乎处处有$\nabla v = 0$。

设 $n \ge 2$ 和 $p = \frac{2n}{n + 2}$。则 $1 \le p < 2$、$p < n$ 和 $p^* = 2$。函数 $v$ 属于 $W^{1,p}(\mathbb{R}^n)$，因为 $|E|$ 为有限值。@thm:esm-sobolev 以及在 $E$ 上的霍尔德不等式给出
$$ \lVert v \rVert \le K_{n,p} \, \lVert \nabla v \rVert_{L^p(E)} \le K_{n,p} \, |E|^{\frac1p - \frac12} \, \lVert \nabla v \rVert = K_{n,p} \, |E|^{1/n} \, \lVert \nabla v \rVert . $$ {#eq:emx-volume-step}
这里 $n - p = \frac{n^2}{n + 2}$，所以 $K_{n,p} = \frac{1}{2 \sqrt n} \cdot \frac{p (n - 1)}{n - p} = \frac{n - 1}{n \sqrt n}$。

当$n = 1$时，对几乎所有$x$有$|v(x)| \le \int_E |v'| \, dy \le |E|^{1/2} \lVert v' \rVert$。所以$\int v^2 \, dx \le |E| \cdot |E| \, \lVert v' \rVert^2$。
:::

::: proposition prop:emx-small-volume (小区域中的最大值原理)
设$U$有界，设$c$可测有界，且$c \ge -\gamma$，$\gamma \ge 0$。设$u \in H^1(U)$满足$u_- \in H_0^1(U)$，并对所有满足$v \ge 0$的$v \in H_0^1(U)$有$\int_U ( \nabla u \cdot \nabla v + c u v ) \, dx \ge 0$。若$\gamma \, C_n^2 \, |U|^{2/n} < 1$且$C_n$来自@lem:emx-volume，则在$U$中几乎处处$u \ge 0$。
:::

::: proof
取检验函数$v = u_-$。由@lem:esb-truncation，几乎处处有$\nabla u \cdot \nabla u_- = -|\nabla u_-|^2$和$u u_- = -u_-^2$。所以
$$ \lVert \nabla u_- \rVert^2 \le -\int_U c \, u_-^2 \, dx \le \gamma \, \lVert u_- \rVert^2 \le \gamma \, C_n^2 \, |U|^{2/n} \, \lVert \nabla u_- \rVert^2 . $$
右边的因子小于$1$。所以$\nabla u_- = 0$，再由@lem:emx-volume得$u_- = 0$。
:::

设$u$在$U$上属于$C^2$类，在$\bar U$上连续，一阶导数有界，且$\Delta u$有界。设$-\Delta u + cu \ge 0$在$U$中，且在$\partial U$上$u \ge 0$。则假设都满足：由@prop:esb-zero-boundary得$u_- \in H_0^1(U)$，弱不等式由@prop:ewk-classical推出。这正是@sec:emx-moving-planes中需要的情形。

::: check chk:emx-negative
1. 在@prop:emx-supersolution中，我们要求$w > 0$在$\bar U$上的值。用$\mu = \pi^2$在@ex:emx-threshold中证明$w > 0$在$U$上并不充分。
2. 若 @prop:emx-small-volume 要对 $-\Delta u - u \ge 0$ 成立，圆盘的最大半径可以有多大？与真实极限比较：当圆盘半径为 $r$ 时，第一个特征值为 $5.783 / r^2$。
3. 设 $\gamma = 100$、$a_0 = 1$ 和 $b = 0$。哪一个 $d$ 被 @eq:emx-narrow 允许？哪一个被余弦允许？
:::
