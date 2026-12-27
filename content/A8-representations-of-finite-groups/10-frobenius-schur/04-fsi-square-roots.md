---
title: 计算平方根
---

## 平方根的个数

对于$g \in G$，设$r(g)$为满足$x^2 = g$的$x \in G$的个数。则$r(1) - 1$是阶为$2$的元素的个数。Frobenius 和 Schur 发现，指示量给出了$r$[@frobeniusschur1906]。

::: theorem thm:fsi-square-roots (计算平方根) {lean="none: the proof rests on the theorem that the Frobenius-Schur indicator gives the type, which is left to a later pass"}
对每个$g \in G$，
$$ r(g) = \sum_{\chi \in \operatorname{Irr}(G)} \nu(\chi)\,\chi(g). $$
:::

::: proof
若$x^2 = g$，则$(hxh^{-1})^2 = hgh^{-1}$。因此，用$h$作共轭，使$g$的平方根与$hgh^{-1}$的平方根一一对应，所以$r$是类函数。由@thm:chor-basis得$r = \sum_\chi \langle r, \chi \rangle\chi$。每个$x \in G$都恰好是某个$g$的平方根，即$g = x^2$。所以
$$ \langle r, \chi \rangle = \frac{1}{|G|}\sum_{g \in G} r(g)\overline{\chi(g)} = \frac{1}{|G|}\sum_{x \in G}\overline{\chi(x^2)} = \overline{\nu(\chi)} . $$
由@thm:fsi-indicator可知，$\nu(\chi)$是整数，因此$\overline{\nu(\chi)} = \nu(\chi)$。
:::

在$g = 1$处，该定理给出$r(1) = \sum_\chi \nu(\chi)\chi(1) \le \sum_\chi \chi(1)$，并且当且仅当所有类型都是实类型时取等号。

对于$Q_8$，指示量为$1, 1, 1, 1, -1$，因此$r(1) = 1 + 1 + 1 + 1 - 2 = 2$和$r(-1) = 1 + 1 + 1 + 1 + 2 = 6$。@fig:fsi-squares展示了$Q_8$的平方映射。对于$D_4$，所有指示量都是$1$，因此$r(1) = 1 + 1 + 1 + 1 + 2 = 6$和$r(r^2) = 4 - 2 = 2$，它们对应$r^2$的平方根$r$和$r^3$。

::: figure fig:fsi-squares {fig=a8-fsi-squares width=0.8}
$Q_8$的平方映射：六个元素的平方是$-1$，$\pm 1$的平方是$1$。因此$r(1) = 2$、$r(-1) = 6$，在其余元素处$r = 0$。
:::

## 检查数量

::: algorithm alg:fsi-count-roots (平方根与指示量的对照)
输入：置换群$G$、它的表以及指示量$\nu(\chi)$。输出：对每个类检查@thm:fsi-square-roots。

1. 对每个类，令$r = 0$。对每个$x \in G$，计算$x^2$；若它是所在类的代表元，就把该元素的计数贡献（即对应的这部分计数）加上$1$，计入该类的$r$。
2. 对每个类$C_t$，计算$\sum_\chi \nu(\chi)\chi(g_t)$，并与$r(g_t)$比较。
:::

```go file=examples/A8/indicator/indicator.go region=count-roots
for c := range cl.Rep {
    s := characters.Int(T[0][0].M, 0)
    for n, chi := range T {
        s = s.Add(chi[c].Scale(big.NewRat(nu[n], 1)))
    }
    if !characters.Equal(s, characters.Int(T[0][0].M, r[c])) {
        return fmt.Errorf("class %d: %d square roots, but the sum is %v", c, r[c], s.Reduce())
    }
}
```

对于书中的十一个群，检验在每个类上都得到一致的结果。例如，$\mathrm{GL}_2(\mathbb{F}_3)$有$r(1) = 14$；其中含$\nu = 0$的行，就是@sec:ctab-limits中取值为$\pm i\sqrt 2$的那两行。

## 对称群中的对合

第8.6节得出：$\sum_\lambda f^\lambda$在$n = 1, \dots, 5$时的值为$1, 2, 4, 10, 26$，其中$f^\lambda$是杨氏格中到达$\lambda$的路径数（@sec:symr-lattice）。本节用到第9章的两个事实。由@cor:ytab-rational可知，$S_n$的每个不可约特征都是$\mathbb{Q}$上某个表示的特征。由@cor:ytab-dimension可知，$\chi^\lambda(1) = f^\lambda$。

::: corollary cor:fsi-symmetric-involutions (对合与杨氏格) {lean="none: the proof rests on the theorem that the Frobenius-Schur indicator gives the type, which is left to a later pass"}
满足$\sigma^2 = 1$的排列$\sigma \in S_n$的个数是$\sum_\lambda f^\lambda$，其中对$n$的所有划分$\lambda$求和。
:::

::: proof
$\mathbb{Q}$上的表示就是用实矩阵给出的表示。因此每个$\chi^\lambda$都是实类型，且由@thm:fsi-indicator得$\nu(\chi^\lambda) = 1$。由@thm:fsi-square-roots、@thm:symr-irreducibles和@cor:ytab-dimension得$r(1) = \sum_\lambda \chi^\lambda(1) = \sum_\lambda f^\lambda$。
:::

@exr:fsi-young-real不用第9章就证明了实类型。满足$\sigma^2 = 1$的置换要么固定$n$，要么把$n$与其他$n - 1$个点中的一个交换。所以计数$a_n$满足$a_n = a_{n-1} + (n - 1)a_{n-2}$，且对$n = 1, \dots, 8$为$1, 2, 4, 10, 26, 76, 232, 764$。@fig:fsi-involutions比较了$n = 10$以内的两边，这些检验在$n \le 8$时验证了它们。

::: figure fig:fsi-involutions {fig=a8-fsi-involutions width=0.9}
平方为$1$的$n$点置换（条形）与$\sum_\lambda f^\lambda$（点），$n = 1, \dots, 10$采用对数刻度。两者在$1, 2, 4, 10, 26, 76, 232, 764, 2620, 9496$处相等。
:::

::: check chk:fsi-square-roots
1. 用@thm:fsi-square-roots求$S_3$中阶为$2$的元素个数。
2. 为$C_4$的每个元素$g$求$r(g)$，并与该元素四个特征的指示量比较。
3. 证明$\sum_{g \in G} r(g) = |G|$。
:::
