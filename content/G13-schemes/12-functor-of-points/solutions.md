---
title: 答案与解法
---

## 自我检验

::: answer chk:fop-opening
1. $\mathbb{F}_3$中的平方是$0$和$1$，所以$C(\mathbb{F}_3) = \{ (\pm 1, 0), (0, \pm 1) \}$。我们有$(0, 1)^2 = (-1, 0)$和$(0, 1)^3 = (0, -1)$。因此$(0, 1)$生成该群。
2. $\mathbb{F}_5$中的平方是$0, 1, 4$。等于$1$的和只有$1 + 0$和$0 + 1$。所以共有$4$个元素。
3. 元素为$(1, 0), (5, 0), (1, 4), (5, 4)$。它们是同态$C(\mathbb{Z}/8) \to C(\mathbb{Z}/4)$的核，因此构成一个子群。例如$(1, 4)^2 = (1 - 16, 8) = (1, 0)$和$(5, 0)(1, 4) = (5, 20) = (5, 4)$。
4. 它是$(x, y) \mapsto (x, y) \cdot (x, y)$，把角加倍。
:::

::: answer chk:fop-yoneda
1. 这样的规则是自函子$\mathbb{A}^1$到自身的自然映射。因此它由一个多项式$f \in \mathbb{Z}[t]$给出，并将$a$映射为$f(a)$。例子是$a \mapsto a^2$和$a \mapsto 3a^5 - 1$。将$0$映射为$0$，并将所有其他元素映射为$1$的规则与$\mathbb{Z} \to \mathbb{Z}/2$不相容，因为$2$映射为$0$。
2. 这些是不满足$0$模$2$且不满足$0$模$3$的数对。因此共有$3 \cdot 8 = 24$个。
3. 方程$ab = 0$在模$6$下成立，当且仅当它在模$2$和模$3$下都成立。共有$3 \cdot 5 = 15$个解。两条坐标轴包含$11$对。其余四个解为$(2, 3)$、$(4, 3)$、$(3, 2)$和$(3, 4)$。
4. 我们在$X$上，将仿射开子集上的态射粘合为一个态射$X \to Y$。
:::

::: answer chk:fop-zariski
1. 设$T$是两个非空开集$T_1$与$T_2$的不交并。在$T_1$上的常值映射$0$与在$T_2$上的常值映射$1$在空交集上一致。但不存在$T$上的常值映射能同时限制为这两个映射。
2. 它是满足以下条件的开集$D(\xi)$：在其中的点上，$\xi$的值不是$0$。$\xi$沿$g$的拉回是单位，当且仅当$g$的像包含于$D(\xi)$中。
3. 在域中，每个元素是$0$，或者是单位。但$F''$不是开子函子。取$T = \mathbb{A}^1$和坐标$\xi = x$，则拉回$g^\ast x$是$0$，当且仅当$g$通过闭子方案$V(x)$分解，而这不是开子方案。
:::

