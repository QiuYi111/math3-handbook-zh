---
title: 答案与解法
---

## 自我检测

::: answer chk:rgal-opening
1. $s_1 r = \begin{pmatrix} \tfrac{1}{2} & \tfrac{\sqrt{3}}{2} \\ \tfrac{\sqrt{3}}{2} & -\tfrac{1}{2} \end{pmatrix}$将顶点$2$（位于$(-\tfrac{\sqrt{3}}{2}, -\tfrac{1}{2})$处）映到自身：$r$把$2$移到$3$，$s_1$又把$3$移回$2$。这就是$s_2$。
2. 迹是$3, 0, 0, 1, 1, 1$在$1, r, r^2, s_1, s_2, s_3$上的值。迹计算的是那些$g$保持不变的顶点数量。
3. 是的，因为$\det$是乘法的。它在旋转时取值为$1$，在反射时取值为$-1$，因此它是顶点排列的符号。
:::

::: answer chk:rgal-examples
1. 它是$0$，因为$gx = x$迫使$g = 1$。
2. $r^2 = -I$，所以$r^2 s = \operatorname{diag}(-1, 1)$，关于竖直轴的反射。它使竖直线上的每个点保持不变，并且也将水平线映射到自身。
3. 次数是 $4$。一组基是 $e_1 - e_2$，$e_2 - e_3$，$e_3 - e_4$，$e_4 - e_5$。
:::

::: answer chk:rgal-intertwiners
1. $f$是线性的，且$f(\rho(\sigma)x) = f(x)$因为排列保持和，这是目标上的平凡作用。核是$V_0$。
2. 当$6 \mid 2j$，即$j \in \{0, 3\}$时，$\zeta^{2j} = 1$。其核为$\{1, g^3\}$。
3. 是的。不变直线会是$s = \operatorname{diag}(1, -1)$的特征直线，因此是$e_1$或$e_2$的直线。但$r$交换这两条直线。
:::

::: answer chk:rgal-modules
1. 元素$c = \sum_g g$对所有$h$都满足$hc = \sum_g hg = c = ch$。所以$v \mapsto cv$与每个$\rho(h)$都可交换，而且它是线性的。
2. $Z(S_3) = \{1\}$，因为除了$1$以外，没有元素与$r$、$s_1$、$s_2$、$s_3$都可交换。所以它以标量$1$作用。
3. @sec:rgal-intertwiners的基$(1, -i)$、$(1, i)$。旋转变为$\operatorname{diag}(i, -i)$。
:::

::: answer chk:rgal-constructions
1. $\operatorname{diag}(i, -i)$的逆转置是$\operatorname{diag}(-i, i)$。
2. 次数是 $2^3 = 8$，在 $r$ 处的迹是 $(-1)^3 = -1$。
3. $g \cdot \operatorname{id} = \rho(g)\operatorname{id}\rho(g)^{-1} = \operatorname{id}$.
:::

::: answer chk:rgal-invariants
1. $S_3$作用于$6$个有序对，只有一个轨道，因为任意一对都能移到任何另一对，且稳定子平凡。所以维数为$1$。
2. $V^G = 0$，因为$r$在平面上没有特征值$1$。
3. 四，由$a \mapsto \pm 1$和$b \mapsto \pm 1$得出。
:::

::: answer chk:rgal-small
1. $g \mapsto 1, i, -1, -i$。忠实的是$g \mapsto i$和$g \mapsto -i$。
2. $sr = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \operatorname{diag}(\omega, \omega^2) = \begin{pmatrix} 0 & \omega^2 \\ \omega & 0 \end{pmatrix}$.
3. $0$，$e_1$的直线，以及$\mathbb{F}_2^2$。
:::

## 练习题

