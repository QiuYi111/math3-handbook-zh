---
title: 平坦环面定理
---

一个等距变换有轴，就给出特征一条直线。我们证明：$n$个互相可交换的等距变换给出维数为$n$的平坦空间（@fig:catz-torus）。本节中，$A$是一个同构于$\mathbb{Z}^n$的群，其中$n \geq 1$。

我们只需要@def:qiso-geometric-action中第二个性质的一个弱形式。群在$X$上的作用是恰当的，如果对每个$x \in X$，存在一个球$B = B(x, r)$，其中$r > 0$，使得$gB \cap B \neq \emptyset$只对有限多个$g$成立。几何作用是这种意义下的恰当作用，其限制到子群上的作用也是。

::: theorem thm:catz-flat-torus (平坦环面定理)
设$A \cong \mathbb{Z}^n$通过半单等距变换恰当地作用于完备CAT(0)空间$X$上，并且设$M = \bigcap_{a \in A} \operatorname{Min}(a)$。

1. $M$非空，且与$Y \times E^n$等距，其中$Y$是完备CAT(0)空间。
2. 每个$a \in A$通过$a(y, w) = (y, w + \tau(a))$作用于$M$，其中$\tau \colon A \to \mathbb{R}^n$是单射同态。
3. 像$\tau(A)$是一个格，即$\tau(A) = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_n$，其中$v_1, \dots, v_n$是$\mathbb{R}^n$的一组基。因此，每个$\{y\} \times E^n$对$A$的商是一个$n$维环面。
:::

::: figure fig:catz-torus {fig=g17-catz-torus width=1.0}
(a) 自由群$a, b$的树$T$的一部分，图中画出了$a$和$b$的轴。(b) $T \times \mathbb{R}$的一部分。两条轴上的平面相交于顶点$1$上的直线。(c) 在$a$的轴上的平面中，群$\langle a \rangle \times \mathbb{Z}$作为格$\mathbb{Z}^2$作用。
:::

::: proof
设$a_1, \dots, a_n$是$A$的一组基。我们逐个生成元地构造集合$M_0 = X \supseteq M_1 \supseteq \dots \supseteq M_n$。

*断言.* 集合$M_k = \operatorname{Min}(a_1) \cap \dots \cap \operatorname{Min}(a_k)$非空、闭且凸，并且对所有$a \in A$都有$aM_k = M_k$。存在完备CAT(0)空间$Y_k$、一个数$m \leq k$和等距变换$M_k \cong Y_k \times E^m$，使得每个$a \in A$通过下式作用：
$$ a(y, w) = (a'(y), w + \tau(a)) , $$ {#eq:catz-split}
其中$a'$是$Y_k$上的等距变换，且$\tau(a) \in \mathbb{R}^m$。对于$a = a_1, \dots, a_k$，我们有$a' = \mathrm{id}$。

对于$k = 0$取$Y_0 = X$和$m = 0$。假设该命题对$k < n$成立，令$b = a_{k+1}$。由@lem:catz-invariant可知，$b$在$M_k$上是半单的，且具有相同的平移长度。由@eq:catz-split
$$ d((y, w), b(y, w))^2 = d(y, b'(y))^2 + |\tau(b)|^2 . $$
所以$b'$是$Y_k$上的半单等距变换，且$M_{k+1} = \operatorname{Min}(b) \cap M_k = \operatorname{Min}(b') \times E^m$。等距变换$a'$两两可交换，因为$A$是阿贝尔群。因此它们将$\operatorname{Min}(b')$映到自身。

