---
title: 答案与解法
---

## 自我检测

::: answer chk:cho-choice-functions
1. 设$f(X)$是$X$中绝对值最小的元素，若有两个，则取正数那个。
2. 设$f((a, b)) = (a + b)/2$为中点。
3. 它从每个集合中选取一个点，如同第1部分所示。该公理并非必要：规则“取根号$\sqrt{y} \ge 0$”即可给出该函数。
:::

::: answer chk:cho-well-ordering
1. $a_0 = 3$，$a_1 = 2$，$a_2 = 1$和$a_3 = A$。所以$\theta = 3$，且良序是$3, 2, 1$。
2. 集合$\emptyset$可能是集合$A$的元素，此时它不能标记结束。根据基础公理，没有集合是其自身的元素，所以$A \notin A$。
3. 对每个$n$，$a_n = n$；并且$a_\omega = A$。所以是$\theta = \omega$。
:::

::: answer chk:cho-zorn
1. 极大元是 $5$、$6$、$7$、$8$ 和 $9$。集合 $\{2, 4, 8\}$ 是一条链。
2. 有限链有上界，无限链没有。佐恩引理需要每一条链都有上界，而$\omega$没有极大元。
3. 集合链$\{0, 1, \dots, n\}$在$P$中没有上界，因为一个上界包含$\omega$。
:::

::: answer chk:cho-equivalence
1. 对于链中的任意两个成员，其中一个包含另一个，因此在两者均有定义的地方它们是相等的。一组在公共定义域上一致的函数，其并集是一个函数。
2. 它需要对两个集合都进行良序，因此需要良序定理，第2条陈述。
3. 设$f(X)$为$X$在良序下的最小元。
:::

::: answer chk:cho-uses
1. 极小点是 $a$ 和 $b$。该算法列出 $a$、$b$、$c$、$d$。共有 $5$ 个线性扩展：$a b c d$、$a b d c$、$b a c d$、$b a d c$ 和 $b d a c$。
2. $\omega$的有限子集不构成一个有限特征族：每个$\omega$的有限子集都在其中，但$\omega$不在。至多包含$3$个元素的集合构成一个有限特征族。
3. 链条 $\emptyset \subseteq \{1\} \subseteq \{1, 2\} \subseteq \{1, 2, 3\}$ 和 $\emptyset \subseteq \{1\} \subseteq \{1, 3\} \subseteq \{1, 2, 3\}$。
:::

::: answer chk:cho-weak-forms
1. 第一个无需公理，可通过$n$进行归纳证明。第二个需要可数选择公理。第三个需要依赖选择公理，因为每一项都依赖于前一项。
2. 不对。$k \mapsto 2n + k$对$k < 2$的映射列出了$A_n$，每个$n$都遵循一个规则，因此无需选择。
3. 设$f(A_n) = \sqrt{n + 2}$，正根。
:::

## 练习题的解答

::: solution exr:cho-finite-families
1. $\{(\{1, 2\}, 1), (\{3\}, 3), (\{2, 5, 7\}, 2)\}$.
2. 有$2 \cdot 1 \cdot 3 = 6$个选择函数。
3. 有$k_1 k_2 \cdots k_n$个选择函数。这些集合互不相交，因此一个选择函数的值域是一个横截集，而每一个横截集都是某个选择函数的值域。所以也有$k_1 k_2 \cdots k_n$个横截集。
:::

::: solution exr:cho-maximal-small
1. 最大元素是 $6$、$7$、$8$、$9$ 和 $10$。没有最大的元素。
2. 最大元素是 $\{1, 2\}$、$\{1, 3\}$ 和 $\{2, 3\}$。没有最大的元素。
3. 没有极大元，也没有最大元。
:::

::: solution exr:cho-chains-bounds
1. 一个上界包含每一个$n$，所以它是$\omega$。因此$\omega$是唯一的上界，且是最小的。
2. 每一个$x$与$\tfrac{1}{2} \le x < 1$都是$(0, \tfrac{1}{2})$的一个上界。链$(0, 1)$在$(0, 1)$中没有上界。
3. 对于$x \in (0, 1)$，点$(x + 1)/2$更大且在$(0, 1)$中。失败的假设是每条链都有上界：链$(0, 1)$没有上界。
:::

