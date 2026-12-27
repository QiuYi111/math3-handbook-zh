---
title: 答案与解法
---

## 自我检测

::: answer chk:lim-products
1. 最小元素$0$是初对象，因为对每个$x$都有$0 \le x$，所以恰好有一个态射$0 \to x$。终对象必须是一个最大元素，因此不存在终对象。
2. $\langle f, g \rangle(t) = (t^2, t + 1)$。例如，它把$2$映到$(4, 3)$。
3. 积是最大公约数，$1$，余积是最小公倍数，$12$。
:::

::: answer chk:lim-equalizers
1. 等化子是$\{x : x^2 = x\} = \{0, 1\}$，它包含在$\mathbb{R}$中。
2. 差是$n \mapsto -3n$，像为$3\mathbb{Z}$。因此余等化子是$\mathbb{Z} \to \mathbb{Z}/3$。
3. 这个关系把$x$与$x + 3$粘合，由此得到类$\{0, 3\}$、$\{1, 4\}$和$\{2, 5\}$。所以共有$3$个类。
:::

::: answer chk:lim-pullbacks
1. 它是满足$m \equiv n \pmod 3$的数对$(m, n) \in \mathbb{Z}^2$的集合，并带有两个投影。
2. $f$在$0, 1, 2$上的纤维各有$2, 2, 2$个元素，$g$的纤维各有$2, 1, 1$个元素。所以$|X \times_Z Y| = 2 \cdot 2 + 2 \cdot 1 + 2 \cdot 1 = 8$。
3. 推出是$\{1, 2, 3\}$，带有两个包含映射。
:::

::: answer chk:lim-general
1. 以$T$为顶点的锥是一对态射$t_X \colon T \to X$和$t_Y \colon T \to Y$，满足$f \circ t_X = t_Y$，所以由$t_X$决定。三元组$(X, 1_X, f)$是一个锥。锥$(T, t_X, t_Y)$通过它分解为$m$，当且仅当$1_X \circ m = t_X$；因此$m = t_X$是唯一的分解，并且第二个方程$f \circ m = t_Y$成立。
2. 相容族是一对$(x_1, x_2)$，满足$x_1 \in \mathbb{Z}/3$、$x_2 \in \mathbb{Z}/9$和$x_1 = x_2 \bmod 3$。它由$x_2$决定，所以极限有$9$个元素，并且它到$\mathbb{Z}/9$的投影是双射。$5$的族是$(5 \bmod 3^n)_n = (2, 5, 5, 5, \dots)$。
3. 以$T$为顶点的锥是映射$t \colon T \to X$，且对所有$g$和$\tau$都有$g \cdot t(\tau) = t(\tau)$。所以$t$取值于不动点集$X^G$，且该锥恰好以一种方式通过包含映射$X^G \to X$分解。根据@prop:lim-set，余极限是用由$x \sim g \cdot x$生成的关系对$X$作商，而该关系已经是等价关系。它的等价类就是轨道。
:::

::: answer chk:lim-construction
1. 第一个积是$X \times Y$，每个对象对应一个因子。第二个对每个态射有一个因子：$1_X$、$1_Y$、$f$和$g$，所以它是$X \times Y \times Y \times Y$。于是$s(x, y) = (x, y, y, y)$和$t(x, y) = (x, y, f(x), g(x))$。当$y = f(x) = g(x)$时，它们相等。因此，等化子是由满足$f(x) = g(x)$的数对$(x, f(x))$组成的集合，它同构于$f$和$g$的等化子。
2. 下确界是$(0, 1) \cap (2, 3) = \varnothing$的内部，即空集。上确界是并集$(0, 1) \cup (2, 3)$，它是开集。
3. 同态$\mathbb{Q} \to K$是单射，所以$K$包含$\mathbb{Q}$的一个副本，并且对$n \ne 0$有$n \cdot 1 \ne 0$。因此$K$的特征为$0$。反过来，若$K$的特征为$0$，则每个满足$n \ne 0$的$n \cdot 1$都可逆，并且$m/n \mapsto (m \cdot 1)(n \cdot 1)^{-1}$是良定义的同态。
:::

