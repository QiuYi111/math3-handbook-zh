---
title: 李群
---

单位圆$S^1 = \{ z \in \mathbb{C} : |z| = 1 \}$是一个流形，也是一个群。两个点按复数相乘，$(e^{is}, e^{it}) \mapsto e^{i(s + t)}$，$z$的逆是$\bar{z}$。在实坐标$z = x + iy$、$w = u + iv$下，乘积为$(xu - yv, xv + yu)$，是多项式映射，逆为$(x, y) \mapsto (x, -y)$。两者都是光滑的。群结构与光滑结构相互相容，本节把这一想法变成定义。

::: definition def:lgp-lie-group (李群)
一个**李群**是具有流形结构的群 $G$，其乘法 $m \colon G \times G \to G$、$m(g, h) = gh$和逆运算 $i \colon G \to G$、$i(g) = g^{-1}$均为光滑映射。
:::

::: lean def:lgp-lie-group
:::

由@def:spq-topological-group可知，李群是拓扑群，因为光滑映射是连续的。我们用$e$表示单位元。两个条件可以一起验证。如果$(g, h) \mapsto gh^{-1}$是光滑的，那么$g \mapsto g^{-1}$作为它在$\{ e \} \times G$上的限制也是光滑的，而$gh = g (h^{-1})^{-1}$是光滑映射的复合。

## 例

下面的例子在本章的每一节中都会再次出现。