::: solution exr:rgal-cyclic-shift
1. $g$是置换矩阵，在$(1, 0), (2, 1), (3, 2), (0, 3)$处填$1$；$g^2$交换$e_0, e_2$和$e_1, e_3$；$g^3$是$g$的转置。$1, g, g^2, g^3$的迹是$4, 0, 0, 0$。
2. $gu_\lambda = \sum_i \lambda^{-i}e_{i+1} = \sum_j \lambda^{-(j-1)}e_j = \lambda u_\lambda$，其中允许下标平移，因为$\lambda^{-4} = 1$。
3. 四个向量$u_1, u_i, u_{-1}, u_{-i}$是$g$的特征向量，具有不同的特征值，因此构成一组基。每个向量张成一条被$g$保持的直线，因而也被$C_4$所保持。
:::

::: solution exr:rgal-determinant
$\det\rho(gh) = \det(\rho(g)\rho(h)) = \det\rho(g)\det\rho(h)$，且$\det\rho(g) \ne 0$，所以$g \mapsto \det\rho(g)$是同态$G \to k^{\times}$。对三角形的情形，旋转的行列式为$1$，反射的行列式为$-1$，因此它就是符号。对$S_n$的置换矩阵，一个对换的行列式为$-1$，因为它交换了$I$的两列。对换生成$S_n$，所以$\det P(\sigma) = \operatorname{sgn}(\sigma)$。
:::

::: solution exr:rgal-regular-c3
在基$1, g, g^2$下，元素$g$满足$1 \mapsto g \mapsto g^2 \mapsto 1$，因此$\rho_{\mathrm{reg}}(g) = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}$，$\rho_{\mathrm{reg}}(g^2)$是它的平方，且$\rho_{\mathrm{reg}}(1) = I$。置换$(1\ 2\ 3)$满足$e_1 \mapsto e_2 \mapsto e_3 \mapsto e_1$，得到相同的矩阵。因此满足$g^{j} \mapsto e_{j+1}$的线性映射是双射的交织映射。
:::

::: solution exr:rgal-q8-check
1. $I_i^2 = \operatorname{diag}(-1, -1)$、$J^2 = -I$和$K^2 = \operatorname{diag}(i^2, i^2) = -I$。产物是$I_iJ = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix} = K$和$JI_i = \begin{pmatrix} 0 & -i \\ -i & 0 \end{pmatrix} = -K$。
2. 矩阵$\pm I$和$\pm I_i$是对角矩阵且互不相同，矩阵$\pm J$和$\pm K$的对角线元素为零且元素互不相同。由第一部分可知，$JK = I_i$、$KJ = -I_i$、$KI_i = J$和$I_iK = -J$。这些规则结合平方运算，可得到$Q_8$中的每一个乘积，且矩阵遵循相同的规则，因此该映射是同态。由于八个矩阵互不相同，该映射是一一对应的。
3. 不变直线是$I_i = \operatorname{diag}(i, -i)$的特征直线，因此它是$e_1$或$e_2$的直线。但$J$会交换这两条直线。
:::

::: solution exr:rgal-kernel-image
1. 若$v - v' \in U$，则$\rho(g)v - \rho(g)v' \in U$，因此类$\rho(g)v + U$与$v$的选择无关。该映射是线性的，规则$\rho(gh) = \rho(g)\rho(h)$和$\rho(1) = I$传递到各类。
2. 映射$\bar f(v + \ker f) = f(v)$是线性双射$V/\ker f \to \operatorname{im} f$，由线性代数的第一同构定理可得。它是交织映射，因为$\bar f(g(v + \ker f)) = f(\rho(g)v) = \sigma(g)f(v)$。
3. 由@prop:rgal-kernel-image可知，$\ker f$是$0$或$V$，且$\operatorname{im} f$是$0$或$W$。若$f \ne 0$，则$\ker f \ne V$，因此$\ker f = 0$，进而$\operatorname{im} f \ne 0$，所以$\operatorname{im} f = W$。于是$f$是双射，其逆是一个 intertwining 映射，由@prop:rgal-kernel-image可知。
:::

