---
title: 答案与解法
---

## 自我检测

::: answer chk:qcoh-opening
1. 元素$x$和$y^2$互素。如同文中所述，这些关系是$(y^2, -x)$的倍数。该向量仅在原点处为$0$。因此，维度在原点处为$2$，在其他地方为$1$。
2. 理想是$(x)$，它是一个有一个生成元的自由模。因此在所有点上维数都是$1$。
3. 该模为$\mathbb{Z} \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/2$。
4. 它是$1$。设$K$为分式域。$\mathfrak{a}$在素理想$(0)$处的局部化是$K$的一个非零理想，因此是$K$。
:::

::: answer chk:qcoh-modules
1. 设$U$是开且非空的，且$a \in \mathcal{O}_X(U)$具有$a\,s|_U = 0$。在积分方案上，环$\mathcal{O}_X(U)$是整环，且限制到非空开集的映射是单射的。因此$s|_U \ne 0$，且$a = 0$。
2. 它是$A$-模$M$，即整个空间上的截面。在$\varnothing$上的截面是$0$。张量积是$M \otimes_A N$，而$\mathcal{H}om$是$\operatorname{Hom}_A(M, N)$。
3. 两者秩均为 $rs$。在两者均自由的开集上，$\mathcal{O}^r \otimes \mathcal{O}^s \cong \mathcal{O}^{rs}$，因为张量积与直和可交换。态射 $\mathcal{O}^r \to \mathcal{O}^s$ 是一个 $rs$ 函数构成的矩阵。
4. $\mathcal{O}$的拉回是点的结构层，其截面为$\mathbb{F}_5$。该映射变为乘以$5$，即$0$。在$\operatorname{Spec}\mathbb{Z}$上它是单射的。因此$i^\ast$不精确。
:::

::: answer chk:qcoh-tilde
1. 在$D(t)$上我们得到$M_t = 0$。在$M$上，元素$t - 1$作为双射作用，因为$t$在$M$上是幂零的。因此，在$D(t - 1)$上的截面是$M$。茎是$M$在$t = 0$处，而在所有其他点处为$0$。
2. 我们有 $K_f = K$ 对于 $f \ne 0$，且所有茎都是 $K$。是的：所有非空开集之间的限制映射都是 $K$ 的恒等映射。在不可约空间上，每个开集都是连通的，因此这是常值层。
3. 它是$k[x, y]$，因为$\widetilde{M} = \mathcal{O}_X$，且$U$上的每个函数均可延拓到平面（@prop:aff-punctured）。该定理关于集合$D(f)$。集合$U$并非其中任何一个，因为非常数多项式在曲线上恒为零。
4. 层$f_\ast\mathcal{O}$是$\mathbb{Z}$-模$\mathbb{Z}[1/2]$对应的层。拉回是$\mathbb{Z}[1/2] \otimes \mathbb{Z}/6 = \mathbb{Z}/3$对应的层。
:::

::: answer chk:qcoh-quasi-coherent
1. 核是 $0$。余核是 $(A, 0)$，因为商层预层本身就是一个层。这里 $0$ 和 $(A, K)$ 是准相干的，而 $(0, K)$ 和 $(A, 0)$ 不是。
2. 是一对$A$-模$M$和$B$-模$N$。由于$X = \operatorname{Spec}(A \times B)$，它也是一个$(A \times B)$-模。它的形式为$M \times N$，由幂等元$(1, 0)$和$(0, 1)$决定。
3. 不对。在 $D(2)$ 上，数 $2$ 在 $\mathcal{O}$ 中可逆，但 $\mathbb{Z}$ 上的乘以 $2$ 不是双射。层 $\underline{\mathbb{Q}}$ 是拟凝聚的：由上一节的问题 2，它是模 $\mathbb{Q}$ 所对应的层。
4. 最大的数是$n_i$，是$n$中的，也是$m_i$中的，还是$r_{ij}$中的。无穷多个数未必有最大的一个。
:::

::: answer chk:qcoh-operations
1. 设$R = \Gamma(X, \mathcal{O}_X)$，设$g : X \to \operatorname{Spec} R$为标准态射。它既是准紧的又是准分离的，因为目标是仿射的。因此$g_\ast\mathcal{F}$是准相干的，其全局截面为$\Gamma(X, \mathcal{F})$，在$D(f)$上为$\Gamma(X_f, \mathcal{F})$。另一种证明：在@lem:qcoh-extend中取$\mathcal{L} = \mathcal{O}_X$。第一部分说明该映射是单射，第二部分说明它是满射。
2. 不在$\operatorname{Spec}\mathbb{Z}$上，因为$\mathbb{Q}$不是有限生成的阿贝尔群。在$\operatorname{Spec}\mathbb{Q}$上成立。
3. 层 $f_\ast\mathcal{O}$ 是原点处的摩天楼层 $k$，即 $k[t]/(t)$ 所对应的层。理想层是自由的，生成元为 $t$。所以它的拉回是 $1$ 维向量空间。
4. 它们是$\mathbb{Q}$的有限生成子群的层，这些是具有$q \in \mathbb{Q}$的群$\mathbb{Z}q$。群$\frac{1}{n!}\mathbb{Z}$具有并集$\mathbb{Q}$。
:::

