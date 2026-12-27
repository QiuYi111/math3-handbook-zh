---
title: 局部域
---

## 数字只有有限个

$\mathbb{Z}_p$是紧的。T2 通过选取数字证明了这一点：有无穷多个数具有相同的第一位数字，其中又有无穷多个具有相同的第二位数字，依此类推。这一证明要求数字只有有限多个。在$\mathbb{C}[[t]]$中，这一过程在第一步就停止了，常数$1, 2, 3, \ldots$没有收敛子列。它们两两之间的距离都等于 1。@fig:lcmp-compact展示了这两种情形。

::: figure fig:lcmp-compact {fig=t5-lcmp-compact width=0.95}
(a) 剩余域有 $q = 3$ 个元素。半径为 $\lvert \pi \rvert$ 的三个圆盘覆盖 $\mathcal{O}_K$，半径为 $\lvert \pi \rvert^2$ 的九个圆盘也是如此。(b) 剩余域是无限的。半径为 $\lvert \pi \rvert$ 的圆盘构成一个由互不相交的开集组成的无限覆盖，且任何一个圆盘都不能省略。
:::

该定理指出，在三个条件下成立紧致性，且这三种条件都是必需的。

::: theorem thm:lcmp-locally-compact (局部紧域)
设$K$是一个具有非平凡非阿基米德绝对值的域。下列条件等价。

1. $K$是局部紧致的。
2. $\mathcal{O}_K$是紧集。
3. $K$是完整的，其赋值是离散的，其剩余域是有限的。
:::

::: proof
思路：从 1 到 2，用乘法把一个小紧圆盘放大。从 2 到 3，用一个序列、一个覆盖和一个连续函数来检验$\mathcal{O}_K$。从 3 到 1，数数字的个数。

*从 1 到 2。* 点 0 有紧集$C$和开集$U$，满足$0 \in U \subseteq C$。所以$C$包含一个由$x$给出的圆盘，其中$\lvert x \rvert \leq r$，对某个$r > 0$成立。绝对值非平凡，所以存在$a \neq 0$，满足$\lvert a \rvert \leq r$。于是$a\mathcal{O}_K$是紧集$C$的闭子集，因而紧。乘以$a^{-1}$是$K$的同胚，并把$a\mathcal{O}_K$映到$\mathcal{O}_K$。

*从2到3，完备性。*$K$中的柯西序列是有界的。由于绝对值是非平凡的，存在$b \in K^\times$，使得$\lvert b \rvert$大于该上界。因此，该序列位于紧集$b\mathcal{O}_K$中，并有收敛的子列。具有收敛子列的柯西序列收敛。

*剩余域。* $a + \mathfrak{m}_K$在$\mathcal{O}_K$中的类是开集且互不相交，且它们覆盖了$\mathcal{O}_K$。紧集仅有有限多个这样的类，因此$k$是有限的。

*赋值。* 集合$\mathfrak{m}_K$在$\mathcal{O}_K$中是闭集，因此是紧集。函数$\lvert x \rvert$是连续的，在$\mathfrak{m}_K$上取得最大值，设最大值在$\pi$处取得。则$\lvert \pi \rvert < 1$，且$\pi \neq 0$，因为绝对值是非平凡的。令$y \in K^\times$，并选取$n \in \mathbb{Z}$满足$\lvert \pi \rvert^{n + 1} < \lvert y \rvert \leq \lvert \pi \rvert^n$。则$\lvert \pi \rvert < \lvert y\pi^{-n} \rvert \leq 1$。由$\pi$的选择可知，元素$y\pi^{-n}$不在$\mathfrak{m}_K$中，因此其绝对值为 1。故$\lvert y \rvert = \lvert \pi \rvert^n$，赋值是离散的。

从3到1。设$S$是有限个代表元组成的集合，具有$0 \in S$。由@thm:lcmp-expansion可知，$\mathcal{O}_K$中的每一个元素模$\pi^n$同余于有限多个和$s_0 + s_1\pi + \cdots + s_{n - 1}\pi^{n - 1}$中的某一个，且这些和满足$s_i \in S$。因此，对每个$n$，有限多个半径为$\lvert \pi \rvert^n$的圆盘覆盖了$\mathcal{O}_K$，且$\mathcal{O}_K$是完全有界的。它在完备空间$K$中是闭集，因此是紧集（@cor:cpt-closed-totally-bounded）。每个$x \in K$都位于集合$x + \mathcal{O}_K$中，该集合是开集且是紧集。
:::

::: lean thm:lcmp-locally-compact
:::

::: definition def:lcmp-local-field (局部域)
一个**局部域**是具有非平凡非阿基米德绝对值且满足@thm:lcmp-locally-compact条件的域$K$。因此$K$是完备的，具有离散赋值和有限剩余域。等价的绝对值给出相同的局部域。
:::

