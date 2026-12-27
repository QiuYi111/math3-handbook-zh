---
title: 答案与解法
---

## 自测

::: answer chk:aft-question
1. $\mathsf{Ord}^{\mathrm{op}}$的极限是$\mathsf{Ord}$中的最小上界，因此极限是$\omega$。它的三条边是$\mathsf{Ord}^{\mathrm{op}}$中的态射$\omega \to 2$、$\omega \to 5$和$\omega \to \omega$，它们存在是因为$2, 5, \omega \le \omega$。第三条边是恒等态射。
2. 存在态射$k \to j$当且仅当$j \le k$。因此$n$到每个对象都有态射，是初始对象；每个对象都有态射到$0$，所以它是终对象。
3. 对于像中的一族元素$(f(a_i))$，有$\bigvee_i f(a_i) = f(\bigvee_i a_i)$，因为$f$保持最小上界。因此最小上界也在像中。
:::

::: answer chk:aft-initial
1. 集合$\{2, 3\}$不是弱初始的：$1$既不是$2$的倍数，也不是$3$的倍数。集合$\{1\}$是弱初始的，且$1$是初始对象。
2. 是的，因为$(\mathbb{Z}/6, 1)$是初始对象。集合$\{(\mathbb{Z}/2, 1), (\mathbb{Z}/3, 1)\}$不是弱初始的：同态$\mathbb{Z}/2 \to \mathbb{Z}/6$把$1$映到阶至多为$2$的元素，所以不能映到$1$。同样，没有同态$\mathbb{Z}/3 \to \mathbb{Z}/6$能把$1$映到$1$。
3. 图中有两个对象，均为$P$，以及集合$\mathcal{C}(P, P)$中的箭头。这是个集合，因为$\mathcal{C}$是局部小的。
:::

::: answer chk:aft-general
1. 两个对象是$(\mathbb{Z}, a \mapsto 1)$和$(\mathbb{Z}/2, a \mapsto 1)$。约化$\mathbb{Z} \to \mathbb{Z}/2$将$1$映射到$1$，因此它是它们之间的态射。
2. $(0 \downarrow G) = \{0, 1\}$、$(1 \downarrow G) = \{1\}$和$(2 \downarrow G) = \{1\}$。它们的最小元分别给出$F(0) = 0$、$F(1) = 1$和$F(2) = 1$。确实，$F(x) \le y$当且仅当$x \le G(y)$。
3. 由@lem:aft-comma-complete的证明可知，$(X \downarrow G)$中的极限是$\mathcal{D}$中底层对象的极限，从$X$出发的态射由$G(A_i)$的极限给出。
:::

::: answer chk:aft-free-groups
1. 由@prop:aft-size-bound可知，$\langle T \rangle$是有限的或可数无限的。两种情况都会出现：$\langle 1 \rangle = \mathbb{Z}/2$在$\mathbb{Z}/2$中，$\langle 1 \rangle = \mathbb{Z}$在$\mathbb{Z}$中。
2. 这些对构成真类：对每个集合$x$，只有一个元素的群$\{x\}$都是其中之一。@thm:aft-general需要一个集合，因为它的证明要用到以解集为索引的积。
3. 一对生成$\mathbb{Z}/2 \times \mathbb{Z}/2$当且仅当它的两个值不同且都不为零。这样的映射共有$3 \cdot 2 = 6$个。
:::

::: answer chk:aft-stone-cech
1. 设$L$是把$[0, 1]$的点$0$分成两个点$0'$和$0''$得到的空间，两个$0$的邻域按$[0, 1]$的方式构造。它是紧的，但$0'$和$0''$不能分离。设$f, g \colon [0, 1] \to L$为恒等映射，且$f(0) = 0'$和$g(0) = 0''$。它们的等化子是$(0, 1]$，它不闭，也不紧。
2. 取$D = \mathbb{N}$，上界是$|\beta \mathbb{N}| \le 2^{2^{\aleph_0}}$。这个界可以达到，但证明这一点还需更多的努力。
3. 从Sierpiński空间到豪斯多夫空间的连续映射$f$是常值映射。每个包含$f(0)$的开集的原像都是包含$0$的开集，而这样的集合只有整个空间。所以每个包含$f(0)$的开集也包含$f(1)$，从而包含$f(1) = f(0)$，因为豪斯多夫空间是$T_1$的。所以$\beta X$是一个点。
:::

