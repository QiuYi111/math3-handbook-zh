---
title: 答案与解法
---

## 自我检测

::: answer chk:drvf-opening
1. 具有$sa = -a$的元素是$(u, -u)$。对于$a' = (x, y)$、$sa' - a' = (y - x, x - y)$，这就得到了全部元素。所以$T^1(A) = 0$。
2. 设$sa = -a$，设$a'$是具有$2a' = -a$的元素。则$2(sa' - a') = a + a = 2a$，所以$sa' - a' = a$。
:::

::: answer chk:drvf-derived
1. $R^1F(M) \cong M/2M = 0$。另外，$M$是内射的。
2. 设$0 \to P_1 \to P_0 \to M \to 0$是由自由群构成的正合序列。由乘以$2$的蛇引理，$P_1/2P_1 \to P_0/2P_0$的核是$\{m \in M : 2m = 0\}$。因此这是$L_1G(M)$，且$L_iG = 0$对$i \geq 2$成立。
3. $F$把它变成短正合序列。
:::

::: answer chk:drvf-universal
1. 只有对所有$i > 0$都有$T^i = 0$的那一个，由@cor:drvf-universal可知，因为正合函子的导出函子是$0$。
2. 这个复形是$\mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{2} \cdots$。所以群在度$0$处是$\mathbb{Z}$，在奇数度处是$0$，从度$2$开始的偶数度处是$\mathbb{Z}/2$。
3. 只有复合映射$S^i(B) \to S^i(C) \to S^{i+1}(A)$必须是$0$。正合性用于$T$。
:::

::: answer chk:drvf-acyclic
1. 满足$M = 2M$的那些，例如$\mathbb{Z}[1/2]$，它不能被$3$整除。
2. 右边的两项都是零调的，因为乘以$2$是满射。$F$给出$0 \to \mathbb{Z}/2$。所以$R^1F(\mathbb{Z}) = \mathbb{Z}/2$，其他群是$0$。
3. 证明从$Z^i(C) = 0$成立的地方开始。对$\mathbb{Z}/4$上和$F = \operatorname{Hom}(\mathbb{Z}/2, -)$的$\cdots \to \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \to \cdots$，各项都是内射的，且$F(C)$的各项为$\mathbb{Z}/2$，所有映射都是$0$。
:::

::: answer chk:drvf-lim
1. 所有映射都是同构，因此$\lim = \mathbb{Q}$和$R^1\lim = 0$。
2. 不。$x_n = 8x_{n+3} = 0$对所有$n$成立。
3. $x_n = -1$对所有$n$成立。
:::

::: answer chk:drvf-sheaf
1. 每一个$\mathcal{G}/\mathcal{F}$的全局截面都是某个$\mathcal{G}$的全局截面的像。
2. 它是$0$。在$U$上，主对数是$z$的连续对数，且$\delta$与限制运算可交换。
3. 截面在$x$附近为$0$仅当它在$x$处的芽为$0$。$\underline{\mathbb{Z}}$的常值截面$1$在任何点附近都不为$0$。
:::

::: answer chk:drvf-flasque
1. 不。在$(0, 1) \cup (2, 3)$上，一个在第一个区间上为$0$、在第二个区间上为$1$的截面不能延拓。
2. $U \cap V = \varnothing$的各群是$0$。因此对所有$i$都有$H^i(X, \mathcal{F}) \cong H^i(U, \mathcal{F}) \oplus H^i(V, \mathcal{F})$。
3. $i_\ast\mathcal{G}$在$Z$的边界点处的茎未必是$0$，且$i_\ast$未必正合。
:::

::: answer chk:drvf-circle
1. 在勒贝格数这一步中，它把空间切成有限多块，所以归纳终止。
2. 交集是两个不相交的开弧的并集，而开弧与开区间是同胚的。所以 $H^0(U \cap V, A) = A \oplus A$，且该序列与闭弧的情况相同。$H^1(S^1, A) \cong A$。
3. 有两个线段构成一个区间。第三个线段与它相交于一点。由@prop:drvf-mayer-vietoris-closed及$L_{k+1}$的论证可知，$H^0(X, A) = A$成立，其他所有群都是$0$。
:::

