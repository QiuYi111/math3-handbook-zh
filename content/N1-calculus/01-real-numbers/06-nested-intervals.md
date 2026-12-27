---
title: 区间与嵌套区间
---

二分法把$\sqrt{2}$限制在越来越短的区间里，每个区间都包含在前一个中。小数展开也是如此，用的是长度为$1$、$0.1$、$0.01$等的区间。本节证明：这样的区间链总会逼近一个实数；当长度趋于0时，恰好逼近一个实数。

## 区间

::: definition def:reals-interval (区间)
设$a \le b$为实数。以下集合都是端点为$a$和$b$的有界**区间**：
$$ \begin{gathered} [a, b] = \{ x : a \le x \le b \}, \quad (a, b) = \{ x : a < x < b \}, \\[4pt] [a, b) = \{ x : a \le x < b \}, \quad (a, b] = \{ x : a < x \le b \} . \end{gathered} $$
第一个是闭区间，第二个是开区间，它们的长度都是$b - a$。无界区间是两条射线
$$ [a, \infty) = \{ x : x \ge a \}, \quad (a, \infty) = \{ x : x > a \}, \quad (-\infty, b] = \{ x : x \le b \}, \quad (-\infty, b) = \{ x : x < b \}, $$
和 $(-\infty, \infty) = \mathbb{R}$。
:::

$\infty$不是实数。在$[a, \infty)$中仅说明这个集合没有右端点。方括号表示端点属于集合，圆括号表示端点不属于集合。由@eq:reals-abs-interval可知，开区间$(c - r, c + r)$是所有满足$\lvert x - c \rvert < r$的$x$组成的集合，闭区间$[c - r, c + r]$是满足$\lvert x - c \rvert \le r$的集合。

$[a, b)$的上确界是$b$，$b$不在集合中；$[a, b]$的上确界是$b$，且它是最大值。区间$(a, a) = \varnothing$是空集，$[a, a] = \{a\}$是一个点。

## 嵌套区间

如果一串区间$I_1 \supseteq I_2 \supseteq I_3 \supseteq \dots$中的每一个都包含在前一个区间之内，就称这串区间为嵌套的。

::: proposition prop:reals-nested-intervals (嵌套区间性质)
设$I_n = [a_n, b_n]$（$n = 1, 2, 3, \dots$）是闭有界区间，且$I_1 \supseteq I_2 \supseteq I_3 \supseteq \dots$。则所有$I_n$的交集非空，它就是区间$[\sup_n a_n, \inf_n b_n]$。如果对每个$\varepsilon > 0$，都有某个$I_n$的长度小于$\varepsilon$，那么交集恰好是一个点。
:::

::: proof
嵌套是指$a_1 \le a_2 \le a_3 \le \dots$和$b_1 \ge b_2 \ge b_3 \ge \dots$，且$a_n \le b_n$。首先，每个左端点都不超过每个右端点：对$n$和$m$，令$k$为两者中较大的那个，于是$a_n \le a_k \le b_k \le b_m$。

所以集合$\{a_n\}$非空，每个$b_m$都是它的上界。由完备性，它有上确界$s$，且对每个$m$都有$s \le b_m$，因为$s$是最小上界。同时，对每个$n$都有$a_n \le s$。所以$a_n \le s \le b_n$，且$s$属于每个$I_n$。

同理，$t = \inf_m b_m$属于每个$I_n$，且$s \le t$，因为$s$是$\{b_m\}$的下界。点$x$属于所有$I_n$，当且仅当对一切$n$都有$a_n \le x \le b_n$。也就是说，$x$是$a_n$的上界，同时是$b_n$的下界，也就是$s \le x \le t$。

现在假设区间长度可以小于任意$\varepsilon > 0$。如果$s < t$，取$\varepsilon = t - s$：有某个$I_n$满足$b_n - a_n < t - s$，但$I_n$同时包含$s$和$t$，所以$b_n - a_n \ge t - s$。矛盾。因此$s = t$，交集是$\{s\}$。
:::

::: lean prop:reals-nested-intervals
:::

这三个条件都是必需的。@fig:reals-nested-intervals展示了缺少它们会出什么问题。

