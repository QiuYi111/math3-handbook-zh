---
title: 特殊伴随函子定理
---

解集条件依赖于函子$G$，每换一个新函子，就需要一个新的大小界限。特殊伴随函子定理把它换成只依赖范畴$\mathcal{D}$的两个条件。

## 子对象

::: definition def:aft-subobject (子对象)
设$X$是范畴$\mathcal{C}$中的一个对象。如果存在同构$u \colon A \to A'$使得$m = m' \circ u$，就称两个单态射$m \colon A \to X$和$m' \colon A' \to X$等价。$X$的**子对象**是指指向$X$的单态射的等价类。用$\operatorname{Sub}(X)$表示$X$的子对象。若存在某个态射$u$使得$m = m' \circ u$，就记作$[m] \le [m']$。
:::

::: lean def:aft-subobject
:::

$m = m' \circ u$中的态射$u$是唯一的，因为$m'$是单态射；它也是单态射，因为$m$是单态射。如果$[m] \le [m']$且$[m'] \le [m]$，那么$m = m' \circ u$且$m' = m \circ u'$，因此$m \circ u' \circ u = m$且$u' \circ u = 1$，同理$u \circ u' = 1$成立。所以$\le$是$\operatorname{Sub}(X)$上的偏序。下面有四个例子。

1. 在$\mathsf{Set}$中，单态射就是一一映射（@thm:cat-mono-concrete）。两个单态射等价，当且仅当它们的像相同。所以$\operatorname{Sub}(X)$是$X$的子集构成的集合，按包含关系排序。@fig:aft-subobjects展示了$|X| = 3$的情形。
2. 在$\mathsf{Grp}$中，单态射就是一一同态；$\operatorname{Sub}(G)$是$G$的子群构成的集合。
3. 在$\mathsf{Top}$中，单态射就是一一连续映射。$X$的子对象是这样一个子集$A$：它带的拓扑包含子空间拓扑。它不必是子空间拓扑：从离散空间到非离散空间的恒等映射就是一个单态射。
4. 在$\mathsf{CHaus}$中，单态射$m \colon A \to K$是一一的，这一点可由来自单点空间的映射看出。$A$的闭子集之像是紧的，因此由@thm:tcpt-compact-closed，它在$K$中是闭的。所以$m$是到闭子集上的同胚，而$\operatorname{Sub}(K)$是$K$的闭子集构成的集合。

::: figure fig:aft-subobjects {fig=f6-aft-subobjects width=0.9}
有$3$个元素的集合，其子对象就是它的$8$个子集。在$\mathsf{Set}$中，指向$X = \{1, 2, 3\}$的单态射就是一一映射$m \colon \{1, \dots, k\} \to X$；两个这样的映射相差一个$\{1, \dots, k\}$上的双射时，就给出同一个子对象。左图：一个$2$元集合到子集$\{1, 3\}$的两个单态射，它们相差$1$与$2$的对换。右图：用哈斯图表示$X$的$8$个子集，每个子集旁标出以它为像的单态射$\{1, \dots, k\} \to X$的个数$k!$。程序对$k \le 3$列出所有从$\{1, \dots, k\} \to X$出发的一一映射，共$16$个，并按$m' = m \circ \sigma$（其中$\sigma$为双射）对它们分类。程序检查：共有$8$个等价类；这些类的像是全部$8$个子集；含$k$个元素的子集所属的类有$k!$个成员。
:::

等价类可以是真类，因为$A$可以换成任何与它同构的对象。所以$\operatorname{Sub}(X)$先验地是一个“类的类”。在上面四个例子中，它与一个集合一一对应。

::: definition def:aft-well-powered (良幂范畴)
一个范畴 $\mathcal{C}$ 是 **良幂的**，当对于每个对象 $X$，存在一组单态射进入 $X$，该组包含 $X$ 的每个子对象的一个成员。
:::

::: lean def:aft-well-powered
:::

上述四个范畴都是良幂的：$X$的子集、$G$的子群、$X$上带拓扑的子集，以及$K$的闭子集，都各自构成一个集合。环范畴、模范畴和向量空间范畴也是如此。范畴$\mathsf{Ord}^{\mathrm{op}}$则不是。偏序集中的每个态射都是单态射，同构的序数相等，因此$\alpha$在$\mathsf{Ord}^{\mathrm{op}}$中的子对象正是序数$\beta \ge \alpha$。这些序数构成真类。

