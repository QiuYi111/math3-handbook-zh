---
title: 答案与解法
---

## 自我检查

::: answer chk:ftc-integral-function
1. 由线性性质，$F(x) = 2 \int_0^x t \, dt + \int_0^x 1 \, dt = x^2 + x$。
2. 对于$x \le 1$，$F(x) = x$。对于$x > 1$，$F(x) = 1 + 3(x - 1) = 3x - 2$。上界是$|f| \le 3$，而$B = 3$是最小的，因为$F$在$[1, 2]$上的斜率为3。
3. 不可以。狄利克雷函数在$[0, x]$上对于$x > 0$（@prop:ri-dirichlet）不可积，所以$\int_0^x D$没有意义。有界函数不一定有原函数。
:::

::: answer chk:ftc-first
1. $F'(x) = (1 + x^2)^5$，由@cor:ftc-continuous得出。
2. $G(x) = -\int_3^x \frac{dt}{1 + t^4}$，所以 $G'(x) = -\frac{1}{1 + x^4}$。
3. $F(x) = |x| - 1$。它在每个$x \ne 0$处可导：$x < 0$时$F'(x) = -1$，$x > 0$时$F'(x) = 1$；在$\pm 1$处考虑单侧导数。在0处，左导数为$-1$，右导数为$1$，所以$F'(0)$不存在。函数$f$在每个$x \ne 0$处连续，这正是第一种形式所需要的条件。
:::

::: answer chk:ftc-second
1. $\big[ x^3 - 2x^2 + x \big]_0^2 = 8 - 8 + 2 = 2$，以及$\big[ 2 \sqrt x \big]_1^9 = 6 - 2 = 4$。
2. $\mathbb{R}$上的原函数是$x^2 + C$，依据@prop:antiderivatives-differ-by-constant。条件$1 + C = 5$给出$x^2 + 4$。
3. 函数$x^{-1/3}$在0处无定义，并且在0附近无界，所以它在$[-1, 1]$上不可积。函数$\tfrac32 x^{2/3}$在0处不可导，因为它的差商$\tfrac32 h^{-1/3}$无界。第12章把积分解释为广义积分。
:::

::: answer chk:ftc-parts
1. 取$f(x) = x$和$g(x) = -(1 - x)^4/4$。然后$\int_0^1 x (1 - x)^3 \, dx = \big[ -\tfrac14 x (1 - x)^4 \big]_0^1 + \tfrac14 \int_0^1 (1 - x)^4 \, dx = \tfrac14 \cdot \tfrac15 = \tfrac{1}{20}$。
2. $I_4 = \tfrac89 \, I_3 = \tfrac89 \cdot \tfrac{16}{35} = \tfrac{128}{315}$.
3. $[fg]_a^b = f(b) g(b) - f(a) g(a)$这一项等于0。
:::

::: answer chk:ftc-substitution
1. 由$g(x) = 1 + x^3$和$f(u) = u^4/3$得：$\int_1^2 \frac{u^4}{3} \, du = \frac{32 - 1}{15} = \frac{31}{15}$。
2. 用$c = 2$，$d = 1$得：$\frac12 \int_1^3 u^5 \, du = \frac{729 - 1}{12} = \frac{182}{3}$。
3. 在$[-c, c]$上取$g(x) = -x$，@thm:substitution给出$\int_{-c}^{c} f(-x) \cdot (-1) \, dx = \int_{c}^{-c} f(u) \, du = -\int_{-c}^{c} f$。左边是$\int_{-c}^c f(x) \, dx$，因为$-f(-x) = f(x)$。所以积分等于它的相反数，因此积分为0。
:::

::: answer chk:ftc-logarithm
1. $\ell(12) = \ell(2^2 \cdot 3) = 2 \ell(2) + \ell(3)$，以及$\ell(\tfrac89) = 3 \ell(2) - 2 \ell(3)$。
2. 由链式法则，$\frac{2x}{x^2 + 1}$。
3. $\ell(4) = 2 \ell(2)$，且表中的$n = 1000$行给出$1.385794 < \ell(4) < 1.386794$，这是一个长度为$0.001$的区间。
:::

## 练习题

