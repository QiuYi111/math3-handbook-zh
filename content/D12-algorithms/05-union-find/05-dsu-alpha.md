---
title: 界 O(m α(n))
---

本节证明塔尔扬1975年的定理：用按秩合并和路径压缩时，$m$次操作的代价为$O(m \, \alpha(n))$[@tarjan1975]。证明沿用第1章的势能法（@def:amz-potential，@thm:amz-potential-method），写法依[@cormen2022，第19.4节]。它给每个节点一个势能，以阿克曼函数为尺度，衡量其父节点的秩比它自己的秩高出多少。

分析时，把每次并操作拆成两次查找和一次链接，链接就是让一个根成为另一个根的子节点。于是操作分为 MakeSet、Find 和 Link。MakeSet 操作的次数$n$事先就已固定，所以$\alpha(n)$在整个操作序列中是一个常数。记$\alpha$为$\alpha(n)$，并记$\mathrm{rank}(p(x))$为$x$的父节点的秩。

## 水平与迭代

::: definition def:dsu-level (水平与迭代)
设$x$是一个非根节点，且满足$\mathrm{rank}(x) \geq 1$。它的层级和迭代次数定义为
$$ \mathrm{level}(x) = \max \{ k : A_k(\mathrm{rank}(x)) \le \mathrm{rank}(p(x)) \} , $$
$$ \mathrm{iter}(x) = \max \{ i : A_{\mathrm{level}(x)}^{(i)}(\mathrm{rank}(x)) \le \mathrm{rank}(p(x)) \} . $$
:::

::: lean def:dsu-level
:::

层级是满足以下条件的最大$k$：从$x$的秩出发，走一步$A_k$后，结果仍不超过父节点的秩。迭代次数则统计在该层级下，$A_k$可以连续走多少步而仍不超过父节点的秩。@fig:dsu-level给出了一个例子。

::: figure fig:dsu-level {fig=d12-dsu-level width=0.9}
在一条表示秩的数轴上，节点$x$的秩为2，它的父节点的秩为20。$A_0(2) = 3$和$A_1(2) = 5$都不超过20，但$A_2(2) = 23$超过了，所以$x$的层级为1。走两步$A_1$得到5和11，第三步得到23，所以$x$的迭代次数为2。取$\alpha = 4$时，$x$的势能为$(4 - 1) \cdot 2 - 2 = 4$。
:::

两个最大值都存在，且它们位于固定的范围内。设 $r = \mathrm{rank}(x) \ge 1$ 和 $R = \mathrm{rank}(p(x))$。

- $0 \le \mathrm{level}(x) < \alpha$。由@prop:dsu-rank-properties，$R \geq r + 1 = A_0(r)$，所以$k = 0$属于该集合。由@def:dsu-inverse-ackermann和@prop:dsu-ackermann-values，$A_{\alpha}(r) \geq A_{\alpha}(1) \geq n > R$，因为每个秩都小于$n$。由于$A_k(r)$随$k$增大，没有任何$k \geq \alpha$属于该集合。
- $1 \le \mathrm{iter}(x) \le r$。设$\ell = \mathrm{level}(x)$。于是$i = 1$属于该集合，因为$A_{\ell}(r) \le R$。又由$\ell$的取法，$A_{\ell}^{(r+1)}(r) = A_{\ell+1}(r) > R$。各次迭代随$i$增大，所以没有$i \geq r + 1$属于该集合。

## 势能

给每个节点$x$赋予势能
$$ \phi(x) = \begin{cases} \alpha \cdot \mathrm{rank}(x) & \text{if } x \text{ is a root or } \mathrm{rank}(x) = 0, \\ (\alpha - \mathrm{level}(x)) \, \mathrm{rank}(x) - \mathrm{iter}(x) & \text{otherwise,} \end{cases} $$
并令$\Phi$为所有节点$\phi(x)$之和。秩为0的节点满足$\phi(x) = 0$。第二类节点$x$满足$\alpha - \mathrm{level}(x) \geq 1$和$\mathrm{iter}(x) \le \mathrm{rank}(x)$，所以
$$ 0 \le \phi(x) \le \alpha \cdot \mathrm{rank}(x) - 1 . $$
所以$\Phi \geq 0$。开始时没有节点，且$\Phi = 0$，因此$\Phi$是@def:amz-potential意义下的势能。一次操作的成本为：MakeSet 或链接为1，查找为路径上的节点数。

::: lemma lem:dsu-potential-drop (非根的势) {lean="none: the statement uses the potential of a node under path compression, which this library has not stated yet"}
设$x$是一个在链接或查找前后都不是根的节点。那么$\phi(x)$不会变大。如果$\mathrm{rank}(x) \geq 1$，且该操作改变了$\mathrm{level}(x)$或$\mathrm{iter}(x)$，那么$\phi(x)$至少减小1。
:::

