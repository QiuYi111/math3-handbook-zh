---
title: 答案与解法
---

## 自我检测

::: answer chk:svk-examples
1. 映射$(r_a)_*$将$[a]$送到$1$，将$[b]$送到$0$，所以$a \cdot b \cdot a^{-1} \cdot a \cdot a$的类被送到$1 + 0 - 1 + 1 + 1 = 2$。
2. $a b b^{-1} a^{-1} b$约化为$b$，$a^{-1} b a b^{-1} b a^{-1}$约化为$a^{-1} b a a^{-1}$，再约化为$a^{-1} b$。
3. 如果$\varphi \colon G \to A$是同态，且$A$是阿贝尔群，那么$\varphi(g h g^{-1} h^{-1}) = \varphi(g) \varphi(h) \varphi(g)^{-1} \varphi(h)^{-1} = 1$，因为因子可交换。
:::

::: answer chk:svk-free-product
1. 连接后的词是$x y y x x y y = x y^2 x^2 y^2$。由于$x^2 = 1$，它变为$x y^4 = x y$。所以标准形是$x y$。
2. $\varphi(s t s) = \sigma \tau \sigma$将$x$送到$\sigma(\tau(-x)) = \sigma(1 + x) = -1 - x$，即关于$-\frac12$的反射。另外，$(s t s)^2 = s t s s t s = s t t s = s s = 1$。
3. 从$G_1 \ast_H G_2$出发的同态是一对$\varphi_1$、$\varphi_2$，满足$\varphi_1 i_1 = \varphi_2 i_2$，此时$\varphi_1 = \varphi_2 i_2 i_1^{-1}$由$\varphi_2$唯一确定。因此，$G_2$连同映射$i_2 i_1^{-1} \colon G_1 \to G_2$和$\mathrm{id} \colon G_2 \to G_2$，具有推出（pushout）的泛性质。同一组映射的两个推出由泛性质中的唯一性决定，彼此同构。
:::

::: answer chk:svk-theorem
1. $U$和$V$通过球极投影与$\mathbb{R}^2$同胚，如@prop:tmap-stereographic所示，因此它们是单连通的，而$U \cap V$是道路连通的。该定理给出$\pi_1(S^2) \cong 1 \ast_{\pi_1(U \cap V)} 1 = 1$。
2. 不。由@prop:svk-wedge，该群是$F_3$，而$a b a^{-1} b^{-1} c$是一个非空的约化词，所以它不等于$1$（@thm:pres-reduced-unique）。
3. 路径 $g_i$结束循环 $h_i$，该循环必须位于 $U_i$内，并开始循环 $h_{i+1}$，该循环必须位于 $U_{i+1}$内。因此，$g_i$必须同时位于两个集合中。
:::

::: answer chk:svk-graphs
1. $9 - 6 + 1 = 4$，所以这个群是 $F_4$。
2. 不。连通有限图的每棵极大树都有$V - 1$条边，所以无论取哪棵树，都有$E - V + 1 = 7 - 5 + 1 = 3$条边在树外。
3. $4 \cdot 3^2 = 36$。该游走拼出$a b b^{-1} a$，它约化为$a^2$。
:::

::: answer chk:svk-cells
1. $\langle a, b \mid a^2 b^3 \rangle$。它的指数矩阵是$(2, 3)$，其元素的最大公因数是$1$，所以它的史密斯标准形是$(1, 0)$，而交换化是$\mathbb{Z}$。
2. 一个点的群是平凡群，定理给出的是平凡群除以常值回路的类，结果仍是平凡群。这与@prop:fgrp-sphere一致。
3. $\pi_1(Y) \cong \pi_1(S^1) \cong \mathbb{Z}$，由@prop:svk-higher-cells。
:::

