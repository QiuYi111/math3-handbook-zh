---
title: 狄利克雷域
---

Fuchs 群的一个基本块只由距离构造。取一点$p$及其所有像点，给每个像点赋予$H$中距它最近的点。

## 一个点的定义域

设$\Gamma$为 Fuchs 群。若集合$gF$（$g \in \Gamma$）覆盖$H$，且它们的内部两两不相交，则称闭集$F \subset H$为$\Gamma$的*基本域*。

::: definition def:fuch-dirichlet-domain (狄利克雷域)
设点$p \in H$满足$\Gamma_p = \{ 1 \}$。$\Gamma$以$p$为中心的**狄利克雷域**是
$$ D_p = \{ z \in H : d(z, p) \leq d(z, gp) \text{ for all } g \in \Gamma \} . $$
:::

::: lean def:fuch-dirichlet-domain
:::

这样的点$p$是存在的。由@thm:fuch-discrete可知，每个紧集中只有有限个椭圆点。满足$d(z, p) = d(z, q)$（其中$p \neq q$）的点构成$p$与$q$的*垂直平分线*。

::: lemma lem:fuch-bisector (垂直平分线) {lean="none: a bisector is a geodesic, and Mathlib has no geodesics in the upper half-plane"}
$H$中两点$p \neq q$的平分线是一条测地线。满足$d(z, p) \leq d(z, q)$的点$z$的集合是它的一侧，并且是凸的。
:::

::: proof
一个自同构将测地线通过$p$和$q$映射到单位圆，并将它们之间的中点映射到$i$。然后$q = - \bar{p}$，我们可以假设$\operatorname{Re} p > 0$。由@eq:unfm-cosh可知，$d(z, p) \leq d(z, q)$意味着$|z - p| \leq |z + \bar{p}|$，即$\operatorname{Re} z \geq 0$。边界是测地线$\operatorname{Re} z = 0$。在半圆或竖直线段上，$\operatorname{Re} z$是单调的。因此，两端都在$\operatorname{Re} z \geq 0$内的线段保持在其中。
:::

::: theorem thm:fuch-dirichlet (狄利克雷域) {lean="none: the sides of a Dirichlet domain are bisectors, which are geodesics, and Mathlib has no geodesics in the upper half-plane"}
设$\Gamma$为 Fuchs 群，$D = D_p$为一个狄利克雷域。
1. $D$是闭的且凸的。在每个以$p$为中心的闭圆盘中，它由$p$的有限条垂直平分线和点$gp$围成。
2. $D$是$\Gamma$的一个基本域，每一个紧集仅与有限多个集合$gD$相交。
3. $D$是紧致的，当且仅当$H/\Gamma$是紧致的。
:::

::: proof
1. 由@lem:fuch-bisector可知，$D$是闭凸集的交。设$d(z, p) \leq R$。若$d(z, gp) \leq d(z, p)$，则$d(p, gp) \leq 2R$。由@thm:fuch-discrete可知，这仅对有限多个$g$成立。
2. 轨道$\Gamma p$在$H$中没有极限点，因此对每个$z$，存在一个最近点$gp$。于是对所有$h$都有$d(z, gp) \leq d(z, hp)$，所以$g^{-1} z \in D$。因此集合$gD$覆盖$H$。设$z$是$D$和$g \neq 1$的内点。则$d(z, p) < d(z, gp)$，因为在垂直平分线上存在靠近$z$的点，它们更靠近$gp$。若$D$和$gD$的内点满足这个不等式，那么对$gD$作同样的论证可得相反的不等式。若$gD$含有满足$d(z, p) \leq R$的$z$，则$d(z, gp) \leq d(z, p) \leq R$和$d(p, gp) \leq 2R$，因此这样的$g$只有有限多个。
3. $D$映满$H/\Gamma$，因此一个方向是清楚的。若$H/\Gamma$是紧的，则它被有限多个开圆盘$\{ d(z, p) < n \}$的像所覆盖，从而被其中一个半径为$R$的开圆盘所覆盖。对$z \in D$，于是存在$g$使$d(z, gp) < R$，所以$d(z, p) < R$。因此$D$是闭的且有界的。
:::

@fig:fuch-dirichlet显示形状取决于$p$。第10.5节证明面积并不依赖于此。

::: figure fig:fuch-dirichlet {fig=g6-fuch-dirichlet width=0.95}
第10.1节中八边形群在单位圆盘内的狄利克雷域。这些点是中心$p$的像，细曲线是$p$及其最近像点的垂直平分线。(a) $p = 0$给出正八边形。(b) 另一个中心$p$给出边数更多、面积相同的多边形。
:::

## 边与配对

设$g \neq 1$。集合$D \cap gD$位于$p$与$gp$的垂直平分线上，并且是凸的。所以它是空集、一个点或一条测地线段，测地线段可能无限长。在最后一种情形下，它是$D$的一条*边*。若集合$D \cap gD$是一个点，就得到一个顶点；一条边在$H$中的每个端点也给出一个顶点。

