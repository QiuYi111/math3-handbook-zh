---
title: 平面树
---

@sec:lgi-equations的系数$t_3 = \phi_0 \phi_1^2 + \phi_0^2 \phi_2$，对每棵有三个节点的平面树各对应一个乘积。本节证明：对所有$n$，这个结论都成立；并用第一章的循环引理，数出具有给定子女数的平面树。由此可由多项式定理得到拉格朗日公式。这是Raney的证明，也解释了因子$1/n$：在$n$个词的循环移位中，恰好有一个是树。

## Łukasiewicz词

平面树为每个节点的孩子规定顺序。它的[先序遍历]{.idx}先列出根，再从从左到右依次列出各孩子的子树，每棵子树也按先序遍历。

::: definition def:lgi-lukasiewicz-word (Łukasiewicz词)
平面树的**Łukasiewicz词**，是按先序遍历写下的各节点子女数所组成的序列。由若干平面树组成的序列（即平面森林）的Łukasiewicz词，是其中各棵树依次写出的词连接而成。
:::

::: lean def:lgi-lukasiewicz-word
:::

有$n$个节点的树有$n - 1$条边，每条边把一个节点连到它的父节点。所以它的词中各项之和为$n - 1$。@fig:lgi-lukasiewicz画出一棵有九个节点的树，其词为$3\,0\,2\,0\,1\,0\,1\,1\,0$。从左往右读这个词，并记下读完前$j$个字母后，还有$p_j$棵子树没有读。开始时$p_0 = 1$，即整棵树。读到一个字母$c$时，就读了一个节点，并由此展开它的$c$棵子树，所以$p_j = p_{j-1} + c_j - 1$。

::: figure fig:lgi-lukasiewicz {fig=d2-lgi-lukasiewicz width=1.0}
一棵有九个节点的平面树（节点按先序遍历编号）及其Łukasiewicz词$3\,0\,2\,0\,1\,0\,1\,1\,0$。右边是尚未读取的子树数$p_j$的变化路径，从$p_0 = 1$到$p_9 = 0$。节点及其对应步骤的颜色表示它的子女数；这个路径在最后一步之前高度都不小于1。
:::

::: proposition prop:lgi-lukasiewicz (森林的词) {lean="none: part 2 is the cycle lemma, long"}
设$c_1, \dots, c_N$为整数，且$c_i \ge 0$；设$k \ge 1$，并设$p_j = k + (c_1 - 1) + \dots + (c_j - 1)$。

1. 词$c_1 \cdots c_N$恰好是$k$棵平面树组成的序列的Łukasiewicz词，当且仅当$p_j > 0$对$j < N$成立，且$p_N = 0$。此时这组树是唯一的。
2. 若$(c_1 - 1) + \dots + (c_N - 1) = -k$，则在$c_1 \cdots c_N$的$N$个循环移位中，恰好有$k$个是$k$棵平面树组成的序列的词。
:::

::: proof
1. 按先序遍历森林，并维护一个空位列表，记录可以放树的位置；开始时有$k$个空位，即$k$个根的放法。一个有$c_i$个子女的节点填上第一个空位，并在列表最前面放上它的子女的$c_i$个空位。所以处理完前$j$个节点后，列表的长度是$p_j$。只要还有节点未处理，这个长度就大于0；最后它为0。反过来，给定满足这个性质的词，按同样的步骤进行：因为$p_j > 0$对$j < N$成立，所以总有空位可填；而且最后不会剩下空位。每一步都是被迫的，所以恰好有一个森林以这个词为词。

2. 把循环引理@thm:invol-cycle-lemma用于反转后的词，取步长$x_j = 1 - c_{N + 1 - j}$。每一步至多为1，各步之和为$k$。部分和$s_j = x_1 + \dots + x_j$等于最后$j$个值$1 - c_i$之和，即$p_{N - j}$。所以反转后的词是好的，当且仅当$p_0, \dots, p_{N-1}$都为正，也就是$c_1 \cdots c_N$是森林的词。$c_1 \cdots c_N$的循环移位反转后，正是$x$的循环移位；循环引理给出，$x$恰好有$k$个好的循环移位。
:::

@fig:lgi-cycle-lemma-proof给出七个字母的词（$k = 1$）在第2部分中的情况。

::: figure fig:lgi-cycle-lemma-proof {fig=d2-lgi-cycle-lemma-proof width=1.0}
词$0\,0\,2\,0\,1\,3\,0$的七个循环移位，各字母之和为6。每个循环移位都画成其路径$p_0, \dots, p_7$，从高1到高0。只有彩色的循环移位$2\,0\,1\,3\,0\,0\,0$在最后一步之前一直高于0，在它旁边画出了对应的树。
:::

## 具有给定子女数的树

