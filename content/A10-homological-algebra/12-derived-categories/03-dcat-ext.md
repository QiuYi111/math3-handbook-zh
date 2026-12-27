---
title: 内部的阿贝尔范畴
---

## 零次的对象

$\mathcal{A}$中的每个对象$A$是一个复形，只在度数$0$处有唯一的项$A$。新范畴不改变这些对象之间的态射。

::: theorem thm:dcat-embedding (零次处的阿贝尔范畴)
把对象放在度数$0$的函子$\mathcal{A} \to \mathsf{D}(\mathcal{A})$是满忠实的。复形$X$同构于其像中的对象，当且仅当对所有$i \neq 0$都有$H^i(X) = 0$，此时$X \cong H^0(X)$。
:::

::: proof
函子 $H^0$ 将 $Q(f)$ 映射到 $f$，其中 $f\colon A \to B$ 属于 $\mathcal{A}$。因此，该函子是忠实的。对于其余部分，设 $A \xleftarrow{s} W \xrightarrow{g} B$ 为一个上三角形。由于 $H^i(W) \cong H^i(A) = 0$ 对于 $i > 0$，包含映射 $\tau^{\le 0}W \to W$ 是一个准同构，我们可以将 $W$ 替换为 $\tau^{\le 0}W$。因此设 $W^i = 0$ 对于 $i > 0$。从 $W$ 到度数为 $0$ 的对象的态射，是一个态射 $W^0 \to B$，它在 $d^{-1}$ 的像上满足 $0$。因此它通过标准态射 $c\colon W \to W^0/\operatorname{im} d^{-1} = H^0(W)$ 分解。设 $s = \bar{s}c$ 和 $g = \bar{g}c$。则 $\bar{s} = H^0(s)$ 是 $\mathcal{A}$ 的同构，且 $c$ 是一个准同构。因此 $Q(g)Q(s)^{-1} = Q(\bar{g}\bar{s}^{-1})$，且该函子是满射的。

若对$i \neq 0$有$H^i(X) = 0$，则由@prop:chcx-truncation，$X \leftarrow \tau^{\le 0}X \to H^0(X)$是拟同构。
:::

::: lean thm:dcat-embedding
:::

所以我们用$A$来同时记一个对象和它的复形。在$A$与移位后的对象$B[n]$之间可能有新的态射，而这些我们已经知道。

## 把 Ext 看作态射

::: theorem thm:dcat-ext (Ext 是一个态射群)
设$\mathcal{A}$有足够多的单射或足够多的投射，且$A$和$B$是对象。

1. 对所有$n$，存在同构，它关于$A$和$B$是自然的，
$$ \operatorname{Ext}^n(A, B) \cong \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(A, B[n]) , $$ {#eq:dcat-ext}
其中左边是$0$，对$n < 0$成立。若$\varepsilon\colon P \to A$是投射分解，则$h\colon P \to B[n]$的类是$Q(h)Q(\varepsilon)^{-1}$。若$\eta\colon B \to I$是单射分解，则$g\colon A \to I[n]$的类是$Q(\eta[n])^{-1}Q(g)$。
2. $\alpha \in \operatorname{Ext}^p(A, B)$和$\beta \in \operatorname{Ext}^q(B, C)$的 Yoneda 积对应复合$A \xrightarrow{\alpha} B[p] \xrightarrow{\beta[p]} C[p + q]$。
3. 设$\xi\colon 0 \to B \to E \to A \to 0$是正合的，其类为第 5 章的$c(\xi)$。它的三角形@eq:dcat-triangle中的态射$h\colon A \to B[1]$是$-c(\xi)$。
:::

::: proof
*第 1 部分.* 设$P \to A$是投射分解。由@cor:resl-complex-projective，从$P$到无环复形的每个态射都同伦于$0$。因此@prop:dcat-hom适用，并且取@thm:exto-ext-balance
$$ \operatorname{Ext}^n(A, B) \cong \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, B[n]) \cong \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(P, B[n]) \cong \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(A, B[n]) . $$
最后一个同构是与$Q(\varepsilon)^{-1}$的复合。用单射分解时，我们同样使用@lem:resl-acyclic-maps和$\operatorname{Ext}^n(A, B) = \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(A, I[n])$。如果两种分解都存在，当$g\varepsilon$同伦于$\eta[n]h$时，平衡性使$h$和$g$一致。于是$Q(\eta[n])^{-1}Q(g) = Q(h)Q(\varepsilon)^{-1}$，所以两条规则给出同一个同构。它是自然的，因为$\varepsilon$和$\eta$在同伦意义下是自然的。

