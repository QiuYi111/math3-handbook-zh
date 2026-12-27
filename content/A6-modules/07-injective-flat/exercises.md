---
title: 练习
---

::: exercise exr:injf-q-mod-z {level=1}
1. 直接证明 $\mathbb{Q}/\mathbb{Z}$ 可除：对 $x = a/b$ 和 $n \geq 1$，给出满足 $ny = x$ 的 $y$。
2. 求解 $10y = 1/3$ 在 $\mathbb{Q}/\mathbb{Z}$ 中的所有解。
3. 求解$10y = 1/3$在$\mathbb{Z}(3^\infty)$中的所有解，并与@alg:injf-prufer比较。
:::

::: exercise exr:injf-z-not-divisible {level=1}
1. 设 $f: 2\mathbb{Z} \to \mathbb{Z}/2$ 是满足 $f(2) = 1$ 的映射。证明 $f$ 不能延拓到 $\mathbb{Z}$。
2. 设 $n \geq 2$。证明 $\mathbb{Z}/n \oplus \mathbb{Q}$ 不可除。
3. 求 $n \geq 1$ 和 $x \in \mathbb{Z}[1/2]$，使 $ny = x$ 在 $\mathbb{Z}[1/2]$ 中无解。
:::

::: exercise exr:injf-zp-tensor {level=1}
1. 求 $\mathbb{Z}_{(p)} \otimes \mathbb{Z}/p^k$，以及当 $q \neq p$ 是质数时的 $\mathbb{Z}_{(p)} \otimes \mathbb{Z}/q^k$。
2. 求 $\mathbb{Z}_{(3)} \otimes (\mathbb{Z}/12 \oplus \mathbb{Z})$。
3. 求$\lambda: \mathbb{Z}/12 \oplus \mathbb{Z} \to (\mathbb{Z}/12 \oplus \mathbb{Z})_{(3)}$的核。
:::

::: exercise exr:injf-quotient-divisible {level=2}
1. 证明：可除群的商群可除；可除群的直和与直积也可除。
2. 证明$\mathbb{R}/\mathbb{Z}$以及乘法群$\mathbb{C}^\times$都是可除的。
3. 找出一个可除群，其子群不可除。
:::

::: exercise exr:injf-prufer-index {level=2}
1. 证明$\mathbb{Z}(p^\infty)$没有除了$\mathbb{Z}(p^\infty)$之外的有限指数子群。
2. 证明对每个$k$成立$\mathbb{Z}(p^\infty)/H_k \cong \mathbb{Z}(p^\infty)$。
3. 证明$\mathbb{Q}$没有除$\mathbb{Q}$以外的有限指数子群，并给出一个无穷指数的非零子群。
:::

::: exercise exr:injf-z6 {level=2}
1. 求每种情况下的$(\mathbb{Z}/6)_{(2)}$、$(\mathbb{Z}/6)_{(3)}$和$(\mathbb{Z}/6)_{(5)}$，以及$\lambda$的核。
2. 设 $S = \{1, 3, 9, 27, \dots\}$。求 $S^{-1}(\mathbb{Z}/6)$以及 $\lambda$的核。
3. 设 $S = \{1, 6, 36, \dots\}$。证明 $S^{-1}(\mathbb{Z}/6) = 0$，并求 $S^{-1}(\mathbb{Z}/6 \oplus \mathbb{Z})$。
:::

::: exercise exr:injf-products {level=2}
设$R$是一个环。

1. 证明单射$R$-模$\prod_i E_i$的乘积是单射的。
2. 证明单射$R$-模的直和项是单射的。
3. 证明$(\mathbb{Q}/\mathbb{Z})^{\mathbb{N}}$是一个单射$\mathbb{Z}$-模，且$\mathbb{Q} \oplus \mathbb{Z}$不是。
:::

::: exercise exr:injf-z6-ring {level=2}
设 $R = \mathbb{Z}/6$。

1. 列出$R$的所有理想，并证明每个理想$I$都有一个理想$J$，使得$R = I \oplus J$成立。
2. 使用@thm:injf-baer证明每一个$R$-模都是单射模。
3. $\mathbb{Z}/2$是单射$\mathbb{Z}/6$-模吗？是单射$\mathbb{Z}$-模吗？
:::

::: exercise exr:injf-local-groups {level=2}
设$p$为一个质数。

1. 证明$\mathbb{Q}_{(p)} = \mathbb{Q}$，在$\lambda: \mathbb{Q} \to \mathbb{Q}_{(p)}$为双射的意义下成立，并且对每个素数$q \neq p$，有$\mathbb{Z}(q^\infty)_{(p)} = 0$。
2. 证明 $(\mathbb{Q}/\mathbb{Z})_{(p)} \cong \mathbb{Z}(p^\infty)$。
3. 使用@prop:injf-localization-exact证明$\mathbb{Q}/(\mathbb{Z}_{(p)}) \cong \mathbb{Z}(p^\infty)$。其中$\mathbb{Z}_{(p)}$是$\mathbb{Q}$的一个子群。
:::

::: exercise exr:injf-zp-not-projective {level=2}
1. 证明 $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}_{(p)}, \mathbb{Z}) = 0$ 和 $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}[1/2], \mathbb{Z}) = 0$。
2. 证明$\mathbb{Z}_{(p)}$和$\mathbb{Z}[1/2]$是平坦的$\mathbb{Z}$-模，但不是投射模。
3. 证明$\mathbb{Z}_{(p)}$不是一个注入$\mathbb{Z}$-模。
:::

::: exercise exr:injf-compute {level=2 compute=true}
使用`examples/A6/injflat`中的`Divide`和`Localize`，或自行编写遵循@alg:injf-prufer和@alg:injf-localize的程序。

