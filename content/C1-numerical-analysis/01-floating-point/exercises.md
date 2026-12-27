---
title: 练习
---

::: exercise exr:flp-single {level=1}
IEEE 单精度格式有 $\beta = 2$、$p = 24$、$e_{\min} = -126$ 和 $e_{\max} = 127$。

1. 求$\varepsilon_{\mathrm{mach}}$和$u$，以及最大的数、最小的正规数和最小的次正规数，分别用 2 的幂和十进制表示。
2. 这个格式需要多少位来表示符号、指数以及$d_0$之后的数字？
3. 这种格式的数大约能保持多少位正确的十进制数字？
:::

::: exercise exr:flp-count {level=1}
1. 计算系统$F(2, 3, -1, 2)$（见@ex:flp-toy）中的数的个数，包括负数和$0$。
2. 证明$F(\beta, p, e_{\min}, e_{\max})$中有$(e_{\max} - e_{\min} + 1)(\beta - 1) \beta^{p - 1}$个正的正规数和$\beta^{p - 1} - 1$个正的次正规数。
3. 统计双精度数值的个数。与64位的$2^{64}$模式进行比较，并解释其差异。
:::

::: exercise exr:flp-tenth {level=1}
1. 求$0.1$的二进制展开式。哪些数字块会重复？
2. 四舍五入到53位有效二进制数字，并证明$\operatorname{fl}(0.1) = (1.1001\,1001 \ldots 1001\,1010)_2 \cdot 2^{-4}$，在 Go 中写作`0x1.999999999999ap-4`。
3. $\operatorname{fl}(0.1)$比$0.1$大还是小？它的相对误差是$5.55 \cdot 10^{-17}$。用$u$为单位表示。
:::

::: exercise exr:flp-exact {level=1}
1. 下列结果中，哪些在双精度下等于精确的实数：$\operatorname{fl}(2^{60} + 1)$、$\operatorname{fl}(3/2)$、$\operatorname{fl}(0.75 - 0.5)$、$\operatorname{fl}(1/3)$和$\operatorname{fl}(2^{-1074}/2)$？为每一项给出理由。
2. 证明对于双精度数值$x \ne y$，有$\operatorname{fl}(x - y) \ne 0$。利用每种格式的数都是$2^{-1074}$的整数倍这一事实。
3. 将次正规结果置为$0$的处理器会破坏第2部分的结论。找出$x \ne y$，使得$x - y$的大小小于$2^{-1022}$。
:::

::: exercise exr:flp-delta-sharp {level=2}
证明@thm:flp-rounding的更精确形式：$\operatorname{fl}(x) = x(1 + \delta)$，其中$\lvert \delta \rvert \le u/(1 + u)$。分别处理$\beta^{e} \le \lvert x \rvert < \beta^{e}(1 + u)$和$\lvert x \rvert \ge \beta^{e}(1 + u)$两种情形，并证明$x = 1 + u$达到该界。
:::

::: exercise exr:flp-product {level=2}
1. 设$x_1, \dots, x_n$是$F$中的数，设$\hat{P}$是它们在标准模型下按任意顺序计算的乘积，无溢出，且结果不低于正规范围。证明$\hat{P} = x_1 \cdots x_n (1 + \theta)$，其中$\lvert \theta \rvert \le \gamma_{n - 1}$。
2. 为计算得到的$x_1 x_2 / (x_3 x_4)$给出相同的界。
3. 与@thm:flp-recursive-sum比较。为什么乘积的相对误差对所有数据的都很小，而和的相对误差却不是？
:::

::: exercise exr:flp-sterbenz-fails {level=2}
1. 在系统$F(2, 3, -1, 2)$的@ex:flp-toy中，找出两个数$x > y > 0$，使其差不在该系统中。验证它们不满足$y/2 \le x \le 2y$。
2. 证明@lem:flp-sterbenz中的条件不能减弱为$y/2 \le x \le 3y$：找出$F(2, 3, -1, 2)$中的数$2y < x \le 3y$，它们的差不属于该系统。
3. 验证@lem:flp-sterbenz的证明对任意进制$\beta$都成立。然后，在$p = 3$的十进制系统中找出数$x > 2y > 0$，它们的差需要超过三位数字。
:::

::: exercise exr:flp-rewrite {level=2}
改写每个表达式，使其在给定的$x$处不发生相消，并在 Go 中代入一个$x$的值检验你的公式。

1. 当$x$很大时，改写$\dfrac{1}{x + 1} - \dfrac{1}{x}$。
2. 当$x$很小时，改写$\sqrt{x^2 + 1} - 1$。
3. 当$x$很小且$a$固定时，改写$\sin(a + x) - \sin a$。
:::

::: exercise exr:flp-condition-examples {level=2}
1. 求 $\kappa_f(x)$ 对 $f(x) = \log x$ 的导数。它在何处较大？
2. 求 $\kappa_f(x)$ 对 $f(x) = x^{n}$ 的导数。为何它与 $x$ 无关？
3. 对于总和$f(x) = x_1 + \dots + x_n$，通过$\varepsilon = \max_i \lvert \Delta x_i \rvert / \lvert x_i \rvert$来衡量数据的变化。证明条件数为$\sum_i \lvert x_i \rvert / \lvert \sum_i x_i \rvert$，且@ex:flp-backward-sum和@thm:flp-forward-backward可还原为@eq:flp-sum-forward。
:::