::: solution exr:ftc-antiderivatives
1. $\big[ \tfrac{x^3}{3} + x \big]_{-1}^{2} = \tfrac{14}{3} - \big( -\tfrac43 \big) = 6$.
2. $\big[ \tfrac{(x - 2)^3}{3} \big]_0^4 = \tfrac83 + \tfrac83 = \tfrac{16}{3}$.
3. $\big[ \tfrac34 x^{4/3} \big]_1^8 = \tfrac34 (16 - 1) = \tfrac{45}{4}$.
4. $\big[ 2 \sqrt x + \tfrac{x^2}{2} \big]_1^4 = (4 + 8) - \big( 2 + \tfrac12 \big) = \tfrac{19}{2}$.
5. $\int_1^2 (1 - x^{-2}) \, dx = \big[ x + \tfrac1x \big]_1^2 = \tfrac52 - 2 = \tfrac12$.
6. $G(x) = x^3 - 2x + C$与$1 - 2 + C = 4$结合，所以$G(x) = x^3 - 2x + 5$。
:::

::: solution exr:ftc-derivatives-of-integrals
1. $\sqrt{1 + x^4}$.
2. $-\frac{x^3}{1 + x^2}$.
3. $\frac{3x^2}{1 + x^6}$，由链式法则。
4. 设$F(u) = \int_0^u \sqrt{1 + t^2} \, dt$。该函数为$F(x) - F(-x)$，其导数是$\sqrt{1 + x^2} + \sqrt{1 + x^2} = 2 \sqrt{1 + x^2}$。
:::

::: solution exr:ftc-parts-practice
1. 由$g(x) = -(1 - x)^3/3$：$\int_0^1 x^2 (1 - x)^2 = \tfrac23 \int_0^1 x (1 - x)^3$，因为边界项为0。由@chk:ftc-parts可知，此式为$\tfrac23 \cdot \tfrac1{20} = \tfrac1{30}$。展开得：$\int_0^1 (x^2 - 2x^3 + x^4) = \tfrac13 - \tfrac12 + \tfrac15 = \tfrac1{30}$。
2. 由$f(x) = x$和$g(x) = -\tfrac23 (1 - x)^{3/2}$得：$\big[ -\tfrac23 x (1 - x)^{3/2} \big]_0^1 + \tfrac23 \int_0^1 (1 - x)^{3/2} \, dx = \tfrac23 \cdot \tfrac25 = \tfrac{4}{15}$。函数$g$在1处的左导数为$\sqrt{1 - x} = 0$，因此该规则适用于$[0, 1]$。
3. 由$f(x) = x$和$g(x) = (x - 1)^6/6$得：$\big[ \tfrac{x (x - 1)^6}{6} \big]_1^2 - \int_1^2 \tfrac{(x - 1)^6}{6} \, dx = \tfrac13 - \tfrac1{42} = \tfrac{13}{42}$。
4. 分部积分两次：$\int_a^b f g'' = [f g']_a^b - \int_a^b f' g'$和$\int_a^b f' g' = [f' g]_a^b - \int_a^b f'' g$。
:::

::: solution exr:ftc-substitution-practice
1. $u = x^2 + 1$: $\frac12 \int_1^5 u^{-2} \, du = \frac12 \big( 1 - \frac15 \big) = \frac25$.
2. $u = 3x + 1$: $\frac13 \int_1^4 \sqrt u \, du = \frac13 \cdot \frac23 (8 - 1) = \frac{14}{9}$.
3. $u = 1 + \sqrt x$，配合$u' = \frac{1}{2 \sqrt x}$：$2 \int_2^3 u^{-2} \, du = 2 \big( \frac12 - \frac13 \big) = \frac13$。
4. 被积函数是奇函数，所以根据@chk:ftc-substitution，积分值为0。
:::

::: solution exr:ftc-variable-limits
1. 设$F(u) = \int_0^u f$，它在$\mathbb{R}$上有$F' = f$。则$G(x) = F(x^2) - F(x)$，由链式法则得$G'(x) = 2x f(x^2) - f(x)$。
2. $G(x) = \frac{x^4 - x^2}{2}$，所以$G'(x) = 2x^3 - x = 2x \cdot x^2 - x$。
3. $H'(x) = \frac{2}{1 + 4x^2} - \frac{1}{1 + x^2} = \frac{1 - 2x^2}{(1 + 4x^2)(1 + x^2)}$。当$x < 1/\sqrt2$时为正，当$x > 1/\sqrt2$时为负，所以$H$先增大后减小，在$1/\sqrt2$（@prop:derivative-sign-monotone）处取得最大值。在$[x, 2x]$上，被积函数至多为$\frac{1}{1 + x^2}$，而区间的长度为$x$。
:::

