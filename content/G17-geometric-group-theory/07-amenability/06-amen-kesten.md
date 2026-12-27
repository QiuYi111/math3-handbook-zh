---
title: 凯斯特恩准则
---

等周常数是所有有限集合的下确界。现在我们用一个算子来获得同样的信息。如@sec:grow-harmonic中那样，设$\ell^2(G)$为函数$f \colon G \to \mathbb{C}$的希尔伯特空间，其中$\sum |f(x)|^2 < \infty$，并设
$$ (Af)(x) = \frac{1}{|S|} \sum_{s \in S} f(xs) . $$ {#eq:amen-average}
所以$A$用邻域内的平均值替代$x$处的值。$A$是自伴算子，因为$S$是对称的，且$\|A\| \leq 1$因为$A$是若干酉算子的平均。它与$1$的范数相差多远？根据@prop:sptr-numerical-norm，它是所有满足$\|f\| = 1$的$f$上$|\langle Af, f \rangle|$的上确界，且由连续性可知，具有有限支撑的$f$已足够。

对于有限非空集合$F$，令$f = |F|^{-1/2} \, 1_F$，则$\|f\| = 1$。于是$\langle Af, f \rangle$是$\frac{1}{|S| \, |F|}$乘以满足$x \in F$且$xs \in F$的数对$(x, s)$的个数。满足$x \in F$的数对有$|S| \, |F|$个，由@eq:amen-count，其中$|\partial F|$个满足$xs \notin F$。所以
$$ 1 - \langle Af, f \rangle = \frac{|\partial F|}{|S| \, |F|} . $$ {#eq:amen-indicator}
这是一个精确的等式。来自$1 \in S$的回路以及阶为$2$的元素在两边都被正确计数。它暗示了字母
$$ \kappa = \frac{h(G, S)}{|S|} , \qquad 0 \leq \kappa \leq 1 . $$

::: theorem thm:amen-cheeger (边界与范数)
对每个有限生成群$G$和每个有限的对称生成集$S$
$$ \frac{\kappa^2}{2} \leq 1 - \sqrt{1 - \kappa^2} \leq 1 - \|A\| \leq \kappa . $$ {#eq:amen-cheeger}
:::

上界说明，边界较小的集合会使函数$A$几乎不变。对于下界，我们必须从函数中找出一个集合。如同第7.3节一样，我们取等值集。

::: proof
*上界。* 对每个有限非空$F$，由@eq:amen-indicator得$\|A\| \geq 1 - |\partial F| / (|S| \, |F|)$。取该商式在$F$上的下确界。

*下界。* 设$f$有有限支撑且$\|f\| = 1$。由于$|\langle Af, f \rangle| \leq \langle A|f|, |f| \rangle$，我们可以假设$f \geq 0$。令$\theta = \langle Af, f \rangle \geq 0$，并考虑和式
$$ I = \sum_{x \in G} \sum_{s \in S} |f(xs)^2 - f(x)^2| . $$

*和$I$很大。* 对$t > 0$，令$F_t = \{ x : f(x)^2 > t \}$。对一对$(x, s)$，数$|f(xs)^2 - f(x)^2|$是使$x$和$xs$中恰好有一个属于$F_t$的那些$t > 0$的个数。对固定的$t$，这样的对有$2|\partial F_t|$个，因为每条边从两端各被数一次。因此
$$ I = 2 \int_0^\infty |\partial F_t| \, dt \geq 2h \int_0^\infty |F_t| \, dt = 2h \sum_x f(x)^2 = 2h , \qquad h = h(G, S) . $$

*和 $I$ 并不太大。* 我们有 $|f(xs)^2 - f(x)^2| = |f(xs) - f(x)| \cdot (f(xs) + f(x))$。展开平方项，并对每个 $s$ 使用 $\sum_x f(xs)^2 = 1$：
$$ \sum_{x, s} (f(xs) - f(x))^2 = 2|S|(1 - \theta) , \qquad \sum_{x, s} (f(xs) + f(x))^2 = 2|S|(1 + \theta) . $$
由柯西-施瓦茨不等式$I \leq 2|S| \sqrt{(1 - \theta)(1 + \theta)}$。

两个估计联合起来得到$h \leq |S| \sqrt{1 - \theta^2}$，所以$\theta^2 \leq 1 - \kappa^2$。对$f$取上确界得到$\|A\| \leq \sqrt{1 - \kappa^2}$。不等式@eq:amen-cheeger中的第一个成立，因为$(1 - \frac12\kappa^2)^2 \geq 1 - \kappa^2$。
:::

::: theorem thm:amen-kesten (凯斯特恩准则)
设$S$是$G$的一个有限对称生成集，设$A$是作用于$\ell^2(G)$上的平均算子。下列条件等价：

1. $G$是可处理的；
2. $\|A\| = 1$;
3. $1$位于$A$的谱中。

这是**凯斯特伦准则**。
:::

::: proof
由@thm:amen-cheeger可知，$\|A\| = 1$成立当且仅当$\kappa = 0$，即当且仅当$h(G, S) = 0$。若$1 \in \sigma(A)$，则$\|A\| \geq 1$。现在设$h(G, S) = 0$。由@eq:amen-indicator可知，$\langle Af, f \rangle$在单位向量上的上确界至少为$1$，至多为$\|A\| \leq 1$。该上确界属于自伴算符的谱（@thm:sptr-self-adjoint），所以$1 \in \sigma(A)$。
:::

在无限可度量群中，$1$属于谱但不是特征值：除了$0$（@lem:grow-laplacian）之外，没有任何$\ell^2(G)$的函数是调和的。在有限群中，常数函数是特征向量。

## 自由群的范数

::: proposition prop:amen-free-norm ($F_2$的范数)
对于$F_2$及基$a, b$带有$S = \{ a^{\pm 1}, b^{\pm 1} \}$，我们有$\|A\| = \frac{\sqrt3}{2} = 0.8660\dots$
:::

::: proof
*上界。* 这里 $h = 2$ 和 $|S| = 4$，所以 $\kappa = \frac12$。由 @thm:amen-cheeger 得 $\|A\| \leq \sqrt{1 - \frac14} = \frac{\sqrt3}{2}$。

*下界。* 对于$n \geq 1$，设$f_n(x) = 3^{-|x|/2}$在$1 \leq |x| \leq n$处成立，且$f_n(x) = 0$对所有其他$x$成立。长度为$k$的单词共有$4 \cdot 3^{k-1}$个，因此每个$k$从$1$到$n$贡献$\frac43$给$\|f_n\|^2$，并有$\|f_n\|^2 = \frac43 n$。对于$\langle Af_n, f_n \rangle$，我们对长度为$k$与$k + 1$之间的边在$1 \leq k < n$上求和。这样的边共有$4 \cdot 3^k$条，每条边从两端都被看到：
$$ \langle Af_n, f_n \rangle = \frac14 \cdot 2 \sum_{k=1}^{n-1} 4 \cdot 3^k \cdot 3^{-k/2} \cdot 3^{-(k+1)/2} = \frac{2}{\sqrt3}(n - 1) . $$
所以对每个$\|A\| \geq \frac{2}{\sqrt3}(n - 1) \cdot \frac{3}{4n} = \frac{\sqrt3}{2} \big( 1 - \frac1n \big)$，$n$。
:::

自由群表明，一般情况下界$\|A\| \leq \sqrt{1 - \kappa^2}$不能改进。@eq:amen-cheeger中的数为$0.125 \leq 0.1340 \leq 0.1340 \leq 0.5$。

*上界的第二个证明。* 在$F_2$上定义$q(x) = 3^{-|x|/2}$（@fig:amen-radial）。顶点$x \neq 1$有一个较短的邻点和三个较长的邻点，因此
$$ (Aq)(x) = \tfrac14 \big( \sqrt3 + 3 \cdot \tfrac{1}{\sqrt3} \big) q(x) = \tfrac{\sqrt3}{2} \, q(x) . $$
顶点$1$有四个较长的邻点，并且$(Aq)(1) = \frac{1}{\sqrt3} \leq \frac{\sqrt3}{2}$。所以$q$是一个处处为正的函数，且处处有$Aq \leq \frac{\sqrt3}{2} q$。由舒尔判别法（@prop:bop-schur）可得$\|A\| \leq \frac{\sqrt3}{2}$。函数$q$不属于$\ell^2(F_2)$，而函数$f_n$是它的有限截断。

::: figure fig:amen-radial {fig=g17-amen-radial width=0.8}
树上的函数$q(x) = 3^{-|x|/2}$。一个圆盘的面积为$q(x)^2 = 3^{-|x|}$的正比例。同一长度$k \geq 1$的所有词合起来具有$1$处圆盘面积的$\frac43$，所以对所有长度求和是无穷的。
:::

::: check chk:amen-kesten
1. 对一个含两个元素的群，分别取$S = \{ s \}$和$S = \{ 1, s \}$，计算@eq:amen-cheeger中的所有数。第一种情形下，$-1$是否在谱中？
2. 设$F_m$有一个含$m$个元素的基。计算$\kappa$及由定理得出的$\|A\|$的上界。
3. 为什么$1_G$不能作为无限$G$的函数$f$？
:::
