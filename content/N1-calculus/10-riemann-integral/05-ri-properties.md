---
title: 积分的性质
---

定义给出了$x^2$在$[0, 1]$上的积分，但每遇到一个新函数，都要重新计算。这一节的法则可以从已知的积分推出新的积分。起主要作用的是一个引理：一块上的间隙$M_k - m_k$是$f$在这块上任意两个函数值的差的最大值。

::: lemma lem:ri-oscillation (一块上的间隙)
设$f$在区间$J$上有界，在$J$上的上确界为$M$，下确界为$m$。则
$$ M - m = \sup \{ |f(x) - f(y)| : x, y \in J \} . $$
:::

::: proof
对$x, y \in J$，$f(x)$和$f(y)$都在$[m, M]$中，所以$|f(x) - f(y)| \le M - m$。反过来，设$\eta > 0$。由@prop:reals-sup-approx，存在点$x, y \in J$，使$f(x) > M - \eta/2$且$f(y) < m + \eta/2$，所以$|f(x) - f(y)| \ge f(x) - f(y) > M - m - \eta$。因此，任何小于$M - m$的数都不是上界，$M - m$就是上确界。
:::

::: lean lem:ri-oscillation
:::

所以，如果对每一块中的所有$x, y$都有$|g(x) - g(y)| \le |f(x) - f(y)|$，那么$g$的间隙至多是$f$的间隙，对每个划分都有$U(g, P) - L(g, P) \le U(f, P) - L(f, P)$。我们用这一点处理$g = |f|$。

::: theorem thm:integral-properties (积分的性质)
设$f$和$g$在$[a, b]$上可积，$c$为实数。