::: answer chk:svk-surfaces
1. 给顶点编号为$v_0, \dots, v_6 = v_0$。边$a$把$v_0$与$v_4$粘合，把$v_1$与$v_3$粘合；边$b$把$v_1$与$v_5$粘合，把$v_2$与$v_4$粘合；边$c$把$v_2$与$v_0$粘合，把$v_3$与$v_5$粘合。因此有两个等价类，$\{ v_0, v_2, v_4 \}$和$\{ v_1, v_3, v_5 \}$。如警告中所说，粘合后的边界是一个θ图。取边$a$作为极大树。那么$b$和$c$是秩为$2$的自由群的一组基，该词变为$b c b^{-1} c^{-1}$。所以这个群是$\langle b, c \mid b c b^{-1} c^{-1} \rangle \cong \mathbb{Z}^2$，它的交换化是$\mathbb{Z}^2$。这个六边形是环面的另一种词表示。
2. $N_4$，因为$h - 1 = 3$。
3. 收缩的线段上的各点有相同的$z$和$w$，所以它们的投影都相同。集合$W$由投影不在$k$上的点组成。
:::

## 练习题

::: solution exr:svk-reduce-words
$a b b^{-1} a^{-1} b a \to a a^{-1} b a \to b a$。接着，$a b a^{-1} a b^{-1} b a^{-1} \to a b b^{-1} b a^{-1} \to a b a^{-1}$。最后，$b^{-1} a a^{-1} b a b a^{-1} b^{-1} \to b^{-1} b a b a^{-1} b^{-1} \to a b a^{-1} b^{-1}$。在$\mathbb{Z}^2$中的像分别是$(1, 1)$、$(0, 1)$和$(0, 0)$。所以只有第三个词映到$0$。这三个词在$F_2$中都不等于$1$，因为每个约化词都不是空词，而且每个元素恰有一个约化词（@thm:pres-reduced-unique）。第三个词是交换子：它在映到$\mathbb{Z}^2$的映射的核中，但不等于$1$。
:::

::: solution exr:svk-theta
取$p$为基点。那么$\gamma_{e_2} = e_2 \cdot \bar{e}_1$和$\gamma_{e_3} = e_3 \cdot \bar{e}_1$，因为$T$中从$q$回到$p$的路径是$\bar{e}_1$。由@thm:svk-graph-free，$\pi_1(\Theta, p)$是以$[\gamma_{e_2}]$和$[\gamma_{e_3}]$为基的自由群，所以它是$F_2$。回路$e_2 \cdot \bar{e}_3$同伦于$e_2 \cdot \bar{e}_1 \cdot e_1 \cdot \bar{e}_3 = \gamma_{e_2} \cdot \bar{\gamma}_{e_3}$，所以它的类是$[\gamma_{e_2}][\gamma_{e_3}]^{-1}$。
:::

::: solution exr:svk-cube-rank
用字符串$000, \dots, 111$给顶点命名，两个字符串若恰有一位不同，就在它们之间连一条边。取从$000$到$100$、$010$和$001$的边，从$100$到$110$和$101$的边，从$010$到$011$的边，以及从$110$到$111$的边，共七条。它们构成一棵包含全部$8$个顶点的树，所以是极大树。树外的五条边连接$010$到$110$、$001$到$101$、$001$到$011$、$101$到$111$以及$011$到$111$。所以$\pi_1(X) \cong F_5$，且$E - V + 1 = 12 - 8 + 1 = 5$。
:::

::: solution exr:svk-lean-commutator
Mathlib对`FreeGroup α`有一个`DecidableEq`实例，用来比较约化词，`decide`会运行它。

```lean
import Mathlib.GroupTheory.FreeGroup.Reduce

open FreeGroup

example : (of 0 * of 1 * (of 0)⁻¹ * (of 1)⁻¹ : FreeGroup (Fin 2)) ≠ 1 := by
  decide
```
:::

