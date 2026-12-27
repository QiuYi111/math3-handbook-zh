---
title: 答案与解法
---

## 自我检测

::: answer chk:spcc-opening
1. 不能。把$b \mapsto x$、$d \mapsto y$和$a, c \mapsto 1$送到$x, y$上的自由群$F_2$中。三个关系送到$1$，而该字送到$[x, y] \neq 1$。
2. 字母$a, b$生成$\mathbb{Z}^2$。它们可交换，因此子群中的每个元素都形如$a^ib^j$。映射$a \mapsto (1, 0)$、$b \mapsto (0, 1)$、$c, d \mapsto 0$延拓为$A \to \mathbb{Z}^2$，并把$a^ib^j$送到$(i, j)$。字母$a, d$由到@ex:spcc-two-words中的映射$F_2$生成一个秩为$2$的自由群。
:::

::: answer chk:spcc-cubes
1. 一个角的连接包含两个顶点和两条边。它不是一个单纯复形。该空间是一个球面，且不是非正曲率的。
2. 链环是一个正八面体。它有$6$个顶点，每条有向边对应一个顶点。两个顶点不相反对时就相连，由此得到$12$条边。共有$8$个三角形，每个立方体对应一个三角形。
:::

::: answer chk:spcc-hyperplanes
1. 它们是$x = k + \frac12$和$y = k + \frac12$这两条线，以及$k \in \mathbb{Z}$。第一类的三条线和第二类的两条线将$(0, 0)$与$(3, -2)$分开。一条最短边路径包含$5$条边。
2. 正方形的第一条边与第三条边相对，沿边界的定向相反。因此$a$与$\bar a$平行，与$a$对偶的超平面只有一侧，即带状区域的中圈。第二条边与第四条边给出与$b$和$c$对偶的超平面，它有两侧，是一条线段。
:::

::: answer chk:spcc-raag
1. 第一个和第三个是约化的。在$a\,c\,a^{-1}$中，字母$a$和$c$不相连。在$a\,d\,b\,a^{-1}$中，位于$a$和$a^{-1}$之间的字母$d$不与$a$相连。在第二个字中，$b$与$a$和$c$相连，所以它是$a\,c$。
2. 团在$1$、$4$、$4$、$1$种情况下分别有$0$、$1$、$2$、$3$个顶点。所以$\chi(S_\Gamma) = 1 - 4 + 4 - 1 = 0$。最大的$m$是$3$。
:::

::: answer chk:spcc-special
1. 是的。它是两个相连顶点的 Salvetti 复形，$\Gamma$就是这个图。在环面中，$a$与$b$的超平面相交。
2. 没有平方，因此每条定向边仅与自身平行。每条边都是其自身的超平面，且彼此不相交。所以$A_\Gamma$是具有每条边一个生成元的自由群。
:::

::: answer chk:spcc-completion
1. $\tau_a = (0\ 1)(4\ 5)$、$\tau_b = (0\ 5)(1\ 4)(2\ 3)$和$\tau_c = (1\ 2)(3\ 4)$。我们有$\tau_a\tau_b = \tau_b\tau_a = (0\ 4)(1\ 5)(2\ 3)$。排列$\tau_a$和$\tau_c$不交换：$\tau_c\tau_a(0) = 2$和$\tau_a\tau_c(0) = 1$。字母$a$和$c$没有连接。
2. 一个具有两个顶点和两条边的圆。它是带两层的圆$S_\Gamma$的覆盖。
:::

::: answer chk:spcc-agol
1. 前两步成立。Kahn 和 Markovic 利用了$\mathbb{H}^3$的几何，第二步利用了曲面把$\mathbb{H}^3$分成两部分。第三、四步对他们所命名的这类双曲群都成立。
2. 由@thm:spcc-agol，有限指数子群$F$是一个紧特殊立方复形的群。由@cor:spcc-separable，$F$是剩余有限的。$F$中有限指数子群在$G$中也是有限指数的，它们的交集是$1$。
:::

