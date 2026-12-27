---
title: 排列
---

正方形的每一个对称操作都会将四个顶点移动到四个位置之间，因此它对应于数字1到4的一种重新排列。集合的重新排列在没有具体图形的情况下也成立。它们构成对称群。置换群是最早被研究的群，出现在方程理论中。

## 一个集合的对称群

::: definition def:grp-symmetric-group (对称群)
设$X$是一个集合。**对称群**$S_X$是所有双射$X \to X$组成的集合，运算为复合。它的元素是$X$的[排列]{.idx}。当$X = \{1, 2, \dots, n\}$时，我们记作$S_n$。
:::

这是一个群。两个双射的复合仍是双射（@cor:fun-comp-bijective），复合满足结合律（@prop:fun-comp-assoc）。$X$上的恒等映射是该群的单位元。每个双射都有逆函数，逆函数也是双射（@thm:bijective-iff-inverse）。和对称一样，乘积$\sigma\tau$就是$\sigma \circ \tau$：先做$\tau$，再做$\sigma$。

::: proposition prop:grp-symmetric-order ($S_n$的阶)
群$S_n$有$n!$个元素。
:::

::: proof
$\{1, \dots, n\}$的一个排列$\sigma$由一列互不相同的数$\sigma(1), \sigma(2), \dots, \sigma(n)$确定。对$\sigma(1)$有$n$种选择；然后对$\sigma(2)$有$n - 1$种选择，因为它必须不同于$\sigma(1)$；依此类推，直到对$\sigma(n)$只有$1$种选择。因此共有$n(n - 1) \cdots 1 = n!$个排列。
:::

阶增长得很快：$|S_3| = 6$，$|S_4| = 24$，$|S_5| = 120$，$|S_{10}| = 3\,628\,800$。

## 两行表示法与乘积

我们用一个排列$\sigma$来写集合$\{1, \dots, n\}$的一个排列：把数字$1, \dots, n$写在上排，把它们的像写在下面：
$$ \sigma = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 \\ 3 & 4 & 5 & 2 & 1 \end{pmatrix} $$
把$1$送到$3$，把$2$送到$4$，把$3$送到$5$，把$4$送到$2$，把$5$送到$1$。这就是[两行表示法]{.idx}。@fig:grp-permutation-arrows的左图把$\sigma$画成从上行指向下行的箭头。逆映射$\sigma^{-1}$把箭头反过来：交换上下两行，再按新的上行对各列排序。

相乘时，从右往左依次作用每个因子上。设
$$ \tau = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 \\ 2 & 1 & 3 & 5 & 4 \end{pmatrix} . $$
那么$\sigma\tau$把$1$送到$\sigma(\tau(1)) = \sigma(2) = 4$，同样地，$2 \mapsto 3$$3 \mapsto 5$$4 \mapsto 1$$5 \mapsto 2$。另一个乘积$\tau\sigma$把$1$送到$\tau(3) = 3$。所以$\sigma\tau \neq \tau\sigma$。

## 初识循环

从一个数开始，沿着$\sigma$：$1 \mapsto 3 \mapsto 5 \mapsto 1$的箭头走。这条路径最终回到起点，因为$X$是有限的，且$\sigma$是一一对应的。数字$2$和$4$构成第二个循环，即$2 \mapsto 4 \mapsto 2$。我们写
$$ \sigma = (1\ 3\ 5)(2\ 4) . $$
符号$(a_1\ a_2\ \dots\ a_k)$由互不相同的$a_i$组成，表示[循环]{.idx}：它把$a_1$送到$a_2$，把$a_2$送到$a_3$，依此类推，把$a_k$送回$a_1$，并保持其他所有数不变。它的长度是$k$。长度为2的循环称为[对换]{.idx}。@fig:grp-permutation-arrows的右图画出了$\sigma$的两个循环。

::: figure fig:grp-permutation-arrows {fig=a3-grp-permutation-arrows width=0.95}
排列$\sigma$，底行是$3\ 4\ 5\ 2\ 1$。左图：从每个数字指向它的像的箭头。右图：同样的箭头按环整理成循环$(1\ 3\ 5)$和$(2\ 4)$。
:::

同样的走法适用于有限集合的每个排列。从最小的数开始，沿箭头走回起点，写出一个循环。然后从尚未用到的最小的数重新开始。这样找到的循环是[互不相交]{.idx}的：没有数同属于其中两个。不动点是长度为1的循环，我们省略不写。因此，有限集合的每个排列都是互不相交循环的乘积。第6章证明这个乘积在循环的次序意义下是唯一的，以及互不相交的循环可交换。

循环可以从它的任意一个数开始写：$(1\ 3\ 5) = (3\ 5\ 1) = (5\ 1\ 3)$。互不相交的循环也可以从右往左相乘。例如，在$S_3$中，
$$ (1\ 2)(2\ 3) = (1\ 2\ 3), \qquad (2\ 3)(1\ 2) = (1\ 3\ 2) . $$
在第一个乘积中，$1$先被$(2\ 3)$固定，再被$(1\ 2)$送到$2$；$2$送到$3$后不动；$3$送到$2$后再送到$1$。两个乘积不同，所以$S_3$不是交换群。对任意$n \geq 3$，$S_n$也不是交换群，因为它含有同样的两个对换。