::: solution exr:cho-forms-proof
第2部分蕴含第1部分。设$\mathcal{F}$为一组非空集合，并以自身进行索引：$A_X = X$对$X \in \mathcal{F}$。$\prod_{X \in \mathcal{F}} X$的元素是定义在$\mathcal{F}$上的函数$f$，满足$f(X) \in X$，即一个选择函数。

第3部分蕴含第2部分。设$A = \{(i, a) : i \in I, a \in A_i\}$，且设$p(i, a) = i$。每个$A_i$均非空，因此$p$是映射到$I$的满射。设$g$为右逆。则$g(i) = (i, a_i)$对某个$a_i \in A_i$成立，且$i \mapsto a_i$在积中。
:::

::: solution exr:cho-independent-graph
1. 设$P$为独立集的集合，按包含关系排序，其中包含$\emptyset$。设$C$为一个非空链，且设$U = \bigcup C$。$U$的两个顶点分别属于$C$中的成员$X$和$Y$，且其中一个包含另一个。因此，这两个顶点都属于某个独立集，且它们不相邻。所以$U \in P$是$C$的一个上界。Zorn引理给出一个极大元。
2. 没有两个偶数是相邻的。每个奇数$n$都与偶数$n - 1$相邻，因此无法添加任何奇数。集合$\{1, 4, 6, 8, 10, \dots\}$是独立的，并且是最大化的：$0$和$2$与$1$相邻，$3$和$5$与$4$相邻，每个奇数$n \ge 7$都与$n - 1$相邻。
:::

::: solution exr:cho-finite-extension
设$(A, \le)$为有限的。若$A$为空，则空列表成立。否则$A$有一个最小元素$m$：从任意一点开始，只要可以就一直往下走，由于$A$是有限的，此过程会终止。由归纳法可知，$A \setminus \{m\}$有一个线性扩展$L$。将$m$置于$L$之前。若$x < y$，则$y \ne m$成立，因为$m$是最小的。若$x = m$，则$x$在前。否则$x$在$y$之前出现在$L$中。

如果$\le$不是全序，取不可比的$a$和$b$。顺序$M'$中@thm:cho-szpilrajn在$a$之前于$b$是一个偏序（@exr:cho-szpilrajn-step），它有一个线性扩展，其中$a$在$b$之前。同样地，也存在一个其中$b$在$a$之前的线性扩展。因此有两个线性扩展。
:::

::: solution exr:cho-count-extensions
1. $1$, $2$, $6$, $24$, $120$。每组点的顺序都是一种扩展，因此共有 $n!$ 种。
2. $2$点$(0, 0)$排第一，$(1, 1)$排最后，$(0, 1)$和$(1, 0)$的顺序可以互换。
3. $48$.
4. $5$，如同@fig:cho-szpilrajn以及包装的测试。
:::

::: solution exr:cho-szpilrajn-step
$M'$包含$M$，因此它是自反的。

反对称性。设$(x, y)$和$(y, x)$属于$M'$。若二者均属于$M$，则$x = y$。若$(x, y)$是新的且$(y, x) \in M$，则$b \mathrel{M} y \mathrel{M} x \mathrel{M} a$，所以$b \mathrel{M} a$，这是假的。若二者都是新的，则$b \mathrel{M} x$和$x \mathrel{M} a$，所以$b \mathrel{M} a$再次成立。

传递性。设$(x, y)$和$(y, z)$在$M'$中。若二者都在$M$中，则$(x, z)$也在其中。若$(x, y)$是新的且$(y, z) \in M$，则$x \mathrel{M} a$和$b \mathrel{M} y \mathrel{M} z$，故$(x, z)$是新的。若$(x, y) \in M$且$(y, z)$是新的，则$x \mathrel{M} y \mathrel{M} a$和$b \mathrel{M} z$，故$(x, z)$是新的。若二者都是新的，就会得到$b \mathrel{M} y$和$y \mathrel{M} a$，而这是假的。
:::

