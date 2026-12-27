---
title: 答案与解法
---

## 自我检测

::: answer chk:adj-free
1. 从由$3$个字母生成的自由群到$\mathbb{Z}/2$的同态，就是把这$3$个字母各映到$\mathbb{Z}/2$中的元素，因此共有$2^3 = 8$个。同态$\mathbb{Z}^3 \to \mathbb{Z}/2$由$3$个基向量的像唯一确定，因此也有$8$个。
2. $\bar\varphi(a b a^{-1}) = (1\,2)(1\,2\,3)(1\,2)$。从右往左计算：$1 \mapsto 2 \mapsto 3 \mapsto 3$，$2 \mapsto 1 \mapsto 2 \mapsto 1$，$3 \mapsto 3 \mapsto 1 \mapsto 2$。所以结果是$(1\,3\,2)$。
3. $F(u)$将生成元$c$映射到字母$b$，因此它也将$c^n$映射到$b^n$。映射$\varphi(\bar\varphi \circ F(u))$是$\bar\varphi \circ F(u)$在字母$c$上的限制，所以它将$c$映射到$\bar\varphi(b) = (1\,2\,3)$。
:::

::: answer chk:adj-definition
1. $\varepsilon_A$是将$\sum_a n_a e_a$映射到$A$中和$\sum_a n_a a$的同态。对于$A = \mathbb{Z}/7$，$\varepsilon_A(3 e_1 - 2 e_5) = 3 \cdot 1 - 2 \cdot 5 = -7 \equiv 0$。
2. $F(\eta_S)(s)$是单字母词，其中的字母是$F(S)$的单字母词$s$。余单位$\varepsilon_{F(S)}$把$F(S)$中词的字母相乘，所以它把这个词映到$s$。因此 $\varepsilon_{F(S)} \circ F(\eta_S)$ 固定每个生成元，它就是恒等映射。
3. $F(f)$把每个字母$s$映到$F(U(G))$中的字母$f(s)$，$\varepsilon_G$再把这个字母映到$G$的元素$f(s)$。所以 $\varepsilon_G \circ F(f)$ 是一个同态，并且它在字母上与 $f$ 一致。由@thm:pres-universal可知，它就是 $\bar f$。
:::

::: answer chk:adj-gallery
1. $Q_8$的交换子群是$\{\pm 1\}$，因此$Q_8^{\mathrm{ab}} = Q_8/\{\pm 1\} \cong (\mathbb{Z}/2)^2$。一个同态$(\mathbb{Z}/2)^2 \to \mathbb{Z}/4$将两个生成元映射到阶至多为$2$的元素，这些元素是$0$和$2$。因此共有$2 \cdot 2 = 4$个同态。
2. $f_\ast(\{1\}) = \{a\}$、$f^\ast(\{a\}) = \{1, 2\}$、$\forall_f(\{1, 3\}) = \{b\}$，因为$a$中$\{1, 2\}$的纤维不在$\{1, 3\}$中，并且 $\forall_f(\{1, 2\}) = \{a\}$。
3. 单位把$\ast$映到从$Y$到$X \times Y$的映射$y \mapsto (\ast, y)$。从$X \times Y \to Z$到 【X × Y} 的映射有$3^{2 \cdot 2} = 81$个，从$X \to Z^Y$到 【X × Y} 的映射有$(3^2)^2 = 81$个。
:::

::: answer chk:adj-reflective
1. 挠子群是 $\mathbb{Z}/4 \oplus \mathbb{Q}/\mathbb{Z}$，因为$\mathbb{Q}/\mathbb{Z}$中每个元素都是有限阶的。所以反射是 $\mathbb{Z}^2$。
2. $X$的每个非空开集都包含$1$，所以两个非空开集总有交集。如果从$X$到豪斯多夫空间的连续映射 $f$ 取两个不同的值，那么分别包含这两个值的两个不相交开集，拉回后就是两个不相交的非空开集。所以$f$是常值映射。因此豪斯多夫反射是一个点，到含$3$个点的离散空间的连续映射共有$3$个。
3. 单位 $S \to U(D(S))$ 是恒等映射，是同构，所以由@thm:adj-reflective可知 $D$ 是满忠实函子。余单位 $D(U(X)) \to X$ 只有当$X$是离散空间时才是同构，所以$U$不是满忠实函子。事实上，从含$2$个点的平庸拓扑空间到含$2$个点的离散空间的恒等映射不连续。
:::

