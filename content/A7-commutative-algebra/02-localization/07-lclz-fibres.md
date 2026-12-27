---
title: 余域和纤维
---

谱中的每个点都对应一个域。对于$\mathbb{Z}$，点$(p)$对应$\mathbb{F}_p$，点$(0)$对应$\mathbb{Q}$。局部化在每个素理想处构造出这个域，并由此得到映射$\varphi^*$的纤维（@prop:prsp-functorial）。

::: definition def:lclz-residue-field (素理想对应的剩余域)
设 $\mathfrak{p}$为 $A$中的一个素理想。素理想 $\mathfrak{p}$的**剩余域**是域 $k(\mathfrak{p}) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$，即局部环 $A_{\mathfrak{p}}$的剩余域。
:::

::: lean def:lclz-residue-field
:::

由@eq:lclz-quotient可知，$k(\mathfrak{p}) \cong (A/\mathfrak{p})_{\mathfrak{p}}$是整环$A/\mathfrak{p}$在$A \setminus \mathfrak{p}$的像处的局部化。这个像就是$A/\mathfrak{p}$的所有非零元组成的集合，因此$k(\mathfrak{p})$是$A/\mathfrak{p}$的分式域。对于极大理想$\mathfrak{m}$，整环$A/\mathfrak{m}$本身已经是域，且$k(\mathfrak{m}) = A/\mathfrak{m}$。对于$k[x, y]$，点$(x)$的剩余域是$k(y)$，点$(0)$的剩余域是$k(x, y)$。

::: definition def:lclz-fibre (环同态的纤维)
设$\varphi : A \to B$是环同态，$\mathfrak{p}$是$A$的素理想。环同态$\varphi$在$\mathfrak{p}$处的**纤维**是集合$(\varphi^*)^{-1}(\mathfrak{p})$，即$B$中满足$\varphi^{-1}(\mathfrak{q}) = \mathfrak{p}$的素理想$\mathfrak{q}$组成的集合。
:::

::: lean def:lclz-fibre
:::

::: theorem thm:lclz-fibre (纤维是一个谱)
设$\varphi : A \to B$为环同态，$\mathfrak{p}$为$A$的素理想。$B \otimes_A k(\mathfrak{p})$的素理想对应于$\varphi$在$\mathfrak{p}$上的纤维中的素理想，通过沿$B \to B \otimes_A k(\mathfrak{p})$的收缩得到。此双射保持包含关系。
:::

::: proof
令$S = A \setminus \mathfrak{p}$，$T = \varphi(S)$。由@sec:lclz-modules可知，作为环有$B \otimes_A A_{\mathfrak{p}} \cong T^{-1}B$。再在$A_{\mathfrak{p}}$上与$k(\mathfrak{p}) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$作张量积，得到
$$ B \otimes_A k(\mathfrak{p}) \cong T^{-1}B / \mathfrak{p}\, T^{-1}B . $$
由@thm:lclz-prime-correspondence可知，$T^{-1}B$的素理想与$B$中不包含$T$的素理想$\mathfrak{q}$一一对应。而$\mathfrak{q}$不包含$T$，恰好等价于$\varphi^{-1}(\mathfrak{q})$不包含$S$，也就是$\varphi^{-1}(\mathfrak{q}) \subseteq \mathfrak{p}$。由@prop:prsp-functorial可知，商的素理想就是包含$\mathfrak{p}T^{-1}B$的素理想$T^{-1}\mathfrak{q}$。由于$T^{-1}\mathfrak{q}$收缩为$\mathfrak{q}$，再由@thm:lclz-prime-correspondence可知，这恰好当$\varphi(\mathfrak{p}) \subseteq \mathfrak{q}$时成立，即当$\mathfrak{p} \subseteq \varphi^{-1}(\mathfrak{q})$时成立。两个条件合起来就是$\varphi^{-1}(\mathfrak{q}) = \mathfrak{p}$。
:::

::: lean thm:lclz-fibre
:::

对于商$B = A[x]/(g)$，纤维环是$k(\mathfrak{p})[x]/(\bar g)$。对于$\mathbb{Z} \to \mathbb{Z}[i] = \mathbb{Z}[x]/(x^2 + 1)$和素理想$p$，纤维环是$\mathbb{F}_p[x]/(x^2 + 1)$。共有三种情况（@fig:lclz-gaussian-fibres），它们正是@sec:prsp-opening中手工找到的那些点。