::: answer chk:qcoh-ideals
1. 该点由$x_0 = 0$给出。它不在$U_0$中，因此$\mathcal{I}_x|_{U_0} = \mathcal{O}$。在$U_1$上，它是$k[x_0/x_1]$的理想$(x_0/x_1)$。两者秩均为$1$。
2. 仅在 $Z = X$ 时为 $0$，仅在 $Z = \varnothing$ 时为 $\mathcal{O}_X$。这由 @thm:qcoh-closed 中的双射推出。
3. 它是$X \sqcup X$，因为$\operatorname{Spec}(B \times B)$在每个仿射集$\operatorname{Spec} B$上都是$\operatorname{Spec} B \sqcup \operatorname{Spec} B$。对于$\mathcal{A} = 0$来说是空集。
4. 每个在 punctured plane 上的函数都可延拓（@prop:aff-punctured），且在每个 $D(f)$上同样成立，如同在 @exr:qcoh-many-extensions的解中所示。因此 $j_\ast\mathcal{O}_U = \mathcal{O}_X$，其相对谱为 $X$。该定理仅在 $j$为仿射时才能恢复 $U$。它并非如此，因为 $U$不是仿射的。
:::

::: answer chk:qcoh-fibres
1. 秩在$3$处为$(2)$，在$2$处为$(3)$，在所有其他点以及一般点处为$1$。开集是$D(6)$。
2. 秩在$1$处为$x = 0$，在其他点处为$0$。因此它不是常数，定理对此无言。
3. 是的，包含$\operatorname{rk}_x\mathcal{F} = r$的集合是开集且互不相交，它们覆盖$X$。由于$X$是连通的，其中只有一个集合非空。现在使用该定理。
4. 该层的模为 $k[x, y]/(x^2, y)$。它的零化理想是 $(x^2, y)$，支集是原点。
:::

::: answer chk:qcoh-proj
1. 各节是$x_0, \dots, x_3$在$\mathbb{Z}$上的二次型，是一个秩为$\binom{5}{2} = 10$的自由模。在$U_0$上，有$x_0x_1 = (x_1/x_0)\,x_0^2$。
2. 在$U_0$上，元素$x_0$是单位且消灭$M$，所以$M_{(x_0)} = 0$。在$U_1$上，我们得到$k[x_1, 1/x_1]$的次数为$0$的部分，即$k$。因此$\widetilde{M}$是点$(0 : 1)$的结构层。
3. 兰兰的层$\mathcal{O}(-1)$是局部自由的，因此新的序列是精确的：$0 \to \mathcal{O}(-2) \to \mathcal{O}(-1) \to i_\ast\mathcal{O}_Z \to 0$。对于最后一项，我们使用了$\mathcal{O}(-1)$在点$Z$附近是自由的这一事实。$\mathcal{O}(-1)$的截面是$0$，$i_\ast\mathcal{O}_Z$的截面是$k$。
4. 模块 $S/(x_1) = k[x_0]$。所有点处层的扭都同构于它，因此 $\Gamma_\ast$ 在每个次数上，包括负次数，维数为 $1$。它是 $k[x_0, 1/x_0]$。
:::

::: answer chk:qcoh-serre
1. 理想层同构于$\mathcal{O}(-2)$，通过乘以形式$x_0x_2 - x_1^2$。因此，关于$m$的 twists 是$\mathcal{O}(m - 2)$。它全局生成当且仅当$m \ge 2$。
2. 它们都是。在$x$附近，sheaf$\mathcal{O}(m)$是秩为$1$的自由sheaf。所以$\kappa(x)(m) \cong \kappa(x)$，截面$1$生成它。
3. 让$s_i$生成$\mathcal{F}$，让$t_j$生成$\mathcal{G}$。$s_i \otimes t_j$的芽生成$\mathcal{F}_x \otimes \mathcal{G}_x$，这就是由@eq:qcoh-tensor-stalk张量生成的茎。
4. 兰兰对$m$的扭具有商$\mathcal{O}(m - d)$，对于每一个$d \ge 1$。对于$d > m$，该层不是$0$，仅有截面$0$。全局生成层的商仍是全局生成的，因此对$m$的扭也不是全局生成的。关于$d \le D$的和是相干的，其对$D$的扭是全局生成的。它们的并构成了整个层。
:::