::: solution exr:svk-pseudo-projective
设$\varphi(z) = z^n$在$S^1$上，且设$Y = S^1 \cup_\varphi D^2$。$S^1$中的两个点在$\varphi$下的像相同，当且仅当$z^n = w^n$，即当且仅当$w = e^{2 \pi i k / n} z$对某个$k$成立。这些是关系$z \sim e^{2 \pi i / n} z$生成的等价类。现在用两个逆映射进行论证，如同证明@lem:svk-polygon一样。映射$\varphi$是满射，且由于$S^1$是紧致且豪斯多夫的，因此它是商映射（@prop:spq-closed-surjection）。商映射$D^2 \to X_n$作用于边界圆上，保持$\varphi$的纤维不变。因此它给出一个连续映射$S^1 \to X_n$（@thm:spq-quotient-universal），并与$D^2$上的商映射结合，得到一个连续映射$Y \to X_n$。另一方面，映射$D^2 \to Y$在$X_n$的等价类上是常数，因此给出一个连续映射$X_n \to Y$。这两个映射互为逆映射，所以$X_n$与$Y$同胚，且由@ex:svk-cyclic知其群为$\mathbb{Z}/n$。不同阶数的群不相等同构，因此空间$X_n$具有不同的同伦类型（@thm:fgrp-homotopy-invariance）。空间$X_2$将$z$与$-z$粘合在一起，因此它是射影平面。
:::

::: solution exr:svk-sphere-wedge-circle
对于$S^2 \vee S^1$，取$S^2$的基点位于北极，其邻域为一个开帽，以及$S^1$的基点周围的一个小开弧。两者都可以变形收缩到基点。因此由@prop:svk-wedge得到$\pi_1(S^2) \ast \pi_1(S^1) = 1 \ast \mathbb{Z} \cong \mathbb{Z}$。对于$S^1 \vee S^2 \vee \mathbb{R}P^2$，取$\mathbb{R}P^2$的基点位于圆盘中心的像点处，其邻域为该中心像点周围的一个小开圆盘的像，该邻域可以径向收缩到中心。该群为$\mathbb{Z} \ast 1 \ast \mathbb{Z}/2 \cong \mathbb{Z} \ast \mathbb{Z}/2$。它不是阿贝尔群：设$\mathbb{Z}$的生成元为$a$，$\mathbb{Z}/2$的生成元为$t$，则约化词$a t$与$t a$不同。
:::

::: solution exr:svk-two-lines
每条过原点的直线都是从$0$出发的射线的并集，因此$X$是来自$0$的开射线的并集。变形收缩$(x, t) \mapsto (1 - t) x + t x / |x|$将$\mathbb{R}^3 \setminus \{ 0 \}$收缩到$S^2$（@prop:htpy-punctured-space）的过程中，每个点沿着其所在的射线移动。因此它限制为将$X$变形收缩到$S^2$，去掉四个点$\pm u$、$\pm v$，这些点是各直线与$S^2$的交点。将图形旋转，使$u$和$v$位于赤道上。从$u$出发的立体投影将$S^2 \setminus \{ u \}$以同胚的方式映射到通过$0$且垂直于$u$的平面，如图@prop:tmap-stereographic所示。它将赤道除去$u$的部分映射为一条直线，因此三点$-u$、$v$、$-v$被映射到同一直线上的三个点。平面的一个同胚$(x, y) \mapsto (h(x), y)$，其中$h$是分段线性的且递增，将它们映射到$(-1, 0)$、$(0, 0)$、$(1, 0)$。令$U = \{ x < \frac12 \}$去掉前两个点，$V = \{ x > \frac14 \}$去掉第三个点。一个映射$(x, y) \mapsto (k(x), y)$，其中$k$是$(-\infty, \frac12)$到$\mathbb{R}$的递增同胚，将$-1$映射到$-1$，将$0$映射到$1$，将$U$映射到平面去掉$(\pm 1, 0)$。因此$\pi_1(U) \cong F_2$由@ex:svk-figure-eight构成。集合$V$是凸集去掉一点，所以$\pi_1(V) \cong \mathbb{Z}$，而$U \cap V$是一个凸带状区域。因此$\pi_1(X) \cong F_2 \ast \mathbb{Z} \cong F_3$。若两条直线平行，则$X$是平面去掉两点乘以$\mathbb{R}$。由@prop:fgrp-product可知其群为$F_2 \times 1 \cong F_2$。
:::

