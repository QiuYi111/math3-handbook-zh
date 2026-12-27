---
title: 一个中心算子
---

## 一个与一切算子都对易的算子

模块上的算子$e$、$h$和$f$彼此不交换。一个次数为$2$的组合与这三个算子都交换。

::: proposition prop:sltw-c-central ($c$是中心算子) {lean="none: Mathlib has no Casimir element of sl2 in the enveloping algebra"}
在每一个$\mathfrak{sl}_2$上的模上，算子
$$ c = ef + fe + \tfrac12 h^2 $$ {#eq:sltw-c}
与$e$、$h$、$f$都可交换。
:::

::: proof
我们用$[ab, z] = a[b, z] + [a, z]b$表示运算符。用$[f, e] = -h$和$[h, e] = 2e$，
$$ \begin{aligned} [ef, e] &= e[f, e] = -eh, \\ [fe, e] &= [f, e]e = -he, \\ [\tfrac12 h^2, e] &= \tfrac12(h \cdot 2e + 2e \cdot h) = he + eh . \end{aligned} $$
和是 $0$。利用 $[e, f] = h$ 和 $[h, f] = -2f$，同样地，$[ef, f] = hf$、$[fe, f] = fh$ 和 $[\tfrac12 h^2, f] = -hf - fh$，和为 $0$。最后，$[ef, h] = e[f, h] + [e, h]f = 2ef - 2ef = 0$。同样地，$[fe, h] = 0$，且 $h^2$ 与 $h$ 可交换。
:::

注意，$c$是作用在$V$上的算子，不是$\mathfrak{sl}_2$中的元素。$ef$这样的乘积在李代数中没有意义。第10章构造了一个结合代数，$c$就在其中。利用$ef = fe + h$，我们还可以写成
$$ c = 2fe + h + \tfrac12 h^2 = 2ef - h + \tfrac12 h^2 . $$ {#eq:sltw-c-two-forms}

例如，在$V(2)$上，@ex:sltw-v2-v4给出$ef = \operatorname{diag}(2, 2, 0)$、$fe = \operatorname{diag}(0, 2, 2)$和$\tfrac12 h^2 = \operatorname{diag}(2, 0, 2)$。其和为$\operatorname{diag}(4, 4, 4)$，是一个标量。

::: proposition prop:sltw-c-scalar ($c$的标量（）{lean="none: Mathlib 中 sl2 没有卡西米尔元，且该标量需要模块 V(m)"}
在$V(m)$上，算子$c$是标量$m(m + 2)/2$。
:::

::: proof
设$R$是由$V(m)$上的$e$、$h$、$f$生成的算子代数。一个子空间是$\mathfrak{sl}_2$-子模，当且仅当它是$R$-子模，因此$V(m)$是单$R$-模。由@prop:sltw-c-central，$c$与$R$可交换。因此，在代数闭域$\mathbb{C}$上，舒尔引理的形式@prop:ssm-schur-closed表明$c$是标量。

为了求得它，将$c = 2fe + h + \tfrac12 h^2$应用于原始矢量$v_0$。由于$ev_0 = 0$和$hv_0 = mv_0$，故有$cv_0 = (m + \tfrac12 m^2)v_0 = \tfrac12 m(m + 2)v_0$。
:::

数值随$m \ge 0$增加，因为$\tfrac12(m + 1)(m + 3) - \tfrac12 m(m + 2) = m + \tfrac32 > 0$。所以两个有限维不可约模若具有相同的标量，则是同构的（@fig:sltw-c-values）。

::: figure fig:sltw-c-values {fig=a9-sltw-c-values width=0.85}
$m(m + 2)/2$的$c$在$V(m)$上的标量为$m = 0, \dots, 7$。值$0, \tfrac32, 4, \tfrac{15}{2}, 12, \tfrac{35}{2}, 24, \tfrac{63}{2}$增大，因此$c$能区分不可约模。
:::

::: algorithm alg:sltw-c (一个元素 c 在模上的矩阵)
模块上的矩阵$e$、$h$、$f$。输出：矩阵$c$。

1. 计算乘积 $ef$、$fe$ 和 $h^2$。
2. 返回 $ef + fe + \tfrac12 h^2$。
:::

```go file=examples/A9/sl2/sl2.go region=central
c := Add(Mul(v.E, v.F), Mul(v.F, v.E))
c = Add(c, Scale(big.NewRat(1, 2), Mul(v.H, v.H)))
```

测试在$\tfrac{15}{2}$上得到$V(3)$，在$\tfrac{63}{2}$上得到$V(7)$。在$V(3) \otimes V(2)$上，$12$阶矩阵不是标量矩阵，且满足$(c - \tfrac{35}{2})(c - \tfrac{15}{2})(c - \tfrac32) = 0$，正如它在$V(5) \oplus V(3) \oplus V(1)$上必须满足的那样。

::: example ex:sltw-c-tensor (用 c 分割张量积)
考察$V(1) \otimes V(1)$中权为$0$的权空间，它以$x \otimes y$、$y \otimes x$为基。这里$h = 0$，由@eq:sltw-c-two-forms得$c = 2fe$。两个向量在$e$下都等于$x \otimes x$，且$f(x \otimes x) = x \otimes y + y \otimes x$。所以$c$把两者都送到$2(x \otimes y + y \otimes x)$。它在$x \otimes y + y \otimes x$上的特征值是$4$，即$V(2)$的标量；在$x \otimes y - y \otimes x$上的特征值是$0$，即$V(0)$的标量。所以$c$的特征空间就是这两个直和项。
:::

## 每一个模都是不可约模的直和。

::: proposition prop:sltw-complete-reducibility (有限维模是半单的) {lean="none: Mathlib has no complete reducibility for modules of sl2; the proof uses the Casimir element"}
$\mathfrak{sl}_2(\mathbb{C})$上每个有限维模都是不可约模的直和，因此是半单模，且每个子模都有子模补。
:::

::: proof
设$V$为有限维模。

*第1步：$c$的一个特征值。* 由@thm:jor-decomposition，$V$是$c$的广义特征空间的直和。每个广义特征空间都是某个$a \in \mathbb{C}$对应的$c - a$的某次幂的核。它是子模，因为$c$与$e$、$h$、$f$都可交换。因此可以假设$c - a$在$V$上幂零，且$V \ne 0$。设$U$是$V$的一个非零商模。如同@prop:sltw-symmetric的证明，$U$有一条子模链，其商模不可约。在每个商模$V(m)$上，$c$是标量$m(m + 2)/2$，$c - a$幂零，因此$m(m + 2)/2 = a$。不同的$m$对应的标量不同。所以相同的$m$在所有这类链的所有商模中都出现，对所有$U$都成立。

*第2步：最高权。* 设$V$有一条商模为$V(m)$的链，一共$r$个。由@eq:sltw-count-strings，$V$的权是$m, m - 2, \dots, -m$，每个重数为$n_\lambda = r$。设$P$是$h$关于特征值$m$的广义特征空间，那么$\dim P = r$。由于$(h - \lambda - 2)e = e(h - \lambda)$和$(h - \lambda + 2)f = f(h - \lambda)$，$e$和$f$移动$h$的广义特征空间的方式与权空间相同。$m + 2$和$-m - 2$不是$V$的权，所以$eP = 0$和$f^{m+1}P = 0$。

*第3步：$h$在$P$上是标量$m$。* 首先，$f^m$在$P$上是单射。$f^m$在$P$上的核$K$在$h$下稳定，因为$hf^m = f^m(h - 2m)$。若$K \ne 0$，则$K$含有$h$的一个特征向量$v$。其特征值为$m$，且$ev = 0$，所以$v$是权为$m$的本原向量。但这样由@thm:sltw-classification会得到$f^mv \ne 0$，矛盾。现在任取$v \in P$。由@lem:sltw-commutation，
$$ 0 = e f^{m+1} v = f^{m+1} e v + (m + 1) f^m (h - m) v = (m + 1) f^m(h - m)v . $$
因为$(h - m)v \in P$和$f^m$在$P$上是单射的，所以$(h - m)v = 0$。

*第4步：弦足够多。* 因此每个非零$v \in P$都是权为$m$的本原向量，并由@thm:sltw-classification生成一个不可约子模。设$S$为这些子模之和。在$V/S$中，权$m$的重数为$r - r = 0$，因为$P \subseteq S$。若$V/S \ne 0$，则由第1步它有一条商模为$V(m)$的链，其中出现权$m$，矛盾。所以$V = S$是不可约子模之和。

如同@prop:sltw-c-scalar的证明，$\mathfrak{sl}_2$的子模就是由$e$、$h$、$f$生成的代数的子模。因此@thm:ssm-equivalent适用：单模之和是直和，且每个子模都有补模。
:::

因此在每个有限维的$\mathfrak{sl}_2(\mathbb{C})$上模中，算子$h$可对角化，且$n_\lambda = \dim V_\lambda$。这些数$a_m = \dim V_m - \dim V_{m+2}$完全刻画了该模：权重和重数相同的两个模是同构的。

::: pitfall
该命题并不对每一个李代数成立。由$e$张成的直线是一个阿贝尔李代数，而$\mathbb{C}^2$是其上的模，其中$\mathbb{C}\mathbf{e}_1$是子模，且没有补子模。
:::

第五章对每个半单李代数在$\mathbb{C}$上定义了类似$c$的算子，即卡西米尔元素，并用它证明了同一结论。@exr:sltw-second-proof将这一证明实施于$\mathfrak{sl}_2$情形。

::: check chk:sltw-casimir
1. $c$在$V(8)$上的标量是多少？是否有有限维不可约模，使$c$在其上为$5$？
2. 求$c$在$V(2) \oplus V(1)$上的迹。
3. 在上一个证明的第3步中，特征为$0$这一条件用在了哪里？
:::
