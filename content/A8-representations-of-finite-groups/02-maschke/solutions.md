---
title: 答案与解法
---

## 自我检测

::: answer chk:msk-opening
1. 是的。这里$s\pi s^{-1}(x, y) = s\pi(y, x) = (x, x)$，所以$\bar{\pi}(x, y) = \left(\tfrac{x + y}{2}, \tfrac{x + y}{2}\right)$，与之前的映射相同。
2. 它在$W$上是$0$。每个共轭$A^j\pi A^{-j}$在不变直线$W$上都是恒等变换，因此$\mathbb{F}_3$中的和是$W$上的$3 \cdot \mathrm{id} = 0$。
3. 是的。它的次数是$1$，因此不可约；而且它是只有一个分量的直和。
:::

::: answer chk:msk-maschke
1. 两次：一是$\rho(g)$把$W$映入$W$，所以$\bar{\pi}$的像包含在$W$中；二是$\rho(g)^{-1}w \in W$，所以$\pi$固定$\bar{\pi}w = w$不变。
2. 是的，因为$2 \nmid 3$。补空间是平面$x_1 + x_2 + x_3 = 0$。它在平移下不变，而且不包含$(1, 1, 1)$，因为在$\mathbb{F}_2$中$1 + 1 + 1 = 1$。
3. $N^2 = 6N = 0$，因为$\mathbb{F}_3$中$6 = 0$。由于对所有$h$都有$hN = N$，直线$kN$是平凡表示。
:::

::: answer chk:msk-averaging
1. $\rho(e) = \frac{1}{6}\sum_g \operatorname{sgn}(g) = \frac{3 - 3}{6} = 0$，所以$V^G = 0$。
2. 有$6$个对换，$3$个双重对换，$8$个三循环，和$6$个四循环，因此总数为$(12 + 6 \cdot 2)/24 = 1$。该作用是传递的。
3. $\rho(e)$投影到$V^G$，即一个子表示上。若$V^G = V$，则每个$g \in G$都作用为恒等变换，且$V$是平凡表示。因此$V^G = 0$，且$\rho(e) = 0$。
:::

::: answer chk:msk-unitary
1. $\rho(g)^*\rho(g) = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$，所以$H = \begin{pmatrix} 1 & 1/2 \\ 1/2 & 3/2 \end{pmatrix}$。
2. 单位根$e^{2\pi ij/6}$，其中$j = 0, \dots, 5$，因为$\rho(g)^6 = I$。
3. 正交矩阵是正规矩阵，因此可在$\mathbb{C}$上对角化。剪切矩阵的唯一特征值是$1$，且它不是$I$，因此不可对角化。此外，它还会改变长度：$Ae_2 = (1, 1)$。
:::

::: answer chk:msk-isotypic
1. $V \oplus V$有一个同型分量，重数为$2$，因此$\operatorname{End}_G(V \oplus V) \cong M_2(\mathbb{C})$的维数为$4$。
2. $\dim\operatorname{End}_G(\mathbb{C}^3) = 2 = 1 + 1$，因此$\mathbb{C}^3$是两个不等价不可约表示的直和：平凡一维表示和$V_0$。
3. $2 = 1^2 + 1^2$是把$2$写成平方和的唯一方式。因此$V$是两个不等价不可约表示的直和。
:::

::: answer chk:msk-group-algebra
1. 若有次数$3$，就会给平方和加上$9 > 6$。
2. 和的剩余部分是$8 - 4 = 4$，而每个更大的次数至少为$2$。因此还有一项，次数为$2$。
3. $\hat{f}(\rho) = \rho(1) = I$.
:::

::: answer chk:msk-fields
1. 它的特征多项式$x^2 + 1$没有实根，因此在$\mathbb{R}$上不可约。在$\mathbb{C}$上，它有特征值$i$和$-i$，并分解为两条直线。
2. $s_3$交换$v_1$和$v_2$，因此当$a = b$时，$av_1 + bv_2$固定不变：即$v_1 + v_2$的倍数。
3. 是的，因为$\mathbb{F}_3$中$-1 = 2 \neq 1$。
:::

