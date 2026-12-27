---
title: 自相交的曲线
---

把曲线稍向一侧移动。在平面上，移动后的曲线会避开原曲线；在莫比乌斯带上则无法避开。数$S \cdot S$度量这一点，而在射影平面中，对一条直线它等于$1$。

## 截面与自交数

向量丛$E \to B$的连续截面$s$是一个映入$E$的映射，我们可以数它同零截面$B_0 \subset E$的相交。若$s$在$b$附近光滑，且在局部标架下$s$的各分量在$b$处的导数可逆，则称$s$的一个零点$b$是*非退化的*。这就是说，$s$在$b$处横截于$B_0$。

::: lemma lem:mint-sections (截面的零点) {lean="none: Mathlib has no transversality of maps to a submanifold"}
设$B$为无边界紧致流形，$E \to B$为秩是$\dim B$的光滑向量丛。

1. 数$I_2(s, B_0)$对$E$的所有连续截面$s$都相同。若$s$的所有零点都非退化，它就是零点个数的奇偶性。若某个截面没有零点，它就是$0$。
2. 设$S$是无边界流形$N$中无边界的紧致子流形，且$\dim N = 2 \dim S$。那么$S \cdot S$就是法丛$\nu_S$的第一部分中的数。
:::

::: proof
1. 零截面是$E$的闭子集，也是维数为$\dim B$的子流形，并且$\dim E = 2 \dim B$。同伦$(b, t) \mapsto (1 - t)s(b)$把$s$连到零截面，所以所有截面彼此同伦。现在应用@thm:mint-homotopy，用$s$本身来计数。

2. 由@lem:trnv-compact-tube，存在$c > 0$和微分同胚$e$，它把$\nu_S$中长度小于$c$的向量映到$S$的一个邻域上，并且在$S$上恒等。由@thm:trnv-homotopy，对于映入这些向量集合的映射，零截面$s_0$同伦于横截于零截面的映射$g$。于是$e \circ g$同伦于$e \circ s_0$，即$S$的包含映射。它横截于$S$，而在$S$上的原像正是$g$在零截面上的原像。因此这两个数都是这些点个数的奇偶性。
:::

## 单侧曲线

::: definition def:mint-one-sided (单侧曲线与双侧曲线) {lean="none: Mathlib has no normal bundle of a submanifold"}
设$C$为无边界曲面$N$中维数为$1$的紧致连通子流形，且无边界。若法丛$\nu_C$平凡，则$C$是*双侧曲线*；否则，$C$是**单侧曲线**。
:::

::: proposition prop:mint-one-sided (一个数说了算) {lean="none: Mathlib has no normal bundle of a submanifold"}
设$C \subset N$如@def:mint-one-sided中所述。

1. 若$C$是双侧的，则$C \cdot C = 0$，并且$C$的邻域微分同胚于$S^1 \times \mathbb{R}$，其中$C$对应于$S^1 \times \{0\}$。
2. 若$C$是单侧的，则$C \cdot C = 1$，并且$C$的邻域微分同胚于@ex:vbd-mobius-band的开莫比乌斯带$E_1$，其中$C$是它的零截面。
3. 在可定向曲面上，所有这些曲线都是双侧的。
:::

::: proof
这条曲线微分同胚于$S^1$。于是设$\gamma \colon \mathbb{R} \to C$为周期是$2\pi$的参数化。选取一个度量，并在$\gamma(0)$处$\nu_C$中选取一个单位向量$\mathbf{n}(0)$。$\nu_C$的每个纤维上有两个单位向量，所以有一条沿$\gamma$且满足$\mathbf{n}(t + 2\pi) = \pm\mathbf{n}(t)$的光滑延拓$\mathbf{n}(t)$，并对所有$t$符号相同。

若符号是$+$，则$\mathbf{n}$是$\nu_C$的一个无零点截面。所以$\nu_C$平凡，由@lem:mint-sections得$C \cdot C = 0$。

