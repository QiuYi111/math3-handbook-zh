---
title: 零点之间
---

我们沿临界带内的水平线段对$\frac{\zeta'}{\zeta}(s)$进行积分。这样的线段不得过于靠近零点。在不超过$1000$的649个高度中，长度为$1$的区间内至多包含两个零点。最大的间隔$6.89$出现在前两个零点之间，之后的间隔都更小。一般而言，长度为$1$的区间内零点很少。

::: lemma lem:anxf-unit-interval (区间长度为一内的零点)
对于$T \ge 2$，对所有非平凡零点求和$\zeta(s)$，
$$ \sum_\rho \frac{1}{1 + (T - \gamma_\rho)^2} = O(\log T) . $$ {#eq:anxf-unit-interval}
所以$O(\log T)$个零具有高度与$|\gamma_\rho - T| \le 1$，尤其$N(T + 1) - N(T) = O(\log T)$。
:::

::: proof
取@eq:anzf-log-derivative在$s = 2 + iT$处的实部。项$B$与$\sum_\rho \operatorname{Re} \frac1\rho$由@eq:anzf-b-sum抵消。左边有界，因为$|\frac{\zeta'}{\zeta}(s)| \le -\frac{\zeta'}{\zeta}(2)$。含$\Gamma$的项由@eq:anzf-digamma得为$-\frac12 \log T + O(1)$。因此
$$ \sum_\rho \operatorname{Re} \frac{1}{2 + iT - \rho} = \tfrac12 \log T + O(1) . $$
每一项是$\frac{2 - \beta_\rho}{(2 - \beta_\rho)^2 + (T - \gamma_\rho)^2} \ge \frac{1}{4 + (T - \gamma_\rho)^2} \ge \frac14 \cdot \frac{1}{1 + (T - \gamma_\rho)^2}$。一个零加上$|\gamma_\rho - T| \le 1$会使总和增加至少$\frac12$。@eq:anxf-unit-interval
:::

::: proposition prop:anxf-local-sum (局部和)
设$-1 \le \sigma \le 2$和$|t| \ge 2$，且设$s = \sigma + it$不是$\zeta$的零点。则存在一个绝对常数
$$ \frac{\zeta'}{\zeta}(s) = \sum_{|t - \gamma_\rho| \le 1} \frac{1}{s - \rho} + O(\log|t|) . $$ {#eq:anxf-local-sum}
:::

::: proof
通过共轭，我们可以取 $t > 0$。设 $s_0 = 2 + it$，并将 @eq:anzf-log-derivative 在 $s_0$ 处从 $s$ 处的同一公式中相减。值 $\frac{\zeta'}{\zeta}(s_0)$ 是有界的。数 $\frac s2 + 1$ 和 $\frac{s_0}{2} + 1$ 的实部至少为 $\frac12$，因此含有 $\Gamma$ 的两项是 $O(\log t)$。含有极点的项是有界的。剩下的部分是
$$ \sum_\rho \Big( \frac{1}{s - \rho} - \frac{1}{s_0 - \rho} \Big) . $$
若$|t - \gamma_\rho| > 1$，则该项为$\frac{s_0 - s}{(s - \rho)(s_0 - \rho)}$。其大小至多为$\frac{3}{(t - \gamma_\rho)^2} \le \frac{6}{1 + (t - \gamma_\rho)^2}$。由@lem:anxf-unit-interval可知，这些项相加得$O(\log t)$。其中有$O(\log t)$个零点满足$|t - \gamma_\rho| \le 1$，对于这些零点，有$|\frac{1}{s_0 - \rho}| \le 1$。因此我们也可以忽略这些分数。
:::

::: lemma lem:anxf-good-heights (好的高度)
1. 每一个区间$[T, T + 1]$都包含一个数$T_1$，其中$T \ge 2$，使得
$$ \frac{\zeta'}{\zeta}(\sigma + it) = O(\log^2 T) \qquad \text{for } t = \pm T_1 \text{ and } \sigma \ge -1 . $$ {#eq:anxf-good-heights}
2. 设 $\sigma \le -1$，且对所有整数 $k \ge 1$有 $|s + 2k| \ge \frac12$。则 $\frac{\zeta'}{\zeta}(s) = O(\log 2|s|)$。

所有常数都是绝对的。
:::

::: proof
*第一部分。* 由@lem:anxf-unit-interval可知，该区间至多包含$m$个高度，满足$m = O(\log T)$。把它分成$m + 1$等份。其中一份开区间里没有高度，我们取它的中心作为$T_1$。于是$|T_1 - \gamma_\rho| \ge \frac{1}{2(m + 1)}$对每个零点成立。当$-1 \le \sigma \le 2$时，@eq:anxf-local-sum中的和有$O(\log T)$项，每一项至多为$2(m + 1)$。当$\sigma \ge 2$时，函数有界；当$t = -T_1$时，我们用共轭。

*第二部分.* 函数方程 @eq:anzf-factor 给出
$$ \frac{\zeta'}{\zeta}(s) = \log 2\pi + \frac\pi2 \cot \frac{\pi s}{2} - \frac{\Gamma'}{\Gamma}(1 - s) - \frac{\zeta'}{\zeta}(1 - s) . $$ {#eq:anxf-left}
这里 $\operatorname{Re}(1 - s) \ge 2$，所以最后一项有界，含有 $\Gamma$ 的项是 $O(\log 2|s|)$。余切有界，因为 $s$ 到每一个偶整数的距离至少为 $\frac12$。
:::

下一节表明，从良好高度$T_1$返回$T$的成本很小。对于角色，相同的结果成立，且常数与$q$无关。

::: remark rem:anxf-local-l (对特征也同样成立)
设$\chi$为模$q > 1$的本原特征，其奇偶性为$a$，且$\mathcal{L} = \log(q(|t| + 2))$如@eq:anch-script-l所述。对于$L(s, \chi)$的非平凡零点及每一个实数$t$
$$ \sum_\rho \frac{1}{1 + (t - \gamma_\rho)^2} = O(\mathcal{L}) . $$ {#eq:anxf-unit-interval-l}
对于$-\frac12 \le \sigma \le 2$以及每一个$t$，如果$s$不是零且$s \neq 0$，
$$ \frac{L'}{L}(s, \chi) = \frac{1 - a}{s} + \sum_{|t - \gamma_\rho| \le 1} \frac{1}{s - \rho} + O(\mathcal{L}) . $$ {#eq:anxf-local-sum-l}
证明过程相同，只是将@eq:anzf-log-derivative替换为@cor:anch-log-derivative。现在$t$也可以很小，因为$1$处没有极点。但对于$a = 0$，含有$\Gamma(\frac s2)$的项在$s = 0$处有极点：$\frac{\Gamma'}{\Gamma}(\frac s2) = \frac{\Gamma'}{\Gamma}(\frac s2 + 1) - \frac2s$。这得到分数$\frac{1 - a}{s}$。
:::

::: check chk:anxf-local
1. 由@prop:anxf-s-bound推得$N(T + 1) - N(T) = O(\log T)$。
2. 在@prop:anxf-local-sum中，为什么不能让零点求和时不含第二个分数？
3. 在@lem:anxf-good-heights第2部分的证明中，哪里在$s = -4$处失效？
:::