## 练习题

::: solution exr:msk-swap-average
1. 令$(x, y) = a(1, 1) + b(1, 2)$。则$b = y - x$，$a = 2x - y$，所以$\pi(x, y) = (2x - y)(1, 1)$。
2. 由于$s$固定$(1, 1)$，所以$s\pi s(x, y) = (2y - x)(1, 1)$。因此$\bar{\pi}(x, y) = \tfrac{1}{2}(x + y)(1, 1)$，与@sec:msk-opening中的映射相同。它的核是$x + y = 0$，即由$(1, -1)$张成的直线。
:::

::: solution exr:msk-nilpotent-f3
$gN = g + g^2 + g^3 = N$，且$N^2 = (1 + g + g^2)N = 3N = 0$。因此$kN$是作用平凡的子表示。若$k[C_3] = kN \oplus L$在$L$下不变，则$L$是左理想。写出$1 = cN + l$，再乘以$N$：$N = cN^2 + Nl = Nl \in L$。这与$kN \cap L = 0$矛盾，如@prop:msk-converse所示。
:::

::: solution exr:msk-regular-invariants
设$v = \sum_x a_x x$，且对所有$h$都有$hv = v$。$hx$在$hv$中的系数是$a_x$，因此对所有$h$和$x$都有$a_{hx} = a_x$。由于$G$作用在自身上是传递的，所有$a_x$都相等，且$v = aN$。反之，$hN = N$。这里不用除法，因此对任意特征都成立。当$\operatorname{char} k \nmid |G|$时，$\rho(e)1 = e = N/|G|$。
:::

::: solution exr:msk-square-vertices
按顺序将顶点编号为$1, 2, 3, 4$。恒等变换固定$4$个顶点。旋转$90^\circ$、$180^\circ$和$270^\circ$都不固定顶点。沿两条对角线的反射各固定$2$个顶点；沿两条对边中点连线的反射不固定顶点。因此，顶点上有$(4 + 2 + 2)/8 = 1$个轨道，有序对上有$(16 + 4 + 4)/8 = 3$个轨道。由@sec:msk-isotypic，$\dim\operatorname{End}_G(\mathbb{C}^4) = 3 = 1 + 1 + 1$，所以$\mathbb{C}^4$是三个不等价不可约表示的直和，每个各出现一次。
:::

::: solution exr:msk-converse-augmentation
由于$\varepsilon(ha) = \varepsilon(a)$，$I$是子表示，维数为$|G| - 1$。设$L$是不变补空间，即$l$所在的直线。则$\varepsilon(l) \neq 0$，因为$l \notin I$。对$h \in G$，有$hl = c_hl$，其中$c_h \in k$；由$\varepsilon(l) = \varepsilon(hl) = c_h\varepsilon(l)$得$c_h = 1$。因此$l$不变，且由@exr:msk-regular-invariants得$l = aN$。但$\varepsilon(N) = |G| = 0$，所以$l \in I$，矛盾。由 A6，@thm:ssm-equivalent，$k[G]$不是半单的。
:::

::: solution exr:msk-invariants-dim
1. 每个$v$都是$Pv + (v - Pv)$，且$P(v - Pv) = Pv - P^2v = 0$。若$v = Pw$且$Pv = 0$，则$v = P^2w = Pv = 0$。因此$V = \operatorname{im} P \oplus \ker P$。取$\operatorname{im} P$的一组基，接着取$\ker P$的一组基。在这组基下，$P$是对角矩阵，有$\operatorname{rank} P$个1，所以在$k$中$\operatorname{tr} P = \operatorname{rank} P$。
2. 由@prop:msk-diagonalizable可知，$\rho(g)$的特征值为$\lambda_j$，对应$|\lambda_j| = 1$；$\rho(g^{-1})$的特征值为$\lambda_j^{-1} = \bar{\lambda}_j$。因此$\operatorname{tr}\rho(g^{-1}) = \overline{\operatorname{tr}\rho(g)}$。由@eq:msk-hom-dim可知，$\dim\operatorname{Hom}_G(W, V)$是$\dim\operatorname{Hom}_G(V, W)$的复共轭。两者均为整数，故相等。
:::

