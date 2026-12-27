---
title: 再看凯莱公式
---

D1 用普鲁弗编码这一双射证明了$[n]$上有$n^{n-2}$棵树。第八章从集合构造出发，得到了有根树的方程$T = x \, e^T$，但其中的树数取自 D1。本节用拉格朗日公式和循环引理，计算树、给定根的森林和给定度数的树，不借助到$[n]^{n-2}$的双射。

## 有根标记树与森林

$[n]$上的**有根标号树**是顶点集为$[n]$、且有一个顶点被标为根的树。由@thm:lbl-tree-equation，它们的指数生成函数$T(x) = \sum_n t_n x^n/n!$满足$T = x \, e^T$，所以$\phi(w) = e^w$。第八章中该方程的证明只用了集合构造。

::: theorem thm:lgi-rooted-labelled (有根标记树) {lean="none: rests on Lagrange inversion"}
对$n \ge 1$，$[n]$上有$n^{n-1}$棵有根标号树。
:::

::: proof
由@thm:lgi-lagrange-inversion与$\phi(w) = e^w$，
$$ \frac{t_n}{n!} = [x^n] \, T = \frac{1}{n} [w^{n-1}] \, e^{nw} = \frac{1}{n} \cdot \frac{n^{n-1}}{(n - 1)!} = \frac{n^{n-1}}{n!} . $$
:::

::: theorem thm:lgi-cayley (Cayley 公式) {lean="none: Mathlib has no Cayley formula; rests on the rooted count"}
对$n \ge 1$，$[n]$上有$n^{n-2}$棵树。
:::

::: proof
每棵$[n]$有$n$种选择作为根，每种选择对应一棵不同的有根树。因此树的总数是$n^{n-1}/n = n^{n-2}$。
:::

$[n]$上的有根森林是由若干有根标号树组成的集合，这些树的顶点集划分了$[n]$。它的根就是各棵树的根。

::: theorem thm:lgi-forests (具有给定根的森林) {lean="none: rests on Lagrange inversion"}
设$1 \le k \le n$。$[n]$上有$k$棵树的有根森林的个数是$\binom{n}{k} \, k \, n^{n-k-1}$。$[n]$上以$1, 2, \dots, k$为根的有根森林的个数是$k \, n^{n-k-1}$。
:::

::: proof
有$k$棵树的森林是$k$棵有根树的集合，所以由第八章的集合构造，取恰好$k$项，得到森林的级数$T^k/k!$。由@thm:lgi-lagrange-powers，
$$ n! \, [x^n] \frac{T^k}{k!} = \frac{n!}{k!} \cdot \frac{k}{n} [w^{n-k}] \, e^{nw} = \frac{n!}{k!} \cdot \frac{k}{n} \cdot \frac{n^{n-k}}{(n - k)!} = \binom{n}{k} \, k \, n^{n-k-1} . $$
$[n]$的一个置换若把一个$k$根集合映到另一个集合，就把前者对应的森林映到后者对应的森林。所以$\binom{n}{k}$个根集合中，每个对应的森林数都相同，为$k \, n^{n-k-1}$。
:::

对$k = 1$，以 1 为根的森林就是$[n]$上的树，该定理再次给出凯莱公式。对$k = n$，它给出由$n$个单顶点构成的唯一森林。@fig:lgi-forests展示了$n = 4$和$k = 2$的情形。对$k$求第一项计数的和，得到$(n + 1)^{n-1}$，这正是第八章中的有根森林数。

::: figure fig:lgi-forests {fig=d2-lgi-forests width=1.0}
$\{1, 2, 3, 4\}$上以 1 和 2 为根的$2 \cdot 4^{1} = 8$个有根森林，画成方块。第一行的四个森林中，3 和 4 都是根的孩子。第二行中，其中一个挂在另一个下面。每个森林都为每个非根顶点指定一个父节点，而$3 \cdot 3 - 1 = 8$种父节点选择不会形成环。
:::