## 余分离集

::: definition def:aft-coseparating (余分离集)
如果范畴$\mathcal{C}$中的对象集合$Q$满足以下条件，就称它为**余分离集**：对任意一对不同的态射$f, g \colon X \to Y$，存在$q \in Q$和$h \colon Y \to q$，使得$h \circ f \ne h \circ g$。如果$\{q\}$是余分离集，就称对象$q$为**余分离子**。
:::

::: lean def:aft-coseparating
:::

下面举三个例子。

1. 在$\mathsf{Set}$中，集合$\{0, 1\}$是余分离子。如果$f(x) \ne g(x)$，就让$h \colon Y \to \{0, 1\}$把$f(x)$映到$1$，其余点都映到$0$。于是$h(f(x)) = 1$且$h(g(x)) = 0$。
2. 在域$K$上的向量空间范畴$\mathsf{Vect}_K$中，空间$K$是余分离子。如果$f(v) \ne g(v)$，令$w = f(v) - g(v) \ne 0$。把$\{w\}$扩充成$Y$的一组基，令$h$是满足$h(w) = 1$、在其他基向量上取$h = 0$的线性泛函。于是$h(f(v)) - h(g(v)) = 1$。
3. 在$\mathsf{CHaus}$中，区间$[0, 1]$是余分离子。如果$f(x) \ne g(x)$且$Y$，那么闭集$\{f(x)\}$和$\{g(x)\}$不相交；由@thm:sax-compact-normal，$Y$是正规的。Urysohn 引理（@thm:ury-urysohn）给出一个连续映射$h \colon Y \to [0, 1]$，满足$h(f(x)) = 0$和$h(g(x)) = 1$。@fig:aft-coseparator展示了一个能写出$h$的情形。

::: figure fig:aft-coseparator {fig=f6-aft-coseparator width=0.9}
这是一个到$[0, 1]$的映射，它区分紧 Hausdorff 空间上的两个映射。从$[0, 1]$到圆周$S^1$的映射$f(t) = e^{i \pi t}$和$g(t) = e^{-i \pi t}$不同：$f$沿圆周上半部分，$g$沿下半部分，都从$1$到$-1$。左图：圆周上的两条路径。右图：它们分别与$h(z) = (1 + \operatorname{Im} z)/2$和$k(z) = (1 + \operatorname{Re} z)/2$复合，得到两个连续映射$S^1 \to [0, 1]$。复合映射$h \circ f$和$h \circ g$不同，所以$h$区分$f$和$g$，但$k \circ f = k \circ g$。程序在$201$个点处对$t$采样。它检查：对每个严格介于$0$与$1$之间的$t$，$h \circ f$和$h \circ g$都不同；对每个$t$，都有$k \circ f = k \circ g$；并且所有值都在$[0, 1]$中。
:::

并非每个完备范畴都有余分离集。

::: proposition prop:aft-grp-no-coseparator (群范畴没有余分离集) {lean="none: the proof needs simple groups of every large cardinality, and Mathlib proves that alternating groups are simple only on finite sets"}
范畴$\mathsf{Grp}$没有余分离集。
:::

::: proof
设$Q$是一组群，$\kappa$是一个无限基数，且对所有$q \in Q$都有$\kappa > |q|$。设$S$是一个集合，满足$|S| = \kappa$，设$A$是$S$的偶置换中只移动有限个点的置换构成的群。对每个有限集$F \subseteq S$，设$A_F \le A$是只移动$F$中点的偶置换构成的群，它是$|F|$个点上的交错群的一个拷贝。

群$A$是单群。设$N \ne 1$是正规子群，取$\sigma \in N$且$\sigma \ne 1$，满足$\sigma \in A_{F_0}$。对每个满足$|F| \ge 5$的有限集$F \supseteq F_0$，群$N \cap A_F$是$A_F$的正规子群，且包含$\sigma$，所以由@thm:alt-an-simple，$N \cap A_F = A_F$。$A$的每个元素都属于某个这样的$A_F$，所以$N = A$。

