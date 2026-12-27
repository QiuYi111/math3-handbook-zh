---
title: 多个位同时出现
---

## 对一个数的三个要求

是否存在有理数 $x$，同时满足以下三个条件？
$$ \lvert x - 1 \rvert_2 \leq \tfrac18 , \qquad \lvert x - 2 \rvert_3 \leq \tfrac19 , \qquad \lvert x - \tfrac12 \rvert_\infty < \tfrac{1}{100} . $$ {#eq:labs-three-wishes}
前两个条件同余式分别为 $x \equiv 1 \pmod 8$ 和 $x \equiv 2 \pmod 9$。中国剩余定理给出 $x \equiv 65 \pmod{72}$。但没有整数靠近 $\frac12$。需要用一个分数，且它的分母不能破坏这些同余式。

::: example ex:labs-2657 (数 $\frac{2657}{5329}$)
由于 $73 \equiv 1 \pmod{72}$，也有 $73^2 = 5329 \equiv 1 \pmod{72}$。因此若 $m \equiv 65 \pmod{72}$，则 $x = \frac{m}{5329}$ 同时满足这两个同余式。这些分数相邻两项之间的距离是 $\frac{72}{5329} \approx 0.0135$。所以我们取接近 $\frac{5329}{2} = 2664.5$ 的 $m \equiv 65 \pmod{72}$，而 $m = 65 + 36 \cdot 72 = 2657$ 就是这样的一个数。验证如下：$2657 = 8 \cdot 332 + 1 = 9 \cdot 295 + 2$ 且 $5329 = 8 \cdot 666 + 1 = 9 \cdot 592 + 1$，并且 $\frac{2657}{5329} = 0.49859\dots$ 与 $\frac12$ 的距离小于 $0.0015$。@fig:labs-approximation 展示了这三个条件。
:::

::: figure fig:labs-approximation {fig=t5-labs-approximation width=0.95}
$x = \frac{2657}{5329}$ 的三个条件。上图：模 $8$ 的类，其中 $1$ 的类涂有阴影。中图：模 $9$ 的类，其中 $2$ 的类涂有阴影。下图：从 $0.47$ 到 $0.53$ 的实数轴，上面有分数 $\frac{m}{5329}$ 和 $m \equiv 65 \pmod{72}$。第三个条件的区间以粗线表示，数 $x$ 是该区间中唯一的分数。
:::

对每个域、每有限个互不相同的位以及每个精度，同样的事情都可以做到。

## 区分不同位的元素

我们首先找一个在某个位处很大而在其他位处很小的元素。对 $\mathbb{Q}$ 和位 $\infty, 2, 3$，数 $6$、$\frac{3}{10}$ 和 $\frac{4}{15}$ 依次做到这一点。例如，$\frac{3}{10}$ 的大小分别是 $\lvert \frac{3}{10} \rvert_2 = 2$、$\lvert \frac{3}{10} \rvert_3 = \frac13$ 和 $\lvert \frac{3}{10} \rvert_\infty = 0.3$。一般来说，下面的极限会有所帮助。

设 $x \in K$，且 $\lvert x \rvert \neq 1$。则对一切 $m \geq 1$ 都有 $x^m \neq -1$，并且当 $m \to \infty$ 时，
$$ \frac{x^m}{1 + x^m} \to \begin{cases} 0 & \text{if } \lvert x \rvert < 1 , \\ 1 & \text{if } \lvert x \rvert > 1 . \end{cases} $$ {#eq:labs-switch}
在第一种情况下，大小至多为 $\frac{\lvert x \rvert^m}{1 - \lvert x \rvert^m}$，并且收敛到 $0$。在第二种情况下，我们把商写成 $1 - \frac{y^m}{1 + y^m}$，其中 $y = x^{-1}$。所以这个函数在 $0$ 与 $1$ 之间切换。

::: lemma lem:labs-separate (对单个位的元素)
设 $\lvert x \rvert_1, \dots, \lvert x \rvert_n$ 是域 $K$ 上的非平凡绝对值，其中任意两个都不等价。则存在 $a \in K$，使得 $\lvert a \rvert_1 > 1$，且对 $i = 2, \dots, n$ 有 $\lvert a \rvert_i < 1$。
:::

::: proof
我们对 $n$ 进行归纳。当 $n = 1$ 时，该绝对值是非平凡的，因此存在大小大于 $1$ 的元素。

设 $n = 2$。这两个绝对值不等价。因此 @prop:padl-equivalent 的第 3 部分在正反两个方向都不成立。存在 $x, y \in K$ 满足
$$ \lvert x \rvert_1 < 1 , \quad \lvert x \rvert_2 \geq 1 , \qquad \lvert y \rvert_2 < 1 , \quad \lvert y \rvert_1 \geq 1 . $$
于是 $x \neq 0$，并且 $a = \frac yx$ 满足 $\lvert a \rvert_1 > 1$ 和 $\lvert a \rvert_2 < 1$。

设 $n \geq 3$。由归纳法，存在 $a$ 使得 $\lvert a \rvert_1 > 1$ 且对 $2 \leq i \leq n - 1$ 有 $\lvert a \rvert_i < 1$。由 $n = 2$ 的情形，存在 $b$ 使得 $\lvert b \rvert_1 > 1$ 且 $\lvert b \rvert_n < 1$。

若 $\lvert a \rvert_n \leq 1$，我们取 $a^mb$。它在第一个位处的大小大于 $1$，在最后一个位处至多为 $\lvert b \rvert_n < 1$。在位 $2, \dots, n - 1$ 处，当 $m \to \infty$ 时它收敛到 $0$，因此取大的 $m$ 是可行的。

若 $\lvert a \rvert_n > 1$，我们取 $c_m = \frac{a^m}{1 + a^m}\,b$。由 @eq:labs-switch，第一个因子在位 $1$ 和 $n$ 处收敛到 $1$，在其余各位处收敛到 $0$。因此 $\lvert c_m \rvert_1 \to \lvert b \rvert_1 > 1$、$\lvert c_m \rvert_n \to \lvert b \rvert_n < 1$ 和 $\lvert c_m \rvert_i \to 0$ 对 $2 \leq i \leq n - 1$ 成立。同样，取大的 $m$ 是可行的。
:::

::: lean lem:labs-separate
:::

## 定理

::: theorem thm:labs-weak-approximation (弱逼近)
设$K$为一个域，设$\lvert x \rvert_1, \dots, \lvert x \rvert_n$为$K$上的非平凡绝对值，它们两两不等价，且设$a_1, \dots, a_n \in K$。对每个$\varepsilon > 0$，存在$x \in K$使得
$$ \lvert x - a_i \rvert_i < \varepsilon \quad \text{for } i = 1, \dots, n . $$ {#eq:labs-weak-approximation}
:::

::: lean thm:labs-weak-approximation
:::

这就是**弱逼近定理**。像在中国剩余定理中一样，我们寻找元素 $u_i$，使它在位 $i$ 处接近 $1$，在所有其他位处接近 $0$。那么 $\sum_i a_iu_i$ 就是所求的答案。

::: proof
对每个 $i$，引理给出 $b_i \in K$，使得 $\lvert b_i \rvert_i > 1$，且对所有 $j \neq i$ 有 $\lvert b_i \rvert_j < 1$。对 $m \geq 1$，令
$$ u_{i, m} = \frac{b_i^m}{1 + b_i^m} , \qquad x_m = a_1u_{1, m} + \dots + a_nu_{n, m} . $$
分母不是$0$，因为$\lvert b_i \rvert_i > 1$。由@eq:labs-switch，在位置$i$处有$u_{i, m} \to 1$，在每个位置$j \neq i$处有$u_{i, m} \to 0$。在位置$i$处有
$$ \lvert x_m - a_i \rvert_i \leq \lvert a_i \rvert_i \lvert u_{i, m} - 1 \rvert_i + \sum_{j \neq i} \lvert a_j \rvert_i \lvert u_{j, m} \rvert_i , $$
右边当$m \to \infty$时收敛于$0$。只有有限多个位置，因此对足够大的$m$有@eq:labs-weak-approximation。
:::

::: corollary cor:labs-dense (这个域在乘积中稠密。)
设$v_1, \dots, v_n$是$K$的不同位置，其完备化为$K_1, \dots, K_n$。则$K$在$x \mapsto (x, \dots, x)$下的像在$K_1 \times \dots \times K_n$中稠密。
:::

::: proof
设乘积中的元素为$(y_1, \dots, y_n)$，且$\varepsilon > 0$。由于$K$在$K_i$中稠密，存在$a_i \in K$满足$\lvert y_i - a_i \rvert_i < \frac{\varepsilon}{2}$。根据该定理，对每个$i$都存在$x \in K$满足$\lvert x - a_i \rvert_i < \frac{\varepsilon}{2}$，于是$\lvert x - y_i \rvert_i < \varepsilon$。
:::

::: lean cor:labs-dense
:::

对于$\mathbb{Q}$，这是@exr:padl-density，在那里用同余证明了。该推论回答了@sec:labs-opening中的第二个问题：有限多个位置是独立的。乘积公式并不矛盾。它说的是所有位置，而我们无法控制的位置上的大小使乘积为$1$。在我们的例子中，$73$就是这样一个位置：$\lvert \frac{2657}{5329} \rvert_{73} = 73^2$。

::: pitfall pit:labs-infinitely-many (只有有限多个位置，且两两不同)
在无穷多个地方，该定理不成立。没有有理数 $x$ 满足 $\lvert x - \frac 1p \rvert_p < 1$ 对所有素数 $p$ 成立，因为 $x$ 的分母中仅包含有限个素数。对于两个等价的绝对值，也不存在某个数同时接近 $0$ 对于 $\lvert x \rvert_5$，又接近 $1$ 对于 $\lvert x \rvert_5^2$。
:::

## 与中国剩余定理的比较

设$A$为一个戴德金整环，例如$\mathbb{Z}$或$k[t]$，其分式域为$K$。每个非零素理想$\mathfrak{p}$属于$A$对应$K$的一个地方，具有赋值$v_{\mathfrak{p}}$。对于给定的$a_i \in A$，@prop:dede-crt找到$x \in A$，使其满足$x \equiv a_i \pmod{\mathfrak{p}_i^{n_i}}$。由于$x$属于$A$，它在不在该列表中的所有素理想上也是整数的。弱逼近并不保证这一点。另一方面，它允许那些不来自$A$的地方，比如$\mathbb{Q}$的实地方。

“弱”这个词正指这一差别。强逼近要求解在列表之外的所有位置处都是整的，只有一个位置例外，而这个位置可以任选。对于数$\frac{2657}{73^2}$，这个自由位置是$73$。强逼近属于阿代尔理论，T6 会学习这部分内容。

::: check chk:labs-approximation
1. 求$a \in \mathbb{Q}$，使$\lvert a \rvert_3 > 1$、$\lvert a \rvert_2 < 1$、$\lvert a \rvert_5 < 1$且$\lvert a \rvert_\infty < 1$。
2. 是否存在$x \in \mathbb{Q}$满足$\lvert x \rvert_2 = 8$、$\lvert x \rvert_3 = \frac19$和$\lvert x - 100 \rvert_\infty < 10^{-6}$？要用定理，不要用计算。
3. @lem:labs-separate的证明在哪里用到了绝对值是非平凡的？
:::
