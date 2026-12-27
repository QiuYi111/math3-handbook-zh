---
title: 答案与解法
---

## 自我检测

::: answer chk:labs-opening
1. 这些阶数分别是：$1$在$0$处，$-1$在$i$和$-i$处，以及$\operatorname{ord}_\infty = 2 - 1 = 1$。总和是$1 - 1 - 1 + 1 = 0$。
2. 所有实点处的阶都是$0$，无穷远点处的阶是$2$。所以总和是$2$。不可约多项式$t^2 + 1$的素位漏掉了。那里的阶是$-1$，权重是它的次数$2$。
3. $x = \pm\frac83$。一个有理数由它在各素数处的阶（差一个正负号）决定，所以有两个。
:::

::: answer chk:labs-definition
1. 例如$\lvert f \rvert = 2^{-n}$，其中$n$是$f$在$t = 0$处的阶。域$\mathbb{F}_2(t)$不是$\mathbb{F}_2$的代数扩张，因为$t$是超越元。
2. 是，因为$\lvert 2 \rvert > 1$。由@prop:labs-characteristic-p的第3部分，$\lvert 2 \rvert = 2^s = \frac32$，所以$s = \log_2\frac32 = 0.58\dots$和$\lvert 3 \rvert = 3^s = 1.90\dots$。
3. 一个阿基米德赋值具有$\lvert 3 \rvert = 3^s > 1$。因此这个赋值是非阿基米德的，且在$\mathbb{Q}$上非平凡。由@thm:padl-ostrowski知，它在$\mathbb{Q}$上是$\lvert x \rvert_3$的幂。故有$\lvert 2 \rvert = 1$、$\lvert 6 \rvert = \frac12$和$\lvert \frac59 \rvert = 4$。若$K$的特征为$p$，则$\lvert 3 \rvert$是$0$或$1$，因此这种情况不会发生。
:::

::: answer chk:labs-geometry
1. 差$10 - 1 = 9$的大小是$\frac19$，所以$D(1, \frac19) = D(10, \frac19)$。这个圆盘在$D(4, \frac13) = D(1, \frac13)$里，因为$\lvert 4 - 1 \rvert_3 = \frac13$。圆盘$D(5, \frac13)$与$D(4, \frac13)$不相交，因为$\lvert 5 - 4 \rvert_3 = 1$，所以也与小圆盘不相交。
2. 五个。我们把一个点移到$0$。这样所有点都在$\mathbb{Z}_5$里，而距离$1$意味着它们的模$5$不同。点$0, 1, 2, 3, 4$达到了上界。
3. 两个最大的尺寸相等，所以 $\lvert x_3 \rvert = 5$。
:::

::: answer chk:labs-valuation
1. 这些赋值是 $2$、$-2$ 和 $0$。因此 $\frac95$ 在 $\mathfrak{m}_K$ 中，$\frac59$ 不在 $\mathcal{O}_K$ 中，而 $\frac{10}{7}$ 是一个单位。由于 $10 \equiv 1$ 和 $7 \equiv 1 \pmod 3$，其类是 $1$。
2. 不是。如果它是离散的，那么两个数都是同一个数的幂，即$2^m = 3^n$，其中$m, n \geq 1$是整数。这是错的。由@prop:labs-value-group可知值群是稠密的。
3. 两个绝对值等价，因此具有相同的赋值环，即形如$\frac ab$的分数$5 \nmid b$。两者都具有归一化的赋值$v_5$。
:::

::: answer chk:labs-approximation
1. 例如 $a = \frac{10}{21}$。它的尺寸是 $3$、$\frac12$、$\frac15$ 和 $\frac{10}{21}$。
2. 是的，我们取$a_1 = \frac18$、$a_2 = 9$、$a_\infty = 100$和$\varepsilon = 10^{-6}$中的@thm:labs-weak-approximation。然后得到$\lvert x - \frac18 \rvert_2 < 8 = \lvert \frac18 \rvert_2$，所以由@eq:padl-isosceles得$\lvert x \rvert_2 = 8$。同样地，$\lvert x - 9 \rvert_3 < \frac19$给出$\lvert x \rvert_3 = \frac19$。
3. 对于$n = 1$，我们需要一个大小大于$1$的元素。而在@prop:padl-equivalent中，我们用于$n = 2$。该命题如果第一个绝对值是平凡的而第二个不是，则为假，因为此时第3部分成立而第1部分不成立。
:::

