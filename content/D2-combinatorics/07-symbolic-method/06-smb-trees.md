---
title: 无标号树
---

D1 用凯莱公式 $n^{n-2}$（@thm:cayley-formula）计数了顶点集为 $[n]$ 的树。在那里顶点都有名字；形状相同但名字不同的两棵树算作两棵。本节计数的是形状。一个顶点的子节点没有顺序，所以一棵树就是一个根加上一个树的多重集，由@sec:smb-multiset中的多重集构造给出计数。

## 同构意义下的有根树

如果两个顶点集之间存在一个双射，把根映到根，把边映到边，就称这两棵有根树同构。**无标号有根树**是一类互相同构的有根树，也就是顶点不带名字的有根树。大小是顶点个数。@fig:smb-rooted-trees 展示了 5 个顶点的 9 棵无标号有根树。

::: figure fig:smb-rooted-trees {fig=d2-smb-rooted-trees width=1.0}
5 个顶点的 9 棵无标号有根树，根画在顶部。删去根，剩下一个 4 个顶点的森林，它是较小树的多重集。根的子树按顶点数 1 到 4 着色。
:::

设$\mathcal{H}$为无标号有根树的类，大小为 $n$ 的树有 $h_n$ 棵。删去一棵树的根。根的子节点下面的子树都是有根树，它们所属的类构成一个多重集。两棵有根树同构，当且仅当这两个多重集相等。事实上，同构把一棵树的根的子节点映到另一棵树的根的子节点，并把每棵子树映到一棵同构的子树。反过来，把对应的子树之间的同构两两配起来，就得到两棵树之间的同构。所以
$$ \mathcal{H} \cong \mathcal{Z} \times \operatorname{MSET}(\mathcal{H}) . $$ {#eq:smb-rooted-class}

::: theorem thm:smb-rooted-trees (有根树) {lean="none: needs unlabelled rooted trees as multisets, and `exp`"}
无标号有根树的级数 $H(x) = \sum_n h_n x^n$ 满足
$$ H(x) = x \prod_{n \ge 1} \frac{1}{(1 - x^n)^{h_n}} = x \exp \Bigl( \sum_{k \ge 1} \frac{H(x^k)}{k} \Bigr) . $$ {#eq:smb-rooted-trees}
所以 $h_1 = 1$；取 $c_k = \sum_{d \mid k} d \, h_d$ 后，
$$ n \, h_{n+1} = \sum_{k=1}^{n} c_k \, h_{n-k+1} \qquad (n \ge 1) . $$ {#eq:smb-rooted-recurrence}
:::

::: proof
这个方程由@eq:smb-rooted-class经@thm:smb-sum-product和@thm:smb-multiset推出。由于$h_0 = 0$，类$\mathcal{H}$可以作为$\mathcal{B}$用于多重集构造。乘积中 $x^n$ 的系数只取决于 $h_1, \dots, h_n$，所以乘上 $x$ 后，方程就能由前面的值算出 $h_{n+1}$。于是 $h_{n+1}$ 是$\operatorname{MSET}(\mathcal{H})$中 $x^n$ 的系数，而@alg:smb-polya-exp的第 6 行给出 @eq:smb-rooted-recurrence。
:::

由 $h_1 = 1$ 起，递推式依次给出 $c_1 = 1$ 和 $h_2 = 1$，然后 $c_2 = 1 + 2 = 3$ 和 $2 h_3 = c_1 h_2 + c_2 h_1 = 4$，所以 $h_3 = 2$。接着 $c_3 = 1 + 3 \cdot 2 = 7$ 和 $3 h_4 = 1 \cdot 2 + 3 \cdot 1 + 7 \cdot 1 = 12$，所以 $h_4 = 4$。后面的值是
$$ 1, 1, 2, 4, 9, 20, 48, 115, 286, 719, 1842, 4766, \dots $$
$h_5 = 9$是@fig:smb-rooted-trees的个数。凯利于1857年发现@eq:smb-rooted-trees中的乘积，并手工计算了前几个值[@cayley1857]。

::: algorithm alg:smb-rooted-trees (无标号有根树)
1. 输入：一个整数 $N \ge 1$
2. $h_1 \gets 1$
3. 对于$m = 1, \dots, N - 1$：
4. | $c_m \gets \sum_{d \mid m} d \, h_d$
5. | $h_{m+1} \gets \frac{1}{m} \sum_{k=1}^{m} c_k \, h_{m+1-k}$
6. 返回数字 $h_1, \dots, h_N$
:::

值 $c_m$ 需要用到 $h_m$，它在前面某一步的第 5 行已经算出。这个算法大约需要 $N^2$ 次整数运算。在`examples/D2/symbolic`中，它的写法是：

```go file=examples/D2/symbolic/symbolic.go region=rooted
h, c := zeros(n), zeros(n)
t := new(big.Int)
if n > 1 {
    h[1].SetInt64(1)
}
for m := 1; m+1 < n; m++ {
    for d := 1; d <= m; d++ { // c_m is the sum of d h_d over d | m
        if m%d == 0 {
            c[m].Add(c[m], t.Mul(big.NewInt(int64(d)), h[d]))
        }
    }
    for k := 1; k <= m; k++ { // m h_{m+1} = c_1 h_m + ... + c_m h_1
        h[m+1].Add(h[m+1], t.Mul(c[k], h[m+1-k]))
    }
    h[m+1].Quo(h[m+1], big.NewInt(int64(m)))
}
return h
```

它的测试在 $n \le 11$ 时把 $h_n$ 与一个搜索程序的结果作比较；该搜索程序把所有树都构造成由已排序的子树组成的嵌套列表。它还检查 $h_{30} = 354{,}426{,}847{,}597$ 是否与 OEIS 中凯莱数的表（序列 A000081）一致。根据波利亚的一个定理@polya1937，这些数按 $2.9558^n$ 的速度增长，也就是某个 $n$ 的幂（第 11 章会陈述这个定理）。

## 自由树

没有根的树叫自由树。无标号的自由树是指互相同构的树构成的一类。一棵有 $n$ 个顶点的树，最多给出 $n$ 棵有根树，每个顶点都可以选作根；树有对称性时，这个数目会更少。奥特在 1948 年找到了确切的关系@otter1948。

::: theorem thm:smb-otter (奥特的公式) {lean="none: dissimilarity theorem, long"}
无标号的自由树的级数 $F(x) = \sum_{n \ge 1} f_n x^n$ 满足
$$ F(x) = H(x) - \frac{1}{2} \bigl( H(x)^2 - H(x^2) \bigr) . $$ {#eq:smb-otter}
:::

这里只陈述公式，不给证明。它的思路是，按树自身的对称性来数每棵树的顶点和边。第一项计数带有标记顶点的树。一条边把树分成一对无序的有根树；$\frac12 (H(x)^2 - H(x^2))$计数的是带有标记边、且这条边两侧是不同的有根树的那些树。奥特利用树的中心证明了：对每一棵树，顶点带来的种类数都比这些边带来的种类数恰好多 1。前几个值是
$$ f_n = 1, 1, 1, 2, 3, 6, 11, 23, 47, 106, 235 \qquad (n = 1, \dots, 11) . $$
对于 $n = 4$，有两种树：路径和星形。并且有 $h_4 - \frac12 (h_1 h_3 + h_2 h_2 + h_3 h_1 - h_2) = 4 - \frac12 (2 + 1 + 2 - 1) = 2$。

## 化学中的树

一个[烷烃]{.idx}$\mathrm{C}_n \mathrm{H}_{2n+2}$分子由$n$个碳原子和$2n + 2$个氢原子组成。其中，碳原子构成一棵树，每个碳原子有四个化学键。氢原子填补树上空余的化学键，所以烷烃就是以$n$个顶点构成的一棵树，每个顶点的度数最多为4。分子式相同但树不同的分子是同分异构体。@fig:smb-alkanes给出了$\mathrm{C}_5 \mathrm{H}_{12}$的三种同分异构体。

::: figure fig:smb-alkanes {fig=d2-smb-alkanes width=0.9}
$\mathrm{C}_5 \mathrm{H}_{12}$的三种烷烃，画成由五个碳原子组成的树：戊烷的路径、异戊烷带一个支链的树，以及新戊烷的星形。碳原子用不同颜色标出，小灰点表示位于空键上的氢原子。
:::

凯莱用他研究的树来计数这类同分异构体。计数时，要把一个顶点的子树看成至多三棵树组成的多重集。而且，所需固定大小的多重集超出了@thm:smb-multiset的构造所能给出的范围。第 10 章用对称群的循环指数来得到这些多重集，并在那里计数烷烃。

::: check chk:smb-trees
1. 继续用@thm:smb-rooted-trees的递推关系，得到 $h_5 = 9$。
2. 画出三个有 5 个顶点的自由树，并通过 @eq:smb-otter 验证 $f_5 = 3$。
3. 4 个顶点的无标号有根树中，有多少棵的根恰好有两个子节点？
:::
