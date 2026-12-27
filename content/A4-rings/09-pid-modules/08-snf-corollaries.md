---
title: 挠、自由与循环
---

结构定理回答了关于主理想整环上有限生成模的大多数问题。本节收集了后几章所使用的答案。

::: corollary cor:snf-torsion-free (无挠的模是自由模)
一个主理想整环上的有限生成模，若除了$0$外没有挠元素，则是自由模。
:::

::: proof
在@thm:snf-structure中，每个满足$d_i$不是单位的直和项$R/(d_i)$都有挠元素$1 + (d_i) \neq 0$，因为$d_i \cdot 1 \in (d_i)$和$d_i \neq 0$。所以无挠的模有$t = 0$，且$M \cong R^s$。
:::

::: lean cor:snf-torsion-free
:::

两个条件都很重要。模$\mathbb{Q}$在$\mathbb{Z}$上无挠，但它不是有限生成的，也不是自由模（@prop:modh-q-not-free）。$\mathbb{Z}[x]$的理想$(2, x)$无挠且是有限生成的，但$\mathbb{Z}[x]$不是主理想整环，所以该理想不是自由模（@pit:snf-not-pid）。

::: corollary cor:snf-torsion-split (挠部分分裂出来)
设$M$是主理想整环$R$上的有限生成模。则$M_{\mathrm{tors}}$是有限生成子模，$M / M_{\mathrm{tors}}$是秩为$s$的自由模，且$M \cong M_{\mathrm{tors}} \oplus R^s$。
:::

::: proof
@thm:snf-uniqueness的证明得到了$M_{\mathrm{tors}} \cong R/(d_1) \oplus \dots \oplus R/(d_t)$和$M / M_{\mathrm{tors}} \cong R^s$。由于$R^s$是自由模，序列$0 \to M_{\mathrm{tors}} \to M \to R^s \to 0$由@prop:modh-free-splits分裂。
:::

挠子模是$M$的一部分，但它的自由补不是唯一的。@fig:snf-torsion-free说明了$M = \mathbb{Z} \oplus \mathbb{Z}/6$。挠子模是$0 \oplus \mathbb{Z}/6$。$\mathbb{Z}(1, 0)$和$\mathbb{Z}(1, 1)$都是它的补，但它们是不同的子模。

::: figure fig:snf-torsion-free {fig=a4-snf-torsion-free width=0.85}
模块$\mathbb{Z} \oplus \mathbb{Z}/6$由六行整数构成，第$b$行是模$b$下的类$6$，其中$a$从$0$到$8$。扭子模是第$a = 0$列。左：补余$\mathbb{Z}(1, 0)$是第$b = 0$行。右：补余$\mathbb{Z}(1, 1)$每步上移一行，并从第$5$行绕回第$0$行。这两部分各自仅在$a = 0$列与$(0, 0)$处相交。
:::

结构定理也给出了生成元的最小个数。在域上，这个最小个数就是维数。在主理想整环上，可以通过一个域得到一个下界。对于一个不可约元素$p$，商环$M / pM$是$R/(p)$上的向量空间，而$M$的一个生成集映射到$M/pM$的一个生成集。

::: proposition prop:snf-generators (生成元的最少个数)
设$M \cong R^s \oplus R/(d_1) \oplus \dots \oplus R/(d_t)$如@thm:snf-structure所示。则$M$可由$s + t$个元素生成，且不能由更少的元素生成。
:::

::: proof
$R^s$的标准基的像和每个$R/(d_i)$中$1$的像生成$M$，所以$s + t$个元素就足够了。

假设$t \geq 1$。则$d_1$不是单位，所以它有一个不可约因子$p$，且$p$整除每个$d_i$。我们有$pR^s = (p)^s$，所以$R^s / pR^s \cong (R/(p))^s$。对一个直和项，$p(R/(d_i)) = (p)/(d_i)$，因为$(d_i) \subseteq (p)$，所以由第三同构定理得$(R/(d_i)) / p(R/(d_i)) \cong R/(p)$。因此$M / pM \cong (R/(p))^{s+t}$，它是域$R/(p)$上维数为$s + t$的向量空间。若$m_1, \dots, m_k$生成$M$，它们的类张成$M/pM$，所以$k \geq s + t$。若$t = 0$且$R$不是域，取任意不可约元$p$；同样的计数得到$k \geq s$。若$t = 0$且$R$是域，则$M \cong R^s$是维数为$s$的向量空间，所以再次得到$k \geq s$。
:::

::: corollary cor:snf-cyclic-test (何时一个模是循环模)
一个主理想整环上的有限生成模是循环的，当且仅当$s + t \leq 1$在@thm:snf-structure中，即当且仅当它同构于$R$或$R/(d)$，其中$d$为某个元素。特别地，$\mathbb{Z}/m \oplus \mathbb{Z}/n$是循环的，当且仅当$\gcd(m, n) = 1$。
:::

::: proof
第一个命题是 @prop:snf-generators 与 $s + t \leq 1$。对于第二个命题，设 $g = \gcd(m, n)$ 和 $l = \operatorname{lcm}(m, n)$。$\operatorname{diag}(m, n)$ 的 Smith 标准形为 $\operatorname{diag}(g, l)$，由 @prop:snf-minors 可知，因为 $\Delta_1 = g$ 且 $\Delta_2 = mn$。所以 $\mathbb{Z}/m \oplus \mathbb{Z}/n \cong \mathbb{Z}/g \oplus \mathbb{Z}/l$。若 $g = 1$，则为 $\mathbb{Z}/l$，是循环群。若 $g > 1$，则有两个不变因子，即 $t = 2$，该群不是循环群。
:::

::: example ex:snf-generators (计数生成元)
1. 群 $\mathbb{Z}/4 \oplus \mathbb{Z}/6$ 的不变因子为 $2, 12$，因此需要 $2$ 个生成元。模 $p = 2$ 时得到 $(\mathbb{Z}/2)^2$。模 $p = 3$ 时仅得到 $\mathbb{Z}/3$，所以一个素数的界限可能小于 $s + t$。正确的素数是整除 $d_1$ 的素数。
2. 模 $\mathbb{Q}[x]/(x^2) \oplus \mathbb{Q}[x]/(x - 1)$ 在 $\mathbb{Q}[x]$ 上是循环的，因为 $x^2$ 与 $x - 1$ 互素。它同构于 $\mathbb{Q}[x]/(x^3 - x^2)$，由 $1$ 生成。作为 $\mathbb{Q}$ 上的向量空间，它需要 $3$ 个生成元。
3. 一个子模可能需要比模本身更多的生成元。在 $R = \mathbb{Z}$ 上不会发生这种情况：由 @thm:snf-submodule-free 可知，$\mathbb{Z}^n$ 的任何子群的秩至多为 $n$。在 $\mathbb{Z}[x]$ 上，该环由 $1$ 生成，但其理想 $(2, x)$ 需要 $2$ 个生成元。
:::

::: check chk:snf-corollaries
1. $\mathbb{Z}/10 \oplus \mathbb{Z}/21$、$\mathbb{Z}/10 \oplus \mathbb{Z}/15$和$\mathbb{Z} \oplus \mathbb{Z}/2$中，哪些是循环群？
2. 求$\mathbb{Z}/2 \oplus \mathbb{Z}/4 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}/9 \oplus \mathbb{Z}$的最少生成元个数。
3. 在$M = \mathbb{Z} \oplus \mathbb{Z}/2$中，列举两个不同的子模$F$，并说明$M = M_{\mathrm{tors}} \oplus F$。
:::