::: answer chk:labs-rational-functions
1. $t^2 + 1 = (t + 1)^2$，而$t^3 + t^2 + 1$是不可约的。各处的阶是：$2$处为$t + 1$，$-1$处为$t^3 + t^2 + 1$，$3 - 2 = 1$处为$\infty$。以次数为权重，总和是$2 - 3 + 1 = 0$。
2. 次数$1$：$t$、$t + 1$、$t + 2$和$\infty$，共四个。次数$2$：共有$9$个首一多项式，其中$6$个是两个一次因式的乘积。所以有三个不可约的：$t^2 + 1$、$t^2 + t + 2$和$t^2 + 2t + 2$。
3. $t - a$和$\infty$的次数都是$1$，剩余域是$\mathbb{R}$。$t^2 + bt + c$当$b^2 < 4c$时次数为$2$，剩余域是$\mathbb{C}$。
:::

::: answer chk:labs-gauss-norm
1. 各项的大小为$\frac{r^3}{2}$、$r$和$\frac14$。对于$r = \frac14$，范数是$\frac14$；对于$r = 1$，它是$1$；对于$r = 4$，它是$32$。
2. 对于$r = \frac14$，其中$x$和$4$相等；以及对于$r = \sqrt 2$，其中$\frac{r^3}{2} = r$。
3. 强三角不等式不成立：和的大小不必小于或等于其各项最大大小。对于$g = h = x + 1$，我们有$gh = x^2 + 2x + 1$，其中最大系数为$2$，但范数的乘积为$1$。
:::

::: answer chk:labs-archimedean
1. 对于$0 < s \leq 1$。对于$s > 1$，三角不等式在$1 + 1$中不成立，因为$2^s > 2$。
2. 仅在$z = 3$，因为$f(z) = \lvert 9 - 3(z + \bar z) + z\bar z \rvert = \lvert 3 - z \rvert^2$。
3. 域$\mathbb{Q}(i)$不完整。它的完备化是$\mathbb{C}$。
:::

::: answer chk:labs-computing
1. 设$e \equiv c \pmod M$。那么$\frac le \equiv nc^{-1} \pmod M$；如果$c \not\equiv 1$且$n$与$M$互素，它就不等于$n$。可以用$l \equiv nc \pmod M$来修正。
2. 我们有$d = 1$、$M = 3$、$n = 1$和$\varepsilon = \frac12$。所以$j = 1$和$e = 4$。数字$l \equiv 1 \pmod 3$最接近$40$的是$40$。答案是$x = \frac{40}{4} = 10$，而$10 - 1 = 9$的大小是$\frac19 \leq \frac13$。
3. 如果$q$能整除余式，且$q$是次数较小的多项式的乘积，那么这样的因式也能整除余式。但所有次数较小的因式已在之前被提取出来。
:::

## 练习题

::: solution exr:labs-orders
我们有 $\frac{t^3 + 1}{t^2 + t} = \frac{(t + 1)(t^2 - t + 1)}{t(t + 1)} = \frac{t^2 - t + 1}{t}$。所以 $\operatorname{ord}_t = -1$，且 $\operatorname{ord}_\infty = 1 - 2 = -1$ 在所有三种情况下均成立。

在$\mathbb{Q}$上，多项式$t^2 - t + 1$没有零点，在$\mathbb{F}_2$上它是$t^2 + t + 1$。两种情况下它都是不可约的，该处的阶是$1$，和为$2 - 1 - 1 = 0$。在$\mathbb{F}_3$上，它是$t^2 + 2t + 1 = (t + 1)^2$。因此在$t + 1$处的阶是$2$，和仍为$2 - 1 - 1 = 0$。其他所有阶都是$0$。
:::