::: answer chk:aft-special
1. $\mathbb{Z}/6$的子群是$0$、$\langle 3 \rangle$、$\langle 2 \rangle$和$\mathbb{Z}/6$，所以共有$4$个子对象。
2. 不。每个同态$\mathbb{Z}/2 \to \mathbb{Z}$都是零，因为$\mathbb{Z}$没有阶为$2$的元素。所以没有任何$h \colon \mathbb{Z}/2 \to \mathbb{Z}$能把恒等映射和零映射分开。
3. 由于$\mathcal{A}$是良幂的，索引集$I$是集合。该图的对象为$A_i$和$P$，箭头为$m_i$，所以它由小范畴索引。
:::

::: answer chk:aft-representable
1. 群 $\mathbb{Z}/2$，带有普遍元素 $1$：同态 $\mathbb{Z}/2 \to G$是元素 $a$，具有 $a^2 = 1$。
2. 是的。映射$\{0, 1\} \to X$是一对点，因此$X \times X \cong \mathsf{Set}(\{0, 1\}, X)$，且对$X$自然成立。集合$\{0, 1\}$表示它，并由@thm:lim-hom-preserves知它保持极限。
3. 它不保持乘积。在$\mathbb{Z}/2 \times \mathbb{Z}/2$中，元素$(1, 0)$的阶是$2$，但它不是两个阶为$2$的元素组成的一对。
:::

## 练习题

::: solution exr:aft-grp-weakly-initial
设 $f \colon \{a\} \to H$，且$f(a) = h$。子群$\langle h \rangle$是循环群，因此存在同构$\varphi$，从$\mathbb{Z}/n$或从$\mathbb{Z}$映满$\langle h \rangle$，且满足$\varphi(1) = h$。于是$f$分解为$a \mapsto 1$，再接$\varphi$，最后包含到$H$中。这些配对构成一个可数集，因此是解集。配对$(\mathbb{Z}, 1)$是初始的：对每个$(H, h)$，同态$k \mapsto h^k$都是唯一满足$1 \mapsto h$的那个。
:::

::: solution exr:aft-subobjects-count
$\mathbb{Z}/12$的子对象是它的子群。循环群对每个阶的因数都有一个子群，因此有$6$：阶为$1, 2, 3, 4, 6, 12$的子群。

对于不可分空间$X$，有$2$个点，子对象是具有包含子空间拓扑的拓扑的子集$A$。空集具有$1$拓扑，每个$2$单点集具有$1$，而$X$本身具有$4$：不可分拓扑、离散拓扑以及两种西尔皮恩斯基拓扑。因此共有$7$个子对象。
:::

::: solution exr:aft-interval-coseparator
设 $h(z) = (1 + \operatorname{Re} z)/2$。则 $h(1) = 1$ 且 $h(i) = 1/2$。对于第二部分，令 $f, g \colon \{\ast\} \to [0, 1]$ 取值 $0$ 和 $1$。每个连续映射$h \colon [0, 1] \to \{0, 1\}$都是常值的，因为$[0, 1]$是连通的。所以$h \circ f = h \circ g$，因此$\{0, 1\}$不是余分离子。
:::

::: solution exr:aft-complete-lattice
映射$G$保持最大下界：$G(A \cap B) = 1$当且仅当$0 \in A$和$0 \in B$；空交$\{0, 1\}$映射到$1$，即$P$的顶元素。它的左伴随是$F(0) = \varnothing$和$F(1) = \{0\}$，即逗号范畴中的最小集合：$\{0\} \subseteq A$当且仅当$1 \le G(A)$。