::: solution exr:ftc-jumps
1. 设$\varepsilon > 0$，取$\delta > 0$，使得对$c < t < c + \delta$有$|f(t) - f(c^+)| < \varepsilon$。对于$0 < h < \delta$，如同@eq:ftc-quotient中那样，
$$ \frac{F(c + h) - F(c)}{h} - f(c^+) = \frac1h \int_c^{c + h} \big( f(t) - f(c^+) \big) \, dt . $$
被积函数在$t = c$处的值不影响积分（@exr:ri-change-one-point），所以右边的绝对值至多为$\varepsilon$。左导数的情况同理，只需把条件改为$h < 0$。
2. 函数在内点可导，当且仅当左右导数都存在且相等。在图@fig:ftc-chain中，它们是$1.5$和$0.5$。在@ex:ftc-one-point中，$f$在0处的左右极限都是0，所以$F'(0) = 0$，尽管$f(0) = 1$。
:::

::: solution exr:ftc-needs-integrable
1. $\big| G(h)/h \big| = |h \sin(1/h^2)| \le |h|$，所以$G'(0) = 0$。对于$x \ne 0$，$G'(x) = 2x \sin(1/x^2) - \frac2x \cos(1/x^2)$。
2. 在$x_n = 1/\sqrt{2\pi n}$处，$\sin(1/x_n^2) = 0$且$\cos(1/x_n^2) = 1$，所以$G'(x_n) = -2 \sqrt{2\pi n}$，它无界。
3. 无界函数不可积，因此@thm:ftc-second的假设不成立。@eq:ftc-second左边没有意义。
4. 一个连续的$f$是可积的（@thm:continuous-integrable），因此@thm:ftc-second适用于$G$。
:::

::: solution exr:ftc-beta
1. 取$f(x) = (1 - x)^n$和$g(x) = \frac{x^{m+1}}{m + 1}$。边界项在两端均为0，且$f'(x) = -n (1 - x)^{n-1}$。
2. 将第1部分应用$n$次：$B(m, n) = \frac{n (n - 1) \cdots 1}{(m + 1)(m + 2) \cdots (m + n)} B(m + n, 0) = \frac{n! \, m!}{(m + n)!} \cdot \frac{1}{m + n + 1}$。
3. $B(1, 4) = \frac{1 \cdot 24}{720} = \frac1{30}$ 和 $B(1, 3) = \frac{6}{120} = \frac1{20}$。
:::

::: solution exr:ftc-wallis-integrals
1. 当$n = 0$时，两边都是1。把$n$的公式除以$n - 1$的公式，得到$\frac{4 n^2}{(2n)(2n + 1)} = \frac{2n}{2n + 1}$，这正是$(2n + 1) I_n = 2n I_{n-1}$中的因子。
2. $(1 - x^2)^n = \sum_{k=0}^{n} \binom{n}{k} (-1)^k x^{2k}$，和 $\int_0^1 x^{2k} \, dx = \frac{1}{2k + 1}$。
3. 在$[0, 1]$上，$0 \le 1 - x^2 \le 1$，所以$(1 - x^2)^n \le (1 - x^2)^{n-1}$，由序的性质得$I_n \le I_{n-1}$。另外，$(1 - x^2)^n \ge (1 - x)^n$，并且$\int_0^1 (1 - x)^n \, dx = \frac{1}{n + 1}$。
:::

::: solution exr:ftc-functional-equation
设 $F(x) = \int_0^x f$。则 $F(0) = 0$，所以 $f(0) = 0$。对于 $x > 0$，$f > 0$在 $(0, x]$上成立，因此 $F(x) > 0$（@prop:ri-positive-integral）。然后 $f = \sqrt{2F}$在 $(0, \infty)$上成立，且利用链式法则与 $F' = f$（@cor:ftc-continuous）可知 $f$在该处可导。对 $f^2 = 2F$求导：$2 f f' = 2 f$，所以 $f' = 1$在 $(0, \infty)$上成立。由 @prop:zero-derivative-constant知，$f(x) - x$在 $(0, \infty)$上为常数，且在 0 处的连续性给出该常数为 $f(0) = 0$。因此 $f(x) = x$，且此函数满足方程。
:::

