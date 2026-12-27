---
title: 减法与除法
---

加法和乘法不满足交换律，所以减法和除法各有两种形式。左减法和左除法与自然数中的情况一样，右减法和右除法则不成立。本节证明左形式，下一节的标准型需要用到它们。

## 左减与除法

::: theorem thm:oar-division (减法与除法)
设$\alpha$和$\gamma$为序数。

1. 若$\alpha \le \gamma$，则恰有一个序数$\beta$满足$\alpha + \beta = \gamma$。
2. 若$\beta > 0$，则恰有一个序数$q$和一个序数$r$满足

$$
\alpha = \beta \cdot q + r \quad \text{and} \quad r < \beta .
$$ {#eq:oar-division}
:::

::: proof
1. 设$D = \{\xi : \alpha \le \xi < \gamma\}$，赋予$\gamma$的顺序，并设$\beta = \operatorname{type}(D)$。集合$\gamma$是在$\alpha$后接$D$，因此它同构于$\alpha \oplus D$，并且由@prop:oar-add-type得$\gamma = \alpha + \beta$。若另有$\alpha + \beta' = \gamma$，则由左消去律（@prop:oar-add-laws的第4部分）可得$\beta' = \beta$。
2. 设$S = \{\xi : \beta \cdot \xi \le \alpha\}$。它包含$0$。由于$\beta \ge 1$，@prop:oar-mul-laws的第6部分给出$\xi = 1 \cdot \xi \le \beta \cdot \xi$，所以$S$的每个元素至多为$\alpha$，因此$S$是集合。设$q = \sup S$。由@prop:oar-mul-laws的第8部分，$\beta \cdot q = \sup \{\beta \cdot \xi : \xi \in S\} \le \alpha$，所以$q \in S$，且$q$是$S$的最大元素。由第1部分，存在$r$满足$\beta \cdot q + r = \alpha$。若$r \ge \beta$，则$\alpha \ge \beta \cdot q + \beta = \beta \cdot (q + 1)$，且$q + 1 \in S$，这不可能。所以$r < \beta$。

为证明唯一性，设$\beta \cdot q + r = \beta \cdot q' + r'$，其中$r, r' < \beta$，并假设$q < q'$。则$q + 1 \le q'$，且

$$
\beta \cdot q' + r' \ge \beta \cdot (q + 1) = \beta \cdot q + \beta > \beta \cdot q + r ,
$$

由@prop:oar-mul-laws的第3、4部分和@prop:oar-add-laws的第3、6部分，可得矛盾。因此$q = q'$，再由左消去律得$r = r'$。
:::

::: lean thm:oar-division
:::

我们用 $\gamma - \alpha$ 表示第1部分的 $\beta$，称 $q$ 和 $r$ 为 $\alpha$ 除以 $\beta$ 的商和余数。Mathlib 将它们记作 $\alpha / \beta$ 和 $\alpha \mathbin{\%} \beta$。

::: example ex:oar-division (除法)
1. 将$\alpha = \omega^2 + \omega \cdot 3 + 5$除以$\omega$。由左分配律$\omega \cdot (\omega + 3) = \omega^2 + \omega \cdot 3$，得$\alpha = \omega \cdot (\omega + 3) + 5$，商为$\omega + 3$，余数为$5 < \omega$。
2. 将$\omega^2 + 5$除以$\omega \cdot 2$。这里$\omega \cdot 2 \cdot \omega = \omega \cdot (2 \cdot \omega) = \omega^2$，所以商是$\omega$，余数是$5$。
3. 从左边相减：$\omega \cdot 2 - \omega = \omega$，和$(\omega + 5) - 3 = \omega + 5$，因为$3 + (\omega + 5) = \omega + 5$。
:::

## 右边不成立

右减法要求$\xi$与$\xi + \alpha = \gamma$。它对$\alpha = 1$和$\gamma = \omega$无解：一个序数$\xi + 1$是后继序数，而$\omega$是极限序数。右除法要求$\xi$与$\xi \cdot \beta = \alpha$。对于$\beta = 2$和$\alpha = \omega$，不存在这样的情况：当$\xi$为自然数时，$\xi \cdot 2 = \xi + \xi$也是自然数，且至少为$\omega \cdot 2$当$\xi \ge \omega$成立。例题的第三部分显示了另一个与自然数的不同之处：$(\omega + 5) - 3$不小于$\omega + 5$。

::: check chk:oar-division
1. 求$\omega \cdot 7 + 4$除以$\omega \cdot 2$的商与余数，以及$\omega^3$除以$\omega + 1$的商与余数。
2. 计算 $\omega^2 - \omega$ 和 $(\omega^2 + \omega) - \omega^2$。
3. 是否存在序数$\xi$带有$\xi + \omega = \omega^2$？是否存在序数$\xi + 1 = \omega^2$？
:::
