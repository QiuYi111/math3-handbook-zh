---
title: 没有极限的导数
---

## 一个平方为零的数

设$A$为一个环。在对偶数$A[\varepsilon]$中，有$\varepsilon^2 = 0$（@def:aff-thickening）。所以$(a + \varepsilon)^m = a^m + ma^{m - 1}\varepsilon$，因为二项式定理中其余各项都含有$\varepsilon^2$。对于多项式$f \in A[x]$，令$f'$为把每个$x^m$换成$mx^{m - 1}$所得的多项式。求和，得到
$$ f(a + b\varepsilon) = f(a) + f'(a)\,b\,\varepsilon \qquad (a, b \in A) . $$ {#eq:smo-dual}
这是泰勒公式，在这里它是精确的。它在任何环上都成立，包括$A$中$m = 0$的情形。

::: algorithm alg:smo-dual (用对偶数求导数)
*输入：* 系数在$\mathbb{Z}/m$中的多项式$f = c_0 + c_1x + \dots + c_dx^d$，以及$a \in \mathbb{Z}/m$。*输出：*$f(a)$和$f'(a)$。

1. 将$r = 0$代入$(\mathbb{Z}/m)[\varepsilon]$。
2. 对于$i = d, d - 1, \dots, 0$，用$r \cdot (a + \varepsilon) + c_i$代替$r$。
3. 返回$r = f(a) + f'(a)\varepsilon$的两部分。
:::

*为什么正确。* 第1步和第2步是对$f(a + \varepsilon)$使用霍纳法则，而@eq:smo-dual给出结果。程序中不出现任何导数公式。

```go file=examples/G13/smooth/smooth.go region=dual
// Dual is the number A + B e over Z/m, where e^2 = 0.
type Dual struct{ A, B int }

// Taylor returns f(a + e) for f = c[0] + c[1] x + c[2] x^2 + ... over Z/m. The numbers a and c[i] lie between 0 and m-1.
func Taylor(c []int, a, m int) Dual {
    var r Dual
    for i := len(c) - 1; i >= 0; i-- {
        r = Dual{(r.A*a + c[i]) % m, (r.A + r.B*a) % m} // r (a + e) + c[i]
    }
    return r
}
```

对于图@fig:smo-opening，程序在$\mathbb{F}_5$上返回$f(2 + \varepsilon) = 3 + 4\varepsilon$。

## 曲线的切向量

设$k$为域，$g \in k[x, y]$，而$(a, b)$是曲线$g = 0$上坐标为$k$中元素的一点。从$\operatorname{Spec} k[\varepsilon]$出发、以$(a, b)$为起点的到该曲线的态射，是$g = 0$的一个解$(a + u\varepsilon, b + v\varepsilon)$。由@eq:smo-dual，这对每个变量都意味着
$$ \frac{\partial g}{\partial x}(a, b)\,u + \frac{\partial g}{\partial y}(a, b)\,v = 0 . $$ {#eq:smo-tangent}
所以某点处的切向量构成一个向量空间，其维数为$1$或$2$。当两个导数在该点都为零时，维数恰好为$2$。

::: example ex:smo-tangent-line (一条在每一点都有切线的曲线)
设$g = y^2 - x^3 + x$。导数为$1 - 3x^2$和$2y$。设$k$的特征不同于$2$，并设两个导数在$(a, b)$处都为零。则$b = 0$，所以$a \in \{0, 1, -1\}$。但$1 - 3a^2$在那里是$1$或$-2$，不是$0$。所以曲线$y^2 = x^3 - x$在每一点都有切线，坐标为$k$中的元素。

在特征$2$下，导数为$1 + x^2 = (1 + x)^2$和$0$。它们在$(1, 0)$处为零，且该点在曲线上。在那里，每个向量$(u, v)$都是切向量。
:::

坐标是整数，所以曲线定义在$\mathbb{Z}$上，并且每个素数上各有一条曲线。素数$2$与其他素数不同。我们的目标是建立一种语言，使这一点成为关于单个态射$X \to \operatorname{Spec}\mathbb{Z}$的陈述。为此，我们需要在选定点之前先得到函数的导数。

::: check chk:smo-opening
1. 在$\mathbb{Z}/6$上对$f = x^4 + x$计算$f(1 + \varepsilon)$。$f'(1)$是多少？
2. 设$k$的特征为$p$。对哪些$u$，有$(a + u\varepsilon)^p = a^p$？
3. 求$xy = 0$在$(0, 0)$及$(1, 0)$处的切向量。
4. 多项式$x^5 - x$和$0$在$\mathbb{F}_5$上取相同的值。它们的导数相同吗？
:::
