---
title: 分解矩阵
---

从现在起，$k \supseteq F$是代数闭的，$S_1, \dots, S_l$是简单$k[G]$-模，它们的 Brauer 特征是$\varphi_1, \dots, \varphi_l$。由@thm:modr-number-simples，$l$是$p$-正则类的个数。

::: theorem thm:modr-brauer-basis (Brauer 特征是基) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
$\varphi_1, \dots, \varphi_l$构成$G$的$p$-正则元素上的复类函数空间的一组基。
:::

::: proof
由@thm:modr-brauer-nesbitt，它们线性无关；该空间的维数是$l$。
:::

证明依赖于@thm:modr-brauer-nesbitt，我们未予证明。

## 矩阵 D

::: definition def:modr-decomposition (分解矩阵) {lean="none: the definition counts the composition factors of a reduction modulo p, and Mathlib has no such counts for representations, so it is left to a later pass"}
对$\chi \in \operatorname{Irr}(G)$，设$d_{\chi j}$为$S_j$作为$\chi$模$p$的约化的组分因子出现的次数。$G$在$p$处的**分解矩阵**是$D = (d_{\chi j})$，每一行对应一个$\chi$，每一列对应一个$S_j$。
:::

由@thm:modr-brauer-nesbitt，$d_{\chi j}$与约化无关。由@prop:modr-reduction-character，它由下面的等式给出
$$ \chi(g) = \sum_{j=1}^l d_{\chi j}\varphi_j(g) \qquad (g \text{ is } p\text{-regular}) . $$
一行$D$是$\chi$在$p$-正则类上的限制，以@thm:modr-brauer-basis为基底表示。

::: algorithm alg:modr-brauer (分解矩阵)
输入：某些表示中 $G$ 生成元的整数矩阵，以及一个素数 $p$。输出：模 $p$ 的复合因子的 Brauer 特征，矩阵 $D$，以及 @sec:modr-cartan 的矩阵 $C$。

1. 将矩阵模$p$约化，并用@alg:modr-spin求出组分因子。这一步在$\mathbb{F}_p$上有效，所以要求每个简单模都定义在$\mathbb{F}_p$上。这对对称群成立。
2. 对于每个因式和每个$p$-正则类，阶为$e$，计算 Brauer 值。若$\Phi_d$对每个$d \mid e$在模$p$下不可约，则其在$F$中的根是阶为$d$的特征值。这些根提升到所有原始$d$次单位根，其和为$r_d(1)$的@prop:bpq-primitive-sums。
3. 把 Brauer 特征相同的因子配对；由@thm:modr-brauer-nesbitt，它们是相同的模。然后计数。
:::

第 2 步中，设$n_d$为$\Phi_d(A)$的核的维数，其中$A$是该元素的矩阵。那么$\Phi_d$的每个根作为特征值出现$n_d/\phi(d)$次，Brauer 值是$r_d(1)n_d/\phi(d)$的和。

```go file=examples/A8/modular/modular.go region=brauer
for d := 1; d <= m; d++ {
    if m%d != 0 {
        continue
    }
    if orderMod(p, d) != totient(d) {
        return 0, false
    }
    f := cyclotomic(d)
    fa := make(fingroup.Mat, n) // Phi_d(a), by Horner's rule
    for i := range fa {
        fa[i] = make([]int, n)
    }
    for k := len(f) - 1; k >= 0; k-- {
        fa = fingroup.MulMod(fa, a, p)
        for i := range fa {
            fa[i][i] = mod(fa[i][i]+f[k], p)
        }
    }
    nd := n - rank(fa, p)
    val += mobius(d) * nd / totient(d)
}
```

如果某个$\Phi_d$模$p$可约，程序会拒绝该类，就像$\Phi_7$模$2$可约一样。对下面的群，这种情况不会发生。