*第 2 部分.* 设$P \to A$和$P' \to B$是投射分解。乘积用一个在$\alpha$和$\beta\colon P' \to C[q]$上的态射$\tilde{\alpha}\colon P \to P'[p]$，定义为$\beta[p]\tilde{\alpha}$的类。在$\mathsf{D}(\mathcal{A})$中这些分解成为同构，于是$\tilde{\alpha}$变为$\alpha$。若$\mathcal{A}$只有足够多的单射，乘积按对偶方式定义。取$B$的单射分解$J$和$C$的单射分解$I$，一个态射$\alpha\colon A \to J[p]$，以及一个在$\beta$上的态射$\tilde{\beta}\colon J \to I[q]$。乘积是$\tilde{\beta}[p]\alpha$的类，论证相同。

*第 3 部分.* 设$\varepsilon\colon P \to A$是投射分解，$i\colon B \to E$是包含映射，并设$\lambda\colon P_0 \to E$和$k\colon P_1 \to B$如@lem:exto-class中所述，于是$ik = \lambda d_1$和$c(\xi) = -[k]$。配对$(k, \lambda)$是一个态射$P \to \operatorname{cone}(i)$。它与$\varphi\colon \operatorname{cone}(i) \to A$的复合是$\varepsilon$，它与$\pi\colon \operatorname{cone}(i) \to B[1]$的复合是$k$。于是$h = Q(\pi)Q(\varphi)^{-1} = Q(k)Q(\varepsilon)^{-1}$，这正是$[k] = -c(\xi)$。

现设$\mathcal{A}$只有足够多的单射。设$\eta\colon B \to I$和$\eta'\colon A \to K$是单射分解，设$p$是态射$E \to A$。由@thm:resl-horseshoe，$E$有一个分解，其项为$I^j \oplus K^j$，微分为$d(x, y) = (dx + \tau y, dy)$，第一个态射为$e \mapsto (\mu e, \eta'pe)$，其中$\mu i = \eta$。于是$d\mu + \tau\eta'p = 0$。$1_A$的提升$(0, \eta')$有余边界$\tau\eta'$，所以$c(\xi) = \delta(1_A) = -[g]$，其中$g\colon A \to I^1$满足$gp = d\mu$。在$\operatorname{cone}(i)$上的映射$m(b, e) = \mu e$满足$dm + md = \eta[1]\pi - g\varphi$，因为$d$在$I[1]$中带有符号$-1$。因此$Q(\eta[1])h = Q(g)$，且$h$是$[g] = -c(\xi)$。
:::

::: lean thm:dcat-ext
:::

第 3 部分中的符号来自锥中各项的顺序。它对每个扩张都是$-1$，所以常被略去。本卷中保留它，且它与复形的$H^i(h) = -\delta$一致。

