---
title: 容器引理的证明
---

## 一步处理三元组

我们从一个例子开始。它的超图属于方程式$x + y = z$。

::: example ex:hcon-link (从三元组到对)
设$V = [7]$，并设$\mathcal{H}$的边是由满足$x < y$和$x + y \le 7$的九个三元组$\{x, y, x + y\}$组成的：
$$ 123, \ 134, \ 145, \ 156, \ 167, \ 235, \ 246, \ 257, \ 347 . $$
数字1出现在其中五个三元组中，其他每个数字至多出现在四个中。设$I$是一个独立集。我们问：$1 \in I$是否成立？

如果答案是“否”，我们就排除1，并考察其余的三元组。

如果答案是“是”，那么$I$不同时包含2和3，因为$123$是一条边。同样，它也不同时包含$34$、$45$、$56$或$67$。所以$I$是这五条边构成的图中的一个独立集。这个图是一条路径（@fig:hcon-link）。关于三元组的问题就变成了关于二元组的问题。再做一步这样的处理，就得到单个元素，而这些单个元素会被排除。
:::

::: figure fig:hcon-link {fig=d7-hcon-link width=1}
从三元组到二元组的一步，用于$[7]$中的三元组$\{x, y, x + y\}$。左图：包含1的五个三元组，画成三角形。右图：如果$1 \in I$，那么$I$不含路径$2, 3, \dots, 7$上的两个相邻点。
:::

通常，一个回答为“是”的问题只会给出少量二元组。因此，证明的一步要提出许多问题，直到得到$b$个回答“是”，再收集这些回答给出的所有二元组。这里有一种风险：这些二元组可能过度集中，一个顶点$u$可能出现在很多二元组中。下一步就会只排除$u$，几乎不排除别的。所以我们必须留意新超图中各集合的度数。当集合$T$在新超图中的度数很大时，我们就不再添加包含$T$的边。

## 一轮

设$\mathcal{H}$、$V$、$N$、$b$和$r$如@lem:hcon-container所述。如果$b > N$，我们就用$N$替换$b$。此时@eq:hcon-condition仍然成立，因为由@eq:hcon-delta-falls可得$\Delta_\ell(\mathcal{H}) \le \Delta_1(\mathcal{H}) \le e(\mathcal{H})/r$。指纹的界$(k-1)b$变小了。所以从现在起设$b \le N$。我们固定$V$的一个顺序。

在证明过程中，同一对可能来自两个不同的三元组。必须把它算两次，否则边数会出错。对$1 \le i \le k$，一个*$i$-族*是$V$的$i$元子集组成的一个有限列表，其中某个集合可以出现多次。我们用$e(\mathcal{G})$表示列表的长度，用$d_{\mathcal{G}}(T)$表示列表中包含$T$的成员个数。因此，出现三次的成员要算三次。我们按原来的方式定义$\Delta_\ell(\mathcal{G})$。超图$\mathcal{H}$是一个$k$-族。如果集合中不含$\mathcal{G}$的任何成员，就称它在$\mathcal{G}$中独立。