::: solution exr:msk-diagonalizable
由@sec:msk-unitary，存在一组基，使$U = \rho(g)$是酉矩阵。则$U^*U = I = UU^*$，所以$U$是正规矩阵，复谱定理（A2，@thm:spec-complex）给出由特征向量组成的标准正交基。由$U^n = I$，每个特征值都有$\lambda^n = 1$。在$\mathbb{F}_2$上，剪切矩阵满足$A^2 = I$，但唯一特征值是$1$，且它不是$I$，所以不可对角化。在$\mathbb{R}$上，旋转$120^\circ$满足$r^3 = I$，但没有实特征值。
:::

::: solution exr:msk-unitary-subgroup
$G$用自身的矩阵作用在$\mathbb{C}^n$上。由@thm:msk-invariant-inner-product，$H = \frac{1}{|G|}\sum_{g} g^*g$是正定的，且$g^*Hg = H$。按@alg:msk-unitarize写出$H = LL^*$和$P = L^*$。则$(PgP^{-1})^*(PgP^{-1}) = P^{-*}g^*HgP^{-1} = P^{-*}HP^{-1} = I$。在$\mathbb{R}$上，取$H = \frac{1}{|G|}\sum_g g^{\mathsf{T}}g$，即实 Cholesky 因子，见 A1@thm:cholesky，并用转置代替伴随。则$PgP^{-1} \in O(n)$。
:::

::: solution exr:msk-integers
1. $\rho(m)\rho(n) = \begin{pmatrix} 1 & m + n \\ 0 & 1 \end{pmatrix} = \rho(m + n)$和$\rho(0) = I$。不变直线是$\rho(1)$的一个特征直线，其唯一的特征值是$1$，对应的特征子空间是$e_1$这条直线。因此，这条直线是唯一的不变直线。
2. 由$e_1$张成的直线的补空间会是一条第二不变直线，因此不存在。不变内积会使正交补也不变，如@cor:msk-unitary-complement所示。另外，$\lVert\rho(n)e_2\rVert$会是常数，但$\rho(n)e_2 = (n, 1)$无界。
3. 第一步：无限群$\mathbb{Z}$上没有平均$\frac{1}{|G|}\sum_g$，且和$\sum_n \rho(n)\pi\rho(n)^{-1}$不收敛。
:::

::: solution exr:msk-c2-reps
1. $e_+ + e_- = 1$，$e_+e_- = \tfrac{1}{4}(1 - g^2) = 0$和$e_{\pm}^2 = \tfrac{1}{4}(1 \pm 2g + g^2) = \tfrac{1}{2}(1 \pm g) = e_{\pm}$。
2. 令$V_{\pm} = e_{\pm}V$。则$v = e_+v + e_-v$，且$ge_{\pm} = \pm e_{\pm}$，所以$g$在$V_{\pm}$上作用为$\pm 1$。若$v \in V_+ \cap V_-$，则$v = e_+v$且$v = e_-v$，所以$v = e_+e_-v = 0$。
3. 映射$a + bg \mapsto (a + b, a - b)$是平凡表示与符号表示的乘积，因此是代数同态。它是双射，逆映射为$(c, d) \mapsto \tfrac{c + d}{2} + \tfrac{c - d}{2}g$。
:::

