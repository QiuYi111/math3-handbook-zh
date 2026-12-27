---
title: 完全交集与计数
---

## 方程的个数

$\mathbb{P}^n$中维数为$r$的代数簇至少需要$n - r$个方程（@cor:vdim-many-equations）。何时这些方程就够了？答案有两个，因为代数簇和它的理想是不同的东西。

::: definition def:vdim-complete-intersection (完全交)
设$X \subseteq \mathbb{P}^n$是非空射影簇，维数为$r$。

1. $X$是**完全交割**，如果其理想$I(X)$由$n - r$个多项式生成。
2. 若存在形式$F_1, \dots, F_{n - r}$，使得$X = V(F_1, \dots, F_{n - r})$，则称$X$为*集合论完全交*。
:::

::: lean def:vdim-complete-intersection
:::

第一个条件蕴涵第二个。由@cor:vdim-many-equations，集合论完全交具有纯维数$r$。扭曲三次曲线说明两者不同（@fig:vdim-twisted）。

::: figure fig:vdim-twisted {fig=g7-vdim-twisted width=0.62}
图$x = 1$中的二次锥面$xz = y^2$和三次曲面$xw^2 - 2yzw + z^3 = 0$。三次曲面沿扭曲三次曲线与锥面相切，此外没有其他公共点。在每个曲面上，只能看到沿该曲线的一条窄带。
:::

::: proposition prop:vdim-twisted-cubic (扭曲三次曲线的两个方程) {lean="none: the zero set of the two equations is a computation with points of P^3, and that the twisted cubic is not a complete intersection needs the minimal number of generators of its ideal, which Mathlib does not give"}
设$C = \{ [s^3 : s^2t : st^2 : t^3] \} \subseteq \mathbb{P}^3$为扭曲三次曲线，定义在任意特征的域$k$上。

1. $C = V(xz - y^2, \ xw^2 - 2yzw + z^3)$。所以$C$是集合论完全交。
2. $C$不是完全交集。
:::

::: proof
1. 当$(x, y, z, w) = (s^3, s^2t, st^2, t^3)$时，两个多项式都是$0$：第二个是$s^3t^6(1 - 2 + 1)$。现在设$p = [x : y : z : w]$为两个多项式同时为零的点。若$x = 0$，则$y^2 = 0$，所以$y = 0$，进而得到$z^3 = 0$。因此$p = [0 : 0 : 0 : 1]$，它在$C$上且满足$s = 0$。若$x \ne 0$，我们可以取$x = 1$。则$z = y^2$，第二个多项式变为$w^2 - 2y^3w + y^6 = (w - y^3)^2$。所以$w = y^3$且$p = [1 : y : y^2 : y^3] \in C$。
2. 理想$I(C)$由@eq:vdim-three-quadrics中的三个二次式$xz - y^2$、$xw - yz$和$yw - z^2$生成（@prop:pvar-twisted-cubic）。它不能由两个元素生成（A7，@prop:kpit-twisted-cubic）。
:::

证明中的正方形是差别的原因。三次曲面在$C$上的每一点处都与锥面$xz = y^2$相切，除了$[1 : 0 : 0 : 0]$和$[0 : 0 : 0 : 1]$两点。在前者处，三次曲面是奇异的，在后者处是锥面的顶点。因此，三次曲面两次割出$C$。两个二次曲面不足以满足（@exr:vdim-two-quadrics）。2021年尚不清楚$\mathbb{P}^3$中的每一个不可约曲线是否是集合意义下的完全交集[@hartshornepolini2021]。在特征$0$的情形下，即使对于点集$[s^4 : s^3t : st^3 : t^4]$的曲线，这个问题仍是开放的[@hartshornepolini2021]。

## 单项式的集合

如果所有方程都是单项式，维数只需在有限多种情形中查找。一组单项式在变量$S$自由、其余变量为$0$的坐标子空间上恒为零，当且仅当没有单项式的所有变量都属于$S$。零集是这些子空间的并集，如@sec:vdim-opening开头的例子所示。

::: algorithm alg:vdim-monomial (单项式零集的维数)
*输入：*$x_1, \dots, x_n$中的单项式$f_1, \dots, f_m$。*输出：*$\dim V(f_1, \dots, f_m) \subseteq \mathbb{A}^n$，若为空集则输出$-1$。

1. 遍历变量集合的所有子集$S$。
2. 若每个$f_i$都包含一个不在$S$中的变量，则称$S$为好。
3. 返回一个好集$S$的元素个数中的最大值；若不存这样的集，则返回$-1$。
:::

变量集合用一个整数的各位二进制表示。整数数组`mons`存放各单项式所含的变量。

```go file=examples/G7/dimension/dimension.go region=monomial
best := -1
for s := uint(0); s < 1<<n; s++ { // s is the set of the variables that are free
    ok := true
    for _, m := range mons {
        if m&^s == 0 { // all variables of m are free, so m is not 0 on the subspace
            ok = false
        }
    }
    if ok {
        best = max(best, bits.OnesCount(s))
    }
}
return best
```

## 点的计数

在含$q$个元素的有限域$\mathbb{F}_q$上可以计数。$\mathbb{A}^r$有$q^r$个坐标在$\mathbb{F}_q$中的点。所以维数为$r$的代数簇大约应有$q^r$个点。用行列式簇来检验一下。

