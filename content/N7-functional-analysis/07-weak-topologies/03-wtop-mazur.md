---
title: 凸集与马祖尔引理
---

弱闭集在范数意义下是闭集，因为弱拓扑更粗。反之不成立：由@prop:wtop-sphere-dense，无限维空间的单位球面在范数意义下是闭集，但不是弱闭集。对凸集来说，这两种概念一致，这是弱拓扑与范数之间的主要联系。

::: definition def:wtop-closed-convex-hull (闭凸包)
设$A$是赋范空间$X$的一个子集。凸包$\operatorname{conv} A$是所有形如$\sum_{i=1}^n t_i a_i$的凸组合，其中$a_i \in A$、$t_i \ge 0$和$\sum_i t_i = 1$。**闭凸包**$\overline{\operatorname{conv}}\, A$是$\operatorname{conv} A$在范数意义下的闭包。
:::

::: lean def:wtop-closed-convex-hull
:::

凸集的闭包是凸的：若$y_k \to y$和$z_k \to z$在集合中，且$y_k, z_k$在集合内，则$(1 - t) y_k + t z_k \to (1 - t) y + t z$也在集合中。因此$\overline{\operatorname{conv}}\, A$是一个包含$A$的闭凸集。每一个包含$A$的闭凸集也包含$\operatorname{conv} A$及其闭包。所以$\overline{\operatorname{conv}}\, A$是包含$A$的最小闭凸集。

::: theorem thm:wtop-mazur (马祖尔定理)
设$X$为赋范空间。

1. 凸集$A \subseteq X$在弱拓扑下闭合当且仅当它在范数拓扑下闭合。
2. 若$x_n \rightharpoonup x$在$X$中，则对每个$n$有$x \in \overline{\operatorname{conv}} \{ x_n, x_{n+1}, \ldots \}$。因此存在$x_n, x_{n+1}, \ldots$的凸组合$y_n$，其非零系数为有限个，且$\lVert y_n - x \rVert \to 0$。
:::

::: proof
第一部分中，设$A$在范数下是凸且闭的，设$x_0 \notin A$。由@cor:hahn-closed-convex可知存在一个$f \in X^*$，满足$c = \sup_A f < f(x_0)$。集合$\{ x : f(x) > c \}$是弱意义下的开集，包含$x_0$且不包含$A$。因此$A$的补集是弱意义下的开集。对每个集合，其逆命题也成立。@exr:wtop-mazur要求你从第一部分推导出第二部分。
:::

::: lean thm:wtop-mazur
:::

第二部分是**马祖尔引理**。弱极限是序列平均值在范数意义下的极限。对于$e_n \rightharpoonup 0$中的$\ell^2$，平均值$y_n = \frac1n (e_1 + \dots + e_n)$具有$\lVert y_n \rVert = 1/\sqrt{n} \to 0$。@fig:wtop-mazur说明了这一点。在$c_0$中，$e_1, \dots, e_n$的平均值具有范数$1/n$。

::: figure fig:wtop-mazur {fig=n7-wtop-mazur width=0.95}
左图：$\mathbb{R}^3$的单位向量$e_1$$e_2$$e_3$，它们的凸组合构成的三角形及其中心$\frac13 (e_1 + e_2 + e_3)$，这是到$0$最近的点。右图：对于$n = 1, \dots, 30$，$e_n$在$\ell^2$中的范数$1$，以及$e_1, \dots, e_n$的平均值的范数$1/\sqrt{n}$。
:::

第一部分对子空间有影响。闭子空间是凸的，因此是弱闭的。任何子空间的范数闭包就是它的弱闭包。

## 希尔伯特空间中的平均值

