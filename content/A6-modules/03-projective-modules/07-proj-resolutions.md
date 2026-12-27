---
title: 分解式
---

## 分解一个模

一个表示@eq:proj-presentation用生成元和关系来描述一个模。这些关系本身之间又有关系，依此类推。这样继续下去就得到消解。

::: definition def:proj-resolution (投射消解)
左$R$-模$M$的一个**投射消解**是一个正合序列
$$ \cdots \to P_2 \xrightarrow{d_2} P_1 \xrightarrow{d_1} P_0 \xrightarrow{\varepsilon} M \to 0 $$
其中每个$P_i$都是投射模。当每个$P_i$都是自由模时，它是自由消解。当$P_t \neq 0$且对$i > t$有$P_i = 0$时，它的长度为$t$。
:::

::: lean def:proj-resolution
:::

去掉$M$。则$P$是@def:exsq-chain-complex意义下的链复形，正合性就是说对$k \geq 1$，$H_0(P) = P_0 / \operatorname{im} d_1 \cong M$时有$H_k(P) = 0$。所以消解把$M$替换成一个具有相同同调的投射模复形。A10 用这类复形来计算。

每个模都有自由消解。选取自由模到它的满射$\varepsilon: F_0 \to M$（@prop:modh-quotient-of-free）。再选取自由模$F_1$到$\ker \varepsilon$的满射，令$d_1$为该满射与包含映射$\ker \varepsilon \to F_0$的复合。则$\operatorname{im} d_1 = \ker \varepsilon$。继续对$\ker d_1$做同样的事，依此类推。若$R$是交换诺特环且$M$有限生成，则每个核都有限生成，所以每个$F_i$都可以取为$R^{n_i}$。

::: example ex:proj-resolution-zn (在整数上)
对$n \geq 1$，序列$0 \to \mathbb{Z} \xrightarrow{\ n\ } \mathbb{Z} \to \mathbb{Z}/n \to 0$是$\mathbb{Z}/n$的消解，长度为$1$。更一般地，设$R$是主理想整环，且$M = R^p / AR^q$。像$AR^q$是$R^p$的子模，所以是自由模（@thm:snf-submodule-free），设为秩$r$。它的一组基给出单射$d_1: R^r \to R^p$，其像为$AR^q$，并且
$$ 0 \to R^r \xrightarrow{d_1} R^p \to M \to 0 $$
是一个长度至多为$1$的自由消解。所以，在主理想整环上，每个有限生成模都有一个长度至多为$1$的自由消解。
:::

Smith 标准形用来求出$d_1$。若$D = PAQ$，其中$P$和$Q$可逆，且$D$是秩为$r$的对角矩阵，则$AQ = P^{-1}D$。它的第$r$列之后的各列都是$0$，而前$r$列是$P^{-1}$作用于$d_je_j$（其中$d_j \neq 0$），所以它们线性无关。由于$Q$可逆，$AQ$与$A$有相同的像。

::: algorithm alg:proj-resolution (欧几里得整环上的自由消解) {lean="none: this library has not stated the steps of the algorithm yet"}
输入：一个在$\mathbb{Z}$或$\mathbb{Q}[x]$上的$n \times m$矩阵$A$。输出：一个$n \times r$矩阵$d_1$，其列线性无关且与$A$有相同的像，使得$0 \to R^r \xrightarrow{d_1} R^n \to R^n/AR^m \to 0$成为自由消解。

1. 计算矩阵$D = PAQ$的Smith标准形及其秩$r$。
2. 计算 $AQ$，并验证其从第一个 $r$ 之后的列等于 $0$。
3. 返回$AQ$的前$r$列。
:::

`examples/A6/projective`的步骤，以及`examples/A4/smith`的Smith标准形：

```go file=examples/A6/projective/projective.go region=resolution
s := smith.Smith(R, a)
aq := smith.MatMul(R, a, s.Q)
d1 := make([][]T, len(a))
for i := range a {
    for j := range aq[i] {
        if j >= s.Rank && !R.IsZero(aq[i][j]) {
            return nil, errors.New("projective: a Q has a nonzero column after the rank")
        }
    }
    d1[i] = aq[i][:s.Rank]
}
```

这些测试对由@ex:proj-presentations给出的矩阵$A$验证了$\mathbb{Z}^2/A\mathbb{Z}^2 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/4$，其中$d_1$是方阵，且$|\det d_1| = 8$，即模的阶。它们还验证了$\mathbb{Z}/2$（由行$(2\ 4)$给出）和零模（由$(2\ 3)$给出），其中$d_1 = (\pm 1)$。在$\mathbb{Q}[x]$上，行$(x^2\ x^3)$给出$\mathbb{Q}[x]/(x^2)$，测试求出$d_1 = (x^2)$，精确到乘以一个单位。

## 两个变量

在$R = k[x, y]$上，模$k = R/(x, y)$中$x$和$y$都作用为$0$，它需要更长的消解。

