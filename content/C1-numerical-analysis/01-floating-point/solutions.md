---
title: 答案与解法
---

## 自测

::: answer chk:flp-numbers
1. 正规数$(1.d_1)_2 \cdot 2^{e}$在$e = -1$时是$1/2, 3/4$，然后是$1, 3/2$和$2, 3$。唯一的正亚正规数是$(0.1)_2 \cdot 2^{-1} = 1/4$。
2. $\operatorname{ulp}(3) = 2^{1 - 52} = 2^{-51} \approx 4.4 \cdot 10^{-16}$。由于$2^{9} \le 1000 < 2^{10}$，$\operatorname{ulp}(1000) = 2^{-43} \approx 1.1 \cdot 10^{-13}$。数$2^{-1030}$小于$2^{-1022}$，所以它的间隙是$2^{-1074}$。
3. $2^{24} + 1 = 16777217$。一直到$2^{24}$的每个整数都至多有24位二进制数字，而$2^{24} + 1$需要25位。
:::

::: answer chk:flp-rounding
1. 在$[2, 4)$中，间隙是$1/2$，所以$2.6$舍入为$2.5$。在$[4, 8)$中，间隙是$1$，而$4.5$是$4 = (1.00)_2 \cdot 2^2$与$5 = (1.01)_2 \cdot 2^2$的平局。$4$的末位是偶数，所以$4.5$舍入为$4$。
2. $1 + 3u$位于$1 + 2u$和$1 + 4u$的正中间，因此是平局。整数$M$对前者是$2^{52} + 1$，对后者是$2^{52} + 2$，所以$\operatorname{fl}(1 + 3u) = 1 + 4u = 1 + 2^{-51}$。
3. 不，$7 > 2 \cdot 3$。但$7 - 3 = 4$出现在每一个二进制系统中，因此结果无论如何都是精确的：这个引理是充分的，而非必要的。
:::

::: answer chk:flp-sums
1. $\gamma_{999999} = 999999 u / (1 - 999999 u) \approx 1.1 \cdot 10^{-10}$.
2. 先加小项：它们的和在很长一段时间内保持精确，由@eq:flp-sum-partial可知，小的部分和给出小的误差。如果$1$先出现，$1 + 2^{-60}$每次都会舍入为$1$。
3. 步骤1：$y = 1$, $t = 1$, $c = 0$, $s = 1$。步骤2：$y = u$, $t = \operatorname{fl}(1 + u) = 1$, $c = (1 - 1) - u = -u$, $s = 1$。步骤3：$y = u - (-u) = 2u$, $t = 1 + 2u$, $c = 2u - 2u = 0$, $s = 1 + 2u$，精确和。
:::

::: answer chk:flp-cancellation
1. $\sqrt{x^2 + 1} - x = 1/(\sqrt{x^2 + 1} + x)$.
2. $\cos 10^{-4} \approx 1 - 5 \cdot 10^{-9}$，所以该因子约为$4 \cdot 10^{8}$：16位有效数字中约丢失8位，如@fig:flp-cancellation所示。
3. 当$b > 0$时。$\sqrt{b^2 - 4ac} \approx b$，且$-b + \sqrt{b^2 - 4ac}$是两个几乎相等的数相减。
:::

::: answer chk:flp-conditioning
1. 对于$1/x$，$\kappa = \lvert x \cdot (-1/x^2) \cdot x \rvert = 1$。对于$\sin$，$\kappa = \lvert x \cos x / \sin x \rvert$。在$\operatorname{fl}(\pi)$处，正弦值约为$1.22 \cdot 10^{-16}$，所以$\kappa \approx 2.6 \cdot 10^{16}$，$\sin \pi = 0$的正确数字无法保证。
2. 当$x$接近1时，其中$\lvert x/(x - 1) \rvert$很大。
3. $\Delta r \approx 2^{-23} \cdot 20^{19} / 19! \approx 5.1$。真实根移动到$20.847$：$5$的偏移远远超出了这一阶估计成立的范 围。
:::

