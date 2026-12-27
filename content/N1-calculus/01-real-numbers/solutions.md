---
title: 答案与解法
---

## 自我检测

::: answer chk:rationals-not-enough
1. $p = (82/29 + 2)/(41/29 + 2) = 140/99 \approx 1.41414$. 因为 $140^2 = 19600 < 19602 = 2 \cdot 99^2$，$140/99$的平方小于2，所以 $140/99 \in A$。
2. 是的：$1.415^2 = 2.002225 > 2$，因此每个$q \in A$都有$q^2 < 2 < 1.415^2$和$q < 1.415$。该映射给出$966/683 \approx 1.41435$，一个更小的上界。一个更简单的上界是$1.4143$，因为$1.4143^2 = 2.00024449$。
3. 是的，这个集合是$\{ q \in \mathbb{Q} : -2 < q < 2 \}$，它的上确界是有理数 2。
:::

::: answer chk:ordered-field
1. O3：将$x$加到$0 < 1$的两边。
2. $-1 \le x + 2 \le 1$，即 $-3 \le x \le -1$。
3. 例如 $x = 5$ 和 $y = -4$。
:::

::: answer chk:completeness-axiom
1. 这个集合是 $\{-1, \tfrac12, -\tfrac13, \tfrac14, \dots\}$。它的上确界是 $\tfrac12$，下确界是 $-1$；两者都在集合中。
2. 它有下界，0 就是一个下界。由@thm:reals-archimedean可知，它没有上界。
3. $\sup A = 1$，因此任何满足$0.99 < a < 1$的$a$都可以，例如$a = 0.995$。
:::

::: answer chk:archimedean
1. 我们需要$n > 1/0.0007 \approx 1428.6$，所以$n = 1429$。
2. $\lfloor -0.5 \rfloor = -1$, $\lfloor 7 \rfloor = 7$, $\lfloor 10/3 \rfloor = 3$.
3. 差距是$0.05$，所以满足$1/n < 0.05$的最小$n$是$n = 21$。然后$nx = 4.2$，$m = 5$，以及$q = 5/21 \approx 0.238$。
:::

::: answer chk:real-roots
1. 数$t = x/(1+x)$满足$0 < t < 1$，所以$t^n \le t$；又因为$1 + x > 1$，所以$t < x$。因此$t^n < x$。
2. $m = 1.5$和$2.25 < 3$，所以区间变为$[1.5, 2]$。然后$m = 1.75$和$3.0625 \ge 3$，因此它变为$[1.5, 1.75]$。
3. 我们需要$2^{-k} < 10^{-6}$。由于$2^{20} = 1048576$，所以$k = 20$步足够。
:::

::: answer chk:nested-intervals
1. $[2.5, 3.5]$和$(-2, 2)$。
2. 集合$\{0\}$：0 在每个区间内，且长度$2/n$小于任何$\varepsilon > 0$。
3. $[0.6, 0.7]$，$[0.66, 0.67]$和$[0.666, 0.667]$。
:::

::: answer chk:reals-uncountable
1. $I_4 = [\tfrac{90}{243}, \tfrac{93}{243}]$的每一段长度为$\tfrac{1}{243}$，且$0.38$位于最后一段，即$[\tfrac{92}{243}, \tfrac{93}{243}] \approx [0.3786, 0.3827]$。因此$I_5$是第一个三分之一段，$[\tfrac{90}{243}, \tfrac{91}{243}]$。
2. 这些三分之一区间是闭的，两个相邻区间共享一个端点，所以$x_n$可以是那个端点。第一个和最后一个三分之一区间不相交，所以$x_n$不在全部三个区间中。
3. 是的。把满足$q \ge 0$的有理数列为$q_1, q_2, \dots$；于是$\sqrt{q_1}, -\sqrt{q_1}, \sqrt{q_2}, -\sqrt{q_2}, \dots$列出了所有的根。
:::