::: answer chk:qcoh-computing
1. 本模块是$k[x, y]/(x) \oplus k[x, y]/(y)$。在原点处秩为$2$，在两个坐标轴上（不含原点）的秩为$1$，其余地方的秩为$0$。在$\mathbb{F}_p$上，这些点分别是$1$、$2(p - 1)$和$(p - 1)^2$点。
2. $\Phi(x)$的秩至多为$m$。因此，余核的秩至少为$n - m$。当前$m$行是单位矩阵时，余核的秩等于$n - m$。
3. 该模块以$1, x_0$为基。因此，对于$d = 0$和$d = 1$，其维数为$1$；否则为$0$。该层是$0$，因为每个$x_i$的幂会消去$M$。
4. 1. 取只有一个元素的矩阵 $x^p - x$。它在 $\mathbb{F}_p^2$的所有点上都消失，因此余核在这些点上的秩为 $1$。在一般点处，秩为 $0$。平面上的局部自由层具有恒定的秩，因为平面是连通的。
:::

## 练习题

::: solution exr:qcoh-z60
我们有$\mathbb{Z}/60 = \mathbb{Z}/4 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}/5$。秩在$(2)$、$(3)$和$(5)$处为$1$，在其他所有点处为$0$。有$60$个元素的群是有$4$个元素的群与$\mathbb{Z}/15$的和。有$4$个元素的群是$\mathbb{Z}/4$，秩在$(2)$处为$1$，或者是$\mathbb{Z}/2 \oplus \mathbb{Z}/2$，秩为$2$。所以唯一的答案是$\mathbb{Z}/2 \oplus \mathbb{Z}/30$。一般而言，群并不被确定：$\mathbb{Z}/8 \oplus \mathbb{Z}/2$和$\mathbb{Z}/4 \oplus \mathbb{Z}/4$都有$16$个元素，且在$(2)$处秩为$2$。
:::

::: solution exr:qcoh-cubics
由@thm:qcoh-sections可知，次数为$3$的单项式构成一组基：$x_0^3$，$x_0^2x_1$，$x_0^2x_2$，$x_0x_1^2$，$x_0x_1x_2$，$x_0x_2^2$，$x_1^3$，$x_1^2x_2$，$x_1x_2^2$，$x_2^3$。共有$\binom{5}{2} = 10$个。三次型在$(1 : 0 : 0)$处为零，当且仅当其在$x_0^3$项的系数为$0$。因此维数为$9$。
:::

::: solution exr:qcoh-cross-support
两个支撑集都是两轴的并集。$M$的 annihilator 是 $(xy)$。$N$的 annihilator 是 $(x) \cap (y) = (xy)$。$\widetilde{M}$在轴上的秩是 $1$，其余地方是 $0$。$\widetilde{N}$在原点处的秩是 $2$，在轴上其他点处是 $1$，其余地方是 $0$。因此，这些层不相等，尽管它们的支撑集和 annihilator 相同。
:::

::: solution exr:qcoh-pullback-z12
由@prop:qcoh-tilde-rules的第3部分，我们计算得$B \otimes_{\mathbb{Z}} \mathbb{Z}/12 = B/12B$。结果为$\mathbb{F}_2$、$\mathbb{Z}/4$、$\mathbb{Z}[1/2]/12 = \mathbb{Z}/3$和$0$。
:::

::: solution exr:qcoh-zero-fibres
1. 若$\widetilde{M} = 0$，则所有纤维都是$0$。反之，局部环$M_{\mathfrak{p}}$是有限生成的，且$M_{\mathfrak{p}}/\mathfrak{p}M_{\mathfrak{p}} = 0$。由Nakayama引理$M_{\mathfrak{p}} = 0$对所有$\mathfrak{p}$成立。因此$\widetilde{M} = 0$。
2. $\mathbb{Q}/\mathbb{Z}$的每个元素都被某个正整数零化，所以$\mathbb{Q}/\mathbb{Z} \otimes \mathbb{Q} = 0$。乘以素数$p$在$\mathbb{Q}/\mathbb{Z}$上是满射，所以$\mathbb{Q}/\mathbb{Z} \otimes \mathbb{F}_p = (\mathbb{Q}/\mathbb{Z})/p(\mathbb{Q}/\mathbb{Z}) = 0$。该模不是$0$，因此对非有限生成的模，第1部分不成立。
:::