::: answer chk:adj-preserves
1. $S \sqcup T$是$S$和$T$在$\mathsf{Set}$中的余积。左伴随函子$\mathbb{Z}[-]$保持余积，因此$\mathbb{Z}[S \sqcup T]$是$\mathbb{Z}[S]$和$\mathbb{Z}[T]$在$\mathsf{CRing}$中的余积。余积在同构意义下是唯一的，所以$\mathbb{Z}[S \sqcup T] \cong \mathbb{Z}[S] \otimes \mathbb{Z}[T]$。
2. 不。左伴随保持余积。$\mathbb{Z}$与$\mathbb{Z}$在$\mathsf{Ab}$中的余积是$\mathbb{Z} \oplus \mathbb{Z}$，它是阿贝尔群，但它们在$\mathsf{Grp}$中的余积是自由群$\mathbb{Z} \ast \mathbb{Z}$，它不是阿贝尔群。所以$I$不保持这个余积，因而它没有左伴随。
3. $U$有左伴随$D$，因此保持所有极限。它有右伴随$I$，因此保持所有余极限。
:::

::: answer chk:adj-galois
1. $3n \le k$ 当且仅当 $n \le k/3$，即 $n \le \lfloor k/3 \rfloor$。因此，上伴随是 $k \mapsto \lfloor k/3 \rfloor$。同样地，$k \le 3n$ 当且仅当 $\lceil k/3 \rceil \le n$，所以 $m$ 的下伴随是 $k \mapsto \lceil k/3 \rceil$。
2. 这条链是一个完备格。由@prop:adj-galois-meets的对偶可知，单调映射具有上伴随当且仅当它保持所有最小上界。一个作用在链上的单调映射保持二元上界，也保持空上界，即$0$，因此条件是$f(0) = 0$。这些映射是$f(0) = 0 \le f(1) \le f(2)$，共有$6$个。
3. $\{1, 2, 3\}$的闭集是$\varnothing$、$\{1, 2\}$、$\{3\}$和$\{1, 2, 3\}$。$\{a, b, c\}$的闭集是$\varnothing$、$\{a\}$、$\{b\}$和$\{a, b\}$。则$f_\ast(\{1\} \cap \{2\}) = \varnothing$，但$f_\ast(\{1\}) \cap f_\ast(\{2\}) = \{a\}$。
:::

::: answer chk:adj-equivalence
1. $\mathcal{C}_1$包含纤维$\varnothing$、$\{1, 2\}$、$\{3\}$和$\{1, 2, 3\}$的所有并集。$\mathcal{D}_1$包含像$\varnothing$、$\{a\}$、$\{b\}$和$\{a, b\}$的所有子集。
2. 单位是$S$上的恒等映射，所以$\mathcal{C}_1$就是$\mathsf{Set}$。$D(U(X)) \to X$是同构当且仅当$X$是离散空间。因此$\mathcal{D}_1$是离散空间的范畴，而$\mathsf{Set}$与它等价。
3. 有$2! = 2$个双射 $X \to \{1, 2\}$，每一种都给出一个伴随等价。事实上，$R(\beta_X) = \beta_{R(X)} \circ \beta_X \circ \beta_X^{-1} = 1$，因为$R(X)$属于$\mathsf{FinOrd}$；并且对$\mathsf{FinOrd}$中的每个$A$，都有$\beta_{I(A)} = 1$。以恒等映射为余单位，这就是两个三角恒等式。
:::

## 练习题

::: solution exr:adj-free-abelian-counit
单位把$a$送到$e_a$，把$b$送到$e_b$。余单位把$\sum_x n_x e_x$送到$\mathbb{Z}/3$中的$\sum_x n_x x$，其中$x$遍历$0, 1, 2$。所以$\varepsilon_A(2 e_1 + e_2) = 2 + 2 = 4 \equiv 1$。它是满射，因为$\varepsilon_A(e_x) = x$。它不是单射，因为$\varepsilon_A(e_0) = 0$，而$e_0 \ne 0$。
:::

::: solution exr:adj-coproduct-count
有 $3^3 = 27$ 个映射 $X \sqcup Y \to Z$，和 $3^2 \cdot 3^1 = 27$ 对。有 $(2 \cdot 1)^3 = 8$ 个映射 $Z \to X \times Y$，和 $2^3 \cdot 1^3 = 8$ 对。第一个等式是伴随 $\sqcup \dashv \Delta$，第二个是 $\Delta \dashv \times$。
:::