::: answer chk:constructions-of-r
1. 第3条规则不成立：1是该集合中的最大元素。
2. 切口$(r + s)^*$。
3. 在$x$是它下方有理数的上确界这一步中：对每个$\varepsilon > 0$，都存在一个有理数位于$x - \varepsilon$与$x$之间。
:::

## 练习题

::: solution exr:reals-abs-inequalities
1. $-3 < x + 1 < 3$，所以 $x \in (-4, 2)$。
2. $3x - 2 \ge 4$ 或 $3x - 2 \le -4$，所以 $x \ge 2$ 或 $x \le -\tfrac23$：集合 $(-\infty, -\tfrac23] \cup [2, \infty)$。
3. 两边均非负，故平方：$x^2 < x^2 - 8x + 16$，即$x < 2$。该集合为$(-\infty, 2)$：到0比到4更近的点。
4. 对于$x \ge 1$，和为$2x + 1 \le 5$，因此$x \le 2$。对于$-2 \le x < 1$，它是$(1 - x) + (x + 2) = 3 \le 5$，恒成立。对于$x < -2$，它是$-2x - 1 \le 5$，因此$x \ge -3$。这个集合是$[-3, 2]$。
:::

::: solution exr:reals-sup-inf-sets
1. $\sup = 1 = \max$. $\inf = 0$由@cor:reals-one-over-n得出，且0不在该集合中，因此不存在最小值。
2. 项为 $1 - 2/(n + 1)$. $\inf = 0 = \min$，在 $n = 1$. $\sup = 1$：每一项小于1，且对 $b < 1$ 某个 $n$ 有 $2/(n+1) < 1 - b$。不存在最大值。
3. $x^2 < 3x$表示$x(x - 3) < 0$，即$0 < x < 3$。所以$\sup = 3$和$\inf = 0$，且两者都不在该集合中。
4. $n$为偶数的项是$1 - 1/n$，其上确界为1；$n$为奇数的项是$-(1 - 1/n)$，其下确界为$-1$。所以$\sup = 1$，$\inf = -1$，并且两者都不能取到。
5. $x^3 < 8$即$x < 2$，因为$t \mapsto t^3$是递增的。所以$\sup = 2$，且该值未被达到；该集合没有下界：它没有下确界。
:::

::: solution exr:reals-order-axioms
1. 把 O4 中的$z = x > 0$用于$x < 1$，得$x \cdot x < 1 \cdot x$，所以$x^2 < x$。@prop:reals-order-rules的第3部分给出$x^2 > 0$，因为$x \neq 0$。
2. 对$x < y$使用 O3：两边加$x$，得$x + x < x + y$；两边加$y$，得$x + y < y + y$。这里$2 = 1 + 1 > 0$，所以由第5条得$\tfrac12 > 0$。取$z = \tfrac12$使用 O4，得$x < (x + y)/2 < y$。
3. 假设 $x \ge y$。若 $y = 0$，则 $y^2 = 0 \le x^2$。若 $y > 0$，则 $x > 0$，且 O4 给出 $x \cdot x \ge y \cdot x$ 和 $x \cdot y \ge y \cdot y$，所以 $x^2 \ge y^2$ 由 O2 得出。两种情形都与 $x^2 < y^2$矛盾，因此 $x < y$ 由 O1 得出。
:::

::: solution exr:reals-floor
1. $3$，$-4$，$14$（因为$100/7 \approx 14.29$）和$-15$。
2. 设 $k = \lfloor x \rfloor$。则 $k \le x < k + 1$，因此 $k + n \le x + n < k + n + 1$。整数 $k + n$具有定义 $\lfloor x + n \rfloor$的性质，所以它是 $\lfloor x + n \rfloor$。
3. $x = y = 0.5$：$\lfloor x + y \rfloor = 1$，而$\lfloor x \rfloor + \lfloor y \rfloor = 0$。
:::

