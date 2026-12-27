---
title: 高斯整数
---

扩张$\mathbb{Z} \subseteq \mathbb{Z}[i]$是@sec:intx-going-up和@sec:intx-going-down中定理的模型。它是整的，因为$i$是$x^2 + 1$的根；又由@prop:intx-quadratic（取$d = -1$），$\mathbb{Z}[i]$是$\mathbb{Z}$在$\mathbb{Q}(i)$中的整闭包。A4求出了高斯素数（A4，@thm:ufd-gaussian-primes），@sec:lclz-fibres算出了纤维环$\mathbb{F}_p[x]/(x^2 + 1)$。本节用覆盖定理和不可比性来读同样的数据，并计算$p$上素理想的个数及其重数。

## 用理想表示的纤维

$(0)$上的纤维是单点$(0)$。非零素理想$\mathfrak{q}$∈$\mathbb{Z}[i]$包含某个$\alpha \ne 0$，于是整数$N(\alpha) = \alpha\bar\alpha \ne 0$属于$\mathfrak{q} \cap \mathbb{Z}$。所以$\mathfrak{q}$位于素理想$p$上，包含$p$，并且由@prop:intx-field应用于$\mathbb{F}_p \subseteq \mathbb{Z}[i]/\mathfrak{q}$可知它是极大理想。在素数$p$上，$\mathbb{Z}[i]$的素理想就是包含$p$的极大理想。下一命题把它们写成理想，并说明$p$如何分解成这些理想。对位于$p$上的素理想$\mathfrak{q}$，数论称$f = \dim_{\mathbb{F}_p} \mathbb{Z}[i]/\mathfrak{q}$为 *剩余次数*，称$e$为$\mathfrak{q}$在$(p)$中的指数，即 *分歧指数*。

::: proposition prop:intx-gaussian-fibres ($\mathbb{Z}[i]$中位于$p$上的素理想)
设 $p$为 $\mathbb{Z}$的一个素理想，用 $g$表示 $\mathbb{Z}[i]$在 $p$上的素理想的个数。

1. 当$p = 2$时，$2$上唯一的素理想是$\mathfrak{q} = (1 + i)$，且$(2) = \mathfrak{q}^2$，其中$\mathbb{Z}[i]/\mathfrak{q} \cong \mathbb{F}_2$。所以$e = 2$，$f = 1$，$g = 1$。
2. 对于$p \equiv 3 \pmod 4$，$p$上的唯一素理想是$(p)$，且$\mathbb{Z}[i]/(p) \cong \mathbb{F}_{p^2}$。所以$e = 1$，$f = 2$且$g = 1$。
3. 对于$p \equiv 1 \pmod 4$，选取$r$满足$r^2 \equiv -1 \pmod p$。$p$上的素理想是$\mathfrak{q}_1 = (p, i - r)$和$\mathfrak{q}_2 = (p, i + r)$。它们不同，$(p) = \mathfrak{q}_1 \mathfrak{q}_2$，且两个剩余域都是$\mathbb{F}_p$。因此$e = 1$，$f = 1$且$g = 2$。

在每种情形下都有$efg = 2 = [\mathbb{Q}(i) : \mathbb{Q}]$。
:::

::: proof
由A4，@prop:ufd-gaussian-mod-p，$\mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1)$，其中$i$映到$x$。$p$上的素理想对应于该环的素理想，即对应于$x^2 + 1$在$\mathbb{F}_p$上的首一不可约因式。因式$h$给出素理想$(p, h(i))$，其剩余域为$\mathbb{F}_p[x]/(h)$。

对于$p = 2$，$x^2 + 1 = (x - 1)^2$，因此该素理想是$(2, i - 1)$。由于$(1 + i)^2 = 2i$且$i - 1 = i(1 + i)$，这个理想是$(1 + i)$，且$(1 + i)^2 = (2)$。对于$p \equiv 3 \pmod 4$，$x^2 + 1$由A4无根，@lem:ufd-minus-one-square，因此它是不可约的，商环是一个有$p^2$个元素的域。

对于$p \equiv 1 \pmod 4$，由A4知@lem:ufd-minus-one-square，$x^2 + 1 = (x - r)(x + r)$在$\mathbb{F}_p$上有根$r$。这些根互不相同，因为$p$是奇数且$r \not\equiv 0$。积$\mathfrak{q}_1 \mathfrak{q}_2$由$p^2$、$p(i + r)$、$p(i - r)$和$(i - r)(i + r) = -(1 + r^2)$生成。这些都是$p$的倍数，因为$p$整除$1 + r^2$。它还包含$p(i + r) - p(i - r) = 2rp$和$p^2$。由于$2r$与$p$互素，存在整数$u$和$v$使$1 = 2ru + pv$，所以$p = u \cdot 2rp + v \cdot p^2$属于$\mathfrak{q}_1 \mathfrak{q}_2$。因此$\mathfrak{q}_1 \mathfrak{q}_2 = (p)$。
:::

::: lean prop:intx-gaussian-fibres
:::

