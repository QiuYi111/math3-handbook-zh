---
title: 线性型组
---

一个分母用于多个数是一个问题；一个线性型在多个整数上的小值是另一个问题。两者都是同一个矩阵定理的特例。

## 定理

::: theorem thm:dgeo-dirichlet (关于一组线性型的狄利克雷定理) {lean="none: Mathlib has Dirichlet's theorem only for one number"}
设$A$是一个$n$行$m$列的实矩阵，$Q \geq 1$是实数。存在$q \in \mathbb{Z}^m$，满足$q \neq 0$和$p \in \mathbb{Z}^n$，使得
$$ |q|_\infty \leq Q, \qquad |Aq - p|_\infty < Q^{-m/n} . $$ {#eq:dgeo-dirichlet}
:::

::: proof
取$m + n$个线性型$q_j$和$(Aq)_i - p_i$，变量为$m + n$个$q_j$和$p_i$。它们的矩阵是上三角阵，对角线元素为$\pm1$，所以行列式为$\pm1$。对前$m$个线性型取界$Q$，对后$n$个线性型取界$Q^{-m/n}$。这些界的乘积是$1$。由线性型的闵可夫斯基定理（T2，@prop:geon-linear-forms），存在整数$q_j$和$p_i$，不全为$0$，满足所有界。只有第一个线性型是弱不等式。若$q = 0$，则对所有$i$都有$|p_i| < Q^{-m/n} \leq 1$。于是$p = 0$，矛盾。
:::

只有第二个不等式是严格的。两者不能同时严格：当$m = n = 1$时，对整数$Q \geq 2$和$A = \frac1Q$，每个满足$1 \leq q < Q$的$q$都有$\lVert \frac qQ \rVert \geq \frac1Q$。数$Q$不必是整数。第一个界给出$|q|_\infty \leq \lfloor Q \rfloor$，但第二个界用的是$Q$本身，这更好。图@fig:dgeo-box展示了$\sqrt2$、取$Q = 6$时的定理。

::: figure fig:dgeo-box {fig=t8-dgeo-box width=0.95}
点$(q, q\sqrt2 - p)$，$q$和$p$为整数，构成一个格子，其余体积为$1$。矩形$|x| \leq 6$、$|y| \leq \frac16$的面积为$4 = 2^2$。它包含格点$\pm(5, 0.071\ldots)$。
:::

::: corollary cor:dgeo-infinitely-many (无穷多个近似) {lean="none: Mathlib has no such theorem for systems"}
对每个$n \times m$实矩阵$A$，都有无穷多对$(q, p)$属于$\mathbb{Z}^m \times \mathbb{Z}^n$，满足$q \neq 0$，且
$$ |Aq - p|_\infty < |q|_\infty^{-m/n} . $$ {#eq:dgeo-infinitely-many}
:::

::: proof
如@thm:dgeo-dirichlet中的一对满足@eq:dgeo-infinitely-many，因为$Q^{-m/n} \leq |q|_\infty^{-m/n}$。如果某一对满足$Aq = p$且$q \neq 0$，那么所有满足$k \geq 1$的对$(kq, kp)$也满足。否则只有有限多对，且有最小误差$\varepsilon > 0$。对$Q$取$Q^{-m/n} < \varepsilon$的定理给出新的一对。
:::

## 两种极端情形

设 $\alpha = (\alpha_1, \dots, \alpha_n) \in \mathbb{R}^n$。

- 设$A$为$\alpha$列。我们得到一个分母$q \leq Q$，用于$n$个数，所有误差$\lVert q\alpha_i \rVert$都小于$Q^{-1/n}$。
- 设$A$为第$\alpha$行。我们得到$a \in \mathbb{Z}^n$，$a \neq 0$，满足$|a|_\infty \leq Q$和$\lVert a \cdot \alpha \rVert < Q^{-n}$。

::: example ex:dgeo-forms (形式的小值)
设$\alpha = (\sqrt2, \sqrt3)$。对于$a = (5, 4)$，我们得到$5\sqrt2 + 4\sqrt3 - 14 = -0.000728\ldots$，而取$Q = 5$的定理只保证误差小于$\frac1{25}$。对于$a = (58, 71)$，我们得到$58\sqrt2 + 71\sqrt3 - 205 = -0.00000604\ldots$。数$58$和$71$是@ex:dgeo-41的分子，并且$58^2 + 71^2 = 5 \cdot 41^2$。所以，误差为$\varepsilon_1 = 58 - 41\sqrt2$和$\varepsilon_2 = 71 - 41\sqrt3$时，其值是$-\frac1{82}(\varepsilon_1^2 + \varepsilon_2^2)$。
:::

## 指数

::: definition def:dgeo-exponents (逼近指数) {lean="none: Mathlib has no exponents for a point of n-space"}
设 $\alpha \in \mathbb{R}^n$。

1. $\omega(\alpha)$是所有$w > 0$的上确界，使得对无穷多个满足$a \neq 0$的$a \in \mathbb{Z}^n$，都有$\lVert a \cdot \alpha \rVert \leq |a|_\infty^{-w}$。
2. $\lambda(\alpha)$是所有满足$\max_i\lVert q\alpha_i \rVert \leq q^{-l}$的$l > 0$的上确界，且该性质对无穷多个整数$q \geq 1$成立。

两个数都在$(0, \infty]$中。
:::

一个常数因子不会改变指数，因为 $Cq^{-l} \leq q^{-l'}$ 对于 $l' < l$ 和所有大的 $q$ 成立。

::: proposition prop:dgeo-exponents (指数的初步事实) {lean="none: Mathlib has no exponents for a point of n-space"}
设 $\alpha \in \mathbb{R}^n$。

1. $\omega(\alpha) \geq n$ 和 $\lambda(\alpha) \geq \frac1n$。
2. 如果$1, \alpha_1, \dots, \alpha_n$在$\mathbb{Q}$上线性相关，则$\omega(\alpha) = \infty$。
3. 如果所有$\alpha_i$都是有理数，那么也$\lambda(\alpha) = \infty$。
4. 对于$n = 1$我们有$\omega(\alpha) = \lambda(\alpha)$。
:::

::: proof
1. 这对行是@cor:dgeo-infinitely-many，对列是$\alpha$。会出现无穷多个不同的$q$，因为每个$q$只有有限多个$p$，其误差至多为$1$。
2. 存在整数$a_1, \dots, a_n, r$，并非全部$0$，满足$a \cdot \alpha = r$。若$a = 0$，则$r = 0$，这与事实矛盾。因此$\lVert ka \cdot \alpha \rVert = 0$对所有$k \geq 1$成立。
3. 设$d \geq 1$为公分母，则$\lVert kd\alpha_i \rVert = 0$对所有$k \geq 1$和所有$i$成立。
4. 对于$n = 1$，两个条件相同，因为$\lVert -x \rVert = \lVert x \rVert$。
:::

例如 $\lambda(\sqrt2) = 1$。对于一个接近 $q\sqrt2$ 的整数 $p \geq 1$，有 $|q\sqrt2 - p| = \frac{|2q^2 - p^2|}{q\sqrt2 + p} \geq \frac1{4q}$，因为 $2q^2 - p^2$ 是一个不是 $0$ 的整数。

::: check chk:dgeo-systems
1. 写出@thm:dgeo-dirichlet，其中矩阵有$2$行$3$列，$Q = 8$。
2. 求$\omega(\alpha)$，其中$\alpha = (\sqrt2, 3\sqrt2)$。
3. 求最小的$q \geq 1$，使得$\lVert q\sqrt2 \rVert < \frac1{20}$。该定理对$q$给出什么界？
:::
