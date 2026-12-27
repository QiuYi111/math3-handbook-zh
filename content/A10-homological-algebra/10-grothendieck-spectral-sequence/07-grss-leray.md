---
title: 连续映射与开覆盖
---

## 映射的谱序列

设$f\colon X \to Y$是一个连续映射。层$\mathcal{F}$在$X$上的直接像$f_\ast\mathcal{F}$满足$f_\ast\mathcal{F}(V) = \mathcal{F}(f^{-1}(V))$。取$V = Y$，这表示$\Gamma(Y, f_\ast\mathcal{F}) = \Gamma(X, \mathcal{F})$。所以这又是一种复合函子。

::: theorem thm:grss-leray (勒雷谱序列) {lean="none: the statement uses the derived direct image of sheaves, which Mathlib does not have"}
设$\mathcal{F}$是$X$上的阿贝尔群层。存在一个自然的第一象限谱序列
$$ E_2^{p,q} = H^p(Y, R^qf_\ast\mathcal{F}) \Rightarrow H^{p+q}(X, \mathcal{F}) , $$ {#eq:grss-leray}
而$R^qf_\ast\mathcal{F}$是与预层$V \mapsto H^q(f^{-1}(V), \mathcal{F})$相伴的层。
:::

::: proof
函子$f_\ast$有左伴随$f^{-1}$，它是正合的，因为它不改变茎。所以$f_\ast$是左正合的，并把内射层送到内射层（@prop:resl-adjoint）。现在使用@thm:grss-grothendieck。

设$\mathcal{F} \to \mathcal{I}$是一个内射分解。$f_\ast\mathcal{I}$的上同调层$R^qf_\ast\mathcal{F}$与如下预层相伴：它把$V$送到$\mathcal{I}(f^{-1}(V))$在次数$q$的上同调。内射层是软层（flasque），所以由@thm:drvf-flasque，这正是$H^q(f^{-1}(V), \mathcal{F})$。
:::

在**勒雷谱序列**中，$R^qf_\ast\mathcal{F}$在$y$处的茎是群$H^q(f^{-1}(V), \mathcal{F})$关于$y$的邻域$V$的直接极限。因此它描述了纤维附近的上同调如何随$y$变化（@fig:grss-fibers）。

::: figure fig:grss-fibers {fig=a10-grss-fibers width=0.95}
从球面到区间的高度函数，高度从左向右画出。在内部点的上方，纤维是一个圆；在端点的上方，纤维是一个点。下方是$f_\ast\mathbb{Z}$和$R^1f_\ast\mathbb{Z}$的茎。
:::

::: example ex:grss-maps (一个球面与一个二重覆叠)
*高度函数。* 设$f\colon S^2 \to Y = [-1, 1]$把点送到它的最后一个坐标，并设$\mathcal{F} = \mathbb{Z}$。对小区间$V$，若$V$包含$Y$的一个端点，则集合$f^{-1}(V)$是一个圆盘；否则是一个开环带。我们使用代数拓扑中的事实：圆盘的上同调与一个点相同，开环带的上同调与一个圆相同。所以$f_\ast\mathbb{Z} = \mathbb{Z}$。层$R^1f_\ast\mathbb{Z}$在$U = (-1, 1)$上的茎为$\mathbb{Z}$，在两个端点处为$0$；对包含映射$j\colon U \to Y$，它是$j_!\mathbb{Z}$。因为在$U$上它是局部常值的，所以它在这个区间上是常值的。其余$R^qf_\ast\mathbb{Z}$都是$0$。由@thm:drvf-interval，行$q = 0$在$p = 0$处为$\mathbb{Z}$。由@exr:drvf-extension-by-zero，行$q = 1$在$p = 1$处为$\mathbb{Z}$。因此
$$ H^0(S^2, \mathbb{Z}) = \mathbb{Z} , \qquad H^1(S^2, \mathbb{Z}) = 0 , \qquad H^2(S^2, \mathbb{Z}) = \mathbb{Z} . $$

*二重覆叠。* 设$f\colon S^1 \to S^1$为$z \mapsto z^2$。一条小弧的原像由两条不相交的弧组成，所以$R^qf_\ast\mathbb{Z} = 0$，其中$q > 0$。因此$H^n(S^1, f_\ast\mathbb{Z}) \cong H^n(S^1, \mathbb{Z})$。$f_\ast\mathbb{Z}$的茎都是$\mathbb{Z}^2$，但该层不是常值层$\mathbb{Z}^2$，因为它的全局截面群是$\mathbb{Z}$。绕圆周转一圈会交换这两条弧。
:::

## Čech复形

现在设$\mathcal{U} = (U_i)_{i \in S}$是$X$的一个开覆盖，其指标集$S$是全序集。我们记作$U_{i_0 \dots i_p} = U_{i_0} \cap \dots \cap U_{i_p}$。$\mathcal{U}$取值于预层$\mathcal{G}$的**Čech复形**是
$$ \check{C}^p(\mathcal{U}, \mathcal{G}) = \prod_{i_0 < \dots < i_p} \mathcal{G}(U_{i_0 \dots i_p}) , \qquad (dc)_{i_0 \dots i_{p+1}} = \sum_{k=0}^{p+1} (-1)^k \, c_{i_0 \dots \widehat{i_k} \dots i_{p+1}} \big|_{U_{i_0 \dots i_{p+1}}} . $$ {#eq:grss-cech}
帽子表示该指标被略去。这个复形的上同调是$\check{H}^p(\mathcal{U}, \mathcal{G})$。对于层$\mathcal{F}$，粘合公理说明$\check{H}^0(\mathcal{U}, \mathcal{F}) = \mathcal{F}(X)$。设$\mathcal{H}^q(\mathcal{F})$为预层$V \mapsto H^q(V, \mathcal{F})$。

::: theorem thm:grss-cech (从Čech到导出函子) {lean="none: Mathlib has no the comparison of Čech cohomology with sheaf cohomology"}
设$\mathcal{F}$是$X$上的阿贝尔群层，$\mathcal{U}$是一个开覆盖。

1. 如果$\mathcal{F}$是软层，则$\check{H}^p(\mathcal{U}, \mathcal{F}) = 0$对$p > 0$成立。
2. 有一个自然的首象限谱序列
$$ E_2^{p,q} = \check{H}^p(\mathcal{U}, \mathcal{H}^q(\mathcal{F})) \Rightarrow H^{p+q}(X, \mathcal{F}) . $$ {#eq:grss-cech-spectral}
:::

::: proof
*第一部分。* 对开集$V \subseteq X$，令$\mathcal{C}^p(V)$为覆盖$V$的开集族$U_i \cap V$所对应的群$\check{C}^p$。则$\mathcal{C}^p$是一个层，并且它是各层$\mathcal{F}|_{U_{i_0 \dots i_p}}$的直接像的乘积。若$\mathcal{F}$是软层，则每个因子都是软层，从而$\mathcal{C}^p$也是软层。

我们证明$0 \to \mathcal{F} \to \mathcal{C}^0 \to \mathcal{C}^1 \to \cdots$是正合的。设$V \subseteq U_j$对某个$j$成立。令$(hc)_{i_0 \dots i_{p-1}} = c_{j i_0 \dots i_{p-1}}$，其中$c$延拓到所有指标序列上，成为一个交错函数。这是有意义的，因为$V \cap U_j = V$。直接计算可得，在$V$上的截面空间中，$dh + hd = 1$成立，其中$h\colon \mathcal{C}^0(V) \to \mathcal{F}(V)$是分量为$c_j$的映射。因此该序列在每个这样的$V$上都是正合的。这些集合构成拓扑的一个基，所以层序列是正合的。

由@thm:drvf-flasque可知，复形$\mathcal{C}(X)$的上同调为$H^p(X, \mathcal{F})$，且当$p > 0$时，它等于$0$。

*第二部分。* 设$\mathcal{F} \to \mathcal{I}$为单射分解，考虑双复形$K^{p,q} = \check{C}^p(\mathcal{U}, \mathcal{I}^q)$。由第一部分，其各行仅在$p = 0$处有非零上同调，且该处为$\mathcal{I}^q(X)$。因此，@thm:dbcx-double的两个谱序列之一只有一行，并且$H^n(\operatorname{Tot}(K)) \cong H^n(X, \mathcal{F})$。对另一个谱序列，我们先对列取上同调。阿贝尔群的积是正合的，所以第$p$列的上同调为$\prod H^q(U_{i_0 \dots i_p}, \mathcal{F}) = \check{C}^p(\mathcal{U}, \mathcal{H}^q(\mathcal{F}))$。下一步得到$\check{H}^p(\mathcal{U}, \mathcal{H}^q(\mathcal{F}))$。
:::

这是**Čech到导出函子的谱序列**。最好的情形是，覆盖中的集合都没有上同调。

::: corollary cor:grss-leray-cover (没有上同调的覆盖) {lean="none: the statement uses the comparison of Čech cohomology with sheaf cohomology, which Mathlib does not have"}
设对所有$q > 0$和所有$i_0 < \dots < i_p$，$H^q(U_{i_0 \dots i_p}, \mathcal{F}) = 0$成立。则对所有$p$，$\check{H}^p(\mathcal{U}, \mathcal{F}) \cong H^p(X, \mathcal{F})$成立。
:::

对于由两个集合构成的覆盖，该页有两列$0$和$1$，我们得到 Mayer-Vietoris 序列@thm:drvf-mayer-vietoris。

::: example ex:grss-three-arcs (三条弧)
用三条开弧覆盖$S^1$，使其中任意两条交于一条弧，且三条弧没有公共点（@fig:grss-cover）。由@thm:drvf-interval，弧在正次数上没有上同调。因此，常值层$\mathbb{Z}$的Čech复形计算$H^\ast(S^1, \mathbb{Z})$。它是
$$ \mathbb{Z}^3 \to \mathbb{Z}^3 , \qquad (c_0, c_1, c_2) \mapsto (c_1 - c_0,\ c_2 - c_0,\ c_2 - c_1) $$
坐标为$01$、$02$、$12$。核是$\mathbb{Z}$。像是全体满足$u - v + w = 0$的$(u, v, w)$，所以余核是$\mathbb{Z}$。这又是@prop:drvf-circle。这个复形是去掉内部的三角形的上链复形。
:::

::: figure fig:grss-cover {fig=a10-grss-cover width=0.95}
左：三条弧覆盖一个圆。右：每条弧是三角形的一个角，每处重叠是一条边。三条弧没有公共点，所以三角形没有被填上。
:::

若所有非空交集都连通，则常值层的Čech复形只依赖于非空交集的列表，即覆盖的*神经*。函数`Nerve`从最大交集构造出这个复形。

```go file=examples/A10/grss/cech.go region=nerve
func Nerve(n int, facets []uint) chcx.Complex {
    basis := make([][]uint, n) // basis[p]: the sets of p+1 indices
    number := map[uint]int{}
    for s := uint(1); s < 1<<n; s++ {
        for _, f := range facets {
            if s&^f == 0 {
                p := bits.OnesCount(s) - 1
                number[s] = len(basis[p])
                basis[p] = append(basis[p], s)
                break
            }
        }
    }
    c := chcx.Complex{Dims: []int{len(basis[0])}}
    for p := 1; p < n && len(basis[p]) > 0; p++ {
        d := chcx.Zero(len(basis[p]), len(basis[p-1]))
        for row, s := range basis[p] {
            sign := int64(1)
            for rest := s; rest != 0; rest &= rest - 1 {
                i := rest & -rest // the next index of s
                d[row][number[s&^i]] = sign
                sign = -sign
            }
        }
        c.Dims = append(c.Dims, len(basis[p]))
        c.Diff = append(c.Diff, d)
    }
    return c
}
```

设$S^2$的一个覆盖由四个集合组成，它们的相交方式如同四面体的各个面。该函数返回的复形的上同调为$\mathbb{Z}$、$0$、$\mathbb{Z}$。

## 一阶上同调群

单个覆盖的Čech群可能太小。对于层$\mathcal{F}$，@eq:grss-cech-spectral的五项以如下形式开始
$$ 0 \to \check{H}^1(\mathcal{U}, \mathcal{F}) \to H^1(X, \mathcal{F}) \to \check{H}^0(\mathcal{U}, \mathcal{H}^1(\mathcal{F})) \subseteq \prod_i H^1(U_i, \mathcal{F}) . $$ {#eq:grss-cech-h1}
所以$\check{H}^1(\mathcal{U}, \mathcal{F})$由那些在每个$U_i$上都变为$0$的类组成。

::: proposition prop:grss-cech-h1 (1次的Čech类) {lean="none: the statement uses the comparison of Čech cohomology with sheaf cohomology, which Mathlib does not have"}
$H^1(X, \mathcal{F})$是所有开覆盖$\mathcal{U}$对应的子群$\check{H}^1(\mathcal{U}, \mathcal{F})$的并。它是这些群在覆盖细化下的正向极限。
:::

证明见@exr:grss-cech-h1。在更高次数上，正向极限可能与$H^n(X, \mathcal{F})$不同；但对仿紧豪斯多夫空间，两者在所有次数上都一致[@godement1958]。

::: check chk:grss-leray
1. 设$Y$为一个点。@eq:grss-leray说了什么？
2. 设$i\colon Z \to X$是闭子集的包含映射。证明对$q > 0$，$R^qi_\ast = 0$成立。由此可推出第四章的哪一个命题？
3. 设覆盖只由一个集合组成，即$U_0 = X$。$\check{H}^p(\mathcal{U}, \mathcal{F})$和@eq:grss-cech-spectral分别是什么？
:::