固定$S$中两个不同的点$b \ne c$。对$a \notin \{b, c\}$的$3$-轮换$(a \ b \ c)$共有$\kappa$个，它们是$A$中不同的元素，所以$|A| \ge \kappa$。令$f = 1_A$，令$g \colon A \to A$把每个元素都映到$1$，于是$f \ne g$。设$h \colon A \to q$满足$q \in Q$。它的核是正规子群，所以只能是$1$或$A$。它不可能是$1$，因为$|A| > |q|$。所以$h$把每个元素都映到$1$，从而$h \circ f = h \circ g$。因此$Q$不是余分离集。
:::

所以下面的特殊定理不适用于$\mathsf{Grp}$，但一般定理适用，依据@prop:aft-free-group。两个定理的适用范围不同。

## 定理

证明还需要一个引理：逗号范畴保持这些条件。保持极限的函子也保持单态射，因为$m$是单态射当且仅当由$1$、$1$、$m$、$m$构成的方块是拉回方块（@exr:lim-mono-kernel-pair）。

::: lemma lem:aft-comma-special (逗号范畴保持这些条件)
设$\mathcal{D}$完备且良幂，并有余分离集$Q$，设$G \colon \mathcal{D} \to \mathcal{C}$保持极限。设$X$是$\mathcal{C}$中的对象。则$(X \downarrow G)$完备且良幂，并且由各对$(q, f)$（其中$q \in Q$，$f \colon X \to G(q)$）组成的集合$Q'$是$(X \downarrow G)$的余分离集。
:::

::: proof
由@lem:aft-comma-complete，逗号范畴是完备的；它的遗忘函子保持极限，因此保持单态射。集合$Q'$是集合，因为每个$\mathcal{C}(X, G(q))$都是集合。