映射$G'$不保持它们：$G'(\{0\} \cap \{1\}) = G'(\varnothing) = 0$，但$G'(\{0\}) = G'(\{1\}) = 1$。在@alg:aft-poset的$x = 1$处，逗号范畴由所有非空子集组成。它的最大下界是$\varnothing$，并且第4步停止，因为$1 \not\le G'(\varnothing)$。
:::

::: solution exr:aft-initial-limit
一个锥体$(L, p)$覆盖$1_{\mathcal{C}}$，对每个$X$有一个边$p_X \colon L \to X$，对每个$f \colon Y \to X$有一个$f \circ p_Y = p_X$。

设$I$是初始对象，设$p_X$是唯一的态射$I \to X$。由唯一性，锥条件成立。设$(T, t)$是一个锥。$p_X \colon I \to X$的锥条件给出$p_X \circ t_I = t_X$，因此$t_I$是锥的态射。若$u \colon T \to I$是另一个态射，则$u = p_I \circ u = t_I$，因为$p_I = 1_I$。所以$(I, p)$是极限。

反过来，设$(L, p)$是一个极限。$f = p_X \colon L \to X$的锥条件给出$p_X \circ p_L = p_X$对所有$X$成立。因此$p_L$和$1_L$都是从$(L, p)$到自身的锥态射，且$p_L = 1_L$成立。现在设$f \colon L \to X$是任意一个态射。锥条件给出$f = f \circ p_L = p_X$。所以$p_X$是唯一的态射$L \to X$，且$L$是初始的。
:::

::: solution exr:aft-free-ring
设 $\kappa = \max(|T|, \aleph_0)$。由 $T$生成的子环中的每一个元素都是形如 $\pm t_1 \cdots t_n$的有限项之和，且满足 $t_i \in T$。如同 @prop:aft-size-bound所述，这样的项至多有 $\kappa$个，由这些项构成的有限和至多有 $\kappa$种，依据 @thm:crd-hessenberg和 @thm:crd-union-bound。

范畴$\mathsf{CRing}$是完备的：乘积在每个坐标中分别取，而$f, g \colon R \to R'$的等化子是子环$\{ r : f(r) = g(r) \}$。遗忘函子保持这些乘积和等化子，因而保持所有极限。映射$S \to R$可分解为经由其像生成的子环。大小为$\max(|S|, \aleph_0)$的集合的子集上的环构成一个解集。因此，遗忘函子有左伴随。它把$S$映到多项式环$\mathbb{Z}[S]$，该环有相同的泛性质，由@thm:adj-unique可知。
:::

::: solution exr:aft-monoid-complete
对象$\ast$按集合$I$索引的若干拷贝的积，是态射集合$M$，带有投影$p_i$（$i \in I$），使得$m \mapsto (p_i \circ m)_i$是双射$M \to M^I$。当$M$有限且$|M| \ge 2$、$|I| = 2$时，这会给出$|M| = |M|^2$，但不成立。当$M$无限且$|I| = |M|$时，这会给出$|M| = |M|^{|M|} \ge 2^{|M|}$，与@thm:cantor-power-set矛盾。无论哪种情况，$M$都不完备，正如@thm:aft-freyd-preorder所预测的，因为$M$是小的，且不是预序。
:::

::: solution exr:aft-ab-solution-set
$\Sigma$中的某个配对是$(H_0, f_0)$，它是$(\mathbb{Z}, a \mapsto 1)$的一个拷贝，其中$\mathbb{Z}$的元素通过双射移到$\mathbb{N}$。$p(a)$在$(H_0, f_0)$处的分量具有无限阶。因此$p(a)$具有无限阶，且$n \mapsto n \, p(a)$是同构$\mathbb{Z} \to \langle p(a) \rangle$。这与@thm:adj-unique一致，因为$(\mathbb{Z}, 1)$是单个元素上的自由阿贝尔群。
:::