::: answer chk:spcc-computing
1. 这些字依次是$c$，然后是$ca$、$cab$、$cb$、$b$，以及空字。字母$a^{-1}$往回跨过$b$，得到$a$。字母$c^{-1}$往回跨过$b$，得到$c$。
2. $v$没有箭头终点在这个顶点，所以程序从这里沿箭头前进。这里没有箭头，所以最后一个顶点就是第一个顶点，新箭头是一个环。
:::

## 练习题

::: solution exr:spcc-triangle
对三角形$A_\Gamma = \mathbb{Z}^3$，$S_\Gamma$是由一个$3$-立方体构成的环面$(\mathbb{R}/\mathbb{Z})^3$，所以$\chi(S_\Gamma) = 1 - 3 + 3 - 1 = 0$。对三个没有边的顶点，$A_\Gamma = F_3$，$S_\Gamma$由三个共点的圆组成，所以$\chi(S_\Gamma) = 1 - 3 = -2$。
:::

::: solution exr:spcc-euler
有$5$个顶点、$5$条边，没有三角形。所以$\chi(S_\Gamma) = 1 - 5 + 5 = 1$。最大的团有两个顶点，所以最大的$m$由@prop:spcc-salvetti知为$2$。
:::

::: solution exr:spcc-reduce
字母$b$与$a$和$c$相连，所以第一个字是$a\,c\,a^{-1}c^{-1}$。它是约化的。

在第二个字中，字母$a$和$a^{-1}$之间的字母$d$不与$a$相连。字母$c$和$c^{-1}$之间的字母是$a$。所以这个字是约化的。

在第三个字中，$c\,b\,c^{-1} = b$和$a\,b\,a^{-1} = b$。所以它是$d\,b\,d^{-1}$，是约化的。

第三个词与$b$共轭。在阿贝尔化$\mathbb{Z}^4$中，第一个词是$0$，第二个词是$b + d$。一个字母的像为$\pm a$、$\pm b$、$\pm c$或$\pm d$。因此，前两个词不与任何字母共轭。
:::

::: solution exr:spcc-corner
三条棱在顶点处相交，所以每个链环有三个顶点。在实体立方体中，链环是带内部的三角形，它是旗的。在曲面中，每对棱围成一个正方形，所以链环是不带内部的三角形。三条棱两两相连，但它们不是某个$2$-单形的顶点。所以这个链环不是旗的。顶点处三个面的并集在该处的链环相同。
:::

::: solution exr:spcc-abelian
若任意两个顶点相连，则生成元可交换，因此$A_\Gamma$是阿贝尔群。设$u \neq v$为不相连的顶点。词$u\,v\,u^{-1}v^{-1}$是约化的，因为交换不可能。所以它不能由$1$@thm:spcc-normal-form得到，从而$A_\Gamma$不是阿贝尔群。
:::

::: solution exr:spcc-abelianization
从$A_\Gamma$到阿贝尔群$B$的同态由任意映射$V \to B$给出，因为关系$[u, v]$在$B$中成立（@thm:pres-dyck）。对于映射$\mathbb{Z}^{|V|} \to B$，情况同样如此，它由在标准基上的取值确定。考虑映射$V \to \mathbb{Z}^{|V|}$在这组基上的取值。它给出从$A_\Gamma$到$\pi$的满射，其核$N$包含交换子群。反过来，从基到阿贝尔化生成元的映射给出逆映射。所以阿贝尔化是$\mathbb{Z}^{|V|}$。

这个数$|V|$是该群的秩，因此它只依赖于群$A_\Gamma$。若$A_\Gamma \neq 1$，则存在顶点$v$。把$v$映到$1$，其余的映到$0$。
:::

::: solution exr:spcc-centre
一个与所有其他顶点相连的顶点与所有生成元可交换。所以这些顶点生成中心的一个子群。

设$g \neq 1$是中心元，其约化词$w$的长度为$n$。设$x$是$w$中的字母，对应顶点$v$；设$u \neq v$是不与$v$相连的顶点。我们寻找矛盾。所有对应顶点$u$的字母在交换中保持顺序，因此$w$不能既以$u$开头又以$u^{-1}$开头。若$w$不以$u^{-1}$开头，令$y = u$，否则令$y = u^{-1}$。则$y^nw$是约化词。若不是，取@lem:spcc-cancel中的两个字母。由于$w$和$y^n$都是约化词，第一个字母属于$y^n$，第二个字母在$w$中属于$y^{-1}$。第一个字母是$y^n$的最后一个字母，因为$y$与自身不相连。所以$y^{-1}$可以移到$w$的最前面，于是$w$以$y^{-1}$开头。这与前述排除矛盾。