::: solution exr:labs-sizes
$\lvert x \rvert_\infty = \frac{12}{35}$、$\lvert x \rvert_2 = \frac14$、$\lvert x \rvert_3 = \frac13$、$\lvert x \rvert_5 = 5$、$\lvert x \rvert_7 = 7$以及所有其他的都是$1$。设$y$在$\infty$及所有非$5$的素数处具有相同的大小。由乘积公式可知，它在$5$处也具有相同的大小。因此$\frac yx$在每一个素数处的大小均为$1$，且$y = \pm\frac{12}{35}$。
:::

::: solution exr:labs-triples
1. 不对，两条最长的边必须相等。
2. 是的，例如$0$、$25$和$\frac15$。差异在于$25$与尺寸$\frac{1}{25}$，以及$\frac15$和$\frac15 - 25$与尺寸$5$。
3. $\mathbb{Q}_5$中的所有距离都是$5$的幂。
:::

::: solution exr:labs-gauss-three
各项的大小是$\frac{r^2}{9}$、$\frac r3$和$1$。范数分别是：$r = 1$时为$1$，$r = 3$时为$1$，$r = 9$时为$9$。在$r = 3$处，三项的大小都是$1$。当$r < 3$时，$1$这一项比别的项大；当$r > 3$时，是$9x^2$这一项大。所以零点的模是$3$。
:::

::: solution exr:labs-restriction
若对$\mathbb{Q}$的限制非平凡，则由@thm:padl-ostrowski知它是$\lvert x \rvert_\infty$或$\lvert x \rvert_p$的幂。第一种情况不可能，因为$\lvert 2 \rvert \leq 1$。设$k$为剩余域。若该限制是平凡的，则所有非零整数的大小均为$1$，且在$k$中不是$0$。因此$k$具有特征$0$。若它是$\lvert x \rvert_p$的幂，则$\lvert p \rvert < 1$，所以在$k$中$p = 0$，且$k$具有特征$p$。
:::

::: solution exr:labs-no-boundary
由@prop:labs-discs可知，每个圆盘$A$都是开集也是闭集。边界是$A$的闭包去掉$A$的内部。两者都是$A$，所以边界是空集。

圆是$D(0, 1)$而无$D^{-}(0, 1)$。它是开集与闭集的交集，且是补集的补集，因此是开集也是闭集。它不是一个圆盘。它包含$1$和$2$，这两点之间的距离为$1$。任何一个包含这两点的圆盘，其圆心为$1$，包含所有到该点距离为$1$的点，因此也包含$0$。但$0$不在圆上。
:::

::: solution exr:labs-algebraic-trivial
整数的大小至多为$1$，因此在两种情况下绝对值都是非阿基米德的。每个$f \in k(t)$都是$f = g + ht$加上$g, h \in k(t^2)$。由于$\lvert t \rvert^2 = \lvert t^2 \rvert = 1$，我们得到$\lvert f \rvert \leq 1$。对于$f \neq 0$，同样成立于$f^{-1}$，所以$\lvert f \rvert = 1$。

一般来说，假设$x \in L$有$\lvert x \rvert > 1$。存在一个方程$x^n + a_{n - 1}x^{n - 1} + \dots + a_0 = 0$，其具有$a_i \in K$。各项的大小为$\lvert x \rvert^n$，且至多为$\lvert x \rvert^i$（对于$i < n$）。因此恰好有一个项是最大的，且该和不能为$0$。故对所有$x \in L$有$\lvert x \rvert \leq 1$。对于$x \neq 0$，同样的结论适用于$x^{-1}$。
:::