1. 在$p = 2$处，$x^2 + 1 = (x + 1)^2$。纤维是单点$(1 + i)$，纤维环$\mathbb{F}_2[x]/((x + 1)^2)$含有幂零元$x + 1$。
2. 在$p = 3$和$p = 7$处，$x^2 + 1$是不可约的。纤维是单点$(p)$，其剩余域为$\mathbb{F}_{p^2}$。
3. 在$p = 5$、$x^2 + 1 = (x - 2)(x - 3)$处，且由中国剩余定理，纤维环是$\mathbb{F}_5 \times \mathbb{F}_5$。纤维有两个点，$(2 + i) = (5, i - 3)$和$(2 - i) = (5, i - 2)$。情形$p = 13$类似，其根为$5$和$8$。

在$(0)$上，纤维环是$\mathbb{Q}[x]/(x^2 + 1) = \mathbb{Q}(i)$，只有一个点，即$\mathbb{Z}[i]$的零理想。

第一章中的平面$\operatorname{Spec}\mathbb{Z}[x]$就是这一类族。对于$\mathbb{Z} \to \mathbb{Z}[x]$，在$p$上的纤维环是$\mathbb{F}_p[x]$，因此纤维是直线$\operatorname{Spec}\mathbb{F}_p[x]$；在$(0)$上的纤维是$\operatorname{Spec}\mathbb{Q}[x]$。$\mathbb{Z}[i]$的纤维就是这些直线上含有$x^2 + 1$的点。

::: figure fig:lclz-gaussian-fibres {fig=a7-lclz-gaussian-fibres width=0.9}
$\operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$在五个素数上的纤维。在$2$上，一个点带有幂零元，画成带环的点。在$3$和$7$上，一个点的剩余域是$\mathbb{F}_{p^2}$，画成大而空心的点。在$5$和$13$上，纤维有两个点。
:::

同样的检验也适用于$\mathbb{Z}[\sqrt{d}] = \mathbb{Z}[x]/(x^2 - d)$，其中$d$不是平方数。下面的程序借助 A7 包`rings`中求根的程序`rings.Fibre`，把$x^2 - d$模$p$分解，并判断是哪一种情形。测试对$2, 3, 5, 7, 13$上的$\mathbb{Z}[i]$和$2, 3, 5, 7$上的$\mathbb{Z}[\sqrt{-5}]$运行它。

::: algorithm alg:lclz-fibre-quadratic ($\mathbb{Z} \to \mathbb{Z}[\sqrt{d}]$在$p$处的纤维)
输入：一个不是平方数的整数$d$，以及一个素数$p$。输出：分裂、惰性或分歧，并给出$x^2 - d$模$p$的根。

```go file=examples/A7/localize/localize.go region=fibre-quadratic
pts := rings.Fibre(0, -d, p) // the roots of x^2 - d in F_p, or one point -1 when there is none
switch {
case pts[0].Root < 0:
    return Fibre{Kind: "inert"} // x^2 - d is irreducible, the fibre ring is the field F_{p^2}
case pts[0].Double:
    return Fibre{Kind: "ramified", Roots: []int{pts[0].Root}, Nilpotent: true} // (x - r)^2 gives x - r nilpotent
default:
    return Fibre{Kind: "split", Roots: []int{pts[0].Root, pts[1].Root}} // F_p x F_p by the Chinese remainder theorem
}
```
:::

纤维可以是空的。映射$k[x] \to k[x, y]/(xy - 1)$把双曲线投影到直线（@fig:lclz-hyperbola）上。在点$(x - a)$处，纤维环是$k[y]/(ay - 1)$。对于$a \neq 0$，它是$k$，即单点$y = 1/a$。对于$a = 0$，它是$k[y]/(-1) = 0$，没有任何素理想。在每个其他素理想$\mathfrak{p}$处，$x$的类都是$k(\mathfrak{p})$中的单位，纤维环$k(\mathfrak{p})[y]/(\bar{x}y - 1) \cong k(\mathfrak{p})$给出一个点。所以$\varphi^*$的像是$D(x)$。

::: figure fig:lclz-hyperbola {fig=a7-lclz-hyperbola width=0.7}
直线上的双曲线$xy = 1$。在每条$a \neq 0$上，竖直线与曲线相交于一点。在$a = 0$上，竖直线不与曲线相交，纤维为空。
:::

::: check chk:lclz-fibres
1. 求$k(\mathfrak{p})$在$k[x, y]$中沿$\mathfrak{p} = (y - x^2)$处的值。
2. 描述$\mathbb{Z} \to \mathbb{Z}[\sqrt{-5}]$在$3$处的纤维。
3. 描述$k[x] \to k[x, y]/(y^2 - x)$在$(x - 1)$和$(x)$处的纤维，当$k$的特征不是$2$时。
:::