证明构造了族$\mathcal{G}_k = \mathcal{H}, \mathcal{G}_{k-1}, \dots, \mathcal{G}_1$，其中$\mathcal{G}_i$是一个$i$-族。它们的度数上界是
$$ D_\ell^{(i)} = 2^{k-i} \Big( \frac bN \Big)^{k - i + \ell - 1} \frac{e(\mathcal{H})}{r} \qquad (1 \le \ell \le i \le k) . $$ {#eq:hcon-degree-bounds}
对于$i = k$这些是@eq:hcon-condition中的界限。两个关系直接从定义得出：
$$ D_{\ell+1}^{(i)} = \tfrac12 D_\ell^{(i-1)} , \qquad D_\ell^{(i)} = \frac{N}{2b}\, D_\ell^{(i-1)} \qquad (1 \le \ell \le i - 1) . $$ {#eq:hcon-bounds-relations}

::: algorithm alg:hcon-round (容器引理的一轮应用)
输入：一个数$i$，满足$1 \le i \le k$；一个$i$-族$\mathcal{G}$；以及一个集合$I \subseteq V$。

1. 从$\mathcal{A} = \mathcal{G}$开始，$\mathcal{G}^*$是一个空的$(i-1)$-族，且$S_i = W_i = \emptyset$。
2. 如果$\mathcal{A}$没有成员，停止。如果$i \ge 2$和$\lvert S_i \rvert = b$，停止。输出是$S_i$、$W_i$和$\mathcal{G}^*$。
3. 设$v$是$\mathcal{A}$中度数最大的顶点。如果有多个，就按$V$的顺序取第一个。
4. 如果$v \in I$，就把$v$放入$S_i$；并对$\mathcal{A}$中满足$E$的每个成员$v \in E$，把$E \setminus \{v\}$加入$\mathcal{G}^*$。如果$v \notin I$，就把$v$放入$W_i$。
5. 从$\mathcal{A}$中删除所有包含$v$的成员。然后从$\mathcal{A}$中删除所有包含*满*集的成员。满足$1 \le \lvert T \rvert \le i - 1$的集合$T$称为满集，如果$d_{\mathcal{G}^*}(T) > \frac12 D_{\lvert T \rvert}^{(i-1)}$。转到步骤2。
:::

在第3步中，族$\mathcal{A}$有成员，所以$v$的度数为正。第5步之后，它在$\mathcal{A}$中的度数为零。所以一轮中不会对同一顶点询问两次，这一轮就会结束。集合$W_i$就是这一轮排除的顶点组成的集合。

::: lemma lem:hcon-round (一轮做什么)
设$1 \le i \le k$，设$\mathcal{G}$是一个$i$-族，满足：对每个$1 \le \ell \le i$，都有$\Delta_\ell(\mathcal{G}) \le D_\ell^{(i)}$；并设$I$在$\mathcal{G}$中独立。设$S_i$、$W_i$和$\mathcal{G}^*$为@alg:hcon-round的输出。

1. $I$在$\mathcal{G}^*$中独立。如果$i = 1$，那么$S_1 = \emptyset$，并且$\mathcal{G}^*$没有成员。
2. 如果 $i \ge 2$，则 $\Delta_\ell(\mathcal{G}^*) \le D_\ell^{(i-1)}$ 对于 $1 \le \ell \le i - 1$。
3. 如果$i \ge 2$，那么
$$ e(\mathcal{G}) \le 2^i\, \frac Nb\, e(\mathcal{G}^*) + \lvert W_i \rvert \, D_1^{(i)} . $$ {#eq:hcon-edge-count}
如果 $i = 1$，那么 $e(\mathcal{G}) \le \lvert W_1 \rvert \, D_1^{(1)}$。
:::

::: proof
*第一部分。* $\mathcal{G}^*$的成员形如$E \setminus \{v\}$，其中$v \in I$且$E$在$\mathcal{G}$中。如果它是$I$的子集，那么$E \subseteq I$，但这是不可能的。如果$i = 1$且问及$v$，那么$\{v\}$是$\mathcal{G}$的成员，所以$v \notin I$。因此不会得到回答“是”。

*第二部分。* 设$1 \le \lvert T \rvert = \ell \le i - 1$。$d_{\mathcal{G}^*}(T)$如何增长？第4步每使用一次，包含$T$的新成员就是满足$T \subseteq E \setminus \{v\}$的集合$E \setminus \{v\}$。因此$E$包含集合$T \cup \{v\}$，它有$\ell + 1$个元素。这样的成员至多有$\Delta_{\ell+1}(\mathcal{G}) \le D_{\ell+1}^{(i)} = \frac12 D_\ell^{(i-1)}$个。当$T$成为满集时，第5步会删除$\mathcal{A}$中所有包含$T$的成员。此后，$\mathcal{G}^*$中不再有包含$T$的新成员。所以在最后一次增长之前，$T$的度数至多为$\frac12 D_\ell^{(i-1)}$，最后至多为$D_\ell^{(i-1)}$。

*第三部分。* 设$i \ge 2$。我们按最终去向给$\mathcal{G}$的成员$E$分类。

（a）$E$被删除，因为它包含步骤3中的顶点$v$和$v \in I$。每一个这样的$E$对应$\mathcal{G}^*$中的一个元素。因此，共有$e(\mathcal{G}^*)$个这样的元素。

*(b)* $E$被删除，因为它包含$v$，并且$v \notin I$。这样的集合至多有$\lvert W_i \rvert \, \Delta_1(\mathcal{G}) \le \lvert W_i \rvert \, D_1^{(i)}$个。

*(c)* $E$被删除，因为它包含一个满集。设$M_\ell$为最后成为满集的$\ell$元集合的个数。满集始终保持满集，因为$\mathcal{G}^*$中的度数不会下降。$\mathcal{G}^*$的每个成员有$\binom{i-1}{\ell}$个$\ell$元子集，所以
$$ M_\ell \cdot \tfrac12 D_\ell^{(i-1)} \le \sum_{\lvert T \rvert = \ell} d_{\mathcal{G}^*}(T) = \binom{i-1}{\ell} e(\mathcal{G}^*) . $$
一个$\ell$元的满集$T$至多属于$\mathcal{G}$的$D_\ell^{(i)} = \frac{N}{2b} D_\ell^{(i-1)}$个成员。因此，被删除的成员数至多为
$$ \sum_{\ell=1}^{i-1} M_\ell\, D_\ell^{(i)} \le \sum_{\ell=1}^{i-1} \binom{i-1}{\ell} \frac Nb \, e(\mathcal{G}^*) = (2^{i-1} - 1) \frac Nb \, e(\mathcal{G}^*) . $$

*(d)* $E$最后仍在$\mathcal{A}$中。设$\mathcal{A}'$是这个最后的族。如果它非空，就有$b$个回答“是”。每次顶点$v$在当时族$\mathcal{A}$中度数最大，而$\mathcal{A}$只会变小。所以这$b$个顶点各自至少给出$\mathcal{G}^*$的$\Delta_1(\mathcal{A}')$个成员，因此$e(\mathcal{G}^*) \ge b\, \Delta_1(\mathcal{A}')$。$\mathcal{A}'$中的度数之和为$i\, e(\mathcal{A}') \le N \Delta_1(\mathcal{A}')$。所以
$$ e(\mathcal{A}') \le \frac{N}{i\, b} \, e(\mathcal{G}^*) . $$

我们把四个数相加，并在（a）中使用$1 \le N/b$。$\frac Nb e(\mathcal{G}^*)$的系数至多为$1 + (2^{i-1} - 1) + \frac1i \le 2^i$。这就是@eq:hcon-edge-count。

现在令$i = 1$。第5步中没有集合$T$，也没有回答“是”，这一轮以空族$\mathcal{A}$结束。所以只有(b)会出现。
:::

不等式@eq:hcon-edge-count是证明的核心。它说明，一轮成功有两种方式。要么$\mathcal{G}^*$包含许多成员，至少占$\frac bN e(\mathcal{G})$的固定比例。要么该轮排除了许多顶点。

## 整条运行路径

求集合$I$的完整算法如下。从$\mathcal{G}_k = \mathcal{H}$开始。对$i = k, k-1, \dots, 1$，用$\mathcal{G}_i$和$I$做一轮。若$\lvert W_i \rvert \ge \delta r$，则运行在这轮之后结束。若不然，令$\mathcal{G}_{i-1}$为该轮的族$\mathcal{G}^*$，然后继续。令$S(I)$为运行所有轮次中集合$S_i$的并，令$W(I)$为所有轮次中集合$W_i$的并。

::: proof {of=lem:hcon-container}
设$I$是$\mathcal{H}$的一个独立集。如上所述，有$b \le N$。由@lem:hcon-round的第1、2部分及归纳法可知，集合$I$在每一轮的每个族$\mathcal{G}_i$中都是独立的，且对所有$\ell$有$\Delta_\ell(\mathcal{G}_i) \le D_\ell^{(i)}$。因此该引理对每一轮成立。

*这条运行排除许多顶点。* 我们断言：运行会在某轮结束后结束，且该轮满足$\lvert W_i \rvert \ge \delta r$。对$i = k, \dots, 2$，令$\alpha_k = 1$、$\alpha_{i-1} = 2^{-(i+1)} \alpha_i$。我们要证：若进行了第$i$轮，则
$$ e(\mathcal{G}_i) \ge \alpha_i \Big( \frac bN \Big)^{k-i} e(\mathcal{H}) . $$ {#eq:hcon-many-edges}
这对$i = k$成立。假设它对某个$i$成立。如果$i \ge 2$，则由@eq:hcon-edge-count可知，右边两项中至少有一项不少于$\frac12 e(\mathcal{G}_i)$。

若是第一项，则新族有
$$ e(\mathcal{G}^*) \ge 2^{-(i+1)}\, \frac bN \, e(\mathcal{G}_i) \ge \alpha_{i-1} \Big( \frac bN \Big)^{k - i + 1} e(\mathcal{H}) $$
个成员。因此，若还有下一轮，则@eq:hcon-many-edges对$i - 1$成立。

若是第二项，或若$i = 1$，则$\lvert W_i \rvert \ge \frac12 e(\mathcal{G}_i)/D_1^{(i)}$。我们代入@eq:hcon-many-edges和$D_1^{(i)} = 2^{k-i} (b/N)^{k-i} e(\mathcal{H})/r$。$b/N$的幂相互抵消，于是
$$ \lvert W_i \rvert \ge \alpha_i\, 2^{-(k-i+1)}\, r . $$
现取$\alpha_i = 2^{-c}$，其中$c = \sum_{j=i+1}^{k} (j+1)$。于是右边是$2^{-c'} r$，其中$c' = c + k - i + 1$；而$c'$在$i = 1$时最大。因此
$$ c' = \sum_{j=2}^{k} (j+1) + k = \frac{k^2 + 5k - 4}{2} \le k(k+1) , $$
因为$2k(k+1) - (k^2 + 5k - 4) = k^2 - 3k + 4 > 0$。所以$\lvert W_i \rvert \ge \delta r$，运行在此结束。在第$i = 1$轮中这种情况总会出现。这就证明了断言。

*性质1。* 只有$I$的成员会被放入集合$S_i$中。第$k, \dots, 2$轮每轮至多放入$b$个，而第1轮一个也不放。因此$\lvert S(I) \rvert \le (k-1) b$。

*指纹决定运行。* 设$v$是在$I$的运行的某一轮中被询问的顶点。若$v \in I$，则$v \in S(I)$。若$v \notin I$，则$v \notin S(I)$。现设$J$是$\mathcal{H}$的任一独立集，且满足
$$ v \in J \iff v \in S(I) \quad \text{for each vertex } v \text{ that is asked in the run for } I . $$ {#eq:hcon-same-answers}
我们比较$I$和$J$的运行。它们从同一个族开始。只要族$\mathcal{A}$和$\mathcal{G}^*$以及集合$S_i$和$W_i$相同，第3步在两次运行中就选取同一个顶点，再由@eq:hcon-same-answers，回答也相同。所以这一步之后所有集合和族仍相同。一轮结束和运行结束的规则只用到这些集合。因此两次运行相同。特别地，有$S(J) = S(I)$和$W(J) = W(I)$。

*函数$f$。* 设$I$和$J$是独立集，且$S(I) = S(J)$。在$I$的运行中被询问的顶点$v$，在$J$的运行中不一定被询问，所以我们再比较一次这两次运行。只要它们相同，下一个顶点$v$就相同。它在两次运行中都被询问，所以$v \in I$当且仅当$v \in S(I) = S(J)$，而这又当且仅当$v \in J$。因此两次运行相同，且$W(I) = W(J)$。所以
$$ f(S(I)) = V \setminus W(I) $$
是良定义。对于不是指纹的集合$S$，我们规定$f(S) = V$。

*性质2。* 集合$W(I)$只包含$I$之外的顶点。所以$S(I) \subseteq I \subseteq f(S(I))$。由断言得$\lvert W(I) \rvert \ge \delta r$。

*性质3。* 设$S(I) \subseteq I' \subseteq I$，并设$v$在$I$的运行中被询问。若$v \in S(I)$，则$v \in I'$。若$v \notin S(I)$，则$v \notin I$，所以$v \notin I'$。因此@eq:hcon-same-answers对$J = I'$成立，且$S(I') = S(I)$。
:::

本章的程序也实现了这个算法。它在至多8个顶点的随机超图上运行该算法，取$k = 2$和$k = 3$，对每个$b$和可能的最大$r$，并对每个独立集进行检验。@lem:hcon-round和@lem:hcon-container的所有断言在这527种情形中都成立。

::: remark rem:hcon-order
一个顶点可以被多次询问。这没有害处，因为它的回答是一致的。位于$f(S)$外的顶点曾被询问，且不在$I$中。但位于$f(S)$中的顶点也可能被询问过：这些是$S$中的成员。$f(S)$中其余的成员在整个运行过程中从未被询问过。
:::

::: check chk:hcon-proof
1. 在@ex:hcon-link中，设对1的回答为“否”。还剩哪些三元组？接下来询问哪个顶点？
2. 在证明的哪一步使用了全集的规则？若没有它会怎样？
3. 当$k = 2$时，共有几轮？第二轮做了什么？
:::
