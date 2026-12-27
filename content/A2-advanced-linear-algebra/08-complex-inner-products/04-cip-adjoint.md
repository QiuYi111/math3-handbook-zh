---
title: 伴随
---

对于复矩阵$A$，公式@eq:cip-move把$A$从内积的一个位置移到另一个位置：$\langle Az, w \rangle = \langle z, A^*w \rangle$。本节对有限维复内积空间之间的线性映射$T : V \to W$做同样的事。伴随$T^*$从$W$映回$V$，在标准正交基下，它的矩阵是共轭转置。本章其余部分和第9章根据$T$与$T^*$的关系对算子进行分类。

## 存在性

固定$W$中的$w$。映射$v \mapsto \langle w, Tv \rangle$是$V$上的线性泛函，因为$T$是线性的，且第二个位置是线性的。由@thm:cip-riesz可知，它在$V$中有一个里斯向量。我们称这个向量为$T^*w$。

::: theorem thm:cip-adjoint-exists (伴随算子的存在性)
设$V$和$W$为有限维复内积空间，$T : V \to W$是线性映射。存在唯一的一个映射$T^* : W \to V$，使得
$$ \langle T^*w, v \rangle = \langle w, Tv \rangle \quad \text{for all } v \text{ in } V \text{ and } w \text{ in } W . $$ {#eq:cip-adjoint}
映射$T^*$是线性的。
:::

::: proof
对每个$w$，$v \mapsto \langle w, Tv \rangle$的里斯向量是唯一满足@eq:cip-adjoint的向量$T^*w$。所以$T^*$存在且唯一。为证线性性，取$W$中的$w_1$、$w_2$以及标量$c$。对每个$v$，
$$ \langle T^*(w_1 + cw_2), v \rangle = \langle w_1 + cw_2, Tv \rangle = \langle w_1, Tv \rangle + \overline{c}\,\langle w_2, Tv \rangle = \langle T^*w_1 + cT^*w_2, v \rangle . $$
第一个槽位中的两个共轭项相互抵消。所以 $T^*(w_1 + cw_2) = T^*w_1 + cT^*w_2$。
:::

::: lean thm:cip-adjoint-exists
:::

::: definition def:cip-adjoint (伴随)
定理@thm:cip-adjoint-exists中的映射$T^*$是$T$的**伴随**。
:::

::: lean def:cip-adjoint
:::

@eq:cip-adjoint的共轭给出相同的规则，只是槽位互换：$\langle v, T^*w \rangle = \langle Tv, w \rangle$。

## 伴随的矩阵

设$e_1, \dots, e_n$是$V$的一组正交归一基，$f_1, \dots, f_m$是$W$的一组正交归一基。由@eq:cip-coordinates，$Te_k$的坐标$j$是$\langle f_j, Te_k \rangle$，所以$T$的矩阵$A$的元素是$a_{jk} = \langle f_j, Te_k \rangle$。同样，$T^*$的矩阵的元素是
$$ \langle e_j, T^*f_k \rangle = \overline{\langle T^*f_k, e_j \rangle} = \overline{\langle f_k, Te_j \rangle} = \overline{a_{kj}} . $$
所以$T^*$的矩阵是$A^*$，即$T$的矩阵的共轭转置。在$\mathbb{C}^n$上取标准基时，这又是@eq:cip-move。

::: pitfall pit:cip-adjoint-basis (一个非正交的基)
“伴随等于共轭转置”的规则只在正交归一基中成立。在$\mathbb{C}^2$上取@ex:cip-weighted与$\langle z, w \rangle = \overline{z_1}w_1 + 2\overline{z_2}w_2$的乘积。令$Te_1 = 0$和$Te_2 = e_1$。共轭转置会让人以为$T^*e_1 = e_2$，但$\langle e_2, e_2 \rangle = 2 \neq 1 = \langle e_1, Te_2 \rangle$。正确值是$T^*e_1 = \tfrac12 e_2$。先换成正交归一基，这里就是$e_1$和$e_2/\sqrt2$。
:::

## 规则

伴随满足共轭转置的运算规则：
$$ (S + T)^* = S^* + T^*, \quad (cT)^* = \overline{c}\,T^*, \quad (T^*)^* = T, \quad (ST)^* = T^*S^*, \quad I^* = I . $$ {#eq:cip-adjoint-rules}
每条规则都来自@thm:cip-adjoint-exists中的唯一性。对于$ST$，有$\langle w, STu \rangle = \langle S^*w, Tu \rangle = \langle T^*S^*w, u \rangle$，所以$T^*S^*$具有定义$(ST)^*$的性质。如果$T$可逆，则$T^*(T^{-1})^* = (T^{-1}T)^* = I^* = I$，所以$(T^{-1})^* = (T^*)^{-1}$。

::: check chk:cip-adjoint-scalar
设$T = 3iI$是$\mathbb{C}^n$上的算子。求$T^*$，并求标量$c$，使得$(cI)^* = cI$。
:::

## 核与值域

A1 曾表明，实矩阵的零空间是其行空间的正交补。伴随算子把这一结论推广到任意线性映射$T : V \to W$。向量$w$属于$\ker T^*$当且仅当对每个$v$都有$\langle T^*w, v \rangle = 0$，也就是对每个$v$都有$\langle w, Tv \rangle = 0$。所以
$$ \ker T^* = (\operatorname{range} T)^{\perp}, \qquad \operatorname{range} T^* = (\ker T)^{\perp} , $$ {#eq:cip-kernel-range}
同样的两个方程在$T$和$T^*$互换后仍然成立。@exr:cip-kernel-range要求你从第一个方程推出第二个方程。@fig:cip-adjoint-diagram绘制了一个实映射秩为1时的四个子空间。

::: figure fig:cip-adjoint-diagram {fig=a2-cip-adjoint-diagram width=0.95}
映射$T$的矩阵$\frac15\begin{pmatrix} 2 & 4 \\ 1 & 2 \end{pmatrix}$秩为1时，其四个子空间为$\mathbb{R}^2$。在$V$中，直线$\ker T$垂直于直线$\operatorname{range} T^*$，在$W$中，直线$\operatorname{range} T$垂直于$\ker T^*$。向量$v = (1, 1)$（彩色标出）分解为$v_0 + v_1$，其中$v_0$在$\ker T$中，$v_1$在$\operatorname{range} T^*$中，且$Tv = Tv_1 = (1.2, 0.6)$。
:::

由秩-零度定理，第二个方程表明$T$和$T^*$的秩相同。

## 函数的伴随算子

::: example ex:cip-derivative (三角多项式的导数)
设$V$是由函数$e_k(x) = e^{ikx}$（$-N \le k \le N$）张成的空间，内积为@eq:cip-integral，并设$D f = f'$。由于$D e_k = ik\,e_k$，映射$D$把$V$映入$V$。对$f$和$g$（属于$V$），分部积分给出
$$ \langle Df, g \rangle = \frac{1}{2\pi}\Big[\overline{f(x)}\,g(x)\Big]_0^{2\pi} - \frac{1}{2\pi}\int_0^{2\pi} \overline{f(x)}\,g'(x)\,dx = -\langle f, Dg \rangle , $$
因为$f$和$g$在0及$2\pi$处的值相同。所以$D^* = -D$。在基$e_{-N}, \dots, e_N$下，$D$的矩阵是对角阵，对角线元素为$ik$，这与前述一致。映射$-iD$具有$(-iD)^* = i(-D) = -iD$，因此等于其自身伴随算子。在量子力学中，$-iD$是动量算子，而@sec:cip-self-adjoint说明了为何此类算子具有实特征值。
:::

## 伴随与对偶映射

第三章定义了线性映射$T : V \to W$的对偶映射$T' : W^* \to V^*$，其表达式为$T'(\psi) = \psi \circ T$（@def:dual-map）。伴随映射是通过里兹表示法看到的对偶映射。若$\psi = \langle w, \cdot \rangle$，则$T'(\psi)$为$v \mapsto \langle w, Tv \rangle$，其里兹向量为$T^*w$。在对偶基下，$T'$的矩阵为$A^{\mathsf T}$，$A^*$的共轭来自两个里兹映射，这两个映射是共轭线性的。