::: answer chk:fop-grassmannian
1. 它有$\binom{5}{2} = 10$张图卡，相对维数为$6$。$\operatorname{Gr}(3, 5)$也是如此。
2. 第一个是点：$(2, 3)$和$(1, 1)$是$\mathbb{Z}^2$的一组基。第二个不是点。在$\mathbb{Z}^2/\mathbb{Z}(4, 6)$中，$(2, 3)$的类不是$0$，其阶为$2$，因此这个商群不是自由群。
3. 由证明可知，$\mathbb{Z}_{(2)}$-点是$W_K \cap \mathbb{Z}_{(2)}^2$。它由$(2, 3)$张成，模$2$后得到由$(0, 1)$张成的直线。
4. 那么映射$g^\ast\mathcal{W} \to \mathcal{O}_{T'}^n$不一定是单射。因此$g^\ast\mathcal{W}$不是子模，也不存在这样的函子。在@pit:fop-submodule中，$2\mathbb{Z}$到$\mathbb{F}_2$的拉回的秩为$1$，它到$\mathbb{F}_2$的映射是$0$。
:::

::: answer chk:fop-tangent
1. 在点$(a, b)$处，对$(v_1, v_2)$的条件是$2bv_2 = 3a^2v_1$。在$(0, 0)$处，该条件为空，切空间是平面。在$(1, 1)$处，该条件是$2v_2 = 3v_1$。在域中，数$2$和$3$不同时为$0$，因此切空间是一条直线。
2. 它是由$e_1 + 2\varepsilon e_2 - \varepsilon e_3$张成的直线。
3. 满足$c \in k$的元素$c\varepsilon$，其平方都是$0$，因此$T_0F$的维数为$1$。集合$F(k)$只有一个元素$0$。
:::

::: answer chk:fop-groups
1. 设 $d = x_{11}x_{22} - x_{12}x_{21}$。同态是 $x_{11} \mapsto x_{22}/d$，$x_{22} \mapsto x_{11}/d$，$x_{12} \mapsto -x_{12}/d$，$x_{21} \mapsto -x_{21}/d$。
2. 不。我们有$(1 + s)(1 + t) = 1 + s + t + st$，且$st \ne 0$在$A$中。所以$s + t$的像不是两个像的乘积。
3. 纤维是$\operatorname{Spec}\mathbb{F}_p[x]/(x^6 - 1)$。当$p \ge 5$时，导数$6x^5$与$x^6 - 1$没有公共根，因此纤维是约化的。当$p = 2$时，多项式是$(x^3 - 1)^2$，当$p = 3$时，多项式是$(x^2 - 1)^3$，纤维不是约化的。
4. 我们有 $(1 + c\varepsilon)^n = 1 + nc\varepsilon$。所以 $T_1\mu_n$在 $k$中等于 $0$当且仅当 $n \ne 0$成立，且当 $k$的特征整除 $n$时，等于 $k$。
:::

::: answer chk:fop-moduli
1. 它是$Z = \operatorname{Spec} k[t, x]/(x^2 - t)$。对于$t = 0$，纤维是二重点$x^2 = 0$。对于$t = 1$，纤维由$x^2 = 1$给出。它们或是两个点$\pm 1$，或是二重点（如果$\operatorname{char} k = 2$成立）。
2. 它的环是$k[t, t^{-1}]$，这不是有限生成$k[t]$-模。所以$Z \to T$不是有限态射。
3. 是的，$\operatorname{Spec} k$是一个非空$k$-方案，证明中使用了$T = \mathbb{P}^1_k$。对于每个$T$，商都是$0$，$\operatorname{Spec} k$表示这个商。
4. 设$T = \mathbb{P}^1_k$。层$\mathcal{O}(1) \oplus \mathcal{O}$与秩为$2$的自由层在$U_0$和$U_1$上同构。它们在$T$上不同构，因为它们的二次外幂分别是$\mathcal{O}(1)$和$\mathcal{O}$。因此该函子不是 Zariski 层，也没有方案表示它。
:::

::: answer chk:fop-computing
1. 主元在第$1$列时，有$(1, a, b)$，满足$a, b \in \{ 0, 1 \}$；主元在第$2$列时，有$(0, 1, a)$；第$3$列时，有$(0, 0, 1)$。这些共$4 + 2 + 1 = 7$个。
2. 在$\mathbb{F}_3$上有$4$个点，每个点有$3$个提升。所以共有$12$个。
3. 该公式给出$8^4 \cdot \frac{1}{2} \cdot \frac{3}{4} = 1536 = 16 \cdot 96$。每个$\mathbb{Z}/4$上的矩阵都有$2^4 = 16$个提升至$\mathbb{Z}/8$，且可逆矩阵的提升仍是可逆的。
:::

::: answer chk:fop-next
1. 它是@prop:fop-sheaf第 1 部分。
2. 它是$A^n/W$，一个秩为$n - r$的局部自由模。
3. 映射必须是连续的。紧致无限集$T$有一个点$t$不是开集，且在$t$附近，数值必须接近$t$处的值。因此，$T$的拓扑把这一族数连在一起。
:::

::: solution exr:fop-integer-circle
设 $x^2 + y^2 = 1$ 为整数。则 $x^2 \le 1$ 和 $y^2 \le 1$，且两个平方中恰好有一个是 $1$。点为 $(\pm 1, 0)$ 和 $(0, \pm 1)$。点 $(0, 1)$ 的平方为 $(-1, 0)$，立方为 $(0, -1)$。因此该群是阶为 $4$ 的循环群。
:::

::: solution exr:fop-gl2-six
由中国剩余定理，$\mathbb{Z}/6 = \mathbb{Z}/2 \times \mathbb{Z}/3$。乘积环上的矩阵是一对矩阵，它可逆当且仅当两个矩阵都可逆。因此该数是$6 \cdot 48 = 288$。
:::

::: solution exr:fop-mu4
1. 在$\mathbb{F}_5$上，有$x^4 - 1 = (x - 1)(x - 2)(x - 3)(x - 4)$。有四个次数为$1$的点。该群是$\mathbb{F}_5^\times$，是阶为$4$的循环群。
2. 在$\mathbb{F}_7$上，有$x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$，且$-1$不是模$7$的平方。有两个次数为$1$的点和一个次数为$2$的点。该群是$\{ \pm 1 \}$。
3. 在$\mathbb{F}_2$上，有$x^4 - 1 = (x - 1)^4$。有一个次数为$1$、重数为$4$的点。群$\mu_4(\mathbb{F}_2)$是平凡群。
:::

::: solution exr:fop-cross
$0$上的点是$(a\varepsilon, b\varepsilon)$，其中$a, b \in k$；且$a\varepsilon \cdot b\varepsilon = 0$总成立。因此切空间是整个平面，维数为$2$。$(1, 0)$上的点是$(1 + a\varepsilon, b\varepsilon)$，乘积为$b\varepsilon$。所以$b = 0$，切空间是由向量$(a, 0)$张成的直线。
:::

::: solution exr:fop-idempotents
同态$\mathbb{Z}[x]/(x^2 - x) \to A$由$x$的像$e$给出，条件是$e^2 = e$。所以$E = \operatorname{Spec}\mathbb{Z}[x]/(x^2 - x)$表示环上的这个函子，并且$F(T) = E(T)$。

由中国剩余定理，$\mathbb{Z}[x]/(x^2 - x) \cong \mathbb{Z} \times \mathbb{Z}$。因此$E$是两个$\operatorname{Spec}\mathbb{Z}$的不交并。态射$T \to E$由其到$x = 1$的那份的逆像给出，因为每个方案到$\operatorname{Spec}\mathbb{Z}$都恰有一个态射。故$F(T)$是$T$的既开又闭子集的集合。
:::

::: hint exr:fop-squares
设$K = \mathbb{Q}(\sqrt{2})$，其共轭为$\sigma$。利用点的描述$X(K)$，其中点为同态$\kappa(x) \to K$。
:::

::: solution exr:fop-squares
设$K = \mathbb{Q}(\sqrt{2})$，并设$\sigma$是它的自同构，满足$\sigma(\sqrt{2}) = -\sqrt{2}$。假设方案$X$表示$F$。由@prop:schm-points，$X(K)$中的元素是一对$(x, \tau)$，其中$\tau : \kappa(x) \to K$。若$\sigma$固定它，则$\sigma\tau = \tau$。所以$\tau$的值在固定域$\mathbb{Q}$中，该元素来自$X(\mathbb{Q})$。因此$F(K)$中凡被$\sigma$固定的元素都来自$F(\mathbb{Q})$。但$2 = (\sqrt{2})^2$属于$F(K)$，且被$\sigma$固定，而$2$不是$\mathbb{Q}$中的平方元。所以没有方案表示$F$。
:::

::: solution exr:fop-circle-gm
对于$R$-代数$A$和$(x, y) \in C(A)$，令$u = x + iy$。由于$(x + iy)(x - iy) = x^2 + y^2 = 1$，它是单位。由$i^2 = -1$，有$(x + iy)(x' + iy') = (xx' - yy') + i(xy' + yx')$。所以$(x, y) \mapsto u$是同态$C(A) \to A^\times$。它对$A$是自然的。

逆映射是
$$ u \mapsto \Bigl(\frac{u + u^{-1}}{2},\ \frac{u - u^{-1}}{2i}\Bigr) . $$
这个点在圆上，因为$\frac{1}{4}\bigl((u + u^{-1})^2 - (u - u^{-1})^2\bigr) = 1$。两个映射互逆：$x - iy = u^{-1}$能还原出$x$和$y$，反过来，$\frac{1}{2}(u + u^{-1}) + \frac{1}{2}(u - u^{-1}) = u$。由@thm:fop-rings（它对每个环$R$都成立），这些方案同构，且同构保持乘积。

当$R = \mathbb{F}_{13}$时，取$i = 5$。点数是$|\mathbb{F}_{13}^\times| = 12$。
:::

::: solution exr:fop-characters
一个态射$\mathbb{G}_m \to \mathbb{G}_m$是$k[x, x^{-1}]$中的单位$f$。单位形如$cx^n$，其中$c \in k^\times$且$n \in \mathbb{Z}$。在点上，映射是$a \mapsto ca^n$。它是同态，当且仅当在$k[x^{\pm 1}, y^{\pm 1}]$中$cx^ny^n = cx^n \cdot cy^n$成立，即$c = c^2$。所以$c = 1$，而同态是满足$n \in \mathbb{Z}$的映射$a \mapsto a^n$。不同的$n$给出不同的同态。
:::

::: solution exr:fop-count-subspaces
我们数$\mathbb{F}_q^n$中由独立向量组成的列表$(v_1, \dots, v_r)$的个数。向量$v_{i + 1}$可以是$v_1, \dots, v_i$的张成空间之外的任意向量，该空间共有$q^i$个元素。因此共有$\prod_{i = 0}^{r - 1}(q^n - q^i)$个这样的列表。同理，用$n = r$做相同的论证，每个维数为$r$的子空间都有$\prod_{i = 0}^{r - 1}(q^r - q^i)$个基。两个数相除，就得到子空间的个数。

对于$r = 2$、$n = 4$，当$q = 2$时得到$15 \cdot 14/(3 \cdot 2) = 35$，当$q = 3$时得到$80 \cdot 78/(8 \cdot 6) = 130$。
:::

::: hint exr:fop-sequences
具有无限基$I$的向量空间的对偶，是$I$上所有函数组成的空间。它是可数集吗？
:::

::: solution exr:fop-sequences
1. 设$a_1, \dots, a_r$生成$A$的单位理想，并且$\xi_i \in F(A_{a_i})$在环$A_{a_ia_j}$上相互一致。对每个$m$，第$m$项恰好粘合成$A$中的一个元素，因为$A \mapsto A$是$\mathbb{A}^1$的函子。这样的元素中只有有限多个不为$0$，这是因为$\xi_i$只有有限个，且每个都只有有限多个不为$0$的项。所以$F$是扎里斯基层。

   $T_0F$的元素是满足$c_m \in k$且只有有限多个$c_m \ne 0$的序列$(c_1\varepsilon, c_2\varepsilon, \dots)$。加法和标量乘法都对每一项分别进行。因此$T_0F$是$\mathbb{F}_2$上的向量空间，具有可数无限基，也是可数无限集。
2. 假设$X$表示$F$，设$x \in X(k)$是序列$0$中的点。切空间的运算由函子定义。因此由@prop:fop-tangent可得$T_0F \cong \operatorname{Hom}_k(E, k)$，其中$E = \mathfrak{m}/\mathfrak{m}^2$。若$E$是有限维的，则其对偶是有限集。若$E$具有无限基$I$，则其对偶是所有函数$I \to \mathbb{F}_2$的集合，也就是$I$的所有子集构成的集合。这个集合不可数。两种情形下它都不是可数无限集，矛盾。
:::

::: solution exr:fop-separated
1. 设$x$是像点。复合映射$k \to \kappa(x) \to k$是恒等映射，因此$\kappa(x) = k$。我们在$X$的仿射开集$U = \operatorname{Spec} B$上检验该态射。若$x \in U$，则该态射由$k$-代数同态$B \to k$给出。它是满射，所以$\operatorname{Spec} k \to U$是闭浸入。若$x \notin U$，则$U$的逆像为空，而空概形是$U$的闭子概形。闭浸入在$X$上是局部的，因此结论成立。
2. 设$d : G \times_k G \to G$是点上的态射$(g, h) \mapsto gh^{-1}$。一对$(g, h) \in G(T) \times G(T)$满足$g = h$，当且仅当$d(g, h)$是$G(T)$的单位元。因此以对角线$G \to G \times_k G$、态射$d$、结构态射$G \to \operatorname{Spec} k$和$e : \operatorname{Spec} k \to G$构成的方形是纤维积。由第1部分可知，态射$e$是闭浸入。闭浸入的基变更换仍是闭浸入（@prop:fpr-immersions）。所以对角线是闭浸入，并且$G$是分离的。
:::

::: solution exr:fop-orthogonal
$1$上的点是形如$1 + \varepsilon N$的点，其中$N$是$k$上的矩阵。我们有
$$ (1 + \varepsilon N)^{\mathsf{T}}(1 + \varepsilon N) = 1 + \varepsilon(N + N^{\mathsf{T}}) . $$
所以切空间是具有$N^{\mathsf{T}} = -N$的矩阵空间。

若$\operatorname{char} k \ne 2$，则$N$的对角线是$0$，对角线上方的元素可以任意取值。维数为$n(n - 1)/2$。若$\operatorname{char} k = 2$，则条件是$N^{\mathsf{T}} = N$。此时对角线也可以任意取值，维数为$n(n + 1)/2$。

概形$\operatorname{O}_1$由$x^2 = 1$给出，所以它是$\mu_2$。当$\operatorname{char} k \ne 2$时，它由两个点$\operatorname{Spec} k$组成，并且是光滑的。当$\operatorname{char} k = 2$时，它是$\operatorname{Spec} k[x]/((x - 1)^2)$。它不是既约的，所以不光滑。
:::

::: hint exr:fop-alpha-mu
第2部分：把同态写成次数小于$p$的多项式$f$，它满足$f(x + y) = f(x)f(y)$，这里是在模$x^p$和$y^p$的意义下。比较关于$y$的线性项。
:::

::: solution exr:fop-alpha-mu
1. 在特征$p$下，我们有$x^p - 1 = (x - 1)^p$。因此$x \mapsto x - 1$给出同构$\mathbb{F}_p[x]/(x^p) \to \mathbb{F}_p[x]/(x^p - 1)$。
2. 态射$\alpha_p \to \mathbb{G}_m$是$\mathbb{F}_p[x]/(x^p)$的一个单位？它表示为一个多项式$f = f_0 + f_1x + \dots + f_{p - 1}x^{p - 1}$。它恰好是群同态，当且仅当
$$ f(x + y) = f(x)f(y) \quad\text{in } \mathbb{F}_p[x, y]/(x^p, y^p) . $$
   单位元映到单位元，所以$f_0 = 1$。我们比较$y$的系数。这些系数是$x$的多项式，次数小于$p$，由此得到$f'(x) = f_1f(x)$。$f'$中$x^{p - 1}$的系数是$0$，所以$f_1f_{p - 1} = 0$。比较$x^{m - 1}$的系数，对$1 \le m \le p - 1$得到$mf_m = f_1f_{m - 1}$，由此推出$m!f_m = f_1^m$。取$m = p - 1$可得$f_1^p = 0$。所以$f_1 = 0$，于是对所有满足$m \ge 1$的$f_m$，都有$0$，并且$f = 1$。

   一个同构$\alpha_p \to \mu_p$接着包含映射$\mu_p \to \mathbb{G}_m$将是一个在点上单射的同态。平凡同态在$\alpha_p(\mathbb{F}_p[\varepsilon])$上不是单射的，而$p$有；所以不存在这样的同构。
:::

::: solution exr:fop-distinct-points
态射$Z \to T$是平坦且有限展示的，因为在$T$上局部地它由自由代数$A[x]/(f)$给出。一个态射是étale的，当且仅当它是光滑的且相对维数为$0$（@def:smo-etale）。由于$T$是局部诺特的，由@thm:flm-smooth可知可以在纤维上检验这一点。位于$t \in T$上的纤维是$\operatorname{Spec}\kappa[x]/(f_t)$，其中$\kappa = \kappa(t)$，而$f_t$是$f$的像。

由一元单方程的雅可比判别法，这条纤维在$\kappa$上是étale的，当且仅当$f_t$和它的导数$f_t'$生成$\kappa[x]$的单位理想。这意味着$f_t$在$\kappa$的代数闭包中没有重根。由判别式的性质，这恰好等价于$\Delta(t) = \Delta(c_1(t), \dots, c_n(t)) \ne 0$在$\kappa$中成立。

所以$Z \to T$是étale当且仅当$\Delta(t) \ne 0$对所有$t \in T$成立。这说明$T \to \mathbb{A}^n$的像在$D(\Delta)$中。
:::

::: solution exr:fop-frobenius
1. 在$\mathbb{G}_a$上核为$K(A) = \{ a : a^p = 0 \}$，在$\mathbb{G}_m$上核为$\{ a : a^p = 1 \}$。因此$K$是$\alpha_p$和$\mu_p$。

   对于$\mathbb{G}_a$，态射$\varphi$是$k$-代数的同态$k[x] \to k[x]$，且$x \mapsto x^p$。它是单射，像为$R = k[x^p]$，并且$k[x]$在$R$上整。因此$R$的每个素理想都是$\mathfrak{q} \cap R$，其中$\mathfrak{q}$是$k[x]$的素理想。对于$g \in k[x]$，我们有$g^p \in R$，因为和的$p$次幂等于$p$次幂之和。现在$g \in \mathfrak{q}$当且仅当$g^p \in \mathfrak{q} \cap R$。因此$\mathfrak{q} \cap R$决定$\mathfrak{q}$，且$\varphi$在点上是双射。空间$\mathbb{G}_m$是开子集$D(x)$，它与自身的逆像重合。所以$\varphi$在那里也是双射。
2. 元素$\varepsilon \in \alpha_p(k[\varepsilon])$和$1 + \varepsilon \in \mu_p(k[\varepsilon])$都不是单位元。所以$K$不是平凡的。在代数闭域中，每个元素$a$都有$p$次根，因为$x^p - a$有零点，并且$a \ne 0$的根不是$0$。但对$A = k[x, x^{-1}]$而言，单位$x$不是$p$次幂。所以两种情况下$G(A) \to G(A)$都不是满射。
:::

::: hint exr:fop-hilbert-tangent
第一部分使用@thm:flt-ideal-criterion。环$k[\varepsilon]$只有三个理想。第二部分查看@prop:fop-tangent-grassmannian。
:::

::: solution exr:fop-hilbert-tangent
1. $k[\varepsilon]$的理想是$0$、$(\varepsilon)$和$(1)$。由@thm:flt-ideal-criterion可知，模$M$是平坦的，当且仅当$(\varepsilon) \otimes M \to M$是单射。由$\varepsilon \mapsto 1$可知，理想$(\varepsilon)$同构于$k[\varepsilon]/(\varepsilon)$。所以$(\varepsilon) \otimes M \cong M/\varepsilon M$，并且该映射变为$m + \varepsilon M \mapsto \varepsilon m$。它恰好是单射，当且仅当$\varepsilon m = 0$蕴含$m \in \varepsilon M$。
2. 对于$\varphi \in \operatorname{Hom}_B(I, B/I)$，设
$$ J_\varphi = \{ a + \varepsilon b : a \in I,\ b + I = \varphi(a) \} . $$
   它对加法封闭。对$c + \varepsilon d \in B[\varepsilon]$，我们有$(c + \varepsilon d)(a + \varepsilon b) = ca + \varepsilon(cb + da)$，且$cb + da + I = c\varphi(a) = \varphi(ca)$。所以$J_\varphi$是理想，它在$B$中的像是$I$。设$M = B[\varepsilon]/J_\varphi$，并设$m$是$c + \varepsilon d$的类，且$\varepsilon m = 0$。那么$\varepsilon c \in J_\varphi$，所以$c + I = \varphi(0) = 0$且$c \in I$。取$b$使$b + I = \varphi(c)$。那么$c + \varepsilon b \in J_\varphi$，且$m$是$\varepsilon(d - b)$的类。由第1部分可知，模$M$是平坦的。

   反过来，设$J$是一个变形。我们断言$\varepsilon c \in J$当且仅当$c \in I$。若$c \in I$，则存在$c + \varepsilon b \in J$，且$\varepsilon c = \varepsilon(c + \varepsilon b) \in J$。若$\varepsilon c \in J$，则由第1部分可知，$c$的类属于$\varepsilon M$。因此对某个$e \in B$有$c - \varepsilon e \in J$，且$c \in I$。对$a \in I$，取$a + \varepsilon b \in J$。由断言可知，$b$在相差一个$I$的意义下唯一。我们令$\varphi(a) = b + I$。这个映射是$B$-线性的，因为$J$是理想，且$J = J_\varphi$。这两个构造互为逆映射。
3. 设$B = k[x, y]$。环$B/I$以$1, x, y$为基。对于变形$J$，环$B[\varepsilon]/J$在$k[\varepsilon]$上是有限环，因为它由$1, x, y$的提升张成。所以每个变形都是$\mathbb{A}^2_k$的希尔伯特函子的一个点，其切空间是$\operatorname{Hom}_B(I, B/I)$。

   理想$I$由$x^2, xy, y^2$生成，它们之间的所有关系都来自$y \cdot x^2 = x \cdot xy$和$y \cdot xy = x \cdot y^2$。因此，同态是$B/I$中的三元组$(a, b, c)$，满足$ya = xb$和$yb = xc$。设$a_0, b_0, c_0$为常数项。$x$与$y$分别与$x$和$y$的乘积在$B/I$中为$0$。因此，条件是$a_0y = b_0x$和$b_0y = c_0x$，即$a_0 = b_0 = c_0 = 0$。线性项是自由的，共有$3 \cdot 2 = 6$个。维数是$6$。
:::

::: solution exr:fop-count-mod-m
1. 每个秩为$r$的直和因子$W$（来自$(\mathbb{Z}/m)^n$）都是自由模，因为$\mathbb{Z}/m$是有限多个局部环的乘积。一个$r \times n$矩阵的行构成某个直和因子的基，当且仅当它的大小为$r$的子式生成单位理想。这意味着这些行在每个整除$m$的素数$p$处都线性无关。每个$W$有$|\operatorname{GL}_r(\mathbb{Z}/m)|$个基。因此，我们统计那些子式与$m$的最大公约数为$1$的矩阵，再进行除法运算。函数`Summands`在`examples/G13/functors/`中完成这一操作。对于$\operatorname{Gr}(2, 4)$和$m = 2, 3, 4$，它求得$35, 130, 560$。
2. 对于$m = \prod p^e$，这个数是
$$ \prod_{p \mid m} p^{(e - 1)r(n - r)} \prod_{i = 0}^{r - 1}\frac{p^n - p^i}{p^r - p^i} . $$
   环的乘积上的点是点的列表；通过坐标图，一个点在$\mathbb{F}_p$上有$p^{(e - 1)r(n - r)}$个提升，对应到$\mathbb{Z}/p^e$。对于$r = 1$，$n = 2$时，这是$\prod_{p \mid m}(p^e + p^{e - 1}) = m\prod_{p \mid m}(1 + 1/p)$。对于素数$m$，它是$m + 1$。若$m = p^e$且$e \ge 2$，则它是$m + p^{e - 1} > m + 1$。若两个不同的素数$p$和$q$都整除$m$，则它大于$m + m/p > m + 1$。因此，恰好当$m$是素数时，这些数完全一致。程序验证了该公式在$m \le 12$范围内成立。
:::

::: solution exr:fop-lean
```lean
import Mathlib

open LaurentPolynomial

example (A : Type*) [CommRing A] (u : Aˣ) :
    ∃! f : ℤ[T;T⁻¹] →+* A, f (T 1) = u := by
  refine ⟨eval₂ (Int.castRingHom A) u, by simp, fun g hg => ?_⟩
  refine IsLocalization.ringHom_ext (Submonoid.powers (Polynomial.X : Polynomial ℤ)) ?_
  refine Polynomial.ringHom_ext' (RingHom.ext_int _ _) ?_
  simp [hg]
```

从理论上说：环$\mathbb{Z}[T, T^{-1}]$是$\mathbb{Z}[T]$在$T$的幂处的局部化。从$\mathbb{Z}[T]$出发的同态由$T$的像$u$给出；当且仅当$u$是单位时，它恰好以一种方式延拓到局部化。因此，$\operatorname{Spec}\mathbb{Z}[T, T^{-1}] = \mathbb{G}_m$表示$A \mapsto A^\times$。Lean 的证明用`LaurentPolynomial.eval₂`说明存在性，用`IsLocalization.ringHom_ext`说明唯一性。
:::