若符号是$-$，则$[t, v] \mapsto v\,\mathbf{n}(t)$是同构$E_1 \to \nu_C$。公式
$$ s(\gamma(t)) = \cos (t / 2)\,\mathbf{n}(t) $$ {#eq:mint-half-angle}
定义一个截面，因为当$t$增加$2\pi$时两个因子都变号。在$C$上它有一个零点，位于$t = \pi$，并且在那里$\cos (t/2)$的导数是$-\frac12$。所以$C \cdot C = 1$，而$\nu_C$不平凡，因为平凡丛有处处不为零的截面。

在第 1、2 部分中，邻域是@lem:trnv-compact-tube的邻域，这是把短向量经过$v \mapsto v / \sqrt{1 - |v|^2/c^2}$拉伸到所有向量之后得到的。对于第 3 部分，$E_1$不能由@prop:stk-mobius定向，而可定向流形的开子集是可定向的。
:::

@fig:mint-mobius(a) 和 (b) 给出了两种符号。

::: figure fig:mint-mobius {fig=g9-mint-mobius width=0.9}
带有相同标记的边被粘合，且箭头方向一致。（a）一条莫比乌斯带、它的核心$C$，以及$C$经@eq:mint-half-angle推动后的像。它们相交一次。（b）一个环带：在这里推动后的像不碰到核心。（c）克莱因瓶$K$，剪开后的样子。单侧曲线$A$和$A'$互不相交，而$B$是双侧的。
:::

::: example ex:mint-klein (克莱因瓶)
设$K = \mathbb{R}^2/G$为@ex:covr-klein的克莱因瓶，其中$G$由$a(x, y) = (x + 1, y)$和$b(x, y) = (-x, y + 1)$生成。设$A$为直线$x = 0$的像。它在$b$的一次作用后闭合，且$b$将法向方向$(1, 0)$变为$(-1, 0)$。因此$A$是一侧的，且$A \cdot A = 1$。直线$x = \frac12$在$ab$的作用下映射到自身，且该变换也改变法向方向。因此其像$A'$也是一侧的，且不与$A$相交。直线$y = 0$的像$B$在$a$的一次作用后闭合，且保持方向$(0, 1)$。因此$B$是双侧的，且$B \cdot B = 0$。曲线$A$与$B$在一点相交，所以$A \cdot B = 1$。见@fig:mint-mobius(c)。
:::

## 射影空间

::: proposition prop:mint-projective (线性子空间) {lean="none: Mathlib has no smooth structure on real projective space"}
设$V$和$W$是$\mathbb{R}^{n+1}$的线性子空间，且$\dim V + \dim W = n + 2$。则在$\mathbb{R}P^n$中$P(V) \cdot P(W) = 1$。
:::

::: proof
*直线作为交线。* 设$V \cap W = \mathbb{R}\mathbf{u}$。则$V + W = \mathbb{R}^{n+1}$，且$P(V)$与$P(W)$只交于点$\ell = \mathbb{R}\mathbf{u}$。$\mathbb{R}P^n$在$\ell$处的切空间同构于$\mathbb{R}^{n+1}/\ell$，其中$V/\ell$与$W/\ell$分别是两个子流形的切空间。这两个空间张成该切空间，所以该数是$1$。

*一般情形。* 设$\mathbf{u}, \mathbf{v}_1, \dots, \mathbf{v}_j$是$V \cap W$的一个基，再用$\mathbf{v}_{j+1}, \dots, \mathbf{v}_k$把它扩充为$V$的基。则$\dim (V + W) = n + 1 - j$。设$\mathbf{w}_1, \dots, \mathbf{w}_j$张成$V + W$的一个补空间。对$0 \leq t \leq 1$，设$A_t \colon V \to \mathbb{R}^{n+1}$为线性映射，满足
$$ A_t\mathbf{v}_i = (1 - t)\mathbf{v}_i + t\mathbf{w}_i \quad (i \leq j) , \qquad A_t\mathbf{u} = \mathbf{u} , \quad A_t\mathbf{v}_i = \mathbf{v}_i \quad (i > j) . $$
设$t > 0$。如果$A_t$把$V$的一个向量映到$V + W$中，那么它关于$\mathbf{v}_1, \dots, \mathbf{v}_j$的系数都是$0$，而$A_t$保持它不变。所以$A_t$是单射，且$A_1(V) \cap W = \mathbb{R}\mathbf{u}$。因此$A_t$给出映射$P(V) \to \mathbb{R}P^n$的同伦，从包含映射变到到$P(A_1 V)$上的微分同胚，于是第一种情形适用。
:::

所以在$\mathbb{R}P^2$中，直线$L$满足$L \cdot L = 1$。它是单侧的，并且每条与它同伦的闭曲线都与它相交。但$\mathbb{R}P^2 \setminus L$是仿射平面，它是连通的。一般地，单侧曲线从不会把一个连通曲面分开（@exr:mint-core-complement）。

::: proposition prop:mint-bezout (模 2 的贝祖定理) {lean="none: Mathlib has no intersection numbers of projective hypersurfaces"}
设$p_1, \dots, p_n$是变量$x_0, \dots, x_n$的齐次实多项式，次数分别为$d_1, \dots, d_n \geq 1$。假设在$\mathbb{R}P^n$中的每个公共零点处，$p_1, \dots, p_n$的梯度线性无关。那么$\mathbb{R}P^n$中的公共零点个数有限，且同余于$d_1 d_2 \cdots d_n$模$2$。
:::

::: proof
设$L_d$是$\mathbb{R}P^n$上的线丛，它由$S^n \times \mathbb{R}$在将$(\mathbf{x}, v)$等同于$(-\mathbf{x}, (-1)^d v)$后得到。次数为$d$的齐次$p$满足$p(-\mathbf{x}) = (-1)^d p(\mathbf{x})$，所以$[\mathbf{x}] \mapsto [\mathbf{x}, p(\mathbf{x})]$是$L_d$的一个截面。因此$p_1, \dots, p_n$给出$E = L_{d_1} \oplus \dots \oplus L_{d_n}$的一个截面$s$，其秩为$n$。它的零点就是公共零点。在零点$\mathbf{x} \in S^n$处，欧拉公式给出$\mathbf{x} \cdot \nabla p_i(\mathbf{x}) = d_i p_i(\mathbf{x}) = 0$。所以线性无关的梯度位于$S^n$的切空间中，该零点是常点的。这样的零点是孤立的，且$\mathbb{R}P^n$是紧的，所以它们的个数有限。

由@lem:mint-sections，我们可以用另一个截面来计数。若$d_i$为奇数，则以$x_i$代替$p_i$；若$d_i$为偶数，则取常数$1$。若某个$d_i$为偶数，则不存在零点。若它们全为奇数，则唯一的零点是$x_1 = \dots = x_n = 0$，它是一个点，并且非退化。
:::

::: example ex:mint-cubic-conic (一条三次曲线和一条二次曲线)
曲线$y = x^3$和$x^2 + y^2 = 1$的齐次方程分别为$yz^2 = x^3$和$x^2 + y^2 = z^2$。在无穷远处，对于$z = 0$，它们没有公共点，因为$x = 0$，进而得到$y = 0$。在平面中，$u = x^2$满足$u + u^3 = 1$。左边项增长，因此有一个解$u \approx 0.6823$，以及两个点$\pm(0.8260, 0.5636)$。那里$2x + 6x^2y = 2x(1 + 3x^4) \neq 0$是梯度的行列式。所以解的个数是$2 \equiv 3 \cdot 2$。其余$4$个$6$解是复数。图@fig:mint-projective(c)显示了这两个点。
:::

::: figure fig:mint-projective {fig=g9-mint-projective width=1.0}
射影平面，看作把边界上的对径点粘合后的圆盘。(a) 两条直线相交一次。(b) 一条直线和它弯曲后的像相交三次。(c) 三次曲线$y = x^3$与半径为$1$的圆相交两次。
:::

::: example ex:mint-diagonal (不动点)
设$M$是紧的、无边界流形，$\Delta \subset M \times M$是对角线，$f \colon M \to M$同伦于恒等映射。映射$x \mapsto (x, f(x))$同伦于$\Delta$的包含映射。它与$\Delta$横截，当且仅当在每个不动点$x$处$\operatorname{id} - df_x$可逆。此时不动点的个数同余于$\Delta \cdot \Delta$模$2$。

对于$S^2$，非恒等的旋转有$2$个这样的不动点，所以$\Delta \cdot \Delta = 0$。对于$\mathbb{R}P^2$，取对应矩阵$\operatorname{diag}(1, 2, 3)$的映射。它通过$\operatorname{diag}(1, 1 + t, 1 + 2t)$同伦于恒等映射。它的不动点是三条坐标轴。在第一条坐标轴附近，用坐标$y/x$和$z/x$表示时，它是$\operatorname{diag}(2, 3)$；在另外两条坐标轴附近，分别是$\operatorname{diag}(\frac12, \frac32)$和$\operatorname{diag}(\frac13, \frac23)$。没有特征值等于$1$，所以$\Delta \cdot \Delta = 1$。因此，每个同伦于恒等映射的映射$\mathbb{R}P^2 \to \mathbb{R}P^2$都有不动点。
:::

::: check chk:mint-self
1. 在$\mathbb{R}P^2$中，一个圆界住一个圆盘。它是单侧的吗？
2. $\mathbb{R}P^2$中两条实三次曲线横截相交。它们可以没有公共点吗？
3. 在莫比乌斯带$E_1$中找一条双侧曲线，它不与核心相交，也不界住一个圆盘。
:::