## 具有给定度数的树

树中一个顶点的度数就是它的邻点个数。$[n]$上的树有$n - 1$条边，所以度数$d_1, \dots, d_n$之和是$2n - 2$，且对$n \ge 2$，每个$d_i \ge 1$。

::: theorem thm:lgi-labelled-degrees (具有给定度数的树) {lean="none: needs Prüfer codes, long"}
设$n \ge 2$，再设$d_1, \dots, d_n \ge 1$是整数，其和为$2n - 2$。在每个$i$，顶点$i$的度数为$d_i$的$[n]$上的树的棵数为
$$ \frac{(n - 2)!}{(d_1 - 1)! \, (d_2 - 1)! \cdots (d_n - 1)!} = \binom{n - 2}{d_1 - 1, \dots, d_n - 1} . $$ {#eq:lgi-labelled-degrees}
:::

::: proof
以$n$为根，对$i < n$令$k = d_n$，$c_i = d_i - 1$。在这棵有根树中，对$i < n$，顶点有$c_i$个孩子；顶点$n$有$k$个孩子。移除$n$。剩下的就是$[n - 1]$上有$k$棵树的有根森林，其中对每个$i$，它有$c_i$个孩子。反过来，这样的森林加上新顶点$n$，并把它与$k$个根相连，就得到度数为$d_i$的树。所以我们只需数这些森林。

给每个顶点的孩子排序，也给$k$棵树排序。每个森林给出$k! \, c_1! \cdots c_{n-1}!$个平面树序列，每个序列有$k$棵树，树的节点分别带有标签$1, \dots, n - 1$。这样的标号平面森林由它按前序遍历得到的标签列表$\sigma$唯一确定，因为由@prop:lgi-lukasiewicz，词$c_{\sigma_1} \cdots c_{\sigma_{n-1}}$就确定了形状。列表$\sigma$恰好是某个森林的前序，当且仅当这个对应词是森林词。

字母$c_i - 1$之和为$(n - 1 - k) - (n - 1) = -k$。所以由@prop:lgi-lukasiewicz，对$(n - 1)!$个列表$\sigma$中的每一个，它的$n - 1$个旋转中恰有$k$个是森林的前序。一个列表的不同旋转彼此不同，所以@thm:lgi-plane-trees-degrees的证明中对数对的计数给出$k \, (n - 1)!/(n - 1) = k \, (n - 2)!$个前序。除以$k! \, c_1! \cdots c_{n-1}!$，再用$(k - 1)! = (d_n - 1)!$。
:::

这个公式就是 D1 中的多项式系数，所以具有给定度数的树的棵数，等于由$d_i - 1$个字母$i$组成的词的个数。这样的词就是树的普鲁弗编码，正如 D1 中的@exr:tree-degree-sequence所示。对所有度数求和，多项式定理给出
$$ \sum_{T} x_1^{\deg 1} \cdots x_n^{\deg n} = x_1 x_2 \cdots x_n \, (x_1 + \dots + x_n)^{n-2} , $$
其中$T$取遍$[n]$上的树，而$x_i = 1$再次给出$n^{n-2}$。Go 函数`LabelledDegrees`计算@eq:lgi-labelled-degrees。它的测试解码$n \le 7$在`examples/D1/pruefer`上的全部$n^{n-2}$个普鲁弗编码，统计每种度数序列的树数，并与公式比较。

```go file=examples/D2/lagrange/lagrange.go region=degrees
a := new(big.Int).MulRange(1, int64(n-2)) // (n-2)!
for _, x := range d {
    a.Quo(a, new(big.Int).MulRange(1, int64(x-1)))
}
```

::: check chk:lgi-cayley
1. $[5]$上有多少棵有根标号树？有多少棵树？
2. $[5]$上有多少个以 1 和 2 为根的有根森林？有多少个恰好有两棵树？
3. $[6]$上有多少棵度数为$3, 3, 1, 1, 1, 1$的树？
:::