::: solution exr:qcoh-twists
1. 乘积给出一个态射$\mathcal{O}(e - d) \otimes \mathcal{O}(d) \to \mathcal{O}(e)$（@prop:qcoh-twist）。因此，$\mathcal{O}(e - d)$在开集上的截面$s$给出态射$u \mapsto su$。在$U_i$上，态射$\mathcal{O}(d) \to \mathcal{O}(e)$把基$x_i^d$映为$ax_i^e$，其中$a$是某个函数。这就是乘$ax_i^{e - d}$。所以映射$\mathcal{O}(e - d) \to \mathcal{H}om(\mathcal{O}(d), \mathcal{O}(e))$在每个$U_i$上都是同构。
2. 设$\mathcal{O}(d) \cong \mathcal{O}(e)$，且$d > e$。与$\mathcal{O}(-d)$作张量积，得$\mathcal{O} \cong \mathcal{O}(e - d)$。左边的截面是$A \ne 0$。右边只有截面$0$，因为$e - d < 0$且$n \ge 1$。这是矛盾。
3. 当$d, e \ge 0$时，该映射是满射：每个次数为$d + e$的单项式都是一个次数为$d$的单项式与一个次数为$e$的单项式的乘积。若$d < 0$或$e < 0$，则左边为$0$。因此，该映射是满射当且仅当$\Gamma(\mathcal{O}(d + e)) = 0$，即$d + e < 0$。总之，该映射在$d, e \ge 0$或$d + e < 0$时是满射的。
:::

::: solution exr:qcoh-square-map
1. 这个态射属于 $k[t] \to k[x]$，其中 $t \mapsto x^2$。由 @prop:qcoh-tilde-rules 的第 3 部分， $f_\ast\mathcal{O}$ 是 $k[t]$-模 $k[x]$ 所对应的层。每个多项式恰为一对 $a, b$ 的 $a(x^2) + b(x^2)x$ 。所以 $1, x$ 是一组基。由于 $x \cdot 1 = x$ 和 $x \cdot x = t$，矩阵为
   $$ \begin{pmatrix} 0 & t \\ 1 & 0 \end{pmatrix} . $$
2. 在$x = 0$处的孤立层是$k[x]/(x)$的层。作为$k[t]$-模，它是$k[t]/(t)$，即在$t = 0$处的孤立层。对于$x = 1$，我们得到$k[t]/(t - 1)$，即在$t = 1$处的孤立层。
3. 层 $\mathcal{F}$ 属于 $k[x]$ 上的有限生成模 $N$ 所对应的层（@prop:qcoh-finite-type）。它的局部化都是自由的，所以 $N$ 无挠。由 @cor:snf-torsion-free， $N \cong k[x]^r$。所以 $f_\ast\mathcal{F} \cong (f_\ast\mathcal{O})^r$ 是秩为 $2r$ 的自由模。
:::

::: solution exr:qcoh-extension-by-zero
1. $\mathcal{O}_X$的限制映射保持理想$\mathcal{J}(V)$，因为$V' \subseteq V \subseteq U$给出$V' \subseteq U$。所以$\mathcal{J}$是理想的分层。设$V = \bigcup V_i$且$V_i$非空，并设$s \in \mathcal{O}_X(V)$有局限$s_i \in \mathcal{J}(V_i)$。我们要证明$s \in \mathcal{J}(V)$。若$V \subseteq U$，这由定义成立。否则，有某个$V_i$不被包含于$U$，于是$s_i = 0$。该线是整的，所以$s = 0$。因此$\mathcal{J}$是子层。在$x \in U$处的茎是$\mathcal{O}_{X, x}$。点$x \notin U$在$U$内没有邻域，所以茎是$0$。
2. 空间$X$是仿射的，且$\mathcal{J}(X) = 0$，因为$X \not\subseteq U$。如果$\mathcal{J}$是拟凝聚的，那么由@thm:qcoh-affine可知它会是$0$。但它在$U$上的茎不是$0$。
3. 对于$V \subseteq U$我们有$V \cap Z = \varnothing$，所以$\mathcal{I}_Z(V) = \mathcal{O}_X(V) = \mathcal{J}(V)$。对于其他的$V$我们有$\mathcal{J}(V) = 0$。
:::

::: solution exr:qcoh-onto-iso
1. 这可以在仿射开集上检验，$V = \operatorname{Spec} A$上两个层都是自由的。存在一个$\varphi$阶方阵$P$，其元素属于$A$，有$r$行。映射$A^r \to A^r$是满射（@cor:qcoh-sections-exact）。选取基向量的原像，它们是矩阵$Q$的列，该矩阵有$PQ = 1$。因此$\det P \cdot \det Q = 1$，$P$的行列式是一个单位元，$P$可逆。
2. 乘以$2$在$\operatorname{Spec}\mathbb{Z}$上的$\mathcal{O}$上的映射是单射，但不是满射。对于无限秩的情形，取非空方案上的移位算子$\mathcal{O}^{(\mathbb{N})}$，即$(a_0, a_1, a_2, \dots) \mapsto (a_1, a_2, \dots)$。它是满射，其核为$\mathcal{O}$。
:::

