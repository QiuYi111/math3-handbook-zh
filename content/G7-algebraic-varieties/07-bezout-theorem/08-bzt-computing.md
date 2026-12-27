---
title: 计算这些数字
---

## 七条规则作为程序

@thm:bzt-rules的证明是一个算法，但它假设这个数是有限的。程序事先并不知道这一点。@thm:bzt-bezout有助于解决这个问题：如果$f$和$g$的次数分别为$d$和$e$，且$i_p(f, g)$是有限的，则$i_p(f, g) \le de$。要看到这一点，将$f$和$g$除以它们的最大公因式。它在$p$处不是$0$，因此该数保持不变。然后对两个商使用该定理。

::: algorithm alg:bzt-number (原点处的交点数)
非零多项式 $f, g \in k[x, y]$ 的次数分别为 $d$ 和 $e$。输出：$i_0(f, g)$，一个整数或 $\infty$。

1. 填入$n = 0$。
2. 若$f(0, 0) \ne 0$或$g(0, 0) \ne 0$，则返回$n$。
3. 设$r$和$s$分别为$f(x, 0)$和$g(x, 0)$的次数，$-1$表示零多项式。若$r > s$，则交换$f$和$g$。
4. 若$r = s = -1$，则返回$\infty$。
5. 若$r = -1$，将$g(x, 0)$在$0$处的零点阶数加到$n$上，并将$f$替换为$f/y$。
6. 若$r \ge 0$，则将$g$替换为$g - cx^{s - r}f$，其中$c$消去$g(x, 0)$的首项。若结果为$0$，返回$\infty$。
7. 若$n > de$，则返回$\infty$。否则进入第2步。
:::

```go file=examples/G7/bezout/bezout.go region=number
n := 0
for n <= limit {
    if f[[3]int{}] != 0 || g[[3]int{}] != 0 { // a constant term
        return n
    }
    r, a := f.bottom() // the degree of f(x, 0) and its leading coefficient
    s, b := g.bottom() // the degree is -1 if y divides the polynomial
    if r > s {
        f, g, r, s, a, b = g, f, s, r, b, a
    }
    if r < 0 && s < 0 {
        return Infinite // y divides both
    }
    if r < 0 { // f = y f_1, and i(y, g) is the order of g(x, 0)
        n += g.order()
        f = f.shift(0, -1)
        continue
    }
    g = g.minus(f.shift(s-r, 0), b*inverse(a, p), p)
    if len(g) == 0 {
        return Infinite // f divides g
    }
}
return Infinite
```

第5步向$n$至少加上$1$。第6步使$r + s$减小，因此它不能无限多次连续发生。故算法终止。在第4步中，直线$y = 0$是公共分支，第6步的结果$0$意味着$f$整除$g$。其余步骤都遵循规则，故输出正确。

所有步骤都在系数域内进行，并且给出的数在包含它的代数闭域上保持不变。程序在$\mathbb{F}_p$上运行。对于另一个点，它先作坐标变换。在$\mathbb{F}_{101}$上，它求出$4$和$5$，即@ex:bzt-cusp-node中两个点的值；求出$14$，即@ex:bzt-fourteen的值；并求出$16$，即@pit:bzt-points的值。

## 一个结式给出所有数

@prop:bzt-resultant由一个西尔维斯特矩阵的行列式（A5，@exr:splf-sylvester）给出所有公共点的个数。

::: algorithm alg:bzt-resultant (用插值法求结式)
输入：$F$和$G$，它们是次数为$d, e \ge 1$、系数在$\mathbb{F}_p$中的型，其中$de < p$，且$[0 : 1 : 0]$在这两个型上均不为零。输出：满足$R = \operatorname{Res}_y(F, G)$的多项式$R(x, 1)$。

1. 对$a = 0, 1, \dots, de$，计算$F(a, y, 1)$与$G(a, y, 1)$的西尔维斯特矩阵的行列式。结果为$R(a, 1)$。
2. 求次数不超过$de$的多项式，使它取这些值。
:::

```go file=examples/G7/bezout/bezout.go region=resultant
values := make([]int, d*e+1)
for a := range values {
    values[a] = sylvester(f.column(a, d, p), g.column(a, e, p), p)
}
return interpolate(values, p)
```

第1步正确，因为$F$中$y^d$的系数和$G$中$y^e$的系数都是常数。所以矩阵的大小对所有$a$都相同。在第2步中，$a$这$de + 1$个数在$\mathbb{F}_p$中互不相同，因为$de < p$。

若$R = 0$，则两曲线有公共分支。否则，对每个$a \in \mathbb{F}_p$，将$R(x, 1)$尽可能多次地除以$x - a$。由此得到$R$在$[a : 1]$处的阶数，而它在$[1 : 0]$处的阶数是$de - \deg R(x, 1)$。剩下的因式在$\mathbb{F}_p$中无零点，对应于$\mathbb{P}^2(\mathbb{F}_p)$之外的公共点。

对于@ex:bzt-ellipses，程序返回$9(5x^2 - 4)^2$的系数。我们还用$\mathbb{F}_{101}$上次数为$1$到$4$的$100$对随机曲线测试了两个程序。规则给出$\mathbb{P}^2(\mathbb{F}_{101})$中公共点的数。对于结式，我们作坐标变换，直到它在$\mathbb{P}^1(\mathbb{F}_{101})$中各零点的阶数之和等于这些数。当没有位于$\mathbb{P}^2(\mathbb{F}_{101})$之外的公共点落在这类零点上时，就会出现这种情况。每个例子中$R$的次数都是$de$。

::: check chk:bzt-computing
1. 依照@alg:bzt-number进行$f = y^2 - x^2$和$g = y^2 - x^3$。
2. 按此做$f = x + xy$和$g = x + x^2$。如果跳过第7步会怎样？
3. $\mathbb{F}_{101}$上的两条二次曲线有结式$R(x, 1) = (x - 3)q(x)$，其中$q$在$\mathbb{F}_{101}$上不可约，次数为$3$。这两条二次曲线有多少个公共点？其中有多少个在$\mathbb{P}^2(\mathbb{F}_{101})$中？
:::