::: example ex:dcat-extension (四阶扩张)
设$P$是@eq:dcat-four的复形$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$，具有准同构$\varepsilon\colon P \to \mathbb{Z}/2$，并设$k\colon P \to \mathbb{Z}/2[1]$是度数$-1$上模$2$的约化。屋顶
$$ \mathbb{Z}/2 \xleftarrow{\ \varepsilon\ } P \xrightarrow{\ k\ } \mathbb{Z}/2[1] $$ {#eq:dcat-roof-z4}
是扩张$0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$的态射$h$。这里$\lambda\colon \mathbb{Z} \to \mathbb{Z}/4$是约化，$\lambda(2) = 2$是$1$的像。从$k$到$0$的同伦将是一个满足$2s = k$（至多差一个符号）的同态$s\colon \mathbb{Z} \to \mathbb{Z}/2$，这是不可能的。因此$h \neq 0$，由@prop:dcat-hom。但$\mathbb{Z}/2$和$\mathbb{Z}/2[1]$的上同调处于不同次数，所以$h$在上同调上是$0$。它的锥是$\mathbb{Z}/4[1]$，零态射的锥是$(\mathbb{Z}/2 \oplus \mathbb{Z}/2)[1]$（@fig:dcat-extension）。
:::

::: figure fig:dcat-extension {fig=a10-dcat-extension width=0.95}
一个作为$1$次态射的扩张。上排的三项是正合列，从$\mathbb{Z}/2$到$\mathbb{Z}/2[1]$的箭头闭合了三角形。下方是作为该箭头的屋顶，以及度数$0$和$-1$上模$2$的约化。
:::

$\mathbb{Z}/2$的移位之间没有其他态射。对$n = 0$和$n = 1$，$\operatorname{Hom}_{\mathsf{D}(\mathsf{Ab})}(\mathbb{Z}/2, \mathbb{Z}/2[n])$的阶为$2$；对所有其他$n$，它为$0$。特别地，$h[1]h = 0$，因为$\operatorname{Ext}^2_{\mathbb{Z}} = 0$。在环$\mathbb{Z}/4$上，对每个$n \geq 0$，群$\operatorname{Ext}^n(\mathbb{Z}/2, \mathbb{Z}/2)$的阶为$2$，且$h[1]h \neq 0$（@ex:dcat-z4-complex）。

更长的正合列$0 \to B \to X_{n-1} \to \cdots \to X_0 \to A \to 0$也给出一个屋顶$A \leftarrow X' \to B[n]$，其中$X'$是复形$B \to X_{n-1} \to \cdots \to X_0$，$X_0$位于次数$0$。由@lem:exto-yoneda-class，它（在同伦上）是带$\varepsilon_n = (-1)^{n(n+1)/2}$的$\varepsilon_n c(X)$。三角形只需符号$\varepsilon_1 = -1$。

## 用机器计算态射

设$A$是有界复形，由有限生成自由群构成；设$B$是任意复形。由@prop:dcat-hom和@thm:chcx-hom-cohomology，
$$ \operatorname{Hom}_{\mathsf{D}(\mathsf{Ab})}(A, B[n]) = H^n \operatorname{Hom}^\bullet(A, B) . $$ {#eq:dcat-hom-machine}

::: algorithm alg:dcat-hom (自由群复形之间的态射)
输入：有限生成自由群的有界复形$A$和$B$，以矩阵给出，另可选一个素数$\ell$。输出：在$\mathsf{D}(\mathsf{Ab})$中，对每个$n$，态射群$A \to B[n]$；或在模$\ell$下，$\mathsf{D}(\mathbb{F}_\ell)$中它的维数。

1. 由$df = d_Bf - (-1)^nfd_A$构造$\operatorname{Hom}^\bullet(A, B)$的矩阵。
2. 在$\mathbb{Z}$上，求次数$n$旁两个矩阵的Smith标准形。由此可得$H^n$的秩与挠部分，如@alg:chcx-cohomology。
3. 在$\mathbb{F}_\ell$上，用次数$n$的矩阵单元数减去两个矩阵的秩。
:::

```go file=examples/A10/dcat/dcat.go region=hom
// Morphisms returns the groups Hom(A, B[n]) of the derived category of
// abelian groups, for the degrees n in which they can be nonzero.
func Morphisms(a, b chcx.Complex) (map[int]chcx.Group, error) {
    return chcx.Cohomology(chcx.Hom(a, b))
}

// Dimensions returns the dimensions of the same spaces for the complexes
// modulo the prime p, in the derived category of the field with p elements.
func Dimensions(a, b chcx.Complex, p int64) map[int]int {
    h, dim := chcx.Hom(a, b), make(map[int]int)
    rank := 0 // of the differential into degree n
    for n := h.Low; n <= h.High(); n++ {
        r := chcx.RankMod(h.D(n), p)
        dim[n] = h.Dim(n) - r - rank
        rank = r
    }
    return dim
}
```

对$A = B = P$，程序在次数$0$和$1$中求出$\mathbb{Z}/2$。该测试对有限生成群的每对计算$\operatorname{Ext}^n(M, N)$，并与第五章的公式比较。

::: check chk:dcat-ext
1. 为什么对$\mathcal{A}$中的对象$A$和$B$，在$\mathsf{D}(\mathcal{A})$中每个态射$A \to B[-1]$都等于$0$？
2. 哪一个态射$A \to B[1]$来自分裂扩张？
3. 求$\mathsf{D}(\mathsf{Ab})$中$\mathbb{Z}/6 \to \mathbb{Z}[1]$的态射群，以及一个由生成元给出的扩张。
:::