::: solution exr:aft-chaus-epi
假设$f$不是满射，令$y \in L \setminus f(K)$。集合$f(K)$是紧致的，因此是闭集（@thm:tcpt-compact-closed）。由于$L$是正规空间，Urysohn引理给出$h \colon L \to [0, 1]$，它在$f(K)$上满足$h = 0$，且满足$h(y) = 1$。令$k$为常值映射$0$。则$h \circ f = k \circ f$，但$h \ne k$，矛盾。
:::

::: solution exr:aft-commuting-pairs
关系$ab = ba$在积或子群中成立，当且仅当它在每个因子或整个群中成立。因此，$H$保持积和等化子，也保持所有极限。一对$(a, b)$位于可数子群$\langle a, b \rangle$中，因此，在集合$\mathbb{N}$的子集上的群中的交换对给出集合@thm:aft-representable。所以$H$是可表的。表示群是$\mathbb{Z}^2$，其通用元素为$(e_1, e_2)$：对于交换的$a$和$b$，映射$(m, n) \mapsto a^m b^n$是唯一满足$e_1 \mapsto a$和$e_2 \mapsto b$的同态。
:::

::: solution exr:aft-weakly-terminal
集合$W$在$\mathcal{C}$中是弱终的，当且仅当它在$\mathcal{C}^{\mathrm{op}}$中是弱始的；当$\mathcal{C}^{\mathrm{op}}$完备时，$\mathcal{C}$是余完备的。因此，将@thm:aft-initial用于$\mathcal{C}^{\mathrm{op}}$就得到对偶命题。@thm:aft-general的对偶表述是：设$\mathcal{C}$余完备，$F \colon \mathcal{C} \to \mathcal{D}$是一个函子。则$F$有右伴随，当且仅当$F$保持余极限，且$\mathcal{D}$的每个对象$Y$都有一组态射$g_i \colon F(A_i) \to Y$，使得每个$g \colon F(X) \to Y$都能分解为$g = g_i \circ F(h)$。

对于$U \colon \mathsf{Top} \to \mathsf{Set}$，由@thm:lim-top知，$\mathsf{Top}$是余完备的，且$U$保持余极限。令$g \colon U(X) \to S$。给$g(X)$赋予$g$的终拓扑。则$g$连续，等于映射$X \to g(X)$后接包含映射$g(X) \to S$。因此，$S$的子集上的空间及其包含映射构成对偶解集。右伴随把$S$映到$S$，并赋予不可分拓扑，因为到不可分空间的每个映射都连续。
:::

::: solution exr:aft-small-cocomplete
若$\mathcal{C}$小且余完备，则$\mathcal{C}^{\mathrm{op}}$小且完备，因此由@thm:aft-freyd-preorder是预序。于是$\mathcal{C}$是预序。

小完备范畴或小余完备范畴都是预序。在预序中，极限是最大下界，余极限是最小上界。若每个子集都有最大下界，则$S$的上界的最大下界是$S$的最小上界，反之亦然。因此完备与余完备是一回事。把同构的对象视为同一个，就得到等价的偏序集；由@prop:lim-complete-lattice知，它是完备格。
:::

::: solution exr:aft-haus-reflective
hausdorff空间的乘积是hausdorff的，如同@prop:aft-compact-complete中的证明所示，hausdorff空间的子空间也是hausdorff的。因此，hausdorff空间的乘积以及$\mathsf{Top}$中的等化子都包含在$\mathsf{Haus}$中。由@thm:lim-products-equalizers知，$\mathsf{Haus}$是完备的，且包含关系保持极限。一个映射$f \colon X \to Y$进入hausdorff空间，可分解为通过带有子空间拓扑的$f(X)$，这是一个最多有$|X|$个点的hausdorff空间。因此，$X$的子集上的hausdorff空间构成一个解集，且@thm:aft-general适用。