::: solution exr:ftc-log-rules
1. 设$r = p/q$，其中$q \ge 1$。由@prop:ftc-log-properties得$q \, \ell(x^{p/q}) = \ell\big( (x^{p/q})^q \big) = \ell(x^p) = p \, \ell(x)$。
2. 当$x > 1$时，在$[1, x]$上有$\frac1x \le \frac1t \le 1$，因此$\frac{x - 1}{x} \le \ell(x) \le x - 1$。当$0 < x < 1$时，在$[x, 1]$上有$1 \le \frac1t \le \frac1x$，因此$1 - x \le -\ell(x) \le \frac{1 - x}{x}$，这是同一对上下界。函数$1 - 1/t$和$1/t - 1/x$连续，不恒为0，且在整个区间上同号，所以不等式对$x \ne 1$严格成立（@prop:ri-positive-integral）。
3. 对于$x > 1$，$0 < \ell(x) = 2 \ell(\sqrt x) \le 2 (\sqrt x - 1) < 2 \sqrt x$，所以$0 < \ell(x)/x < 2/\sqrt x \to 0$。
4. 将第2部分应用于$x^{1/n}$，并使用$\ell(x^{1/n}) = \ell(x)/n$。对于$x = 2$和$n = 10$，其界限为$0.669670$和$0.717735$。
:::

::: solution exr:ftc-log-two
1. 差距是$\frac{1}{2n}$，因此需要$n > 500000$。
2. 设$H_m = 1 + \frac12 + \dots + \frac1m$。右边是$H_{2n} - 2 \big( \frac12 + \frac14 + \dots + \frac1{2n} \big) = H_{2n} - H_n$，这正是左边。
3. 设$S_m$为级数的部分和。由第2部分可知，$S_{2n}$是下和，因此$S_{2n} \to \ell(2)$由@cor:ri-sequence-of-partitions得出。另外$S_{2n+1} = S_{2n} + \frac{1}{2n + 1} \to \ell(2)$。所以$S_m \to \ell(2)$。
:::

::: solution exr:ftc-mean-value-link
1. 积分函数$F$在$[a, b]$上连续，且可导，其导数为$F' = f$（@cor:ftc-continuous）。由中值定理，存在$F(b) - F(a) = f(c)(b - a)$，使$c \in (a, b)$，并且$F(b) - F(a) = \int_a^b f$。
2. 由@thm:ftc-second、$G(b) - G(a) = \int_a^b G'$及@prop:mean-value-integral可得$c \in [a, b]$，且在闭区间内有$\int_a^b G' = G'(c)(b - a)$。这证明了具有连续导数的函数的中值定理，在闭区间内有$c$。
:::

::: solution exr:ftc-log-characterization
1. $h(1) = h(1 \cdot 1) = 2 h(1)$.
2. 对于$x > 0$和$x + k > 0$，$h(x + k) = h\big( x (1 + k/x) \big) = h(x) + h(1 + k/x)$。所以
$$ \frac{h(x + k) - h(x)}{k} = \frac1x \cdot \frac{h(1 + k/x) - h(1)}{k/x} \to \frac{h'(1)}{x} $$
如 $k \to 0$。
3. 函数$h - h'(1) \ell$在$(0, \infty)$上导数为0，且在1处值为0。由@prop:zero-derivative-constant知，它恒为0。
:::

::: solution exr:ftc-riemann-lebesgue
1. 在$(x_{k-1}, x_k)$上，其中$s = c_k$，有$\big| \int_{x_{k-1}}^{x_k} c_k \sin(\lambda x) \, dx \big| = |c_k| \, \frac{|\cos(\lambda x_{k-1}) - \cos(\lambda x_k)|}{\lambda} \le \frac{2|c_k|}{\lambda}$。在点$x_k$处的取值不影响积分。所以$\big| \int_a^b s(x) \sin(\lambda x) \, dx \big| \le \frac{2}{\lambda} \sum_k |c_k| \to 0$。
2. 设$\varepsilon > 0$。由@thm:riemann-criterion，存在一个划分$P$，满足$\int_a^b f - L(f, P) < \varepsilon/2$。在开区间上设$s = m_k$，并令$s(x_k)$为相邻两个区间上取值中的较小者。于是$s \le f$和$\int_a^b s = L(f, P)$（@exr:ri-step-functions）。由@exr:ri-product知，乘积$f(x) \sin(\lambda x)$可积。由@exr:ri-abs-integral，
$$ \Big| \int_a^b f(x) \sin(\lambda x) \, dx \Big| \le \int_a^b (f - s) + \Big| \int_a^b s(x) \sin(\lambda x) \, dx \Big| < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} $$
对所有足够大的$\lambda$，由第1部分可知。
:::