1. 空间$\mathbb{R}^n$加上加法构成李群，因为$(x, y) \mapsto x - y$是线性的。
2. 圆$S^1$，由上面的计算可知。$S^1 \subset \mathbb{R}^2$的乘积是多项式映射$\mathbb{R}^2 \times \mathbb{R}^2 \to \mathbb{R}^2$的限制，而从$\mathbb{R}^2$映入嵌入子流形$S^1$的光滑映射，作为到$S^1$的映射也是光滑的（@thm:sie-immersed-smooth）。
3. 两个李群的乘积是李群，其结构为@prop:smf-product，乘法在每个因子上分别进行。因此，@ex:smf-torus的$T^n = S^1 \times \dots \times S^1$是李群，像$S^1$一样是阿贝尔群。
4. 可逆矩阵$\mathrm{GL}_n(\mathbb{R})$构成$M(n, \mathbb{R}) = \mathbb{R}^{n^2}$ (@ex:smf-gl) 的开子集。$AB$的各个元素是$A$和$B$的各元素的 多项式。由克拉默法则，$A^{-1}$的各个元素是除以$\det A$在$\mathrm{GL}_n(\mathbb{R})$上不为零。因此$\mathrm{GL}_n(\mathbb{R})$是一个维数为$n^2$的李群，同样，$\mathrm{GL}_n(\mathbb{C})$是一个维数为$2n^2$.
5. 直线的仿射群$\mathrm{Aff}^+(\mathbb{R})$由直线上的映射$x \mapsto ax + b$构成，这些映射满足$a > 0$。我们将该映射表示为开半平面$a > 0$中的有序对$(a, b)$。复合运算给出
$$ (a, b)(c, d) = (ac, ad + b) , \qquad (a, b)^{-1} = (1/a, -b/a) , $$ {#eq:lgp-affine}
两者都是光滑的。单位元是$(1, 0)$。该群不是阿贝尔群：因为$(2, 0)(1, 1) = (2, 2)$，而$(1, 1)(2, 0) = (2, 1)$。作为矩阵群，它是满足$a > 0$的矩阵$\begin{pmatrix} a & b \\ 0 & 1 \end{pmatrix}$的集合，因为该矩阵把$(x, 1)$映到$(ax + b, 1)$。

这个列表的最后一个例子需要哈密顿四元数@hamilton1844。四元数是$q = a + bi + cj + dk$的$\mathbb{R}^4$，按照如下规则相乘
$$ i^2 = j^2 = k^2 = ijk = -1 , $$ {#eq:lgp-hamilton}
由此得到$ij = k = -ji$、$jk = i = -kj$和$ki = j = -ik$。乘积是双线性的、结合的，但不可交换；我们用$\mathbb{H}$表示$\mathbb{R}^4$连同这个乘法。$q$的共轭是$\bar{q} = a - bi - cj - dk$，且$q \bar{q} = \bar{q} q = a^2 + b^2 + c^2 + d^2 = |q|^2$。直接验证单位四元数可得$\overline{pq} = \bar{q} \bar{p}$。于是
$$ |pq|^2 = pq \, \overline{pq} = p q \bar{q} \bar{p} = |q|^2 p \bar{p} = |p|^2 |q|^2 , $$
一个乘积的长度是各长度的乘积。

6. 单位四元数构成球面$S^3 \subset \mathbb{R}^4$。由$|pq| = |p||q|$可知，两个单位四元数的乘积仍是单位四元数，且$q \in S^3$的逆是$\bar{q}$。该乘积是$\mathbb{R}^4$上双线性映射的限制，所以$S^3$是维数为$3$的李群，即**单位四元数群**。它不是阿贝尔群，因为$ij = -ji$。

并非每个流形都是李群。下面的@prop:lgp-orientable表明李群的切丛是平凡的。因此，$S^2$没有无零点的向量场（@prop:drc-hairy-ball），不具有李群结构。$\mathbb{R}P^2$也不具有李群结构，因为它不可定向。在球面中，只有$S^0$、$S^1$和$S^3$是李群，G12 说明了这一定理。

@fig:lgp-opening展示了本章的三个李群：圆、单位四元数构成的球面$S^3$，以及作为@prop:smf-so3-ball的球的旋转群$SO(3)$。

## 平移

在李群中，每个元素通过乘法将整个群移动一遍。

::: definition def:lgp-left-translation (左平移)
对$g \in G$，按$g$的左平移是映射$L_g \colon G \to G$，$L_g(h) = gh$；右平移是$R_g(h) = hg$。
:::

::: lean def:lgp-left-translation
:::

映射$L_g$是光滑的，因为它是$h \mapsto (g, h)$和$m$的复合。它有光滑的逆映射$L_{g^{-1}}$，所以是微分同胚，且$L_g \circ L_h = L_{gh}$。它把$e$映到$g$，所以其微分$d(L_g)_e \colon T_eG \to T_gG$是线性同构。平移使李群在各点附近看起来一样。

在$S^1$上，映射$L_{e^{is}}$是角度为$s$的旋转。在$\mathrm{GL}_n(\mathbb{R})$上，映射$L_A(B) = AB$是$M(n, \mathbb{R})$中一个线性映射的限制，因此其微分就是这个线性映射：$d(L_A)_B(X) = AX$。在仿射群@eq:lgp-affine中，得到$L_{(c, d)}(a, b) = (ca, cb + d)$，其雅可比矩阵为$c I$。

平移给出了切丛的一个标架。选取$T_eG$的一个基$v_1, \dots, v_n$，并令$E_k(g) = d(L_g)_e v_k$。在仿射群上，取$(1, 0)$处的$v_1 = \partial/\partial a$和$v_2 = \partial/\partial b$，就得到$E_1 = a \, \partial/\partial a$和$E_2 = a \, \partial/\partial b$。

::: proposition prop:lgp-orientable (李群是可平行化的) {lean="none: this library has not stated it yet"}
设 $G$ 是带 $T_eG$ 的基 $v_1, \dots, v_n$ 的李群。向量场 $E_k(g) = d(L_g)_e v_k$ 是光滑的，且在每一点 $g$ 处构成 $T_gG$ 的一组基。所以 $G$ 可平行化，因而可定向。
:::

::: proof
对于固定的$v \in T_eG$，在$(g, e)$处沿方向$(0, v)$的$m$的微分是$d(L_g)_e v$，因为$m(g, \cdot) = L_g$。所以$E_k(g) = dm\big( (g, 0), (e, v_k) \big)$，其中$dm \colon TG \times TG \to TG$是$m$的全局微分（@prop:tgt-global-differential）。映射$g \mapsto \big( (g, 0), (e, v_k) \big)$是光滑的，因此$E_k$是光滑的。在每一个$g$处，向量$E_k(g)$是基底在同构映射$d(L_g)_e$作用下的像。所以$E_1, \dots, E_n$是一个全局框架，$TG$由@thm:vbd-frame-trivial可知是平凡的，而$E_1, \dots, E_n$的对偶余框架$\theta^1, \dots, \theta^n$给出了体积形式$\theta^1 \wedge \dots \wedge \theta^n$，所以$G$是定向的，依据@thm:stk-volume-form-orientable。
:::

在$S^3$上，关于$v_1 = i$、$v_2 = j$、$v_3 = k$，框架是$qi$、$qj$、$qk$。框架$iq$、$jq$、$kq$来自@prop:vbd-ts3-trivial的右平移，方式相同。在像$T^n$这样的交换群中，两个框架一致。

::: check chk:lgp-lie-groups
1. 证明矩阵群$\begin{pmatrix} 1 & x & z \\ 0 & 1 & y \\ 0 & 0 & 1 \end{pmatrix}$，在条件$(x, y, z) \in \mathbb{R}^3$下，构成一个李群，并在坐标$(x, y, z)$中求出乘积与逆运算。
2. 计算$(1 + i)(1 + j)$和$(1 + j)(1 + i)$在$\mathbb{H}$中的值，并检验$|pq| = |p||q|$对它们是否成立。
3. 求乘法群$\mathbb{R}_{>0} \times \mathbb{R}_{>0}$中，在$(1, 1)$处以$\partial/\partial x$、$\partial/\partial y$为基的@prop:lgp-orientable的框架$E_1$、$E_2$。
:::