::: solution exr:rgal-dual-tensor-hom
1. 在基下，$g$把$m \times n$矩阵$F$映为$\sigma(g)F\rho(g^{-1})$。$E_{ij}$在$\sigma(g)E_{ij}\rho(g^{-1})$中的系数是$\sigma(g)_{ii}\rho(g^{-1})_{jj}$。对$i$和$j$求和得$\operatorname{tr}\sigma(g) \cdot \operatorname{tr}\rho(g^{-1})$。
2. 设$e_1, \dots, e_n$是一组基，其对偶基为$e_i^{*}$，并设$t = \sum_i e_i^{*} \otimes e_i$。则$\Phi(t)(v) = \sum_i e_i^{*}(v)e_i = v$，所以$\Phi(t) = \operatorname{id}$。由于$g\operatorname{id} = \rho(g)\rho(g)^{-1} = \operatorname{id}$，且$\Phi$是交织双射，故$gt = t$。
:::

::: solution exr:rgal-linear-d4-q8
对于$D_4$，$srs^{-1}r^{-1} = r^{-2} = r^2$，所以$r^2 \in D_4'$。子群$N = \{1, r^2\}$是中心的，因此是正规的。在$D_4/N$中，像$\bar r$和$\bar s$可交换，因为它们的交换子是$\bar r^2 = 1$，且生成了它。所以$D_4/N$是阿贝尔群，$D_4' \subseteq N$由A3，@prop:hom-abelianization，和$D_4' = N$得出。商群的阶为$4$，其元素$\bar r, \bar s, \bar r\bar s$的平方为$1$，因此它是$C_2 \times C_2$。它的线性特征标是四个映射$\bar r \mapsto \pm 1$、$\bar s \mapsto \pm 1$，由@prop:rgal-linear-abelianization可知，这些给出了$D_4$的四个线性特征标。

对$Q_8$，$iji^{-1}j^{-1} = ij(-i)(-j) = (ij)^2 = k^2 = -1$，所以$-1 \in Q_8'$。子群$\{\pm 1\}$是中心的；在商群中，由于$ji = -k$，有$\bar i\bar j = \bar k = \bar j\bar i$。所以商群是阿贝尔群，$Q_8' = \{\pm 1\}$，且$Q_8/Q_8'$的阶为$4$，满足$\bar i^2 = \bar j^2 = 1$。它是$C_2 \times C_2$，并且$Q_8$有四个线性特征标，其中$i \mapsto \pm 1$和$j \mapsto \pm 1$。
:::

::: solution exr:rgal-standard-s4
设$U \ne 0$是$V_0$的一个子表示，$w \in U$且$w \ne 0$。$w$的坐标之和为$0$，且不全是$0$，所以它们不全相等：存在$w_i \ne w_j$使$i, j$。对换$(i\ j)$交换坐标$i$和$j$，所以$w - (i\ j)w = (w_i - w_j)(e_i - e_j)$。它属于$U$，所以$e_i - e_j \in U$。置换$\pi$把$e_i - e_j$映为$e_{\pi(i)} - e_{\pi(j)}$，所以每个$e_a - e_b$都属于$U$。这些向量张成$V_0$，所以$U = V_0$。该论证对每个$n \ge 2$、在每个特征不整除$n$的域上都成立。对“不全相等”这一步，这个条件是必要的：如果特征整除$n$，则$(1, \dots, 1) \in V_0$。
:::