1. 求$\mathbb{Z}/360$在每个素数处的局部化，并验证它们阶的乘积为$360$。
2. 设 $A = \mathbb{Z}/12 \oplus \mathbb{Z}/360 \oplus \mathbb{Z}/2520$。求每个 $A_{(p)}$，并验证它们的阶的乘积等于 $A$的阶。
3. 解$12y = 1/8$于$\mathbb{Z}(2^\infty)$，解$12y = 1/9$于$\mathbb{Z}(3^\infty)$。
:::

::: exercise exr:injf-lean {level=2 lean=true}
在 Mathlib 中，`n • r`是$n$个$r$的和，且`nsmul_eq_mul`说明`n • r = n * r`在环中成立。证明$\mathbb{Q}$是可除的：每个方程$ny = q$（其中$n \neq 0$）都有解。

```lean
example : ∀ (q : ℚ) (n : ℕ), n ≠ 0 → ∃ r : ℚ, n • r = q := by
  sorry
```
:::

::: exercise exr:injf-reduced {level=3}
设$A$是一个阿贝尔群，设$dA$是$A$的所有可除子群生成的子群。

1. 证明$dA$是可除的。因此它是$A$的最大可除子群。
2. 设子群$C$唯一的可除子群是$0$。证明$A = dA \oplus C$。
3. 求$A = \mathbb{Q} \oplus \mathbb{Z}/4$和$A = \mathbb{Z}(2^\infty) \oplus \mathbb{Z}$的$dA$与$C$。
:::

::: exercise exr:injf-hom-local {level=3}
设$R$为交换环，$S$为乘法集，$M$和$N$为两个$R$-模。

1. 证明$f/s \mapsto (m/t \mapsto f(m)/(st))$是良定义的映射$\theta: S^{-1}\operatorname{Hom}_R(M, N) \to \operatorname{Hom}_{S^{-1}R}(S^{-1}M, S^{-1}N)$。
2. 证明 $\theta$ 对于 $M = R^n$ 是同构。
3. 对于$R = \mathbb{Z}$、$S = \mathbb{Z} \setminus \{0\}$、$M = \mathbb{Q}$和$N = \mathbb{Z}$，证明$\theta$不是满射。
:::

::: exercise exr:injf-flat-local {level=3}
设$N$是一个阿贝尔群。

1. 证明$N$是无挠的，当且仅当对每个素数$p$，$N_{(p)}$都是无挠的。
2. 由此推出：$N$是平坦$\mathbb{Z}$-模，当且仅当每个$N_{(p)}$是平坦$\mathbb{Z}$-模。
3. 证明对每个素数$p$，$(\mathbb{Q}/\mathbb{Z})_{(p)}$不是平坦的。找出一个不是平坦的群$N$，使得除一个素数外，对所有$p$，局部化$N_{(p)}$都是平坦的。
:::

::: exercise exr:injf-eckmannschopf1953 {level=4 source=eckmannschopf1953}
当$E$的每个非零子模都与$M$交于非零元素时，称$E$的子模$M$是本质的。若单射模$E$以$M$为本质子模，则称它是$M$的单射包。Eckmann 和 Schopf 证明了每个模都有一个单射包 [@eckmannschopf1953]。

1. 证明$\mathbb{Q}$是$\mathbb{Z}$的单射包，且$\mathbb{Z}(p^\infty)$是$\mathbb{Z}/p^n$的单射包，映射为$1 \mapsto 1/p^n$。
2. 求$\mathbb{Z}/6$的一个单射包，并证明当映射为$1 \mapsto 1/6$时，$\mathbb{Q}/\mathbb{Z}$不是单射包。
3. 设 $M \subseteq E$，其中 $E$ 是单射模。利用佐恩引理证明 $E$ 包含 $M$ 的单射包。提示：取 $K \supseteq M$ 在 $E$ 中极大，使得 $M$ 是 $K$ 的本质子模，并证明 $K$ 是 $E$ 的直和项。
:::

::: exercise exr:injf-baer1940 {level=4 source=baer1940}
Baer 证明了：若一个阿贝尔群是每个包含它的群的直和项，则它是可除群 [@baer1940]。本题求出这些群的结构。设$D$是可除群，$T$是它的挠子群。

1. 证明$T$是可除的，且$D = T \oplus V$，其中$V$是$\mathbb{Q}$-向量空间。
2. 证明$T = \bigoplus_p T_p$，其中$T_p$是由阶为 $p$ 的幂的元素组成的子群，并证明每个$T_p$都是可除的。
3. 设$T_p[p] = \{x \in T_p : px = 0\}$，它是$\mathbb{Z}/p$上的向量空间，以$B$为基。证明$T_p \cong \bigoplus_{B} \mathbb{Z}(p^\infty)$。
4. 由此推出$D$是若干个$\mathbb{Q}$的直和与若干个 Prüfer 群的直和，且每一种的个数都由$D$确定。
:::

::: exercise exr:injf-lambek1964 {level=4 source=lambek1964}
1. 设$R$是交换环，$N$是$R$-模。证明$N$是平坦的，当且仅当对每个单射$R$-模$E$，$\operatorname{Hom}_R(N, E)$都是单射的。
2. 设 $R$ 为任意环，$N$ 为左 $R$-模。证明 $N$ 是平坦模当且仅当 $N^+$ 是右 $R$-模的单射模。这是 Lambek [@lambek1964] 的定理。
3. 在$R = \mathbb{Z}/4$上，证明$(\mathbb{Z}/2)^+ \cong \mathbb{Z}/2$不是单射的，并与@chk:injf-flat比较。
:::
