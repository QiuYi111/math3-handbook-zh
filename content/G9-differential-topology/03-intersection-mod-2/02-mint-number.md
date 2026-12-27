---
title: 这个数
---

我们计算横截映射的点数，并证明奇偶性只依赖于映射的同伦类。本章中的流形都是光滑的。没有写“带边界”的流形没有边界。空集在每个维数上都是流形。

## 定义

::: definition def:mint-intersection-number (交点数模 2) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$X$和$N$是无边流形，其中$X$紧。设$Z \subseteq N$是无边子流形，并且是$N$的闭子集，且设$\dim X + \dim Z = \dim N$。设$f \colon X \to N$连续。选取一个光滑映射$g$，它与$f$同伦，并且横截于$Z$。定义$f$与$Z$的**模 2 相交数**为数$I_2(f, Z) \in \{0, 1\}$，满足
$$ I_2(f, Z) \equiv \# g^{-1}(Z) \pmod 2 . $$ {#eq:mint-number}
对于满足$\dim S + \dim Z = \dim N$的紧致子流形$S \subseteq N$及其包含映射$i$，我们记作$S \cdot Z = I_2(i, Z)$。
:::

*这样的$g$存在，且该数是有限的。* 由@thm:trnv-whitney-approximation，$f$同伦于一个光滑映射；由@thm:trnv-homotopy，这个光滑映射又同伦于一个横截映射$g$。由@thm:trnv-preimage-boundary，集合$g^{-1}(Z)$是维数为$\dim X - \operatorname{codim} Z = 0$的流形，而且是紧致的。维数为$0$的紧致流形是有限集。奇偶性不依赖于$g$，这一点见下面的@thm:mint-homotopy。

*直接用$f$计数。*设$f$在$f^{-1}(Z)$附近光滑，并且在那里横截于$Z$。那么$I_2(f, Z) \equiv \# f^{-1}(Z)$。为了说明这一点，选取$f^{-1}(Z)$的一个闭邻域$A$，使得$f$在$A$附近光滑。紧集$f(X \setminus \operatorname{int} A)$与闭集$Z$不相交，因此它与$Z$有正距离。由@thm:trnv-whitney-approximation，$f$同伦于一个光滑映射，该映射在$A$上等于$f$，并且与$f$的差小于这个距离。它在$Z$上的原像与$f$的原像相同。特别地，如果$f(X)$与$Z$不相交，那么这个数为$0$。

*小情形。*如果$X$或$Z$为空，这个数是$0$。如果$\dim X = 0$，那么$X$是有限集，且$Z$的维数是$N$。所以$Z$既开又闭，是$N$的若干连通分支的并。任何映射都与它横截，且$I_2(f, Z)$是$X$在这些分支中的点数之奇偶性。如果$\dim Z = 0$，那么$Z$是由孤立点构成的闭集，而@sec:mint-degree讨论一个点的情形。

## 同伦的映射

::: theorem thm:mint-homotopy (这个数是一个同伦不变量) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$X$、$N$和$Z$如@def:mint-intersection-number所述。

1. 若$g_0, g_1 \colon X \to N$光滑、同伦且与$Z$横截，则$\# g_0^{-1}(Z) \equiv \# g_1^{-1}(Z) \pmod 2$。
2. 所以$I_2(f, Z)$是良定义的，并且同伦的连续映射有相同的数值。
:::

::: proof
1. 由@cor:trnv-smooth-homotopy可知，存在一个光滑映射$G \colon X \times \mathbb{R} \to N$，使得当$t \leq 0$时$G(x, t) = g_0(x)$，当$t \geq 1$时$G(x, t) = g_1(x)$。令$W = X \times [0, 1]$。因为$X$没有边界，所以$W$没有角点。它是一个紧流形，其边界由两个副本$X \times \{0\}$和$X \times \{1\}$组成。在这两个副本上，$G$分别是$g_0$和$g_1$，因此$\partial (G|_W) \pitchfork Z$。由@cor:trnv-fixed-boundary可知，存在一个光滑的$H \colon W \to N$，使得$H \pitchfork Z$且在$\partial W$附近有$H = G$。