::: answer chk:flp-stability
1. $\operatorname{fl}(xy) = xy(1 + \delta) = \bigl( x(1 + \delta) \bigr) y$，所以对$x$的相对变化$\lvert \delta \rvert \le u$只会使结果精确。
2. 两个误差都是$0$。由@lem:flp-sterbenz，差值$2^{-52}$可以精确算出，因此无需改变数据。
3. 由@prop:flp-recurrence-unstable可知，其值至多为$\frac{1}{31} \cdot 10!/30! \approx 4.4 \cdot 10^{-28}$，远低于最后几步的舍入误差。
:::

::: answer chk:flp-horner
1. $q_3 = 1$，$q_2 = -2$，$q_1 = (-2)(-2) - 2 = 2$，$q_0 = (-2)(2) + 5 = 1$。所以$p(-2) = 1$，$p(x) = (x + 2)(x^2 - 2x + 2) + 1$。
2. 在$n$步中每步有两项，所以$2n$：一个乘积和一个和。
3. 所有项在$x = 1$处均为正数，所以$\operatorname{cond}(p, 1) = 3/3 = 1$。正数项的和不会抵消。
:::

## 练习题

::: solution exr:flp-single
1. $\varepsilon_{\mathrm{mach}} = 2^{-23} \approx 1.19 \cdot 10^{-7}$和$u = 2^{-24} \approx 5.96 \cdot 10^{-8}$。最大的数是$(2 - 2^{-23}) \cdot 2^{127} \approx 3.40 \cdot 10^{38}$，最小的正规数是$2^{-126} \approx 1.18 \cdot 10^{-38}$，最小的亚正规数是$2^{-126 - 23} = 2^{-149} \approx 1.40 \cdot 10^{-45}$。
2. 1位用于符号，23位用于$d_1, \dots, d_{23}$，还有8位，用于254个指数值和两个特殊模式：共32位。
3. 约为$-\log_{10} u \approx 7.2$个十进制数字。
:::

::: solution exr:flp-count
1. 有16个正的正规数和3个正的亚正规数。加上负数和$0$，共有$2 \cdot 19 + 1 = 39$个。
2. 正规数在$d_0$上有$\beta - 1$种选择，其余每位数字有$\beta$种选择，指数有$e_{\max} - e_{\min} + 1$个。亚正规数有$\beta^{p - 1} - 1$种非零数字$d_1, \dots, d_{p - 1}$的选择。
3. 双精度有$2046 \cdot 2^{52}$个正正规数和$2^{52} - 1$个正亚正规数，所以共有$2(2047 \cdot 2^{52} - 1) + 1 = 2^{64} - 2^{53} - 1$个数。差值是无穷大和NaN的$2^{53}$种模式和第二个零$-0$。
:::

::: solution exr:flp-tenth
1. $0.1 = (0.0\,0011\,0011\,0011\ldots)_2$，且数据块$0011$重复。所以$0.1 = (1.1001\,1001\,1001\ldots)_2 \cdot 2^{-4}$，小数点后是数据块$1001$。
2. 我们在小数点后保留13组数字。其后的数字$1001\ldots$超过最后一位单位的半个单位，所以最后一组向上舍入为$1010$。用十六进制写就是`0x1.999999999999ap-4`。
3. 它更大，因为我们向上取整了。相对误差$5.55 \cdot 10^{-17}$约为$u/2$。
:::

::: solution exr:flp-exact
1. 精确的：$3/2$，由$0.75 - 0.5$并依据@lem:flp-sterbenz得到。不精确的：$2^{60} + 1$（$2^{60}$处的间隙是$2^{8}$）、$1/3$（二进制展开无限），以及$2^{-1075}$，这是平局，舍入为$0$。
2. $x - y = k \cdot 2^{-1074}$，其中整数$k \ne 0$，所以$\lvert x - y \rvert \ge 2^{-1074}$；舍入保持这个界限，因为$2^{-1074}$在该格式中。
3. $x = 1.5 \cdot 2^{-1022}$和$y = 2^{-1022}$是正规数，$x - y = 2^{-1023}$是亚正规数。将它置为$0$后，得到$\operatorname{fl}(x - y) = 0$，且$x \ne y$。
:::