::: lean def:lcmp-local-field
:::

$\mathbb{Q}_p$是一个局部域，每个有限域$\mathbb{F}_q$对应的$\mathbb{F}_q((t))$也是一个局部域，依据@prop:lcmp-laurent-field。$\mathbb{F}_3(t)$在@ex:lcmp-f9下的完备化是一个域，其剩余域有九个元素。域$\mathbb{C}((t))$不是局部域，尽管它具有离散赋值且是完备的。

从 1 到 2 的步骤以及完备性的证明对阿基米德赋值也成立，其中$\lvert x \rvert \leq 1$代替$\mathcal{O}_K$。由@thm:labs-archimedean可知，具有此类赋值的局部紧域是$\mathbb{R}$或$\mathbb{C}$。我们称这两种情况为*阿基米德局部域*。

::: example ex:lcmp-not-local ($\mathbb{Q}$上的两个绝对值)
对于 5-进绝对值，$\mathbb{Q}$具有离散赋值和有限剩余域$\mathbb{F}_5$，但它不完备。因此它不是局部紧的。一个说明这一点的数列是：令$x_n$为满足$0 \leq x_n < 5^n$、$x_n \equiv 2 \pmod 5$和$x_n^2 \equiv -1 \pmod{5^n}$的整数。在$\mathbb{Q}$中，某个子列的极限将是有理数，其平方为$-1$。

对于平凡绝对值，$\mathbb{Q}$是离散空间：以$x$为中心、半径为$\frac12$的闭盘是$\{x\}$。该集合既是开集又是紧集。因此$\mathbb{Q}$是局部紧的，但剩余域是$\mathbb{Q}$，它是无限域；并且该赋值在我们意义下不是离散的，因为值群是$\{1\}$。该定理需要“非平凡”这一词。
:::

紧致性将无穷多个同余关系化为一个方程。

::: corollary cor:lcmp-congruences (模所有幂的解) {lean="none: the proof is long and is left to a later pass"}
设$K$为局部域，设$g_1, \ldots, g_r$为在$m$个变量上以$\mathcal{O}_K$为系数的多项式。它们在$\mathcal{O}_K^m$中有公共零点，当且仅当对每个$n \geq 1$，它们在$(\mathcal{O}_K/\pi^n\mathcal{O}_K)^m$中都有公共零点。
:::

::: proof
$\mathcal{O}_K^m$的零点模每个$\pi^n$都为零。反之，设$x_n \in \mathcal{O}_K^m$是模$\pi^n$的零点。乘积$\mathcal{O}_K^m$是紧致的（@thm:tcpt-finite-product），因此存在一个子列收敛于一点$x$。多项式是连续的且$\lvert g_i(x_n) \rvert \leq \lvert \pi \rvert^n$，所以$g_i(x) = 0$对所有$i$成立。
:::

## 归一化的绝对值

等价的绝对值属于同一个局部域，我们希望从中选择一个。剩余域提供了这种选择。

::: definition def:lcmp-normalized (归一化的绝对值)
设$K$是一个局部域，其剩余域有$q$个元素。$K$的**归一化绝对值**是
$$ \lvert x \rvert_K = q^{-v_K(x)} \quad (x \neq 0) , \qquad \lvert 0 \rvert_K = 0 . $$ {#eq:lcmp-normalized}
:::

::: lean def:lcmp-normalized
:::

对于$\mathbb{Q}_p$，它是通常的$\lvert x \rvert_p$，且$\lvert p \rvert_p = \frac1p$。在$\mathbb{F}_q((t))$中，我们有$\lvert t \rvert_K = \frac1q$。在$\mathbb{F}_3(t)$于$P = t^2 + 1$处的完备化中，我们有$\lvert P \rvert_K = \frac19$。这种选择使$\mathbb{F}_q(t)$的乘积公式不带指数成立（@prop:labs-product-formula）。它还用来计数类：对于满足$x \neq 0$的$x \in \mathcal{O}_K$，数$\lvert x \rvert_K^{-1}$是$x\mathcal{O}_K$在$\mathcal{O}_K$中的指数（@exr:lcmp-index）。

::: check chk:lcmp-local-fields
1. 哪些域是局部紧致的：在无穷处对$\mathbb{F}_5(t)$的完备化、在$t$处对$\mathbb{Q}(t)$的完备化、带有处$t$的绝对值的域$\mathbb{F}_5(t)$？
2. 证明中从 1 到 2 的这一步在哪里用到了绝对值是非平凡的？
3. 求 $\lvert 50 \rvert_K$ 对 $K = \mathbb{Q}_5$ 的导数，求 $\lvert t^3 - t \rvert_K$ 对 $K = \mathbb{F}_3((t))$ 的导数。
:::
