---
title: 定理
---

::: theorem thm:lhmk-hasse-minkowski (哈塞与米克劳斯基) {lean="none: Mathlib has no Hasse-Minkowski theorem"}
设$Q$是$\mathbb{Q}$上$n \geq 1$个变量的二次型。存在$x \in \mathbb{Q}^n$满足$x \neq 0$且$Q(x) = 0$，当且仅当对$\mathbb{Q}$的每个位置$v$，存在$x_v \in \mathbb{Q}_v^n$满足$x_v \neq 0$且$Q(x_v) = 0$。
:::

这是完整的哈塞-闵可夫斯基定理。T2 给出了它，并证明了情形$n = 3$（@thm:padl-hasse-minkowski）。该定理不要求局部零点$x_v$之间有任何关系。它们可以逐个找到。

::: proof
$\mathbb{Q}$上的零点就是每个$\mathbb{Q}_v$上的零点。这是一个方向。对另一个方向，设$Q$在每个$\mathbb{Q}_v$上都有非零零点。

*计划。* 我们按秩递增。秩$2$和秩$3$属于已知的算术情形。在秩$4$中，我们把$Q$拆成两个二元形式，寻找一个有理数，使两个形式都能表示它。上一节找到一个具有正确符号的数，而秩$3$表明两个形式都能表示它。从秩$5$起，我们再次拆出一个二元形式，并选取它的一个值。这个值只需在有限多个位置是好的，因为秩$3$的单位形式有零点。

*约化。* 由@thm:form-orthogonal-basis，我们可以取$Q = a_1x_1^2 + \dots + a_nx_n^2$，其中$a_i \in \mathbb{Q}$。若某个$a_i$等于$0$，则第$i$个单位向量就是$\mathbb{Q}$上的零点。因此设所有$a_i \neq 0$。我们可以把$Q$乘以$\mathbb{Q}^\times$中的一个元素。对$n = 1$，不存在局部非零零点，无须证明。

*秩$2$。* 设$Q = x_1^2 - ax_2^2$。$\mathbb{R}$上的零点表明$a > 0$，$\mathbb{Q}_p$上的零点表明$a$在$\mathbb{Q}_p$中是平方。所以对每个素数$p$，$v_p(a)$是偶数。因此$a = \prod_p p^{v_p(a)}$是有理数的平方，且$Q$有零点。

*秩$3$。* 这是@thm:padl-ternary。@sec:lhmk-computing给出了另一个证明，也找到了零点。

*常见值。* 我们将以下结论使用两次。设$f$和$g$是定义在域上的非退化型，且$f \perp (-g)$有一个零$(y, z)$。则$f$和$g$表示一个共同的数，该数不是$0$。这成立当且仅当$f(y) = g(z) \neq 0$。若$f(y) = g(z) = 0$，则$y \neq 0$或$z \neq 0$。因此其中一个型是退化的，它表示所有数，且通过@prop:lqfm-isotropic，也表示另一个型的值。