::: solution exr:adj-floor
对于整数$k$，$k \le \lfloor r + n \rfloor$成立当且仅当$k \le r + n$，即$k - n \le r$，即$k - n \le \lfloor r \rfloor$，即$k \le \lfloor r \rfloor + n$。两个整数若下方的整数相同，则它们相等。对于第二个恒等式，$k \le \lfloor \lfloor r \rfloor / m \rfloor$成立当且仅当$k \le \lfloor r \rfloor / m$，即$km \le \lfloor r \rfloor$。由于$km$是整数，因此它成立当且仅当$km \le r$，即$k \le r/m$，即$k \le \lfloor r/m \rfloor$。
:::

::: solution exr:adj-dihedral
交换子$r s r^{-1} s^{-1} = r^2$属于换位子群，所以该子群包含$\{1, r^2\}$。商群$D_4/\{1, r^2\}$的阶为$4$，其中每个元素的阶至多为$2$，所以它阿贝尔，且同构于$(\mathbb{Z}/2)^2$。因此换位子群是$\{1, r^2\}$，且$D_4^{\mathrm{ab}} \cong (\mathbb{Z}/2)^2$。由@prop:adj-abelianization可知，同态$D_4 \to \mathbb{C}^{\times}$与同态$(\mathbb{Z}/2)^2 \to \mathbb{C}^{\times}$一一对应。每个生成元可以映到$1$或$-1$，所以共有$4$个。
:::

