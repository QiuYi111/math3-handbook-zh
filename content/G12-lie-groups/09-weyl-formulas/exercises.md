---
title: 练习
---

::: exercise exr:wint-so3-means {level=1}
写出$SO(3)$的@eq:wint-class。计算$\operatorname{tr} g$、$(\operatorname{tr} g)^2$和$(\operatorname{tr} g)^3$的均值。它们分别计数什么？
:::

::: exercise exr:wint-torus {level=1}
如果$G$是一个环面，那么@thm:wint-character-formula、@thm:wint-highest-weight和@cor:wint-dimension分别表示什么？
:::

::: exercise exr:wint-su3-dimensions {level=1}
求$V(3, 0)$、$V(2, 1)$和$V(2, 2)$对于$SU(3)$的量纲。
:::

::: exercise exr:wint-dominant-lists {level=1}
列出$X^*(T)$中的主导权重，以及$SO(3)$、$SO(4)$和$U(2)$的维数。
:::

::: exercise exr:wint-fourth-moment {level=2}
对每个$n \ge 1$，计算$|\operatorname{tr} g|^4$在$U(n)$上的平均值。用@eq:wint-un-dimension证明$S^2\mathbb{C}^n$和$\Lambda^2\mathbb{C}^n$在$n \ge 2$下不可约。
:::

::: exercise exr:wint-angle-densities {level=2}
求$Sp(1)$、$SO(3)$和$SO(4)$中随机元素的角密度。
:::

::: exercise exr:wint-eight-eight {level=2}
用@alg:wint-tensor手算$SU(3)$中$V(1, 1) \otimes V(1, 1)$的分解。
:::

::: exercise exr:wint-powers {level=2}
求$\Lambda^k\mathbb{C}^n$和$S^k\mathbb{C}^n$在$U(n)$下的权重，并证明二者都是不可约表示。计算$S^k\mathbb{C}^n$的模式数。
:::

::: exercise exr:wint-sp2 {level=2}
证明$Sp(2)$在@ex:wint-dimensions中的维数公式。求出维数$4$、$5$、$10$、$14$和$16$的表示。
:::

::: exercise exr:wint-so5-so4 {level=2}
将$SO(5)$中维数为$5$和$10$的表示限制到$SO(4)$。
:::

::: exercise exr:wint-zero-weight {level=2}
求在$SU(3)$的情形下，权重$0$在$V(a, b)$中的重数。统计模式。
:::

::: exercise exr:wint-quotient-group {level=3}
设$Z$是$G$中心的一个有限子群。证明$G/Z$的不可约表示都是$V(\lambda)$，其在$Z$上的作用为$e^\lambda = 1$。哪些$V(a, b)$是$SU(3)/Z(SU(3))$的表示？
:::

::: exercise exr:wint-cartan-product {level=3}
1. 证明$V(\lambda) \otimes V(\mu)$中恰好包含$V(\lambda + \mu)$一次，且所有其他部分$V(\nu)$均满足$\nu < \lambda + \mu$。
2. $V(\lambda) \otimes V(\mu)$何时包含平凡表示？包含多少次？
:::

::: exercise exr:wint-multiplicity {level=3}
证明$V(\nu)$在$V(\lambda) \otimes V(\mu)$中恰好出现
$$ n_\nu = \sum_{w \in W} \det(w) \, \dim V(\lambda)_{w(\nu + \rho) - (\mu + \rho)} $$
次。由此推出：若$\mu + \kappa$对所有$V(\lambda)$的权重$\kappa$都是支配的，则$n_\nu = \dim V(\lambda)_{\nu - \mu}$。
:::

::: exercise exr:wint-permutations {level=4 source=rains1998}
Rains [@rains1998] 证明了 $M_k(n)$ 是没有长度超过 $n$ 的递增子序列的 $1, \dots, k$ 的排列数。证明这些情形。

1. $k \le n$时$M_k(n) = k!$。对于分拆的形式和，令$U$以所有可能的方式将$1$加到某一部分上，令$D$从某一部分中减去$1$。证明$DU - UD = 1$。
2. $M_{n+1}(n) = (n + 1)! - 1$.
3. $M_k(2)$是卡塔兰数 $\frac{1}{k + 1}\binom{2k}{k}$。
:::

::: exercise exr:wint-power-traces {level=4 source=diaconisshahshahani1994}
设$j \ge 1$，且在$U(n)$上$p_j(g) = \operatorname{tr} g^j$。

1. 证明$p_jA_\rho = \sum_{i=1}^n A_{\rho + j\theta_i}$，并得出$|p_j|^2$的均值为$\min(j, n)$。
2. 证明当$j \ne k$时，$p_j\overline{p_k}$的均值为$0$。
3. 设$Z$为一个复数正态变量，其实部与虚部相互独立，每一部分的均值为$0$，方差为$\frac12$。证明若$n \ge k$成立，则$|\operatorname{tr} g|^{2k}$与$|Z|^{2k}$具有相同的均值。

Diaconis 和 Shahshahani [@diaconisshahshahani1994] 证明了：当$n \to \infty$时，迹$p_1, p_2, \dots$变得相互独立，且$p_j$获得$\sqrt j\,Z$的分布。
:::

::: exercise exr:wint-count {level=2 compute=true}
$SU(3)$中维数不超过$1000$的不可约表示有多少个？
:::

::: exercise exr:wint-even {level=1 lean=true}
在Lean中证明：对于所有自然数$a$和$b$，$(a + 1)(b + 1)(a + b + 2)$是偶数。因此@eq:wint-su3-dimension是整数。

```lean
import Mathlib.Algebra.Group.Nat.Even

example (a b : ℕ) : Even ((a + 1) * (b + 1) * (a + b + 2)) := by
  sorry
```
:::

::: lean exr:wint-even
:::