::: solution exr:rgal-tensor-square
1. 交换$\tau$与$g$，因此由@prop:rgal-kernel-image可知$\mathrm{Sym}$和$\mathrm{Alt}$是子表示。根据A2，@prop:wedge-tensor-square与$V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$作为向量空间相等，因此作为表示也相等。
2. 设$A = \rho(g)$，$T = A \otimes A$。$T$在$V \otimes V$上的迹是$(\operatorname{tr}A)^2$。$\tau T$的迹是$\sum_{i, j} (\tau T)_{(i,j),(i,j)} = \sum_{i,j} a_{ji}a_{ij} = \operatorname{tr}(A^2)$。在$\mathrm{Sym}$上，$\tau T = T$；在$\mathrm{Alt}$上，$\tau T = -T$。所以$\operatorname{tr}T|_{\mathrm{Sym}} + \operatorname{tr}T|_{\mathrm{Alt}} = (\operatorname{tr}A)^2$，且$\operatorname{tr}T|_{\mathrm{Sym}} - \operatorname{tr}T|_{\mathrm{Alt}} = \operatorname{tr}(A^2)$。因此$\mathrm{Sym}$上的迹是$\tfrac{1}{2}((\operatorname{tr}A)^2 + \operatorname{tr}A^2)$，$\mathrm{Alt}$上的迹是$\tfrac{1}{2}((\operatorname{tr}A)^2 - \operatorname{tr}A^2)$。
3. 对于三角形，$(\operatorname{tr}, \operatorname{tr}(g^2))$在$1$处为$(2, 2)$，在$r$处为$(-1, -1)$，在$s_1$处为$(0, 2)$。在$\mathrm{Sym}$上的迹是$3, 0, 1$，在$\mathrm{Alt}$上的迹是$1, 1, -1$，如@sec:rgal-constructions所示。
:::

::: solution exr:rgal-lift-s4
1. 表示$\rho$若满足$N \subseteq \ker\rho$，则在$N$的陪集上为常数，因此$\bar\rho(gN) = \rho(g)$是良定义的；又因$\rho$是同态，它也是同态。这给出提升的逆过程。两个表示有相同的空间和相同的映射集合$\rho(g)$，因此有相同的子表示，且其中一个不可约当且仅当另一个不可约。
2. 映射$S_4 \to S_3$把$(1\ 2)$映为对换，把$(1\ 2\ 3)$映为$3$-循环，把$(1\ 2)(3\ 4)$映为$1$，把$(1\ 2\ 3\ 4)$映为对换，因为它交换$\{12|34\}$与$\{14|23\}$，并保持$\{13|24\}$不变。迹分别为$0$、$-1$、$2$、$0$。映射$V$不是忠实的，因为它的核是$V_4$。由第1部分和@prop:rgal-s3-irreducible可知它不可约。
:::

::: solution exr:rgal-cube-diagonals
测试`TestCubeDiagonals`在`examples/A8/fingroup/fingroup_test.go`中做这件事。它列出$[-1, 1]^3$的$8$个顶点，并把两个转向写成顶点的置换。然后`Closure`找出$24$个旋转。每条对角线用第一个坐标为$1$的顶点来命名。旋转把$v$的对角线送到其像的对角线。`CheckRep`用两个$4 \times 4$矩阵作为生成元，得到全部$24$个矩阵，并确认这是一个表示。这些$24$个矩阵互不相同，正如@sec:rgal-examples所证明的。迹就是固定对角线的个数。迹在单位元处为$4$，只出现一次；在关于相对棱中点连线的半转处为$2$，出现六次。它在三次转处为$1$，出现八次；在六个四分之一转和三个关于对面轴的半转处为$0$，出现九次。
:::

::: solution exr:rgal-lean-inverse
```lean
import Mathlib

example {k G V : Type*} [CommRing k] [Group G] [AddCommGroup V] [Module k V]
    (ρ : Representation k G V) (g : G) : ρ g⁻¹ * ρ g = 1 := by
  rw [← map_mul, inv_mul_cancel, map_one]
```
第一次改写把$\rho(g^{-1})\rho(g)$变为$\rho(g^{-1}g)$，第二次把$g^{-1}g$变为$1$，第三次用到$\rho(1) = 1$。
:::