::: example ex:vdim-rank-count (计数低秩矩阵)
计数域$\mathbb{F}_q$上秩为$s$的$m \times s$矩阵与$s \times n$矩阵的配对$(B, C)$。$B$的列依次选取，每一列都不在前面的列张成的空间中。所以这样的矩阵$B$有$\prod_{i < s} (q^m - q^i)$个，同样矩阵$C$有$\prod_{i < s}(q^n - q^i)$个。由双射@eq:vdim-rank-fibre，在$\mathbb{F}_q$上每个秩为$s$的矩阵恰好来自$\lvert \mathrm{GL}_s(\mathbb{F}_q) \rvert$个配对。因此秩至多为$r$的$m \times n$矩阵的个数是
$$ \sum_{s = 0}^{r} \ \prod_{i = 0}^{s - 1} \frac{(q^m - q^i)(q^n - q^i)}{q^s - q^i} . $$ {#eq:vdim-rank-count}
对秩至多为$1$的$2 \times 3$矩阵，得到
$$ 1 + \frac{(q^2 - 1)(q^3 - 1)}{q - 1} = q^4 + q^3 - q . $$
这就是$q = 2$时的$22$、$q = 3$时的$105$。首项$q^4$与由@prop:vdim-determinantal得到的$\dim M_1 = 4$一致。
:::

::: algorithm alg:vdim-rank-count (秩至多为 r 的矩阵个数)
*输入：*$m$、$n$、$r$和$q$，满足$0 \le r \le \min(m, n)$。*输出：*$\mathbb{F}_q$上秩至多为$r$的$m \times n$矩阵的个数。

1. 对于$s = 0, \dots, r$，将因子$(q^m - q^i)(q^n - q^i)$与因子$q^s - q^i$相乘得到$i < s$。
2. 用第一个乘积除以第二个，再把所得的商相加。
:::

```go file=examples/G7/dimension/dimension.go region=rank
total := 0
for s := 0; s <= r; s++ {
    pairs, group := 1, 1 // the pairs (B, C) of rank s, and the group GL_s
    for i := range s {
        pairs *= (pow(q, m) - pow(q, i)) * (pow(q, n) - pow(q, i))
        group *= pow(q, s) - pow(q, i)
    }
    total += pairs / group
}
return total
```

这个程序列出所有$2 \times 3$矩阵（$q = 2, 3, 5$），并通过消元法求出每个矩阵的秩。它得到秩不超过$1$的矩阵分别有$22$、$105$和$745$个，与公式一致。单项式$xy$、$yz$、$zx$的点数也是这样得到的：在$\mathbb{A}^3$中分别有$4$、$7$和$13$个点。这是$3q - 2$，所以维数是$1$，与搜索结果一致。@fig:vdim-count比较了增长情况。

::: figure fig:vdim-count {fig=g7-vdim-count width=0.72}
$\mathbb{F}_q$上的点数，两轴都取对数刻度。从下往上：$V(xy, yz, zx)$，锥面$xz = y^2$，以及大小为$2 \times 2$和$2 \times 3$、秩至多为$1$的矩阵。每排点的斜率都趋近于维数。
:::

这条规则是兰兰和魏尔的一个定理@langweil1954。设$k$是$\mathbb{F}_q$的一个代数闭包。设$X \subseteq \mathbb{A}^n$或$X \subseteq \mathbb{P}^n$是定义在$\mathbb{F}_q$上的系数的多项式的零点构成的维数为$r$的代数簇。假设$X$在$k$上不可约。记$X(\mathbb{F}_{q^m})$为$X$中坐标在$\mathbb{F}_{q^m}$中的点的集合。则存在一个常数$c$，使得
$$ \bigl\lvert \, \lvert X(\mathbb{F}_{q^m}) \rvert - q^{mr} \, \bigr\rvert \le c\, q^{m(r - 1/2)} \qquad \text{for all } m \ge 1 . $$ {#eq:vdim-lang-weil}
该常数仅依赖于$n$、$r$以及$X$的次数，这是一个在第7章中定义的数。我们此处不证明这一点。@exr:vdim-lang-weil给出了一个初等的上界，它说明了为何$X$必须在$k$上不可约，而不仅仅是在$\mathbb{F}_q$上不可约。

::: pitfall pit:vdim-counting (一个域不够)
在同一个有限域上，点的个数说明不了什么维数信息。曲线$x^2 + y^2 = 0$在$\mathbb{F}_3$上有$(0, 0)$这点，但没有别的坐标为$\mathbb{F}_3$中元素的点。在包含满足$i^2 = -1$的$i$的域$\mathbb{F}_9$上，它有$17$个点。
:::

::: check chk:vdim-computing
1. $\mathbb{P}^n$中每个超曲面都是完全交吗？在$\mathbb{P}^3$中，一个平面和一条不在该平面内的直线的并，是不是集合论意义下的完全交？
2. 用手算，在$\mathbb{A}^4$中用@alg:vdim-monomial求$xy$、$yz$、$zw$。
3. 满足朗（Lang）和魏尔（Weil）定理条件的代数簇，对每个$m$，在$\mathbb{F}_{q^m}$中都有$q^{3m} + q^{2m}$个点。它的维数是多少？
:::