::: solution exr:qcoh-lean
Mathlib 中有一个从$R$-模到$\operatorname{Spec} R$上模层的函子`tilde.functor R`，它是可加的。可加函子保持有限直和，而代码行`have`给出了两个对象的情形。于是`Functor.mapBiprod`就是直和`M ⊞ N`的同构。

```lean
import Mathlib.AlgebraicGeometry.Modules.Tilde

open CategoryTheory AlgebraicGeometry Limits

universe u

noncomputable example (R : CommRingCat.{u}) (M N : ModuleCat.{u} R) :
    (tilde.functor R).obj (M ⊞ N) ≅
      (tilde.functor R).obj M ⊞ (tilde.functor R).obj N :=
  have := preservesBinaryBiproducts_of_preservesBiproducts (tilde.functor R)
  (tilde.functor R).mapBiprod M N
```

在纸面上：在$D(f)$上，截面是$(M \oplus N)_f = M_f \oplus N_f$，且这个同构保持限制映射。
:::

::: solution exr:qcoh-random-strata
1. 固定一个点$v = (x, y)$。从$\mathbb{F}_p^3$到$\mathbb{F}_p$的映射$(a, b, c) \mapsto a + bx + cy$是线性的且是满射。因此每个值被取到$p^2$次。如果$\Phi$遍历所有矩阵，那么$\Phi(v)$就遍历$\mathbb{F}_p$上所有$p^{mn}$矩阵，且每个矩阵出现同样多次。因此，$\Phi$中在$v$处秩为$n - r$的部分是$N_{n - r}/p^{mn}$。对$p^2$个点求和即得所证结论。这些点并不独立，但和的平均等于平均的和。
2. 只有一个秩为$0$的矩阵。可逆矩阵的第一列不为$0$，第二列也不是第一列的倍数。因此$N_2 = (p^2 - 1)(p^2 - p)$，且$N_1 = p^4 - 1 - N_2 = (p^2 - 1)(p + 1)$。秩为$0, 1, 2$的平均值分别为$N_2/p^2$、$N_1/p^2$和$1/p^2$：

   | $p$ | 秩$0$ | 秩$1$ | 秩$2$ |
   | --- | --- | --- | --- |
   | $3$ | $5.333$ | $3.556$ | $0.111$ |
   | $5$ | $19.200$ | $5.760$ | $0.040$ |
   | $7$ | $41.143$ | $7.837$ | $0.020$ |

3. 函数`TestRandom`在`examples/G13/modules`中使用了函数`Strata`。固定种子运行一次得到这些均值：

   | $p$ | 秩$0$ | 秩$1$ | 秩$2$ |
   | --- | --- | --- | --- |
   | $3$ | $5.346$ | $3.534$ | $0.121$ |
   | $5$ | $19.241$ | $5.715$ | $0.044$ |
   | $7$ | $41.167$ | $7.811$ | $0.022$ |

   它们都接近第二部分的平均值。
:::

::: solution exr:qcoh-hom
1. 该命题是局部性质。因此设$\mathcal{O}_X^m \to \mathcal{O}_X^n \to \mathcal{F} \to 0$正合。从$\mathcal{F}$到$\mathcal{G}$在开集上的态射，就是满足与$\mathcal{O}^m \to \mathcal{O}^n$复合后为$0$的、从$\mathcal{O}^n$出发的态射。从$\mathcal{O}^n \to \mathcal{G}$出发的态射是一族$n$个截面。所以
   $$ 0 \to \mathcal{H}om(\mathcal{F}, \mathcal{G}) \to \mathcal{G}^n \to \mathcal{G}^m $$
   正合。准相干层之间态射的核是准相干的（@prop:qcoh-operations）。
2. 在局部诺特方案上，相干层是有限表示的。由第1部分，该层在局部上是相干层$\mathcal{G}^n$的准相干子模。因此它是相干的。
3. 在$D(f)$上的态射$\mathcal{O}^{(\mathbb{N})} \to \mathcal{O}$是$\mathbb{Z}[1/f]$中元素组成的序列。因此，在$X$上的截面是$P = \prod_{\mathbb{N}}\mathbb{Z}$，在$D(2)$上的截面是$\prod_{\mathbb{N}}\mathbb{Z}[1/2]$。序列$(1/2^n)_n$不在$P[1/2]$中，因为$2$的任何次幂都无法清除所有分母。由@thm:qcoh-affine的第3部分可知，该层不是准相干的。
:::

