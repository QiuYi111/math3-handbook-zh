---
title: 环中的分数
---

设$R$是整环，$S$是乘法集且$0 \notin S$。A4在$\operatorname{Frac} R$中构造了分数环$S^{-1}R$（A4，@def:idom-ring-of-fractions）。此时$a/s = b/t$当且仅当$at = bs$。有零因子时，这条规则不成立。在$\mathbb{Z}/6$中取$S = \{1, 2, 4\}$，即$2$的幂。一旦$2$成为单位，按开头的说明就有$3/1 = 0/1$，但$3 \cdot 1 \neq 0 \cdot 1$。分数$3/1$变为零，因为$2 \cdot 3 = 0$与$2 \in S$相乘得零。所以规则必须允许从$S$中取出一个因子。

::: definition def:lclz-localization (环的局部化)
设$A$为一个环，$S$是$A$的一个乘法集（A4，@def:idom-multiplicative-set）。在$A \times S$上定义$(a, s) \sim (b, t)$，当
$$ u(at - bs) = 0 \quad \text{for some } u \in S . $$ {#eq:lclz-equivalence}
**环的局部化** $A$ 在 $S$ 上是集合 $S^{-1}A$，由若干对的等价类 $a/s$ 构成，其中
$$ \frac{a}{s} + \frac{b}{t} = \frac{at + bs}{st} , \qquad \frac{a}{s} \cdot \frac{b}{t} = \frac{ab}{st} . $$
映射 $\iota : A \to S^{-1}A$、$a \mapsto a/1$是标准映射。
:::

::: lean def:lclz-localization
:::

这是 A6（@def:injf-localized-module）在 $M = A$上的局部化模，带有乘积。该关系是传递的：如果 $u(at - bs) = 0$且 $v(bw - ct) = 0$，则
$$ uvt(aw - cs) = vw \cdot u(at - bs) + us \cdot v(bw - ct) = 0 , $$
且$uvt \in S$。形式相同的计算表明，该乘积不依赖于配对的选择，环公理成立，因为它们在$A$中成立。零元是$0/1$，单位元是$1/1$。

有两个事实立刻可以得出。首先，$a/1 = 0$当且仅当$ua = 0$对某个$u \in S$成立，所以
$$ \ker \iota = \{ a \in A : ua = 0 \text{ for some } u \in S \} . $$ {#eq:lclz-kernel}
所以当$S$没有零因子时，$\iota$是单射的，如同A4中所示。其次，$S^{-1}A = 0$当且仅当$0 \in S$，因为$1/1 = 0/1$意味着$u = 0$对某个$u \in S$成立。对于$\mathbb{Z}/6$和$S = \{1, 2, 4\}$，@eq:lclz-kernel给出$\ker \iota = \{0, 3\}$。

每一个$\iota(s)$都是一个单位，其逆元为$1/s$。下一个定理说明$S^{-1}A$是具有这一性质的最经济的环。

::: theorem thm:lclz-universal (泛性质)
设$\varphi : A \to B$为一个环同态，使得对任意$s \in S$，$\varphi(s)$均为$B$中的单位。存在唯一的环同态$\psi : S^{-1}A \to B$，满足$\psi \circ \iota = \varphi$，且$\psi(a/s) = \varphi(a)\varphi(s)^{-1}$。
:::

::: proof
若$\psi$存在，则$\psi(a/s)\varphi(s) = \psi(a/s)\psi(s/1) = \psi(a/1) = \varphi(a)$，因此$\psi$是给定的公式。它是有定义的：若$u(at - bs) = 0$，则$\varphi(u)(\varphi(a)\varphi(t) - \varphi(b)\varphi(s)) = 0$。由于$\varphi(u)$、$\varphi(s)$和$\varphi(t)$是单位，故$\varphi(a)\varphi(s)^{-1} = \varphi(b)\varphi(t)^{-1}$。该公式保持和与积，因为$\varphi$成立。
:::

::: lean thm:lclz-universal
:::

所以具有泛性质的环在同构意义下就是$S^{-1}A$，而且同构唯一。例如，商映射$\mathbb{Z}/6 \to \mathbb{Z}/3$把$2$送到一个单位，因此它经$S^{-1}(\mathbb{Z}/6)$分解，而@exr:lclz-z6说明这个分解是同构。

::: algorithm alg:lclz-fraction ($\mathbb{Z}/n$的局部化中的分数)
输入：$n \ge 1$和$g_1, \dots, g_r$，它们是$\mathbb{Z}/n$中的元素。输出：它们生成的乘法集$S$，以及$\iota$的核$K$，它决定两个分数是否相等。

1. 从$S = \{1\}$开始。当某些乘积$sg_i$与$s \in S$不在$S$中时，将其加入。
2. 当$sa = 0$成立时，将$a$代入$K$，其中$s \in S$为某个量。
3. 比较 $a/s$ 和 $b/t$，检验是否 $at - bs \in K$。
:::

第三步是@eq:lclz-equivalence：$u(at - bs) = 0$对于某个$u \in S$说明了$at - bs \in K$。第一步的循环停止，因为$S$在有限集合内增长。

```go file=examples/A7/localize/localize.go region=fraction
r := &Ring{N: n, S: make([]bool, n), Killed: make([]bool, n)}
r.S[mod(1, n)] = true
for grew := true; grew; { // close S under products with the generators
    grew = false
    for s := 0; s < n; s++ {
        for _, g := range gens {
            if t := mod(s*g, n); r.S[s] && !r.S[t] {
                r.S[t], grew = true, true
            }
        }
    }
}
for a := 0; a < n; a++ {
    for s := 0; s < n; s++ {
        if r.S[s] && mod(s*a, n) == 0 {
            r.Killed[a] = true // a lies in the kernel of Z/n -> S^{-1}(Z/n)
        }
    }
}
```

`examples/A7/localize/localize_test.go`中的测试发现，$\mathbb{Z}/6$在$2$倒置后有$3$类，分别为$1/2 = 2$，且$\mathbb{Z}/8$在$2$倒置后仅有一类。

::: pitfall
典范映射未必是单射，且$S^{-1}A$可能等于$0$。分数$a/s$等于$0$，是因为有某个$u \in S$使$a$变为零，而不是因为$a = 0$。在$\mathbb{Z}/8$中取$S = \{1, 2, 4, 0\}$时，每个分数都等于$0$。
:::

::: example ex:lclz-axes-away (零除数的逆元)
设$A = k[x, y]/(xy)$是两条坐标轴的环，且$S = \{1, x, x^2, \dots\}$。因为$x \cdot y = 0$且$x \in S$，由@eq:lclz-kernel可知$y$在核中。把$y$映为零的映射$A \to k[x, x^{-1}]$把$x$送到一个单位，因此由@thm:lclz-universal得到映射$S^{-1}A \to k[x, x^{-1}]$。这个映射是满射。分数$a/x^n$映为$0$当且仅当$a \in (y)$，此时有$xa = 0$，所以这个映射是同构。几何上，把$x$取倒数就是去掉使$x$为零的点。两条坐标轴剩下的部分是去掉原点的$x$轴。
:::

::: check chk:lclz-opening
1. 在$\mathbb{Z}/12$中令$S = \{1, 3, 9\}$。求$\iota$的核。
2. $\mathbb{Z} \to \mathbb{Z}[\tfrac12]$是否是单射的？为什么？
3. 在$\mathbb{Z}/6$中取$S = \{1, 2, 4\}$，证明$1/2 = 2/1$。
:::