::: solution exr:labs-switch
1. 对于$\lvert x \rvert < 1$我们有$x^n \to 0$，所以极限是$1$。对于$\lvert x \rvert > 1$，$1 + x^n$的大小趋于无穷大，所以极限是$0$。
2. $\frac{1}{1 + x^n} - 1 = -\frac{x^n}{1 + x^n}$. 因为 $\lvert x^n \rvert < 1$，分母的大小是 $1$。所以距离是 $\lvert x \rvert^n$。
3. $2$对$5$的幂是$1, 2, 4, 3$，依此类推。对于$n \equiv 2 \pmod 4$，数$1 + 2^n$能被$5$整除，因此其逆元的大小至少为$5$。对于其他所有$n$，逆元的大小为$1$。第一类元素与第二类元素之间的距离至少为$5$。所以这并非一个柯西序列。
:::

::: solution exr:labs-by-hand
我们有$M = 20$和类$11$，因为$11 \equiv 3 \pmod 4$和$11 \equiv 1 \pmod 5$。有了$e = 201 = 1 + 10 \cdot 20$，分数$\frac{l}{201}$与$l \equiv 11 \pmod{20}$的距离小于$0.1$。我们需要$l$接近$201 \cdot 1.4142 = 284.3$，所以$l = 291$。答案是$x = \frac{291}{201} = \frac{97}{67} = 1.4477\dots$，误差为$0.034$。

检查：$97 - 3 \cdot 67 = -104 = -8 \cdot 13$，和$97 - 67 = 30 = 5 \cdot 6$。
:::

::: solution exr:labs-no-pole
设 $f \neq 0$ 和 $f = \frac gh$，其中 $g$ 与 $h$ 互素。$h$ 的不可约因式 $P$ 给出 $\operatorname{ord}_P(f) < 0$。因此 $h$ 为常数，$f$ 为一个多项式。则 $\operatorname{ord}_\infty(f) = -\deg f \geq 0$，所以 $\deg f = 0$ 和 $f \in k$。

一个分母为$\lvert x \rvert_p \leq 1$的所有$p$的有理数是整数。当分母为$\lvert x \rvert_\infty \leq 1$时，它是$0$，$1$或$-1$。
:::

::: solution exr:labs-all-values
设 $k$ 是一个域，设 $A$ 是有限和 $f = \sum_\gamma a_\gamma t^\gamma$ 的集合，其中系数为实数 $\gamma \geq 0$ 和 $a_\gamma \in k$。在 $t^\gamma t^\delta = t^{\gamma + \delta}$ 的条件下，这构成一个交换环。对于 $f \neq 0$，设 $v(f)$ 为包含 $a_\gamma \neq 0$ 的最小 $\gamma$。

设$f$与$g$为非零元素，其最简形式分别为$at^\gamma$和$bt^\delta$。$fg$中其他项的乘积指数均更大，因此$fg$的最低次项为$abt^{\gamma + \delta} \neq 0$。故$A$是一个整环且$v(fg) = v(f) + v(g)$成立。规则$v(f + g) \geq \min(v(f), v(g))$可从指数中读出。

设$K$为分式域，且$v(\frac fg) = v(f) - v(g)$。这由乘法法则定义明确。对于分母相同的两个分数，其和的法则可由$A$中的法则推出。因此，$\lvert x \rvert = e^{-v(x)}$是$K$上的非阿基米德绝对值。元素$t^\gamma$和$t^{-\gamma}$的大小分别为$e^{-\gamma}$和$e^{\gamma}$，所以所有正实数均会出现。
:::

::: solution exr:labs-free-radius
设$a_ix^i$和$a_jx^j$为非零项，且具有$i < j$。若它们在$r$上的大小相等，则$r^{j - i} = \lvert \frac{a_i}{a_j} \rvert$，与假设矛盾。因此，在每个多项式$g \neq 0$中，恰好一项是最大的，且$g = ax^i(1 + u)$与$a \in K^\times$和$u \in K(x)$，$\lVert u \rVert_r < 1$。