::: solution exr:svk-dihedral-index-two
由@thm:pres-dyck可知，存在同态$\varepsilon \colon G \to \mathbb{Z}/2$，且满足$\varepsilon(s) = \varepsilon(t) = 1$，因为$s^2$和$t^2$都映到$0$。它将约化词映为其长度模$2$。因此，偶数长度的词构成它的核，这是一个指数为$2$的子群，因为$\varepsilon$是满射。由@ex:svk-infinite-dihedral可知，每个元素都是$c^k$或$c^k t$，其中$c = t s$。现在有$\varepsilon(c^k) = 0$和$\varepsilon(c^k t) = 1$，所以核是$\{ c^k \}$，即由$c$生成的子群，或由$c^{-1} = s t$生成的子群。映射$\varphi$将$c^k$映为平移$k$，因此$c$的各次幂互不相同，核同构于$\mathbb{Z}$。
:::

::: solution exr:svk-rp2-wedge
取每个$\mathbb{R}P^2$的基点为圆盘中心的像。中心周围一个小开圆盘的像是开集，并且可以径向收缩到中心，因此@prop:svk-wedge适用。该群是$\mathbb{Z}/2 \ast \mathbb{Z}/2$，即@ex:svk-infinite-dihedral的无限二面体群。若$s$和$t$是生成元，则$t s$的阶为无穷，因为$\varphi(t s)$是平移$x \mapsto x + 1$。
:::

::: solution exr:svk-abelianize-compute
`Reduce`返回`ba`、`abA`和`abAB`。`Abelianize`给出了这些结果。对于$\langle a, b \mid a^3 b^{-2} \rangle$，矩阵是$(3, -2)$，其最大公因数为$1$，因此该群是$\mathbb{Z}$。对于$\langle a, b \mid a^2 b^2 \rangle$，矩阵$(2, 2)$把第二列减去第一列后变为$(2, 0)$，因此该群是$\mathbb{Z} \oplus \mathbb{Z}/2$。对于$\langle a, b, c \mid a^2 b^4 c^6 \rangle$，该行的最大公因数是$2$，因此该群是$\mathbb{Z}^2 \oplus \mathbb{Z}/2$。对于$\langle a, b \mid a b a^{-1} b^{-2} \rangle$，该行是$(0, -1)$，因此该群是$\mathbb{Z}$。对于最后一个群，其行是$(0, 0, 0)$和$(2, 0, -3)$，其Smith标准形对角元为$(1)$，因此该群是$\mathbb{Z}^2$。
:::

::: solution exr:svk-klein-mobius
令$F \colon F(a, b) \to F(x, y)$分别把$a \mapsto x y$和$b \mapsto y^{-1}$。则$F(a b a b^{-1}) = x y y^{-1} x y y = x^2 y^2$。令$G \colon F(x, y) \to F(a, b)$分别把$x \mapsto a b$和$y \mapsto b^{-1}$。则$G(x^2 y^2) = a b a b b^{-1} b^{-1} = a b a b^{-1}$。所以由@thm:pres-dyck，这两个映射都诱导到所表示的群上。并且有$G F(a) = a b b^{-1} = a$、$G F(b) = b$、$F G(x) = x y y^{-1} = x$和$F G(y) = y$。因此这两个诱导映射互为逆映射，都是同构，因为同态由其在生成元上的取值完全确定。
:::

::: solution exr:svk-arcs-circle
$U$和$V$都同胚于开区间，因此它们都是可缩的，而$\pi_1(U) \ast \pi_1(V)$是平凡的。但$\pi_1(S^1) \cong \mathbb{Z}$（@thm:fgrp-circle），所以$\Phi$不是满射。交集$U \cap V$是上半开的半圆周，它包含$i$，再加上下半开的半圆周。在第1部分的证明中，绕圆周一圈的回路在下半圆周上有断点$f(s_i)$，并且不存在一条在$U \cap V$中从$i$到这样一点的路径，记为$g_i$。在$i$处，$U$中或$V$中的每个回路在那里都是零伦的，所以这类回路的任意乘积在$S^1$中都是零伦的，而绕一圈的回路不是。
:::

