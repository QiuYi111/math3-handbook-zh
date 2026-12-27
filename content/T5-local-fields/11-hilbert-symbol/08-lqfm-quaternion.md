---
title: 四元数代数
---

秩为$4$的单个各向异性形式是代数的范数。我们记$\mathsf A_{a, b}$为@def:csa-quaternion-algebra的四元数代数，因为本章中$(a, b)$是符号。它具有基$1, i, j, ij$，满足$i^2 = a$、$j^2 = b$和$ji = -ij$。由@eq:csa-norm可知，其范数是二次型。
$$ N(x_0 + x_1i + x_2j + x_3ij) = x_0^2 - ax_1^2 - bx_2^2 + abx_3^2 , \qquad N \cong \langle 1, -a, -b, ab \rangle . $$ {#eq:lqfm-quaternion-norm}
范数是乘性的，$N(xy) = N(x)N(y)$（@prop:csa-quaternion-norm）。由@prop:csa-quaternion-simple可知有两种情况。如果$N$是等价的，则$\mathsf A_{a, b} \cong M_2(K)$，即矩阵代数。如果$N$是各向异的，则$\mathsf A_{a, b}$是除环。

一个四元数$x_0 + v$带有$v = x_1i + x_2j + x_3ij$，其*纯部分*为$v$。若一个四元数满足$x_0 = 0$，则称为*纯四元数*。对于纯$v$，有$N(v) = -v^2$。

::: lemma lem:lqfm-quaternion-norm (范数决定代数) {lean="none: Mathlib has quaternion algebras, but not the link between their isomorphism and their norm forms"}
设$K$是一个特征不等于$2$的域。两个$K$上的四元数代数若且仅若它们的范数是等价的二次型。
:::

::: proof
从代数到范数。纯四元数可以在不引入基的情况下进行描述。由$(x_0 + v)^2 = x_0^2 + v^2 + 2x_0v$和$v^2 = -N(v) \in K$可知，$x^2 \in K$当且仅当$x_0 = 0$或$v = 0$。因此，$x \neq 0$是纯四元数当且仅当$x^2 \in K$且$x \notin K$。故代数同构$\varphi : \mathsf A \to \mathsf A'$将纯四元数映射到纯四元数。它在$K$上是恒等变换。所以$N(\varphi(x_0 + v)) = x_0^2 - \varphi(v)^2 = x_0^2 - v^2 = N(x_0 + v)$，且范数等价。

从范数到代数。设$\mathsf A = \mathsf A_{a, b}$和$\mathsf A'$具有等价范数。设$N_0$和$N_0'$为纯四元数空间$V$和$V'$上的范数。则$N \cong \langle 1 \rangle \perp N_0$和$N' \cong \langle 1 \rangle \perp N_0'$。由@thm:lqfm-cancellation得$N_0 \cong N_0'$。因此存在一个线性双射$f : V \to V'$，满足$N_0'(f(v)) = N_0(v)$。令$u = f(i)$和$w = f(j)$。则$u^2 = -N_0'(u) = -N_0(i) = a$，同样地，$w^2 = b$。现在$i$和$j$在$N_0$下正交，所以$u$和$w$在$N_0'$下正交。因此$N_0'(u + w) = N_0'(u) + N_0'(w)$，即$(u + w)^2 = u^2 + w^2$。这说明$uw + wu = 0$。由@lem:csa-quaternion-maps可知存在一个同态$\varphi : \mathsf A_{a, b} \to \mathsf A'$，满足$\varphi(i) = u$和$\varphi(j) = w$。其核是一个理想且不包含$1$。由于$\mathsf A_{a, b}$是单代数，故$\varphi$是单射的。两个代数的维数均为$4$，所以$\varphi$是同构。
:::

::: theorem thm:lqfm-quaternion (局部域上的四元数代数) {lean="none: the proof needs the Hilbert symbol as a norm condition and the norm forms of quaternion algebras, which this library has not stated yet"}
设$K$为特征不等于$2$的局部域。

1. 对于$a, b \in K^\times$，我们有$\mathsf A_{a, b} \cong M_2(K)$当且仅当$(a, b) = 1$。
2. 至多同构意义下存在一个四元数代数$D$ over $K$，它是除环。所以$\mathsf A_{a, b} \cong D$当且仅当$(a, b) = -1$。
3. 至等价为止，$D$的范数是$K$上秩为$4$的唯一非退化二次型。
:::

::: proof
1. 我们证明$N$是迷向的当且仅当$(a, b) = 1$。设$(a, b) = 1$和$z^2 = ax^2 + by^2$满足$(x, y, z) \neq 0$。则$z + xi + yj \neq 0$的范数为$z^2 - ax^2 - by^2 = 0$。反过来，设$N(x) = 0$满足$x \neq 0$。这意味着$x_0^2 - ax_1^2 = b\,(x_2^2 - ax_3^2)$。若$a$是平方，则$(a, b) = 1$。若不是，则两边分别是$\alpha = x_0 + x_1\sqrt a$的范数和$b$乘以$\beta = x_2 + x_3\sqrt a$的范数。若$\alpha$和$\beta$之一为$0$，则另一个也是，且$x = 0$。所以两者都不为$0$，且$b = N(\alpha/\beta)$。由@prop:lqfm-norm得$(a, b) = 1$。

2. 由@thm:lqfm-symbol可知存在$a, b$具有$(a, b) = -1$，因此存在一个除环。其范数是秩为$4$的无向量型。由@cor:lqfm-anisotropic可知，所有秩为$4$的无向量型均等价。因此两个这样的除环的范数等价，且由@lem:lqfm-quaternion-norm可知这两个除环同构。

3. 这又是同一个推论。
:::

第一部分在每个域上成立，如果我们把$(a, b) = 1$理解为@prop:lqfm-norm的条件。其余两部分特殊。在$\mathbb{Q}$上存在无穷多个四元数除法代数。在$\mathbb{R}$上该定理成立，且$D$是哈密顿代数。对于第3部分在$\mathbb{R}$上的情况，我们必须加上“至符号”的说明，因为形式$-N$也是无理的。

该定理解释了判别式。范数$\langle 1, -a, -b, ab \rangle$的判别式恒为$1$，且通过使用@eq:lqfm-rules的简短计算可得$\varepsilon = (-1, -1)(a, b)$。因此，@thm:lqfm-isotropy中存在零点的条件$\varepsilon = (-1, -1)$等同于条件$(a, b) = 1$。

::: example ex:lqfm-hamilton (在每个位上的哈密顿四元数)
设 $a = b = -1$。符号 $(-1, -1)_v$ 对 $v = 2$ 和 $v = \infty$ 是 $-1$，对奇数 $p$ 是 $1$。因此，系数在 $\mathbb{Q}_p$ 中的四元数是奇数 $p$ 的代数 $M_2(\mathbb{Q}_p)$，且是对 $p = 2$ 的除代数。这又是 @ex:lqfm-sums-of-squares 对 $n = 4$ 的结果。

在$\mathbb{Q}_2$上也有$(5, 2) = -1$。所以$\mathsf A_{5, 2} \cong \mathsf A_{-1, -1}$。为了看清这一点，我们在$\mathsf A_{-1, -1}$中寻找一个满足$u^2 = 5$的纯$u = xi + yj + zij$，即满足$x^2 + y^2 + z^2 = -5$。一个解是$u = i + j + \sqrt{-7}\,ij$，因为$1 + 1 - 7 = -5$。
:::

## 从内部看除代数

除代数$D$具有一个赋值，如同次数为$4$的域扩张。为了看清这一点，我们取一个好的基。设$L = K(\sqrt\eta)$是某个合适单位$\eta$的无分歧二次扩张。对$K = \mathbb{Q}_2$，我们取$\eta = 5$。由@prop:lunr-norm-units得$(\eta, \pi) = -1$。所以$D \cong \mathsf A_{\eta, \pi}$。元素$x_0 + x_1i$构成$L$的一个副本，且每个$x \in D$都可写成$x = \alpha + \beta j$其中$\alpha, \beta \in L$。这里$j\alpha = \bar\alpha j$，其中$\bar\alpha$是共轭，且$j^2 = \pi$。那么@eq:lqfm-quaternion-norm给出
$$ N(\alpha + \beta j) = N_{L/K}(\alpha) - \pi N_{L/K}(\beta) . $$ {#eq:lqfm-norm-pair}

::: proposition prop:lqfm-quaternion-valuation (除代数的赋值) {lean="none: the proof is long and is left to a later pass"}
设$D = \mathsf A_{\eta, \pi}$如上所述，设$w(x) = v_K(N(x))$对于$x \in D$，满足$w(0) = \infty$。则
$$ w(\alpha + \beta j) = \min\bigl( 2v_L(\alpha),\ 2v_L(\beta) + 1 \bigr) , $$ {#eq:lqfm-quaternion-valuation}
并且对所有$x, y \in D$，有$w(xy) = w(x) + w(y)$和$w(x + y) \geq \min( w(x), w(y) )$。集合$\mathcal{O}_D = \{ x : w(x) \geq 0 \}$是环$\mathcal{O}_L \oplus \mathcal{O}_Lj$。满足$w(x) \geq 1$的元素构成理想$j\mathcal{O}_D$，而$\mathcal{O}_D/j\mathcal{O}_D$是含$q^2$个元素的域。
:::

::: proof
因为$L/K$是无分歧的，所以$v_K(N_{L/K}(\alpha)) = 2v_L(\alpha)$。因此@eq:lqfm-norm-pair中的第一项赋值为偶数，第二项赋值为奇数。两者不同，所以和的赋值取较小的那个。这就是@eq:lqfm-quaternion-valuation。乘积法则成立，因为$N$是乘性的。求和法则由@eq:lqfm-quaternion-valuation得出，因为$v_L$对坐标$\alpha$和$\beta$具有这一性质。

由@eq:lqfm-quaternion-valuation，$w(x) \geq 0$意味着$v_L(\alpha) \geq 0$和$v_L(\beta) \geq 0$。这两个法则表明$\mathcal{O}_D$是一个环。满足$w(x) \geq 1$的元素正是那些满足$v_L(\alpha) \geq 1$的元素。由于$w(j) = 1$，它们就是满足$w(y) \geq 0$的$jy$。商环是$\mathcal{O}_L/\pi\mathcal{O}_L$，即$L$的剩余域。
:::

@fig:lqfm-quaternion展示了$K = \mathbb{Q}_2$的基向量的层级。

::: figure fig:lqfm-quaternion {fig=t5-lqfm-quaternion width=0.8}
除代数$\mathsf A_{5, 2}$在$\mathbb{Q}_2$上的基$1, i, j, ij$，其中$i^2 = 5$和$j^2 = 2$，以及它乘以$2$的幂所得的倍数。高度是范数的赋值$w$。乘以$j$上升一个层级，乘以$2$上升两个层级。
:::

::: example ex:lqfm-quaternion-levels ($\mathbb{Q}_2$上的层级)
在$\mathsf A_{5, 2}$中，$1, i, j, ij$的范数是$1, -5, -2, 10$。所以它们的层级是$0, 0, 1, 1$，如图所示。正交基中的层级不能显示整个$\mathcal{O}_D$。元素$1 + i$的范数是$1 - 5 = -4$，层级是$2$，尽管$1$和$i$的层级是$0$。所以$\frac{1 + i}2$的层级是$0$，属于$\mathcal{O}_D$。在$L$中它是$\frac{1 + \sqrt5}2$，$x^2 - x - 1$的一个根。
:::

用第6章的语言，$D$在$K$上的剩余次数为$2$，分歧指数为$2$，$2 \cdot 2 = 4$是它的维数。$D$中的新内容是关系$j\alpha = \bar\alpha j$：用$j$作共轭作用，在剩余域上就是弗罗贝尼乌斯映射$c \mapsto c^q$。在域中它是恒等映射。

::: corollary cor:lqfm-quaternion-fields (一个代数中的所有二次扩张) {lean="none: the proof needs the uniqueness of the quaternion division algebra, which this library has not stated yet"}
设$K$为特征不为$2$的局部域，设$D$为其四元数除代数，且设$c \in K^\times$不是平方数。则存在$u \in D$，满足$u^2 = c$。所以$D$包含$K$的每个二次扩张的一个副本。
:::

::: proof
设$D \cong \mathsf A_{a, b}$。对纯四元数$u$，有$u^2 = ax_1^2 + bx_2^2 - abx_3^2$。这个秩为$3$的形式的判别式为$-1$。由@cor:lqfm-values，它表示除可能$-(-1) = 1$以外的每个类。所以它表示$c$。满足$x + yu$且$x, y \in K$的元素构成一个与$K(\sqrt c)$同构的域。
:::

在$\mathbb{Q}_2$上，一个维数为$4$的代数包含所有七个二次域。在T6中，关于$K$的中心除法代数的类构成一个群，即布雷尔群。对于局部域，它是$\mathbb{Q}/\mathbb{Z}$，而$D$的类是其唯一的阶为$2$的元素。

::: check chk:lqfm-quaternion
1. 在$\mathbb{Q}$的哪些位$v$处，$\mathsf A_{-1, 3}$在$\mathbb{Q}_v$上是除代数？
2. 求$w(x)$在$x = 2 + i + 3j$和$x = 3 + i + 2j$中的层级，视$\mathsf A_{5, 2}$在$\mathbb{Q}_2$上而定。
3. 设$D$是定义在局部域$K$上的四元数除环。证明每个$c \in K^\times$都是$D$中某元素的范数。
:::