对于$p = 5$取$r = 2$。于是$\mathfrak{q}_1 = (5, i - 2) = (2 - i)$，因为$5 = (2 - i)(2 + i)$且$i - 2 = -(2 - i)$。同样地$\mathfrak{q}_2 = (5, i + 2) = (2 + i)$。A4将$5 = (2 + i)(2 - i)$写成元素的乘积。这里同样的乘积是$(5) = \mathfrak{q}_1 \mathfrak{q}_2$，即理想的乘积，第10章把这一结论推广到理想可分解而元素不可分解的环。

计数$efg = 2$是有原因的。环$\mathbb{Z}[i]/(p)$的$\mathbb{F}_p$-维数为2，因为$1$和$i$构成$\mathbb{Z}[i]$的一组$\mathbb{Z}$-基。分裂情形下，中国剩余定理（A4，@thm:rcrt-crt）给出$\mathbb{Z}[i]/(p) \cong \mathbb{Z}[i]/\mathfrak{q}_1 \times \mathbb{Z}[i]/\mathfrak{q}_2$，维数为$1 + 1$。分歧情形下，链$\mathfrak{q}^2 \subset \mathfrak{q} \subset \mathbb{Z}[i]$有两步，每步的维数为$1$。

## 高斯整数的谱在Z的谱上的情形

@fig:intx-gaussian按Mumford的风格把$\operatorname{Spec}\mathbb{Z}[i]$画成$\operatorname{Spec}\mathbb{Z}$上的曲线。后两节的每一部分在图中都能看到，只是没有画出一般点$(0)$。

- 覆盖性质（@thm:intx-lying-over）：$\operatorname{Spec}\mathbb{Z}$的每个点上方都有一个点，所以该映射是满射。
- 不可比性（@prop:intx-incomparability）：$p$上方的点都是极大点，且任意两个都不包含彼此。
- 上行与下行：链$(0) \subset (p)$对每个位于$p$上方的$\mathfrak{q}$提升为$(0) \subset \mathfrak{q}$。下行性质由@thm:intx-going-down成立，因为$\mathbb{Z}$是整闭的。
- 维数（@cor:intx-dimension）：$\dim \mathbb{Z}[i] = \dim \mathbb{Z} = 1$。

在素数$p \equiv 1 \pmod 4$处，曲线有两个分离的点。两片在$2$处相接，此时纤维环$\mathbb{F}_2[x]/((x + 1)^2)$含有一个幂零元。在素数$p \equiv 3 \pmod 4$处，两片经过同一个点。该点的剩余域有$p^2$个元素，因此它在$\mathbb{F}_p$上的次数为$2$。一般点$(0)$位于$\operatorname{Spec}\mathbb{Z}$的一般点之上，其剩余域为$\mathbb{Q}(i)$，在$\mathbb{Q}$上的次数为2。

::: figure fig:intx-gaussian {fig=a7-intx-gaussian width=0.95}
$\operatorname{Spec}\mathbb{Z}[i]$在$\operatorname{Spec}\mathbb{Z}$上作为二重覆盖。两片在$2$处相接，此处$(2) = (1 + i)^2$。在$3$、$7$和$11$处，两片经过一个大点，其剩余域为$\mathbb{F}_{p^2}$。在$5$和$13$处，两片各有两个点，分别为$(2 \pm i)$和$(3 \pm 2i)$。在标出的素数之间，这些曲线没有意义。
:::

下面的程序按照证明中的做法，从$x^2 + 1$模$p$的根读出纤维。它返回根$r$，每个根对应素理想$(p, i - r)$，并给出$e$、$f$和$g$。测试对所有小于$30$的素数运行该程序，并检验$2$是分歧的，$3$是惰性的，$5$是分裂的，其根为$2$和$3$。

::: algorithm alg:intx-fibre ($\mathbb{Z}[i]$中位于$p$上方的素理想)
输入：一个素数$p$。输出：分裂、惰性或分歧，$x^2 + 1$模$p$的根$r$，以及$e$、$f$和$g$。

```go file=examples/A7/integral/integral.go region=fibre
pts := rings.Fibre(0, 1, p) // the roots of x^2 + 1 in F_p, or one point with Root -1 when there is none
switch {
case pts[0].Root < 0:
    return Over{Kind: "inert", E: 1, F: 2, G: 1} // the fibre ring F_p[x]/(x^2 + 1) is a field of p^2 elements
case pts[0].Double:
    r := pts[0].Root // x^2 + 1 = (x - r)^2: (p) = (p, i - r)^2
    return Over{Kind: "ramified", Roots: []int{r}, E: 2, F: 1, G: 1}
default:
    r, s := pts[0].Root, pts[1].Root // (p) = (p, i - r)(p, i - s), two primes with residue field F_p
    return Over{Kind: "split", Roots: []int{r, s}, E: 1, F: 1, G: 2}
}
```
:::

::: check chk:intx-gaussian
1. 把$\mathbb{Z}[i]$中位于$13$上方的两个素理想写成$(13, i - r)$，并求出它们的生成元$a + bi$。
2. 证明$(3)$不能表示为$\mathbb{Z}[i]$的两个真理想之积。
3. 在$\mathbb{Z}[\sqrt{-5}]$中，由$x^2 + 5$模$p$的分解，求出$g$和$f$在$7$上方和在$11$上方的值。
:::