## 练习题

::: solution exr:drvf-exact
$F(\mathbb{Q}) = \mathbb{Q}$和$F(\mathbb{Q}/\mathbb{Z}) = 0$。所以$R^0F(\mathbb{Z}) = \mathbb{Q} = F(\mathbb{Z})$，其他所有$R^iF(\mathbb{Z})$都是$0$。该函子是正合的，因为$\mathbb{Q}$是平坦的；对正合函子，$F(I)$是$F(A)$的一个分解。
:::

::: solution exr:drvf-injective
1. 在度$0$处为$I$的复形是$I$的一个内射分解。因此对$i > 0$，$R^0F(I) = F(I)$和$R^iF(I) = 0$成立。
2. $R^iF$是可加的，因此$R^iF(A)$是$R^iF(A \oplus A') = 0$的直和项。
:::

::: solution exr:drvf-constant-tower
当映射为$1$时，极限是$M$，且$R^1\lim = 0$，因为这些映射是满射。当映射为$0$时，$\Delta$是$\prod M_n$的恒等映射。因此这两个群都是$0$。
:::

::: solution exr:drvf-flasque-sections
1. 复合映射$\mathcal{F}(X) \to \mathcal{F}(V) \to \mathcal{F}(U)$是满射，因此第二个映射也是满射。
2. 由层条件可知，存在一个定义在$U \cup V$上的截面，它同时延拓两者。该截面可延拓至$X$，因为$\mathcal{F}$是软层。
:::

::: solution exr:drvf-hom
$F(M) = \{m \in M : nm = 0\} \oplus M$。第二个直和项是$M$的正合函子，而导出函子对$F$是可加的。对第一个直和项，我们仿照@ex:drvf-two-torsion的论证，用$n$代替$2$。所以$R^1F(M) \cong M/nM$，且对$i \geq 2$有$R^iF(M) = 0$。
:::

::: solution exr:drvf-shifting
设$C^0 = A$，对$0 < j < n$设$C^j$为$Q^{j-1} \to Q^j$的像，并设$C^n = C$。则对$0 \leq j < n$，$0 \to C^j \to Q^j \to C^{j+1} \to 0$正合。在@eq:drvf-long中，满足$i \geq 1$的项$R^iF(Q^j)$都是$0$。所以对$i \geq 1$有$R^iF(C^{j+1}) \cong R^{i+1}F(C^j)$。经过$n$步，得到$R^iF(C) \cong R^{i+n}F(A)$。经过$n - 1$步得到$R^nF(A) \cong R^1F(C^{n-1})$，而这正是$F(Q^{n-1}) \to F(C)$的余核。
:::

::: solution exr:drvf-mittag-leffler
设$M'_n$是所有充分大的$k$下$M_k \to M_n$的像。取充分大的$k$，使之同时适用于$n$和$n + 1$。则$M_k \to M'_{n+1} \to M'_n$是满射，所以塔$M'$的映射都是满射，且由@thm:drvf-lim得$R^1\lim M'_n = 0$。

设$N_n = M_n/M'_n$。对每个$n$，对所有充分大的$k$，映射$N_k \to N_n$都是$0$。给定$y$，令$x_n$为$y_n, y_{n+1}, y_{n+2}, \dots$在$N_n$中的像之和。这个和是有限的，且$x_n - f_n(x_{n+1}) = y_n$。所以$R^1\lim N_n = 0$。现在，由@eq:drvf-lim-sequence可知$R^1\lim M'_n \to R^1\lim M_n \to R^1\lim N_n$正合，因此$R^1\lim M_n = 0$。
:::

::: solution exr:drvf-skyscraper
从$X$到$U$的限制，在$x \in U$成立时是$E$的恒等映射，否则是映射$E \to 0$。两者都是满射。因此对$i > 0$有$H^0(X, x_\ast E) = E$和$H^i(X, x_\ast E) = 0$。我们未用到$x$是闭点。
:::

::: solution exr:drvf-irreducible
一个非空开集$U$是连通的，因为它不能表示为两个不相交的非空开集的并集。所以，在$U$上的局部常值函数是常值函数，$\underline{A}(U) = A$，且从$X$到$U$的限制是恒等映射。对于$U = \varnothing$，目标空间是$0$。因此，$H^0(X, A) = A$和$H^i(X, A) = 0$适用于$i > 0$。
:::

::: solution exr:drvf-discrete
由@prop:shv-discrete，$\mathcal{F}(X) = \prod_x \mathcal{F}_x$。这是$\mathcal{F}$的正合函子。所以$H^0(X, \mathcal{F}) = \prod_x \mathcal{F}_x$，其他群是$0$。
:::

::: solution exr:drvf-figure-eight
设$Z_1$和$Z_2$是圆。它们是闭的，并交于一点$p$。映射$H^0(Z_1, \mathbb{Z}) \oplus H^0(Z_2, \mathbb{Z}) \to H^0(\{p\}, \mathbb{Z})$是$(x, y) \mapsto x - y$。它是满射，核为$\mathbb{Z}$。所以由@eq:drvf-mayer-vietoris-closed和@prop:drvf-circle，对$i \geq 2$有$H^0(X, \mathbb{Z}) = \mathbb{Z}$、$H^1(X, \mathbb{Z}) \cong \mathbb{Z}^2$和$H^i(X, \mathbb{Z}) = 0$。对$n$个圆，每次加一个圆。同样的论证给出$H^1 \cong \mathbb{Z}^n$。
:::

::: solution exr:drvf-finite-dimensional
1. $M_n$中的像构成有限维空间的一个递减子空间链，所以该链从某处起保持不变。使用@prop:drvf-mittag-leffler。
2. 由第1部分可知，$R^1\lim H^{i-1}(C_n) = 0$。使用@eq:drvf-milnor。
3. 设$V$以$e_0, e_1, \dots$为基，设$M_n$是由$e_j$（其中$j \geq n$）张成的空间，并带包含映射。序列$0 \to M_n \to V \to V/M_n \to 0$表明$R^1\lim M_n$是$V \to \lim V/M_n$的余核。极限由所有无穷和$\sum c_je_j$组成，而$V$由有限和组成。
:::

::: solution exr:drvf-extension-by-zero
1. 第二个映射在茎上是满射：在$x \in Z$处，它就是$\mathcal{F}_x$的恒等映射；在$x \in U$处，它的目标是$0$。所以核的茎在$x \in U$时是$\mathcal{F}_x$，在$x \in Z$时是$0$。
2. 用@prop:drvf-closed即可得到$\cdots \to H^n(X, j_!(\mathcal{F}|_U)) \to H^n(X, \mathcal{F}) \to H^n(Z, \mathcal{F}) \to H^{n+1}(X, j_!(\mathcal{F}|_U)) \to \cdots$。
3. 这里$Z = \{0, 1\}$，且序列中含有$\mathbb{Z} \to \mathbb{Z}^2 \to H^1(X, j_!(\mathcal{F}|_U)) \to H^1([0, 1], \mathbb{Z}) = 0$，其中第一个映射是$x \mapsto (x, x)$。所以该群是$\mathbb{Z}$。但由@thm:drvf-interval知$H^1(U, \mathbb{Z}) = 0$。函子$j_!$不保持上同调。
:::

::: solution exr:drvf-products
设$A_j \to I_j$为内射分解。内射对象的积是内射的，且积正合，所以$\prod A_j \to \prod I_j$是内射分解。因此$R^iF(\prod A_j) = H^i(\prod F(I_j)) = \prod H^i(F(I_j))$，因为积在$\mathcal{B}$中正合。若积在$\mathcal{A}$中不正合，则$\prod I_j$未必是分解。
:::

::: solution exr:drvf-countable
1. 存在一个$n$，使得$M_{n+k}$在$G = M_n$中的像$A_k$不最终恒定。塔$k \mapsto M_{n+k}$与$M$有相同的$\lim$和$R^1\lim$，因为缺失的有限多个$x_j$可以事后再补上。它满射到塔$A$上。由于$R^2\lim = 0$，$R^1\lim$保持满射。
2. 常值塔$G$满足$R^1\lim = 0$。因此对$0 \to A_k \to G \to G/A_k \to 0$的@eq:drvf-lim-sequence给出余核。映射$G/A_{k+1} \to G/A_k$都是满射，其中无穷多个的核不等于$0$。所以在无穷多步中，极限元素的下一个分量至少有两个选择，因此$\lim G/A_k$不可数。$G$的像是可数的。所以余核不可数。若条件成立，则使用@prop:drvf-mittag-leffler。
3. 设$(g_n)$按$g_n x_n f_n(g_{n+1})^{-1}$作用于$(x_n)$。轨道构成一个带基点的集合。第1部分需要这个集合保持满射，这可直接验证。在第2部分中，子群$A_k$不必是正规的，所以改用陪集集合$G/A_k$以及$G$在其极限上的作用。计数论证仍然成立。
:::

::: solution exr:drvf-directed
1. 若$m$是最大元，则$\lim M = M_m$，且这在$M$中正合。
2. 限制是精确的，因为精确性在每个位置上被检验，并且保持了极限。对于一个塔 $N$，令 $(LN)_i = N_{n(i)}$，其中 $n(i)$ 是满足 $i \leq i_n$ 的最小的 $n$。对于 $i \leq i'$，我们有 $n(i) \leq n(i')$，这给出了相应的映射。一个态射 $LN \to M$ 等同于从 $N$ 到 $M$ 的限制的态射：将 $N_{n(i)}$ 映射到 $M_{i_{n(i)}}$，再映射到 $M_i$。因此，$L$ 是限制的左伴随，且是精确的。由 @prop:resl-adjoint，限制保持了注入系统。由 @prop:drvf-exact-composite，$R^i\lim$ 在 $I$ 上等于 $R^i\lim$ 的受限塔，且由 @thm:drvf-lim，这在 $i \geq 2$ 上是 $0$。
3. 设$\aleph_n$为最小的子集大小，使得$I$中的每一个元素都位于其某个元素之下。论文中的定理A指出，$n + 1$是某个模系统在任意非零环上，$R^i\lim$不等于$0$的最后度数。第二部分对应于情形$n = 0$。若该大小为连续统，则答案取决于连续统在基数序列中的位置，而通常公理无法决定这一问题。你的报告必须说明论文如何构造一个达到度数$n + 1$的系统。
:::

::: solution exr:drvf-compute-finite
层只依赖于开集的偏序。若两个点有相同的开邻域，删去其中一个不会改变这个偏序。因此，我们可假定不同的点有不同的集合$U_x$。在同构意义下，有$1$、$2$、$3$、$4$个点的偏序分别有$1$、$2$、$5$、$16$种。测试`TestSmallSpaces`列出了这些偏序。只有一个偏序有正次数上同调群不是$0$：就是@ex:drvf-finite-circle的圆，其中$H^1 = \mathbb{F}_2$。在所有情形中，$\dim H^0$都是连通分支的个数。
:::

::: solution exr:drvf-lean-zero
数学库中有这个同构。

```lean
import Mathlib

open CategoryTheory

example {C D : Type*} [Category C] [Category D] [Abelian C] [Abelian D]
    [EnoughInjectives C] (F : C ⥤ D) [F.Additive]
    [Limits.PreservesFiniteLimits F] :
    Nonempty (F.rightDerived 0 ≅ F) :=
  ⟨F.rightDerivedZeroIsoSelf⟩
```
:::