::: solution exr:rgal-abelian-closed
1. 若$\dim V = 1$，则每一个非零向量都成立。否则，若集合中的每一个映射都是数量乘法，则任意$v \ne 0$均可成立。若不然，设$T$为集合中一个不是数量乘法的映射。它有一个特征值$\lambda$，因为$k$是代数闭域，且$E = \ker(T - \lambda I)$满足$0 \ne E \ne V$。对$S$在集合中及$v \in E$，有$TSv = STv = \lambda Sv$，因此$SE \subseteq E$。由归纳法可知，这些映射在$E$上的限制有公共特征向量，且该特征向量也在$V$中。
2. 设$V$不可约。映射$\rho(g)$互相交换，因此有公共特征向量$v$，且$v$张成的直线是子表示。所以$V$就是这条直线。
3. $A = \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$在$\mathbb{F}_2$上满足$A^2 = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$和$A^3 = I$，所以$g \mapsto A$是一个表示。它的特征多项式是$x^2 + x + 1$，在$\mathbb{F}_2$中没有根，因此$A$没有特征向量，也没有不变直线。所以这个表示不可约，次数为$2$；而第2部分在域$\mathbb{F}_2$上不成立，因为该域不是代数闭域。
:::

::: solution exr:rgal-p-group
1. 因为$k$的特征是$p$，它在$\mathbb{F}_p$上成立。有限多个向量$gv$的张成空间$W$在$\mathbb{F}_p$上的维数是$d \ge 1$，所以$|W| = p^d$。每个$\rho(h)$都是$\mathbb{F}_p$-线性的，并置换向量$gv$，因此把$W$映到自身，而$G$作用在集合$W$上。
2. 由A3，@prop:act-fixed-points-mod-p，$|W^G| \equiv |W| = p^d \equiv 0 \pmod p$。向量$0$固定不动，所以$|W^G| \ge 1$，进而$|W^G| \ge p \ge 2$。因此存在固定向量$w \ne 0$，且$w \in V^G$。
3. 若$V$不可约，则$V^G$是非零子表示，所以$V = V^G$，且每个$g$在$V$上都是恒等作用。于是每条直线都是子表示，所以$\dim V = 1$，且$V$是平凡表示。
:::

::: solution exr:rgal-faithful-cyclic
设$\rho$忠实且不可约。由@thm:rgal-abelian-degree-one，它的次数为$1$，所以$\rho$是单同态$G \to \mathbb{C}^{\times}$，且$H = \rho(G)$有$m = |G|$个元素。由拉格朗日定理，每个$z \in H$都有$z^m = 1$。多项式$z^m - 1$恰有$m$个根$e^{2\pi i j/m}$。因此$H$就是这些根组成的集合，它是由$e^{2\pi i/m}$生成的循环群，所以$G \cong H$是循环群。反之，$C_n$有忠实表示$g \mapsto \zeta$，所以每个循环群都有忠实表示。
:::

::: solution exr:rgal-klein-f2
1. $\mathrm{GL}_2(\mathbb{F}_2)$有$6$个元素：$I$、给出的三个矩阵，以及$\begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$和$\begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$。后两个元素的阶为$3$，如@exr:rgal-abelian-closed所示。给出的三个矩阵平方都得到$I$。对其中任意两个矩阵，它们的乘积是阶为$3$的元素之一；交换乘法顺序则得到其逆元，即另一个阶为$3$的元素。所以没有两个元素可交换。
2. 同态把$a$和$b$映成平方为$I$的可交换矩阵。由第1部分，对$(\rho(a), \rho(b))$只有$(I, I)$，或$(t, I)$、$(I, t)$、$(t, t)$四种情形，其中后三种对应三个矩阵之一$t$。每一对都给出同态，因为$C_2 \times C_2$只要求$a^2 = b^2 = 1$和$ab = ba$。这样共有$1 + 3 \cdot 3 = 10$个。
3. 设$t \ne I$满足$t^2 = I$。在$\mathbb{F}_2$上，$(t - I)^2 = t^2 - I = 0$，所以$t - I$的秩为$1$，其核是直线$L_t$，这是$t$唯一的特征直线。因此非平凡同态保持$L_t$，不保持其他直线，且$L_t$没有不变补空间。等价表示有相同的核，而核是阶为$2$的三个子群之一：$\langle b \rangle$、$\langle a \rangle$或$\langle ab \rangle$。核相同的两个表示，区别在于$t$的选取；三个矩阵$t$在$\mathrm{GL}_2(\mathbb{F}_2)$中共轭，因为该群作用在三个非零向量上如$S_3$。所以恰有$3$个等价类。
:::