::: theorem thm:proj-koszul (Koszul 消解) {lean="none: exactness of the Koszul complex needs the complex and a long homotopy argument, which are not in Lean yet"}
设$R = k[x, y]$，其中$k$是域，并令$\varepsilon: R \to k$把多项式映到它的常数项。序列
$$ 0 \to R \xrightarrow{d_2} R^2 \xrightarrow{d_1} R \xrightarrow{\varepsilon} k \to 0, \qquad d_2(r) = \begin{pmatrix} -yr \\ xr \end{pmatrix}, \quad d_1\begin{pmatrix} a \\ b \end{pmatrix} = xa + yb , $$ {#eq:proj-koszul}
是正合的。所以它是$k$的自由消解，长度为$2$。
:::

::: proof
映射$\varepsilon$是满射，其核是常数项为$0$的多项式集合，即理想$(x, y) = \operatorname{im} d_1$。映射$d_2$是一一对应的，因为$xr = 0$在定义域$R$中强制推出$r = 0$。也满足$d_1d_2(r) = -xyr + yxr = 0$，所以$\operatorname{im} d_2 \subseteq \ker d_1$。反之，设$xa + yb = 0$。环$R$是唯一分解整环（@thm:pring-ufd），且$y$是素元，不整除$x$。由于$y$整除$xa = -yb$，故整除$a$：$a = yc$。由$xyc = -yb$得$b = -xc$，且$(a, b) = (yc, -xc) = d_2(-c)$。
:::

@fig:proj-koszul在单项式上画出了这个消解。理想$\ker \varepsilon = (x, y)$不是主理想，因为它的生成元必须同时整除$x$和$y$，从而只能是非零常数。所以$P_1$需要秩$2$；$xR$与$yR$的交集正是$d_2$所记录的内容。

::: figure fig:proj-koszul {fig=a6-proj-koszul width=0.95}
$R = k[x, y]$上的 Koszul 复形$0 \to R \to R^2 \to R \to k \to 0$，其映射为$(-y, x)^{\mathsf{T}}$和$(x\ y)$。像$xR$和$yR$覆盖了除$1$以外的所有单项式，剩下的就是余核$k$。它们的交集是$xyR$，它同构于$\ker (x\ y) = R(-y, x)$，这正是第一个映射的像。
:::

消解@eq:proj-koszul是一般构造中$n = 2$的情形。对交换环$R$中的元素$x_1, \dots, x_n$，**Koszul 复形**的第$p$项是外幂$\Lambda^p R^n$，其定义与 A2 中向量空间的外幂相同。@thm:wedge-basis的证明逐字给出了$\Lambda^p R^n$的基$e_S$。这个复形的微分是
$$ d(e_{i_1} \wedge \cdots \wedge e_{i_p}) = \sum_{j = 1}^{p} (-1)^{j + 1} x_{i_j} \, e_{i_1} \wedge \cdots \wedge \widehat{e_{i_j}} \wedge \cdots \wedge e_{i_p} , $$
其中帽子表示被略去的因子。对$n = 2$，它把$e_1 \wedge e_2$映到$x_1e_2 - x_2e_1$，把$e_i$映到$x_i$，这正是@eq:proj-koszul。对$R = k[x_1, \dots, x_n]$，$x_1, \dots, x_n$的 Koszul 复形是$k$的自由消解，长度为$n$。Hilbert 证明了没有模需要更长的长度［@hilbert1890］。

::: theorem thm:proj-syzygy (Hilbert 合冲定理) {lean="none: the Hilbert syzygy theorem is not in Mathlib"}
设$k$是域。环$k[x_1, \dots, x_n]$上的每个有限生成模都有一个长度至多为$n$的自由消解，且每一项都是有限生成自由模。
:::

我们不加证明地陈述它；A10 会证明它。

## 永不终止的消解

::: proposition prop:proj-periodic (周期消解) {lean="none: the periodic resolution needs an infinite complex and a proof that it is exact, which are not in Lean yet"}
设$k$是域，$R = k[x]/(x^2)$，$\varepsilon: R \to k$，$a + bx \mapsto a$。

1. 序列$\cdots \xrightarrow{x} R \xrightarrow{x} R \xrightarrow{x} R \xrightarrow{\varepsilon} k \to 0$从$\varepsilon$起的每个映射都是乘以$x$，它是$k$的自由消解。
2. $k$没有由有限生成自由$R$-模构成的有限长度自由消解。
:::

::: proof
1. 乘以$x$把$a + bx$映到$ax$。所以它的核和像都是直线$kx$，并且$kx$也是$\varepsilon$的核。因此这个序列处处正合。

2. 假设$0 \to R^{n_t} \to \cdots \to R^{n_0} \to k \to 0$正合。每一项都是$k$上的有限维向量空间，且$\dim_k R^{n_i} = 2n_i$。在正合序列中，维数的交错和为$0$（@exr:exsq-alternating），所以$1 = \dim_k k = 2n_0 - 2n_1 + 2n_2 - \cdots \pm 2n_t$。右边是偶数，这是不可能的。
:::

@fig:proj-periodic画出了这个消解。环$k[x]/(x^2)$不是多项式环，Hilbert 定理对它不成立。环$R$是局部环（@exr:proj-kaplansky第4部分），所以由@exr:proj-kaplansky，每个有限生成投射$R$-模都是自由模；因此第2部分也排除了由有限生成模构成的有限投射消解。A10 用投射维数来衡量这一点：$k$对$k[x]$的投射维数为$1$，对$k[x, y]$的投射维数为$2$，对$k[x]/(x^2)$的投射维数为无穷。

::: figure fig:proj-periodic {fig=a6-proj-periodic width=0.95}
在$R = k[x]/(x^2)$上，乘以$x$把$1 \mapsto x$映到$x \mapsto 0$。它的核和像都是直线$kx$，这也是增广映射$\varepsilon: R \to k$的核。所以$\cdots \to R \xrightarrow{x} R \xrightarrow{x} R \xrightarrow{\varepsilon} k \to 0$是$k$的自由消解，并且永不终止。
:::

::: check chk:proj-resolutions
1. 写出$\mathbb{Z}/4 \oplus \mathbb{Z}/6$在$\mathbb{Z}$上的自由消解。
2. 在@eq:proj-koszul中，求元素$(y, -x)$的$d_1$，以及满足$d_2(r) = (y, -x)$的元素$r$。
3. 在$R = k[x]/(x^2)$上，序列$0 \to kx \to R \to k \to 0$是$k$的自由解析吗？
:::