::: solution exr:qcoh-projection-formula
1. $f_\ast\mathcal{F}$的恒等自同态属于一个态射$f^\ast f_\ast\mathcal{F} \to \mathcal{F}$（@prop:qcoh-adjunction）。因此我们有
   $$ f^\ast(f_\ast\mathcal{F} \otimes \mathcal{E}) \cong f^\ast f_\ast\mathcal{F} \otimes f^\ast\mathcal{E} \to \mathcal{F} \otimes f^\ast\mathcal{E} , $$
   而伴随给出了这个态射。它把$s \otimes e$映到$s \otimes f^\ast e$。要证明它是同构，我们可以把$Y$换成使$\mathcal{E}$自由的开集，并把$X$换成它的原像。两边都与$\mathcal{E}$中的有限直和交换。因此可以取$\mathcal{E} = \mathcal{O}_Y$，此时该态射就是$f_\ast\mathcal{F}$的恒等映射。
2. 设$\mathcal{F} = \mathcal{O}$。我们有$f_\ast\mathcal{O} = \mathcal{O}$，因为在$\mathbb{P}^n_{A_g}$上，函数在每个$g \in A$下都是$A_g$（@prop:schm-projective-functions）。因此$f_\ast f^\ast\widetilde{P} \cong \widetilde{P}$，且截面是$P$。
3. 这里$j_\ast\mathcal{O}_U = \mathcal{O}$（见@sec:qcoh-ideals第4题）。因此左边是$\kappa(0) \ne 0$。$\kappa(0)$在$U$上的限制是$0$。因此右边是$0$。层$\kappa(0)$不是局部自由的。
:::

::: solution exr:qcoh-infinite-union
1. 在$D(f)$上，$f_\ast\mathcal{O}_X$的截面是$\prod_n \mathbb{Z}[1/f]$。和在@exr:qcoh-hom的解答中一样，序列$(1/2^n)_n$在$D(2)$上不属于$\left(\prod_n \mathbb{Z}\right)[1/2]$。因此该层不是准相干的。
2. 这个态射不是准紧的，因为仿射方案$\operatorname{Spec}\mathbb{Z}$的原像$X$是无穷多个非空开集的不交并。它是准分离的：对仿射开集$V, W \subseteq X$，每个$V \cap X_n$和$W \cap X_n$都是仿射的，且只有有限多个非空；另外，$\operatorname{Spec}\mathbb{Z}$中仿射开集的交集也是仿射的。
3. 是的，$\operatorname{Spec}\mathbb{Z}$上的截面是$M = \prod_n \mathbb{Z}/2$。对偶数$f \neq 0$，$D(f)$上的截面是$0$，$M_f = 0$也成立。对奇数$f$，两者都是$M$，因为$f$在$\mathbb{Z}/2$上作用为恒等映射。对$f = 0$，两者都是$0$。因此，@thm:qcoh-affine的条件对集合$D(f)$成立，该层是$\widetilde{M}$。所以，@thm:qcoh-direct-image的假设对单个层来说并非必要。
:::

::: solution exr:qcoh-large-degrees
1. $S$中所有次数都至少为$0$。因此对$d \ge e$有$S_cM_d \subseteq M_{c + d} \subseteq M_{\ge e}$。到层的函子是正合的，所以$M_{\ge e}$的层是$\widetilde{M}$的子模。在$U_i$上，满足$m \in M_d$的截面$m/x_i^d$也等于$x_i^rm/x_i^{d + r}$，且对$d + r \ge e$有$x_i^rm \in M_{\ge e}$。因此两者在$U_i$上的截面相同。
2. 若对$d \ge e$有$M_d = 0$，则$M_{\ge e} = 0$，且由第1部分得$\widetilde{M} = 0$。反之，设$\widetilde{M} = 0$，则对所有$i$有$M_{(x_i)} = 0$。$M_{x_i}$中次数为$d$的部分是$x_i^dM_{(x_i)}$，故$M_{x_i} = 0$。设$m_1, \dots, m_q$是$M$的次数为$d_1, \dots, d_q$的齐次生成元。存在一个$r \ge 1$，使得对所有$i$和$l$都有$x_i^rm_l = 0$。$M_d$中每个元素都是$A$上乘积$x^am_l$与$|a| = d - d_l$的线性组合。若$d - d_l > (n + 1)(r - 1)$，则$a$中某个指数至少为$r$，该乘积为$0$。因此，对所有充分大的$d$有$M_d = 0$。
3. 理想$(x_0)$和$(x_0^2, x_0x_1)$在所有次数$d \ge 2$上相同，但在次数$1$上不同。两者都给出点$(0 : 1)$。对于第二个结论，令$M = \bigoplus_{e \ge 0} S/(x_0, \dots, x_n)$，其中编号为$e$的直和项放在次数$e$中。每个$x_i$都消去$M$，所以$\widetilde{M} = 0$。但对所有$d \ge 0$都有$M_d = A$，而当$A \ne 0$时这不是$0$。
:::