设$m \colon (A, a) \to (B, b)$和$m' \colon (A', a') \to (B, b)$是$(X \downarrow G)$中的单态射。则$m$和$m'$是$\mathcal{D}$中的单态射。假设它们在$\mathcal{D}$中等价，且$m' = m \circ u$对某个同构$u$成立。则$G(m) \circ G(u) \circ a' = G(m') \circ a' = b = G(m) \circ a$。由于$G$保持单态射，故$G(u) \circ a' = a$。因此$u$是态射$(A', a') \to (A, a)$，且$u^{-1}$是态射$(A, a) \to (A', a')$，因为$G(u^{-1}) \circ a = a'$。所以$u$是$(X \downarrow G)$中的同构，且$m$与$m'$在此处等价。现在令$m_i \colon A_i \to B$遍历$\operatorname{Sub}(B)$在$\mathcal{D}$中的一组代表元。对每个$i$，至多有一个$a_i$满足$G(m_i) \circ a_i = b$，因为$G(m_i)$是单态射。若$m = m_i \circ u$，则$a_i = G(u) \circ a$就是这样的态射。因此所有存在的对$(A_i, a_i)$构成$(B, b)$的子对象的一组代表元，故$(X \downarrow G)$是良幂的。

设$h \ne k \colon (A, a) \to (B, b)$。则$h \ne k$在$\mathcal{D}$中成立，所以存在$q \in Q$和$t \colon B \to q$满足$t \circ h \ne t \circ k$。则$t$是态射$(B, b) \to (q, G(t) \circ b)$，且$(q, G(t) \circ b) \in Q'$。
:::

::: lean lem:aft-comma-special
:::

::: lemma lem:aft-special-initial (由一个余分离集构造的初始对象)
设$\mathcal{A}$是一个完备且良幂的范畴，并有一个余分离集$Q$。则$\mathcal{A}$有初始对象。
:::

::: proof
设$P = \prod_{q \in Q} q$，其投影为$\pi_q$。选取一组单态射$m_i \colon A_i \to P$，$i \in I$，使得$P$的每个子对象中恰有一个成员。设$M$，其边为$n_i \colon M \to A_i$和$m \colon M \to P$，是所有$m_i$所成图的极限。因此对每个$i$，都有$m = m_i \circ n_i$。则$m$是单态射：若$m \circ a = m \circ b$，则$m_i \circ n_i \circ a = m_i \circ n_i \circ b$，所以对所有$i$都有$n_i \circ a = n_i \circ b$，由极限的唯一性得$a = b$。故$[m]$是$\operatorname{Sub}(P)$的最小元素。

为证唯一性，设$f, g \colon M \to Y$，并设$e \colon E \to M$为它们的等化子。则$m \circ e$是单态射，所以$m \circ e = m_i \circ v$对某个$i$和同构$v$成立。则
$$ m \circ e \circ v^{-1} \circ n_i = m_i \circ n_i = m , $$
所以$e \circ v^{-1} \circ n_i = 1_M$，因为$m$是单态射。所以$f = f \circ e \circ v^{-1} \circ n_i = g \circ e \circ v^{-1} \circ n_i = g$。

为证存在性，设$Y$是一个对象。设$J$是所有对$(q, h)$的集合，其中$q \in Q$，且$h \colon Y \to q$。设$j \colon Y \to \prod_{(q, h) \in J} q$的分量为$h$，设$k \colon P \to \prod_{(q, h) \in J} q$的分量为$\pi_q$。若$j \circ a = j \circ b$，则对所有$(q, h) \in J$都有$h \circ a = h \circ b$，所以$a = b$，因为$Q$是余分离的。所以$j$是单态射。设$(V, v_1, v_2)$是$k$和$j$的拉回，并具有映射$v_1 \colon V \to P$和$v_2 \colon V \to Y$。由@prop:lim-mono-pullback，$v_1$是单态射，所以$[m] \le [v_1]$，且对某个$w$有$m = v_1 \circ w$。则$v_2 \circ w$是从$M$到$Y$的态射，所以$Y$接收来自$M$的态射。
:::

::: lean lem:aft-special-initial
:::

::: theorem thm:aft-special (特殊伴随函子定理)
设$\mathcal{D}$是一个完备、良幂的范畴，并有一个余分离集；设$G \colon \mathcal{D} \to \mathcal{C}$是一个函子。则$G$有左伴随，当且仅当$G$保持极限。
:::

::: proof
右伴随保持极限（@thm:adj-preserves-limits）。反之，设$G$保持极限。对$\mathcal{C}$的每个对象$X$，由@lem:aft-comma-special知，范畴$(X \downarrow G)$满足@lem:aft-special-initial的条件。因此它有初始对象，由@lem:aft-comma-initial知$G$有左伴随。
:::

::: lean thm:aft-special
:::

这个定理是**特殊伴随函子定理**。其证明把$F(X)$构造为$(P, p)$的最小子对象，其中$P = \prod_{(q, f) \in Q'} q$，且$p \colon X \to G(P)$的分量为$f$。下面用三个例子说明它的用处。

1. 设$I \colon \mathsf{CHaus} \to \mathsf{Top}$为包含函子。范畴$\mathsf{CHaus}$是完备的（@prop:aft-compact-complete）、良幂的，并有余分离子$[0, 1]$。这里$Q'$是连续映射$X \to [0, 1]$的集合$J$，所以$P = [0, 1]^J$，且$p = e$是@prop:adj-stone-cech所给出的映射。$(P, e)$的子对象是包含$e(X)$的$P$的闭子集。最小的是$e(X)$的闭包，即第6章中的$\beta X$。
2. 设$U \colon \mathsf{Vect}_K \to \mathsf{Set}$为遗忘函子。范畴$\mathsf{Vect}_K$是完备的，$U$保持极限，子对象是子空间，且$K$是余分离子。对集合$S$，$Q'$是映射$S \to K$的集合$K^S$，所以$P = K^{K^S}$，且$p(s) = (u(s))_{u \in K^S}$。$(P, p)$的最小子对象是$p(S)$的张成空间，即$S$上的自由向量空间。
3. 在$\mathsf{Set}$中，该范畴是完备的、良幂的，并有余分离子$\{0, 1\}$；每个保持极限的函子$\mathsf{Set} \to \mathcal{C}$都有左伴随。例如，$Z \mapsto Z^Y$保持极限，其左伴随是$- \times Y$（@prop:adj-exponential）。

::: check chk:aft-special
1. 一个阶为$6$的循环群在$\mathsf{Grp}$中有多少个子对象？
2. $\mathbb{Z}$是$\mathsf{Ab}$中的余分离子吗？用$\mathbb{Z}/2$的恒等映射和零映射来检验。
3. 在证明@lem:aft-special-initial时，为什么由所有$m_i$构成的图是小范畴？
:::
