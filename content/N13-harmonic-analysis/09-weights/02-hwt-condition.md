---
title: 条件 $A_p$
---

## 条件与对偶权重

::: definition def:hwt-ap ($A_p$重量) {lean="none: new; Mathlib has no classes of weights"}
设$1 < p < \infty$，并设$w$是一个权。$w$的$A_p$特征为
$$ [w]_{A_p} = \sup_Q \Big( \frac{1}{|Q|} \int_Q w \, dx \Big) \Big( \frac{1}{|Q|} \int_Q w^{-1/(p - 1)} \, dx \Big)^{p - 1} , $$ {#eq:hwt-ap}
其中$Q$取遍所有立方体。若$[w]_{A_p} < \infty$，则称$w$是$A_p$权，或指数为$p$的**Muckenhoupt权**。记作$w \in A_p$。
:::

函数$v = w^{-1/(p-1)}$称为*对偶权*。由$p' - 1 = \frac{1}{p-1}$得$v = w^{1 - p'}$。设$w \in A_p$。第一个因子$w_Q$为正，所以对每个立方体$v_Q$都有限。因此$v$局部可积，是一个权。在记号$v$中，条件为$w_Q \, (v_Q)^{p-1} \le [w]_{A_p}$。由$(p - 1)(p' - 1) = 1$得$v^{1 - p} = w$，所以
$$ [v]_{A_{p'}} = \sup_Q \, v_Q \, (w_Q)^{p' - 1} = [w]_{A_p}^{p' - 1} . $$ {#eq:hwt-dual}
所以$w \in A_p$当且仅当$v \in A_{p'}$。当$p = 2$时，对偶权是$\frac1w$，其特征值相同。

对$1 = w^{1/p} w^{-1/p}$用Hölder不等式得$1 \le w_Q \, (v_Q)^{p-1}$。所以$[w]_{A_p} \ge 1$。该条件把这一不等式反向，并对所有立方体使用同一个常数。@fig:hwt-means给出了一个例子。

::: figure fig:hwt-means {fig=n13-hwt-means width=0.95}
权$|x|^{1/2}$（左）及其对偶权$|x|^{-1/2}$，取$p = 2$（右），定义在$[0, 1]$上。虚线表示均值$\frac23$和$2$。两均值之积为$\frac43$。
:::

::: example ex:hwt-half (线上的重量 $|x|^{1/2}$)
设$p = 2$。在$[0, 1]$上，$w = |x|^{1/2}$与$\frac1w$的均值为$\frac23$和$2$，其乘积为$\frac43$。由伸缩性，这对每个以$0$为一端的区间都成立。对于区间$[-s, 1]$，其中$0 \le s \le 1$，乘积为
$$ \frac43 \cdot \frac{(1 + s^{3/2})(1 + s^{1/2})}{(1 + s)^2} = \frac43 \, (1 + t - 2t^2) , \qquad t = \frac{\sqrt s}{1 + s} \in \Big[0, \frac12\Big] . $$ {#eq:hwt-half}
最大值在$t = \frac14$处取得。它等于$\frac43 \cdot \frac98 = \frac32$，其中$\sqrt s = 2 - \sqrt3$，$s = 7 - 4 \sqrt3 = 0.0718$。对于区间$[r, 1]$，其中$0 < r < 1$，令$u = \sqrt r$，乘积为$\frac43 \cdot \frac{1 + u + u^2}{(1 + u)^2} < \frac43$。经过伸缩和反射，每个区间都是这些情况之一。所以$[|x|^{1/2}]_{A_2} = \frac32$（@fig:hwt-half）。
:::

::: figure fig:hwt-half {fig=n13-hwt-half width=0.8}
$|x|^{1/2}$与$|x|^{-1/2}$在$[-s, 1]$上的均值之积，作为$s$的函数。最大值$\frac32$在$s = 0.0718$处取得。
:::

::: example ex:hwt-jump (一个跳跃)
设对$x < 0$有$w = 1$，对$x > 0$有$w = t > 0$，并设$p = 2$。若区间中长度为$\theta$的部分位于$x > 0$内，则均值之积为$(1 - \theta + \theta t) (1 - \theta + \frac\theta t) = 1 + \theta (1 - \theta) (t + \frac1t - 2)$。最大值在$\theta = \frac12$处取得，所以$[w]_{A_2} = \frac{(1 + t)^2}{4t}$。对$t$和$\frac1t$也是一样，并且当$t \to \infty$时，它按$\frac t4$增长。
:::

## 这个班级$A_1$

当$p \to 1$时，@eq:hwt-ap中的因子$(v_Q)^{p-1}$趋于$\frac1w$在$Q$上的本质上确界。这给出了$p = 1$的定义。

::: definition def:hwt-a1 ($A_1$重量) {lean="none: new; Mathlib has no classes of weights"}
若存在常数$C$，使得对每个立方体$Q$都有下面条件，则称权$w$为**$A_1$权**：
$$ w_Q \le C \, w(x) \qquad \text{for almost every } x \in Q . $$ {#eq:hwt-a1}
这样最小的$C$是特征量$[w]_{A_1}$。
:::

设$w \in A_1$。中心坐标为有理数、边长为有理数的立方体只有可数多个，因此存在一个零测集，在其外面对所有这些立方体@eq:hwt-a1都成立。由$w_Q$关于$Q$的连续性，它对所有满足$x \in Q$的开立方体也成立。以同一中心为球心、半径等于立方体边长的一半的球包含在该立方体内。所以下面的第一个不等式几乎处处成立，第二个由@eq:hwt-lower得到：
$$ Mw \le \frac{2^n}{\omega_n} \, [w]_{A_1} \, w , \qquad\quad Mw \le C w \ \text{ a.e. implies } \ [w]_{A_1} \le \omega_n n^{n/2} \, C . $$ {#eq:hwt-a1-maximal}

若$w \in A_1$且$p > 1$，则在$Q$上有$v \le ([w]_{A_1} / w_Q)^{1/(p-1)}$。所以$A_1 \subseteq A_p$，并且$[w]_{A_p} \le [w]_{A_1}$。同样，当$p < q$时$A_p \subseteq A_q$（@exr:hwt-nested）。

::: example ex:hwt-log-weight ($A_1$的对数)
设$w(x) = \max(1, \log \frac{1}{|x|})$在直线上。设$Q$的端点为$a$和$b$，且$|a| \le b$。函数$w$在$|x|$上递减，所以在$Q$上有$w \ge w(b)$。它在$[0, c]$上的均值关于$c$递减。若$a \ge 0$，则$w_Q$不超过在$[0, b]$上的均值。若$a < 0$，则$W(c) = \int_0^c w \, dx$是凹的，且$W(|a|) + W(b) \le 2 W(\frac{|a| + b}{2})$。所以在两种情形下，$w_Q$都不超过在$[0, \frac b2]$上的均值。当$b \le \frac1e$时，这个均值是$1 + \log \frac2b \le (2 + \log 2) \, w(b)$。当$b > \frac1e$时，它至多为$1 + \log 2e = 2 + \log 2$。因此$w \in A_1$，且$[w]_{A_1} \le 2 + \log 2 < 2.7$。
:::

::: theorem thm:hwt-coifman-rochberg (最大函数的幂) {lean="none: new; Mathlib has no classes of weights"}
设$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$几乎处处不等于$0$，且$Mf < \infty$几乎处处成立。设$0 < s < 1$。则$(Mf)^s$是一个$A_1$权，满足$[(Mf)^s]_{A_1} \le \frac{C}{1 - s}$，其中$C$仅依赖于$n$。
:::

证明将$f$分为靠近$Q$的部分和远离它的部分。对于靠近的部分，由于$s < 1$，$M$对$L^1$的弱界已足够。对于远离的部分，$M$在$Q$上几乎为常数。

::: proof
设$Q$为边长为$\ell$的立方体，设$x \in Q$。令$f_1 = f 1_{3Q}$，$f_2 = f - f_1$。则$Mf \le Mf_1 + Mf_2$。由于$0 < s < 1$，也有$(Mf)^s \le (Mf_1)^s + (Mf_2)^s$。

*近部。* 由@thm:ldiff-maximal-inequality得$\lVert Mf_1 \rVert_{1,\infty} \le 3^n \lVert f_1 \rVert_1$。@prop:hmx-kolmogorov取指数$s < 1$给出
$$ \frac{1}{|Q|} \int_Q (Mf_1)^s \, dy \le \frac{1}{1 - s} \Big( \frac{3^n}{|Q|} \int_{3Q} |f| \, dy \Big)^s . $$
立方体 $3Q$ 位于中心为 $x$、半径为 $2 \sqrt n \, \ell$ 的闭球内。因此右边至多为 $\frac{1}{1 - s} \big( 3^n \omega_n (2 \sqrt n)^n \, Mf(x) \big)^s$。

*远部。* 设$y \in Q$，设$B_r(y)$为一个球，在$f_2$上几乎处处且$0$。则$r > \ell$，因为$3Q$包含所有到$Q$的距离小于$\ell$的点。由于$|x - y| \le \sqrt n \, \ell \le \sqrt n \, r$，球$B_{(1 + \sqrt n) r}(x)$包含$B_r(y)$。所以$|f_2|$在$B_r(y)$上的平均值至多为$(1 + \sqrt n)^n Mf(x)$。对$r$取上确界，得到对所有$y \in Q$成立的$Mf_2(y) \le (1 + \sqrt n)^n Mf(x)$。

*求和。* 对每个$x \in Q$，$(Mf)^s$在$Q$上的平均值至多为$\frac{C}{1 - s} (Mf(x))^s$。这里利用了常数$c \ge 1$满足$c^s \le c$。由于$Mf(x) < \infty$对某个$x \in Q$成立，平均值是有限的，因而$(Mf)^s$是局部可积的。它处处为正，因为$f$几乎处处不为$0$。所以它是一个权，且@eq:hwt-a1成立。
:::

在直线上取$f = 1_{[0, 1]}$时，定理表明$(1 + |x|)^{-s}$是$A_1$权，对$0 < s < 1$成立，因为该函数与$(Mf)^s$的商有界。指数$s = 1$不可能：$\frac{1}{1 + |x|}$在$[0, r]$上的平均值为$\frac{\log(1 + r)}{r}$，当$r$很大时它不超过$\frac{C}{1 + r}$不成立。

::: check chk:hwt-condition
1. $[5w]_{A_p}$用$[w]_{A_p}$如何表示？
2. 利用@eq:hwt-dual和该例求$[|x|^{-1/2}]_{A_2}$。这个权属于$A_1$吗？
3. 在@thm:hwt-coifman-rochberg的证明中，$s = 1$在哪一步失效了？
:::