由于$g$是中心元，$w\,y^n$是同一个元素的词，长度仍为$2n$。所以它是约化词，且$y^nw \sim w\,y^n$@thm:spcc-normal-form。没有交换会互换顶点$u$和$v$上的字母。所以在两个词中，顶点$v$的第一个字母之前，顶点$u$的字母个数相同。在$y^nw$中，这个数至少为$n$。在$w\,y^n$中，它至多为$n - 1$，因为这些字母都在$w$中。矛盾。所以$w$的每个字母所属的顶点都与所有其他顶点相连。
:::

::: solution exr:spcc-tree
树没有正方形。所以每条边只与自身平行，其超平面由这条边的中立方组成。$[0, 1]$的中立方是点$\frac12$。

把$X$的每个超平面看作一个点。如果$X$有维数为$n \geq 2$的立方体，它就会含有正方形。正方形的中立方是一条线段，除可能的两端外，其上各点在$X$中互不相同。所以一个超平面会含有一个以上的点。因此$X$的维数至多为$1$，是一个图。不含树结构的连通图含有圈，这个圈在基本群中是非平凡的。所以单连通的图$X$是树。
:::

::: solution exr:spcc-powers
设$X$是由一个$m$边形的圈和一个$n$边形的圈组成的图，二者共享一个顶点$x$。沿同一个方向，给第一个圈的边标字母$u$，给第二个圈的边标字母$v$。在每个顶点，定向边的字母互不相同：在$x$处为$u, u^{-1}, v, v^{-1}$，在其他顶点处只有其中两个。字母只有$u^{\pm1}$和$v^{\pm1}$，它们不相连。所以局部等距的第二个性质为空，$X \to S_\Gamma$是局部等距。

群$\pi_1(X, x)$是秩为$2$的自由群，其生成元映到$u^m$和$v^n$。由@cor:spcc-embedding，该映射是单射。所以$u^m$和$v^n$生成一个秩为$2$的自由群$H$。由@cor:spcc-separable，它是可分离的。

若$m = n = 1$，则$H = \langle u, v \rangle$。设$m \geq 2$。在$u\,v^k\,u^{-1}$中的$k \neq 0$之后，从$x$出发的路径到达第一个圈上一个不是$x$的顶点，而在该顶点没有字母为$v^{\pm1}$的边。所以约化词$u\,v^k\,u^{-1}$不是闭路径对应的词，也不在$H$中。因此陪集$Huv^k$和$k \in \mathbb{Z}$不同，$H$在$\langle u, v \rangle$中的指数是无穷大。对于$n \geq 2$，交换$u$和$v$。所以只有$m = n = 1$时指数才有限。
:::

::: solution exr:spcc-free-product
*不连通的图。* 设$\Gamma$是两个非空图$\Gamma_1, \Gamma_2$的并集，二者之间没有边。$A_\Gamma$的表示是两个表示的并集。所以$A_\Gamma = A_{\Gamma_1} * A_{\Gamma_2}$，且两个因子都非平凡。

*连通图。* 若$\Gamma$为空或只有一个顶点，则$A_\Gamma$是$1$或$\mathbb{Z}$。它是阿贝尔群，所以不是两个非平凡群的自由积。设$\Gamma$连通且至少有两个顶点。我们证明$A_\Gamma$只有一个端。暂且这样假设，设$A_\Gamma = G_1 * G_2$且因子非平凡。每个因子都是$A_\Gamma$的商群，所以是有限生成的。它没有挠元素，所以其阶不是$2$。由@exr:gend-free-product，群$A_\Gamma$有无穷多个端，矛盾。