::: solution exr:svk-universal-proof
在所有词上定义$\varphi$为$\varphi(g_1, \dots, g_m) = \varphi_{\alpha_1}(g_1) \cdots \varphi_{\alpha_m}(g_m)$。基本约简不改变这个值：删去单位元就删去因子$\varphi_\alpha(1) = 1$，合并属于$G_\alpha$的$g$和$h$时用到$\varphi_\alpha(g) \varphi_\alpha(h) = \varphi_\alpha(g h)$。因此，对每个词$w$都有$\varphi(w) = \varphi(\operatorname{red}(w))$。对于约化词$u$和$v$，这给出$\varphi(u \cdot v) = \varphi(\operatorname{red}(u v)) = \varphi(u v) = \varphi(u) \varphi(v)$。所以$\varphi$是自由积上的同态，且$\varphi(\iota_\alpha(g)) = \varphi_\alpha(g)$。另一个同态$\psi$满足$\psi \iota_\alpha = \varphi_\alpha$，它与$\varphi$在每个$G_\alpha$上一致。这些子群生成自由积，因为$(g_1, \dots, g_m) = g_1 \cdots g_m$，所以$\psi = \varphi$。
:::

::: solution exr:svk-tree-contractible
树中没有从顶点连到自身的边，因为那样的边是只经过不同边的闭步行。一条边的两个端点处的$d$值至多相差$1$。首先，若闭步行$u_0, u_1, \dots, u_m = u_0$满足$m > 0$，且从不折返，则它包含一个只经过不同边的闭步行。取满足$u_i = u_j$的$i < j$，使$j - i$尽可能小。则$u_i, \dots, u_{j-1}$互不相同。若$j - i \ge 3$，从$u_i$到$u_j$的那一段中两条边有不同的端点对，所以它们不同。若$j - i = 2$，这两条边不同，因为步行不在$u_{i+1}$处折返。若$j - i = 1$，这条边是自环。从$x_0$出发的最短步行从不折返。设边$e$连接$v$和$w$，且$d(v) = d(w) = n$。先沿从$x_0$到$v$的一条最短步行，再走$e$，再沿从$w$回到$x_0$的一条最短步行。第一条步行最后一条边的另一端处的距离为$n - 1$，而$e$使它处的距离为$n$，所以该步行不在$v$处折返，也不在$w$处折返。这与第一步矛盾，所以对每条边都有$d(w) = d(v) \pm 1$。同样，设$v$满足$d(v) = n + 1$，并且有两条边$e \neq e'$分别连到顶点$w$和$w'$，且$d = n$。那么，先走到$w$，再走$e$，再走$e'$回到$w'$，再回到$x_0$的步行不折返，这是不可能的。到$v$的最短步行的最后一条边就是这样的边，所以$e_v$存在且唯一。每条边对其离$x_0$较远的那个端点$v$都是$e_v$。

用$s \in I$参数化$e_v$，其中$s = 0$为其下端$u$，该下端对应$s = 1$，对应点为$v$。定义$H(x_0, t) = x_0$，并对$e_v$上满足$d(v) = n + 1$的点$s$，令
$$ H(s, t) = \begin{cases} s & t \le 2^{-n-1}, \\ \bigl( 2 - 2^{n+1} t \bigr) s & 2^{-n-1} \le t \le 2^{-n}, \\ H(u, t) & t \ge 2^{-n} , \end{cases} $$
其中中间线是$e_v$中的一个点。这通过对$n$归纳定义了$H$。在$e_v \times I$上，它只用到从$e_v, e_u, \dots$向下直到$x_0$的边，因此由三个闭集的粘贴引理，它在那里连续。各情况在$t = 2^{-n}$处一致，因为$u$在此之前不动。在顶点$v$处，$e_v$在$s = 1$处的公式与上方边$v$在$s = 0$处的公式都给出$H(v, t)$，因为$v$在$2^{-n-1}$之前不动。因此$H$与粘合相容。空间$T \times I$是集合$I_e \times I$与$T^0 \times I$的不交并（@lem:htpy-quotient-product）的商空间，因此$H$在其上连续（@thm:spq-quotient-universal）。现在$H_0$是恒等映射，而$H_1$是常值映射$x_0$。在$t = 1$时，每条满足$d(v) = 1$的边$e_v$上的每个点都位于$x_0$，而由归纳法，其他点都随着一个顶点到达$x_0$。因此$T$是可缩的。
:::

