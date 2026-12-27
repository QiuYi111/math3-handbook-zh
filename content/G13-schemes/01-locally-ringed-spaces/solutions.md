---
title: 答案与解法
---

## 自我检测

::: answer chk:lrs-opening
1. 这个环是$k[x]/(x^3)$，以$1, x, x^2$为基，因此维数是$3$。它记录了$p$中$1$、$x$和$x^2$的系数。前两个是$p(0)$和$p'(0)$；如果$1 + 1 \ne 0$，第三个就是$p''(0)/2$。
2. $(1 + x)/2$类。
3. 这个环是$\mathbb{Q}[x]/(x^2 - 2) \cong \mathbb{Q}(\sqrt{2})$。到$\mathbb{Q}$的同态会把$x$映成一个平方为$2$的有理数。因此不存在这样的同态。
:::

::: answer chk:lrs-basis
1. 在sheaf条件的证明中，将$t_V$和$t_{V'}$在$V \cap V'$上进行比较，这必须属于$\mathcal{B}$。在构造$\varphi_W$时，将$\alpha_U(s_U)$在$\mathcal{B}$的成员的交集上进行比较。在基于一个基的sheaf定义中也使用了这一点，当它提到$s_i|_{U_i \cap U_j}$时。
2. $W$是不交区间$(n, n + 1)$的并，其中$n \in \mathbb{Z}$。因此$\mathcal{F}(W)$是所有整数族的群$\prod_{n \in \mathbb{Z}} \mathbb{Z}$，也包括含无穷多个非$0$项的族。
3. 对于同构的情形：集合$X$和$\{\eta\}$都是连通的，因此$\underline{A}$在两者上都取值为$A$，限制映射都是恒等映射。如果$R \to K$是同构，那么这个层同构于$\underline{R}$。
4. 是的。如果$1 = 0$在$\mathcal{F}(X)$中，则$1 = 0$在$\mathcal{F}(U)$中对所有$U$成立，因为限制将$1$映射到$1$，并将$0$映射到$0$。所以$\mathcal{F}$是零层，所有茎是$0$。
:::

::: answer chk:lrs-gluing
1. 没有，因为三重交集为空。三个符号分别为$\varepsilon_{12}$、$\varepsilon_{23}$和$\varepsilon_{31}$。全局截面是一组整数三元组，满足$m_2 = \varepsilon_{12} m_1$、$m_3 = \varepsilon_{23} m_2$和$m_1 = \varepsilon_{31} m_3$。如果三个符号的乘积是$-1$，则$m_1 = -m_1$，只有$0$是全局截面。如果乘积是$1$，则存在一个项为$\pm 1$的全局截面，与它相乘给出从$\underline{\mathbb{Z}}$到自身的同构。因此，该层同构于$\underline{\mathbb{Z}}$当且仅当三个符号的乘积是$1$。
2. 兰兰将$(m, n) \in k^2$与$n = m$和$n = -m$配对，因此$2m = 0$。由于$1 + 1 \ne 0$，只剩下$0$。
3. $\{0\}$。截面$s$在$0$处的芽是$1$，其他各点处的茎是$0$。
:::

::: answer chk:lrs-images
1. $j^{-1}\mathcal{F}$在$x \in U$处的茎是$\mathcal{F}_x$。在$0$附近的小区间$V$内，集合$V \setminus \{0\}$有两个分支，因此$j_\ast\underline{\mathbb{Z}}$在$0$处的茎是$\mathbb{Z}^2$。
2. 如果$y \in V$，则$f_\ast\mathcal{F}(V)$是$\Gamma(X, \mathcal{F})$；否则它是$\mathcal{F}(\varnothing) = 0$。因此$f_\ast\mathcal{F}$是以$y$为支撑点的摩天大楼层，其群为$\Gamma(X, \mathcal{F})$。
3. 对于$\{\eta\}$的包含映射$j$，$j_\ast A$在$s$处的茎是$A$，虽然$s$不在像中。证明用到了像的补集是开集。对于$\mathbb{C} \setminus \{0\}$到$\mathbb{C}$的包含映射，正合性也不成立：$z$在$V \setminus \{0\}$的任何包含$0$的开集$V$上都没有对数。
:::

::: answer chk:lrs-ringed
1. 态射$(\{\ast\}, \mathbb{Z}) \to (\{\ast\}, \mathbb{Q})$是环同态$\mathbb{Q} \to \mathbb{Z}$。不存在这样的态射，因为$2$在$\mathbb{Q}$中是单位元，而在$\mathbb{Z}$中不是单位元。在另一个方向上，恰好存在一个，即包含映射$\mathbb{Z} \to \mathbb{Q}$。
2. 集合$\{x\}$是包含$x$的最小开集，因此茎是$\mathcal{O}_X(\{x\}) = k$。
3. $(\{\ast\}, \mathbb{C})$上的恒等映射与复共轭，见@rem:lrs-linear。
:::

::: answer chk:lrs-local
1. 具有$\mathbb{Z}/8$和$k[\varepsilon]$的，其极大理想为$(2)$和$(\varepsilon)$。环$\mathbb{Z}$有无穷多个极大理想，$\mathbb{Z}/6$有两个，零环则没有。
2. 两者都是局部环。$k$中唯一的非单位是$0$，它映到$0$。$k[\varepsilon]$中的非单位$b\varepsilon$映到$k$中的$0$。
3. 是的，同态$R \to R/\mathfrak{m}_R$将$\mathfrak{m}_R$映射到$0$，这是域的最大理想。
:::

::: answer chk:lrs-open
1. 在关于拓扑的步骤中，集合$\varphi_{ij}(V \cap U_{ij})$在$U_{ji}$中是开集，而我们需要它在$X_j$中也是开集。没有这一点，$\psi_i(X_i)$不一定在$X$中是开集。
2. 它是$\Gamma(X_1, \mathcal{O}_{X_1}) \times \Gamma(X_2, \mathcal{O}_{X_2}) \to \Gamma(U_{12}, \mathcal{O}_{X_1})$、$(a, b) \mapsto a|_{U_{12}} - \varphi_{12}^\flat(b|_{U_{21}})$的核。
3. 由$\varphi_{13} = \varphi_{23} \circ \varphi_{12}$得$\varphi_{13}^\flat = \varphi_{12}^\flat \circ \varphi_{23}^\flat$。这是共轭作用两次，因此是恒等变换。
:::

::: answer chk:lrs-values
1. 在$\eta$处，值为$7/4$和$10$，在$\mathbb{Q}$中。在$s$处，我们在$\mathbb{F}_5$中计算，其中$4 \cdot 4 = 16 = 1$。所以$f(s) = 7 \cdot 4 = 28 = 3$和$g(s) = 0$。因此$X_f = X$和$X_g = \{\eta\}$。
2. 这个空间有一个局部环$A$。如果$f$是$A$的单位，则$X_f = X$。如果$f \in \mathfrak{m}_A$，则$X_f = \varnothing$。
3. 这个空间有三个组成部分，每个开集和闭集都是其中一些部分的并集。因此存在$2^3 = 8$个幂等元。
4. 每个芽$e_x$是$0$或$1$，且在茎中$0 \ne 1$。所以$e_x \ne 0$当且仅当$e_x = 1$，即当且仅当$x \in X_e$。
:::

::: answer chk:lrs-computing
1. 对于$U_a$有$3$列，对于$a$、$c$和$d$，以及$2$行。对于$\{c, d\}$有$2$列且没有行，因此核是全部内容，其维数为$2$。
2. 设点为$x$、$y$和$z$，对应$U_x = \{x, y, z\}$、$U_y = \{y, z\}$和$U_z = \{z\}$。所有$V$均为$\mathbb{F}_p$，具有$r_{xy} = r_{yz} = 1$和$r_{xz} = 0$。$U_x$的方程为$s_y = s_x$、$s_z = s_y$和$s_z = 0$，因此核为$0$而非$V_x$。没有层具有这些值$V_x$以及这些限制映射。
3. 设 $V_s = \mathbb{F}_3$ 和 $V_\eta = 0$。节 $1$ 在 $s$ 处有芽 $1$，在 $\eta$ 处有芽 $0$。支撑是闭的（@prop:lrs-support），而 $\{\eta\}$ 不是闭的。因此，最后一个问题是“否”。
:::

## 练习题

::: solution exr:lrs-skyscraper
由@ex:lrs-two-point，这样的层就是$X$上的截面到$\{\eta\}$上的截面的一个同态，而这两个群分别是$s$处和$\eta$处的茎。$\varnothing$上的截面都是$0$。

集合$X$包含$s$，而$\{\eta\}$不包含。因此$s_\ast A$是同态$A \to 0$。两个集合都包含$\eta$，所以$\eta_\ast A$是恒等$A \to A$。

常值层$\underline{A}$的截面是局部常值函数。$X$和$\{\eta\}$都连通，因此它在两者上的取值都是$A$和$A$，限制映射为恒等映射。这就是$\eta_\ast A$。层$s_\ast A$不是常值的，因为它的茎$A$和$0$不同构。
:::

::: solution exr:lrs-double-point
设 $B = k[x]/(x^n)$，记 $x$为 $x$类。$B$的一个素理想包含 $0 = x^n$，所以它包含 $x$。理想 $(x)$是极大的，因为 $B/(x) \cong k$。因此一个素理想包含 $(x)$，且等于 $(x)$。反之，$(x)$是极大的，因而为素理想。

*单位。* 设$g = c + xh$，其中$c \in k$。如果$c = 0$，那么$g \in (x)$不是单位。如果$c \ne 0$，那么$g = c(1 - u)$，其中$u = -c^{-1}xh$且$u^n = 0$。于是$1 - u$的逆元是$1 + u + \dots + u^{n - 1}$，所以$g$是单位。单位就是常数项不为$0$的元素。

*理想。* 每个$g \ne 0$都可写成$x^m u$，其中$0 \le m < n$，$u$是单位：只需提出$x$的最低次幂。因此，非零理想包含$x^m$，其中$m$是其元素中出现的最小次数，并且它等于$(x^m)$。由$0 = (x^n)$我们得到理想$(x^m)$，其中$0 \le m \le n$。这些理想互不相同，因为$B/(x^m) = k[x]/(x^m)$在$k$上的维数是$m$。
:::

::: solution exr:lrs-support
1. 全局截面是一个族 $(a_1, a_2, 0)$，带有 $a_1, a_2 \in k$，且其在 $\{\eta\}$上的限制条件说明了 $0 = 0$。因此 $\Gamma(X, \mathcal{F}) = k^2$。截面 $(1, 0)$在 $s_1$处有芽 $1$，在 $s_2$处有芽 $0$，在 $\eta$处有芽 $0$。它的支撑是 $\{s_1\}$，这是一个闭集。
2. 空间$X$是连通的，因为每个非空开集都包含$\eta$，因此两个非空开集永不相交。所以全局截面是一个常数$a \in k$。对于$a = 0$，支撑是$\varnothing$，对于$a \ne 0$，支撑是$X$。没有其他集合出现，尽管$\{s_1\}$是闭集。
:::

::: solution exr:lrs-one-point
由@ex:lrs-ringed和@ex:lrs-map-from-point可知，单点环状空间是形如$(\{\ast\}, A)$的带有环$A$的对，其态射$(\{\ast\}, A) \to (\{\ast\}, B)$是环同态$B \to A$。

茎是 $A$。因此，该空间是局部带环空间，当且仅当 $A$ 是局部环；并且两个这样的空间之间的态射是局部带环空间态射，当且仅当 $B \to A$ 是局部同态。

对于素数$p$，设$A = \mathbb{Q}$和$B = \mathbb{Z}_{(p)}$。这两个环都是局部环。包含映射$\mathbb{Z}_{(p)} \to \mathbb{Q}$将非单位元$p$映为单位元。因此，它给出了一个带环空间的态射$(\{\ast\}, \mathbb{Q}) \to (\{\ast\}, \mathbb{Z}_{(p)})$，但不是局部带环空间的态射。
:::

::: solution exr:lrs-basis-morphisms
1. 设$W$是开集，且$s \in \mathcal{F}(W)$。对满足$U \subseteq W$的$U \in \mathcal{B}$，令$t_U = \varphi_U(s|_U) \in \mathcal{G}(U)$。若$U' \subseteq U$是$\mathcal{B}$中的另一个成员，则$t_U|_{U'} = t_{U'}$。对任意两个成员$U_1, U_2 \subseteq W$，集合$U_1 \cap U_2$被$\mathcal{B}$的成员$U'$覆盖，且在每一块上有$t_{U_1}|_{U'} = t_{U'} = t_{U_2}|_{U'}$。由于$\mathcal{G}$是层，$t_{U_1}$和$t_{U_2}$在$U_1 \cap U_2$上一致。于是$t_U$黏合为唯一一个截面$\varphi_W(s) \in \mathcal{G}(W)$。对$W \in \mathcal{B}$，这个截面就是原来的$\varphi_W(s)$，因为原来的截面限制到每个$t_U$上就是对应的截面。在$\mathcal{B}$上有给定映射的态射，必须把$s$映到满足限制条件$t_U$的截面，所以$\varphi$是唯一的。映射$\varphi_W$是群同态，并且与限制映射相容；这些等式可以在$\mathcal{B}$的成员上逐块检验。
2. 逆映射$\varphi_U^{-1}$与限制相容。由第1部分可知，它们给出一个态射$\psi : \mathcal{G} \to \mathcal{F}$。复合映射$\psi \circ \varphi$和$\varphi \circ \psi$在$\mathcal{B}$的每个成员上都是恒等映射，因此由第1部分的唯一性可知，它们就是恒等映射。
3. 设$\varphi$在$U_{s_1}$和$U_{s_2}$上是$\mathbb{Z}$的恒等映射，在$\{\eta\}$上是$(m, n) \mapsto m + n$。它与限制相容，因为$(m, 0)$和$(0, m)$都映到$m$，而$\underline{\mathbb{Z}}$的限制映射都是恒等映射。这三个映射都是满射。$\mathcal{F}$的一个全局截面是一对$(m_1, m_2)$，满足$(m_1, 0) = (0, m_2)$，因此$\Gamma(X, \mathcal{F}) = 0$。但$\Gamma(X, \mathcal{G}) = \mathbb{Z}$，所以$\varphi_X$不是满射。
:::

::: solution exr:lrs-basis-stalks
1. 根据@thm:lrs-basis中的构造，$\mathcal{F}'(W)$的一个元素是一族$(s_U)$，其中$W$内的每个$U \in \mathcal{B}$都有$s_U \in P(U)$，并且这些元素相容。对$s \in P(W)$，令$\theta_W(s) = (s|_U)_U$。它与限制相容。当$W \in \mathcal{B}$时，它是双射$\iota_W$。$P$在$x$处的茎，是$P(W)$对所有包含$x$的开集$W$取余极限。每个$W$都包含$\mathcal{B}$的一个成员，且这个成员包含$x$，所以这些成员有相同的余极限。$\mathcal{F}'$也是如此。由于$\theta$在$\mathcal{B}$的各个成员上是双射，它在茎上也是双射。
2. 设$\varphi : P \to \mathcal{G}$是到层的态射。它在$\mathcal{B}$的各个成员上的映射与限制相容。由@thm:lrs-basis的第3部分可知，存在唯一的$\psi : \mathcal{F}' \to \mathcal{G}$，使得对所有$U \in \mathcal{B}$都有$\psi_U \circ \theta_U = \varphi_U$。对于任意开集$W$和$s \in P(W)$，层$\mathcal{G}$的截面$\psi_W(\theta_W(s))$和$\varphi_W(s)$限制到$W$内的所有$U \in \mathcal{B}$时都相同。因此它们相等，且$\psi \circ \theta = \varphi$。这个$\psi$是唯一的，因为在$\mathcal{B}$的各个成员上的等式决定了它。这就是@def:shv-sheafification中的性质。
3. 在由有界开区间和$\varnothing$构成的基上，预层$P$是@ex:lrs-interval-basis的层。常值层$\underline{A}$在这个基上取相同的值，因为区间是连通的。因此由@thm:lrs-basis中的唯一性可知，$P$的层化是$\underline{A}$。
:::

::: solution exr:lrs-direct-products
1. 设$U = \bigcup_a U_a$，并设$U_a$上的截面$s^a = (s^a_i)_i$在重叠处一致。那么对每个$i$，各分量$s^a_i$在重叠处一致，并粘合成唯一一个$s_i \in \mathcal{F}_i(U)$。因此，这些$s^a$粘合成唯一的一个截面$(s_i)_i$。对于直接像，两边在$V$上的截面都是$\prod_i \mathcal{F}_i(f^{-1}(V))$，且限制映射相同。
2. 同态$\bigl( \prod_{i = 1}^{n} \mathcal{F}_i \bigr)_x \to \prod_{i = 1}^{n} (\mathcal{F}_i)_x$把$(s_i)$的芽映到各$s_i$的芽构成的族。它是满射：给定集合$W_i$上的截面芽$s_i$，把它们全都限制到$W = W_1 \cap \dots \cap W_n$上。它是单射：如果对每个$i$，$s_i$的芽都是$0$，那么存在$x$附近的某个开集$W_i$，在其上有$s_i = 0$；并且存在开集$W_1 \cap \dots \cap W_n$，在其上所有$s_i$都是$0$。
3. 设 $s_i(x) = \max(0, \lvert x \rvert - 1/i)$。那么在 $(-1/i, 1/i)$ 上有 $s_i = 0$，因此它在 $0$ 处的芽是 $0$。如果 $(s_i)_i$ 的芽是 $0$，那么所有 $s_i$ 会在同一个区间 $(-r, r)$ 上为 $0$。但当 $1/i < r/2$ 时，$s_i(r/2) \ne 0$。
:::

::: solution exr:lrs-smooth
1. $C^\infty$是环层，因为“具有各阶导数”是局部性质。如果$h$具有各阶导数，且在$a$附近没有零点，那么$1/h$也具有各阶导数。因此@ex:lrs-continuous的论证无须改变：$a$处茎中的非单位元是$h_a \mapsto h(a)$的核，该茎是局部环，其余域是$\mathbb{R}$。
2. 这些包含映射是环同态，并与限制相容。$h$在$x$处的拉回值是$h(x)$。因此，取值$0$的函数经拉回后取值$0$；由@prop:lrs-vanish可知，该态射是局部带环空间的态射。
3. 无论哪个方向，同构都会给出一个茎$\mathcal{C}_{\mathbb{R}, x}$与一个茎$C^\infty_a$之间的环同构。在$\mathcal{C}_{\mathbb{R}, x}$中，每个芽都是立方，因为连续函数的实立方根仍是连续的。在$C^\infty_a$中，$t - a$的芽不是立方。事实上，设$t - a = g(t)^3$在$a$附近，其中$g$有导数。则$g(a) = 0$，且$g^3$在$a$处的导数是$3 g(a)^2 g'(a) = 0$。但$t - a$的导数是$1$。因此这两个环不同构。
:::

::: solution exr:lrs-local-compose
1. $\psi(\varphi(\mathfrak{m}_A)) \subseteq \psi(\mathfrak{m}_B) \subseteq \mathfrak{m}_C$.
2. 设$a \in A$满足$\varphi(a)$是单位。则$\psi(\varphi(a))$是单位；又因$\psi \circ \varphi$是局部环，故$a$是单位（@lem:lrs-local-hom）。所以$\varphi$是局部环。以包含映射$k \to k[t]_{(t)} \to k(t)$为例。复合映射是域同态，因此是局部的。第二个映射不是局部的，因为$t$在$k[t]_{(t)}$中不是单位，而在$k(t)$中是单位。
3. 设$\varphi$是满射，且$\varphi(a)$是单位。存在$c \in A$满足$\varphi(a)\varphi(c) = 1$，因此$1 - ac \in \ker \varphi$。核不是$A$，因为$B \ne 0$，所以核包含于$\mathfrak{m}_A$。若$a \in \mathfrak{m}_A$，则也有$ac \in \mathfrak{m}_A$和$1 \in \mathfrak{m}_A$，矛盾。所以$a$是单位。
:::

::: solution exr:lrs-functions
*第1部分。* 限制映射就是函数的限制。设$U = \bigcup_i U_i$，且$h_i \in \mathcal{O}_X(U_i)$在重叠处一致。存在唯一的函数$h : U \to k$满足$h|_{U_i} = h_i$，且由@def:vspc-space的第二个条件，它是正则的。在$\varnothing$上只有一个函数。因此$\mathcal{O}_X$是环层。

*该规则有定义。* 设$\varphi : X \to Y$是带函数空间的态射。对$h \in \mathcal{O}_Y(V)$，函数$h \circ \varphi$在$\varphi^{-1}(V)$上是正则的。映射$h \mapsto h \circ \varphi$是环同态，且是$k$-线性的，并与限制相容。因此$(\varphi, \varphi^*)$是所需类型的带环空间态射。该规则是单射，因为对包含$\varphi$。

*该规则是满射。* 设$(f, f^\flat)$是带环空间的态射，其同态是$k$-线性的。设$h \in \mathcal{O}_Y(V)$和$x \in f^{-1}(V)$，并令$c = f^\flat(h)(x) \in k$。函数$g = h - c$属于$\mathcal{O}_Y(V)$。由线性性，$f^\flat(c) = c \, f^\flat(1) = c$，因此$f^\flat(g) = f^\flat(h) - c$在$x$处的值为$0$。

假设 $g(f(x)) \ne 0$。由@def:vspc-space的第三个条件，集合$V' = D(g)$是开集，包含$f(x)$，且$1/g \in \mathcal{O}_Y(V')$。在$f^{-1}(V')$上有$f^\flat(g) \cdot f^\flat(1/g) = f^\flat(1) = 1$。在点$x$处，这表示$0 = 1$在$k$中，矛盾。所以$g(f(x)) = 0$，且$h(f(x)) = c = f^\flat(h)(x)$。

这对所有$x \in f^{-1}(V)$都成立，因此$f^\flat(h) = h \circ f$。特别地，对每个正则的$h$，$h \circ f$都是正则的，因此$f$是带函数空间的态射，且$f^\flat = f^*$。线性性用在了常数$c$上，第三个条件用在了单位$g$上。
:::

::: solution exr:lrs-monodromy
*关于常值层的一点说明。* 设$I$是连通空间，$V$、$V'$是向量空间。在$I$上的态射$\underline{V} \to \underline{V'}$由一个线性映射$V \to V'$给出。事实上，它由在$\Gamma(I, \underline{V}) = V$上的映射决定，因为每个截面局部上都是某个常值的限制。

1. *两段。* 设区间$I$是两个区间$I_1$和$I_2$的并，它们在$I$中是开集，且交集是非空区间。设$\mathcal{G}$在这两个区间上都是常值，并有同构$\psi_i : \underline{V_i} \to \mathcal{G}|_{I_i}$。在$I_1 \cap I_2$上，同构$\psi_2^{-1} \circ \psi_1$由一个线性双射$A : V_1 \to V_2$给出。把$\psi_2$换成$\psi_2 \circ A$。那么$\psi_1$和$\psi_2$在$I_1 \cap I_2$上一致，由@lem:lrs-glue-maps可知它们粘合成同构$\underline{V_1} \to \mathcal{G}$。因此$\mathcal{G}$在$I$上是常值的。

   现在设$S$为使得$\mathcal{G}$在$[0, t)$上恒定的所有$t \in (0, 1]$的集合。该集合非空，因为$\mathcal{G}$在$0$附近是常数。设$t_0 = \sup S$。存在一个以$t_0$为中心、在$[0, 1]$中开的区间$J$，在此区间上$\mathcal{G}$是常数。存在一个$t \in S$，它大于$J$的左端点且位于$J$内。由第一步可知，$\mathcal{G}$在$[0, t) \cup J$上是常数。若$t_0 < 1$，则此集合包含某个$t' > t_0$的$[0, t')$，与$t_0$的选择矛盾。因此$t_0 = 1$，且$[0, t) \cup J = [0, 1]$。对于连通空间上的常值层，全局截面是一个向量，它在$t$处的芽是同一个向量。