设 $f \in K(x)$ 与 $\lVert f \rVert_r = 1$。则 $f = cx^n\frac{1 + u}{1 + u'}$ 与 $c \in K^\times$、$n \in \mathbb{Z}$、$\lVert u \rVert_r < 1$ 和 $\lVert u' \rVert_r < 1$。所以 $\lvert c \rvert r^n = 1$，且由假设得 $n = 0$ 和 $\lvert c \rvert = 1$。现在
$$ f - c = c\,\frac{u - u'}{1 + u'} $$
范数小于 $1$。因此，$f$类等于 $c$类，残差域是 $k$。

对于$r = 1$，剩余域从$k$增长到$k(\bar x)$，而值域保持不变。这里剩余域保持不变。值域增长，因为它现在包含$r$及其所有幂。
:::

::: solution exr:labs-exponents
1. 我们取 $x = p$ 为一个素数 $p$。只有位置 $p$ 和 $\infty$ 的大小不同于 $1$，且 $p^{-s_p}p^{s_\infty} = 1$。因此对每个 $p$，有 $s_p = s_\infty$。
2. 设 $w \in S$。位置 $w$并不平凡，因此存在 $a \in K$满足 $\lvert a \rvert_w > 1$。由 @thm:labs-weak-approximation可知，存在一个序列 $(x_n)$在 $K$中，它在 $a$处收敛于 $w$，而在 $S$的其他位置收敛于 $1$。大小也收敛，因为 $\bigl\lvert \lvert x \rvert_v - \lvert y \rvert_v \bigr\rvert_\infty \leq \lvert x - y \rvert_v$。所以 $x_n$的乘积收敛于 $\lvert a \rvert_w^{s_w}$。这并非 $1$，因为 $s_w \neq 0$。因此，对于足够大的 $n$，$x_n$的乘积不是 $1$。
:::

::: solution exr:labs-sqrt-two
由 @cor:labs-archimedean-embedding 可得 $\lvert \sigma(x) \rvert_\infty^s$，其嵌入为 $\sigma \colon \mathbb{Q}(\sqrt 2) \to \mathbb{C}$ 和 $0 < s \leq 1$。存在两个嵌入，分别为 $\sqrt 2 \mapsto \sqrt 2$ 和 $\sqrt 2 \mapsto -\sqrt 2$。所有这些函数都是绝对值。两个嵌入对应不同的位置，因为 $1 + \sqrt 2$ 在第一个嵌入下大于 $1$，而在第二个嵌入下小于 $1$。因此存在两个阿基米德位置。

我们需要$a + b\sqrt 2 \approx 1$和$a - b\sqrt 2 \approx 0$，所以得到$a = \frac12$和$b \approx \frac{1}{2\sqrt 2} = 0.3535\dots$。有了$b = \frac{6}{17} = 0.3529\dots$，两个值分别是$0.99913\dots$和$0.00086\dots$。
:::

::: solution exr:labs-s-units
设$P_1, \dots, P_n$为$S$中的首一不可约多项式。函数$f \in U_S$没有其他不可约因式，因此$f = cP_1^{e_1} \cdots P_n^{e_n}$满足$c \in k^\times$和$e_i \in \mathbb{Z}$。映射$f \mapsto (e_1, \dots, e_n)$是同态$U_S \to \mathbb{Z}^n$，其核为$k^\times$。所以$U_S/k^\times$是$\mathbb{Z}^n$的一个子群，且这样的子群是自由且有限生成的。

如果 $\infty \in S$，那么 $\mathbb{Z}^n$ 中的每一个向量都出现，且秩为 $n = \lvert S \rvert - 1$。如果 $\infty \notin S$，则有 $n = \lvert S \rvert$，还需要 $\operatorname{ord}_\infty(f) = 0$。根据乘积公式，这等于 $e_1\deg P_1 + \dots + e_n\deg P_n = 0$。解是某个非零映射 $\mathbb{Z}^n \to \mathbb{Z}$ 的核，因此秩为 $n - 1$。在两种情况下，秩均为 $\lvert S \rvert - 1$。
:::

::: solution exr:labs-rank-two
1. 设$w(f) = (a, b)$和$w(g) = (a', b')$。在$x$处的阶数相加，且$(fg)_0 = f_0g_0$成立。因此在$y$处的阶数也相加，且$w(fg) = w(f) + w(g)$成立。对于和式，设$a \leq a'$和$f + g \neq 0$。若$a < a'$，则$f + g$在$x$和$(f + g)_0 = f_0$处的阶数为$a$，所以$w(f + g) = w(f)$是最小的。若$a = a'$，则$x^{-a}(f + g)$在$x = 0$处的值为$f_0 + g_0$。若这不等于$0$，则$f + g$在$x$处的阶数为$a$，且第二项至少为$\min(b, b')$。若是$0$，则$f + g$在$x$处的阶数大于$a$，且$w(f + g)$大于两者。
2. $V$ 由 $0$ 和所有满足 $f$ 的 $w(f) \geq (0, 0)$ 构成。最小的正元素是 $(0, 1) = w(y)$，因此极大理想是 $\mathfrak{m} = yV$。令 $\mathfrak{p}$ 由 $0$ 和所有满足 $f$ 的 $a > 0$ 构成。这是一个理想，且是素理想，因为对于任意 $f, g \in V$ 与 $a = a' = 0$，其乘积包含 $a + a' = 0$。它不是 $\mathfrak{m}$，因为 $y \notin \mathfrak{p}$ 且 $x \in \mathfrak{p}$。令 $\mathfrak{q} \neq 0$ 为任意素理想。若 $\mathfrak{q}$ 包含一个满足 $w = (0, b)$ 的元素，则它包含 $y^b$，从而包含 $y$ 和 $\mathfrak{q} = \mathfrak{m}$；否则包含 $\mathfrak{q} \subseteq \mathfrak{p}$。令 $f \in \mathfrak{q}$ 包含 $w(f) = (a, b)$，且令 $g \in \mathfrak{p}$ 与 $g \neq 0$。对于 $n > a$，$w(g^n)$ 的第一个元素大于 $a$。因此 $g^n \in fV \subseteq \mathfrak{q}$ 且 $g \in \mathfrak{q}$。故 $\mathfrak{q} = \mathfrak{p}$。
3. 设$R$由$0$及所有$f$且满足$a \geq 0$组成。这是一个包含$V$的环。它不是$V$，因为$w(y^{-1}) = (0, -1)$，也不是整个域，因为$x^{-1} \notin R$。但我们在@sec:labs-valuation中已看到，不存在位于一个绝对值的赋值环与域之间的严格中间环。
:::