::: solution exr:cho-zorn-from-hausdorff
设$P$是一个偏序，其中每个链都有上界。根据豪斯多夫最大原理，链$\emptyset$是某个最大链$C$的子集。设$u$是$C$的一个上界。若$u < v$对某个$v \in P$成立，则$c \le u < v$对每个$c \in C$成立，因此$v \notin C$成立，且$C \cup \{v\}$是一个更长的链。这与事实矛盾，故$u$是最大链。
:::

::: solution exr:cho-comparability-choice
设$i \colon A \to \alpha$是某个序数的单射。则$a \prec b$当且仅当$i(a) < i(b)$是$A$上的良序，且是$\alpha$的一个子集的副本。因此每个集合都有良序，而证明@thm:cho-equivalence中命题2蕴含命题1的过程给出了一个选择函数。@prop:cho-comparability将$A$与序数$h(A)$进行比较，且$h(A)$不能单射到$A$，所以$A$单射到$h(A)$。@thm:crd-hartogs的证明使用替换公理，将$A$的所有良序子集的序型收集到集合$h(A)$中。
:::

::: solution exr:cho-tukey-choice
设$\Phi$为$\mathcal{F}$的局部选择函数集合。一个集合$g$属于$\Phi$当且仅当满足两个条件。$g$中的每一个元素都是一个对$(X, x)$，其中包含$X \in \mathcal{F}$和$x \in X$。$g$中没有两个对具有相同的第一个元素而不同的第二个元素。每个条件都涉及$g$中的一个或两个元素，因此$g \in \Phi$当且仅当$g$的每一个有限子集属于$\Phi$。且$\emptyset \in \Phi$。由图克引理可知，$\Phi$存在一个极大元$g$。如同证明@thm:cho-equivalence中“3蕴含1”的过程一样，$\operatorname{dom} g = \mathcal{F}$。
:::

::: solution exr:cho-dc-cc
设$S$是由满足$a_i \in A_i$的有限序列$(a_0, \dots, a_{n-1})$以及空序列构成的集合。当$t$是在$s$后面添一项得到的时，记$s \mathrel{R} t$。长度为$n$的序列有扩充，因为$A_n$非空，而且扩充只有一个选择。由$\mathsf{DC}$可知存在$s_0 \mathrel{R} s_1 \mathrel{R} \cdots$。每个$s_{k+1}$都扩充$s_k$，所以所有$s_k$的并是$\omega$上的函数$f$，具有性质$f(n) \in A_n$。对于集合$\{A_n : n \in \omega\}$，令$c(X) = f(n)$，其中$n$是满足$A_n = X$的最小序数。那么$c$是选择函数。
:::

::: solution exr:cho-total-order
1. 等式关系在$A$上是一个偏序。由@thm:cho-szpilrajn可知，它有一个线性扩展，即在$A$上的全序。
2. 一个总序，其中每个非空子集都有最小元素，称为良序，由@def:wo-well-order给出。该函数仅指出这些最小元素。
3. 第一部分的总序不一定有最小元素。在$\mathbb{R}$上它可能是通常的顺序，其中$(0, 1)$没有最小元素。@thm:cho-szpilrajn的证明对最小元素没有控制作用。
:::

::: solution exr:cho-zermelo-proofs
这是一个阅读练习。比较每种证明在哪里引入选择函数，它把函数用在哪些集合上，以及每种证明如何得出集合中的每个元素都获得一个位置。然后与@thm:cho-well-ordering中的递归相比较，其中哈托格斯数使列表终止。
:::

::: solution exr:cho-zorn-paper
这是一个阅读练习。用第7.3节的链、上界和极大元这些术语，写出这条原则。对每个应用，找出集合族、链，以及作为上界的并集。Tukey引理的证明（@prop:cho-tukey）是范例；第7.5节把它用于向量空间的基。
:::

::: solution exr:cho-kuratowski-paper
这是一个阅读练习。把这条原则的假设与Zorn引理中的“每条链都有上界”，以及Tukey引理中的有限特征相比较。注意文章用了哪个在先的原则来证明，并与@thm:cho-zorn的证明作比较。
:::

::: solution exr:cho-szpilrajn-paper
这是一个阅读练习。找出文章中把一对不可比较的点加入序的那一步，并把构造出的序与@thm:cho-szpilrajn和@exr:cho-szpilrajn-step中的$M'$作比较。
:::