::: solution exr:adj-group-ring
一个环同态 $h$将单位 $e_g$（带有逆元 $e_{g^{-1}}$）映射为一个单位，且 $h(e_g e_{g'}) = h(e_{g g'})$，因此 $g \mapsto h(e_g)$是群同态 $G \to R^{\times}$。反过来，设 $k \colon G \to R^{\times}$是一个同态。加法映射 $h(\sum_g a_g e_g) = \sum_g a_g k(g)$是良定义的，因为 $\mathbb{Z}[G]$在 $e_g$上是自由阿贝尔群。它在基上是乘法的，因为 $h(e_g e_{g'}) = k(g g') = k(g) k(g')$，所以由双线性可知它是环同态，且具有 $h(e_1) = 1$。它是唯一满足 $h(e_g) = k(g)$的环同态，因为 $e_g$张成 $\mathbb{Z}[G]$。对于群同态 $u \colon G' \to G$和环同态 $v \colon R \to R'$，等式 @eq:adj-natural的两边都将 $g'$映射到 $v(h(e_{u(g')}))$，因此该双射是自然的。单位 $G \to \mathbb{Z}[G]^{\times}$是 $g \mapsto e_g$。余单位 $\mathbb{Z}[R^{\times}] \to R$将 $\sum a_u e_u$映射到 $\sum a_u u$。
:::

::: solution exr:adj-pi0
1. 设 $x \in X$，设 $U$ 是 $x$ 的一个路径连通开邻域。$U$ 中的每一点都可通过一条路径与 $x$ 相连，因此 $U$ 位于 $x$ 的路径分支中。因而路径分支都是开集。映入离散空间的连续映射 $f$ 在每个路径分支上为常值，这是因为路径的像连通，而离散空间的连通子集都是单点。反之，若 $f$ 在每个路径分支上为常值，则 $f^{-1}(V)$ 是若干路径分支的并，因而为开集。
2. 由第1部分可知，连续映射 $X \to D(S)$ 就是映射 $\pi_0(X) \to S$ 与把点映到其路径分支的映射 $q \colon X \to \pi_0(X)$ 的复合。连续映射 $u \colon X' \to X$ 把路径分支映到路径分支，因此 $\pi_0$ 是一个函子。等式 @eq:adj-natural 的两边与 $q$ 以及集合间的映射按同一顺序复合，因此该双射是自然的。
3. $\mathbb{Q}$ 中的路径是连通子集，而 $\mathbb{Q}$ 的连通子集都是单点。因此每个路径分支都是单点，即 $\pi_0(\mathbb{Q}) = \mathbb{Q}$。在 $0$ 处取 $1$、在其他各处取 $0$ 的映射在每个路径分支上为常值，但它不连续，因为 $\{0\}$ 在 $\mathbb{Q}$ 中不是开集。
:::

::: solution exr:adj-fractions
域之间的同态都是单射，所以 $\mathsf{Field}$ 是 $\mathsf{Dom}_1$ 的满子范畴。设 $R$ 是整环，$K$ 是域。由 @thm:idom-universal，每个单射 $\varphi \colon R \to K$ 都可写成 $\Phi \circ \iota$，其中域同态 $\Phi \colon \operatorname{Frac} R \to K$ 是唯一的，这里 $\iota(a) = a/1$。所以 $(\operatorname{Frac} R, \iota)$ 是从 $R$ 到包含函子的万有箭头，而 @thm:adj-universal-arrows 给出左伴随函子 $\operatorname{Frac}$ 与单位 $\iota$。所以 $\mathsf{Field}$ 在 $\mathsf{Dom}_1$ 中是反射子范畴。包含映射 $\mathbb{Z} \to \mathbb{Z}[i]$ 映到包含映射 $\mathbb{Q} \to \mathbb{Q}(i)$，即 $a/b \mapsto a/b$。
:::

::: solution exr:adj-ring-forgetful
左伴随函子把始对象映成始对象。初始环是 $\mathbb{Z}$，其集合是无限的；初始阿贝尔群是 $\{0\}$，其集合只有一个点。初始集合是空集，所以这两个遗忘函子都不是左伴随函子。包含函子 $\mathsf{Ab} \to \mathsf{Grp}$ 由 @prop:adj-abelianization 知有左伴随函子 $(-)^{\mathrm{ab}}$，因此由 @thm:adj-preserves-limits 知它保持极限。直接来看：阿贝尔群的积仍是阿贝尔群，并且在 $\mathsf{Grp}$ 中就是积。两个同态的等化子就是子群 $\{x : f(x) = g(x)\}$，在两个范畴中都是如此。
:::

::: solution exr:adj-mono
设 $m \colon Y \to Y'$ 是单态射，并设 $a, b \colon X \to G(Y)$ 满足 $G(m) \circ a = G(m) \circ b$。由 @eq:adj-natural-inverse 取 $u = 1$，得 $\varphi^{-1}(G(m) \circ a) = m \circ \varphi^{-1}(a)$，对 $b$ 同样成立。因此 $m \circ \varphi^{-1}(a) = m \circ \varphi^{-1}(b)$，故 $\varphi^{-1}(a) = \varphi^{-1}(b)$ 和 $a = b$。遗忘函子 $\mathsf{Grp} \to \mathsf{Set}$ 是右伴随函子，因此它把 $\mathsf{Grp}$ 的每个单态射映成 $\mathsf{Set}$ 中的单态射，也就是单射映射。阿贝尔化是左伴随函子，它把单射包含 $A_3 \to S_3$ 映成零映射 $\mathbb{Z}/3 \to \mathbb{Z}/2$，而零映射不是单态射。
:::

::: solution exr:adj-two-origins
在有两个原点的直线上，点列 $1/n$ 同时收敛到两个原点 $0_1$ 和 $0_2$。豪斯多夫空间中极限唯一，因此映入豪斯多夫空间的每个连续映射都把 $0_1$ 和 $0_2$ 映到同一点。把 $0_1$ 与 $0_2$ 等同的商空间是 $\mathbb{R}$，它是豪斯多夫空间。所以反射是 $\mathbb{R}$，相伴的映射把两个原点都映到 $0$。在 $\mathbb{R}$ 的余有限拓扑中，任意两个非空开集总相交。若映入豪斯多夫空间的连续映射 $f$ 取两个不同的值，则这两个值的不相交开邻域的原像将是不相交的非空开集。所以 $f$ 是常值映射，反射是一个点。
:::

::: solution exr:adj-representable
若 $F \dashv G$，则由伴随关系得 $\mathcal{C}(X, G(-)) \cong \mathcal{D}(F(X), -)$，所以该函子由 $F(X)$ 表示。反之，设 $\mathcal{C}(X, G(-))$ 由 $A$ 表示，自然同构为 $\alpha \colon \mathcal{D}(A, -) \Rightarrow \mathcal{C}(X, G(-))$。由 @cor:yon-covariant，$\alpha$ 由元素 $\eta = \alpha_A(1_A) \colon X \to G(A)$ 给出，其中 $\alpha_Y(h) = G(h) \circ \eta$。由于 $\alpha_Y$ 是双射，每个 $f \colon X \to G(Y)$ 都可写成 $G(h) \circ \eta$，且 $h$ 唯一。所以 $(A, \eta)$ 是万有箭头，而这正是说 $\eta$ 是该函子的万有元素。若每个 $X$ 都有这样的元素，则由 @thm:adj-universal-arrows 得到左伴随函子。
:::

::: solution exr:adj-polarity
1. 两个条件都说明，对所有$a \in A$和$b \in B$，均有$(a, b) \in R$。
2. 这两个映射反转包含关系，因此在 $\mathcal{P}(X)$ 与 $\mathcal{P}(Y)^{\mathrm{op}}$ 之间构成伽罗瓦连接。由 @prop:adj-galois-closure 可知，$A \mapsto A''$ 是闭包算子，闭集就是形如 $B'$ 的集合，而这两个映射是 $X$ 与 $Y$ 的闭集之间的双射，并且反转序关系。形如 $B_i'$ 的集合之交为 $(\bigcup B_i)'$，所以闭集对交封闭。因此它们构成完备格，其中交是最大下界，并的闭包是最小上界。
3. 对于 $A = \{2, 3\}$，$A' = \{6, 12\}$ 是公倍数集，而 $A'' = \{1, 2, 3, 6\}$ 是 $6$ 与 $12$ 的公因数集。对于 $A = \{4\}$，$A' = \{4, 12\}$ 与 $A'' = \{1, 2, 4\}$。一般地，$B'$ 是 $B$ 的最大公因数的所有因数之集；当 $B = \varnothing$ 时，则是全部 $X$。所以闭集是 $\{1, 2, 3, 4, 6, 12\}$ 中 $d$ 所对应的六个因数集，形如所有 $d$ 的因数之集。
:::

::: solution exr:adj-faithful
由 @thm:adj-reflective 的证明，有 $G(b) = \varphi(b \circ \varepsilon_Y)$，其中 $b \colon Y \to Y'$。由于 $\varphi$ 是双射，$G(b) = G(b')$ 当且仅当 $b \circ \varepsilon_Y = b' \circ \varepsilon_Y$。因此 $G$ 忠实，当且仅当对一切 $Y'$，由 $b \circ \varepsilon_Y = b' \circ \varepsilon_Y$ 可推出 $b = b'$，也就是说，每个 $\varepsilon_Y$ 都是满态射。对偶地，$F$ 忠实，当且仅当每个 $\eta_X$ 都是单态射。对于 $D \dashv U$，余单位 $D(U(X)) \to X$ 是点的恒等映射，它是满射，因此是 $\mathsf{Top}$ 中的满态射。而 $U$ 是忠实的，正如该断言所预言。
:::

::: solution exr:adj-reflective-limits
1. 设 $p_i \colon L \to D(i)$ 为极限锥。每个 $D(i)$ 都在 $\mathcal{A}$ 中，因此 $p_i$ 可分解为 $q_i \circ \eta_L$，其中 $q_i \colon R(L) \to D(i)$。由唯一性，各 $q_i$ 构成一个锥，所以存在 $s \colon R(L) \to L$ 使 $p_i \circ s = q_i$。于是 $p_i \circ s \circ \eta_L = p_i$，故 $s \circ \eta_L = 1_L$。又 $\eta_L \circ s \circ \eta_L = \eta_L$，且 $\eta_L \circ s$ 与 $1_{R(L)}$ 都把 $\eta_L$ 经 $\eta_L$ 分解，所以由唯一性二者相等。因此 $\eta_L$ 是同构，而 $R(L)$ 连同锥 $q_i$ 是 $D$ 在 $\mathcal{A}$ 中的极限，因为 $\mathcal{A}$ 是满的。
2. 设 $s_i \colon D(i) \to S$ 为余极限锥。映射 $\eta_S \circ s_i \colon D(i) \to R(S)$ 在 $\mathcal{A}$ 中构成余锥，因为 $\mathcal{A}$ 是满的。对于 $\mathcal{A}$ 中的对象 $A$，从 $D$ 到 $A$ 的余锥就是从 $I \circ D$ 到 $I(A)$ 的余锥。它们对应于态射 $S \to I(A)$，并由 $\eta_S$ 的万有性质对应于态射 $R(S) \to A$。因此，指向 $A$ 的每个余锥都以唯一方式经映射 $\eta_S \circ s_i$ 分解，且 $R(S)$ 是 $D$ 的余极限。
3. $\mathsf{Top}$ 是完备且余完备的（@thm:lim-top），而 $\mathsf{CHaus}$ 由 @prop:adj-stone-cech 知是反射子范畴，因此第1部分和第2部分表明 $\mathsf{CHaus}$ 是完备且余完备的。两个紧豪斯多夫空间的余积是它们的不交并，它仍是紧豪斯多夫空间，所以反射不改变它。可数多个点的余积是 $\beta \mathbb{N}$，即离散空间 $\mathbb{N}$ 的反射。
:::

::: solution exr:adj-kan
1. 同态 $A \otimes B \to C$ 是一个双线性映射 $A \times B \to C$，而双线性映射 $\beta$ 是从 $A$ 到 $\operatorname{Hom}(B, C)$ 的同态 $a \mapsto \beta(a, -)$。与 $u \colon A' \to A$ 和 $k \colon C \to C'$ 复合时，在两边的作用相同，因此该双射是自然的。
2. 由@thm:adj-preserves-limits可知，左伴随函子$- \otimes B$保持余极限，例如直和与上核，这些都是余等化子。右伴随函子$\operatorname{Hom}(B, -)$保持极限，例如积与核。
3. $\mathbb{Z}/m$ 是 $m \colon \mathbb{Z} \to \mathbb{Z}$ 的余核。与 $\mathbb{Z}/n$ 作张量积，并利用 $\mathbb{Z} \otimes \mathbb{Z}/n \cong \mathbb{Z}/n$，得到 $\mathbb{Z}/m \otimes \mathbb{Z}/n$ 是 $\mathbb{Z}/n$ 上乘以 $m$ 的映射的余核。它的像是 $\gcd(m, n)$ 生成的子群，所以余核是 $\mathbb{Z}/\gcd(m, n)$。
:::

::: solution exr:adj-lawvere
1. $\exists_p(A) \subseteq B$指出$(x, y) \in A$蕴含$y \in B$，即$A \subseteq p^{-1}(B)$。而$p^{-1}(B) \subseteq A$指出$y \in B$对所有$x$都蕴含$(x, y) \in A$，即$B \subseteq \forall_p(A)$。这些是@sec:adj-gallery关于$f = p$的$f_\ast$和$\forall_f$。
2. 一个左伴随保持最小上界，一个右伴随保持最大下界（@thm:adj-preserves-limits）。结合$A = \{0\} \times Y$和$B = \{1\} \times Y$，$\forall_p(A) = \forall_p(B) = \varnothing$但$\forall_p(A \cup B) = Y$。
3. 两边都是满足$(x, g(y')) \in A$的$y' \in Y'$的集合，其中存在某个$x \in X$。
:::

::: solution exr:adj-galois-compute
1. $f$的纤维是$\{0, 1\}$、$\{2\}$和$\{3\}$。所以$f_\ast(\{0, 3\}) = \{0, 2\}$，掩码$5$，以及$\forall_f(\{0, 1, 2\}) = \{0, 1\}$，掩码$3$，因为纤维$\{3\}$ of $2$不在$\{0, 1, 2\}$中。程序找出相同的值。
2. $\{0, 1, 2, 3\}$的闭集是$8$个纤维的并集。由于$f$是满射，$\{0, 1, 2\}$的所有$8$子集都是闭集。两个列表的长度均为$8$。
3. 到上确界的常值映射保持所有下确界，因此它有下伴随：对所有$y$，$x \le G(y)$成立，且最小$y$是$\varnothing$。所以`LeftAdjoint`返回常值映射$\varnothing$。
:::

::: solution exr:adj-lean-triangle
第一个陈述是域`right_triangle_components`，第二个结论来自`homEquiv_unit`，它将转置重写为`adj.unit.app _ ≫ G.map _`：

```lean
import Mathlib.CategoryTheory.Adjunction.Basic
open CategoryTheory

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (Y : D) :
    adj.unit.app (G.obj Y) ≫ G.map (adj.counit.app Y) = 𝟙 (G.obj Y) :=
  adj.right_triangle_components Y

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (Y : D) :
    adj.homEquiv (G.obj Y) Y (adj.counit.app Y) = 𝟙 (G.obj Y) := by
  rw [Adjunction.homEquiv_unit, adj.right_triangle_components]
```

第二个证明是$\varphi(\varepsilon_Y) = G(\varepsilon_Y) \circ \eta_{G(Y)} = 1_{G(Y)}$的@thm:adj-unit-counit的计算。
:::