::: solution exr:reals-sup-sum
设 $s = \sup A$ 和 $t = \sup B$。每一个 $a + b$ 与 $a \in A$、$b \in B$ 满足 $a + b \le s + t$，所以 $s + t$ 是 $A + B$ 的上界。设 $\varepsilon > 0$。由 @prop:reals-sup-approx 知存在 $a \in A$ 满足 $a > s - \varepsilon/2$，以及存在 $b \in B$ 满足 $b > t - \varepsilon/2$。则 $a + b > s + t - \varepsilon$。再次由 @prop:reals-sup-approx 得 $s + t = \sup (A + B)$。
:::

::: solution exr:reals-irrationals-dense
由于 $\sqrt{2} > 0$，$x/\sqrt{2} < y/\sqrt{2}$。若 $0$不在 $(x/\sqrt{2}, y/\sqrt{2})$中，令 $q$为该区间内的一个有理数；否则令 $q$为 $(0, y/\sqrt{2})$中的一个有理数。在两种情况下都有 $q \neq 0$和$x < q\sqrt{2} < y$。数 $z = q\sqrt{2}$是无理数：若 $z = r$是有理数，则 $\sqrt{2} = r/q$也将是有理数。
:::

::: solution exr:reals-reverse-triangle
由@thm:reals-triangle、$\lvert x \rvert = \lvert (x - y) + y \rvert \le \lvert x - y \rvert + \lvert y \rvert$，得$\lvert x \rvert - \lvert y \rvert \le \lvert x - y \rvert$。交换$x$与$y$：$\lvert y \rvert - \lvert x \rvert \le \lvert x - y \rvert$。@prop:reals-abs-rules的第4部分将两个不等式连接起来。对于$x = 1$，$y = -1$，左边为0，右边为2。当且仅当$x$与$y$位于0的同侧时，等号成立，即$xy \ge 0$。
:::

::: solution exr:reals-sup-scaled
设 $c > 0$ 和 $s = \sup A$。由 $a \le s$ 推出 $ca \le cs$，所以 $cs$ 是 $cA$ 的上界。若 $b$ 是 $cA$ 的上界，则 $b/c$ 是 $A$ 的上界，因此 $s \le b/c$ 和 $cs \le b$。所以 $\sup(cA) = cs$。

设$c < 0$，$t = \inf A$。由$a \ge t$，根据@prop:reals-order-rules的第 4 条可得$ca \le ct$，所以$ct$是$cA$的上界。若$b$是$cA$的上界，则对每个$a$，由$ca \le b$得$a \ge b/c$，所以$b/c$是$A$和$b/c \le t$的下界。两边乘以$c < 0$：$b \ge ct$。因此$\sup(cA) = ct$。
:::

::: solution exr:reals-epsilon-room
1. 假设$x > y$，取$\varepsilon = (x - y)/2 > 0$。则$x \le y + (x - y)/2$给出$(x - y)/2 \le 0$，矛盾。所以$x \le y$。
2. 由对所有$\varepsilon$都有$x - y < \varepsilon$，第一部分给出$x \le y$；由$y - x < \varepsilon$，它给出$y \le x$。所以$x = y$。
3. 是的。证明只用了$\varepsilon = (x - y)/2$，当$x$和$y$都是有理数时，它也是有理数。
:::

::: solution exr:reals-complex-not-ordered
假设$\mathbb{C}$有这样的序。由于$i \neq 0$，@prop:reals-order-rules的第3部分给出$i^2 > 0$，即$-1 > 0$。第3部分还给出$1 > 0$，而第2部分把它变成$-1 < 0$。O1 不允许$-1 > 0$和$-1 < 0$同时成立。
:::

::: solution exr:reals-interval-uncountable
映射 $f(t) = a + (b - a)t$是从 $[0, 1]$ 到 $[a, b]$ 的双射，其逆映射为 $x \mapsto (x - a)/(b - a)$。若 $x_1, x_2, \dots$ 列出 $[a, b]$，则 $f^{-1}(x_1), f^{-1}(x_2), \dots$ 会列出 $[0, 1]$，这被 @thm:reals-uncountable 所禁止。若 $y_1, y_2, \dots$ 列出 $(a, b)$，则 $a, b, y_1, y_2, \dots$ 会列出 $[a, b]$。因此，两个区间都是不可数的。
:::