::: solution exr:msk-s4-complement
该测试`TestS4ProjectionAverage`在`examples/A8/maschke/maschke_test.go`中实现了这一点。它使用`PermMat`构建$24$矩阵，将$\pi$的最后一列设为$(1, 1, 1, 1)$，并调用`Conjugate`。输出的所有元素均为$1/4$，因此$\bar{\pi}(x) = \frac{x_1 + x_2 + x_3 + x_4}{4}(1, 1, 1, 1)$。`Kernel`返回三个元素和为$0$的向量，构成$V_0$的一个基。手动计算：$\rho(g)\pi\rho(g)^{-1}x = x_{g(4)}(1, 1, 1, 1)$，且$g(4)$每个值出现$6$次。
:::

::: solution exr:msk-lean
```lean
import Mathlib

example {k G V : Type*} [Field k] [Group G] [Finite G] [NeZero (Nat.card G : k)]
    [AddCommGroup V] [Module (MonoidAlgebra k G) V] (p : Submodule (MonoidAlgebra k G) V) :
    ∃ q : Submodule (MonoidAlgebra k G) V, IsCompl p q := by
  exact MonoidAlgebra.Submodule.exists_isCompl p
```
`IsCompl p q`指出$p \cap q = 0$和$p + q = V$，因此$q$是一个不变补。Mathlib 通过平均一个投影来证明该定理，如@thm:msk-maschke所示，并给出实例`IsSemisimpleModule (MonoidAlgebra k G) V`。
:::

::: solution exr:msk-regular-wedderburn
设$A = M_{n_1}(\mathbb{C}) \times \dots \times M_{n_r}(\mathbb{C}) \cong \mathbb{C}[G]$。左乘分别作用在矩阵的每一列上，所以$M_n(\mathbb{C})$是它的$n$列之和，每一列都是$\mathbb{C}^n$的一个副本。设$S_i = \mathbb{C}^{n_i}$，即$A$通过其第$i$个因子作用。对$v \neq 0$和任意$w$，存在矩阵$X$使$Xv = w$，因此$S_i$不可约。第$i$个因子的单位$\varepsilon_i$在$S_i$上作用为$1$，在$S_j$上作用为$0$（$j \neq i$），所以$S_i$互不等价。若$W$不可约且$w \neq 0$，则$a \mapsto aw$把$A = \bigoplus_i S_i^{n_i}$映满$W$。它在某个$S_i$上不为零，由舒尔引理$W \cong S_i$。所以$\mathbb{C}[G] \cong \bigoplus_i S_i^{\dim S_i}$。
:::

::: solution exr:msk-maschke-hom
1. 设$G$通过$g \cdot f = \rho(g)f\rho(g)^{-1}$作用于$\operatorname{Hom}(V, W)$，并以同样方式作用于$\operatorname{End}(W)$。由于$\rho(g)^{-1}$将$W$映入$W$，故$(g \cdot f)|_W = g \cdot (f|_W)$。每个$h \in \operatorname{End}(W)$都是$hq$的限制，所以限制映射是满射。
2. 设$\bar{q} = \frac{1}{|G|}\sum_g g \cdot q$。它是不变的，因此由@thm:rgal-hom-invariants可知它是纠缠映射。其限制是$\frac{1}{|G|}\sum_g g \cdot \mathrm{id}_W = \mathrm{id}_W$，因为$\mathrm{id}_W$不变。把$\pi = q$看作映入$V$的映射，@eq:msk-average-projection的$\bar{\pi}$就是$\bar{q}$后接$W$的包含映射。所以$\ker\bar{q}$是不变补。
:::