::: solution exr:ftc-young
1. 在函数$f$图像下方、区间$[0, a]$内的区域面积为$\int_0^a f$。在垂直轴上，图像左侧、区间$[0, b]$内的区域面积为$\int_0^b f^{-1}$，因为函数$f^{-1}$的图像相当于函数$f$关于直线$y = x$对称的图像。这两个区域共同覆盖了矩形$[0, a] \times [0, b]$。若$b = f(a)$成立，则恰好填满该矩形；否则其中一个区域会超出矩形边界。
2. 反函数$f^{-1}$是连续的（第六章）。由@thm:substitution结合$g = f$在$[0, a]$上，再通过分部积分法，
$$ \int_0^{f(a)} f^{-1}(y) \, dy = \int_0^a f^{-1}\big( f(x) \big) f'(x) \, dx = \int_0^a x f'(x) \, dx = a f(a) - \int_0^a f . $$
3. 设 $b > f(a)$。对于 $y > f(a)$、$f^{-1}(y) > a$，所以 $\int_{f(a)}^{b} f^{-1} > a (b - f(a))$由 @prop:ri-positive-integral得出。结合第2部分，得 $\int_0^a f + \int_0^b f^{-1} > a f(a) + a (b - f(a)) = ab$。对于 $b < f(a)$，$f^{-1}(y) < a$在 $(b, f(a))$上，所以 $\int_b^{f(a)} f^{-1} < a (f(a) - b)$，且 $\int_0^a f + \int_0^b f^{-1} = a f(a) - \int_b^{f(a)} f^{-1} > ab$。
4. 若$p \ge 2$，取$f(x) = x^{p-1}$，它在$[0, \infty)$上具有连续导数。其反函数为$y^{1/(p-1)} = y^{q-1}$，因为$(p - 1)(q - 1) = 1$。于是$\int_0^a f = a^p/p$且$\int_0^b f^{-1} = b^q/q$。若$1 < p < 2$，则$q > 2$；并且将$f(y) = y^{q-1}$与$a$、$b$的角色互换，同样的论证也给出结论。
:::

::: solution exr:ftc-taylor-integral
1. 对于$n = 0$，公式是$f(x) = f(a) + \int_a^x f'$，也就是@thm:ftc-second。从$n - 1$到$n$这一步，用$-\frac{(x - t)^n}{n!}$作为$\frac{(x - t)^{n-1}}{(n-1)!}$在$t$中的原函数，对余项$\frac{1}{(n-1)!} \int_a^x (x - t)^{n-1} f^{(n)}(t) \, dt$作分部积分。边界项是$\frac{f^{(n)}(a)}{n!} (x - a)^n$，新的积分是$n$的余项。
2. 对于$x > a$，$\big| \frac{1}{n!} \int_a^x (x - t)^n f^{(n+1)}(t) \, dt \big| \le \frac{M}{n!} \int_a^x (x - t)^n \, dt = \frac{M (x - a)^{n+1}}{(n + 1)!}$。情形$x < a$按同一方向约定处理，结果相同。这个界正是第九章中拉格朗日余项给出的界。
:::

::: solution exr:ftc-integral-inequality
1. $f(x) = \int_0^x f'$，并将在$[0, x]$上对$g = 1$应用柯西-施瓦茨不等式，得到$f(x)^2 \le x \int_0^x f'^2 \le x \int_0^1 f'^2$。
2. 将第1部分的不等式在$[0, 1]$上积分：$\int_0^1 f^2 \le \int_0^1 x \, dx \cdot \int_0^1 f'^2 = \frac12 \int_0^1 f'^2$。
3. 对于$f(x) = x$：$\frac13 \le \frac12 \cdot 1$。对于$f(x) = 2x - x^2$：$\int_0^1 f^2 = \frac{8}{15}$和$\int_0^1 f'^2 = \int_0^1 4(1 - x)^2 = \frac43$，所以$\frac{8}{15} \le \frac23$。
:::

::: hint exr:ftc-volterra
1. 总长度为$\sum_{k \ge 1} 2^{k-1} 4^{-k} = \frac14 \sum_{k \ge 0} 2^{-k} = \frac12$。第$k$步之后，每个剩余区间的长度都小于$2^{-k}$，因此没有区间能经历全部步骤。
2. 在一个长度至多为$\frac14$的区间上，$|k'(x)| = |2x \sin(1/x) - \cos(1/x)| \le 2 \cdot \frac18 + 1 < 3$。在$\gamma$处，$k(x - \alpha)$的导数为0，这与常数部分一致。
3. $|V(x) - V(c)|/|x - c| \le |x - c|$.
4. 若某一段内部含有$C$中的一个点，则该段内含有某个被移除区间的端点，设为$\alpha$；于是$k'(x - \alpha) = 2(x - \alpha) \sin \frac{1}{x - \alpha} - \cos \frac{1}{x - \alpha}$在$\alpha$附近取到接近$-1$和$1$的值。
5. $U - L \ge 1 \cdot \big( 1 - \frac12 \big)$.
:::
