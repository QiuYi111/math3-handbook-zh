---
title: 向量空间上的范数
---

设$K$为赋值域，无论是否阿基米德，设$V$为$K$上的向量空间。如同 N3，$V$上的范数是函数$x \mapsto \lVert x \rVert$，从$V$映射到实数，满足对$x \neq 0$有$\lVert x \rVert > 0$，并且对所有$x, y \in V$和$c \in K$成立。
$$ \lVert cx \rVert = \lvert c \rvert \lVert x \rVert , \qquad \lVert x + y \rVert \leq \lVert x \rVert + \lVert y \rVert . $$
两个范数若满足$a\lVert x \rVert \leq \lVert x \rVert' \leq b\lVert x \rVert$对所有$x \in V$成立，且存在常数$a, b > 0$，则它们具有相同的收敛序列和相同的柯西序列。

对于$V$的基$e_1, \dots, e_n$，最大范数是
$$ \Bigl\lVert \sum x_ie_i \Bigr\rVert_{\max} = \max_i \lvert x_i \rvert . $$ {#eq:lext-max-norm}
若$K$完备，则$V$对最大范数完备，因为一个序列是柯西序列当且仅当它的所有坐标都是柯西序列。若$K$的扩张$L$有一个延拓$K$的绝对值的绝对值，这个绝对值就是$K$-向量空间$L$上的一个范数。

::: theorem thm:lext-norms (有限维中的范数)
设$K$是完备赋值域，$V$是$K$上的有限维向量空间。则$V$上的任意两个范数都等价，且$V$对每个范数都是完备的。
:::

::: proof
我们把范数$\lVert x \rVert$与基$e_1, \dots, e_n$的最大范数作比较。一个方向无需任何假设：取$b = \sum_i \lVert e_i \rVert$，就有$\lVert x \rVert \leq b\lVert x \rVert_{\max}$。另一个方向对$n$作归纳。当$n = 0$时，无需证明。

设$n \geq 1$，并设$W_i$是以$\{e_j : j \neq i\}$为基的子空间。由归纳法，$W_i$对范数$\lVert x \rVert$完备。所以$W_i$是$V$中的闭集（@thm:cmpl-closed-subspace），$e_i + W_i$也是闭集，因为平移保持距离。集合$e_i + W_i$不包含$0$。因此存在$\rho > 0$，使得
$$ \lVert e_i + w \rVert \geq \rho \quad \text{for all } w \in W_i \text{ and all } i . $$ {#eq:lext-distance}

现在设$x = \sum x_ie_i \neq 0$，并设$x_j$为绝对值最大的坐标。那么$x_j^{-1}x \in e_j + W_j$。因此$\lVert x \rVert \geq \rho\lvert x_j \rvert = \rho\lVert x \rVert_{\max}$。

所以每个范数都等价于最大范数，且$V$对它完备。
:::

::: lean thm:lext-norms
:::

若$K = \mathbb{R}$，可用紧单位球给出更短的证明（@prop:nsp-norms-equivalent）。我们的$K$不必是局部紧的，证明只用到$K$完备。

@fig:lext-norms给出$K = \mathbb{Q}_3$时$K^2$上的两个范数。它们是最大范数和
$$ \lVert (x, y) \rVert' = \max(\lvert x \rvert, 3\lvert x - y \rvert) , \qquad \lVert (x, y) \rVert_{\max} \leq \lVert (x, y) \rVert' \leq 3\lVert (x, y) \rVert_{\max} . $$

::: figure fig:lext-norms {fig=t5-lext-norms width=0.8}
正方形$\frac13\mathbb{Z}_3 \times \frac13\mathbb{Z}_3$被模$3$的类分成$81$个小正方形。最大范数的单位球是$\mathbb{Z}_3 \times \mathbb{Z}_3$，它有$9$个小正方形。范数$\lVert (x, y) \rVert'$的单位球由满足$x \in \mathbb{Z}_3$和$x \equiv y \pmod 3$的$3$个小正方形组成。它包含最大范数的单位球$3\mathbb{Z}_3 \times 3\mathbb{Z}_3$（左下角的小正方形）。
:::

::: corollary cor:lext-unique (至多一个延拓) {lean="none: Mathlib has the uniqueness of the spectral norm among power-multiplicative norms, but not the form of the corollary for absolute values on any extension"}
设$K$为一个完备赋值域，设$L$为$K$的有限扩张。

1. $L$上至多有一个延拓$K$的绝对值的绝对值，且$L$对它完备。
2. 设$M$是$K$的任意扩张，其绝对值延拓$K$的绝对值，并设$L \subseteq M$。则$L$是$M$中的闭集。
:::

::: proof
1. 每个这样的绝对值都是$K$-向量空间$L$上的范数，所以$L$完备。设$\lvert x \rvert_1$和$\lvert x \rvert_2$是其中两个。它们作为范数等价，所以存在$b > 0$，使得对所有$x \in L$都有$\lvert x \rvert_1 \leq b\lvert x \rvert_2$。令$x^m$等于$x$，再取$m$次根。这就得到对所有$m \geq 1$有$\lvert x \rvert_1 \leq b^{1/m}\lvert x \rvert_2$，因此$\lvert x \rvert_1 \leq \lvert x \rvert_2$。由对称性，两者相等。
2. 由第 1 部分，域$L$完备，所以它在$M$中是闭的（@thm:cmpl-closed-subspace）。
:::

::: example ex:lext-norms-q (一个不完备的域)
设$K = \mathbb{Q}$配备通常的绝对值，且$V = \mathbb{Q}(\sqrt2) \subset \mathbb{R}$。我们把$\mathbb{R}$的通常绝对值与基$1, \sqrt2$下的最大范数作比较。$\sqrt2 - 1$的幂是
$$ 3 - 2\sqrt2 , \quad -7 + 5\sqrt2 , \quad 17 - 12\sqrt2 , \quad \dots $$
它们在$\mathbb{R}$中趋于$0$，但它们的最大范数$3, 7, 17, \dots$趋于无穷。所以这两个范数不等价。证明在需要闭子空间的那一步失效：对通常的绝对值，$\mathbb{Q}$在$V$中稠密。
:::

::: check chk:lext-norms
1. 验证不等式$\lVert (x, y) \rVert'$，并找出每个不等式取等号的点。
2. 设$K$是完备的。为什么有限维的赋范$K$-向量空间之间的每一个线性映射都是连续的？
3. 设$L$是完备域$K$的有限扩张。序列$a_m + b_m\alpha$在$L$中收敛，且满足$a_m, b_m \in K$和$\alpha \in L$，$\alpha \notin K$。$a_m$和$b_m$收敛吗？
:::