::: proof
$x$的秩根据@prop:dsu-rank-properties保持不变。如果它的秩为0，则前后都有$\phi(x) = 0$。设$r = \mathrm{rank}(x) \geq 1$。$x$的父节点的秩不会减小，所以$\mathrm{level}(x)$的定义中的集合只会变大，于是$\mathrm{level}(x)$只会变大。

如果层级不变，那么由同样的论证，$\mathrm{iter}(x)$只会变大。如果层级增大，则$\phi(x)$至少减少1。如果层级至少增大1，那么$(\alpha - \mathrm{level}(x)) \, r$至少减少$r$。迭代次数可以减小，但最多从不超过$r$减到至少1，所以$-\mathrm{iter}(x)$最多增大$r - 1$。因此$\phi(x)$至少减少1。
:::

## 摊销成本

一个操作的摊销成本是其实际成本加上$\Phi$的变化量。MakeSet 操作会添加一个秩为 0 的根节点，因此其摊销成本为 1。

*一次链接。*设根$s$成为根$r$的子节点。势能只可能在$r$、$s$以及$r$的子节点处改变，因为其他节点的秩或其父节点的秩都没有变。$r$的子节点满足@lem:dsu-potential-drop，所以它们的势能不会变大。链接前$\phi(s) = \alpha \cdot \mathrm{rank}(s)$，链接后$\phi(s) \le \alpha \cdot \mathrm{rank}(s)$。$r$的秩最多增大1，所以$\phi(r)$最多增大$\alpha$。因此一次链接的摊销成本最多为$\alpha + 1$。

*一次查找。*设路径为$x_0, x_1, \dots, x_{s-1}$，根为$x_{s-1}$，所以代价为$s$。根节点的势能不变，路径外的节点保持其父节点和势能不变。路径上的节点满足@lem:dsu-potential-drop。我们证明路径上每个节点$x$的势能至少减少1，例外最多有$\alpha + 2$个。例外是：

1. 根 $x_{s-1}$；
2. 节点$x_0$，若其秩为0；
3. 对每个满足$0 \le k < \alpha$的层级$k$，取根节点之下路径上层级为$k$的最后一个节点。

沿路径秩递增，所以只有$x_0$的秩可能为0。取一个不是例外的节点$x$。那么$x$不是根节点，且$\mathrm{rank}(x) \geq 1$；路径上还有一个后续节点$y$也不是根节点，并且具有同一层级$k = \mathrm{level}(x)$。令$i = \mathrm{iter}(x)$。由于$y$是$p(x)$或其祖先，且$A_k$递增，
$$ \mathrm{rank}(p(y)) \geq A_k(\mathrm{rank}(y)) \geq A_k(\mathrm{rank}(p(x))) \geq A_k(A_k^{(i)}(\mathrm{rank}(x))) = A_k^{(i+1)}(\mathrm{rank}(x)) . $$
查找之后，$x$的父节点是根，其秩至少为$\mathrm{rank}(p(y))$。所以要么$\mathrm{iter}(x)$变大并超过层级$k$的$i$，要么$\mathrm{level}(x)$变大。由@lem:dsu-potential-drop，$\phi(x)$至少减少1。

所以当$s > \alpha + 2$发生时，$\Phi$至少下降$s - (\alpha + 2)$，其他情况下不增长。查找操作的摊销成本最多为$s - (s - \alpha - 2) = \alpha + 2$。

::: theorem thm:dsu-alpha (塔尔扬) {lean="none: the proof needs the potential of a non-root, which this library has not stated yet"}
使用按秩合并和路径压缩，执行$m$次操作（MakeSet、Find 和 Union），其中含$n$次 MakeSet。每次 MakeSet 和每次链接计1，每次 Find 计路径上的节点数。那么这些操作的总成本最多为$(3\alpha(n) + 5) \, m$，因而需要$O(m \, \alpha(n))$步。
:::

::: proof
一次并操作是两次查找和至多一次链接，所以它的摊销成本最多为$2(\alpha + 2) + \alpha + 1 = 3\alpha + 5$。一次查找的成本最多为$\alpha + 2$，一次 MakeSet 的成本为1。由@thm:amz-potential-method，实际总成本不超过摊销成本之和，因此最多为$(3\alpha + 5) \, m$。
:::

examples/D12/unionfind 中的测试`TestPotentialProof`在$n = 300$和$n = 2500$的随机序列上，每次操作后对每个节点计算$\phi$。它检查：$\Phi \geq 0$；每次查找的摊销成本最多为$\alpha + 2$；每次链接使$\Phi$增加最多$\alpha$。

对每个$n \le 2^{2048}$，该界限至多是@prop:dsu-alpha-small的常数倍，这个常数不超过17。它在理论上不是常数：@sec:dsu-lower-bounds指出，这种结构都达不到$O(m)$。

::: check chk:dsu-alpha
1. 一个节点的秩为3，其父节点的秩为9。求它的层级、迭代次数及其在$\alpha = 4$中的势能。
2. 为何证明需要层次位于$\alpha$之下？
3. 一条路径有10个节点和$\alpha = 3$。至少有多少个电势降落？
:::