2. 由第1部分，从$\Gamma([0, 1], \mathcal{G})$到每一茎的映射是双射，因此$T$有定义且是双射。设$\theta : \underline{V} \to \mathcal{G}$为同构，它将$v \in V$映到在$0$处的芽为$v$的全局截面。在$0$和$1$处的茎上，它分别为$\theta_0 = \mathrm{id}$和$\theta_1 = T$。

   截面$s \in \mathcal{F}(W)$给出$\mathcal{G}$在$p^{-1}(W)$上的截面，它在$t$处的芽为$s_{p(t)}$。设$v : p^{-1}(W) \to V$是$\theta$下与之对应的局部常值映射。若$o \in W$，则$s_o = \theta_0(v(0)) = v(0)$且$s_o = \theta_1(v(1)) = T v(1)$。所以$v \in \mathcal{F}_T(W)$，我们得到一个态射$\mathcal{F} \to \mathcal{F}_T$。规则$\mathcal{F}_T$是一个层，因为$v$的两个条件都可以在$W$的一个开覆盖上检验。

   我们比较茎。对$x = p(t) \ne o$，映射$p$在$t$附近是同胚，因此$\mathcal{F}_T$的茎是$V$，且茎上的映射是$\theta_t^{-1}$，它是双射。在$o$处，$\mathcal{F}_T$的一个芽是形如$(v(0), v(1))$的对，其中$v(0) = T v(1)$成立。所以$v \mapsto v(0)$是从茎到$V$的双射，复合映射$\mathcal{F}_o \to V$是$s_o \mapsto v(0) = s_o$，即恒等映射。由@thm:shv-stalks-iso可知，该态射是同构。