::: solution exr:flp-delta-sharp
设$x > 0$和$\beta^{e} \le x < \beta^{e + 1}$，所以$\lvert \operatorname{fl}(x) - x \rvert \le \frac{1}{2} \beta^{e - p + 1} = u \beta^{e}$。若$x \ge \beta^{e} (1 + u)$，则$\lvert \delta \rvert \le u \beta^{e} / x \le u/(1 + u)$。若$\beta^{e} \le x < \beta^{e}(1 + u)$，则$x$比$\beta^{e}$高不到半个间距，所以$\operatorname{fl}(x) = \beta^{e}$和$\lvert \delta \rvert = 1 - \beta^{e}/x < 1 - 1/(1 + u) = u/(1 + u)$。对于$x = 1 + u$，平局时取$1$，且$\lvert \delta \rvert = u/(1 + u)$恰好成立。
:::

::: solution exr:flp-product
1. 对$n$归纳。无论$n - 1$次乘法的顺序如何，乘积都由两个部分积相乘得到，每个部分积的因子更少。由$m$个数组成的部分积至多含$m - 1$个因子$1 + \delta$，最后一次乘法再加一个因子。因此整个乘积含$n - 1$个因子，由@lem:nla-gamma得$\lvert \theta \rvert \le \gamma_{n - 1}$。
2. 把每个运算都写成形式@eq:flp-model，除法也如此：$\operatorname{fl}(a/b) = (a/b)(1 + \delta)$。两个乘积和商的计算值都是$\hat{z} = z(1 + \delta_1)(1 + \delta_2)(1 + \delta_3)$，所以$\hat{z} = z(1 + \theta)$，其中$\lvert \theta \rvert \le \gamma_3$。
3. 各因子的相对误差在一阶上相加；而求和时，绝对误差相加，结果可能远小于其中各项。
:::

::: solution exr:flp-sterbenz-fails
1. $x = 7$ 和 $y = 5/4$：$x - y = 23/4 = (101.11)_2$需要五位有效数字，所以它不在这个系统中。这里$x > 2y$。
2. $x = 7$和$y = 5/2$：$2y = 5 < 7 \le 7.5 = 3y$，而$x - y = 9/2 = (100.1)_2$需要四位有效数字。
3. 证明只用到了两点：$x$和$y$都是$\beta^{e - p + 1}$的整数倍，且$0 \le M_x - M_y \le M_y < \beta^{p}$。这两点在任意进制下都成立。在十进制中，取$p = 3$，令$x = 100$，$y = 0.123$：则$x - y = 99.877$需要五位有效数字。
:::

::: solution exr:flp-rewrite
1. $\dfrac{1}{x + 1} - \dfrac{1}{x} = \dfrac{-1}{x(x + 1)}$.
2. $\sqrt{x^2 + 1} - 1 = \dfrac{x^2}{\sqrt{x^2 + 1} + 1}$.
3. $\sin(a + x) - \sin a = 2 \cos\bigl(a + \tfrac{x}{2}\bigr) \sin \tfrac{x}{2}$.

新公式不会把两个近似相等的数相减。在$x = 10^{8}$处，第1项的第一种形式给出$-1.0000000003187713 \cdot 10^{-16}$，第八位数字是错的；第二种形式给出$-9.999999900000002 \cdot 10^{-17}$，即真实值四舍五入后的结果。
:::