1. 线性。函数$f + g$和$cf$是可积的，且
$$ \int_a^b (f + g) = \int_a^b f + \int_a^b g , \qquad \int_a^b cf = c \int_a^b f . $$
2. 可加性。对于$a < c' < b$，有界函数$h$在$[a, b]$上可积，当且仅当它在$[a, c']$和$[c', b]$上均可积，且则
$$ \int_a^b h = \int_a^{c'} h + \int_{c'}^b h . $$
3. 序性。若对所有$x \in [a, b]$都有$f(x) \le g(x)$，则$\int_a^b f \le \int_a^b g$。
4. 绝对值。函数$|f|$是可积的。
:::

::: proof
1. 设$P$为划分。在每一块上，对所有$x$都有$f(x) + g(x) \le M_k(f) + M_k(g)$，所以$M_k(f + g) \le M_k(f) + M_k(g)$，同样地$m_k(f + g) \ge m_k(f) + m_k(g)$。因此，
$$ L(f, P) + L(g, P) \le L(f + g, P) \le U(f + g, P) \le U(f, P) + U(g, P) . $$ {#eq:ri-sum-sandwich}
设$\varepsilon > 0$。由@thm:riemann-criterion，存在划分$P_1$和$P_2$，使$f$的间隙和$g$的间隙都小于$\varepsilon/2$；由@lem:ri-refinement，它们的公共加细$P$的两个间隙都小于$\varepsilon/2$。由@eq:ri-sum-sandwich，$f + g$关于$P$的间隙小于$\varepsilon$，所以$f + g$可积。$\int (f + g)$和$\int f + \int g$都夹在@eq:ri-sum-sandwich的两个外侧项之间，而这两项之差小于$\varepsilon$。所以对每个$\varepsilon > 0$，这两个数之差都小于$\varepsilon$，它们是相等的。

对于$c \ge 0$，上确界和下确界按比例变化：$M_k(cf) = c M_k(f)$和$m_k(cf) = c m_k(f)$。因此$L(cf, P) = c L(f, P)$和$U(cf, P) = c U(f, P)$，结论由定义得出。对于$c = -1$，$-f$的上确界是$f$的下确界的相反数，所以$U(-f, P) = -L(f, P)$和$L(-f, P) = -U(f, P)$。因此$L(-f) = -U(f) = -\int f$和$U(-f) = -L(f) = -\int f$。负的$c$是$(-1)|c|$。

2. 假设$h$在$[a, b]$上可积，设$\varepsilon > 0$。取$[a, b]$的一个划分$P$，其间隙小于$\varepsilon$，再添入点$c'$。由@lem:ri-refinement，间隙仍小于$\varepsilon$。新划分分为$[a, c']$的划分$P'$和$[c', b]$的划分$P''$，两个和式也随之分成两部分：
$$ U(h, P \cup \{c'\}) - L(h, P \cup \{c'\}) = \big( U(h, P') - L(h, P') \big) + \big( U(h, P'') - L(h, P'') \big) . $$
右边的两项都不小于0，因此每项都小于$\varepsilon$。由@thm:riemann-criterion，$h$在两段上都可积。反过来，若$h$在两段上都可积，取间隙小于$\varepsilon/2$的划分$P'$和$P''$；它们的并集是$[a, b]$的划分，间隙仍小于$\varepsilon$。两种情形下，下和都满足$L(h, P' \cup P'') = L(h, P') + L(h, P'')$，上和也一样。$\int_a^{c'} h + \int_{c'}^b h$介于它们之间，$\int_a^b h$也介于它们之间。它们之差小于$\varepsilon$，所以它们相等。

3. 由第1部分，函数$g - f$可积，且不小于0，因此它的每个下和都不小于0，从而$\int (g - f) \ge 0$。由第1部分，$\int g - \int f \ge 0$。

4. 对所有$x$和$y$，由三角不等式（@thm:reals-triangle），$\big| |f(x)| - |f(y)| \big| \le |f(x) - f(y)|$。由@lem:ri-oscillation及其后的注记，对每个$P$，$U(|f|, P) - L(|f|, P) \le U(f, P) - L(f, P)$。对$f$间隙小的划分，对$|f|$的间隙也小，因此@thm:riemann-criterion适用。
:::

可积函数的乘积也可积。证明以同样的方式使用@lem:ri-oscillation，它就是@exr:ri-product。结合第4部分和第3部分，可证明@exr:ri-abs-integral中的$\big| \int_a^b f \big| \le \int_a^b |f|$。@fig:ri-integral-additivity说明了第2部分。

::: figure fig:ri-integral-additivity {fig=n1-integral-additivity width=0.8}
$f(x) = 0.6 + 1.4x - 0.75x^2 + 0.12x^3$在$[a, b] = [0.4, 3.6]$上的区域，在$c = 1.9$处切开。两部分的面积分别是$\int_a^c f \approx 2.0064$和$\int_c^b f \approx 2.2636$，合起来就是整个区域的面积$\int_a^b f \approx 4.2701$。
:::

可加性是@sec:ri-area中的事实3，序性是事实2。第3部分结合常数函数和@ex:ri-constant给出界
$$ m(b - a) \le \int_a^b f \le M(b - a) \qquad\text{when } m \le f(x) \le M \text{ on } [a, b] . $$ {#eq:ri-integral-bounds}

## 定向

到目前为止，$a < b$。加上两个约定后，可加性用起来更方便：
$$ \int_a^a f = 0 , \qquad \int_b^a f = - \int_a^b f . $$
有了它们，对$f$可积的区间上的任意三点$a$、$b$、$c$，无论次序如何，可加性都成立：
$$ \int_a^b f = \int_a^c f + \int_c^b f . $$ {#eq:ri-additivity-any-order}
例如，若$a < b < c$，第2部分给出$\int_a^c f = \int_a^b f + \int_b^c f$，所以$\int_a^b f = \int_a^c f - \int_b^c f = \int_a^c f + \int_c^b f$。其他次序同样检验。线性性也按这些约定成立。序的规则和@eq:ri-integral-bounds需要$a < b$：当$a > b$时，不等式反向。

::: example ex:ri-linear-combination (由三个积分得到的多项式)
由@ex:ri-constant、@ex:ri-x-squared和$\int_0^1 x \, dx = \tfrac12$（@chk:ri-definition），线性性可得
$$ \int_0^1 (3x^2 - 2x + 5) \, dx = 3 \cdot \frac13 - 2 \cdot \frac12 + 5 \cdot 1 = 5 . $$
:::

::: example ex:ri-estimate (不计算而估计)
设$f(x) = 1/(1 + x^2)$在$[0, 1]$上。该函数连续，因此可积。它从1递减到$\tfrac12$，所以由@eq:ri-integral-bounds得
$$ \frac12 \le \int_0^1 \frac{dx}{1 + x^2} \le 1 . $$
在$\tfrac12$处切开，在每一半上使用界，并利用$f(\tfrac12) = \tfrac45$：
$$ \frac12 \cdot \frac45 + \frac12 \cdot \frac12 = 0.65 \le \int_0^1 \frac{dx}{1 + x^2} \le \frac12 \cdot 1 + \frac12 \cdot \frac45 = 0.9 . $$
这些是划分$\{0, \tfrac12, 1\}$的下和与上和。第16章将表明，积分是$\pi/4 \approx 0.785$。
:::

::: pitfall pit:ri-abs-converse
第4部分的逆命题不成立。设$D$为第5章的狄利克雷函数，在有理点取1，在无理点取0，并设$f = 2D - 1$。则$|f| = 1$可积，但由@sec:ri-not-integrable，$f$不可积。
:::

::: check chk:ri-properties
1. 利用线性性和@ex:ri-x-squared计算$\int_0^1 (x - 1)^2 \, dx$。
2. 不计算积分，证明$\int_0^1 x^2 (1 - x)^2 \, dx \le \tfrac{1}{16}$。
3. 使用@eq:ri-additivity-any-order将$\int_2^5 f - \int_3^5 f$写成一个积分。
:::