*一个端。* 设$C$是$A_\Gamma$关于生成元$V$的凯莱图，并设$K$是顶点的有限集。对$g \in A_\Gamma$和$\Gamma$的边$uv$，令$P = g\langle u, v \rangle$。由@cor:spcc-subgroups，$P$的顶点以及它们之间字母为$u, v$的边构成网格$\mathbb{Z}^2$。除有限多个顶点外，$P$的所有顶点都在$P \setminus K$的同一个连通分支中，因为在大正方形外网格是连通的。所以$C \setminus K$有一个连通分支$E(P)$，包含$P$中除有限多个顶点外的所有顶点。

设$uv$和$vz$是$\Gamma$的边。集合$g\langle u, v \rangle$和$g\langle v, z \rangle$有共同部分$g\langle v \rangle$，这个部分是无限集。所以它们的连通分量相同。图$\Gamma$是连通的，所以固定$g$后，所有边都给出同一个连通分量$E(g)$。每个顶点$u$都属于某条边$uv$，且$g\langle u, v \rangle = gu\langle u, v \rangle$。所以$E(g) = E(gu)$，从而对所有的$g$，$E(g) = E$都相同。

设$D$是$C \setminus K$的一个无限连通分支，并固定一条边$uv$。若某个$g \in D$满足$g\langle u, v \rangle \cap K = \emptyset$，则整个网格$g\langle u, v \rangle$都在同一个连通分支中，所以$g \in E$且$D = E$。否则，每个$g \in D$都属于有限多个集合$k\langle u, v \rangle$之一，其中$k \in K$。其中一个集合包含$D$的无限多个顶点，且其中除有限多个外都在$E$中。所以又有$D = E$。因此，对每个$K$，$C \setminus K$恰有一个无限连通分支，且$A_\Gamma$有一个端。
:::

::: solution exr:spcc-retract
设$g \notin H$。由于$\rho(g) \in H$，有$\rho(g) \neq g$。所以$g^{-1}\rho(g) \neq 1$，且存在从$G$到有限群$Q$的同态$q$，满足$q(g) \neq q(\rho(g))$。设
$$ \varphi \colon G \to Q \times Q , \qquad \varphi(x) = (q(x), q(\rho(x))) . $$
当$h \in H$时，两个元素相等。当$g$时，它们不同，所以$\varphi(g) \notin \varphi(H)$。$\varphi(H)$的原像是有限指数子群，包含$H$但不含$g$。

对于满子图$\Delta$，对$\Delta$的顶点$v$令$\rho(v) = v$，对其余顶点令$\rho(v) = 1$。每个关系$[u, v]$都映到$1$或$A_\Delta$中的某个关系，因为$\Delta$是满的。所以$\rho$可延拓为同态$A_\Gamma \to A_\Delta \leq A_\Gamma$，且在$A_\Delta$上保持不变。由@cor:spcc-separable，群$A_\Gamma$是剩余有限的。所以$A_\Delta$是可分离的。
:::

::: solution exr:spcc-coxeter
*较大的群。* 对$v \in V$，令$\alpha_v$为映射$V \to A_\Gamma$，其中$\alpha_v(v) = v^{-1}$，且对$u \neq v$有$\alpha_v(u) = u$。若$v$和$u$可交换，则$v^{-1}$和$u$也可交换。所以$\alpha_v$可延拓为同态$A_\Gamma \to A_\Gamma$。在生成元上验证可得$\alpha_v^2 = \operatorname{id}$和$\alpha_u\alpha_v = \alpha_v\alpha_u$。所以带有生成元$\varepsilon_v$的群$E = (\mathbb{Z}/2)^V$作用于$A_\Gamma$，并且有半直积$G = A_\Gamma \rtimes E$，其中$\varepsilon_vg\varepsilon_v^{-1} = \alpha_v(g)$。子群$A_\Gamma$在$G$中的指数为$2^{|V|}$。我们证明$G$是直角Coxeter群。

*Coxeter群。* 设$W$有生成元$r_v, s_v$（$v \in V$），满足$r_v^2 = s_v^2 = 1$，以及以下可交换的对：

- $r_u$ 和 $r_v$ 对所有 $u \neq v$ 成立；
- $r_u$ 和 $s_v$ 对所有 $u \neq v$ 成立；
- $s_u$ 和 $s_v$ 若 $u$ 与 $v$ 相连。