::: pitfall pit:grp-left-to-right
有些书和程序从左往右乘排列：在它们那里，$\sigma\tau$表示先做$\sigma$，再做$\tau$。计算机代数系统GAP就是这样。要把这种顺序写的乘积$\sigma_1 \sigma_2 \cdots \sigma_k$换换成我们的顺序，只需反转因子：它是我们的$\sigma_k \cdots \sigma_2 \sigma_1$。单个排列的循环表示在两种顺序下相同。逆元和元素的阶（@sec:grp-order）也不会改变。
:::

## 程序中的排列

包`examples/A3/perm`把点$0, 1, \dots, n - 1$的排列存为切片`p`，其中`p[i]`是`i`的像。它的方法以点$1, \dots, n$打印和读入循环记法，与书中一致。乘积遵循从右往左的规则：

```go file=examples/A3/perm/perm.go region=compose
r := make(Perm, len(p))
for i := range q {
    r[i] = p[q[i]] // i goes to q[i], and then to p[q[i]]
}
```

例如，`perm.MustParse("(1 2)(2 3)", 3).String()`返回`(1 2 3)`。该包还提供逆、循环分解、阶（下一节中的@alg:grp-order）以及A1的符号（@def:permutation-sign）。

## 对称作为排列

正$n$边形的对称$g$置换它的顶点，并且由@thm:grp-dihedral-elements可知，它被这个置换固定。所以我们可以把$D_n$看作$S_n$中$2n$个排列组成的集合。按@fig:grp-opening中的编号，正方形的对称得到
$$ r = (1\ 2\ 3\ 4), \qquad s = (2\ 4), \qquad rs = (1\ 2)(3\ 4), \qquad r^2 = (1\ 3)(2\ 4) . $$
对于三角形，顶点的全部$3! = 6$个排列都是对称，所以$D_3$和$S_3$是同一个群，只是元素的名称不同。对于正方形，顶点的$24$个排列中只有$8$个是对称。排列$(1\ 2)$不是对称：它会交换两个相邻顶点而保持另外两个顶点不动，这样顶点1和3就会变成相邻。

## 几个排列组成的群

两个排列$r = (1\ 2\ 3\ 4)$和$s = (2\ 4)$以乘积的形式给出正方形的全部八个对称：$e$，$r$，$r^2$，$r^3$，$s$，$rs$，$r^2 s$，$r^3 s$。程序可以在不预先知道答案的情况下，找出若干给定排列的所有乘积。它从$e$开始，把已经找到的每个元素分别与每个给定的排列相乘，直到不再产生新的乘积。

::: algorithm alg:grp-closure (某些排列的所有乘积)
1. 把$e$放进列表$L$
2. 当$L$中还有元素$x$未被处理时
3. | 对每个给定的排列$g$，计算$gx$，若它不在$L$中，就把它加到$L$的末尾
4. | 标记 $x$ 为已处理
5. 返回$L$
:::

```go file=examples/A3/cayley/cayley.go region=closure
for next := 0; next < len(g.Elems); next++ {
    x := g.Elems[next]
    for _, s := range gens {
        y := mul(s, x) // first x, then s
        if _, ok := g.Index[key(y)]; !ok {
            g.add(y)
        }
    }
}
```

列表$L$以所有给定置换的乘积结束。由构造可知，$L$的每个元素都是这样的乘积。反之，由对$k$的归纳可知，乘积$g_1 g_2 \cdots g_k$属于$L$，因为$g_2 \cdots g_k$属于$L$，且已处理。逆元自然得到：由@prop:grp-finite-order可知，置换$g$有某个阶$m$，因此$g^{-1} = g^{m-1}$是若干个$g$的乘积。包`cayley`用索引存储元素，因此它也能写出凯莱表，并统计每个阶的元素个数。@exr:grp-closure-compute使用了它。

## 置换矩阵

对$S_n$中的$\sigma$，设$M_\sigma$是$n \times n$矩阵，满足：对每个标准基向量$\mathbf{e}_j$，有$M_\sigma \mathbf{e}_j = \mathbf{e}_{\sigma(j)}$。它的列是$I_n$的列经过重新排列得到的，因此它的行也是$I_n$的行经过重新排列得到的：它是A1（@def:permutation-matrix）中的置换矩阵。例如，对于$S_3$中的$\sigma = (1\ 2\ 3)$，
$$ M_\sigma = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix} . $$
乘积对应置换的乘积：
$$ M_\sigma M_\tau \mathbf{e}_j = M_\sigma \mathbf{e}_{\tau(j)} = \mathbf{e}_{\sigma(\tau(j))} = M_{\sigma\tau} \mathbf{e}_j , $$
所以$M_\sigma M_\tau = M_{\sigma\tau}$。不同的置换给出不同的矩阵。因此，对每个域$F$，这$n!$个置换矩阵在$\mathrm{GL}_n(F)$中构成$S_n$的一个副本。A1发现$\det M_\sigma$是$\sigma$的符号；第三章将其理解为群之间的映射。

::: pitfall pit:grp-row-convention
A1按行描述置换矩阵：矩阵的第$i$行是$I_n$的第$\sigma(i)$行。按照我们的规则，该矩阵是$M_{\sigma^{-1}}$，而不是$M_\sigma$。两种规则给出同一组矩阵。只有按列的规则，才能使置换的乘积与矩阵的乘积顺序相同。
:::

::: check chk:grp-permutations
1. 计算$(1\ 2\ 3)(3\ 4)$在$S_4$中的值，并把它写成不相交循环的乘积。
2. 用循环记号写出$(1\ 3\ 5)(2\ 4)$的逆元。
3. 在一个从左到右相乘的程序中，按此顺序打印$(1\ 2)$和$(2\ 3)$的乘积。这是哪个置换？
:::
