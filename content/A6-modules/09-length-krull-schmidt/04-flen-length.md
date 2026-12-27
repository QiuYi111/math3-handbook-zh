---
title: 长度
---

## 长度具有可加性

::: theorem thm:flen-length-additive (长度具有可加性)
设$0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$是模的短正合序列。则$B$具有有限长度，当且仅当$A$和$C$具有有限长度，此时
$$ \ell(B) = \ell(A) + \ell(C) . $$ {#eq:flen-additive}
:::

::: proof
设$N = f(A) = \ker g$。则$N \cong A$，且由第一同构定理$B/N \cong C$。把@thm:flen-finite-length和@prop:flen-extension用于两个链条件，可知$B$具有有限长度，当且仅当$N$和$B/N$具有有限长度。

设$N = N_0 \supset \dots \supset N_r = 0$和$B/N = Q_0 \supset \dots \supset Q_s = 0$为复合级数。由对应关系，$Q_i = P_i/N$对子模$B = P_0 \supset \dots \supset P_s = N$，以及$P_{i-1}/P_i \cong Q_{i-1}/Q_i$由第三同构定理得出。所以
$$ B = P_0 \supset \dots \supset P_s = N_0 \supset \dots \supset N_r = 0 $$
是$B$的一个composition系列，长度为$s + r = \ell(C) + \ell(A)$。
:::

::: lean thm:flen-length-additive
:::

$B$的合成因子就是$A$的合成因子与$C$的合成因子合在一起。由此得到三条规则。

::: corollary cor:flen-length-rules (长度的规则)
设$M$和$N$具有有限长度。

1. $\ell(M \oplus N) = \ell(M) + \ell(N)$.
2. 如果$N \subseteq M$和$\ell(N) = \ell(M)$，那么$N = M$。
3. 对$M$的一个自同态$f$，三个条件“$f$是单射”、“$f$是满射”和“$f$是同构”等价。
:::

::: proof
第1部分就是@eq:flen-additive用于$0 \to M \to M \oplus N \to N \to 0$的情形。在第2部分中，$\ell(M/N) = 0$，所以$M/N = 0$。对于第3部分，序列$0 \to \ker f \to M \to f(M) \to 0$给出$\ell(M) = \ell(\ker f) + \ell(f(M))$。若$f$是单射，则$\ell(f(M)) = \ell(M)$，再由第2部分得$f(M) = M$。若$f$是满射，则$\ell(\ker f) = 0$，所以$\ker f = 0$。
:::

::: lean cor:flen-length-rules
:::

第三部分对$\mathbb{Z}$不成立：乘以$2$是单射但不是满射。在$\mathbb{Z}(p^\infty)$中，乘以$p$是满射，因为群是可除的，但不是单射。

## 主理想整环上的循环模

::: proposition prop:flen-zn-length ($R/(a)$的长度) {lean="none: the proof needs a composition series built from a prime factorization, a long argument that is not in Lean yet"}
设$R$是主理想整环，设$a = p_1 p_2 \cdots p_t$，其中$p_i$是素元，但不一定两两不同。

1. $R/(a)$的长度为$t$，其composition因子是$R/(p_i)$，每个因子出现的次数等于它在$a$中出现的次数。
2. 特别地，对$n \geq 1$，$\ell(\mathbb{Z}/n)$是$\Omega(n)$按重数计的次数，即$n$的素因子的个数；而$\ell(k[x]/(f))$是$f \neq 0$的首一不可约因子的个数，同样按重数计。
3. 一个有限阿贝尔群$G$有$\ell(G) = \Omega(|G|)$。
:::

::: proof
$R/(p)$的子模就是理想$I \supseteq (p)$对应的$I/(p)$。由于$(p)$是极大的（@prop:ufd-pid-irreducible-maximal），所以$R/(p)$是单模。对于第1部分，对$t$作归纳。若$t = 0$，则$R/(a) = 0$。否则$a = p_1 b$，乘以$p_1$把$R/(b)$满射到$(p_1)/(a)$。它是单射，因为$R$是整环。所以
$$ 0 \to R/(b) \xrightarrow{p_1} R/(a) \to R/(p_1) \to 0 $$
是正合的，由@thm:flen-length-additive得到第1部分。第2部分就是第1部分分别用于$\mathbb{Z}$和$k[x]$。对于第3部分，$G$是有限的，因此具有有限长度。一个单$\mathbb{Z}$-模由每个非零元素生成，所以它同构于$\mathbb{Z}/n$，其中$n \neq 0$，因为$\mathbb{Z}$不是单模。由第1部分，$n$是素数。由拉格朗日定理，合成列的各个因子的阶相乘等于$|G|$，因此共有$\Omega(|G|)$个因子。
:::

例如，如@ex:flen-z60所示，$\ell(\mathbb{Z}/60) = \Omega(2^2 \cdot 3 \cdot 5) = 4$。在$\mathbb{Q}$上，$x^4 - x^2 = x^2(x - 1)(x + 1)$，因此$\ell(\mathbb{Q}[x]/(x^4 - x^2)) = 4$。在$\mathbb{Q}$上，$x^2 + 1$不可约，因此$\ell(\mathbb{Q}[x]/(x^2 + 1)) = 1$；在$\mathbb{C}$上，长度为$2$。长度取决于环：作为$\mathbb{Q}$-向量空间，$\mathbb{Q}[x]/(x^2 + 1)$的长度为$2$。@fig:flen-length展示了$n \leq 30$时$\Omega(n)$的情形。

::: figure fig:flen-length {fig=a6-flen-length width=0.95}
$\ell(\mathbb{Z}/n) = \Omega(n)$作为$n = 1, \dots, 30$的条形图。强调色标出素数，其长度为$1$。最高的条形是$n = 16$和$n = 24$，长度为$4$。
:::

由第3部分可知，所有阶为$n$的阿贝尔群长度相同，组成因子也相同。因此无法用长度区分$\mathbb{Z}/4$与$\mathbb{Z}/2 \oplus \mathbb{Z}/2$。

::: algorithm alg:flen-length (由因式分解求长度) {lean="none: the proof that the method is correct rests on the length of a quotient of a principal ideal domain, which is not in Lean yet"}
输入：有限阿贝尔群$G = \bigoplus \mathbb{Z}/d_i$的不变因子$d_1, \dots, d_s \geq 1$。输出：$\ell(G)$与组成因子。

1. $\ell \gets 0$，以及对每个素数$p$的$c(p) \gets 0$
2. 对$i = 1, \dots, s$：$\quad m \gets d_i$
3. $\quad$对$p = 2, 3, \dots$，当$p^2 \leq m$时：当$p \mid m$时：$m \gets m/p$，$c(p) \gets c(p) + 1$，$\ell \gets \ell + 1$
4. $\quad$若$m > 1$：$c(m) \gets c(m) + 1$，$\ell \gets \ell + 1$
5. 返还 $\ell$ 和 $\mathbb{Z}/p$ 与 $c(p) > 0$，每次 $c(p)$ 次
:::

由@cor:flen-length-rules和@prop:flen-zn-length可知，输出是正确的。对每个$i$，需要$O(\sqrt{d_i})$次除法。包`examples/A6/length`实现了这一算法，对$\mathbb{F}_p[x]/(f)$也做同样的事：依次用每个次数的首一多项式进行试除。

```go file=examples/A6/length/length.go region=factors
for _, d := range inv {
    m := d
    for p := int64(2); p*p <= m; p++ {
        for m%p == 0 {
            m /= p
            c[p]++
        }
    }
    if m > 1 {
        c[m]++ // the last prime factor is larger than the square root
    }
}
```

## 除环上的向量空间

::: proposition prop:flen-vector-space (除环上的长度)
设$D$是一个除环。

1. $D$作为自身的左模是单模。
2. $\ell(D^n) = n$。因此$D^m \cong D^n$仅在$m = n$时成立，而$D^n$的子空间的严格链至多有$n + 1$项。
:::

::: proof
$D$的非零左理想$L \neq 0$含有某个$d \neq 0$，因此含有$d^{-1}d = 1$，且$L = D$。这是第1部分。第2部分由@cor:flen-length-rules的第1部分和@thm:flen-jordan-holder的第2部分推出。
:::

::: lean prop:flen-vector-space
:::

所以，在$D$上的空间的维数就是它的长度，与域上的情形一样。这再次说明除环具有不变基的数目，正如@thm:lmod-ibn-division所证明的。

::: check chk:flen-length
1. 求$\ell(\mathbb{Z}/72)$及其组成因子。
2. 求$\mathbb{F}_2[x]/(x^4 + x)$作为$\mathbb{F}_2[x]$-模的长度。
3. 设$0 \to \mathbb{Z}/4 \to B \to \mathbb{Z}/6 \to 0$是正合的。求$\ell(B)$和$|B|$。
:::