由@thm:trnv-preimage-boundary可知，集合$L = H^{-1}(Z)$是一个有边界的紧流形。它的维数是$\dim X + 1 - \operatorname{codim} Z = 1$。它的边界是$L \cap \partial W$，由$g_0^{-1}(Z) \times \{0\}$和$g_1^{-1}(Z) \times \{1\}$组成。由@prop:pou-one-manifolds可知，维数为$1$的紧流形有偶数个边界点。所以$\# g_0^{-1}(Z) + \# g_1^{-1}(Z)$是偶数。

2. 定义中允许用于$f$的两个映射$g_0$和$g_1$都同伦于$f$，所以它们彼此同伦。由第1部分，它们给出相同的奇偶性。如果$f$和$f'$同伦，那么$f$的一个映射$g$也是$f'$的一个映射。
:::

@fig:mint-homotopy展示证明中的曲线。一条弧可能连接同一个映射上的两个点。那么这两个交叉点可以在同伦中抵消。

::: figure fig:mint-homotopy {fig=g9-mint-homotopy width=0.9}
集合$L = H^{-1}(Z)$⊂$X \times [0, 1]$，其中圆（打成一条线段、两端粘合）为$X$。映射$g_0$在$Z$上有五个原像，而$g_1$有三个。三条弧从一侧通到另一侧，一条弧回到它所在的一侧，其中一个连通分支是一个圆。这些弧把八个端点两两配对。
:::

::: pitfall pit:mint-hypotheses (点可以逃离)
两种紧致性都需要。

*$X$不是紧集。*令$X = N = \mathbb{R}$，$Z = \{0\}$。映射$x \mapsto x$和$x \mapsto e^x$都与$Z$横截，且由$(1 - t)x + te^x$它们同伦。第一个在$Z$上有一个原像，第二个没有。对$0 < t < 1$，方程$(1 - t)x + te^x = 0$有一个解；当$t \to 1$时，它趋于$-\infty$。

$Z$不是封闭的。令$Z = (0, \infty) \times \{0\}$在$N = \mathbb{R}^2$中，且令$X$是以$(c, 0)$为圆心、半径为$1$的圆。当$c = 0$时，它仅与$Z$相交于$(1, 0)$。当$c = -2$时，它不与$Z$相交。当$c$接近$-1$时，交叉点趋近于点$(0, 0)$，而该点不在$Z$中。
:::

::: lemma lem:mint-constant (映射到一个点) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$X$、$N$和$Z$如@def:mint-intersection-number所述，设$\dim X \geq 1$，且设$f$同伦于常值映射。则$I_2(f, Z) = 0$。
:::

::: proof
令$f$同伦于取值$p$的常值映射。$Z$的余维数是$\dim X \geq 1$，所以$Z$不包含$N$的任何非空开集。因此$p$的每个连通邻域都包含一点$q \notin Z$。从$p$到$q$的一条路是从一个常值映射到另一个常值映射的同伦。取值为$q$的常值映射与$Z$横截，且它在$Z$上没有原像。
:::

## 环面上的直线曲线

::: example ex:mint-torus (六个数)
令$Z_{(c,d)}$是直线（过$\mathbf{0}$和$(c, d)$）在$T^2 = \mathbb{R}^2/\mathbb{Z}^2$中的像，其中整数$c$和$d$没有大于$1$的公因子。它是一个圆，且当$0 \leq s < 1$时，$s \mapsto s(c, d)$恰好绕它一圈。令$f \colon S^1 \to T^2$是类$(a, b)$的一个环。它同伦于$t \mapsto t(a, b)$，同伦由平面中的直线段给出。

