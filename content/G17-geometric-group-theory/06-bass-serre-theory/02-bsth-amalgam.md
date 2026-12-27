---
title: 「融合」
---

在$\mathbb{Z}/2 * \mathbb{Z}/3 = \langle s, u \mid s^2, u^3 \rangle$中，词$ssuusuuu$化为$u^2s$，再没有步骤能让它更短。当乘积的因子有公共子群时，字母可以从一个因子移到另一个因子，因此我们需要更仔细的正规形。

## 标准形式

设$A$和$B$为群，$C$为一个具有单射同态映射$C \to A$和$C \to B$的群。我们将$C$视为@def:svk-amalgam中的一个子群。合并积$A *_C B$由$A$和$B$的像生成，并将两个$C$的副本合并在一起。我们也将其称为*合并积*或*合并*。目前尚不清楚$A \to A *_C B$是单射的。

选取集合$P \subseteq A$，它恰好包含每个陪集$aC$中的一个元素，并同样选取$Q \subseteq B$，使得$1 \in P$且$1 \in Q$。*标准形*是满足$n \geq 0$和$c \in C$的序列$(x_1, \dots, x_n; c)$，其中$x_i$交替属于$P \setminus \{ 1 \}$和$Q \setminus \{ 1 \}$。它代表元素$x_1x_2 \cdots x_nc$。

::: theorem thm:bsth-amalgam-normal (融合积中的正规形) {lean="none: Mathlib has Monoid.PushoutI.NormalWord; the tie is not made yet"}
$A *_C B$中的每一个元素都是某个正规形式的值。
:::

::: proof
设$\Omega$为所有正规形的集合。我们让$G = A *_C B$从右作用于$\Omega$。

*$A$的作用。* 考虑如下形式的二元组$(w, \alpha)$。序列$w = (x_1, \dots, x_m)$如上交替，且不以$P$结尾，并且$\alpha \in A$。把$\alpha = xc$写成$x \in P$与$c \in C$的形式。当$x \neq 1$时，该二元组给出正规形$(x_1, \dots, x_m, x; c)$；当$x = 1$时，它给出$(x_1, \dots, x_m; c)$。每个正规形恰好来自一个这样的二元组。$A$在这些二元组上通过$(w, \alpha) \cdot a = (w, \alpha a)$作用。这把正规形的值从$g$变为$ga$。同样地，$B$作用于$\Omega$。

