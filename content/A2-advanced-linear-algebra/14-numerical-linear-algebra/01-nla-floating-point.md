---
title: 浮点数
---

计算机用固定数量的二进制数字存储实数。N1 介绍了格式`float64`（@def:num-float）：数写成$\pm m \cdot 2^{E - 52}$，其中整数$m$有53位二进制数字，对范围内的实数$x$，存储值$\operatorname{fl}(x)$是与它最接近的这种数。我们需要用到这种格式中的一个数。

::: definition def:nla-machine-epsilon (机器精度) {lean="none: the rounding model is an assumption about the hardware; the proofs of backward stability are in C3"}
浮点格式的**机器精度**$\varepsilon_{\mathrm{mach}}$是从1到下一个更大的浮点数的距离。单位舍入误差是$u = \varepsilon_{\mathrm{mach}} / 2$。
:::

对于`float64`，1到2之间的数间距为$2^{-52}$，所以$\varepsilon_{\mathrm{mach}} = 2^{-52} \approx 2.2 \cdot 10^{-16}$，且$u = 2^{-53}$是有@prop:num-rounding个数。有些书（包括@trefethenbau1997）把$u$称为机器精度。@fig:nla-floating-line展示了一个只有三位二进制数字的玩具格式，其中的间隔大到可以看见。

::: figure fig:nla-floating-line {fig=a2-nla-floating-line width=0.95}
三位二进制数字的玩具格式的正数，$(1.d_1 d_2)_2 \cdot 2^e$，其中$e = -2, \dots, 2$。每个区间$[2^e, 2^{e + 1})$内有四个数，且从一个区间到下一个区间，间隔翻倍。1之后的间隔为$\varepsilon_{\mathrm{mach}} = 2^{-2}$。间隔除以该数，始终介于$\varepsilon_{\mathrm{mach}} / 2$与$\varepsilon_{\mathrm{mach}}$之间。
:::

IEEE 标准对每次运算的结果只舍入一次（@rem:num-ieee）。因此，对于能精确存储的实数$x$和$y$，以及对每个运算$\circ = +, -, \times, /$，
$$ \operatorname{fl}(x \circ y) = (x \circ y)(1 + \delta) , \qquad \lvert \delta \rvert \le u , $$ {#eq:nla-model}
只要结果在范围内。本章所有分析都只用到@eq:nla-model。一连串运算会使这些因子相乘，下一个引理把它们集中起来。

::: lemma lem:nla-gamma (舍入因子的乘积)
设$\lvert \delta_i \rvert \le u$，其中$i = 1, \dots, n$且$nu < 1$。则$\prod_{i = 1}^{n} (1 + \delta_i) = 1 + \theta$，其中
$$ \lvert \theta \rvert \le \gamma_n = \frac{nu}{1 - nu} . $$
:::

::: proof
每个因式都是正数，所以乘积介于$(1 - u)^n$和$(1 + u)^n$之间。由$e^{-t} \ge 1 - t$得$e^{t} \le 1/(1 - t)$，其中$0 \le t < 1$。所以$(1 + u)^n \le e^{nu} \le 1/(1 - nu) = 1 + \gamma_n$。另一方面，由伯努利不等式得$(1 - u)^n \ge 1 - nu \ge 1 - \gamma_n$。所以$\lvert \theta \rvert \le \gamma_n$。
:::

::: lean lem:nla-gamma
:::

对于$n u \le 0.01$，界为$\gamma_n \le 1.01 \, nu$。在`float64`中，这个界成立到$n \approx 10^{14}$，所以$\gamma_n$大约是$n$倍的$u$。

::: proposition prop:nla-dot (内积的舍入误差) {lean="none: the rounding model is an assumption about the hardware; the proofs of backward stability are in C3"}
设$x, y \in \mathbb{R}^n$是浮点数，设$\hat{s}$是按从左到右的顺序，在@eq:nla-model下计算$s = \sum_i x_i y_i$得到的值。则
$$ \hat{s} = \sum_{i = 1}^{n} x_i y_i (1 + \theta_i) , \quad \lvert \theta_i \rvert \le \gamma_n , \qquad \text{so} \qquad \lvert \hat{s} - s \rvert \le \gamma_n \sum_{i = 1}^{n} \lvert x_i y_i \rvert . $$ {#eq:nla-dot}
:::

::: proof
乘积$x_i y_i$只舍入一次。第一次包含它的部分和之后，每加一次，最多再舍入一次，总共最多舍入$n - 1$次。因此，$x_i y_i$乘到$\hat{s}$上时，最多经过$n$个形如$1 + \delta$的因子，由@lem:nla-gamma得$\lvert \theta_i \rvert \le \gamma_n$。$\lvert \hat{s} - s \rvert$的上界由三角不等式得出。
:::

读@eq:nla-dot有两种方式。作为上界，它说明当各项不抵消时，$\hat{s}$接近$s$，即当$\sum \lvert x_i y_i \rvert$并不远大于$\lvert s \rvert$时。如果发生抵消，$\hat{s}$的相对误差可能很大。第二种理解更佳。令$\hat{y}_i = y_i (1 + \theta_i)$，则$\hat{s} = x^{\mathsf T} \hat{y}$恰好成立：计算值是$x$与一个向量$\hat{y}$的精确内积，而该向量$y$在每项上相对于原向量的差异最多为$\gamma_n$。下一节将这种第二种理解定为定义。

乘积$Av$和$AB$由内积构成，因此每个元素都满足同样的界。特别地，$\lvert \operatorname{fl}(Av) - Av \rvert \le \gamma_n \lvert A \rvert \lvert v \rvert$，其中$\lvert A \rvert$是把每个元素取绝对值得到的矩阵，且不等式按元素成立。

::: check chk:nla-floating
1. 格式`float32`保留24位二进制数字。求它的$\varepsilon_{\mathrm{mach}}$和$u$。
2. 求$\gamma_3$在`float64`中的值，保留两位有效数字。
3. 在`float64`中，取$x = (1, 1)$和$y = (1, -1 + 2^{-52})$。@eq:nla-dot对$\hat{s}$的相对误差说了什么？
:::
