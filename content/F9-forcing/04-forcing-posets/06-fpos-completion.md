---
title: 偏序集的完备布尔代数
---

偏序集的条件说明了通用对象的某些性质。本节把条件能共同说明的全部内容合并起来。结果是一个完备布尔代数。

## 九个条件能说明什么

设$g: 2 \to 2$是$\operatorname{Fn}(2, 2)$所描述的函数。可能的函数有四个：$00$、$01$、$10$和$11$。每个条件允许其中若干个。例如，$0{\cdot}$允许$\{00, 01\}$，而$01$只允许$\{01\}$。九个条件给出了$\{00, 01, 10, 11\}$的15个非空子集中的九个：全集、四个含两个元素的集合和四个含一个元素的集合。还缺六个集合。例如，$\{00, 11\}$是命题“两个值相等”。没有哪个条件表示这个命题，但“$00$或$11$”表示它。

如果加上缺少的六个集合和空集，就得到四元素集合的全部16个子集构成的代数。九个条件在其中是*稠密的*：每个非空集合都包含某个条件所对应的集合。

## 完备布尔代数

我们按F2（@def:bool-algebra）中的约定使用布尔代数，序为$a \le b \iff a \wedge b = a$。我们用$\neg a$表示$a$的补。

::: definition def:fpos-complete-algebra (完备布尔代数)
一个**完备布尔代数**是一个布尔代数$B$，其中每个集合$S \subseteq B$都有最小上界$\bigvee S$和最大下界$\bigwedge S$。我们用$B^+$表示$B$的非零元素组成的集合，并赋予它$B$的序。
:::

集合$B^+$是一个力迫偏序集，最大元素为1。两个元素$a, b \in B^+$相容，当且仅当$a \wedge b \ne 0$。我们需要一条关于无限并的定律：
$$ a \wedge \bigvee S = \bigvee \{a \wedge s : s \in S\} . $$
左边是所有$a \wedge s$的一个上界。设$u$是它们的任一上界。对$s \in S$，有$s = (a \wedge s) \vee (\neg a \wedge s) \le u \vee \neg a$。所以$\bigvee S \le u \vee \neg a$，且$a \wedge \bigvee S \le a \wedge u \le u$。

在$B^+$中，序可以从相容性读出。若$a \not\le b$，则$a \wedge \neg b$是位于$a$下方的一个非零元素，且与$b$不相容。许多偏序集都有这一性质。

::: definition def:fpos-separative (分离偏序集)
力迫偏序集$\mathbb{P}$是**分离偏序集**，如果对所有满足$p \not\le q$的$p, q \in \mathbb{P}$，都存在满足$r \perp q$的$r \le p$。
:::