::: solution exr:flp-condition-examples
1. $\kappa = \lvert x \cdot (1/x) / \log x \rvert = 1/\lvert \log x \rvert$在$x = 1$附近很大，其中$\log x$接近$0$。
2. $\kappa = \lvert x \cdot n x^{n - 1} / x^{n} \rvert = n$，因为 $(1 + \varepsilon)^{n} \approx 1 + n\varepsilon$。
3. 由$\lvert \Delta x_i \rvert \le \varepsilon \lvert x_i \rvert$得$\lvert \sum_i \Delta x_i \rvert \le \varepsilon \sum_i \lvert x_i \rvert$，当且仅当$\Delta x_i = \varepsilon \lvert x_i \rvert \operatorname{sign}(s)$时取等。因此$\kappa = \sum_i \lvert x_i \rvert / \lvert s \rvert$成立。该函数是线性的，所以@thm:flp-forward-backward在$C = 0$处成立，而@ex:flp-backward-sum的反向误差$\gamma_{n - 1}$给出@eq:flp-sum-forward除以$\lvert s \rvert$。
:::

::: solution exr:flp-backward-subtraction
1. $\operatorname{fl}(x - y) = (x - y)(1 + \delta) = x(1 + \delta) - y(1 + \delta)$，其中$\lvert \delta \rvert \le u$。每个数据值的相对变化为$\lvert \delta \rvert \le u$。
2. 我们需要$\hat{x} - y = (x - y)(1 + \delta)$，所以$\hat{x} = x + \delta(x - y)$，相对变化为$\lvert \delta \rvert \lvert x - y \rvert / \lvert x \rvert$。当$x = 2^{-60}$、$y = 1$时，结果$\operatorname{fl}(2^{-60} - 1) = -1$满足$\delta = 2^{-60}/(1 - 2^{-60})$，而$x$的相对变化约为$2^{-60} / 2^{-60} = 1$，远大于$u$。
3. 后向误差取决于允许哪些数据发生改变，所以声称后向稳定性时，必须说明允许哪些数据改变。
:::

::: solution exr:flp-float32-sum
1. 递归求和的相对误差约为$0.66$，原因见第2部分。成对求和与补偿求和的误差约为$u = 2^{-24}$或更小。
2. 累计和一旦达到$2^{24}$，相邻浮点数之间的间距是$2$，其一半是$1$。小于$1$的项会被舍去，所以和保持在$2^{24} = 16777216$，而真实和约为$5 \cdot 10^{7}$。
3. 这里的递归界$(n - 1)u \approx 6$没有什么用。成对求和的误差小于$\gamma_{31} \approx 1.8 \cdot 10^{-6}$，补偿求和的误差不超过$2u$。
:::

::: hint exr:flp-dekker
第一部分中，$s \le s + y \le 2s$，四舍五入保持顺序以及数字$s$和$2s$。第二部分中，$t - s$是精确值，因此$(t - s) - y = t - (s + y)$等于$\operatorname{fl}(s + y)$的舍入误差的相反数，在$F$中由@lem:flp-two-sum得到。第5行的减法会使$F$的一个元素发生舍入，但这不会改变任何内容。
:::

::: hint exr:flp-running-bound
由$t_i (1 + \epsilon_i) = x \hat{q}_{i + 1}$得$\lvert t_i \rvert \le \lvert x \rvert \lvert \hat{q}_{i + 1} \rvert / (1 - u)$，并对$\lvert \hat{q}_i \rvert \le \lvert \hat{q}_i \rvert / (1 - u)$给出界。以例子中的$\hat{q}_2 = 1$、$\hat{q}_1 = -1 + 2^{-27}$和$\hat{q}_0 = 0$为例，得到的界约为$3u \approx 3.3 \cdot 10^{-16}$，而真实误差$2^{-54} \approx 5.6 \cdot 10^{-17}$小于它。
:::

::: hint exr:flp-root-condition
第一部分：$p$在$r$处变号，因为$p'(r) \ne 0$。取$\rho > 0$，使得$p(r - \rho) p(r + \rho) < 0$和$p' \ne 0$在$[r - \rho, r + \rho]$上成立。当$\lvert t \rvert$很小时，对$p_t$也有同样的结论；由介值定理和单调性可知它恰有一个根。然后由中值定理得$0 = p_t(r(t)) - p(r) = p'(\xi)(r(t) - r) + t\, r(t)^{k}$；两边除以$t$，再令$t \to 0$。第三部分：在二重根附近，$p(x) \approx \frac{1}{2} p''(r)(x - r)^2$。
:::