::: theorem thm:lgi-plane-trees-degrees (具有给定度数的平面树) {lean="none: rests on the cycle lemma"}
设$n_0, n_1, n_2, \dots$为整数$n_i \ge 0$，其中只有有限个非零，且满足$N = \sum_i n_i$和$\sum_i (1 - i) \, n_i = k \ge 1$。具有$k$个平面树，每个树有$n_i$个节点，且每个$i$有$i$个子节点的序列个数是
$$ \frac{k}{N} \binom{N}{n_0, n_1, n_2, \dots} = \frac{k}{N} \cdot \frac{N!}{n_0! \, n_1! \, n_2! \cdots} . $$ {#eq:lgi-degrees}
对于$k = 1$，它计算具有$N$个节点和$n_i$个节点且有$i$个子节点的平面树。
:::

::: proof
设$W$为长度为$n_i$的字词集合，其中每个$i$对应每个$i$。由D1可知，$\lvert W \rvert$是多项式系数。统计满足$(w, r)$、$w \in W$、$0 \le r < N$且$w$旋转$r$后成为森林词的字词对。由@prop:lgi-lukasiewicz知，每个字词恰好有$k$个这样的$r$，因此共有$k \lvert W \rvert$对。每个森林词$g$恰好是某个字词旋转$r$的结果，即$g$旋转$N - r$所得，对应$N$个$r$的取值。因此共有$k \lvert W \rvert / N$个森林词，由@prop:lgi-lukasiewicz可知，也有同样数量的森林。
:::

@fig:lgi-degrees展示的是字母为$2, 1, 0, 0$的词的情形。共有$4!/(1! \, 1! \, 2!) = 12$个词，分成三类循环移位，每类四个；每类中有一棵树。

::: figure fig:lgi-degrees {fig=d2-lgi-degrees width=1.0}
字母为$2, 1, 0, 0$的12个词，排成三行，每行四个循环移位。每行中，彩色的词是一棵树的Łukasiewicz词，树画在右边。所以有$\frac{1}{4} \cdot 12 = 3$棵平面树，其中有一个节点有两个子女，一个节点有一个子女，还有两个叶子。
:::

## 树状证明

::: proof
我们重新证明@thm:lgi-lagrange-powers。对一棵平面树$t$，赋以权重$\omega(t) = \prod_v \phi_{c(v)}$，其中$v$取遍$t$的节点，而$c(v)$是节点$v$的子女数。有$n$个节点的平面树只有有限多棵，所以
$$ S(x) = \sum_t \omega(t) \, x^{\lvert t \rvert} $$
是一个形式幂级数，其中$\lvert t \rvert$是树的节点数。一棵树由一个根、根的两个子女$c$以及由$c$棵树组成的序列构成，其权重为$\phi_c$乘以这$c$棵树的权重之积（按序列次序）。所以$S = x \sum_c \phi_c S^c = x \, \phi(S)$，再由@thm:lgi-unique-solution得$S = T$。

现在，$T^k$是$\omega(t_1) \cdots \omega(t_k) \, x^{\lvert t_1 \rvert + \dots + \lvert t_k \rvert}$在$k$棵平面树的所有序列上的和。把有$n$个节点的森林，按有$i$个子女的节点数$n_i$分组。这些数满足$\sum n_i = n$和$\sum i \, n_i = n - k$，且该组中每个森林的权重都是$\prod_i \phi_i^{n_i}$。由@thm:lgi-plane-trees-degrees，
$$ [x^n] \, T^k = \sum_{(n_i)} \frac{k}{n} \binom{n}{n_0, n_1, \dots} \prod_i \phi_i^{n_i} . $$
另一方面，$\phi(w)^n$是$n$个因子的乘积。$[w^{n-k}] \, \phi(w)^n$中的一个项，是在这$n_i$个因子中分别选出项$\phi_i w^i$，使$\sum n_i = n$且$\sum i \, n_i = n - k$。由D1（@thm:sel-multinomial-theorem）的多项式定理，$[w^{n-k}] \, \phi(w)^n$就是去掉因子$k/n$后的同一个和。
:::

这个证明对任意数$\phi_i$都成立，对不定元也成立。所以@eq:lgi-powers是关于$\phi_0, \phi_1, \dots$的多项式恒等式；两个证明都表明，它的系数都是非负整数除以$n$。

## Fuss–Catalan 数

对$m \ge 1$，m叉树是指每个节点有0个或$m$个子女的平面树。有$m$个子女的节点叫内部节点，其余的叫叶子。情形$m = 2$对应每个节点有0个或2个子女的树，情形$m = 3$对应三叉树。

::: definition def:lgi-fuss-catalan (Fuss–Catalan 数)
对$m \ge 1$和$n \ge 0$，**Fuss-Catalan数**是
$$ C^{(m)}_n = \frac{1}{(m - 1) n + 1} \binom{mn}{n} . $$
:::

::: lean def:lgi-fuss-catalan
:::

当$m = 2$时，这些就是卡特兰数$C_n$；当$m = 3$时，它们是$1, 1, 3, 12, 55, 273, \dots$。

::: theorem thm:lgi-fuss-catalan (数m叉树) {lean="none: rests on the plane tree count"}
有$n$个内部节点的$m$叉树的个数是$C^{(m)}_n$。
:::

::: proof
一棵有$n$个内部节点的$m$叉树有$mn$条边，所以它有$mn + 1$个节点，其中$(m - 1) n + 1$个是叶子。由@thm:lgi-plane-trees-degrees，取$n_m = n$和$n_0 = (m - 1) n + 1$，树的个数是
$$ \frac{1}{mn + 1} \cdot \frac{(mn + 1)!}{n! \, \bigl((m - 1) n + 1\bigr)!} = \frac{(mn)!}{n! \, \bigl((m - 1) n + 1\bigr)!} = \frac{1}{(m - 1) n + 1} \binom{mn}{n} . $$
:::

把拉格朗日公式用于这个级数，得到同样的计数。按内部节点数对$m$叉树计数。一棵树要么是一个叶子，要么是一个根带$m$棵子树，所以它的级数满足$B = 1 + x B^m$。级数$T = B - 1$满足$T = x \, (1 + T)^m$，再由@eq:lgi-lagrange得
$$ [x^n] \, T = \frac{1}{n} [w^{n-1}] \, (1 + w)^{mn} = \frac{1}{n} \binom{mn}{n - 1} = C^{(m)}_n . $$
@fig:lgi-fuss-catalan画出三个内部节点的12棵三叉树。

::: figure fig:lgi-fuss-catalan {fig=d2-lgi-fuss-catalan width=1.0}
三个内部节点的$C^{(3)}_3 = 12$棵三叉树。内部节点涂实，每棵树的7个叶子留空。这些树按根的子树中另两个内部节点的位置分组。前三组中，这两个内部节点都在左、中或右子树里；最后一组中，它们分别在两棵不同的子树里。每组用不同的颜色。
:::

## 均匀随机的平面树

@prop:lgi-lukasiewicz还给出随机画出一棵$n$个节点的平面树的方法，使所有$C_{n-1}$棵树出现的可能性相同。满足$c_1 \cdots c_n$中$c_i \ge 0$，且$n - 1$的词，就是$n - 1$个星号和$n - 1$条竖线的排列。这里$c_1$是第一条竖线前的星数，$c_i$是第$(i-1)$条与第$i$条竖线之间的星数，$c_n$是最后一条竖线后的星数。这样的词共有$\binom{2n-2}{n-1}$个，且它们的循环移位都仍是同类词。因为和$n - 1$与长度$n$互素，一个词的$n$个循环移位互不相同。所以每类循环移位有$n$个词，且恰有一棵树；于是均匀地取一个词，就得到均匀的树。

::: algorithm alg:lgi-random-tree (均匀随机的平面树)
1. 输入：节点数$n \ge 1$
2. 从$2n - 2$个位置中均匀随机地选出$n - 1$个放星号，其余位置放竖线
3. 将$c_i \leftarrow$赋为第$(i-1)$条与第$i$条竖线之间的星数，对$i = 1, \dots, n$；其中第0条竖线是开头，第$n$条竖线是末尾
4. 计算$x_j \leftarrow 1 - c_{n + 1 - j}$，对$j = 1, \dots, n$
5. 用@alg:invol-cycle-lemma计算$r \leftarrow$为$x$的好循环移位。
6. 把$x$循环移位$r$，再反转，返回各字母为$1 - x_j$的词
:::

该算法使用$O(n)$次随机选择和$O(n)$个后续步骤。Go 函数`RandomPlaneTree`用来自`examples/D2/involution`的`GoodShifts`来执行该算法。它的测试抽取$200{,}000$棵五节点树，并检查这 14 棵树的频率是否都在$1/14$的$0.004$范围之内。

```go file=examples/D2/lagrange/lagrange.go region=random-tree
star := make([]bool, 2*n-2)
for _, p := range r.Perm(2*n - 2)[:n-1] {
    star[p] = true
}
d := make([]int, n)
i := 0
for _, s := range star {
    if s {
        d[i]++
    } else {
        i++
    }
}
x := make([]int, n) // the steps 1 - d, read backwards
for j := range x {
    x[j] = 1 - d[n-1-j]
}
g := involution.GoodShifts(x)[0] // exactly one good rotation, as the sum is 1
w := make([]int, n)
for j := range w { // rotate x by g, then read it backwards again
    w[n-1-j] = 1 - x[(g+j)%n]
}
```

::: check chk:lgi-plane-trees
1. 写出这棵平面树的 Łukasiewicz 词：它的根有两个孩子，第一个是叶子，第二个有三个叶子作为孩子。
2. $0\,1\,0\,0\,3$的哪个旋转是树词？
3. 有多少棵平面树有 7 个节点，其中一棵有三个孩子，一棵有两个孩子，一棵有一个孩子，其余都是叶节点？
:::