*两种作用在$C$上一致。* 对$c' \in C$，有$\alpha c' = x(cc')$。因此在两种作用中，$c'$只改变最后一项，从$c$变为$cc'$。由融合积的泛性质，$G$作用于$\Omega$。

*结论。* 正规形的值包含$1$，并且对从右乘以$A$和$B$封闭。因此$G$的每个元素都是某个正规形的值。现在把$x_1x_2 \cdots x_nc$逐个字母地从左应用到正规形$(\,; 1)$上。每个$x_i$都加在末尾，而$c$成为最后一项。结果是$(x_1, \dots, x_n; c)$。所以元素决定了正规形。
:::

::: corollary cor:bsth-amalgam-reduced (约化乘积) {lean="none: Mathlib has Monoid.PushoutI.Reduced.eq_empty_of_mem_range; the tie is not made yet"}
从$A$和$B$到$A *_C B$的映射都是单射，并且在$A *_C B$中有$A \cap B = C$。设$n \geq 1$，设$g_1, \dots, g_n$交替地属于$A \setminus C$和$B \setminus C$。那么$g_1g_2 \cdots g_n$不在$C$中。数$n$和因子$g_1$只依赖于这个乘积。
:::

::: proof
$A$中的元素$xc$有正规形$(x; c)$；当$x = 1$时，形式为$(\,; c)$。因此$A$中不同的元素保持不同，而$A \cap B$中的元素属于$C$。对乘积，写$g_1 = x_1c_1$，再写$c_1g_2 = x_2c_2$，依此类推。由于$g_i \notin C$，所有$x_i$都不等于$1$。我们得到含$n$个字母的正规形$(x_1, \dots, x_n; c_n)$。
:::

称$g_1 \cdots g_n$为长度为$n$的约化乘积。

::: example ex:bsth-normal-forms (三个正规形)
**$\mathbb{Z}/2 * \mathbb{Z}/3$。** 这里$C = 1$，$P = \{ 1, s \}$，$Q = \{ 1, u, u^2 \}$。词$s u^{-1} s^2 u^{-1} s u^4$化为$s u^{-2} s u = susu$。

**三叶结群。** @prop:svk-trefoil中的群$\langle a, b \mid a^2 = b^3 \rangle$是两个$\mathbb{Z}$的副本沿由$z = a^2 = b^3$生成的子群的融合。$P = \{ 1, a \}$和$Q = \{ 1, b, b^2 \}$。元素$z$与$a$和$b$都可交换，所以它的幂可以移到末尾。例如，$a^3b^{-1}ab^4a^{-1} = (az)(b^2z^{-1})(a)(bz)(az^{-1}) = ab^2aba$。形式$(a, b; 1)$与$(b, a; 1)$不同，所以$a$与$b$不可交换。

**约化情形。** 在$\mathbb{Z}/4 *_{\mathbb{Z}/2} \mathbb{Z}/6 = \langle s, u \mid s^4, u^6, s^2 = u^3 \rangle$中，词$su^3s$交替变化，但$u^3 \in C$，且$su^3s = s^4 = 1$。
:::

::: pitfall
从$C$出发的映射必须是单射。当$A = \mathbb{Z}/2$、$B = \mathbb{Z}/3$、$C = \mathbb{Z}$且映射是满射时，$C$的一个生成元的阶既要为$2$，又要为$3$。所以关于@def:svk-amalgam的群是平凡群，它既不含$A$，也不含$B$。
:::

## 合体的树形图

正规形是树中的一条路径，其中每个字母选择下一条边。

::: theorem thm:bsth-amalgam-tree (融合的树) {lean="none: Mathlib has no Bass-Serre trees"}
设 $G = A *_C B$。设 $T$是顶点为$gA$和$gB$的陪集，边为$gC$的图，其中$gC$从$gA$出发，终止于$gB$。则 $T$是一棵树。$G$从左作用于它，无反向，边有一个轨道，顶点有两个轨道。顶点$A$和$B$以及它们之间的边的稳定子分别是$A$、$B$和$C$。
:::

::: proof
我们把$gA$和$gB$视为不同，即使它们的集合相等。该作用保持两种类型，因此没有反演。轨道和稳定子由定义得出。

*连通性。* 对每个$a \in A$，边$gC$连接$gA$和$gB$，边$gaC$连接$gaA = gA$和$gaB$。因此$gB$和$gaB$在同一个连通分支中；对每个$b \in B$，$gA$和$gbA$也在同一个连通分支中。由于$A$和$B$生成$G$，所以只有一个连通分支。

*没有圈。* 设一条长度为正的闭路，其各边互不相同。它在两类顶点之间交替，所以长度是$2n$，并且可以从顶点$gA$出发。设它的边为$h_1C, \dots, h_{2n}C$。相邻的两条边在$B$或$A$的一个陪集处相接，且这两条边不同。因此$h_{i+1} = h_ig_i$，其中当$i$为奇数时$g_i \in B \setminus C$，当$i$为偶数时$g_i \in A \setminus C$。第一条边和最后一条边在$gA = h_1A$处相接，所以$h_{2n} \in h_1A$。于是乘积$g_1g_2 \cdots g_{2n-1}$属于$A$。它是从$B \setminus C$开始的一个约化乘积，所以由@cor:bsth-amalgam-reduced可知，它既不属于$C$，也不属于$A \setminus C$，这与假设矛盾。
:::

顶点$gA$的度数是$[A : C]$，顶点$gB$的度数是$[B : C]$。@fig:bsth-amalgam给出了$\mathbb{Z}/4 *_{\mathbb{Z}/2} \mathbb{Z}/6$的树。

::: figure fig:bsth-amalgam {fig=g17-bsth-amalgam width=0.95}
$s^4 = u^6 = 1$和$s^2 = u^3$对应的$\langle s \rangle *_C \langle u \rangle$的树，在边$C$（粗线）附近。方块是$A = \langle s \rangle$的陪集，价数为$2$；点是$B = \langle u \rangle$的陪集，价数为$3$。方块处的名字$g$代表$gA$，点处的代表$gB$。
:::

在拓扑学中，合体来源于被粘合的空间。

::: example ex:bsth-surface-separating (一条把曲面分成两部分的曲线)
设$M_2$为亏格为$2$的闭曲面，并且$\pi_1(M_2) = \langle a, b, c, d \mid [a, b][c, d] \rangle$（@prop:svk-surfaces）。@fig:bsth-surface中的曲线$\gamma$把它切成两个亏格为$1$、有一个边界圆的曲面。它们的群分别是自由群$F(a, b)$和$F(c, d)$，而$\gamma$在第一个曲面中是$[a, b]$，在第二个曲面中是$[c, d]^{-1}$。由van Kampen定理（@thm:svk-van-kampen），$\pi_1(M_2) = F(a, b) *_{\mathbb{Z}} F(c, d)$，其中$[a, b] = [d, c]$。从$\mathbb{Z}$出发的两个映射都是单射，因为自由群中不等于1的交换子$\neq 1$具有无穷阶。由@cor:bsth-amalgam-reduced，$a$和$b$在$\pi_1(M_2)$中生成一个自由群。
:::

::: figure fig:bsth-surface {fig=g17-bsth-surface width=0.9}
亏格为$2$的曲面和两条曲线。左图：曲线$\gamma$把它分成两部分。右图：曲线$a$不把它分开，切开后的曲面是一块，带有两个边界圆。
:::

::: check chk:bsth-amalgam
1. 如果$C = A$，$A *_C B$是什么？描述它的树。
2. $\mathbb{Z}/2 * \mathbb{Z}/3$中哪些元素固定树上的顶点$s\langle u \rangle$？
3. 求三叶结群中$bab^{-1}a^{-1}$的正规形。
:::