::: solution exr:qcoh-many-extensions
1. 设$\mathfrak{m} = (x, y)$。对每个$n \ge 0$，理想$\mathfrak{m}^n$对应的层是相干的。在$D(x)$和$D(y)$上，该理想包含一个单位，因此它在$U$上的限制是$\mathcal{O}_U$。原点处的纤维是$\mathfrak{m}^n/\mathfrak{m}^{n + 1}$，以次数为$n$的$n + 1$个单项式为基。因此各层在原点的秩不同，没有两个层同构。
2. 伴随给出了一个态射 $\mathcal{E} \to j_\ast(\mathcal{E}|_U)$。它在 $X$ 上是局部的，是否为同构，因此我们可以限制到一个集合 $D(f)$，使得 $\mathcal{E}$ 是自由的。由有限直和可知，情形 $\mathcal{E} = \mathcal{O}$ 足够。然后该命题在 $\mathcal{O}(D(f) \cap U) = A_f$ 中成立，借助 $A = k[x, y]$。集合 $D(f) \cap U$ 是 $D(fx) \cup D(fy)$。因此截面在域 $k(x, y)$ 中是 $A_{fx} \cap A_{fy}$。令 $a/x^n = b/y^m$ 且满足 $a, b \in A_f$。则 $y^ma = x^nb$ 在唯一分解整环 $A_f$ 中成立。在其中，$x$ 是素元或单位，若为素元，则它不整除 $y$。所以 $x^n$ 整除 $a$，该元素属于 $A_f$。

   如果$\mathcal{E}$和$\mathcal{E}'$是同一个层$\mathcal{G}$在$U$上的两个扩张，且两者均为有限秩的局部自由层，则二者都同构于$j_\ast\mathcal{G}$。
:::

::: hint exr:qcoh-curve-splitting
对于第3部分，从$z$处各茎上的线性映射出发，构造态射$\mathcal{F} \to i_{z\ast}T_z$。闭点处的局部环是离散赋值环，而在这些环中，挠部分会分裂出去。
:::

::: solution exr:qcoh-curve-splitting
闭点$z$不是生成点$\eta$。因此$\mathcal{O}_{X, z}$是诺特整环，还是整闭的，且它的维数为$1$。由@thm:dede-dvr可知，它是离散赋值环，因此是主理想整环。