::: solution exr:rgal-schur1905
1. $P$的核是$\mathbb{C}^m$的子空间，被每个$\rho(g)$保持，因为$P\rho(g)v = \sigma(g)Pv$。同样，$P$的像被每个$\sigma(g)$保持。由不可约性，$\ker P$是$0$或$\mathbb{C}^m$，且$\operatorname{im}P$是$0$或$\mathbb{C}^n$。若$P \ne 0$，则$P$是双射，所以$m = n$，且$P$可逆。若$\sigma = \rho$，设$c$是$P$的一个特征值。则$P - cI$满足同样的条件且不可逆，所以$P - cI = 0$。
2. 对$h \in G$，有$\sigma(h)P = \sum_g \sigma(hg)X\rho(g^{-1})$。令$g' = hg$，则$g^{-1} = g'^{-1}h$。于是$\sigma(h)P = \sum_{g'} \sigma(g')X\rho(g'^{-1})\rho(h) = P\rho(h)$。
3. 取$X = E_{jk}$。$P = \sum_g \sigma(g)E_{jk}\rho(g^{-1})$的$(i, l)$位置元素是$\sum_g \sigma(g)_{ij}\rho(g^{-1})_{kl}$。若$\rho$与$\sigma$不等价，则$P$不可逆，所以$P = 0$。若$\sigma = \rho$，则$P = cI$，进而$mc = \operatorname{tr}P = \sum_g \operatorname{tr}(E_{jk}) = |G|\delta_{jk}$。因此$(i, l)$位置元素是$c\delta_{il} = \tfrac{|G|}{m}\delta_{il}\delta_{jk}$。这些是矩阵元素的正交关系，是第3章的开头。
:::

::: solution exr:rgal-q8-real
1. 设$U \ne 0$为子表示，且$u \in U$满足$u \ne 0$。则$u, iu, ju, ku \in U$。右乘$u$是$\mathbb{H}$上的可逆$\mathbb{R}$-线性映射，因为$u$的逆是$\bar u/|u|^2$；它把基$1, i, j, k$映为$u, iu, ju, ku$。所以这四个元素张成$\mathbb{H}$，从而$U = \mathbb{H}$。
2. 右乘映射$x \mapsto xq$与左乘映射可交换，因为乘法满足结合律，所以它是交织映射。反之，设$f$是交织映射，且$q = f(1)$。则$f(i) = f(i \cdot 1) = iq$，$f(j) = jq$，$f(k) = kq$，所以由线性性得$f(x) = xq$。右乘映射构成一个环，同构于$\mathbb{H}^{\mathrm{op}} \cong \mathbb{H}$（由$x \mapsto \bar x$），这是非交换的除环。在$\mathbb{R}$上，Schur 引理给出除环，但不一定总是$\mathbb{R}$。
3. 由A6，@prop:artw-rq8，即$\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$；它有五个单模：四个维数为$1$，一个维数为$\mathbb{H}$。由@thm:rgal-modules，$Q_8$在$\mathbb{R}$上有五个不可约表示：四个线性特征标满足$i, j \mapsto \pm 1$，以及第1部分中次数为$4$的表示$\mathbb{H}$。
:::
