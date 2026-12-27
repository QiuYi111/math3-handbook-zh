---
title: 多项式环
---

第1章已经认识了系数在交换环$R$中的多项式环$R[x]$，以及乘法法则@eq:rng-poly-product。本节将把定义写得更精确，并研究$R[x]$中多项式的次数、单位元和同态。在本章中，每个环都是交换环，且$1$。

## 多项式作为序列

字母$x$是什么？在学校里，它代表一个数。但在$\mathbb{F}_p$上，由费马小定理（@cor:idom-fermat），多项式$x^p - x$在每个点处都为零，而我们并不希望$x^p - x$是零多项式。所以，多项式不是函数。它是它的系数列表。

::: definition def:pring-polynomial-ring (多项式环)
设$R$是交换环。**多项式环**$R[x]$是由$R$中元素组成的序列$(a_0, a_1, a_2, \dots)$的集合，其中只有有限多个$a_i \neq 0$。加法逐项进行。$(a_i)$和$(b_j)$的乘积是$(c_k)$，其系数满足
$$ c_k = \sum_{i + j = k} a_i b_j = a_0 b_k + a_1 b_{k-1} + \dots + a_k b_0 . $$
:::

::: lean def:pring-polynomial-ring
:::

环公理直接验证即可。每个$c_k$的和是有限的，且至多有限多个$c_k$非零。零元是$(0, 0, \dots)$，单位元是$(1, 0, 0, \dots)$。对于结合律，$(fg)h$和$f(gh)$中索引为$k$的系数，是$a_i b_j c_l$对$i + j + l = k$的求和。乘法可交换，因为$R$可交换。

设$x = (0, 1, 0, 0, \dots)$。乘法法则给出$x^n = (0, \dots, 0, 1, 0, \dots)$，其中$1$位于索引$n$处。如第1章那样，把$R$中的$a$对应为$(a, 0, 0, \dots)$。那么
$$ (a_0, a_1, \dots, a_m, 0, \dots) = a_0 + a_1 x + \dots + a_m x^m , $$
我们就回到了通常的记法。两个多项式相等，当且仅当它们的系数相同。定义中的乘积正是规则@eq:rng-poly-product。@fig:pring-coefficients以表格形式展示它。

::: figure fig:pring-coefficients {fig=a4-pring-coefficients width=0.85}
乘积$(1 + 2x + 3x^2)(4 + 5x)$。左图：第一个因式的系数沿顶部排列，第二个因式的系数沿侧边排列，每个格中填入其行、列对应系数的乘积。右图：虚线之间倾斜带内的和给出乘积的系数$4, 13, 22, 15$。
:::

::: example ex:pring-coefficients (用表格做乘法)
在$\mathbb{Z}[x]$中，$(1 + 2x + 3x^2)(4 + 5x)$的系数为
$$ c_0 = 1 \cdot 4 = 4, \quad c_1 = 1 \cdot 5 + 2 \cdot 4 = 13, \quad c_2 = 2 \cdot 5 + 3 \cdot 4 = 22, \quad c_3 = 3 \cdot 5 = 15 . $$
在$(\mathbb{Z}/6)[x]$中，同一个乘积为$4 + x + 4x^2 + 3x^3$。在$(\mathbb{Z}/5)[x]$中，它为$4 + 3x + 2x^2$，次数下降，因为首项系数$15$模$5$等于$0$。
:::

包`zpoly`把$\mathbb{Z}$上的多项式按系数切片存储，常数项在前。这些系数是包`math/big`中的整数，因此乘积不会溢出。该乘法就是定义中的双重循环：

```go file=examples/A4/zpoly/zpoly.go region=mul
// Mul returns f g. The coefficient of x^k in f g is the sum of a_i b_j over
// i + j = k, the convolution of the two rows of coefficients.
func (f Poly) Mul(g Poly) Poly {
    if f.IsZero() || g.IsZero() {
        return Zero()
    }
    c := make([]*big.Int, len(f.c)+len(g.c)-1)
    for k := range c {
        c[k] = new(big.Int)
    }
    t := new(big.Int)
    for i, a := range f.c {
        for j, b := range g.c {
            c[i+j].Add(c[i+j], t.Mul(a, b))
        }
    }
    return Poly{trim(c)}
}
```

## 次数与单位

非零多项式$f = a_0 + \dots + a_m x^m$当$a_m \neq 0$时，其次数为$m$，$a_m$是它的首项系数。当首项系数为$1$时，称该多项式为首一多项式。我们规定零多项式没有次数。包中用$-1$表示它。

::: proposition prop:pring-degree (和与积的次数)
设$f$和$g$是$R[x]$中的非零多项式，首项系数分别为$a$和$b$。

1. 如果 $f + g \neq 0$，那么 $\deg(f + g) \leq \max(\deg f, \deg g)$。
2. 若$fg \neq 0$，则$\deg(fg) \leq \deg f + \deg g$。$fg$中$x^{\deg f + \deg g}$的系数是$ab$。
3. 若$ab \neq 0$，则$\deg(fg) = \deg f + \deg g$。当$R$是域时，对所有非零$f$和$g$成立，且此时$R[x]$是域。
:::