*秩$4$。* 我们写为$Q = \langle a, b, -c, -d \rangle$。设$v$为一个位置。由上面的注记，存在$x_v \in \mathbb{Q}_v^\times$，使$\langle a, b \rangle$和$\langle c, d \rangle$在$\mathbb{Q}_v$上都能表示它。由@lem:lqfm-binary-values
$$ (x_v, -ab)_v = (a, b)_v \quad \text{and} \quad (x_v, -cd)_v = (c, d)_v . $$ {#eq:lhmk-common-value}
该引理是针对局部域叙述的，但其证明只用到符号的乘法性。所以它对$\mathbb{R}$也成立。

我们使用@thm:lhmk-given-symbols，结合两个数$-ab$和$-cd$，以及符号$(a, b)_v$和$(c, d)_v$。条件1和条件2由乘积公式满足，条件3是@eq:lhmk-common-value。因此存在一个$x \in \mathbb{Q}^\times$与
$$ (x, -ab)_v = (a, b)_v \quad \text{and} \quad (x, -cd)_v = (c, d)_v \quad \text{for all } v . $$
由同一引理，$\langle a, b \rangle$在每个$\mathbb{Q}_v$上表示$x$。因此形式$\langle a, b, -x \rangle$在每个$\mathbb{Q}_v$上有一个零点。它的秩为$3$，而我们已知该秩情形下的定理。所以它在$\mathbb{Q}$上有一个零点，且由@cor:lqfm-represents可知，$\langle a, b \rangle$在$\mathbb{Q}$上表示$x$。同样地，$\langle c, d \rangle$在$\mathbb{Q}$上表示$x$。由$au_1^2 + bu_2^2 = x = cu_3^2 + du_4^2$可得$Q$的零点$(u_1, u_2, u_3, u_4)$。它不是$0$，因为$x \neq 0$。

*秩 $n \geq 5$.* 我们使用数学归纳法，并假设该定理对秩 $n - 1$ 成立。我们将 $Q = h \perp (-g)$ 写为
$$ h = \langle a_1, a_2 \rangle , \qquad g = \langle -a_3, \dots, -a_n \rangle . $$
$g$的秩是$n - 2 \geq 3$。设$S$为包含$\infty$、$2$以及所有满足$v_p(a_i) \neq 0$的素数$p$的有限处集，其中$i \geq 3$为某元素。

设 $v \in S$。根据关于公共值的注记，存在一个 $c_v \in \mathbb{Q}_v^\times$，$h$ 和 $g$ 都能表示它，且满足 $h(y_v) = c_v = g(z_v)$，其中 $y_v \in \mathbb{Q}_v^2$。多项式映射 $h$ 是连续的，且类 $c_v\mathbb{Q}_v^{\times 2}$ 是开集。因此，对每个接近 $y_v$ 的 $y$，都有 $h(y) \in c_v\mathbb{Q}_v^{\times 2}$。由弱逼近（用于两个坐标），存在一个 $y \in \mathbb{Q}^2$，它接近每个 $y_v$（$v \in S$）。设 $c = h(y)$。则
$$ c \in c_v\mathbb{Q}_v^{\times 2} \quad \text{for all } v \in S . $$ {#eq:lhmk-choice}

现在来看秩为$n - 1$的形式$Q_1 = \langle c \rangle \perp (-g)$。我们证明它在每个$\mathbb{Q}_v$上都有零点。

- 对于$v \in S$，形式$g$表示$c_v$，因此由@eq:lhmk-choice，它表示$c$。所以$Q_1$有一个零点。
- 对于$v \notin S$，形式$g$是秩至少为$3$的单位形式，且$v$是奇素数。由@prop:lqfm-unimodular可知，$g$有零点，$Q_1$也有零点。

由归纳假设，$Q_1$在$\mathbb{Q}$上有零点。因此存在$t \in \mathbb{Q}$和$z \in \mathbb{Q}^{n - 2}$，并非都为$0$，满足$ct^2 = g(z)$。则有$h(ty) = t^2c = g(z)$，且$(ty, z)$是$Q$的零点。它不是$0$：若$z = 0$，则$t \neq 0$，且$y \neq 0$因为$h(y) = c \neq 0$。
:::

@fig:lhmk-common-value给出了秩 $4$的步骤，@fig:lhmk-induction给出了从秩 $n - 1$到秩 $n$的步骤。

::: figure fig:lhmk-common-value {fig=t5-lhmk-common-value width=0.95}
形式$x^2 + 3y^2$和$5z^2 + 7w^2$。在每个位置上，每个平方类对应一个方格。填满的方格表示该形式能表示这个类。粗线框标出$3$所在的类。数$3$所在的类，两种形式在每个位置都能表示。对于$p \neq 2, 3, 5, 7$，两种形式都能表示所有单位，因此$3$在这里没有问题。
:::

::: example ex:lhmk-rank-four (一个公共值)
设 $Q = x^2 + 3y^2 - 5z^2 - 7w^2$。我们寻找一个有理数 $c$，使得
$$ (c, -3)_v = (1, 3)_v = 1 \quad \text{and} \quad (c, -35)_v = (5, 7)_v \quad \text{for all } v . $$
符号$(5, 7)_v$在$-1$处和$v = 5$处为$v = 7$，在其他位置为$1$。我们尝试$c = 3$。由于$(3, -3)_v = 1$总是成立，第一个条件满足。对于第二个条件，我们计算$(3, -35)_5 = \left(\frac35\right) = -1$、$(3, -35)_7 = \left(\frac37\right) = -1$、$(3, -35)_3 = \left(\frac{-35}3\right) = \left(\frac13\right) = 1$和$(3, -35)_2 = (-1)^{e(3)e(-35)} = 1$，因为$-35 \equiv 5 \pmod 8$。所以$c = 3$在所有位置都成立。

两种形式现在都必须表示 $3$除以$\mathbb{Q}$，并且都必须表示 $12 = 4 \cdot 3$。我们找到$12 = 3^2 + 3 \cdot 1^2$和$12 = 5 \cdot 1^2 + 7 \cdot 1^2$。这给出了 $Q$ 的零点 $(3, 1, 1, 1)$。
:::

::: figure fig:lhmk-induction {fig=t5-lhmk-induction width=0.95}
从秩$n - 1$到秩$n$的步骤。二元形式$h$被它的一个值$c$替代。在有限集合$S$中，选择数$c$，使得$g$能表示它。在其他所有位置上，$g$有零点，任何$c$都可以。
:::

::: example ex:lhmk-rank-five (一个值适用于所有位置)
设 $Q = x_1^2 + x_2^2 + x_3^2 - 7x_4^2 - 15x_5^2$。我们把它写作 $h \perp (-g)$，其中 $h = \langle -7, -15 \rangle$ 和 $g = \langle -1, -1, -1 \rangle$。这里 $S = \{\infty, 2\}$。我们需要一个值 $c = -(7s^2 + 15t^2)$，使得在 $\mathbb{R}$ 和 $\mathbb{Q}_2$ 中，$-c$ 都是三个平方之和。值 $7$ 在 $2$ 处不行，$15$ 也不行。但 $7 + 15 = 22$ 可以：$22 = 2 \cdot 11$ 的赋值为奇数，因此它在 $\mathbb{Q}_2$ 中不是 $-1$ 乘一个平方。事实上 $22 = 9 + 9 + 4$，且 $(3, 3, 2, 1, 1)$ 是零点。

由@ex:lhmk-one-bad-place可知，不含$x_5$的形式在$2$处无零点。再增加一个变量就足够了。
:::

::: pitfall pit:lhmk-one-variable-more (零点，仅此而已)
该定理涉及齐次方程及一个零点。它并未说明：若两个二次方程在各自位置都有解，则整个方程组有解。这在一般情况下是错误的。方程@sec:lhmk-failure提供了反例，因为它等价于方程组$2y^2 = u^2 - 17w^2$、$uw = t^2$。该定理也未提及$Q(x) = a$在$\mathbb{Z}$中的解。在那里，每个素数处的条件都是$\mathbb{Z}_p$中的条件，而@sec:lhmk-integral表明这些条件单独存在并不充分。
:::

::: check chk:lhmk-theorem
1. $4$ 的证明中使用了狄利克雷定理吗？$5$ 的证明中使用了吗？
2. 找出一个数，使得 $\langle 1, 1 \rangle$ 和 $\langle 3, 7 \rangle$ 在 $\mathbb{Q}$ 上都能表示它，或证明这样的数不存在。
3. 为何秩为$5$的论证不适用于秩为$4$的情况？请看$S$之外的位置。
:::
