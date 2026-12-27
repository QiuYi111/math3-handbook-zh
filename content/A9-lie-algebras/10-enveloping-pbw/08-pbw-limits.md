---
title: 理论继续发展的方向
---

## 特征 p

设$k$的特征为$p > 0$。PBW定理成立，但$U(L)$的中心变得大得多。原因在于一个计算。

::: lemma lem:pbw-p-power ($\operatorname{ad} x$的幂)
设$A$是特征为$p$的域上的代数，且$x, u \in A$。则$(\operatorname{ad} x)^p u = x^pu - ux^p$。
:::

::: proof
映射$\operatorname{ad} x$是差$\lambda - \rho$λ−ρ，其中λ为左乘映射$\lambda$，ρ为右乘映射$\rho$，二者均由$x$给出。这两个映射可交换，因此可以应用二项式定理。对于$0 < i < p$，系数$\binom pi$能被$p$整除。因此$(\lambda - \rho)^p = \lambda^p + (-1)^p\rho^p = \lambda^p - \rho^p$。对于$p = 2$，最后一步使用了$1 = -1$。
:::

::: lean lem:pbw-p-power
:::

::: proposition prop:pbw-char-p (新中心元素) {lean="none: needs the PBW theorem to show the elements are new, which Mathlib does not have"}
设$k$的特征为$p$，其中允许$p = 2$。

1. 元素$e^p$、$f^p$和$h^p - h$都属于$U(\mathfrak{sl}_2)$的中心。
2. $U(\mathfrak{sl}_2)$是这三个元素生成的交换子代数上的秩为$p^3$的自由模。
:::

::: proof
1. 由引理可知，当$(\operatorname{ad} e)^p = 0$在$\mathfrak{sl}_2$上成立时，$e^p$是中心元，因为$\mathfrak{sl}_2$生成$U(\mathfrak{sl}_2)$。映射$\operatorname{ad} e$给出$f \mapsto h \mapsto -2e \mapsto 0$。因此$(\operatorname{ad} e)^3 = 0$，这对于$p \ge 3$已经足够。对于$p = 2$，我们有$-2e = 0$，所以已经有$(\operatorname{ad} e)^2 = 0$。对$f$的论证相同，只需把$e \mapsto -h \mapsto -2f \mapsto 0$换成相应情形。映射$\operatorname{ad} h$在$e, h, f$上的特征值是$2, 0, -2$。这些特征值都在$\mathbb{F}_p$中，且由费马小定理有$a^p = a$。因此$(\operatorname{ad} h)^p = \operatorname{ad} h$在$\mathfrak{sl}_2$上成立，并且$h^p - h$是中心元。
2. 考虑下列乘积
$$ (f^p)^a (h^p - h)^b (e^p)^c \, f^ih^je^l \qquad \text{with } a, b, c \ge 0 \text{ and } 0 \le i, j, l < p . $$
此类乘积在$\operatorname{gr} U(\mathfrak{sl}_2) = k[f, h, e]$中的首项是$f^{pa+i}h^{pb+j}e^{pc+l}$，这由@lem:pbw-leading给出。由带余除法，每个$k[f, h, e]$中的单项式恰好出现一次。因此，由次数的归纳法，这些乘积构成$U(\mathfrak{sl}_2)$的一组基。所以，这$p^3$个元素$f^ih^je^l$是该子代数上的一组基。
:::

在特征$0$时，中心只是$k[c]$（@exr:pbw-center-sl2），而$U(\mathfrak{sl}_2)$在其上远非有限生成。在特征$p$时，同样的构造适用于由$n \times n$矩阵构成的李代数$L$，其中包含每个$x \in L$的矩阵幂$x^{[p]}$。由$\mathfrak{gl}_n$中的引理，$(\operatorname{ad} x)^p = \operatorname{ad} x^{[p]}$在$L$上成立。因此，$x^p - x^{[p]}$是$U(L)$的中心元，其中$x^p$在$U(L)$中定义。对于$\mathfrak{sl}_2$，有$e^{[p]} = f^{[p]} = 0$和$h^{[p]} = h$。

## 自由李代数的一个基

维特公式给出了维数$\ell_m$，但不给出基。已知在每个次数上，$\mathcal{L}(X)$都有由字母的迭代括号构成的基。这些基称为霍尔基，其中的括号按有序树上的规则选取。我们不证明它们的存在，也不使用这一结果。证明见[@hall1950]。

## 上同调

由于$L$-模是环上的模，同调代数的方法可应用于它们。以$k$为平凡模，$U(L)$-模的$\operatorname{Ext}$群定义了李代数$L$的上同调。第五章的怀特海德引理（@prop:ssla-whitehead）是关于其中第一个群的陈述。A10《同调代数》讨论了这些群。在该书中，PBW定理给出了一个由自由$U(L)$-模构成的、用于$k$的自由分解。

::: check chk:pbw-limits
1. 对于$p = 2$，直接证明$h$本身在$U(\mathfrak{sl}_2)$中是中心元素。
2. 设$L$以$x, y$为基，且$[x, y] = y$在特征为$p$的域上成立。求$U(L)$中两个次数为$p$的中心元素。
3. 设$k$的特征为$0$。证明$e^m$、$m \ge 1$不在$U(\mathfrak{sl}_2)$的中心中。
:::