::: solution exr:labs-five-places
`Approximate`与@alg:labs-approximate在四个条件下，$a = 1.41421356$和$\varepsilon = 10^{-6}$得出
$$ x = \frac{113158624684208131}{80015200030080003} = 1.4142141\dots . $$
分母是$3e$加上$d = 3$，因为$\frac13$的分母中含有$3$。第二个计算对差值进行了因式分解。$x - 1$在$2$处的阶、$x - \frac13$在$3$处的阶、$x - 2$在$5$处的阶以及$x$在$7$处的阶分别是$10$、$5$、$4$和$3$。到$1.41421356$的距离小于$6 \cdot 10^{-7}$。
:::

::: solution exr:labs-lean
一个方向是强三角不等式。另一个方向，我们对点的另外两种顺序使用它。较大的边不能被较小的边所界定，因此它被第三条边所界定。

```lean
import Mathlib.Topology.MetricSpace.Ultra.Basic

example {X : Type*} [PseudoMetricSpace X] [IsUltrametricDist X] (x y z : X)
    (h : dist x y ≠ dist y z) :
    dist x z = max (dist x y) (dist y z) := by
  apply le_antisymm (dist_triangle_max x y z)
  have h1 := dist_triangle_max x z y
  have h2 := dist_triangle_max y x z
  rw [dist_comm z y] at h1
  rw [dist_comm y x] at h2
  rcases lt_or_gt_of_ne h with hlt | hlt
  · rw [max_eq_right hlt.le]
    rcases le_max_iff.mp h2 with h3 | h3
    · exact absurd h3 (not_le.mpr hlt)
    · exact h3
  · rw [max_eq_left hlt.le]
    rcases le_max_iff.mp h1 with h3 | h3
    · exact h3
    · exact absurd h3 (not_le.mpr hlt)
```
:::
