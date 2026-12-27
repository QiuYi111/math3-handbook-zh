---
title: 余维
---

$V/W$的维数衡量 $V$中有多少部分在 $W$之外。它有自己的名称，因为即使 $V$和 $W$是无限维的，它也可以是有限的。

::: definition def:quo-codimension (余维)
子空间 $W$（$V$的子空间）的**余维数**是 $\operatorname{codim} W = \dim V/W$。
:::

::: lean def:quo-codimension
:::

当 $V$有限维时，由 @thm:quo-dimension得 $\operatorname{codim} W = \dim V - \dim W$。$\mathbb{R}^3$中的直线余维数为 2，平面余维数为 1，$\{0\}$的余维数为 3。余维数计算的是从 $V$中切出 $W$所需的独立线性条件个数，而维数计算的是 $W$内的自由参数个数。

## 无限维空间中的有限余维数

在无限维空间中，公式$\dim V - \dim W$没有意义，但余维数仍可以很小。

::: example ex:quo-polys-vanishing (给定函数值的多项式)
在 $V = \mathbb{R}[x]$中，设 $W$是所有满足 $p(1) = p(2) = p(3) = 0$的多项式。$p \mapsto (p(1), p(2), p(3))$是从 $V$到 $\mathbb{R}^3$的映射，它是线性的，核为 $W$，且是满射。多项式 $(x - 2)(x - 3)/2$映到 $(1, 0, 0)$；同样，二次多项式也给出 $(0, 1, 0)$和 $(0, 0, 1)$。所以 $V/W \cong \mathbb{R}^3$，且 $\operatorname{codim} W = 3$，尽管 $W$是无限维的。
:::

这个例子可以推广。若 $W$是到一个满射的线性映射 $F^k$的核，则 $\operatorname{codim} W = k$由 @thm:quo-first-isomorphism得出。反之，余维数为 $k$的子空间是映射 $V \to V/W \cong F^k$的核。所以，在任意维数下，余维数为 $k$的子空间恰好是 $k$个线性方程的解集。

## 多项式模另一个多项式

设$p$是$F$上次数为$d \geq 1$的多项式，令$(p)$是它的倍数$p g$（$g \in F[x]$）组成的集合。它是$F[x]$的子空间。带余除法把$F[x]$中每个$a$写成$a = p g + r$，其中$\deg r < d$，且余式$r$是唯一的。

::: proposition prop:quo-polys-mod-p (模 p 的多项式)
陪集$1 + (p), x + (p), \dots, x^{d-1} + (p)$构成$F[x]/(p)$的一组基。因此$\operatorname{codim} (p) = \deg p$。
:::

::: proof
陪集 $a + (p)$等于 $r + (p)$，其中 $r$是 $a$的余数，因此 $1, x, \dots, x^{d-1}$的陪集张成。若 $\sum_{i<d} c_i x^i$在 $(p)$中，则它是 $p$的倍数，次数小于 $d$，所以它为 0，所有 $c_i$均为 0。
:::

::: lean prop:quo-polys-mod-p
:::

余数是$a$对$(p)$的正规形式：它起到@alg:quo-normal-form的作用。Go代码通过用$p$的倍数消去$a$的最高次项，直到次数小于$d$。系数从常数项开始存储，`inv`是$p$的首项系数的逆元。

```go file=examples/A2/quotient/quotient.go region=polyrem
for k := len(r) - 1; k >= d; k-- {
    if f.IsZero(r[k]) {
        continue
    }
    c := f.Neg(f.Mul(r[k], inv)) // subtract (r_k / p_d) x^(k-d) p
    for i := 0; i <= d; i++ {
        r[k-d+i] = f.Add(r[k-d+i], f.Mul(c, p[i]))
    }
}
```

对于$p = x^2 + 1$除以$\mathbb{R}$，商域的基为$1 + (p)$、$x + (p)$和$x^2 + (p) = -1 + (p)$。余类的乘积在这里也良定义，因为$(p)$对任何多项式乘法封闭，且$\mathbb{R}[x]/(x^2 + 1)$是$\mathbb{C}$的一个复制品，其中$x + (p)$是$i$。第五章使用$F[x]/(p)$与$p$作为算子的最小多项式。在$\mathbb{F}_2$上，对$x^2 + x + 1$的商是具有四个元素的域，即@exr:fld-four-elements，其中$x + (x^2 + x + 1)$是$a$。

## 超平面与链

余维数为 1 的子空间是过原点的超平面。由上面的论证，在任意维数下，它们恰好是非零线性映射 $V \to F$的核。第 3 章研究这些映射，即线性泛函，并证明：超平面确定它的泛函，直到相差一个非零因子。

余维数沿子空间链相加。若 $U \subseteq W \subseteq V$，则由 @thm:quo-third-isomorphism得 $(V/U)/(W/U) \cong V/W$，于是
$$ \operatorname{codim}_V U = \operatorname{codim}_V W + \operatorname{codim}_W U . $$ {#eq:quo-codim-add}
这里$\operatorname{codim}_V U$是$U$在$V$中的余维数。@thm:quo-dimension的基表明，对空间$X$的每一个子空间$Y$，都有$\dim X = \dim Y + \dim X/Y$，以基数计。将其应用于$X = V/U$和$Y = W/U$，它们的维数为$\operatorname{codim}_W U$。

::: check chk:quo-codimension
1. 在 $\mathbb{R}[x]$中满足 $p(0) = p'(0) = 0$的多项式 $p$的集合，余维数是多少？
2. 求 $x^4 + x + 1$模 $x^2 + 1$在 $\mathbb{R}$上的余数，并把 $x^4 + x + 1 + (x^2 + 1)$用 @prop:quo-polys-mod-p的基表示。
:::
