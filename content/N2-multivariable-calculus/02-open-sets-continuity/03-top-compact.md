---
title: 紧集
---

在直线上，闭区间$[a, b]$具有开区间和整个直线所没有的性质：其中的每一个序列都存在一个收敛于该区间内某点的子序列。N1 利用这一性质证明了极值定理。本节将找出所有具有相同性质的集合$\mathbb{R}^n$。

一个集合 $A \subseteq \mathbb{R}^n$ 是有界的，如果它位于某个球内 $B(\mathbf{0}, R)$。如果一个序列的项的集合是有界的，则称该序列是有界的。由 @eq:rn-coordinate-bound 和 @eq:rn-norm-inequalities 可知，一个集合是有界的，当且仅当其每个坐标都有界，即当且仅当它位于一个盒子内 $[-R, R]^n$。

::: theorem thm:bolzano-weierstrass-rn ($\mathbb{R}^n$中的Bolzano-Weierstrass定理)
$\mathbb{R}^n$中的每一个有界数列都有一个收敛的子数列。
:::

::: proof
这些项位于边长为$L = 2R$的立方体$Q_0 = [-R, R]^n$中。把$Q_0$的每条边二等分。这样，$Q_0$就被分成$2^n$个边长为$L/2$的闭立方体，如@fig:top-boxes-bw所示。有无穷多个下标$k$满足$\mathbf{x}_k$属于$Q_0$，因此有无穷多个$\mathbf{x}_k$落在$2^n$个小立方体中的某一个里。把这个立方体记作$Q_1$。用同样的方法把$Q_1$的每条边二等分，并选出一个边长为$L/4$的立方体$Q_2$，使它对无穷多个$k$满足$\mathbf{x}_k$。依此类推，我们得到立方体$Q_0 \supseteq Q_1 \supseteq Q_2 \supseteq \cdots$，其中$Q_j$的边长为$L/2^j$，并且每个立方体中都包含无穷多个项。

选择$k_1$，使得$\mathbf{x}_{k_1} \in Q_1$；再选择$k_2 > k_1$，使得$\mathbf{x}_{k_2} \in Q_2$；依此类推。这是可行的，因为每个$Q_j$都包含下标任意大的项。对每个坐标$i$，立方体在方向$i$上的各边构成嵌套的闭区间，其长度趋于0。由@prop:reals-nested-intervals可知，它们有且仅有一个公共点$a_i$。点$\mathbf{a} = (a_1, \dots, a_n)$落在每个立方体$Q_j$中。边长为$s$的立方体内任意两点的距离至多为$\sqrt{n} \, s$，即该立方体对角线的长度。所以，
$$ \lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert \le \sqrt{n} \, \frac{L}{2^j} \to 0 , $$
子列 $(\mathbf{x}_{k_j})$ 收敛于 $\mathbf{a}$。
:::

::: lean thm:bolzano-weierstrass-rn
:::

::: figure fig:top-boxes-bw {fig=n2-boxes-bw width=0.65}
@thm:bolzano-weierstrass-rn在平面中的证明。正方形$Q_0$被分割成四个正方形，其中$Q_1$是一个包含该数列无穷多项的正方形。再把$Q_1$分割成四个，依此类推。嵌套的正方形$Q_0 \supseteq Q_1 \supseteq Q_2 \supseteq Q_3$收缩到一个点$\mathbf{a}$，它是某个子列的极限。
:::

还有一个证明，只需用到N1中的定理。第一坐标$x_{k,1}$构成一个有界的数列，所以$(\mathbf{x}_k)$有一个子列，其第一坐标收敛（@thm:bolzano-weierstrass）。再取这个子列的一个子列，使其第二坐标收敛；依此类推，共进行$n$步。收敛数列的子列具有相同的极限，所以经过$n$步后，所有坐标都收敛。用立方体证明的方法才是可以推广到第10章积分中的立方体的方法。

::: definition def:compact-rn (紧集)
一个集合 $K \subseteq \mathbb{R}^n$ 是**紧致的**，如果 $K$ 中的每一个点列都有一个子列收敛到 $K$ 中的一个点。
:::

::: lean def:compact-rn
:::

::: theorem thm:heine-borel (Heine-Borel 定理)
一个集合$K \subseteq \mathbb{R}^n$是紧致的，当且仅当它是闭合且有界的。
:::

::: proof
设$K$是闭集且有界，设$(\mathbf{x}_k)$是$K$中的一个数列。它有界，所以由@thm:bolzano-weierstrass-rn可知，它有一个子列收敛到某点$\mathbf{a}$。这些项都在闭集$K$中，所以由@prop:top-closed-sequences可得$\mathbf{a} \in K$。因此$K$是紧集。

反过来，设$K$是紧集。如果$K$无界，就存在点$\mathbf{x}_k \in K$满足$\lVert \mathbf{x}_k \rVert > k$。于是每个子列都无界，而收敛数列是有界的（@prop:convergent-bounded的证明对范数同样成立）。所以没有子列收敛，矛盾。如果$K$不闭，那么由@prop:top-closed-sequences可知，存在$K$中的一个数列收敛到点$\mathbf{a} \notin K$。它的每个子列也都收敛到$\mathbf{a}$，所以没有子列收敛到$K$中的点，再次矛盾。
:::

::: lean thm:heine-borel
:::

::: example ex:top-compact-sets (紧集与非紧集)
1. 闭球 $\overline{B}(\mathbf{a}, r)$、闭盒 $[a_1, b_1] \times \dots \times [a_n, b_n]$、球面 $\{\lVert \mathbf{x} \rVert = r\}$以及有限集都是闭且有界的，因此是紧集。
2. 开球 $B(\mathbf{0}, 1)$是有界的但不是闭的。其中的序列 $(1 - 1/k) \mathbf{e}_1$收敛到 $\mathbf{e}_1$，而该点在球外，因此没有子列的极限位于球内。
3. 双曲线$\{(x, y) : xy = 1\}$是闭集但无界。它上面的数列$(k, 1/k)$没有收敛的子列。
:::

::: remark rem:top-open-covers (用开覆盖来定义紧致性)
许多书用另一种方式定义紧致性。一族开集，若其并集包含$K$，就称为$K$的一个[开覆盖]{.idx}。如果$K$的每个开覆盖都有一个能覆盖$K$的有限子族，那么集合$K$就是紧致的。在$\mathbb{R}^n$中，这两种定义是一致的，都等价于有界闭集。@exr:top-lebesgue-number证明了这一结论的一半。在后续各卷的空间（例如函数空间）中，用覆盖来定义紧致性才是普遍适用的，而有界闭集未必是紧集。
:::

::: check chk:top-compact
哪些集合是紧集：正方形 $[0, 1]^2$；直线 $y = 2x$；集合 $\{(x, y) : x^2 + 4y^2 \le 4\}$；集合 $\{1/k : k \ge 1\}$在 $\mathbb{R}$中？
:::