如果$\det \begin{pmatrix} a & c \\ b & d \end{pmatrix} = ad - bc \neq 0$，那么直线环与$Z_{(c,d)}$横截。$Z_{(c, d)}$上的点是满足$s$和$t$属于$[0, 1)$的方程$t(a, b) - s(c, d) \in \mathbb{Z}^2$的解。令$A$是以$(a, b)$和$-(c, d)$为列的矩阵。这些解是$A^{-1}\mathbb{Z}^2/\mathbb{Z}^2$的元素，此群同构于$\mathbb{Z}^2 / A\mathbb{Z}^2$。此群有$|\det A|$个元素。如果$ad - bc = 0$，则直线环的一个平移避开$Z_{(c, d)}$。所以总有
$$ I_2(f, Z_{(c, d)}) \equiv ad - bc \pmod 2 . $$ {#eq:mint-torus}
对于四个类$(1, 0)$、$(0, 1)$、$(1, 1)$和$(2, 1)$，这给出六个数值。

| 类 | $\lvert ad - bc \rvert$ | $I_2$ |
| --- | --- | --- |
| $(1, 0)$ 和 $(0, 1)$ | 1 | 1 |
| $(1, 0)$ 和 $(1, 1)$ | 1 | 1 |
| $(1, 0)$ 和 $(2, 1)$ | 1 | 1 |
| $(0, 1)$ 和 $(1, 1)$ | 1 | 1 |
| $(0, 1)$ 和 $(2, 1)$ | 2 | 0 |
| $(1, 1)$ 和 $(2, 1)$ | 1 | 1 |

一对类的数值只依赖于类模$2$，并且$(2, 1) \equiv (0, 1)$。@sec:mint-computing的程序计算直线环的交叉数，得到同样的六个数值。对于弯曲的环，它得到同样的奇偶性。
:::

在例子中，两条曲线的地位可以交换。这是一般事实，其证明也给出两个映射的数值。

::: proposition prop:mint-symmetry (两个映射) {lean="none: Mathlib has no transversality of maps to a submanifold"}
令$X$和$Y$是紧的，$N$是无边界的流形，且$\dim X + \dim Y = \dim N$。令$\Delta \subset N \times N$为对角线。对于连续映射$f \colon X \to N$和$g \colon Y \to N$，令
$$ I_2(f, g) = I_2(f \times g, \Delta) , \qquad (f \times g)(x, y) = (f(x), g(y)) . $$ {#eq:mint-two-maps}

1. $I_2(f, g) = I_2(g, f)$，这个数值仅取决于$f$和$g$的同伦类。
2. 如果$g$是紧致子流形$Z$的包含关系，则$I_2(f, g) = I_2(f, Z)$。因此，对于紧致子流形$S$和$Z$，有$S \cdot Z = Z \cdot S$。
:::

::: proof
维数吻合，因为$\Delta$的维数是$\dim N$，并且它是闭的。对于第1部分，交换两个因子：$N \times N$中的映射$(p, q) \mapsto (q, p)$把$\Delta$映到自身。$f$和$g$的同伦给出$f \times g$的同伦。

对于第2部分，由同伦，令$f$光滑且与$Z$横截。满足$(x, z)$和$f(x) = z$的点对应于$x \in f^{-1}(Z)$中的点。在这样的点处，令$V = T_zN$，$A = df_x(T_xX)$，$B = T_zZ$。$(u, w) \in V \times V$是一对$(a, b) \in A \times B$和一对$(v, v)$之和，当且仅当$u - w = a - b$。所以$f \times g$在$(x, z)$处与$\Delta$横截，当且仅当$A + B = V$，而这成立。因此两个数计算的是同一批点。
:::

::: proposition prop:mint-torus-loops (环面上的两个环) {lean="none: Mathlib has no transversality of maps to a submanifold"}
令$f$和$g$是$T^2$上类为$(a, b)$和$(c, d)$的环，其中$a, b, c, d$为任意整数。则$I_2(f, g) \equiv ad - bc \pmod 2$。
:::

::: proof
通过同伦，令$f(t) = t(a, b)$和$g(s) = s(c, d)$。如果$ad - bc \neq 0$，那么满足$f(t) = g(s)$的对$(t, s)$构成群@ex:mint-torus，对所有这样的整数，它有$|ad - bc|$个元素。向量$(a, b)$和$(c, d)$张成平面，所以$f \times g$在每一对处都与$\Delta$横截，如上一个证明中那样。

如果$ad - bc = 0$，则两个向量都是某个整数向量$\mathbf{e} \neq \mathbf{0}$的倍数。取$\mathbf{p} \in \mathbb{R}^2$使$\det(\mathbf{e}, \mathbf{p}) = \frac12$。在$\mathbb{Z}^2 + \mathbb{R}\mathbf{e}$上，函数$\det(\mathbf{e}, \cdot)$只取整数值，所以这个集合不包含$\mathbf{p}$。因此平移$f + \mathbf{p}$同伦于$f$，且不与$g$相交，此数为$0$。
:::

## 可延拓的映射

::: theorem thm:mint-boundary (可延拓的映射) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$W$为带边界的紧致流形，$X = \partial W$为其边界；设$N$为无边界的流形，$Z \subseteq N$为无边界的子流形，且是闭集，满足$\dim X + \dim Z = \dim N$。若$f \colon X \to N$可延拓为连续映射$F \colon W \to N$，则$I_2(f, Z) = 0$。
:::

::: proof
由@thm:trnv-whitney-approximation，$F$同伦于一个光滑映射；由@thm:trnv-homotopy，这个映射同伦于一个光滑的$H \colon W \to N$，且$H \pitchfork Z$，$\partial H \pitchfork Z$。限制$\partial H$同伦于$f$，所以$I_2(f, Z) \equiv \# (\partial H)^{-1}(Z)$。由@thm:trnv-preimage-boundary，$H^{-1}(Z)$是维数为$1$的紧流形，其边界为$(\partial H)^{-1}(Z)$。所以由@prop:pou-one-manifolds，此数是偶数。
:::

@fig:mint-boundary给出了边界由三个圆组成的曲面$W$的情形下的定理。对一个圆的数可以是奇数。三个数之和是偶数。

::: figure fig:mint-boundary {fig=g9-mint-boundary width=0.75}
一个带两个孔的圆盘$W$，以及其中$H^{-1}(Z)$的弧。外圆有三个端点，左孔一个，右孔两个。这些弧把六个端点两两配对。
:::

::: example ex:mint-plane-curves (平面上的曲线)
设$f \colon S^1 \to \mathbb{R}^2$为一条闭曲线，可以自相交，设$Z \subset \mathbb{R}^2$为ℝ²中的闭子集，并且是维数为$1$的子流形，例如一个圆或一条直线。公式$F(r\mathbf{u}) = r f(\mathbf{u})$把$f$延拓到圆盘$D^2$，因此$I_2(f, Z) = 0$成立。线段$r f(\mathbf{u})$是@sec:mint-opening在$\mathbf{o} = \mathbf{0}$处的三角形。两条自相交的闭曲线$f$与$g$也有$I_2(f, g) = 0$。因为$f$同伦于一个常值映射，其取值在紧集$g(S^1)$之外。对这个映射$f \times g$避开$\Delta$，@prop:mint-symmetry的第一部分给出该结论。同样，位于$\mathbb{R}^3$中的闭曲线与闭曲面的交点数目为偶数，若它们横截相交。
:::

::: check chk:mint-number
1. 计算类$(3, 5)$在带有$Z_{(1, 2)}$的环面上的交数模2。直线环有多少个交点？
2. 设$f \colon S^1 \to S^1 \times \mathbb{R}$为$f(\mathbf{u}) = (\mathbf{u}, 0)$，并设$Z = \{\mathbf{p}\} \times \mathbb{R}$。求$I_2(f, Z)$。$f$能延拓到圆盘上吗？
3. 在证明@thm:mint-homotopy时，为什么我们要在整个$\partial W$上运用$H = G$，而不只在它的附近（以距离的意义）运用？
:::
