---
title: 半直积
---

群$S_3$有正规子群$N = A_3 = \langle (1\ 2\ 3) \rangle$和子群$H = \langle (1\ 2) \rangle$。它们只在$\{e\}$处相交，且$NH = S_3$，但$H$不是正规子群，所以$S_3$不是它们的直积。不过，$S_3$中的每个元素仍能以唯一一种方式写成乘积$nh$，而且这样的乘积可以相乘。把$h_1$移到$n_2$的右边：
$$ (n_1 h_1)(n_2 h_2) = n_1 (h_1 n_2 h_1^{-1}) \, h_1 h_2 . $$ {#eq:sdp-move}
这里$N$是正规子群，所以$h_1 n_2 h_1^{-1}$属于$N$。因此，只要知道$N$、$H$以及$H$通过共轭对$N$的作用，乘积就确定了。在$S_3$中，对换会把3-循环反过来：$(1\ 2)(1\ 2\ 3)(1\ 2)^{-1} = (1\ 3\ 2)$。这就是@fig:sdp-opening右图中反过来的外三角形。本节从任意这样的作用出发构造乘积。

## 补

::: definition def:sdp-complement (补子群)
设$N$是群$G$的正规子群。$N$的一个**补子群**是$G$的子群$H$，满足$N \cap H = \{e\}$且$NH = G$。
:::

如果$H$是$N$的补子群，那么$G$中的每个元素都能以唯一一种方式写成乘积$nh$，其中$n \in N$、$h \in H$。如果$n_1 h_1 = n_2 h_2$，那么$n_2^{-1} n_1 = h_2 h_1^{-1}$属于$N \cap H = \{e\}$。把陪集$nhN = hN$映到$h$的映射$G/N \to H$是良定义的，并且是同构。所以补子群是$G/N$在$G$中的一份副本。

对每个$h \in H$，用$h$作共轭（@def:hom-conjugation）会把$N$映到$N$，因为$N$正规。这个共轭的限制
$$ \varphi_h \colon N \to N, \qquad \varphi_h(n) = h n h^{-1} $$
是$N$的自同构。又因为$\varphi_{h_1 h_2} = \varphi_{h_1} \circ \varphi_{h_2}$，所以$h \mapsto \varphi_h$是从$H$到$\operatorname{Aut}(N)$的同态。有了这个记号，@eq:sdp-move可写成$(n_1 h_1)(n_2 h_2) = n_1 \varphi_{h_1}(n_2) \, h_1 h_2$。

## 构造

现在我们从两个群和一个同态出发，构造出一个群。

::: definition def:sdp-semidirect (半直积)
设$N$和$H$是群，$\varphi \colon H \to \operatorname{Aut}(N)$，$h \mapsto \varphi_h$是一个同态。**半直积**$N \rtimes_\varphi H$是集合$N \times H$，其乘法为
$$ (n_1, h_1)(n_2, h_2) = (n_1 \varphi_{h_1}(n_2), \ h_1 h_2) . $$ {#eq:sdp-semidirect}
:::

如果每个$\varphi_h$都是恒等映射，那么@eq:sdp-semidirect就是@def:sdp-direct-product的直积，并且$N \rtimes_\varphi H = N \times H$。符号$\rtimes$把$\times$接到$N \trianglelefteq G$的三角形上，三角形上的点位于正规因子$N$的一侧。当$\varphi$在上下文中明确时，我们写作$N \rtimes H$。

::: theorem thm:sdp-semidirect-group (半直积是一个群)
设 $G = N \rtimes_\varphi H$。则
1. $G$是一个群，单位元为$(e, e)$和$(n, h)^{-1} = (\varphi_{h^{-1}}(n^{-1}), h^{-1})$；
2. $\hat N = \{(n, e)\}$是正规子群，同构于$N$；$\hat H = \{(e, h)\}$是子群，同构于$H$，并且是$\hat N$的补子群；
3. 用$(e, h)$作共轭作用在$\hat N$上的作用是$\varphi_h$：$(e, h)(n, e)(e, h)^{-1} = (\varphi_h(n), e)$。
:::

::: proof
为验证结合律，用两种方式乘三个元素：
$$ \big((n_1, h_1)(n_2, h_2)\big)(n_3, h_3) = (n_1 \varphi_{h_1}(n_2) \varphi_{h_1 h_2}(n_3), \ h_1 h_2 h_3) , $$
$$ (n_1, h_1)\big((n_2, h_2)(n_3, h_3)\big) = (n_1 \varphi_{h_1}(n_2 \varphi_{h_2}(n_3)), \ h_1 h_2 h_3) . $$
因为$\varphi_{h_1}$是同态，所以$\varphi_{h_1}(n_2 \varphi_{h_2}(n_3)) = \varphi_{h_1}(n_2) \varphi_{h_1}(\varphi_{h_2}(n_3))$。因为$\varphi$是同态，所以$\varphi_{h_1} \circ \varphi_{h_2} = \varphi_{h_1 h_2}$。因此两个结果一致。元素$(e, e)$是单位元，因为$\varphi_e$是恒等映射且$\varphi_h(e) = e$。对于逆元，
$$ (n, h)(\varphi_{h^{-1}}(n^{-1}), h^{-1}) = (n \varphi_h(\varphi_{h^{-1}}(n^{-1})), e) = (n n^{-1}, e) = (e, e) , $$
同时，在乘法满足结合律且有单位元的集合中，只要每个元素都有右逆，右逆就是双边逆。

映射$(n, h) \mapsto h$是$G$到$H$的同态，并且由@eq:sdp-semidirect的第二处可知它是满射。它的核是$\hat N$，因此$\hat N$是正规子群。在$\hat N$上乘积是$(n_1, e)(n_2, e) = (n_1 n_2, e)$，在$\hat H$上是$(e, h_1)(e, h_2) = (e, h_1 h_2)$。所以这些是分别同构于$N$和$H$的子群。它们的交集是$(e, e)$，且$(n, e)(e, h) = (n, h)$，因此$\hat N \hat H = G$。最后，
$$ (e, h)(n, e) = (\varphi_h(n), h) = (\varphi_h(n), e)(e, h) , $$
这就是第三个论断。
:::

这个构造逆推了本节前半部分的分析。

::: theorem thm:sdp-internal-semidirect (有补子群的群)
设$N$是$G$的正规子群，并有补子群$H$，又设$\varphi_h(n) = h n h^{-1}$。那么映射$N \rtimes_\varphi H \to G$，$(n, h) \mapsto nh$，是同构。
:::

::: proof
由唯一分解$g = nh$可知，这个映射是双射。由@eq:sdp-move可知它是同态：乘积$(n_1, h_1)(n_2, h_2) = (n_1 \varphi_{h_1}(n_2), h_1 h_2)$映射到$n_1 h_1 n_2 h_1^{-1} h_1 h_2 = (n_1 h_1)(n_2 h_2)$。
:::

一个具有正规子群$N$和补子群$H$的群，其同构类由$N$、$H$以及$H$对$N$的作用所决定。直积的情况是当每个$\varphi_h$都是单位元时，即$H$也是正规子群（@exr:sdp-projection）。

## 在半直积中计算

程序可以利用$N$和$H$的乘法表，以及自同构$\varphi_h$的表，在$N \rtimes_\varphi H$中进行乘法运算。

::: algorithm alg:sdp-multiply (半直积中的乘法)
输入：$N$和$H$的凯莱表，一张给出$\Phi[h][n] = \varphi_h(n)$的表$\Phi$，以及两个数对$(n_1, h_1)$和$(n_2, h_2)$。输出：它们的乘积。

1. 查表得$m = \Phi[h_1][n_2]$，即像$\varphi_{h_1}(n_2)$。
2. 返回$(n_1 m, \ h_1 h_2)$，其中两个乘积都从表中查得。
:::

```go file=examples/A3/products/products.go region=multiply
n := s.N[x.N][s.Phi[x.H][y.N]] // n1 phi_h1(n2)
h := s.H[x.H][y.H]             // h1 h2
return Pair{n, h}
```

包`products`在构建群之前，会先检查表$\Phi$是否为自同构作用。例如，$h \mapsto \mu_{2^h}$，即乘以$2^h$，不是$\mathbb{Z}/2$在$\mathbb{Z}/7$上的作用，因为$\mu_2 \circ \mu_2 = \mu_4$不是单位元。这些检验对$n \leq 10$构建$\mathbb{Z}/n \rtimes \mathbb{Z}/2$，并与二面体群比较，如下一个结果所示。

## 例子

::: proposition prop:sdp-dihedral (二面体群)
设$n \geq 3$，$\mathbb{Z}/2 = \{0, 1\}$通过$\varphi_1(x) = -x$作用于$\mathbb{Z}/n$。则$D_n \cong \mathbb{Z}/n \rtimes_\varphi \mathbb{Z}/2$。
:::

::: proof
在$D_n$中，转动子群$N = \langle r \rangle$的指数为2，因此由@prop:hom-index-two可知它是正规子群。子群$H = \{e, s\}$与它交于$\{e\}$，因为$s$不是转动，且$|N| \cdot |H| = 2n$。所以$H$是$N$的补子群。由@prop:grp-dihedral-relations得$s r^k s^{-1} = r^{-k}$。在同构$\mathbb{Z}/n \to N$，$k \mapsto r^k$下，用$s$共轭变为$k \mapsto -k$。现在应用@thm:sdp-internal-semidirect。
:::

@fig:sdp-dihedral-twist展示了三角形的情形。反射$s$就像一面镜子，在镜子里，逆时针转动会变成顺时针转动。

::: figure fig:sdp-dihedral-twist {fig=a3-sdp-dihedral-twist width=0.9}
左：$r$使三角形的顶点逆时针移动，$p_1 \to p_2 \to p_3$。右：用虚线中的反射$s$共轭后，它使顶点顺时针移动，$p_1 \to p_3 \to p_2$。所以$s r s^{-1} = r^{-1}$，且$\mathbb{Z}/2$通过$x \mapsto -x$作用于$\mathbb{Z}/3$。
:::

::: example ex:sdp-examples (半直积)
1. *对称群。* 对于$n \geq 2$，$A_n$是$S_n$的正规子群（@def:alt-alternating-group），而$\langle (1\ 2) \rangle$是补子群，因为$(1\ 2)$是奇置换。所以$S_n \cong A_n \rtimes \mathbb{Z}/2$，其中$\mathbb{Z}/2$用$(1\ 2)$共轭作用于$A_n$。对于$n = 3$，这又是$D_3$。
2. *$\mathbb{Z}/p$的仿射群。* 设$p$为素数。满足$a \in U(p)$和$b \in \mathbb{Z}/p$的$\mathbb{Z}/p$上的映射$f_{a,b}(x) = ax + b$在复合下构成一个群：
$$ f_{a_1, b_1} \circ f_{a_2, b_2} = f_{a_1 a_2, \ a_1 b_2 + b_1} . $$
将$f_{a,b}$表示为数对$(b, a)$。则该规则读作$(b_1, a_1)(b_2, a_2) = (b_1 + a_1 b_2, a_1 a_2)$，即@eq:sdp-semidirect对$\mathbb{Z}/p \rtimes U(p)$进行$\varphi_a = \mu_a$，乘以$a$。翻译结果$f_{1,b}$构成正常因子，映射$f_{a,0}$构成补余部分。该群的阶为$p(p-1)$。@fig:sdp-affine-line展示了其20个元素中的三个，对应于$p = 5$。
3. *平面的等距变换。* 设$E$是$\mathbb{R}^2$上映射$x \mapsto Ax + b$的集合，其中$A$是正交矩阵（@def:orthogonal-matrix），且$b \in \mathbb{R}^2$。它们保持距离。复合给出
$$ A_1(A_2 x + b_2) + b_1 = A_1 A_2 x + (A_1 b_2 + b_1) , $$
与仿射群中的模式相同。所以 $E \cong \mathbb{R}^2 \rtimes \mathrm{O}(2)$，其中 $\mathrm{O}(2)$作用于平移群 $\mathbb{R}^2$由 $\varphi_A(b) = Ab$实现。平移构成正规因子。用 $b$与 $x \mapsto Ax$共轭平移得到平移由 $Ab$给出。@fig:sdp-plane-isometries展示了一个元素。体积 G2 证明，保持距离的平面映射都具有这种形式。
:::

::: figure fig:sdp-affine-line {fig=a3-sdp-affine-line width=0.95}
$\mathbb{Z}/5$的仿射群中的三个元素，箭头从$x$指向它的像。平移$x \mapsto x + 1$是一个5-循环。乘以$x \mapsto 2x$固定0，在其余元素上是一个4-循环。映射$x \mapsto 2x + 1$固定4，并按4-循环$(0\ 1\ 3\ 2)$移动其余元素。
:::

::: figure fig:sdp-plane-isometries {fig=a3-sdp-plane-isometries width=0.65}
等距变换$x \mapsto Ax + b$，其中$A$是四分之一转动，$b = (3, 1)$。旗形$x$先绕原点转动（虚线），再被$b$平移。
:::

::: check chk:sdp-semidirect
1. 在$\mathbb{Z}/7 \rtimes \mathbb{Z}/3$中，设$\varphi_1 = \mu_2$，计算$(1, 1)(3, 1)$和$(3, 1)(1, 1)$。
2. 在$\mathbb{Z}/5$的仿射群中，求$x \mapsto 2x + 1$的逆。
3. 对于哪个$a \in U(9)$，$h \mapsto \mu_{a^h}$是$\mathbb{Z}/3$作用于$\mathbb{Z}/9$的？
:::