1. 设$U = \operatorname{Spec} A$和$M = \Gamma(U, \mathcal{F})$。若对某个$a \ne 0$在$A$中有$am = 0$，则称$m \in M$为挠元素。挠元素构成子模$M'$。对于$f \ne 0$，有$(M_f)' = (M')_f$：若$a/f^i$乘$m/f^j$和$a \ne 0$为零，则对某个$l$，有$f^lam = 0$，所以$m \in M'$。对每个非空开集$V$，令$\mathcal{T}(V)$为$\mathcal{F}$在$V$上、在$\eta$处的芽为$0$的所有截面之集。这是个子层，且在仿射$U$上它就是挠子模。所以由@thm:qcoh-affine的第3部分，$\mathcal{T}$是拟相干层。又因$X$是诺特环，它是有限生成的。同理，对每个点$x$，$\mathcal{T}_x$是$\mathcal{F}_x$的挠子层。所以$\mathcal{F}/\mathcal{T}$的茎都是有限生成且无挠的。在$\eta$处，茎是向量空间；在$z$处，它是主理想整环上的模，因此由@cor:snf-torsion-free知它是自由的。由@prop:qcoh-free-modules知$\mathcal{F}/\mathcal{T}$是局部自由的。
2. 我们有$\mathcal{T}_\eta = 0$。因此$\mathcal{T}$的支集是不含$\eta$的闭集（@thm:qcoh-semicontinuous）。它只有有限多个不可约分支，且因$\dim X = 1$，其中每个分支都是闭点。令$z_1, \dots, z_q$为这些点。到各茎的映射给出从$\mathcal{T}$到各$i_{z_l\ast}T_{z_l}$的直和的态射。在$z_l$处，天穹层的茎是$T_{z_l}$，而在$z_l$以外的点处是$0$，因为$z_l$是闭集。因此该态射在每个茎上都是同构。
3. 由@cor:snf-torsion-split可知，存在一个线性映射$r_z : \mathcal{F}_z \to T_z$，它在$T_z$上是恒等映射。对于每个包含$z$的开集$V$，映射$s \mapsto r_z(s_z)$给出一个态射$\mathcal{F} \to i_{z\ast}T_z$。对$z_1, \dots, z_q$的求和是一个态射$r : \mathcal{F} \to \mathcal{T}$，根据第2部分。它在$\mathcal{T}$上是恒等映射，因为它在所有茎上都是恒等映射。因此$\mathcal{F} = \mathcal{T} \oplus \ker r$，且$\ker r \cong \mathcal{F}/\mathcal{T}$。
4. 设$A = k[t^2, t^3]$，且$\mathfrak{m} = (t^2, t^3)$。由$\mathfrak{m}$构成的层没有挠。它在一般点处的秩是$1$。$\mathfrak{m}$处的纤维是$\mathfrak{m}/\mathfrak{m}^2$，其中$\mathfrak{m}^2 = (t^4, t^5, t^6)$。所以该处的秩是$2$，且该层不是局部自由的。
:::

::: hint exr:qcoh-line-bundles-sum
在第4部分中假设关系$\sum c_i s^{d_i}e_i \in sM_1$。取$l$，使$c_l \ne 0$且$d_l$尽可能大，并把$e_l$换成$\sum c_i t^{d_l - d_i}e_i$。
:::

::: solution exr:qcoh-line-bundles-sum
1. 环$\Gamma(U_0, \mathcal{O}) = k[t]$是主理想整环。模$M_0$是有限生成的（@prop:qcoh-finite-type），且它的局部化是秩为$r$的自由模。所以它无挠，由@cor:snf-torsion-free知它是自由模。$M_1$在$k[s]$上同理。此外，$L = M_0[1/t] = M_1[1/s]$是$R = k[t, 1/t]$上的秩为$r$的自由模。
2. 由于$e \in M_1[1/s]$，对所有充分大的$d$，有$s^de \in M_1$。若$s^de \in M_1$，则也有$s^{d + 1}e \in M_1$。设$e$在$M_1$的一个基下的坐标为$u_1, \dots, u_r \in R$。某个$u_i$不等于$0$。若$d$为负且$|d|$很大，则$s^du_i$不在$k[s]$中。所以存在最小的$d$。
3. 设$g_1, \dots, g_r$是$M_1$的基。设$C$是$R$上的矩阵，它在给定基下表示$e_1, \dots, e_r$。这两组基都是$L$在$R$上的基。所以$\det C$是$R$中的单位，即$\det C = cs^{N}$，其中$c \in k^\times$且$N \in \mathbb{Z}$。对$M_0$的另一个基，行列式乘以$k[t]$中的单位，它属于$k^\times$。所以$N$与基的选择无关。$h_i = s^{d_i}e_i$属于$M_1$，它们的矩阵元素在$k[s]$中，行列式为$cs^{N + \sum d_i}$。所以对每个基都有$\sum d_i \ge -N$。有下界的非空整数集有最小元。
4. 假设$\sum c_ih_i \in sM_1$，其中$c_i \in k$，且并非所有$0$。取$l$和$c_l \ne 0$，使得在满足$c_i \ne 0$的所有$d_i$中，$d_l$尽可能大。设
   $$ e_l' = \sum_{c_i \neq 0} c_i\,t^{d_l - d_i}\,e_i . $$
   指数至少为$0$，所以$e_l' \in M_0$。$e_l$的系数是$c_l \ne 0$。所以$e_l'$和其余的$e_i$是$M_0$的一组基。但是$s^{d_l}e_l' = \sum c_is^{d_i}e_i \in sM_1$，所以$s^{d_l - 1}e_l' \in M_1$和$\delta(e_l') < d_l$。新的基的和更小，矛盾。所以$h_i$在$M_1/sM_1$（域$k$上的$r$维向量空间）中是线性无关的。因此$h_i$的矩阵在$s = 0$处可逆。它的行列式$cs^{N + \sum d_i}$在$s = 0$处不是$0$，所以$N + \sum d_i = 0$，而行列式是常数$c \ne 0$。所以$h_1, \dots, h_r$是$M_1$的一组基。
5. 存在性。在$U_0$上，层$\mathcal{E}$有基$e_i$；在$U_1$上，它有基$s^{d_i}e_i = t^{-d_i}e_i$。所以它是这些元素生成的子模$\mathcal{L}_i$的直和。层$\mathcal{O}(m)$在$U_0$上有基$x_0^m$，在$U_1$上有基$x_1^m = t^mx_0^m$。所以$\mathcal{L}_i \cong \mathcal{O}(-d_i)$，且$m_i = -d_i$。

   唯一性。由@thm:qcoh-sections，$\Gamma(\mathbb{P}^1_k, \mathcal{E}(j))$的维数是$h(j) = \sum_i \max(m_i + j + 1, 0)$。对$g(u) = \max(u + 1, 0)$，数$g(u) - 2g(u - 1) + g(u - 2)$当$u = 0$时等于$1$，对所有其他整数$u$等于$0$。所以$h(j) - 2h(j - 1) + h(j - 2)$是满足$m_i = -j$的$i$的个数。层决定了$h$，而$h$决定了各$m_i$到重新排序为止。
:::