::: example ex:fpos-separative (是否分离？)
$\operatorname{Fn}(I, J, \kappa)$是分离的，当且仅当$J$至少有两个元素。设$p \not\supseteq q$，取$(i, j) \in q \setminus p$。若$i \in \operatorname{dom}(p)$，则$p \perp q$。否则，取$r = p \cup \{(i, j')\}$，其中$j' \ne j$，它与$q$不相容。

偏序集$\{\mathbb{1}, a\}$，其中$a < \mathbb{1}$，不是分离的：$\mathbb{1} \not\le a$，但每个条件都与$a$相容。$\omega$的所有无限子集按$\subseteq$组成的偏序集也不是分离的。取$p = \omega$和$q = \omega \setminus \{0\}$。每个无限集都与$q$相容。
:::

## 正则开集

给定偏序集的代数来自拓扑学。考察$\mathbb{R}$中的开集$U = (0, 1) \cup (1, 2)$。点1不在其中（@fig:fpos-regular-open）。$U$的闭包的内部填补了这个空缺：$\operatorname{int} \overline{U} = \operatorname{int} [0, 2] = (0, 2)$。

::: figure fig:fpos-regular-open {fig=f9-fpos-regular-open width=0.85}
上：开集 $U = (0, 1) \cup (1, 2)$。中：其闭包 $[0, 2]$。下：闭包的内部 $(0, 2)$。所以 $U$ 不是正则开集。
:::

::: definition def:fpos-regular-open (正则开集)
设$X$是拓扑空间。开集$U \subseteq X$是**正则开集**，如果$U = \operatorname{int} \overline{U}$。我们用$\operatorname{RO}(X)$表示$X$的所有正则开集组成的集合，按包含关系排序。
:::

对开集$U$，设$\neg U = \operatorname{int}(X \setminus U)$。这是与$U$不相交的最大开集。因此，对开集$U$和$V$，$U \cap V = \emptyset$当且仅当$V \subseteq \neg U$。

::: lemma lem:fpos-regular-open (开集的规则)
设$U$和$V$是$X$中的开集。

1. 若$U \subseteq V$，则$\neg V \subseteq \neg U$。此外$U \subseteq \neg \neg U$且$\neg \neg \neg U = \neg U$。
2. $\operatorname{int} \overline{U} = \neg \neg U$. 所以 $U$ 是正则开集当且仅当 $U = \neg \neg U$，且每个集合 $\neg U$ 都是正则开集。
3. $\neg \neg (U \cap V) = \neg \neg U \cap \neg \neg V$.
:::

::: proof
*第一部分。* 若$U \subseteq V$，则$\neg V$与$U$不相交，所以$\neg V \subseteq \neg U$。集合$\neg U$和$U$不相交，所以$U \subseteq \neg \neg U$。把这一点用于$\neg U$，得到$\neg U \subseteq \neg \neg \neg U$。另一个包含关系由$U \subseteq \neg \neg U$和第一个命题得到。

*第二部分。* $\operatorname{int}(X \setminus U)$的补集是$\overline{U}$。所以$\neg \neg U = \operatorname{int}(X \setminus \neg U) = \operatorname{int} \overline{U}$。由第一部分，集合$\neg U$是正则开集。

*第三部分。* 包含关系$\subseteq$由第一部分得到。为证另一个包含关系，设$N = \neg (U \cap V)$。我们证明$N$与$\neg \neg U \cap \neg \neg V$不相交。由$N \cap U \cap V = \emptyset$得$N \cap U \subseteq \neg V$。因此$N \cap U \cap \neg \neg V = \emptyset$，于是$N \cap \neg \neg V \subseteq \neg U$。由此得$N \cap \neg \neg V \cap \neg \neg U = \emptyset$。
:::

::: proposition prop:fpos-regular-open-algebra (正则开集的代数)
设$X$为一个非空拓扑空间。则$\operatorname{RO}(X)$是一个完备的布尔代数。其运算为
$$ U \wedge V = U \cap V, \qquad U \vee V = \neg \neg (U \cup V), \qquad \bigvee S = \neg \neg \bigcup S, \qquad \bigwedge S = \operatorname{int} \bigcap S , $$
$U$的补集是$\neg U$，并且$0 = \emptyset$，$1 = X$。
:::

::: proof
*并。* 设$S \subseteq \operatorname{RO}(X)$。集合$\neg \neg \bigcup S$是正则开集，并且包含每个$U \in S$。若正则开集$W$包含每个$U \in S$，则$\bigcup S \subseteq W$，从而$\neg \neg \bigcup S \subseteq \neg \neg W = W$。所以它是上确界。

*交。* 设$W = \operatorname{int} \bigcap S$。对每个$U \in S$，有$\neg \neg W \subseteq \neg \neg U = U$。所以$\neg \neg W$是$\bigcap S$的开子集，且$\neg \neg W \subseteq W$。所以$W$是正则开集。它包含每个包含于所有$U \in S$的开集。对两个集合，$U \cap V$已经是开集。

*补。* $U \cap \neg U = \emptyset$。集合$\neg (U \cup \neg U)$与$U$不相交，也与$\neg U$不相交。所以它是$\neg U \cap \neg \neg U = \emptyset$的子集，且$U \vee \neg U = \neg \emptyset = X$。

*分配律。* 根据引理的第3部分，
$$ U \wedge (V \vee W) = \neg \neg U \cap \neg \neg (V \cup W) = \neg \neg \bigl( (U \cap V) \cup (U \cap W) \bigr) = (U \wedge V) \vee (U \wedge W) . $$
另一条法则由此推出：$(U \vee V) \wedge (U \vee W) = \bigl( (U \vee V) \wedge U \bigr) \vee \bigl( (U \vee V) \wedge W \bigr) = U \vee (U \wedge W) \vee (V \wedge W) = U \vee (V \wedge W)$。
:::

## 定理

现在设$\mathbb{P}$是一个强迫偏序集。那些向下闭合的集合——我们在@def:fpos-dense中称之为开集——是$\mathbb{P}$上一个拓扑的开集：这类集合的并集和交集仍然向下闭合。从现在起，$\mathbb{P}$带有这个拓扑，$\operatorname{RO}(\mathbb{P})$是它的正则开集构成的代数。对于开集$U$，集合$\neg U$和$\neg \neg U$分别是：
$$ \neg U = \{q : q \perp u \text{ for all } u \in U\}, \qquad \neg \neg U = \{q : U \text{ is dense below } q\} . $$
确实，$q \in \neg U$当且仅当包含$q$的最小开集$\mathord{\downarrow} q = \{r : r \le q\}$与$U$没有公共元素。因此，$q \in \neg \neg U$当且仅当每个$r \le q$都与某个$u \in U$相容。由于$U$是开集，这说明每个$r \le q$都可以在$U$中扩展。我们定义
$$ e(p) = \operatorname{int} \overline{\mathord{\downarrow} p} = \neg \neg \mathord{\downarrow} p = \{q : \text{each } r \le q \text{ is compatible with } p\} . $$

::: theorem thm:fpos-completion (偏序集的完备化)
设$\mathbb{P}$为一个强迫偏序集，并设$B = \operatorname{RO}(\mathbb{P})$。

1. $B$是一个完备的布尔代数，映射$e: \mathbb{P} \to B^+$对所有$p, q \in \mathbb{P}$具有如下性质：
   - 如果 $p \le q$，则 $e(p) \le e(q)$；
   - 如果 $p \perp q$，则 $e(p) \wedge e(q) = 0$；
   对每个$b \in B^+$，都存在一个$r \in \mathbb{P}$，使得$e(r) \le b$。
2. $e(p) \le e(q)$ 当且仅当 $p$ 的每一个扩张都与 $q$ 相容。如果 $\mathbb{P}$ 是分离的，则 $e(p) \le e(q)$ 当且仅当 $p \le q$。
3. 设$C$为一个完备布尔代数，且设$f: \mathbb{P} \to C^+$具有第1部分中的三条性质。那么，存在唯一的同构$h: B \to C$，使得对所有$p \in \mathbb{P}$都有$h(e(p)) = f(p)$。
:::

配对 $(B, e)$ 是 $\mathbb{P}$ 的**布尔完备化**。第三部分说明它在唯一同构的意义下是唯一的。第三部分的证明较长。初次阅读时，你可以在第二部分后停止。

::: proof
*第1部分.* 由@prop:fpos-regular-open-algebra，$B$是完备布尔代数。由$p \in e(p)$，集合$e(p)$非空。第一个性质来自$e$的定义和@lem:fpos-regular-open的第1部分。若$p \perp q$，则$\mathord{\downarrow} p \cap \mathord{\downarrow} q = \emptyset$，因此由引理的第三部分得$e(p) \cap e(q) = \neg \neg \emptyset = \emptyset$。对于第三个性质，任取$r \in b$。则$\mathord{\downarrow} r \subseteq b$，并且$e(r) \subseteq \neg \neg b = b$。

*第2部分.* 若$e(p) \subseteq e(q)$，则$p \in e(q)$。若$p \in e(q)$，则$\mathord{\downarrow} p \subseteq e(q)$且$e(p) \subseteq \neg \neg e(q) = e(q)$。所以$e(p) \le e(q)$等同于$p \in e(q)$，这就是关于$p$的扩张的陈述。若$\mathbb{P}$是分离的且$p \not\le q$，则存在某个$r \le p$与$q$不相容，因此$e(p) \not\le e(q)$。

*第3部分.* 我们只用到那三条性质，所以下面的所有事实对$(B, e)$和对$(C, f)$都成立。我们只针对$f$来陈述。

(a) *$p \perp q$当且仅当$f(p) \wedge f(q) = 0$。* 一个方向是第二个性质。若$r \le p$且$r \le q$，则$0 \ne f(r) \le f(p) \wedge f(q)$。

(b) $f(p) \le f(q)$ 当且仅当 $p$ 的每一个扩张都与 $q$ 相容。若 $r \le p$ 且 $r \perp q$，则 $f(r) \le f(p)$ 且 $f(r) \wedge f(q) = 0$，因此 $f(p) \not\le f(q)$。若 $f(p) \not\le f(q)$，则存在 $r$ 使得 $f(r) \le f(p) \wedge \neg f(q)$。由 (a) 知，$r$ 和 $p$ 有共同扩张 $s$，且 $s \perp q$，因为 $f(s) \wedge f(q) = 0$。

(c) *每个$c \in C$都是所有满足$f(p) \le c$的$f(p)$的并。* 设$d$为这个并。则$d \le c$。若$d \ne c$，则$c \wedge \neg d \ne 0$，所以对某个$p$有$f(p) \le c \wedge \neg d$。于是由$d$的定义得$f(p) \le d$，且$f(p) \le \neg d$。所以$f(p) = 0$，矛盾。

现在定义
$$ h(b) = \bigvee \{f(p) : e(p) \le b\} \text{ for } b \in B, \qquad k(c) = \bigvee \{e(p) : f(p) \le c\} \text{ for } c \in C . $$

(d) *$f(q) \le h(b)$当且仅当$e(q) \le b$。* 若$e(q) \le b$，则$f(q)$是这个并中的元素之一。现在设$e(q) \not\le b$。则对某个$r$有$e(r) \le e(q) \wedge \neg b$，且由(a)，$r$与$q$有一个公共扩张$s$。所以$e(s) \le \neg b$。若$e(p) \le b$，则$e(s) \wedge e(p) = 0$，因此$s \perp p$且$f(s) \wedge f(p) = 0$。由无限并的法则，$f(s) \wedge h(b) = 0$。因为$0 \ne f(s) \le f(q)$，我们得到$f(q) \not\le h(b)$。

由(d)和(c)，$k(h(b)) = \bigvee \{e(q) : e(q) \le b\} = b$。$e$和$f$的作用可以互换，所以$h(k(c)) = c$。两个映射都保持序$\le$。所以$h$是序同构，从而也是布尔代数同构，因为序决定了运算。

*条件$h(e(p)) = f(p)$。* 由(d)，$f(q) \le h(e(p))$当且仅当$e(q) \le e(p)$。由(b)，这当且仅当$f(q) \le f(p)$，因为两者对$q$和$p$说的是同一件事。所以元素$h(e(p))$和$f(p)$下方有相同的$f(q)$，由(c)它们相等。

*唯一性。* 满足$h' \circ e = f$的同构$h'$保持所有并。所以由(c)得$h'(b) = h' \bigl( \bigvee \{e(p) : e(p) \le b\} \bigr) = \bigvee \{f(p) : e(p) \le b\} = h(b)$。
:::

::: example ex:fpos-completions (三种完备化)
*九个条件。* 本节开头从$\operatorname{Fn}(2, 2)$到$\{00, 01, 10, 11\}$的子集的映射具有那三条性质。所以$\operatorname{Fn}(2, 2)$的完备化是含4个原子、16个元素的代数。

*链。* 在$\{\mathbb{1}, a\}$中取$a < \mathbb{1}$，得到$e(\mathbb{1}) = e(a) = \{\mathbb{1}, a\}$。完备化有两个元素：0和1。映射$e$不是一一对应的。

*有限二元条件。* 对于$\operatorname{Fn}(\omega, 2)$取$C = \operatorname{RO}(2^\omega)$，带有@def:tych-cantor-cube的拓扑，以及$f(p) = \{x \in 2^\omega : p \subseteq x\}$。这些集合是开集也是闭集，因此是正则开集，并构成该拓扑的一个基。三个性质成立，所以$\operatorname{RO}(\operatorname{Fn}(\omega, 2)) \cong \operatorname{RO}(2^\omega)$。
:::

::: pitfall
若$\mathbb{P} \in M$，则$M$可构建其自身的完备化$B = \operatorname{RO}(\mathbb{P})^M$。在$M$中，$B$的每个子集都有一个上确界。从$\mathbf{V}$来看，代数$B$是可数的，且一个不在$M$中的集合$S \subseteq B$未必有上确界。“稠密”是绝对的，但“完备”并非如此。
:::

$\operatorname{RO}(\mathbb{P})$的元素可以充当真值：$p$判定$b$为真，当且仅当$e(p) \le b$。斯科特和索洛维就是在这个想法上建立了强迫。

::: check chk:fpos-completion
1. $(0, 1) \cup (2, 3)$、$\mathbb{R} \setminus \{0\}$和$(0, 1) \cup (1, 2) \cup (3, 4)$中哪些是$\mathbb{R}$中的正则开集？对于其他的，给出$\neg \neg U$。
2. 给出偏序集$\{\mathbb{1}, a, b\}$在$a \perp b$条件下的完备化。它有多少个元素？
3. 证明$D \subseteq \mathbb{P}$是预稠密的，当且仅当$\bigvee \{e(d) : d \in D\} = 1$在$\operatorname{RO}(\mathbb{P})$中成立。
4. 在无限子集$\omega$与$\subseteq$构成的偏序集中，证明$e(a) \le e(b)$当且仅当$a \setminus b$是有限的。
:::