::: exercise exr:flp-backward-subtraction {level=2}
1. 证明两个$F$中的数的计算差$\operatorname{fl}(x - y)$等于$x(1 + \delta)$与$y(1 + \delta)$的精确差，因此当两个数据都可以改变时，其反向误差至多为$u$。
2. 现在只让$x$改变。求使$\operatorname{fl}(x - y)$成为精确值的$x$的相对变化，并用例子说明它可能远大于$u$。
3. 这说明了在@eq:flp-backward-error中范数的选择有何影响？
:::

::: exercise exr:flp-float32-sum {level=2 compute=true}
复制 `SumRecursive`、`SumPairwise` 和 `SumKahan` 中的 `examples/C1/floating` 的版本至 `float32`。从 $[0, 1]$ 中均匀抽取 $n = 10^{8}$ 个数，存入 `float32`，并使用 `float32` 中的三种方法以及 `SumKahan` 在 `float64` 中的方法进行求和。

1. 以`float64`的补偿和作为精确值，打印每个`float32`结果的相对误差。
2. `float32` 中的递归和在接近 $2^{24} \approx 1.7 \cdot 10^{7}$ 时停止增长。用 $\operatorname{ulp}$ 解释原因。
3. 将三个误差与@thm:flp-recursive-sum、@prop:flp-pairwise和@thm:flp-kahan的界限以及@fig:flp-summation进行比较。
:::

::: exercise exr:flp-dekker {level=3}
本题证明@thm:flp-kahan背后的命题的主要情形。设$s \ge y \ge 0$是$\beta = 2$的系统中的数，并设$t = \operatorname{fl}(s + y)$。

1. 证明$s \le t \le 2s$，并由@lem:flp-sterbenz得出$\operatorname{fl}(t - s) = t - s$。
2. 证明$(t - s) - y$包含于$F$，因此@alg:flp-kahan的第5行是精确的。
3. 由此可得：对于非负项，只要每个部分和至少等于下一项，@thm:flp-kahan的证明就不需要附加假设。
:::

::: exercise exr:flp-running-bound {level=3}
重新推导@eq:flp-running，不丢掉任何一项。证明
$$ \lvert \hat{q}_0 - p(x) \rvert \le \frac{u}{1 - u} \Bigl( 2 \sum_{i = 0}^{n} \lvert \hat{q}_i \rvert \lvert x \rvert^{i} - \lvert \hat{q}_0 \rvert - \lvert \hat{q}_n \rvert \lvert x \rvert^{n} \Bigr) $$
当$\mu$被精确计算时。然后手算$p(x) = x^2 - 2x + 1$在$x = 1 + 2^{-27}$处的误差界，其中计算值为$0$，精确值为$2^{-54}$。
:::

::: exercise exr:flp-root-condition {level=3}
设$r$是多项式$p$的一个单根，且$p_t(x) = p(x) + t x^{k}$。

1. 证明：对所有很小的$\lvert t \rvert$，多项式$p_t$在围绕$r$的固定区间内恰好有一个根$r(t)$；并且$r(t)$在$t = 0$处可微，导数为$r'(0) = -r^{k}/p'(r)$。
2. 得出@eq:flp-root-shift，且$r$关于$a_k \ne 0$的相对条件数为$\lvert a_k r^{k - 1}/p'(r) \rvert$。
3. 对于一个重数为 2 的根$r$，证明一个变化$t$可使该根移动约$\sqrt{\lvert t \rvert}$。
:::

::: exercise exr:flp-kahan-full {level=4 source=kahan1965}
完整证明@thm:flp-kahan，不对@alg:flp-kahan的第5行作任何假设，并求出$O(nu^2)$项中的常数。然后阅读 Kahan 的一页笔记（其中给出了该方法）以及[@goldberg1991，定理8]的证明。
:::

::: exercise exr:flp-wilkinson-roots {level=4 source=wilkinson1959}
用@eq:flp-root-shift计算威尔金森多项式@eq:flp-wilkinson的每个根关于$a_{19}$的相对条件数。解释为什么在改变$2^{-23}$时，10 到 19 的根变为复数，而直到 8 的根保持为实数，并与威尔金森的描述作比较。
:::

## 谈谈它

- 告诉朋友，为什么在程序中 `0.1 + 0.2 == 0.3` 是错误的，以及为什么打印出的值 `0.1` 并不表示存储的数值是精确的。
- 一个程序给出了错误答案。讨论你将如何判断问题是病态的（ill conditioned）还是算法不稳定的，结合@fig:flp-error-model和本章的例子。
- 是用一种速度慢但始终准确的求和方法，还是用一种速度快且对大多数数据都准确的求和方法？结合@sec:flp-sums中的代价和误差界讨论。
- 小项目：编写一个 Go 程序，计算$(x - 2)^9$在接近 2 的多个点上的展开形式值，使用霍纳法（Horner's method）并给出运行误差界。制作类似@fig:flp-horner的图表，并标出计算值符号可以信赖的区域。