在希尔伯特空间 $H$ 中，第2部分的凸组合可以表示为一个子列的简单平均。这是巴拿赫-萨克斯定理在希尔伯特空间中的情形。设 $x_n \rightharpoonup x$ 属于 $H$。我们找到索引 $n_1 < n_2 < \cdots$ 以满足
$$ \Big\lVert \frac1m \sum_{k=1}^m x_{n_k} - x \Big\rVert \to 0 \quad (m \to \infty) . $$ {#eq:wtop-banach-saks}

将$x_n$替换为$x_n - x$。然后$x_n \rightharpoonup 0$，且由@prop:wtop-bounded可知，存在一个$M$，对所有$n$满足$\lVert x_n \rVert \le M$。设$n_1 = 1$。当$n_1 < \dots < n_k$被选定时，$k$个数$\langle x_{n_i}, x_n \rangle$满足$i \le k$趋向于$0$当$n \to \infty$趋于无穷。因此，对每个$i \le k$，存在一个$n_{k+1} > n_k$满足$|\langle x_{n_i}, x_{n_{k+1}} \rangle| \le 1/k$。

现在展开范数和的平方。每个对角项 $m$ 至多为 $M^2$。对于每个 $k \ge 2$，$k - 1$ 项 $\langle x_{n_i}, x_{n_k} \rangle$ 与 $i < k$ 的绝对值均至多为 $1/(k - 1)$。所以
$$ \Big\lVert \sum_{k=1}^m x_{n_k} \Big\rVert^2 \le m M^2 + 2 \sum_{k=2}^m (k - 1) \cdot \frac{1}{k - 1} \le m (M^2 + 2) . $$
除以$m^2$。平均值的范数最多为$\sqrt{(M^2 + 2)/m}$，且趋近于$0$。这证明了@eq:wtop-banach-saks。

子列是必要的。在$\ell^2$中，令$x_n = e_j$对$2^{j - 1} \le n < 2^j$，于是$e_j$出现$2^{j - 1}$次。对于每个$y \in \ell^2$，$\langle x_n, y \rangle = y_j \to 0$，因此$x_n \rightharpoonup 0$。前$N = 2^r - 1$项的和为$\sum_{j=1}^{r} 2^{j - 1} e_j$。它的范数至少为$2^{r - 1} > N/2$。所以整个序列的平均值沿这些$N$的范数高于$\frac12$，且不趋于$0$。

该证明使用了内积，且在一般赋范空间中，子列的平均值不一定收敛。马祖尔引理在每个赋范空间中成立，但它要求权重依赖于序列的凸组合。

一个例子说明了凸集如何控制弱极限。设$r_n(t)$为$\sin(2\pi n t)$在$[0, 1]$上的符号，因此$r_n$在长度为$1/(2n)$的区间上取值$\pm 1$。在每个区间$[j/n, (j + 1)/n]$上，$r_n$的积分为$0$。所以对于$0 \le a < b \le 1$，
$$ \Big| \int_a^b r_n(t) \, dt \Big| \le \frac1n . $$
设 $g \in L^2[0, 1]$ 和 $\varepsilon > 0$。选取一个满足 $\lVert g - s \rVert_2 < \varepsilon$ 的步函数 $s$。则由上界得 $\langle r_n, s \rangle \to 0$，且 $|\langle r_n, g - s \rangle| \le \varepsilon$，因为 $\lVert r_n \rVert_2 = 1$。所以 $r_n \rightharpoonup 0$ 在 $L^2[0, 1]$ 中。

函数$1 + r_n$仅取值$0$和$2$，且弱收敛于常数$1$。取值于$\{0, 2\}$的函数集合在范数下是闭集，但不是凸集，且不弱闭。弱极限位于闭凸集$\{ f : 0 \le f \le 2 \text{ a.e.} \}$中，正如第1部分所述。

## 下半连续性

::: corollary cor:wtop-lower-semicontinuous (弱下连续性)
设$A$是赋范空间$X$中的一个闭凸子集，设$\varphi \colon A \to \mathbb{R}$为凸且连续。

1. 对于每一个$c \in \mathbb{R}$，集合$\{ x \in A : \varphi(x) \le c \}$是弱闭的。
2. 如果$x_n \in A$和$x_n \rightharpoonup x$，那么$x \in A$和$\varphi(x) \le \liminf_n \varphi(x_n)$。

特别地，如果 $x_n \rightharpoonup x$，则 $\lVert x \rVert \le \liminf_n \lVert x_n \rVert$。
:::

::: proof
第一部分中的集合是凸的，因为$\varphi$是凸的，且在范数下是闭集，因为$\varphi$连续，而$A$是闭的。所以它由@thm:wtop-mazur可知是弱闭的。第二部分中，$A$是弱闭的，因此$x \in A$。设$L = \liminf_n \varphi(x_n)$，并假设$\varphi(x) > L$。选取$c$满足$L < c < \varphi(x)$。无穷多个$x_n$位于弱闭集$\{ \varphi \le c \}$中，这些$x_n$构成一个子列，弱收敛于$x$。所以$\varphi(x) \le c$，这与事实不符。范数在$A = X$上是凸且连续的。
:::

::: lean cor:wtop-lower-semicontinuous
:::

不等式可以是严格的：$e_n \rightharpoonup 0$在$\ell^2$中，且$\lVert 0 \rVert = 0 < 1$。弱极限可能损失范数，但不会增加范数。在希尔伯特空间中，范数的损失决定了范数收敛：若$x_n \rightharpoonup x$且$\lVert x_n \rVert \to \lVert x \rVert$，则$\lVert x_n - x \rVert \to 0$。@exr:wtop-norms证明了这一点，并表明它在$c_0$中不成立。

::: check chk:wtop-mazur
1. 闭半空间$\{ x \in \ell^2 : x_1 + x_2 \le 1 \}$是否弱闭？$\ell^2$的单位球是否弱闭？
2. $0$是否在$\overline{\operatorname{conv}} \{ e_n : n \ge 1 \}$中，是否也在$\ell^2$中？是否在$\operatorname{conv} \{ e_n : n \ge 1 \}$中？
3. 令$x_n = e_1 + e_n$代入$\ell^2$。求弱极限$x$、$\lim_n \lVert x_n \rVert$和$\lVert x \rVert$。
:::