*一张映射 $f \colon W \to G$。* 设 $f(r_v) = \varepsilon_v$ 和 $f(s_v) = \varepsilon_vv$。我们验证这些关系。首先，$(\varepsilon_vv)^2 = \varepsilon_vv\varepsilon_v \cdot v = v^{-1}v = 1$。对于 $u \neq v$，元素 $\varepsilon_u$ 与 $\varepsilon_v$ 和 $v$ 可交换，因此也与 $\varepsilon_vv$ 可交换。若 $u$ 和 $v$ 相连，则 $\varepsilon_uu\,\varepsilon_vv = \varepsilon_u\varepsilon_v\,uv = \varepsilon_v\varepsilon_u\,vu = \varepsilon_vv\,\varepsilon_uu$。

*一个映射 $h \colon G \to W$。* 设 $h(\varepsilon_v) = r_v$ 和 $h(v) = r_vs_v$。$r_v$ 的阶为 $2$，且它们可交换。若 $u$ 和 $v$ 相连，则 $r_u, s_u$ 中的每个元素与 $r_v, s_v$ 中的每个元素可交换，因此 $r_us_u$ 与 $r_vs_v$ 可交换。该作用也保持：$r_v(r_vs_v)r_v = s_vr_v = (r_vs_v)^{-1}$，且对 $u \neq v$，$r_u$ 与 $r_vs_v$ 可交换。所以 $h$ 是同态。

*它们互为逆映射。* 我们有$f(h(\varepsilon_v)) = \varepsilon_v$和$f(h(v)) = \varepsilon_v\varepsilon_vv = v$。也有$h(f(r_v)) = r_v$和$h(f(s_v)) = r_vr_vs_v = s_v$。因此$G \cong W$，而$A_\Gamma$是由元素$r_vs_v$生成的$W$的子群。它的指数是$2^{|V|}$。

戴维斯与贾努斯基维茨使用相同的群 $W$ 和相同的元素 $r_vs_v$。他们用这两个群的立方复形证明了该命题。
:::

::: solution exr:spcc-least-index
指数为$n$的子群是作用在$n$个点上的某个点的稳定子群。因此程序遍历所有由$n = 2, 3, 4$个点的$\tau_a, \tau_b$组成的置换对，寻找满足$\tau_a^2(0) = 0$和$\tau_b(0) = 0$且使$w$移动$0$的一对。这是`examples/G17/cubes/complete.go`中的函数`LeastIndex`，而`TestLeastIndex`统计结果的数量。

有$4 + 12 + 36 + 108 + 324 = 484$个长度在$1$到$5$个字母之间的约化词，其中$78$个属于$H$。

| 最小指数 | 词的数量 | 例子 |
|---|---|---|
| $2$ | $238$ | $a$, $ab$, $a^3$ |
| $3$ | $128$ | $aba^{-1}$, $abab$ |
| $4$ | $40$ | $ab^2a$, $ab^2a^{-1}$ |

指数恰好为$2$的正是字母数为奇数的词$a^{\pm1}$。因为指数为$2$的子群是正规子群，所以它是到$\mathbb{Z}/2$的映射的核，该映射满足$b \mapsto 0$，于是$a \mapsto 1$。对于$ab^2a^{-1}$上的三个点$0, 1, 2$以及$\tau_b(0) = 0$，$\tau_b$的平方是恒等置换。所以$w$固定$0$，因而我们需要四个点。
:::

::: solution exr:spcc-lean-extend
映射$f$是从该部分到其像的双射。两者元素个数相同，所以它们的补集元素个数也相同，于是`Equiv.extendSubtype`在补集之间选取一个双射。

```lean
import Mathlib

example {α : Type*} [Finite α] (p : α → Prop) (f : {x // p x} → α)
    (hf : Function.Injective f) : ∃ σ : Equiv.Perm α, ∀ x : {x // p x}, σ x = f x := by
  classical
  have := Fintype.ofFinite α
  let e : {x // p x} ≃ {y // y ∈ Set.range f} := Equiv.ofInjective f hf
  exact ⟨e.extendSubtype, fun x => e.extendSubtype_apply_of_mem x x.2⟩
```
:::