若$s = D \cap gD$是一条边，则$g^{-1} s = g^{-1} D \cap D$也是一条边。映射$g_s = g^{-1}$把$s$映到一条边$s'$，且$g_{s'} = g = g_s^{-1}$。可能出现$s' = s$。这时$s$位于$p, gp$和$p, g^{-1} p$的垂直平分线上。因此$gp = g^{-1} p$，且$g^2 = 1$。对$z \in s$，$z$和$gz$的中点在$s$内，并被$g$固定。因此$g$是阶为$2$的椭圆变换，并固定$s$的中点。在这种情况下，我们把这个中点作为角度为$\pi$的顶点加入，且$g_s$交换两半。这样之后，没有边与自身配对。

::: definition def:fuch-side-pairing (边配对) {lean="none: the definition uses the sides of a Dirichlet domain, which are geodesics, and Mathlib has no geodesics in the upper half-plane"}
设$P$为一个测地多边形。$P$的一个**边配对**是给每条边$s$指定一条边$s' \neq s$和$H$的一个自同构$g_s$，满足$g_s(s) = s'$，且$s'' = s$、$g_{s'} = g_s^{-1}$、$P$和$g_s P$位于$s'$的不同两侧。
:::

因此，若狄利克雷域是测地多边形，则它有一个由$\Gamma$的元素给出的边配对。这些元素已经足够。

::: proposition prop:fuch-pairings-generate (配对生成群) {lean="none: the statement uses the side pairings of a Dirichlet domain, which need geodesics that Mathlib does not have"}
设$D$为$\Gamma$的狄利克雷域。对$D$的各边$s$所对应的元素$g_s$生成$\Gamma$。
:::

::: proof
设$\Gamma'$为由这些元素生成的子群。设$N$为至少落在三个集合$gD$中的点所成的集合。若$z \in D \cap gD \cap hD$，其中$1, g, h$互不相同，则$z$在$p, gp$和$p, hp$的垂直平分线上。这是两条测地线，因为$gp$是$p$关于第一条的镜像。它们至多交于一点。由@thm:fuch-dirichlet的第2部分，每个紧集只含有$N$中有限个点。因此$H \setminus N$是连通的。

设$A$为集合$gD$与$g \in \Gamma'$的并集，$B$为其余集合的并集。两者均闭，因为每个紧集仅与这些集合中的有限多个相交，且$A \cup B = H$。假设$B$非空，则$A \setminus N$与$B \setminus N$也非空，且存在一点$z \in A \cap B$在$N$之外。因此，点$z$恰好位于两个集合中，即在$gD$与$g \in \Gamma'$中，也在$hD$与$h \notin \Gamma'$中。以$z$为中心的小圆盘$U$被这两个集合覆盖。这两个集合在$U$内均有内点，因为它们是具有内点的凸集。若$gD \cap hD \cap U$等于$\{ z \}$，则连通集$U \setminus \{ z \}$将是两个不相交的非空闭集的并集。故$gD \cap hD$是一条线段，$D \cap g^{-1} h D$是一条边。于是得$g^{-1} h \in \Gamma'$与$h \in \Gamma'$，矛盾。
:::

## 模群

设$S(z) = - 1/z$，$T(z) = z + 1$。N5 表明，$H$中的每一点在$F = \{ z \in H : |\operatorname{Re} z| \leq \frac{1}{2}, \, |z| \geq 1 \}$（@prop:ell-fundamental-domain）中都有一个像。它没有完全证明$F$不存在具有这一性质的更小部分。我们令$\rho = e^{2 \pi i/3}$。

::: proposition prop:fuch-modular-domain (模区域) {lean="none: Lean proves only that S and T generate the group and that each point has a translate in F; that F is the Dirichlet domain with centre 2i and the elliptic points are missing"}
$F$是$\operatorname{PSL}(2, \mathbb{Z})$以$2i$为中心的狄利克雷域，且$S$和$T$生成$\operatorname{PSL}(2, \mathbb{Z})$。在$F$中，椭圆点是$i$（阶为$2$）以及$\rho$和$\rho + 1$（阶为$3$）。
:::

::: proof
如果$M$固定$2i$，那么由@eq:fuch-imaginary-part得$4c^2 + d^2 = 1$。所以$c = 0$，而$M$是有不动点的平移，所以$M = 1$。$2i$和$2i \pm 1$的平分线是直线$\operatorname{Re} z = \pm \frac{1}{2}$。映射$z \mapsto 1/\bar{z}$保持$m_H$，交换$2i$和$S(2i) = \frac{i}{2}$，并固定单位圆。所以单位圆是它们的平分线。所以$D_{2i} \subset F$。

对于$z \in F$及整数$c, d$，我们有
$$ |cz + d|^2 = c^2 |z|^2 + 2cd \operatorname{Re} z + d^2 \geq c^2 - |cd| + d^2 , $$ {#eq:fuch-modular-estimate}
如果$(c, d) \neq (0, 0)$，它至少是$1$，因为此时$c^2 - |cd| + d^2$是正整数。如果$z$是$F$和$c \neq 0$的内点，则不等式是严格的。假设$D_{2i} \neq F$。那么$F$存在一个不在$D_{2i}$中的内点$z$。某个$M \neq 1$把它移到$D_{2i} \subset F$中。如果$c \neq 0$，那么$\operatorname{Im} Mz < \operatorname{Im} z$。但对$M^{-1}$和$Mz \in F$，@eq:fuch-modular-estimate给出$\operatorname{Im} z \leq \operatorname{Im} Mz$。如果$c = 0$，那么$M$是平移一个整数$b \neq 0$，且$|\operatorname{Re} Mz| > \frac{1}{2}$。两者都不可能。所以$D_{2i} = F$。$F$的每一条边都落在$2i$与$2i \pm 1$、 $S(2i)$之一的平分线上，所以配对为$T^{\pm 1}$和$S$。由@prop:fuch-pairings-generate，它们生成该群。

设$M \neq 1$固定$z \in F$。则$c \neq 0$且$|cz + d| = 1$，所以在@eq:fuch-modular-estimate和$c^2 - |cd| + d^2 = 1$中取等号。因此$|z| = 1$，且$(c, d) = \pm (1, 0)$，或者$\pm (1, \pm 1)$，于是$|\operatorname{Re} z| = \frac{1}{2}$。在第一种情形下$Mz = a - 1/z = a - \bar{z}$，所以$a = 2 \operatorname{Re} z$，而$z$是$i$、$\rho$或$\rho + 1$。在$i$处，只有$\pm (c, d) = (1, 0), (0, 1)$满足$|ci + d| = 1$；在$\rho$处，只有$(1, 0), (0, 1), (1, 1)$。每一对至多属于稳定子的一个元素。所以阶数至多为$2$和$3$。元素$S$和$ST$固定$i$和$\rho$，并具有这些阶数，且$T \rho = \rho + 1$。
:::

@fig:fuch-modular展示了一些像。点$i$是$F$的弧的中点，其中$S$把该弧与自身配对。

::: figure fig:fuch-modular {fig=g6-fuch-modular width=0.95}
模区域$F$（阴影部分）及其在$S$和$T$的短字作用下的像。粗曲线围成$F$。点$2i$是中心，$i$的阶为$2$，$\rho$和$\rho + 1$的阶为$3$。
:::

::: algorithm alg:fuch-reduce (化约到模区域)
输入：一点$z \in H$。

输出：一点$w \in F$和一个矩阵$M \in \operatorname{SL}_2(\mathbb{Z})$，满足$w = Mz$。
1. 设 $w = z$ 和 $M = I$。
2. 设$n$为最接近$\operatorname{Re} w$的整数。将$w$替换为$w - n$，将$M$替换为$T^{-n} M$。
3. 若$|w| \geq 1$，返回$w$和$M$。否则将$w$替换为$- 1/w$，并将$M$替换为$SM$，然后进入第2步。
:::

::: lean alg:fuch-reduce
:::

算法会停止。在第 3 步中，$w$的虚部被除以$|w|^2 < 1$，所以它会增大。它的所有取值都形如$\operatorname{Im} z / |cz + d|^2$，其中$c$、$d$为整数。只有有限多对$(c, d)$满足$|cz + d| \leq 1$。

```go file=examples/G6/fuchsian/fuchsian.go region=reduce
// Reduce moves z into the modular domain F. It returns the image w and the
// matrix [a, b, c, d] with w = (az + b)/(cz + d). The tolerance is for
// rounding errors on the boundary arc of F.
func Reduce(z complex128) (complex128, [4]int) {
    w, m := z, [4]int{1, 0, 0, 1}
    for {
        n := int(math.Round(real(w)))
        w -= complex(float64(n), 0)
        m[0], m[1] = m[0]-n*m[2], m[1]-n*m[3]
        if cmplx.Abs(w) >= 1-1e-12 {
            return w, m
        }
        w = -1 / w
        m = [4]int{-m[2], -m[3], m[0], m[1]}
    }
}
```

对于$z = 0.3 + 0.1i$，第 2 步不起作用，且$|z|^2 = 0.1$。然后$S(z) = - \bar{z}/|z|^2 = - 3 + i$，而$T^3$把它移到$i$（@fig:fuch-reduction）。所以$z$是阶为$2$的椭圆点。

::: figure fig:fuch-reduction {fig=g6-fuch-reduction width=0.9}
$z = 0.3 + 0.1i$的化约。实线箭头是$S$，把$z$移到$-3 + i$。虚线箭头是$T^3$，把这一点移到$F$（阴影部分）边界上的$i$。
:::

::: check chk:fuch-dirichlet
1. 求由$z \mapsto 4z$生成的群的狄利克雷域，中心为$i$。
2. $\operatorname{PSL}(2, \mathbb{Z})$中哪个元素给出$2i$的平分线$|z - 1| = 1$以及$2i$的一个像？它对$F$是必需的吗？
3. 化约$z = \frac{2 + i}{5}$。
:::