对于有两个原点$0'$和$0''$的直线$L$，令$q \colon L \to \mathbb{R}$把它们等同。设$f \colon L \to Y$，其中$Y$为Hausdorff空间。序列$1/n$同时收敛到$0'$和$0''$，因此$f(1/n)$同时收敛到$f(0')$和$f(0'')$。在Hausdorff空间中极限唯一，所以$f(0') = f(0'')$，并且对唯一一个映射$\bar f$有$f = \bar f \circ q$。映射$q$是商映射，因此$\bar f$连续。所以$L$的反射是$\mathbb{R}$。
:::

::: solution exr:aft-ab-coseparator
若$a$的阶为$n$，就把$a$映到$1/n$；若$a$具有无限阶，就把$a$映到$1/2$。这就给出$\varphi \colon \langle a \rangle \to \mathbb{Q}/\mathbb{Z}$，且$\varphi(a) \ne 0$。考虑由子群$B \supseteq \langle a \rangle$和$\varphi$的扩张$\psi$组成的配对$(B, \psi)$，按扩张关系排序。链的并集是其上界，所以Zorn引理给出一个极大配对$(B, \psi)$。

假设 $x \in A \setminus B$。若不存在倍数 $k x$ 满足 $k \ge 1$ 且位于 $B$ 内，则将 $\psi$ 延伸为 $\psi(b + kx) = \psi(b)$。否则，令 $n \ge 1$ 为满足 $n x \in B$ 的最小值，选取 $c$ 满足 $n c = \psi(n x)$，并设定 $\psi(b + kx) = \psi(b) + k c$。若 $b + kx = b' + k'x$，则 $(k - k') x \in B$，因此 $n$ 整除 $k - k'$。于是 $\psi(b' - b) = \psi((k - k') x) = ((k - k')/n) \, n c = (k - k') c$，故该延伸是良定义的。两种情形均与最大性矛盾，所以 $B = A$。

现在设 $f \ne g \colon X \to A$，且有 $a = f(y) - g(y) \ne 0$。扩张 $\psi$ 为 $\varphi$ 有 $\psi(f(y)) - \psi(g(y)) = \psi(a) \ne 0$。因此 $\mathbb{Q}/\mathbb{Z}$ 是一个分离子。范畴 $\mathsf{Ab}$ 是完备的，因为它子对象是子群，所以是良幂的，且其遗忘函子保持极限。因此 @thm:aft-special 给出一个左伴随。
:::

::: solution exr:aft-cocomplete
$\mathcal{A}^J$的极限在$J$的每一个对象上计算，因为一个关于函子图的锥是针对每个$j$的一族锥。所以$\mathcal{A}^J$是完备的。由于$\Delta(L)(j) = L$对每个$j$成立，$\Delta$将极限映射为一族极限，因此它保持极限。由@thm:aft-special可知，$\Delta$具有左伴随函子$\operatorname{colim}$。双射$\mathcal{A}(\operatorname{colim} D, X) \cong \mathcal{A}^J(D, \Delta X)$说明$\operatorname{colim} D$是$D$的余极限。所以$\mathcal{A}$是余完备的。

对于$\mathsf{CHaus}$，以$[0, 1]$为分离子时，所有余极限存在。一个由集合$I$索引的点的余积是一个对象$K$，具有$\mathsf{CHaus}(K, Y) \cong Y^I$。映射$I \to Y$是来自离散空间$I$的连续映射，因此$K = \beta I$。对于无限的$I$，这并非在$\mathsf{Top}$中的余积$I$，后者不具紧致性。
:::

::: solution exr:aft-regular-open
设 $C_n = \{x : x_n = 1\}$。一个基本开集固定有限多个坐标，因此是有限个集合 $C_n$ 及其补集的交集。每个这样的集合都是闭开集，因而为正则集。在 $\operatorname{RO}(C)$ 中，两个正则开集的交是它们的交集，闭开集的补集为其补集。因此，每个基本开集都包含在由 $C_n$ 生成的完整子代数中。一个正则开集 $V$ 是其中所含基本开集的并集，因而为其上确界，即该并集闭包的内部。所以，$C_n$ 生成了整个结构。

基本开集是可数的，且每个正则开集由其中包含的基本开集唯一确定。因此 $|\operatorname{RO}(C)| \le 2^{\aleph_0}$。对于另一个上界，设 $D_n$ 为 $x$ 中包含 $x_0 = \dots = x_{n-1} = 0$ 和 $x_n = 1$ 的基本开集。这些集合是闭开的且两两不相交。对于 $A \subseteq \mathbb{N}$，设 $V_A$ 为 $D_n$ 与 $n \in A$ 的合集。由于 $D_m$ 是闭开的且与其他 $D_n$ 不相交，$V_A \cap D_m$ 在 $m \in A$ 处为 $D_m$，其余情况为空。因此 $A \mapsto V_A$ 是一一对应的，且 $|\operatorname{RO}(C)| = 2^{\aleph_0}$。

一个在$\mathbb{N}$上的自由完备布尔代数会映射到$\operatorname{RO}(C)$，如@sec:aft-question所示，因此它至少有$2^{\aleph_0}$个元素。这并不矛盾。@thm:aft-gaifman-hales给出了所有大小的可数生成完备布尔代数，而一个自由代数会映射到其中每一个。
:::

::: solution exr:aft-compute
1. 约数是 $1, 2, 3, 4, 6, 12$ 对于 $Q$，是 $1, 2, 3, 6$ 对于 $P$。这个映射是 $G = (1, 2, 3, 2, 6, 6)$。按整除关系的最大的下界是最大公约数，且 $\gcd(\gcd(a, b), 6) = \gcd(\gcd(a, 6), \gcd(b, 6))$。空的最大下界 $12$ 映射到 $6$，即 $P$ 的顶端。因此 `PreservesMeets` 返回真值。这些程序通过该列表中的索引 $0, 1, \dots$ 存储偏序集的元素，所以它们保存 $G$ 为 $(0, 1, 2, 1, 3, 3)$。
2. 对于$x \mid 6$，$x$整除$\gcd(y, 6)$当且仅当$x$整除$y$。因此，$x$的逗点范畴是$Q$中$x$的倍数集合，其最大下界为$x$。于是$F(x) = x$是$P$到$Q$的包含关系。在程序的索引中，`LeftAdjoint`和`galois.LeftAdjoint`均返回$(0, 1, 2, 4)$。
3. 第一个列表包含$17$个循环子群$S_4$：平凡群，$9$阶为$2$的群，$4$阶为$3$的群，以及$3$阶为$4$的群。第二个列表包含$30$个$S_4$的所有子群，因为每个子群都由两个元素生成。在$576$个映射中，$216$个生成了$S_4$。
:::

::: solution exr:aft-lean
第一个命题是广义伴随函子定理。第二个是它的逆命题，其中将单位视为只有一个元素的解集：

```lean
import Mathlib.CategoryTheory.Adjunction.AdjointFunctorTheorems
open CategoryTheory Limits

universe v u u'

example {C : Type u} [Category.{v} C] {D : Type u'} [Category.{v} D]
    [HasLimits D] (G : D ⥤ C) [PreservesLimits G]
    (hG : SolutionSetCondition.{v} G) : G.IsRightAdjoint :=
  isRightAdjoint_of_preservesLimits_of_solutionSetCondition G hG

example {C : Type u} [Category.{v} C] {D : Type u'} [Category.{v} D]
    (G : D ⥤ C) [G.IsRightAdjoint] : SolutionSetCondition.{v} G :=
  solutionSetCondition_of_isRightAdjoint G
```

该定理还需要`LocallySmall.{v} D`，Lean将其找到为实例`locallySmall_self`，因为`D`的态射位于`Type v`中。
:::