若$b'$有不动点，设$Y_{k+1} = \operatorname{Min}(b')$，并保持$m$。在此集合上$b'$是恒等变换。若$b'$是双曲型的，则@cor:catz-min给出$\operatorname{Min}(b') = Y_{k+1} \times \mathbb{R}$。其中每个$a'$作为$Y_{k+1}$的等距变换和$\mathbb{R}$的平移，且$b'$仅是$\mathbb{R}$的平移。因此$M_{k+1} = Y_{k+1} \times E^{m+1}$，且@eq:catz-split再次成立。在两种情况下，$a_1, \dots, a_k$仍固定$Y_{k+1}$的每个点。这证明了该命题。

*格的证明.* 现在$M_n \cong Y \times E^m$，其中$m \leq n$，并且对所有$a \in A$有$a(y, w) = (y, w + \tau(a))$，这里有一个同态$\tau \colon A \to \mathbb{R}^m$。取一点$x = (y, 0)$，并取恰当作用的定义中对应于它的数$r$。若$|\tau(a)| \leq r$，则$ax \in aB \cap B$。所以只有有限多个$a \in A$满足$|\tau(a)| \leq r$。特别地，$\tau$的核是有限的。由于$A$无挠，$\tau$是单射。半径为$\frac r2$的球中只含有限多个$L = \tau(A)$的向量，因为其中任意两个向量之差的长至多为$r$。所以每个有界集只含有限多个向量。

选取线性无关的向量$v_1, \dots, v_k \in L$，使$k$尽可能大，并设$L' = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_k$。每个$L$模$L'$的类都含有一个向量$\sum t_i v_i$，其中$0 \leq t_i < 1$，所以$L/L'$是有限的。因此$L \cong \mathbb{Z}^n$与$L' \cong \mathbb{Z}^k$有相同的秩（@thm:fab-structure），且$n = k \leq m \leq n$。所以$m = n$，且$L$张成$\mathbb{R}^n$。于是群$L$的一组基就是$\mathbb{R}^n$的一组基。

*集合$M$。* 我们有$M \subseteq M_n$。反过来，每个$a \neq 1$都沿直线把$M_n$的点移动$|\tau(a)| > 0$。由@prop:catz-axis的第2部分，得$M_n \subseteq \operatorname{Min}(a)$。所以$M_n = M$。
:::

这是**平坦环面定理**。Gromoll 和 Wolf 以及独立的 Lawson 和 Yau 证明了对具有$K \leq 0$的流形的情形。两个假设之所以必要，原因如下：

- *半单。* $\mathbb{Z}$通过$z \mapsto z + n$恰当地作用于$\mathbb{H}^2$，但它不保持任何直线。
- *恰当。* $\mathbb{Z}^2$通过$x \mapsto x + k + l\sqrt2$作用于$E^1$。每个元素都是半单的，但$E^1$中不含平面。

证明中对集合$M_k$的投影用到了$X$的完备性。

::: corollary cor:catz-flat-planes (几何作用中的平直空间)
设群$G$在CAT(0)空间$X$上几何作用。若$G$有子群$A \cong \mathbb{Z}^n$，则$X$含有一个与$E^n$等距的子集，$A$在该子集上的作用有紧商。
:::

::: proof
由@lem:catz-proper，空间$X$是完备的；由@prop:catz-geometric，每个$a \in A$是半单的；并且$A$的作用是恰当的。应用@thm:catz-flat-torus。
:::

::: example ex:catz-screw (螺旋运动)
设$G \cong \mathbb{Z}^2 \rtimes \mathbb{Z}$是$E^3$的运动群，由沿$x$轴和$y$轴平移$1$的平移$a$和$b$以及$t(x, y, z) = (-y, x, z + 1)$生成。它几何作用，但不是作为格作用：$\operatorname{Min}(t)$仅是$z$轴。幂$t^4$是一个平移，而指数为$4$的子群$\langle a, b, t^4 \rangle \cong \mathbb{Z}^3$在$E^3$上作为格作用。
:::

::: example ex:catz-tree-line (自由群乘以 $\mathbb{Z}$)
设$F$是由$a, b$生成的自由群，$T$是其凯莱图的树。$F \times \mathbb{Z}$在$T \times \mathbb{R}$上几何作用。对于$w \in F$，当$w \neq 1$时，群$\langle w \rangle \times \mathbb{Z}$保持平面$c_w \times \mathbb{R}$，其中$c_w$是$w$的轴。商是一个环面，由边长为$\ell(w)$和$1$的矩形粘成。对应$a$和$b$的平面相交于一条直线（@fig:catz-torus）。
:::

::: check chk:catz-torus
1. 证明中在哪里用到了$A$无挠？
2. 为什么$\pi_1(M_g)$与$g \geq 2$的乘积没有同构于$\mathbb{Z}^2$的子群？
3. 设$\mathbb{Z}^n$通过半单等距变换恰当地作用于$E^m$。关于$n$和$m$，你能得出什么结论？
:::