::: solution exr:msk-multiplicity
1. 写出$V = \bigoplus_i W_i^{m_i}$和$V' = \bigoplus_j W_j^{m'_j}$。那么$\operatorname{Hom}_G(V, V')$是$m_im'_j$个$\operatorname{Hom}_G(W_i, W_j)$的直和。由A6、@thm:ssm-schur和@prop:ssm-schur-closed可知，当$i = j$时其维数为$1$，否则为$0$。所以维数是$\sum_i m_im'_i$。
2. 由@prop:msk-multiplicity-hom，该条件表示对所有$i$都有$m_i = m'_i$。于是$V \cong \bigoplus_i W_i^{m_i} \cong V'$。反之显然。
3. 由@thm:msk-regular，$m_i = \dim W_i$，所以$\dim\operatorname{End}_G(\mathbb{C}[G]) = \sum_i (\dim W_i)^2 = |G|$。
:::

::: solution exr:msk-quadrics
使用基$x_1^2, x_2^2, x_3^2, x_1x_2, x_1x_3, x_2x_3$。恒等变换的迹为$6$。对换，例如$(1\ 2)$，固定$x_3^2$和$x_1x_2$，并两两交换其余四个，所以迹为$2$。$3$-循环移动全部六个元素，迹为$0$。平面部分在这些类上的迹为$2, 0, -1$，各类的大小为$1, 3, 2$。由@prop:msk-multiplicity-hom和@eq:msk-hom-dim可得重数：平凡表示为$(6 + 3 \cdot 2)/6 = 2$，符号表示为$(6 - 3 \cdot 2)/6 = 0$，平面部分为$(6 \cdot 2)/6 = 2$。平凡分量由$x_1^2 + x_2^2 + x_3^2$和$x_1x_2 + x_1x_3 + x_2x_3$张成。平方项和乘积项各自构成一个在$3$个点上的置换表示，所以平面分量是$\{\sum_i a_ix_i^2 : \sum_i a_i = 0\}$与$\{a_3x_1x_2 + a_2x_1x_3 + a_1x_2x_3 : \sum_i a_i = 0\}$的直和，维数为$4$。
:::

::: solution exr:msk-maschke1899
1. 将$\rho(g)\rho(h)$的块相乘得到$A(gh) = A(g)A(h)$、$D(gh) = D(g)D(h)$和$B(gh) = A(g)B(h) + B(g)D(h)$。由于$\det\rho(g) = \det A(g)\det D(g) \neq 0$，块$A(g)$和$D(g)$可逆。
2. 由第1部分，$A(g)B(h) = B(gh) - B(g)D(h)$，且$D(h)^{-1} = D(gh)^{-1}D(g)$。所以
$$ A(g)X = \frac{1}{|G|}\sum_h B(gh)D(gh)^{-1}D(g) - B(g) = XD(g) - B(g) , $$
因为当$h$变化时，$gh$遍历$G$。
3. $P^{-1} = \begin{pmatrix} I & X \\ 0 & I \end{pmatrix}$，且由第2部分，$P\rho(g)P^{-1}$的右上块为$A(g)X + B(g) - XD(g) = 0$。马施克定理中的左下零块因此迫使再出现一个零块。
:::

::: solution exr:msk-weyl-compact
1. 令$w = e^{i\varphi}$，代换$\theta \mapsto \theta + \varphi$和周期$2\pi$给出$\int f(zw)\,dz = \int f(z)\,dz$。
2. 令$\langle u, v \rangle_T = \int \langle \rho(z)u, \rho(z)v \rangle\,dz$。被积函数是连续的。这个形式是埃尔米特型，且对$v \neq 0$有$\langle v, v \rangle_T > 0$，因为它积分的是一正连续函数。由第1部分，它不变。于是@cor:msk-unitary-complement的证明表明正交补不变，对维数作归纳可把$\rho$分解为不可约部分。
3. 由于$T$是交换群，每个$\rho(w)$都与所有$\rho(z)$交换，因此它是不可约$V$的纠缠映射。由A6，@prop:ssm-schur-closed，它是数量矩阵。于是每条直线都不变，所以$\dim V = 1$。
4. $\mathbb{Z}$没有有限的不变平均：和$\sum_n \langle \rho(n)u, \rho(n)v \rangle$发散，例如$\lVert\rho(n)e_2\rVert^2 = n^2 + 1$。由@exr:msk-integers，不存在不变内积。
:::
