---
title: 四舍五入与标准模型
---

$\operatorname{fl}(0.1)$与$\operatorname{fl}(0.2)$的精确和是
$$ 0.3000000000000000166533453693773481063544750213623046875 . $$
它恰好位于双精度下两个邻近值$0.29999999999999998889\ldots$和$0.30000000000000004440\ldots$的正中间，计算机保存较大的那个。它选择保留哪一个，以及它与真实值之间的偏差，是本节的主题。

## 四舍五入到最近值

四舍五入把$F$范围内的实数$x$映射到$\operatorname{fl}(x)$，即$F$中最接近$x$的元素。若两边距离相同，则选择末位数字$d_{p - 1}$为偶数的相邻数。这条“逢半取偶”规则是标准 [@ieee2019] 的默认规则，能防止平局误差朝一个方向累积。在@fig:flp-opening中，平局$5.5$舍入到$6 = (1.10)_2 \cdot 2^2$，而不是$5 = (1.01)_2 \cdot 2^2$。上面的和结果变大，原因相同。

::: theorem thm:flp-rounding (舍入误差是相对的)
设$x$为一个实数，满足$\beta^{e_{\min}} \le \lvert x \rvert \le x_{\max}$，它是$F$中的最大值。则
$$ \operatorname{fl}(x) = x (1 + \delta) , \qquad \lvert \delta \rvert \le u , $$ {#eq:flp-rounding}
也还有 $\operatorname{fl}(x) = x / (1 + \eta)$ 与 $\lvert \eta \rvert \le u$。
:::

::: proof
设$x > 0$，由于四舍五入是对称的，设$\beta^{e} \le x < \beta^{e + 1}$。则$e \ge e_{\min}$，且$x$位于$F$中的两个元素之间，距离为$\operatorname{ulp}(x) = \beta^{e - p + 1}$；对于$e = e_{\max}$，这使用了$x \le x_{\max}$。较近的一个元素最多距离此距离的一半。
$$ \lvert \operatorname{fl}(x) - x \rvert \le \frac{1}{2} \beta^{e - p + 1} = \frac{1}{2} \beta^{1 - p} \beta^{e} \le u \lvert x \rvert . $$
令$\delta = (\operatorname{fl}(x) - x)/x$。对于第二种形式，$\operatorname{fl}(x) \ge \beta^{e}$，因为$\beta^{e}$在$F$中，且四舍五入保持大小顺序，所以同样的界至多为$u \operatorname{fl}(x)$；令$\eta = (x - \operatorname{fl}(x))/\operatorname{fl}(x)$。
:::

::: lean thm:flp-rounding
:::

这是任意系统的N1的@prop:num-rounding。平局$x = 1 + u$时，$\lvert \delta \rvert = u/(1 + u)$，这是最坏情形。@fig:flp-rounding展示了许多实数的相对误差。

::: figure fig:flp-rounding {fig=c1-flp-rounding width=0.9}
双精度下，$[1, 8]$中2000个随机实数$x$的相对舍入误差$\lvert \operatorname{fl}(x) - x \rvert / (u x)$，每个数有80位二进制数字。每个点都在1以下，1是@thm:flp-rounding给出的界。在$[2^{E}, 2^{E + 1})$中，绝对误差至多为$2^{E} u$，因此这些点位于曲线$2^{E}/x$（强调色）之下。
:::

在$\beta^{e_{\min}}$以下，间隔固定，相对误差可能高达1。对于范围内的每个$x$，$\operatorname{fl}(x) = x(1 + \delta) + \eta$成立，其中$\lvert \delta \rvert \le u$，$\lvert \eta \rvert \le \frac{1}{2} \beta^{e_{\min} - p + 1}$，$\delta \eta = 0$。本书很少涉及这个范围，从今以后不再考虑它。

## 标准模型

标准要求$+$、$-$、$\times$、$/$和$\sqrt{\phantom{x}}$的结果精确计算后四舍五入一次（@rem:num-ieee）。因此@thm:flp-rounding为每种运算提供了模型，本章的分析仅基于此模型。

::: definition def:flp-standard-model (标准模型)
设$x$和$y$为$F$的数值，设$\operatorname{op}$为$+$、$-$、$\times$、$/$之一。**浮点运算的标准模型**指出，计算结果满足
$$ \operatorname{fl}(x \operatorname{op} y) = (x \operatorname{op} y)(1 + \delta) , \qquad \lvert \delta \rvert \le u , $$ {#eq:flp-model}
以及$\operatorname{fl}(\sqrt{x}) = \sqrt{x} (1 + \delta)$，其中$\lvert \delta \rvert \le u$，只要结果不溢出，也不小于$\beta^{e_{\min}}$。每次运算的$\delta$可以不同。
:::

::: lean def:flp-standard-model
:::

由@thm:flp-rounding的第二种形式，我们也可以使用$\operatorname{fl}(x \operatorname{op} y) = (x \operatorname{op} y) / (1 + \eta)$，其中$\lvert \eta \rvert \le u$。该模型允许任意不超过$u$的误差，因此其界对每台遵循标准的计算机都成立。有些硬件的精确性质无法由它推出，而少数算法会用到它们。下面是最有用的一个。

::: lemma lem:flp-sterbenz (斯特本茨引理)
设$x$和$y$是$F$中具有$\beta = 2$和$y/2 \le x \le 2y$的数。则$x - y$在$F$中，所以$\operatorname{fl}(x - y) = x - y$恰好成立。
:::

::: proof
两个数都是正数。假设$y \le x$；另一种情况只需交换$x$和$y$。设$y = M_y 2^{e - p + 1}$，其中$e$是$y$的指数，$0 < M_y < 2^{p}$是整数。设$x$的指数至少为$e$，因此$x = M_x 2^{e - p + 1}$，其中$M_x$是整数。于是
$$ x - y = (M_x - M_y) \, 2^{e - p + 1} , \qquad 0 \le x - y \le 2y - y = y , $$
所以$0 \le M_x - M_y \le M_y < 2^{p}$。每个形如$M 2^{e - p + 1}$的数，其中$0 \le M < 2^{p}$是整数，且$e \ge e_{\min}$，都在$F$中，因此$x - y$在$F$中。
:::

::: lean lem:flp-sterbenz
:::

两个接近的数相减，不会产生新的误差。但@sec:flp-cancellation也说明了它的另一面：相减保留了$x$和$y$中原有的误差，这些误差相对于结果来说变得很大。

::: example ex:flp-model-chain (运算链)
对$F$中的数$x$、$y$、$w$，计算$z = (x + y) \cdot w$。两次使用@eq:flp-model，
$$ \hat{z} = \bigl((x + y)(1 + \delta_1)\bigr) w (1 + \delta_2) = z (1 + \delta_1)(1 + \delta_2) , \qquad \lvert \delta_1 \rvert, \lvert \delta_2 \rvert \le u . $$
所以$\hat{z} = z(1 + \theta)$，其中$\lvert \theta \rvert \le 2u + u^2$。一般地，$n$个形如$1 + \delta_i$的因子的乘积是$1 + \theta$，其中$\lvert \theta \rvert \le \gamma_n = nu/(1 - nu)$，条件是$nu < 1$成立；依据@lem:nla-gamma。
:::

许多处理器支持融合乘加$\operatorname{fma}(x, y, z) = \operatorname{fl}(xy + z)$；它只舍入一次。它更快、更精确，但会改变算出的数字。Go在某些处理器上可能融合`x*y + z`；转换`float64(x*y) + z`禁止这种融合，书中的程序在数字关键处会这样处理。

::: pitfall pit:flp-model-range
标准模型仅适用于正常范围。乘积$10^{200} \cdot 10^{200}$溢出为$+\infty$，而$10^{-200} \cdot 10^{-200}$降至$0$。当数值可能超出范围时，应进行数据缩放或使用对数。
:::

::: check chk:flp-rounding
1. 将$x = 2.6$和$x = 4.5$舍入到@fig:flp-opening中的$F(2, 3, -1, 2)$。
2. 在双精度下，$\operatorname{fl}(1 + 3u)$是什么？它是并列情况吗？
3. $x = 3$和$y = 7$满足@lem:flp-sterbenz的条件吗？$\operatorname{fl}(7 - 3)$是否仍然精确？
:::
