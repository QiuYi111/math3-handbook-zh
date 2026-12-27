---
title: 马斯切克定理
---

@sec:msk-opening的交换可以分解，是因为我们能除以$|C_2| = 2$。对于每个阶在$k$中可逆的有限群，同样的除法都行得通。这就是**马施克定理**，本书的第一个里程碑。

::: theorem thm:msk-maschke (马斯切克定理)
设$G$是有限群，$k$是特征不整除$|G|$的域。设$V$是$G$在$k$上的表示，$W$是$V$的子表示。则$W$有不变补。所以$G$在$k$上的每个表示都是完全可约的。
:::

::: proof
由于$\operatorname{char} k$不整除$|G|$，$k$中的元素$|G| = 1 + \dots + 1$不等于$0$，且$1/|G|$在$k$中存在。任取$W$作为向量空间意义下的补空间$U_0$，并设$\pi$是沿$U_0$到$W$上的投影。令
$$ \bar{\pi} = \frac{1}{|G|} \sum_{g \in G} \rho(g)\,\pi\,\rho(g)^{-1} . $$ {#eq:msk-average-projection}
首先，$\bar{\pi}$的像位于$W$中，因为$\pi$映射到$W$，且每个$\rho(g)$将$W$映射到$W$。其次，设$w \in W$。则$\rho(g)^{-1}w \in W$，所以$\pi\rho(g)^{-1}w = \rho(g)^{-1}w$，且该和式的每一项将$w$映射到$w$。因此$\bar{\pi}w = \frac{1}{|G|} \cdot |G|w = w$。于是$\bar{\pi}$是投射到$W$上的投影。第三，对于$h \in G$，
$$ \rho(h)\,\bar{\pi}\,\rho(h)^{-1} = \frac{1}{|G|} \sum_{g \in G} \rho(hg)\,\pi\,\rho(hg)^{-1} = \bar{\pi} , $$
因为当$g$遍历群时，$hg$也遍历$G$。所以$\bar{\pi}$是交织映射，由@prop:rgal-kernel-image可知$U = \ker\bar{\pi}$是子表示。每个$v \in V$都等于$\bar{\pi}v + (v - \bar{\pi}v)$，其中第一项在$W$中，第二项在$U$中，且$W \cap U = 0$，因为$\bar{\pi}$在$W$上是恒等映射。所以$V = W \oplus U$。

对于最后一个结论，对$\dim V$归纳。若$V = 0$，它是空和。否则设$W$是维数最小的非零子表示，它不可约。则$V = W \oplus U$，且$\dim U < \dim V$，由归纳法，$U$是不可约子表示的直和。
:::

::: lean thm:msk-maschke
:::

在模的语言中，这正是A6、@exr:ssm-maschke1899所指出的步骤：对投影进行平均使其变为$k[G]$-线性。该定理实现了A6所承诺的内容，即本书证明了马斯克定理。

::: example ex:msk-s3-line ($k^3$的补集)
让$S_3$置换$k^3$的坐标，其中$\operatorname{char} k \ne 2, 3$，并设$W$是$(1, 1, 1)$张成的直线。取$\pi(x) = x_1(1, 1, 1)$，即沿$e_2$和$e_3$张成的空间到$W$上的投影。由于$\rho(g)^{-1}x$的第一个坐标是$x_{g(1)}$，且$\rho(g)$保持$(1, 1, 1)$不动，共轭$\rho(g)\pi\rho(g)^{-1}$把$x$送到$x_{g(1)}(1, 1, 1)$。当$g$遍历$S_3$时，$g(1)$取每个值$1, 2, 3$各两次。所以
$$ \bar{\pi}(x) = \frac{x_1 + x_2 + x_3}{3}\,(1, 1, 1), $$
补集$\ker\bar{\pi}$是平面$x_1 + x_2 + x_3 = 0$，即标准表示$V_0$。对$S_n$作同样的计算，只要$\operatorname{char} k$不整除$n$，就得到直线$(1, \dots, 1)$的补集$V_0$。
:::

子空间$W$必须是不变的。如果不是，投影到$W$上的平均仍是一个 intertwining 映射，但它不一定是投影。

::: pitfall
设$C_4 = \langle R \rangle$通过旋转$R$（旋转角为$90^\circ$）作用在$\mathbb{R}^2$上，并设$\pi = \begin{pmatrix} 1 & -1 \\ 0 & 0 \end{pmatrix}$是沿$(1, 1)$方向的直线到$x$轴的投影。$x$轴不是不变的。四个共轭$R^j\pi R^{-j}$依次是到$x$轴和$y$轴的投影（@fig:msk-average），它们的平均是$\tfrac{1}{2}(I + R)$。它与$R$可交换，但把平面旋转了$45^\circ$，并将其缩小为原来的$1/\sqrt{2}$，所以它不是投影。事实上，在$\mathbb{R}$上这个平面根本没有不变直线。
:::

::: figure fig:msk-average {fig=a8-msk-average width=0.95}
沿$(1, 1)$方向到$x$轴的投影$\pi$，以及它在$C_4$的旋转$R$、$R^2$、$R^3$作用下的共轭。每个面板显示像直线、核直线（虚线）以及向量$v$及其像。最后一个面板显示平均值$\bar{\pi} = \tfrac{1}{2}(I + R)$，它使$v$移动$45^\circ$，且不是投影。
:::

## 求补集

::: algorithm alg:msk-complement (通过平均法求不变补空间)
输入：对所有$g \in G$，表示$G$在$k^n$上的矩阵$\rho(g)$，其中$k = \mathbb{Q}$或$k = \mathbb{F}_p$满足$p \nmid |G|$，以及子表示$W$的一个基$w_1, \dots, w_m$。输出：“$W$的不变补空间”的一个基。

1. 用标准基向量扩充$w_1, \dots, w_m$，得到$k^n$的一个基；并设$B$是以这些向量为列的矩阵。
2. 令$\pi = B D B^{-1}$，其中$D$是对角矩阵，前$m$个对角元为1，其余为0。
3. 令$\bar{\pi} = \frac{1}{|G|}\sum_g \rho(g)\pi\rho(g^{-1})$。
4. 用行化简求出$\bar{\pi}$的零空间的一组基。
:::

矩阵$\pi$是沿所添加的标准向量到$W$上的投影，因此@thm:msk-maschke的证明表明，输出的向量张成一个不变补空间。代价是$2|G|$个$n \times n$矩阵的乘积。程序使用精确分数计算；当$p > 0$时，它将每个元素模$p$。

```go file=examples/A8/maschke/maschke.go region=complement
cols := [][]int{}
cols = append(cols, W...)
for j := 0; j < n && len(cols) < n; j++ {
    e := make([]int, n)
    e[j] = 1
    try := append(append([][]int{}, cols...), e)
    if Rank(FromInt(fingroup.Mat(try), p), p) == len(try) {
        cols = try
    }
}
B := zeros(n, n) // the columns of B are the new basis
for j, v := range cols {
    for i := range v {
        B[i][j] = norm(big.NewRat(int64(v[i]), 1), p)
    }
}
Binv := inverse(B, p)
D := zeros(n, n) // the projection onto W in the new basis
for i := range W {
    D[i][i].SetInt64(1)
}
pi := Mul(Mul(B, D, p), Binv, p)
bar, err := Conjugate(G, mats, pi, p)
if err != nil {
    return nil, err
}
```

测试在三种情况下运行。对$\mathbb{Q}^4$上的$S_4$，令$W$为$(1, 1, 1, 1)$所成的直线，输出是三个坐标之和为$0$的线性无关向量，构成$V_0$的一个基。对交换操作，输出是$(1, -1)$所成的直线。对$\mathbb{F}_2$上的剪切操作，返回错误“特征整除$|G|$”。

## 半单群代数

::: corollary cor:msk-semisimple (群代数是半单的)
如果$\operatorname{char} k$不能整除$|G|$，那么$k[G]$是一个半单环。因此每一个$k[G]$-模都是半单且投射的。
:::

::: proof
正则表示作为它自身上的模是$k[G]$，且其维数有限，为$|G|$。由@thm:msk-maschke可知，它是若干简单子模的直和，因此$k[G]$是一个半单环（A6，@def:ssm-semisimple-ring）。其余部分属于A6，@thm:ssm-ring-modules。
:::

::: lean cor:msk-semisimple
:::

对任何群，都不能去掉特征的条件。

::: proposition prop:msk-converse (Maschke定理的逆) {lean="none: the proof needs a submodule of the regular module with no complement in characteristic p, which is long and left to a later pass"}
若$\operatorname{char} k$整除$|G|$，则$k[G]$不是半单的。元素$N = \sum_{g \in G} g$张成正则表示的一个子表示$kN$，它没有不变补空间，且$N^2 = 0$。
:::

::: proof
对$h \in G$，有$hN = \sum_g hg = N$，所以$kN$是左理想，且每个$g \in G$都作为恒等映射作用于它。另外$N^2 = \sum_h hN = |G|N = 0$，因为在$k$中$|G| = 0$。假设$k[G] = kN \oplus L$，其中$L$是左理想。将$1 = cN + l$写成$c \in k$和$l \in L$之和。左乘$N$，得$N = cN^2 + Nl = Nl$。由于$L$是左理想，有$Nl \in L$，因此$N \in kN \cap L = 0$。但$N \neq 0$，因为它的系数全为$1$。所以$kN$没有补空间，由A6的@thm:ssm-equivalent可知，$k[G]$不是半单的。
:::

对于$\mathbb{F}_2$上的$C_2$，在基$1 + g, 1$下，正则表示的矩阵是剪切变换的矩阵$A$，而$N = 1 + g$是张成其不变直线的向量$e_1$（@fig:msk-converse）。这就是A6的@prop:ssm-f2-c2。

::: figure fig:msk-converse {fig=a8-msk-converse width=0.85}
$N = 1 + g$在$\mathbb{F}_2[C_2]$中的元素，通过左乘作用于四个元素$0, 1, g, 1 + g$。它将$1$和$g$映射到$1 + g$，并将$1 + g$映射到$0$。它的像与核是同一条直线，所以$N^2 = 0$。
:::

::: check chk:msk-maschke
1. 兰兰的@thm:msk-maschke的证明中，哪里用到了$W$不变这一条件？
2. 让$G = C_3$通过循环移位作用在$\mathbb{F}_2^3$上。$(1, 1, 1)$所成的直线有不变补空间吗？
3. 在$\mathbb{F}_3[S_3]$中，$N^2$是什么？$kN$承载的是$S_3$的哪个表示？
:::