::: solution exr:reals-sqrt-digits
1. 为了确保 30 位准确，我们需要一个比$10^{-32}$更短的区间。由于$2^{-107} \approx 6.2 \cdot 10^{-33}$，107 步就足够了。结果为$\sqrt{2} = 1.414213562373095048801688724210$，已在第 30 位四舍五入。例子中的检验`TestSqrtDigits`验证了这个值。
2. 2 的立方根是 $1.25992104989487316477$，精确到第 20 位。区间 $[1, 2]$可作为起点，因为 $1 < 2 \le 8$。
3. 经过10步、50步和100步后，左端的分母分别有3位、16位和30位数字：$2^7$、$2^{50}$和$2^{99}$。数字位数随步数增长而增加，每步大约增加$\log_{10} 2 \approx 0.3$位。
:::

::: hint exr:reals-bisection-proof
步骤保持$a_k^2 < x \le b_k^2$，而$a_k \le y \le b_k$得出$a_k^2 \le y^2 \le b_k^2$。因此，$x$和$y^2$都在$[a_k^2, b_k^2]$中，且在$\lvert y^2 - x \rvert \le b_k^2 - a_k^2 = (b_k - a_k)(b_k + a_k) \le 2(1 + x)^2 / 2^k$中。最后完成@exr:reals-epsilon-room。
:::

::: hint exr:reals-nested-implies-complete
二分时保持这条规则：“$a_k$不是$A$的上界，而$b_k$是上界”。由阿基米德性质，$(b - a)/2^k$比任何$\varepsilon > 0$都小，所以这些区间交于一点$s$。若某个$a \in A$满足$a > s$，则$s$附近的一个短区间$[a_k, b_k]$会推出$b_k < a$。若上界$b$小于$s$，则当$k$足够大时，$a_k > b$成立，于是$a_k$会成为上界。
:::

::: hint exr:reals-rational-functions
第一部分中，$rp$的首项系数是$r$与$p$的首项系数之积。第二部分中，正元素对加法和乘法封闭，并且对每个$f \neq 0$，$f$与$-f$中恰好有一个为正；O1 到 O4 都可由这两个事实推出。第三部分中，$t - n$的首项系数为 1。如果$g$是$\mathbb{N}$的最小上界，那么$g - 1$也是一个上界。
:::

::: hint exr:reals-diagonal
$y$的数字是 4 和 5，因此@sec:nested-intervals的截断规则恰好为$y$给出这些数字。截断规则为每个数给出一个展开。若$y = x_n$，两个展开就相等，但它们在$n$位不同。没有这个条件时，$y = 0.1999\dots$和$x_n = 0.2000\dots$可能是同一个数，却有两组不同的数字。
:::

::: hint exr:reals-unique-outline
第一部分，用$\phi(0) = \phi(0 + 0)$和$\phi(x) + \phi(-x) = \phi(0)$。第二部分，先用归纳法证明$\phi(n) = n$对$n \in \mathbb{N}$成立，再用$n \phi(m/n) = \phi(m)$。第三部分，若$x \ge 0$，则$x = (\sqrt{x})^2$且$\phi(x) = \phi(\sqrt{x})^2 \ge 0$。若对某个$x$有$\phi(x) < x$，取有理数$q$满足$\phi(x) < q < x$，并对$q < x$用$\phi$。
:::

::: hint exr:reals-dedekind
定义$\alpha < \beta$为$\alpha \subsetneq \beta$，先检验 O1：两个割中，一个包含另一个。$\alpha$的负数是集合$p$，其中每个元素都满足：存在有理数$r > 0$，使得$-p - r \notin \alpha$。首先按@sec:constructions-of-r定义正割的乘积，再按符号扩展。完备性的证明是取割的并集。
:::