3. 设$\varphi : \mathcal{F}_T \to \mathcal{F}_{T'}$为同构。在$S^1 \setminus \{o\}$上，该集合经$p$等同于$(0, 1)$，两个层都是常值层，因此$\varphi$在那里由一个可逆矩阵$A$给出。设$w \in V$。对$(Tw, w)$是某个截面$v$在$o$附近的小集合$W$上在$o$处的芽。它的像$v'$在$W \setminus \{o\}$上为$A v$。两个映射在$p^{-1}(W)$上都是局部常值的，因此在$0$处$v' = Av$，在$1$处也是。条件$v'(0) = T' v'(1)$是说$A T w = T' A w$。这对所有$w$成立，所以$T' = A T A^{-1}$。反之，对于这样的$A$，规则$v \mapsto A v$把$\mathcal{F}_T(W)$映到$\mathcal{F}_{T'}(W)$，其逆为$v' \mapsto A^{-1}v'$。
4. $[0, 1]$上的局部常值映射是常值的。因此，$\Gamma(S^1, \mathcal{F}_T)$是满足$v = T v$的$v \in V$构成的空间，即$T - 1$的核。对$V = k$和$T = 1$，我们得到常值层和全局截面$k$。对$T = -1$，我们得到系数在$k$中的扭层。若$1 + 1 \ne 0$，其唯一的全局截面是$0$，如@ex:lrs-twisted所示。
:::

::: solution exr:lrs-germs-square
1. 设$f$在$0$附近连续，且$f(0) = 0$成立。函数$g = \sqrt[3]{f}$连续，且$g(0) = 0$成立。因此$g$和$g^2$在$\mathfrak{m}$处有芽，且$f = g \cdot g^2 \in \mathfrak{m}^2$成立。另一包含关系成立，因为$\mathfrak{m}$是理想。
2. 假设$\mathfrak{m}$是有限生成的。局部环$\mathcal{C}_{\mathbb{R}, 0}$的雅各布森根是$\mathfrak{m}$，且由第1部分知$\mathfrak{m} \cdot \mathfrak{m} = \mathfrak{m}$。由中山引理（@thm:jrad-nakayama）得$\mathfrak{m} = 0$。但函数$x$的芽在$\mathfrak{m}$中，且它不是$0$。
3. 设$f(0) = 0$。当$x$在$0$附近时，有
$$ f(x) = \int_0^1 \frac{d}{dt} f(tx) \, dt = x \int_0^1 f'(tx) \, dt . $$
最后一个积分在$x$的某个邻域内有各阶导数，因为可以在积分号下求导。所以$f \in (x)$，且$\mathfrak{n} = (x)$。于是$\mathfrak{n}^2 = (x^2)$。若$x = x^2 h$在$0$附近成立，则$1 = xh(x)$对所有小的$x \ne 0$成立，且当$x \to 0$时，右边趋于$0$。因此$x \notin \mathfrak{n}^2$。空间$\mathfrak{n}/\mathfrak{n}^2$由$x$在$\mathbb{R}$上的类生成，因为$xh - x h(0) = x (h - h(0)) \in \mathfrak{n}^2$。该类不是$0$，所以维数是$1$。
:::

::: solution exr:lrs-flasque
1. 对$V' \subseteq V \subseteq Y$，映射$f_\ast\mathcal{F}(V) \to f_\ast\mathcal{F}(V')$是限制映射$\mathcal{F}(f^{-1}(V)) \to \mathcal{F}(f^{-1}(V'))$，因此它是满射。
2. 由@prop:lrs-exact，我们只需证明$\mathcal{F}(X) \to \mathcal{F}''(X)$是满射。设$t \in \mathcal{F}''(X)$。考虑对$(U, s)$，其中$U$是开集，$s \in \mathcal{F}(U)$满足其像为$t|_U$。若$U \subseteq U'$且$s'|_U = s$，则规定$(U, s) \le (U', s')$。对$(\varnothing, 0)$存在。对一条由对构成的链$(U_a, s_a)$，这些截面在重叠处一致，因此可粘合成$\bigcup_a U_a$上的截面，其像为$t|_{\bigcup U_a}$。所以该链有上界，由佐恩引理（@thm:cho-zorn）存在极大的对$(U, s)$。

   假设$x \in X \setminus U$。由于$\mathcal{F} \to \mathcal{F}''$在$x$处的茎上是满射，存在$x$附近的开集$W$以及$r \in \mathcal{F}(W)$，其像为$t|_W$。在$U \cap W$上，截面$s - r$映到$\mathcal{F}''$中的$0$，因此它是$\mathcal{F}'$在$U \cap W$上的截面。由于$\mathcal{F}'$是松弛层，它是某个$q \in \mathcal{F}'(W)$的限制。截面$r + q$在$W$上的像为$t|_W$，且在$U \cap W$上为$r + (s - r) = s$。因此$s$和$r + q$粘合成$U \cup W$上的截面，其像为$t|_{U \cup W}$，而$(U, s)$不是极大的。这一矛盾说明$U = X$。
3. 设$V \subseteq U$是开集且$t \in \mathcal{F}''(V)$。该序列限制到$V$上仍正合，且$\mathcal{F}'|_V$是松弛层。对空间$V$应用第2部分，存在$s \in \mathcal{F}(V)$，其像为$t$。由于$\mathcal{F}$是松弛层，$s$是某个$s' \in \mathcal{F}(U)$的限制。$s'$在$\mathcal{F}''(U)$中的像限制为$t$。
4. 映射$C(X, \mathbb{C}) \to C(X, \mathbb{C}^\times)$对$X = \mathbb{C} \setminus \{0\}$不是满射。因此由第2部分，$\underline{2 \pi i \mathbb{Z}}$在$X$上不是松弛层。直接说明：设$V$是$X$中两个不相交圆盘的并。在$V$上，一个圆盘上取$0$、另一个圆盘上取$2 \pi i$的截面不能延拓到$X$，因为$X$连通，其上的局部常值函数必为常数。
:::

::: solution exr:lrs-inverse-presheaf
1. 对每个非空$U \subseteq X$，其像$f(U)$是$Y$，因此$P(U) = \mathcal{G}(Y) = \mathbb{Z}$。$X$的两个点是互不相交的开集，并覆盖$X$。对于一个层，$P(X)$将是两点处值的乘积$\mathbb{Z} \times \mathbb{Z}$，两个限制分别是投影。但$P(X) = \mathbb{Z}$，且到两个点的限制都是恒等映射。因此对$(0, 1)$并不来自$P(X)$。
2. 集合$X = Y \setminus \{\eta\}$是闭集。它的开集为$\varnothing$、$\{a\}$、$\{b\}$和$X$，因为$\{a\} = \{a, \eta\} \cap X$。包含$\{a\}$、$\{b\}$和$X$的$Y$的最小开集分别为$\{a, \eta\}$、$\{b, \eta\}$和$Y$。这三个都是连通的，因为$Y$的任意两个非空开集都在$\eta$处相交。所以$P(\{a\}) = P(\{b\}) = P(X) = \mathbb{Z}$，如第1部分那样，这不是一个层。点$a$和$b$在$Y$中没有互不相交的开邻域，$P$注意到了这一点，但$X$上的层$f^{-1}\mathcal{G} = \underline{\mathbb{Z}}$没有。
3. 现在$f(U)$是包含$f(U)$的最小开集，所以$P(U) = \mathcal{G}(f(U))$。设$U = \bigcup_i U_i$。则$f(U) = \bigcup_i f(U_i)$，且$f(U_i \cap U_j) = f(U_i) \cap f(U_j)$，因为$f$是单射。因此$P$对该覆盖的层条件就是$\mathcal{G}$对$f(U)$由$f(U_i)$构成的覆盖的层条件。
4. $P$和$f^{-1}\mathcal{G}$的茎相同，在$x$处的茎是$\mathcal{G}_{f(x)}$。设$P(U)$中的一个元素映到$f^{-1}\mathcal{G}(U)$中的$0$。它来自某个$t \in \mathcal{G}(V)$，满足$V \supseteq f(U)$，且对所有$x \in U$它的芽都是$t_{f(x)} = 0$。因此开集$V' = V \setminus \operatorname{supp} t$包含$f(U)$，且由@prop:lrs-support得$t|_{V'} = 0$。故$t$在余极限$P(U)$中给出$0$。
:::

::: solution exr:lrs-tensor
1. 一个预层和它的层化具有相同的茎（@thm:shv-sheafification）。因此左边是环$\mathcal{B}(V) \otimes_{\mathcal{A}(V)} \mathcal{C}(V)$在$y$周围的开集$V$上的余极限。设$D$是一个环。由@thm:tnsm-algebra，同态$\mathcal{B}(V) \otimes_{\mathcal{A}(V)} \mathcal{C}(V) \to D$等同于一对同态$\mathcal{B}(V) \to D$和$\mathcal{C}(V) \to D$，它们在$\mathcal{A}(V)$上一致。从余极限到$D$的同态就是一族这样的对，对每个$V$都给出，且与限制相容。这就是一对同态$\mathcal{B}_y \to D$和$\mathcal{C}_y \to D$，它们在$\mathcal{A}_y$上一致，因而是一个同态$\mathcal{B}_y \otimes_{\mathcal{A}_y} \mathcal{C}_y \to D$。所以这两个环到每个环$D$的同态以自然方式相同，它们同构。该同构把$b \otimes c$的芽映到$b_y \otimes c_y$。
2. Write $\mathcal{E} = \mathcal{B} \otimes_{\mathcal{A}} \mathcal{C}$. 规则$b \mapsto b \otimes 1$和$c \mapsto 1 \otimes c$给出环层态射$\mathcal{B} \to \mathcal{E}$和$\mathcal{C} \to \mathcal{E}$，它们在$\mathcal{A}$上一致。应用$f^{-1}$，得到在$f^{-1}\mathcal{A}$上一致的态射$f^{-1}\mathcal{B} \to f^{-1}\mathcal{E}$和$f^{-1}\mathcal{C} \to f^{-1}\mathcal{E}$。由@thm:tnsm-algebra可知，它们对每个开集$U \subseteq X$给出一个环同态
$$ f^{-1}\mathcal{B}(U) \otimes_{f^{-1}\mathcal{A}(U)} f^{-1}\mathcal{C}(U) \to f^{-1}\mathcal{E}(U) , $$
且这些映射与限制相容。这是从预层到层的态射，因此给出从层化$f^{-1}\mathcal{B} \otimes_{f^{-1}\mathcal{A}} f^{-1}\mathcal{C}$到$f^{-1}\mathcal{E}$的态射。由$X$中的第1部分和@eq:lrs-pullback-stalk，该态射在$x$处的茎上的映射是
$$ \mathcal{B}_{f(x)} \otimes_{\mathcal{A}_{f(x)}} \mathcal{C}_{f(x)} \to \mathcal{E}_{f(x)} , \qquad b_{f(x)} \otimes c_{f(x)} \mapsto (b \otimes c)_{f(x)} . $$
这是第1部分中$Y$在点$f(x)$处同构的逆。因此，该态射是同构，由@thm:shv-stalks-iso可知。
:::

::: solution exr:lrs-gelfand
1. 映射$h \mapsto h(x)$是从$C(X)$到域$\mathbb{R}$的同态，其核为$\mathfrak{n}_x$，因此$\mathfrak{n}_x$是极大理想（@thm:rquo-prime-maximal）。紧豪斯多夫空间是正规的（@thm:sax-compact-normal）。所以对$x \ne y$，存在连续函数$h$，满足$h(x) = 0$和$h(y) = 1$（@thm:ury-urysohn），且$\mathfrak{n}_x \ne \mathfrak{n}_y$。

   设$I$是一个理想，它不包含于任何$\mathfrak{n}_x$中。对每个$x \in X$，存在$h_x \in I$满足$h_x(x) \ne 0$，且$h_x$在$x$周围的开集$W_x$上没有零点。有限多个集合$W_{x_1}, \dots, W_{x_n}$覆盖$X$。函数$h = h_{x_1}^2 + \dots + h_{x_n}^2$属于$I$，且在每个点处为正。所以$1/h$连续，$h$是单位，且$I = C(X)$。因此每个极大理想$M$都包含于某个$\mathfrak{n}_x$中，于是$M = \mathfrak{n}_x$。
2. 集合$X_h$是开集。令$W$为开集，$x \in W$。对闭集$X \setminus W$和$\{x\}$应用 Urysohn 引理，存在连续函数$h$，它在$X \setminus W$上满足$h = 0$，且$h(x) = 1$。所以$x \in X_h \subseteq W$。因此$X_h$构成一组基。用环的语言说，这些点是极大理想$M$，而$X_h$是满足$h \notin M$的$M$的集合。所以环决定了集合及其拓扑。
3. *实数域。* 唯一的环同态$\sigma : \mathbb{R} \to \mathbb{R}$是恒等映射，它在$\mathbb{Q}$上是恒等映射。数$a > 0$是一个平方，且$\sigma(a) = \sigma(\sqrt{a})^2 > 0$，因为$\sigma$是单射。所以$\sigma$保持序。若$\sigma(a) \ne a$，则它们之间的一个有理数导致矛盾。

   设$\varphi : C(Y) \to C(X)$是环同态，且$x \in X$。则$\chi(h) = \varphi(h)(x)$是环同态$C(Y) \to \mathbb{R}$。在常数上，它是环同态$\mathbb{R} \to \mathbb{R}$，因此在那里是恒等映射，且$\chi$是满射。其核是极大理想，所以由第1部分可知，存在唯一的$y \in Y$使得它是$\mathfrak{n}_y$。令$f(x) = y$。对$h \in C(Y)$，函数$h - h(y)$属于$\mathfrak{n}_y$，所以$0 = \chi(h - h(y)) = \chi(h) - h(y)$。这说明$\varphi(h)(x) = h(f(x))$，因此$\varphi(h) = h \circ f$。

   映射$f$是连续的：对$h \in C(Y)$，集合$f^{-1}(Y_h)$是满足$\varphi(h)(x) \ne 0$的$x$构成的集合，它是开集，而由第2部分可知$Y_h$构成一个基。该映射唯一，因为$C(Y)$中的函数分离$Y$中的点。若$\varphi$是同构，则$\varphi^{-1}$来自连续映射$g : Y \to X$。复合映射$g \circ f$和$f \circ g$给出$C(X)$和$C(Y)$的恒等映射，所以由唯一性可知它们是恒等映射，因此$f$是同胚。
4. 设$I \subseteq C(\mathbb{R})$为在某个有界区间外满足$0$的函数集合。这是一个理想，且$1 \notin I$。由扎恩引理可知，它包含于一个极大理想$M$中。对每个$x$，存在$I$中的一个函数满足$h(x) = 1$，例如$h(t) = \max(0, 1 - \lvert t - x \rvert)$。因此$M \ne \mathfrak{n}_x$对所有$x$成立。
:::

::: solution exr:lrs-five-points
有$11$个开集。该程序找出这些维度：

| $W$ | $\mathcal{F}(W)$的维度 |
| --- | --- |
| $\varnothing$ | $0$ |
| $\{d\}$, $\{e\}$ | $1$ |
| $\{d, e\}$ | $2$ |
| $U_{a_1}$, $U_{a_2}$, $U_{a_3}$ | $1$ |
| $U_{a_1} \cup U_{a_2}$, $U_{a_1} \cup U_{a_3}$ | $0$ |
| $U_{a_2} \cup U_{a_3}$ | $1$ |
| $X$ | $0$ |

*手工计算。* 集合$W$去掉点$a_i$后没有方程，所以它的维数等于点的个数。设$W$包含部分$a_i$。则$d, e \in W$。对$a_i \in W$，方程是$s_d = s_{a_i}$和$s_e = q_i s_{a_i}$。所以所有$s_{a_i}$都等于$z = s_d$，且对每个满足$a_i \in W$的$i$，有$s_e = q_i z$。若这些$q_i$都相等，则$z$是自由的，维数为$1$。若其中两个不同，则$(q_i - q_j) z = 0$给出$z = 0$，维数为$0$。因子$1, 2, 2$的情形见下表。

若$q_1 = q_2 = q_3 = q$，则在$e$处乘以$q^{-1}$、在其他点乘以$1$，是从$\mathcal{F}$到$\underline{\mathbb{F}_5}$的同构。若各因子不全相等，则$\Gamma(X, \mathcal{F}) = 0$。在连通空间$X$上，一个茎的维数为$1$的常层，其全局截面的维数为$1$。因此，$\mathcal{F}$与常层同构，当且仅当三个因子相等。
:::

::: solution exr:lrs-lean-field
设$f : K \to R$是从域到局部环的环同态，且$f(a)$是单位。因为$R \ne 0$，元素$0$不是单位，所以$f(a) \ne 0$且$a \ne 0$。因此$a$是域$K$的单位。由@lem:lrs-local-hom可知，$f$是局部环。

设$X$是局部环空间，$X \to (\{\ast\}, K)$是环空间的态射。在每个$x \in X$处的茎上，它给出从域到局部环的同态$K \to \mathcal{O}_{X,x}$。所以它总是局部环空间的态射。

```lean
import Mathlib.RingTheory.LocalRing.RingHom.Basic

theorem field_to_local {K R : Type*} [Field K] [CommRing R] [IsLocalRing R] (f : K →+* R) : IsLocalHom f where
  map_nonunit a ha := by
    rcases eq_or_ne a 0 with rfl | h
    · rw [map_zero] at ha
      exact absurd ha not_isUnit_zero
    · exact h.isUnit
```
:::