::: proposition prop:modr-small (小分解矩阵) {lean="none: the statement is a computation with a concrete character table, which is left to a later pass"}
以$1, \operatorname{sgn}, \chi_2$为$S_3$的特征，以$1, \operatorname{sgn}, \chi_2, \chi_3, \chi_3'$为$S_4$的特征（如第 4 章那样排列），矩阵为
$$ D_{S_3, 2} = \begin{pmatrix} 1 & 0 \\ 1 & 0 \\ 0 & 1 \end{pmatrix}, \quad D_{S_3, 3} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{pmatrix}, \quad D_{S_4, 2} = \begin{pmatrix} 1 & 0 \\ 1 & 0 \\ 0 & 1 \\ 1 & 1 \\ 1 & 1 \end{pmatrix}, $$
并且$D_{S_4, 3}$的行是$(1, 0, 0, 0)$、$(0, 1, 0, 0)$、$(1, 1, 0, 0)$、$(0, 0, 1, 0)$和$(0, 0, 0, 1)$。
:::

::: proof
简单模就是@sec:modr-count的简单模。对$S_3$在$p = 2$处、以及$S_4$在$p = 2$处，取$1$和$(1\,2\,3)$的类。模$V_0$是$\mathbb{Z}^3$中元素和为$0$的格的约化，所以在这些类上，$\varphi_{V_0}$是$S_3$的$\chi_2$，即$(2, -1)$，以及$\varphi_1 = (1, 1)$。对$S_4$，在那里$\chi_2 = (2, -1)$和$\chi_3 = \chi_3' = (3, 0) = \varphi_1 + \varphi_{V_0}$。对$S_3$在$p = 3$处，取$1$和$(1\,2)$：$\chi_2 = (2, 0) = \varphi_1 + \varphi_{\operatorname{sgn}}$。对$S_4$在$p = 3$处，$W$是$\mathbb{Z}^4$中元素和为$0$的格的约化，所以在$p$-正则类上$\varphi_W = \chi_3$，以及$\varphi_{W \otimes \operatorname{sgn}} = \chi_3'$。在$1$、$(1\,2)$、$(1\,2)(3\,4)$和$(1\,2\,3\,4)$的类上，$\chi_2 = (2, 0, 2, 0) = \varphi_1 + \varphi_{\operatorname{sgn}}$。
:::

包的测试找到了这些矩阵，以及@exr:modr-specht中$S_5$的那些矩阵。@fig:modr-decomposition画出了$S_4$的两个矩阵。

::: figure fig:modr-decomposition {fig=a8-modr-decomposition width=0.9}
$S_4$在$p = 2$和$p = 3$处的分解矩阵，以网格形式表示。一行是一个特征，一列是一个简单模，填色的格是元素$1$。
:::

::: corollary cor:modr-coprime (互质情形) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
若$p \nmid |G|$，每个$\chi \in \operatorname{Irr}(G)$的约化都是单模，并且$\chi \mapsto \bar\chi$是到简单模的双射。所以对列作适当排序后，$D$是恒等矩阵。
:::

::: proof
由@thm:msk-maschke，$k[G]$是半单的，所以$k[G] \cong \bigoplus_j S_j^{n_j}$，其中$n_j = \dim S_j$，并且$\sum_j n_j^2 = |G|$（@cor:artw-closed）。又，$k[G]$是正则表示对应的格$R[G]$的约化，其特征是$\sum_\chi \chi(1)\chi$。比较 Brauer 特征，得到$n_j = \sum_\chi d_{\chi j}\chi(1)$。$D$的每一行都有一个非零元素。所以
$$ |G| = \sum_j n_j^2 \ge \sum_j\sum_\chi d_{\chi j}^2\chi(1)^2 \ge \sum_\chi \chi(1)^2 = |G| . $$
等式迫使每一行恰有一个非零元素，等于$1$，并且每一列至多有一个非零元素。因为每个类都是$p$-正则的，所以$D$是方阵，因此它是置换矩阵。
:::

::: check chk:modr-decomposition
1. 从特征的第一列和$D_{S_4, 2}$读出$S_4$在$p = 2$处的简单模的维数。
2. 为什么$D$每一行乘$\dim S_j$后的和等于$\chi(1)$？
3. $C_3$在$p = 3$处的$D$是什么？
:::