::: answer chk:lim-preservation
1. 不对。这些包含关系是$n \mapsto (n, 0)$和$n \mapsto (0, n)$。从不相交并集$\mathbb{Z} \sqcup \mathbb{Z}$到$\mathbb{Z} \oplus \mathbb{Z}$的映射遗漏了$(1, 1)$，并且将两个零元素都映射到$(0, 0)$。集合的余积会使这个映射成为双射。
2. 从一点空间出发的每个映射都连续，所以$h \mapsto h(\ast)$是从$\operatorname{Hom}(\{\ast\}, X)$到集合$X$的双射。对连续映射$f \colon X \to Y$，映射$f \circ h$对应于$f(h(\ast))$，因此这些双射构成自然同构。
3. 乘积是$X \times Y$，有$2$个元素，$G$作用在第一个坐标上，它有$1$个轨道。余积是不交并，有$3$个元素和$2$个轨道。
:::

::: answer chk:lim-filtered
1. 第一个偏序集是滤过的：它有最大元素$c$，即终对象。第二个不是，因为$a$和$b$没有上界。
2. 配对$(n, x)$和$(n + 1, 2x)$通过映射$n \to n + 1$与$n + 1$上的恒等映射相关联。映射$[(n, x)] \mapsto x / 2^n$是良定义的，因为$2x / 2^{n+1} = x / 2^n$。该链中的映射都是单射，因此由@prop:lim-filtered-set可知，$(n, x)$与$(m, y)$在映射$n \le m$下具有相同的类，当且仅当$2^{m - n} x = y$，也就是说，当且仅当$x / 2^n = y / 2^m$。所以该映射是单射。它也是满射，因为$a / 2^n$是$(n, a)$的像。
3. $3 \in \mathbb{Z}/8$的类是$\mathbb{Z}[1/2] / \mathbb{Z}$中的$3/8$。它的阶是$8$。
:::

## 练习题

::: solution exr:lim-grp-terminal
每个群都恰好有一个到平凡群的同态，而平凡群到每个群都恰好有一个同态$e \mapsto e$。所以它既是终对象，也是始对象。

在$\mathsf{Ring}$中，环$\mathbb{Z}$是初始对象：同态必须把$1$送到$1$，所以它是$n \mapsto n \cdot 1$。零环$\{0\}$（其中$1 = 0$）是终对象。两者不同构，因为$\mathbb{Z}$有不止一个元素。
:::

