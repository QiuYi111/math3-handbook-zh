---
title: 用矩阵计算渐近分数
---

具有给定前几位 $n$ 的数构成一个区间。本节找出该区间的端点、长度，以及 $G^n$ 在其上的作用。矩阵乘积提供了简洁的证明。

由@eq:gkm-map可知，具有首位数字$a$和$Gx = t$的点$x$是$\frac{1}{a + t}$。将这样的$t$映射表示为行分别为$(0, 1)$和$(1, a)$的矩阵，使得行分别为$(\alpha, \beta)$和$(\gamma, \delta)$的矩阵表示$t \mapsto \frac{\alpha t + \beta}{\gamma t + \delta}$。矩阵的乘积表示复合。对数字$a_1, \dots, a_n$设定
$$ \begin{pmatrix} 0 & 1 \\ 1 & a_1 \end{pmatrix} \begin{pmatrix} 0 & 1 \\ 1 & a_2 \end{pmatrix} \cdots \begin{pmatrix} 0 & 1 \\ 1 & a_n \end{pmatrix} = \begin{pmatrix} p_{n-1} & p_n \\ q_{n-1} & q_n \end{pmatrix} . $$ {#eq:gkm-matrix}
对于$n = 0$这是单位矩阵：$p_{-1} = 1$，$q_{-1} = 0$，$p_0 = 0$和$q_0 = 1$。右边再乘一个因子得到
$$ p_n = a_n p_{n-1} + p_{n-2} , \qquad q_n = a_n q_{n-1} + q_{n-2} . $$ {#eq:gkm-recurrence}
该乘积表示$n$个映射依次复合，而$t = 0$给出$\frac{p_n}{q_n} = [0; a_1, \dots, a_n]$。这是$x$的渐近分数$n$。

::: proposition prop:gkm-convergents (渐近分数)
设 $x \in X$ 和 $n \ge 0$。

1. 我们有$p_{n-1} q_n - p_n q_{n-1} = (-1)^n$，所以$\frac{p_n}{q_n}$是最简分数。
2. 我们有 $x = \dfrac{p_n + p_{n-1} \, G^n x}{q_n + q_{n-1} \, G^n x}$。
3. 对于$n \ge 1$我们有$q_n \ge F_{n+1}$，$p_n \ge F_n$和$p_n(x) = q_{n-1}(Gx)$。
4. $x - \frac{p_n}{q_n}$的符号是$(-1)^n$，且
$$ \frac{1}{(a_{n+1} + 2) \, q_n^2} \le \frac{1}{q_n (q_n + q_{n+1})} < \Big\lvert x - \frac{p_n}{q_n} \Big\rvert < \frac{1}{q_n q_{n+1}} \le \frac{1}{a_{n+1} q_n^2} . $$ {#eq:gkm-error}
:::

::: proof
1. @eq:gkm-matrix中每个因子的行列式是$-1$，而乘积的行列式等于行列式的乘积。若一个数同时整除$p_n$和$q_n$，则它也整除$(-1)^n$。
2. 将$n$映射应用于$t = G^n x$。这是@eq:gkm-expansion。
3. 我们有$q_1 = a_1 \ge 1 = F_2$和$q_0 = F_1$，以及$p_1 = 1 = F_1$和$p_2 = a_2 \ge F_2$。因此由@eq:gkm-recurrence归纳得到这两个界。在@eq:gkm-matrix中，第一个因子之后各因子给出$n - 1$位数字对应的$Gx$矩阵。第一个因子把该矩阵的第二行复制到第一行。所以$p_n(x) = q_{n-1}(Gx)$。
4. 设$t = G^n x$和$t' = G^{n+1}x$，则$\frac1t = a_{n+1} + t'$，其中$0 < t' < 1$。由 2 和 1
$$ x - \frac{p_n}{q_n} = \frac{(p_{n-1} q_n - p_n q_{n-1}) \, t}{q_n (q_n + q_{n-1} t)} = \frac{(-1)^n}{q_n \big( \frac{q_n}{t} + q_{n-1} \big)} = \frac{(-1)^n}{q_n (q_{n+1} + q_n t')} . $$
这给出了符号和两个内界。外侧的界由$a_{n+1} q_n \le q_{n+1} \le (a_{n+1} + 1) q_n$得出。
:::

1 和 3 中两个界的证明只用到各位数字。因此这些事实对每个正整数词$a_1, \dots, a_n$都成立。

## 首位数字的区间

::: definition def:gkm-cylinder (秩为 n 的区间)
设$w = (a_1, \dots, a_n)$为一组正整数。其区间$I(w)$，即“秩为$n$的区间”，是那些首位$n$位数字存在且为$a_1, \dots, a_n$的$x \in (0, 1)$的集合。对于$x \in X$，我们记$I_n(x)$为包含$x$的秩为$n$的区间。约定，秩为$0$的唯一区间是$[0, 1)$。
:::

设$\psi_w(t) = \dfrac{p_n + p_{n-1} t}{q_n + q_{n-1} t}$，其中$0 \le t \le 1$。这是$G^n$对应词$w$的反向分支。

::: proposition prop:gkm-cylinder (n位数的区间)
设 $w = (a_1, \dots, a_n)$ 与 $n \ge 1$。

1. 映射$\psi_w$将$(0, 1)$一一映到$I(w)$的内部，并且$G^n(\psi_w(t)) = t$。当$n$为偶数时它递增，当$n$为奇数时它递减，且
$$ \psi_w'(t) = \frac{(-1)^n}{(q_n + q_{n-1} t)^2} . $$ {#eq:gkm-derivative}
2. $I(w)$的两端是$\frac{p_n}{q_n}$和$\frac{p_n + p_{n-1}}{q_n + q_{n-1}}$。第一个端点是左端点，当且仅当$n$为偶数。它属于$I(w)$当且仅当$a_n \ge 2$。第二个端点永远不会属于$I(w)$。
3. 长度是
$$ m(I(w)) = \frac{1}{q_n (q_n + q_{n-1})} , \qquad \text{so} \qquad \frac{1}{2 q_n^2} \le m(I(w)) \le \frac{1}{q_n^2} . $$ {#eq:gkm-length}
:::

::: proof
设$0 < t < 1$。点$\frac{1}{a_n + t}$在$(0, 1)$中，它的第一位数字是$a_n$，并且$G$把它映到$t$。对$a_{n-1}, \dots, a_1$重复这一过程。于是$\psi_w(t)$在$I(w)$中，并且$G^n(\psi_w(t)) = t$。同样地，若$a_n \ge 2$，则$\psi_w(0) \in I(w)$。反之，设$x \in I(w)$且$t = G^n x \in [0, 1)$。于是$x = \frac{1}{a_1 + Gx}$，依此类推，并且$x = \psi_w(t)$。若$a_n = 1$，则$t \ne 0$，因为$t = 0$给出$G^{n-1}x = \frac{1}{a_n} = 1$，而它不在$[0, 1)$中。

$\psi_w$的导数分子为$p_{n-1} q_n - p_n q_{n-1} = (-1)^n$，因此得到@eq:gkm-derivative。所以$\psi_w$单调，且无论是否包含端点$\psi_w(0) = \frac{p_n}{q_n}$，$I(w)$都是$\psi_w((0, 1))$。另一端是$\psi_w(1)$。两端之差的分子为$p_{n-1} q_n - p_n q_{n-1}$，分母为$q_n (q_n + q_{n-1})$。最后，$0 \le q_{n-1} \le q_n$。
:::

::: proposition prop:gkm-expansion (数字与数列)
每个$x \in X$都是其渐近分数$\frac{p_n}{q_n}$的极限。每个正整数序列$a_1, a_2, \dots$都恰好是某个$x \in X$的数字序列。
:::

::: proof
由@eq:gkm-error可知$\lvert x - \frac{p_n}{q_n} \rvert < \frac{1}{q_n q_{n+1}} \le \frac{1}{F_{n+1} F_{n+2}} \to 0$。渐近分数只取决于数字，所以$X$中数字相同的两个数相等。

现在给定一个数列。区间$\psi_{(a_1, \dots, a_n)}([0, 1])$都是闭区间，并且彼此嵌套；由@eq:gkm-length可知，它们的长度趋于$0$。所以这些区间恰有一个公共点$x$。设$y$是数列$a_2, a_3, \dots$对应的点，$z$是数列$a_3, a_4, \dots$对应的点。于是$x = \frac{1}{a_1 + y}$，且$y = \frac{1}{a_2 + z}$，其中$0 \le y, z \le 1$。所以$y > 0$，同理可得$z > 0$。由此得到$y < 1$。所以$a_1$是$x$的第一位数字，并且$Gx = y$。我们对$y$重复这一过程。于是$x$的数字为$a_1, a_2, \dots$。这些数字不会终止，所以$x$是无理数。
:::

::: example ex:gkm-interval (数字 1 和 2)
对于$w = (1, 2)$，我们有$p_1 = 1$，$q_1 = 1$，$p_2 = 2$，$q_2 = 3$。所以$I(1, 2) = \big[ \frac23, \frac34 \big)$，长度为$\frac{1}{3 \cdot 4} = \frac{1}{12}$。对于$w = (1, 1)$，我们有$p_2 = 1$和$q_2 = 2$，以及$I(1, 1) = \big( \frac12, \frac23 \big)$。端点$\frac12$不在其中，因为它的唯一数字是$2$。
:::

@fig:gkm-cylinders给出了等级为$1$和$2$的区间。

::: figure fig:gkm-cylinders {fig=n16-gkm-cylinders width=0.95}
上面是等级$1$的区间$I(a_1)$，下面是等级$2$的区间$I(a_1, a_2)$。在等级$1$时，数字从右向左增大；在每个区间内部，第二位数字从左向右增大。
:::

任意两个不同等级的区间要么嵌套，要么互不相交。因此，它们与$\emptyset$一起构成一个π系统。由@eq:gkm-length和@prop:gkm-convergents可知，等级为$n$的区间长度最多为$F_{n+1}^{-2}$，且该长度趋于$0$。若$U$是开集，则每个$x \in U \cap X$都是所有$I_n(x)$的内点，因此存在第一个$n$使得$I_n(x) \subseteq U$成立。这些首个区间彼此不相交，且个数可数，且
$$ U \cap X = \bigcup_j \big( I(w_j) \cap X \big) . $$ {#eq:gkm-open}
所以所有秩的区间生成$X$。

::: check chk:gkm-convergents
1. 计算数字$7, 15, 1$对应的$p_n$和$q_n$。加上$3$后，你得到哪个著名的分数？
2. 求$I(2, 1)$及其长度。它的端点之一是否属于它？
:::