::: proof
设$m = \deg f$，$n = \deg g$。在$f$和$g$中，索引高于$\max(m, n)$的系数都为零，所以在$f + g$中也为零。在乘积中，$c_k$是满足$i + j = k$的项$a_i b_j$之和。对$k > m + n$，每项都有$i > m$或$j > n$，因此为零。对$k = m + n$，唯一可能非零的项是$a_m b_n = ab$。这给出第1部分和第2部分。第3部分由第2部分推出。若为整环，则当$a \neq 0$且$b \neq 0$时，$ab \neq 0$成立，因此$fg \neq 0$。
:::

::: lean prop:pring-degree
:::

在含有零因子的环上，次数可能下降：在$(\mathbb{Z}/6)[x]$中，$(2x + 1)(3x + 1) = 6x^2 + 5x + 1 = 5x + 1$。

::: proposition prop:pring-units (多项式环中的单位)
设$R$是整环。那么$R[x]$的单位是常数多项式$a$，其中$a \in R^{\times}$。所以$R[x]^{\times} = R^{\times}$。
:::

::: proof
$R$的单位$a$也是$R[x]$的单位，且逆元相同。反过来，设$R[x]$中满足$fg = 1$。那么$f \neq 0$且$g \neq 0$，由@prop:pring-degree得$\deg f + \deg g = \deg 1 = 0$。所以$f = a$和$g = b$都是常数，且$ab = 1$在$R$中成立。
:::

::: lean prop:pring-units
:::

所以$\mathbb{Z}[x]$的单位是$\pm 1$，$F[x]$的单位是非零常数，如A2。整环条件是必要的：第1章在$(\mathbb{Z}/4)[x]$中找到了$(2x + 1)^2 = 1$。@exr:pring-nilpotent-units对每个交换环$R$找出$R[x]$的全部单位。

## 从多项式环出发的映射

从$R[x]$出发的同态由它在$R$上的作用以及$x$的像决定。而$x$的像可以任取。

::: proposition prop:pring-universal (\(R[x]\) 的泛性质)
设$\varphi : R \to S$是交换环的同态，$s \in S$。恰有一个环同态$\Phi : R[x] \to S$满足：对$a \in R$有$\Phi(a) = \varphi(a)$，且$\Phi(x) = s$。即
$$ \Phi(a_0 + a_1 x + \dots + a_m x^m) = \varphi(a_0) + \varphi(a_1) s + \dots + \varphi(a_m) s^m . $$
:::

::: proof
具有这两条性质的同态$\Phi$是$\Phi(a_i x^i) = \Phi(a_i)\Phi(x)^i = \varphi(a_i) s^i$，并且它保持加法。所以它必定由这个公式给出，而且至多只有一个。现在用这个公式定义$\Phi$。它保持加法，并且$\Phi(1) = \varphi(1) = 1$。对于$f = \sum a_i x^i$与$g = \sum b_j x^j$的乘积，
$$ \Phi(f)\Phi(g) = \sum_{i, j} \varphi(a_i)\varphi(b_j) s^{i + j} = \sum_k \Big( \sum_{i + j = k} \varphi(a_i b_j) \Big) s^k = \Phi(fg) . $$
第一步使用了$s^i \varphi(b_j) = \varphi(b_j) s^i$，因此需要$S$具有交换性。
:::

::: lean prop:pring-universal
:::

当$\varphi$清楚时，我们用$f(s)$表示$\Phi(f)$。该命题给出本卷中的大部分同态。

::: example ex:pring-universal (由x的取值定义的映射)
1. 对$c \in R$，映射$R[x] \to R$，$f \mapsto f(c)$，就是在$c$处求值（第1章）。这里$S = R$，$\varphi$是恒等映射，且$s = c$。
2. 模素数的约化$p$是将每个系数约化的一个映射$\mathbb{Z}[x] \to \mathbb{F}_p[x]$。这里$\varphi : \mathbb{Z} \to \mathbb{F}_p[x]$表示约化，且$s = x$。我们用$\bar f$表示$f$的像。@sec:pring-gauss-lemma使用了这个映射。
3. 从$R[x]$到$R[x]$的映射$f(x) \mapsto f(x + 1)$来自$s = x + 1$。映射$f(x) \mapsto f(x - 1)$可以撤销它，因此它是$R[x]$的一个自同构。第六章用它来检验多项式是否不可约。
4. 映射 $\mathbb{Z}[x] \to \mathbb{C}$ 伴随 $x \mapsto i$，其像为 $\mathbb{Z}[i]$。其核为 $(x^2 + 1)$，因此由第一同构定理（@thm:rquo-first-isomorphism）得 $\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$。
:::

::: check chk:pring-polynomials
1. 计算 $(2 + x + 3x^2)(1 + 4x)$ 在 $\mathbb{Z}[x]$、在 $(\mathbb{Z}/6)[x]$ 和 在 $(\mathbb{Z}/3)[x]$ 中的值，并给出每个乘积的次数。
2. 求一个关于$(\mathbb{Z}/9)[x]$的次数为$1$的多项式，使其为单位元。
3. 让$\Phi : \mathbb{Q}[x] \to \mathbb{R}$将$x$映射到$\sqrt 2$。$x^2 - 2$在核中吗？$x - 2$呢？
:::