::: solution exr:svk-genus-onto-free
该映射把关系元$[a_1, b_1][a_2, b_2] \cdots [a_g, b_g]$映到$[a, 1][b, 1] \cdot 1 \cdots 1 = 1$，所以由@thm:pres-dyck它是良定义的。它的像包含$a$和$b$，所以它是满射。阿贝尔群的像是阿贝尔群，而$F_2$不是阿贝尔群，所以$M_g$的群不是阿贝尔群。为了得到这个映射，设$r$把由$2g$个圆组成的圆束上的圆$a_1$通过恒等映射映到$S^1 \vee S^1$的圆$a$上。设它把圆$a_2$映到$b$，而把其他圆映到一点。那么$r \circ \varphi_w$是词$a a^{-1} b b^{-1}$对应的回路，带有停顿，因此是零伦的。所以它可以延拓到圆盘上（@prop:htpy-nullhomotopic-extends），并且$r$与该延拓在粘合的边界上一致，因此由@lem:svk-polygon和@thm:spq-quotient-universal，它们给出一个映射$M_g \to S^1 \vee S^1$。它把回路$a_1$和$a_2$分别映到$a$和$b$，而把其他回路映到常值回路，所以它诱导出上面的同态。
:::

::: solution exr:svk-torus-knot
由于$p$和$q$互素，存在整数$r$和$s$满足$p s - q r = 1$。以矩阵$\left(\begin{smallmatrix} p & r \\ q & s \end{smallmatrix}\right)$构成的线性映射给出环面$T$的一个同胚，它把直线$v = 0$映到$k_{p, q}$。因此$T \setminus k_{p, q}$是一个开圆环，其核心$k'$是直线$v = \pi$的像，即角度为$(p \theta + \pi r, q \theta + \pi s)$的曲线。集合$U$、$V$和$W$按@prop:svk-trefoil的证明中那样定义，只是用$k_{p, q}$代替$k$，并且它们以同样方式分别收缩到$C_1$、$C_2$和$T \setminus k_{p, q}$上。$U$的收缩把$k'$映到$\theta \mapsto (0, e^{i (q \theta + \pi s)})$，后者绕$C_1$走$q$圈；$V$的收缩把它映到一条绕$C_2$走$p$圈的回路。因此群为$\langle x, y \mid x^q = y^p \rangle$，交换命名后即为$\langle x, y \mid x^p = y^q \rangle$。对$p = 1$，由@thm:pres-dyck，从$\langle x, y \mid x = y^q \rangle$到$\mathbb{Z}$的映射$x \mapsto q$、$y \mapsto 1$与返回的映射$1 \mapsto y$互为逆同构。对$p, q \ge 2$，群满射到$\mathbb{Z}/p \ast \mathbb{Z}/q$上，其中$x$和$y$映到生成元。该群不是阿贝尔群，因为$x y$和$y x$是不同的约化词。
:::