::: solution exr:lim-poset-product
这两个投影是单调的。设$f \colon T \to P$和$g \colon T \to Q$是单调映射。映射$t \mapsto (f(t), g(t))$是单调的，因为$t \le t'$推出$f(t) \le f(t')$和$g(t) \le g(t')$。它是唯一一个具有投影$f$和$g$的映射，如$\mathsf{Set}$中那样。两个各含两个元素的全序集的积不是全序：$(0, 1)$和$(1, 0)$不可比较。
:::

::: solution exr:lim-z-equalizer
相等化子是$\{n : 4n = 10n\} = \{n : 6n = 0\} = \{0\}$。$\mathsf{Ab}$中的余相等化子是$\mathbb{Z} / \operatorname{im}(f - g) = \mathbb{Z} / 6\mathbb{Z}$，并带有商映射。

每个同态$\mathbb{Z} \to \mathbb{Z}$都是$n \mapsto a n$，其中$a$是$1$的像。对于$n \mapsto a n$和$n \mapsto b n$，相等化子是$\{n : (a - b) n = 0\}$。当$a = b$时，它是$\mathbb{Z}$；否则它是$\{0\}$。
:::

::: solution exr:lim-sets-two-three
余积是$X \sqcup Y = (X \times \{1\}) \cup (Y \times \{2\})$，它有$5$个元素。积是$X \times Y$，它有$6$个元素对。有$4^5 = 1024$个映射$X \sqcup Y \to Z$，也有$4^2 \cdot 4^3 = 1024$对映射。这两个数相等，因为余积的泛性质给出一个双射$\operatorname{Hom}(X \sqcup Y, Z) \to \operatorname{Hom}(X, Z) \times \operatorname{Hom}(Y, Z)$，$h \mapsto (h \circ \iota_1, h \circ \iota_2)$。
:::

::: solution exr:lim-mono-kernel-pair
此方块可交换，因为$f \circ 1_X = f \circ 1_X$。当对任意满足$f \circ a = f \circ b$的$a, b \colon T \to X$，都存在唯一的$m \colon T \to X$，使得$1_X \circ m = a$和$1_X \circ m = b$成立时，它是拉回。这样的$m$存在当且仅当$a = b$，此时它就是$m = a$。所以，此方块是拉回当且仅当$f \circ a = f \circ b$蕴含$a = b$，即当且仅当$f$是单态射。

在$\mathsf{Set}$中，$f$沿自身拉回得到$\{(x, x') : f(x) = f(x')\}$。它包含对角线，当$f$不是单射时，还包含满足$x \ne x'$的点对。
:::

::: solution exr:lim-cring-coproduct
概要。$A \otimes_{\mathbb{Z}} B$的乘法由张量积的泛性质两次推出，它是良定义的，并使$A \otimes_{\mathbb{Z}} B$成为以$1 \otimes 1$为单位元的交换环。这两个映射是环同态。设$\varphi \colon A \to R$和$\psi \colon B \to R$是到交换环的环同态。映射$(a, b) \mapsto \varphi(a) \psi(b)$对每个变量是可加的，因此给出一个可加映射$h$，满足$h(a \otimes b) = \varphi(a) \psi(b)$。由于$R$是交换的，它保持形如$a \otimes b$的元素的乘积；再由可加性，它保持所有元素的乘积。它满足$h(a \otimes 1) = \varphi(a)$和$h(1 \otimes b) = \psi(b)$。它是唯一的，因为元素$a \otimes b = (a \otimes 1)(1 \otimes b)$作为群生成$A \otimes_{\mathbb{Z}} B$。

$\mathbb{Z}[x]$和$\mathbb{Z}[y]$的余积是$\mathbb{Z}[x, y]$：一个同态$\mathbb{Z}[x, y] \to R$是一对$R$中的元素，也就是来自$\mathbb{Z}[x]$和$\mathbb{Z}[y]$的一对同态。$\mathbb{Z}/2$和$\mathbb{Z}/3$的余积是零环。一个同时接受来自$2 = 0$和$3 = 0$的同态的环满足$1 = 3 - 2 = 0$，所以它是零环。
:::

::: solution exr:lim-divisibility-lattice
在这个序中，最大下界是最大公因数。设$S \subseteq \mathbb{N}$非空。由$S$生成的$\mathbb{Z}$的子群是$d \mathbb{Z}$，其中$d \ge 0$。于是$d$整除$S$的每个元素，且$d$是$S$中元素的倍数之和。所以$S$的每个公因数都整除$d$，而$d$是最大下界。空集的最大下界是$0$，即最大元，因为每个$n$都整除$0$。由@prop:lim-complete-lattice可知，这个偏序集是完备格。

所有素数的乘积是它们的最大公因数，即$1$。它们的余积是它们的最小上界。每个素数都能整除的数只有$0$，所以余积是$0$。空族的积是终对象$0$，其余积是始对象$1$。
:::

::: solution exr:lim-grp-coproduct
由@ex:lim-coproducts可知，$\mathbb{Z} \ast \mathbb{Z}$是以$a = \iota_1(1)$和$b = \iota_2(1)$为生成元的自由群。该映射把$\mathbb{Z} \sqcup \mathbb{Z}$的两个零都送到单位元$e$，所以它不是单射。它的像是$a$和$b$的幂组成的集合。约化词$a b$两者都不是，所以该映射不是满射。$\mathsf{Set}$中的余积会使这个映射成为双射，所以$(U(\mathbb{Z} \ast \mathbb{Z}), U(\iota_1), U(\iota_2))$不是余积。
:::

::: solution exr:lim-wedge-pushout
由@thm:lim-top可知，不交并$X \sqcup Y$连同包含映射$\iota_X$、$\iota_Y$是$\mathsf{Top}$中的余积。设$q \colon X \sqcup Y \to X \vee Y$是把$x_0$与$y_0$粘合起来的商映射，并设$j_X = q \circ \iota_X$和$j_Y = q \circ \iota_Y$。它们在这一点上一致，因为$q(x_0) = q(y_0)$。设$a \colon X \to T$和$b \colon Y \to T$是满足$a(x_0) = b(y_0)$的连续映射。映射$[a, b] \colon X \sqcup Y \to T$是连续的，并且在$q$的每个等价类上为常值。由 G1，@thm:spq-quotient-universal，它恰好分解为$m \circ q$，其中$m$是唯一的连续映射。于是$m \circ j_X = a$和$m \circ j_Y = b$。另一个这样的$m'$满足$m' \circ q = [a, b]$，所以$m' = m$，因为$q$是满射。
:::

::: solution exr:lim-colimits-construction
设$\sigma, \tau \colon \coprod_{u \colon i \to j} D(i) \to \coprod_i D(i)$在$u$的项上由$\sigma \circ \iota_u = \iota_i$和$\tau \circ \iota_u = \iota_j \circ D(u)$给出。设$c \colon \coprod_i D(i) \to S$是$\sigma$和$\tau$的余相等化子，并设$s_i = c \circ \iota_i$。对于$u \colon i \to j$，
$$ s_j \circ D(u) = c \circ \tau \circ \iota_u = c \circ \sigma \circ \iota_u = s_i , $$
所以$(S, s)$是余锥。设$(T, t)$是余锥，并设$h \colon \coprod_i D(i) \to T$是满足$h \circ \iota_i = t_i$的态射。则对每个$u$有$h \circ \sigma \circ \iota_u = t_i = t_j \circ D(u) = h \circ \tau \circ \iota_u$，所以$h \circ \sigma = h \circ \tau$。恰好存在一个$m \colon S \to T$满足$m \circ c = h$，于是$m \circ s_i = t_i$。如果对所有$i$还有$m' \circ s_i = t_i$，那么由余积的性质得$m' \circ c = h$，并且由$c$是满态射得$m' = m$。

在$\mathsf{Set}$中，余积是元素对$(i, x)$的集合，余相等化子把$\sigma(u, x) = (i, x)$与$\tau(u, x) = (j, D(u)(x))$粘合。这就是@prop:lim-set的关系。
:::

::: solution exr:lim-hom-colimits
图$i \mapsto \operatorname{Hom}(D(i), X)$的形状是$J^{\mathrm{op}}$：一个态射$u \colon i \to j$给出映射$h \mapsto h \circ D(u)$，从$\operatorname{Hom}(D(j), X)$到$\operatorname{Hom}(D(i), X)$。由@prop:lim-set可知，它的极限是满足以下条件的族$(h_i)$的集合：对每个$u$有$h_j \circ D(u) = h_i$。这样的族是以$X$为顶点的、在$D$上的余锥。由余极限的性质，它恰好等于$(h \circ s_i)_i$，对唯一的$h \colon S \to X$成立。所以这个映射是双射。如同@thm:lim-hom-preserves的证明中那样，这个双射是锥的同构，所以配有映射$h \mapsto h \circ s_i$的$\operatorname{Hom}(S, X)$是极限。$\mathcal{C}$中的余极限是$\mathcal{C}^{\mathrm{op}}$中的极限，所以$\operatorname{Hom}(-, X)$把余极限送到极限。

设$q \colon B \to Q$是$f, g \colon A \to B$在$\mathsf{Grp}$中的余相等化子。由$h \mapsto h \circ q$，同态$Q \to X$对应于满足$k \circ f = k \circ g$的同态$k \colon B \to X$。
:::

::: solution exr:lim-pushout-pasting
*命题.* 在@prop:lim-pasting的图中，两个方块都可交换。假设左方块是推出。那么右方块是推出，当且仅当外围矩形是推出。

*证明.* 在$\mathcal{C}^{\mathrm{op}}$中，箭头反向，图变成两个并排的方块，$F$位于源端的角上。$\mathcal{C}$的左方块变成$\mathcal{C}^{\mathrm{op}}$的右方块，而$\mathcal{C}$中的推出是$\mathcal{C}^{\mathrm{op}}$中的拉回。所以@prop:lim-pasting中的命题对应于$\mathcal{C}^{\mathrm{op}}$中的命题，并由@thm:cat-duality成立。

*粘合.* 设$P = B \sqcup_A C$是$A \to B$和$A \to C$的推出，$Q = P \sqcup_C E$是$C \to P$和$C \to E$的推出。这两个方块构成如上图所示的图，其中左方块是推出。右方块是推出，所以外围矩形也是推出。因此$Q$是$A \to B$和复合映射$A \to C \to E$的推出，即$Q \cong B \sqcup_A E$。
:::

::: solution exr:lim-filtered-groups
1. 设$(k, u, v)$和$(k', u', v')$为两个选择。由@lem:lim-finite-cocone，由$i$、$j$、$k$、$k'$及四个态射构成的有限图有一个余锥，包含$a \colon k \to m$和$a' \colon k' \to m$，以及$a \circ u = a' \circ u'$和$a \circ v = a' \circ v'$。于是$D(a)$把$D(u)(x) D(v)(y)$映到$D(a u)(x) D(a v)(y)$，$D(a')$把$D(u')(x) D(v')(y)$映到同一个元素。所以这两个类是相等的。$[i, x]$的另一个代表元$(i', x')$满足$D(w)(x) = D(w')(x')$，其中$w \colon i \to l$和$w' \colon i' \to l$为某些元素；而乘积可以在$l$和$j$之后的对象上计算，经由$w$和$w'$的复合实现。所以该运算定义良好。由条件2，任意三个元素的代表元都落在某个$D(k)$中，而在那里该运算就是群$D(k)$的运算。所以它是结合的，单位元为$[i, e]$，逆元为$[i, x^{-1}]$。
2. 每个$s_i$都是同态：取$k = i$和$u = v = 1_i$。设$t_i \colon D(i) \to H$是同态构成的余锥，$h([i, x]) = t_i(x)$是集合间的映射。则
$$ h([i, x] \cdot [j, y]) = t_k(D(u)(x)) \, t_k(D(v)(y)) = t_i(x) \, t_j(y) , $$
所以$h$是同态。它是唯一的，因为作为集合映射它是唯一的。关于构造，另一个集合余极限上的群结构由$S$按@prop:lim-grp-creates证明中的方式转移得到。群构成的余锥$(T, t)$若是集合的余极限，则借助$m$和$m \circ s_i = t_i$，作为集合同构于$S$，而上面的计算表明$m$是同态。所以$(T, t)$是$\mathsf{Grp}$中的余极限，并且该函子反映滤过余极限。
3. 阿贝尔群链的并集中任意两个元素都落在链中的某个群里，在那里它们可交换。有限群链$\mathbb{Z}/2 \subseteq \mathbb{Z}/4 \subseteq \mathbb{Z}/8 \subseteq \cdots$，连同映射$x \mapsto 2x$，以无限普鲁弗群为余极限。
:::

::: solution exr:lim-fields-square
一个同态 $\mathbb{F}_4 \to \mathbb{F}_4$ 保持 $\mathbb{F}_2$ 不变，并将 $x^2 + x + 1$ 的一个根 $\omega$ 映射到根 $\omega$ 或 $\omega^2$。因此共有 $2$ 个同态，即恒等同态和 $x \mapsto x^2$。

设$(P, p_1, p_2)$是$\mathbb{F}_4$与自身的积。则$p_1 \colon P \to \mathbb{F}_4$是单射，所以$P$同构于$\mathbb{F}_4$的一个子域：同构于$\mathbb{F}_2$或$\mathbb{F}_4$。由积的性质，同态$\mathbb{F}_4 \to P$与同态对$\mathbb{F}_4 \to \mathbb{F}_4$一一对应，这样的对有$4$个。但不存在同态$\mathbb{F}_4 \to \mathbb{F}_2$，而同态$\mathbb{F}_4 \to \mathbb{F}_4$只有$2$个。这是矛盾。

@prop:lim-fields的证明是比较特征。这里两个因子都有特征$2$，所以特征为$2$的域可以同时有态射到这两个因子，我们必须转而数态射的个数。
:::

::: solution exr:lim-kan
1. 对于$f \colon T \to T'$，设$\Delta f$在每个$i$处具有成分$f$。其自然性方块如下所示：$1_{T'} \circ f = f \circ 1_T$。函子法则逐成分成立。自然变换$\Delta T \Rightarrow D$是族$t_i \colon T \to D(i)$，满足$D(u) \circ t_i = t_j \circ 1_T$，这是一个锥，如@sec:lim-general所示。
2. 对于$\alpha \colon D \Rightarrow D'$，态射$\alpha_i \circ p_i$构成$D'$上的一个锥，因为$D'(u) \circ \alpha_i \circ p_i = \alpha_j \circ D(u) \circ p_i = \alpha_j \circ p_j$。设$\lim \alpha$是它经由$\lim D'$的唯一分解。函子法则由分解的唯一性得出。该双射把$h \colon T \to \lim D$映到锥$(p_i \circ h)_i$。对于$g \colon T' \to T$，它把$h \circ g$映到$(p_i \circ h \circ g)_i$；对于$\alpha$，它把$\lim \alpha \circ h$映到$(\alpha_i \circ p_i \circ h)_i$。这些分别是$g$和$\alpha$在锥上的作用，所以该双射是自然的。
3. 对于具有两个对象的离散范畴，该函子将一对集合$(A, B)$映射为$A \times B$，并将一对态射$(f, g)$映射为$f \times g$。对于平行对，它将$f, g \colon X \to Y$映射为相等化子$\{x : f(x) = g(x)\}$，并将态射$(\alpha_0, \alpha_1)$映射为$\alpha_0$在相等化子上的限制。
:::

::: solution exr:lim-compactly-generated
概要。

1. 设$(S, s)$是紧生成空间$D(i)$在$\mathsf{Top}$中的余极限，且$A \subseteq S$满足：对每个$u \colon K \to S$，$u^{-1}(A)$是闭的。对于$v \colon K \to D(i)$，集合$v^{-1}(s_i^{-1}(A)) = (s_i \circ v)^{-1}(A)$是闭的。由于$D(i)$是紧生成空间，$s_i^{-1}(A)$是闭的，从而$A$在最终拓扑下是闭的。所以$S$是紧生成空间，并且它是全子范畴$\mathsf{CG}$中的余极限。
2. $kX$的闭集对有限并和任意交封闭，逆像也有这一性质，所以$kX$是一个空间。$X$的闭集在$kX$中是闭的，所以恒等映射$kX \to X$是连续的。由定义，映射$u \colon K \to X$连续地映入$kX$。所以从紧豪斯多夫空间到$X$和到$kX$的映射是相同的，因而$kX$是紧生成空间。设$T$是紧生成空间，$f \colon T \to X$连续，并设$A$在$kX$中是闭的。对每个$u \colon K \to T$，映射$f \circ u$从$K$到$X$，所以$u^{-1}(f^{-1}(A))$是闭的，从而$f^{-1}(A)$在$T$中是闭的。
3. 设$(L, p)$是$\mathsf{Top}$中的极限。从$kL$出发的映射$p_i$是连续的，所以它们构成$\mathsf{CG}$中的锥。从紧生成空间$T$出发的锥经由一个连续的$m$分解通过$L$；由第2部分，该映射连续地映入$kL$。它是唯一的，因为它在$\mathsf{Top}$中是唯一的。
:::

::: solution exr:lim-coeq-compute
1. 这个关系将$0 \sim 1$、$1 \sim 2$、$2 \sim 0$、$3 \sim 5$和$4 \sim 6$粘合在一起。等价类是$\{0, 1, 2\}$、$\{3, 5\}$、$\{4, 6\}$和$\{7\}$，因此共有$4$个等价类。`Coequalizer`返回等价类编号$(0, 0, 0, 1, 2, 1, 2, 3)$。
2. 用$b$表示$B$的点，用$c_0, c_1, c_2$表示$C$的点。$A$中的元素$0$把$b$粘到$c_0$，$1$把$b$粘到$c_2$。所以等价类是$\{b, c_0, c_2\}$和$\{c_1\}$，`Pushout`找出$2$个等价类。
3. 每一对至多使类数减少一，所以$5$对之后至少还剩$8 - 5 = 3$个类。要恰好达到$3$，每一对都必须连接两个不同的类。表$g = (1, 2, 5, 6, 7)$可行：它给出的类是$\{0, 1, 2, 5\}$、$\{3, 6\}$和$\{4, 7\}$。
:::

::: solution exr:lim-lean-terminal
这些态射是指向终端对象的态射，而两个复合也都是指向终端对象的态射，所以`hom_ext`证明它们等于恒等态射：

```lean
import Mathlib.CategoryTheory.Limits.Shapes.IsTerminal
open CategoryTheory Limits

example {C : Type*} [Category C] {T T' : C} (hT : IsTerminal T) (hT' : IsTerminal T') : T ≅ T' where
  hom := hT'.from T
  inv := hT.from T'
  hom_inv_id := hT.hom_ext _ _
  inv_hom_id := hT'.hom_ext _ _

example {C : Type*} [Category C] {T T' : C} (hT : IsTerminal T) (hT' : IsTerminal T') : T ≅ T' :=
  hT.uniqueUpToIso hT'
```

域`hom_inv_id`要求`hom ≫ inv = 𝟙 T`，即两个态射$T \to T$映入终端对象$T$，这正是@prop:lim-terminal-unique的参数。
:::