::: figure fig:reals-nested-intervals {fig=n1-nested-intervals width=1}
嵌套区间。 (a) 闭区间 $I_1 \supseteq I_2 \supseteq \dots$；左端点上升，右端点下降，点 $s = \sup a_n$位于所有这些区间内。 (b) 开区间 $(0, 1/n)$也是嵌套的，但没有一个点同时属于所有区间：它们逐渐趋近于 0，而 0 并不在其中。
:::

::: example ex:reals-nested-fail (当交集为空时)
1. 开区间：$(0, 1)$、$(0, \tfrac12)$、$(0, \tfrac13)$等是嵌套的。如果有点$x$属于所有这些区间，那么对每个$n$都有$x > 0$和$x < 1/n$，而这是@cor:reals-one-over-n所禁止的。所以交集为空。
2. 无界区间：$[1, \infty) \supseteq [2, \infty) \supseteq [3, \infty) \supseteq \dots$的交集为空，这由@thm:reals-archimedean可知。
3. 有理区间：@alg:reals-bisection-sqrt的二分区间都在$\mathbb{Q}$中，是$\mathbb{Q}$中的嵌套闭有界区间。它们在$\mathbb{R}$中唯一的公共点是$\sqrt{2}$，所以在$\mathbb{Q}$中没有公共点。该性质在$\mathbb{Q}$中不成立，因为证明中的上确界在那里可能不存在。
:::

第3项表明，嵌套区间性质是完备性的一种形式。@exr:reals-nested-implies-complete证明了逆命题：满足阿基米德性质且具有嵌套区间性质的有序域是完备的。有了这一性质，二分法为$n = 2$时的@thm:reals-nth-root给出了第二个证明。$\sqrt{x}$的二分区间是嵌套的，它们的长度$(b - a)/2^k$可以小于任意$\varepsilon$，所以它们相交于一点$y$。@exr:reals-bisection-proof表明$y^2 = x$。

## 小数展开式

小数展开是一串长度为$10^{-k}$的嵌套区间。取$x = \sqrt{2}$。它的整数部分是1，所以$x \in [1, 2]$。它的第一位小数是满足$1 + d/10 \le x$的最大数字$d$，即4，所以$x \in [1.4, 1.5]$。下一位是1，所以$x \in [1.41, 1.42]$，依此类推。

一般地，对$x \ge 0$，令$D_k = \lfloor 10^k x \rfloor / 10^k$，它是把$x$截到小数点后$k$位所得的数。那么
$$ D_k \le x < D_k + 10^{-k} , $$
区间$[D_k, D_k + 10^{-k}]$是嵌套的，因为截到$k + 1$位小数时仍保留前$k$位。它们的长度趋于0，所以$x$是它们唯一的公共点。第$k$位小数是$d_k = 10^k (D_k - D_{k-1})$，它是0到9中的一个数字，我们写成$x = d_0 . d_1 d_2 d_3 \dots$，其中$d_0 = \lfloor x \rfloor$。

反过来，每个数字列表$d_0 . d_1 d_2 \dots$都是某个实数的十进制展开：区间$[D_k, D_k + 10^{-k}]$满足$D_k = d_0 . d_1 \dots d_k$，并且是嵌套的，因为$D_{k+1} + 10^{-(k+1)} \le D_k + 10^{-k}$（数字$d_{k+1}$不超过9）。所以由@prop:reals-nested-intervals，它们相交于一点。两个不同的列表可能对应同一个点：$0.999\dots$的区间依次是$[0.9, 1]$、$[0.99, 1]$、$[0.999, 1]$等，它们唯一的公共点是1。因此$0.999\dots = 1$，而上面的截断规则选出的展开式是$1.000\dots$。

::: example ex:reals-decimal-intervals (1/7的小数)
对$x = 1/7$，前几个截断值是$D_1 = 0.1$、$D_2 = 0.14$、$D_3 = 0.142$、$D_4 = 0.1428$，因为$10^4/7 = 1428.57\dots$。数字以周期6重复：$1/7 = 0.142857\,142857\dots$。F1第11章证明，每个有理数的小数最终都会循环。所以永不循环的小数是无理数。例如$0.101001000100001\dots$，每一组中0的个数都比上一组多一个。
:::

::: check chk:nested-intervals
1. 将集合$\{x : \lvert x - 3 \rvert \le 0.5\}$和$\{x : x^2 < 4\}$写成区间形式。
2. 区间$[-1/n, 1/n]$与区间$n = 1, 2, 3, \dots$的交集是什么？
3. 求$x = 2/3$的前三个嵌套十进制区间。
:::