::: solution exr:svk-seifert
把结果称为 $Y$，其中实心环是 $T_1$ 和 $T_2$，公共环面是 $\partial T_1$，并设 $\kappa$ 是 $T_2$ 的核心圆。设 $U = Y \setminus \kappa$ 和 $V$ 为 $T_2$ 的内部。把 $T_2 \setminus \kappa$ 中的点沿径向推到 $\partial T_2$ 上，是 $U$ 到 $T_1$ 的形变收缩；且 $T_1$ 形变收缩到其核心圈上。因此 $\pi_1(U) \cong \mathbb{Z}$，由圈 $\ell = S^1 \times \{ 1 \}$ 生成；而 $m = \{ 1 \} \times S^1$ 是 $\partial T_1$ 中的圈，它在 $U$ 中是平凡的，因为它界定一个圆盘。集合 $V$ 收缩到 $\kappa$，因此 $\pi_1(V) \cong \mathbb{Z}$，由 $\kappa$ 生成。集合 $U \cap V$ 是去掉边界的 $T_2 \setminus \kappa$，它收缩到一个环面，其群 $\mathbb{Z}^2$ 由 $T_2$ 中的圈 $m_2 = \{ 1 \} \times S^1$ 和 $\ell_2 = S^1 \times \{ 1 \}$ 生成。在 $V$ 中，$m_2$ 是 $1$，$\ell_2$ 是 $\kappa$。在 $U$ 中，$m_2$ 是 $h(m_2) = \ell^p m^q = \ell^p$，而 $\ell_2$ 是某个幂 $\ell^k$，因为 $\pi_1(U)$ 是循环群。由 @thm:svk-van-kampen 和 @prop:svk-amalgam-presentation 得 $\pi_1(Y) \cong \langle \ell, \kappa \mid \ell^p, \ell^k \kappa^{-1} \rangle \cong \langle \ell \mid \ell^p \rangle \cong \mathbb{Z}/p$。取 $S^3 = T_1 \cup T_2$ 如 @prop:svk-trefoil 中所述。在 $T_2$ 中界定 $T_2$ 内一个圆盘的圈，保持 $z$ 的角度，并转动 $w$ 的角度，因此它沿 $C_1$ 走一圈。这是 $p = 1$，且该群是平凡群。当 $p = 0$ 时，$q = \pm 1$，该群是 $\mathbb{Z}$。
:::

::: solution exr:svk-van-kampen
在 $U$ 中取一条从 $a$ 到 $b$ 的路径 $\delta_U$，在 $V$ 中取一条从 $b$ 到 $a$ 的路径 $\delta_V$，使得 $\gamma = \delta_U \cdot \delta_V$。设 $f$ 是 $a$ 处的圈。与 @thm:svk-van-kampen 的证明中一样，把 $f$ 切成小段 $f_i$，每一段在 $U$ 中或在 $V$ 中，并把位于同一集合中的相邻小段合并。于是每个断点 $f(s_i)$ 位于 $U \cap V$ 中，因而在 $A$ 或 $B$ 中。用 $A$ 中的路径把它连接到 $a$，或用 $B$ 中的路径连接到 $b$，并插入这条路径及其反向。现在 $f$ 是路径 $k_i$ 的乘积，每条路径都在一个集合中，且两端都在 $\{ a, b \}$ 中。对于 $U$ 中从 $x$ 到 $y$ 的路径 $k$，设 $c_a$ 是 $a$ 处的常值路径，并设 $c_b = \delta_U$。写成 $k \simeq \bar{c}_x \cdot (c_x \cdot k \cdot \bar{c}_y) \cdot c_y$，其中间部分是 $U$ 中 $a$ 处的圈。对于 $V$ 中的路径，使用 $c_b = \bar{\delta}_V$。当 $U$ 中的一段与 $V$ 中的一段在 $b$ 处相交时，剩下的路径给出 $\delta_U \cdot \delta_V = \gamma$ 或 $\bar{\delta}_V \cdot \bar{\delta}_U = \bar{\gamma}$。因此 $[f]$ 是来自 $\pi_1(U, a)$ 的类、来自 $\pi_1(V, a)$ 的类以及 $[\gamma]^{\pm 1}$ 的乘积。对于环面 $S^1 \times S^1$，取 $U = S^1 \times J_1$ 和 $V = S^1 \times J_2$ 为两条开弧 $J_1$、$J_2$，它们覆盖 $S^1$ 并在两条弧上相交。$\pi_1(U)$ 和 $\pi_1(V)$ 的像都由经过 $a$ 的圈 $S^1 \times \{ \ast \}$ 生成，并且 $\gamma$ 可以取为 $\{ \ast \} \times S^1$。因此这两个圈生成 $\pi_1(T^2)$，这与 $\mathbb{Z}^2$ 一致。如果 $U$ 和 $V$ 是单连通的，则 $[\gamma]$ 本身就生成，所以该群是循环群。用两条弧覆盖的圆就是一个例子，在那里该群是 $\mathbb{Z}$。
:::
