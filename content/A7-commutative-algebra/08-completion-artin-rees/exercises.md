---
title: 练习
---

::: exercise exr:acmp-roots {level=1}
求$x^2 \equiv -1$模$5$、$25$和$125$的所有解，并画出树状图。为什么每一层都有两个解？
:::

::: exercise exr:acmp-geometric {level=1}
证明$1 - x$是$k[[x]]$中的可逆元，并求出它的逆。然后求$1 - 2x$的逆。
:::

::: exercise exr:acmp-six {level=1}
证明$\bigcap_{n \ge 0} (6)^n = 0$在$\mathbb{Z}$中成立：先由数值大小证明，再由@thm:acmp-krull-intersection证明。
:::

::: exercise exr:acmp-kx {level=2}
完整证明$k[x]$在$(x)$处的@prop:acmp-power-series：给出映射$k[[x]] \to \varprojlim k[x]/(x^n)$，并证明它是双射环同态。证明$(x)$之外的元素都是可逆元，且每个非零理想都是某个$n$的$(x^n)$。
:::

::: exercise exr:acmp-rees-noetherian {level=2}
1. 不看书本，证明@prop:acmp-rees-noetherian。
2. 设$A = k[x, y]$，$I = (x, y)$。证明$A[It] \cong k[x, y, u, v]/(xv - yu)$，其中$u \mapsto xt$，$v \mapsto yt$。
:::

::: exercise exr:acmp-z-six {level=2}
证明 $\mathbb{Z}$ 在 $(6)$ 处的完备化是 $\mathbb{Z}_2 \times \mathbb{Z}_3$。求一个满足 $e^2 = e$ 的元素 $e \neq 0, 1$ 在 $6$ 进制下的前两位数字。
:::

::: exercise exr:acmp-nilpotent {level=2}
设$I$是$A$的幂零理想。证明对任意$A$-模$M$，都有$\hat{M} = M$。由此推出：每个阿廷局部环都是完备局部环。
:::

::: exercise exr:acmp-local {level=2}
1. 证明@prop:acmp-local，并说明$A \to \hat{A}$诱导了剩余域的同构$A/\mathfrak{m} \to \hat{A}/\hat{\mathfrak{m}}$，其中$\hat{\mathfrak{m}}$是$\hat{A}$的极大理想。
2. 证明$\mathbb{Z}$和$\mathbb{Z}_{(p)}$在$p$处的完备化相同。
:::

::: exercise exr:acmp-radical {level=2}
设$A$在$I$进意义下是完备的。

1. 证明对每个$a \in I$，$1 + a$都是可逆元。由此推出：$I$属于$A$的雅各布森根。
2. 证明$a \in A$是可逆元，当且仅当它在$A/I$中的类是可逆元。
3. 把$1 + 5$在$\mathbb{Z}_5$中的逆写成级数，并求其前三位数字。
:::

::: exercise exr:acmp-zp-power-series {level=2}
考虑环同态$\varphi : \mathbb{Z}[[x]] \to \mathbb{Z}_p$，其中$x \mapsto p$。

1. 证明$\varphi$是满射。
2. 设$f = \sum a_nx^n$，且$\varphi(f) = 0$。证明$p^{n+1}$整除$a_0 + a_1p + \dots + a_np^n$，并推出$f$是$x - p$的倍数。因此$\mathbb{Z}_p \cong \mathbb{Z}[[x]]/(x - p)$。
:::

::: exercise exr:acmp-artin-rees {level=3}
分步证明@thm:acmp-artin-rees。

1. 证明$M^* = \bigoplus I^nM\,t^n$在$A[It]$上由$M$的生成元生成。
2. 证明$N^* = \bigoplus (N \cap I^nM)\,t^n$是一个有限生成的$A[It]$-模，且具有齐次生成元。
3. 设$c$为这些生成元的最大次数。证明@eq:acmp-artin-rees。
4. 求$c$对$M = A = k[x, y]$，以及$I = (x)$取$N = (y)$、$N = (xy)$和$N = (x^2, y)$时的最小值。
:::

::: exercise exr:acmp-exact {level=3}
分步证明@thm:acmp-exact。

1. 推导序列@eq:acmp-level-n，并证明@lem:acmp-limit。
2. 使用@thm:acmp-artin-rees来完成证明。
3. 序列$0 \to p^n\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/p^n \to 0$构成塔。计算三个极限。@lem:acmp-limit的哪个条件不成立？
:::

::: exercise exr:acmp-krull {level=3}
分步证明@thm:acmp-krull-intersection。

1. 使用@thm:acmp-artin-rees证明$N = \bigcap I^nM$满足$IN = N$。
2. 证明该定理的第1至第3部分。
3. 设$A = k[x]/(x^2 - x)$，$I = (x)$。求$N$，其中$M = A$，$r$如第1部分所述，并求$\hat{A}$。
:::

::: exercise exr:acmp-hensel {level=3}
1. 证明@eq:acmp-taylor对任意交换环上的多项式成立。
2. 证明@prop:acmp-hensel，并证明其唯一性。
3. 用手算求$x^2 - 2$模$7^3$的根，使它在模$7$下等于$3$。
4. 设$p$为奇素数，$a \in \mathbb{Z}$与$p$互素。证明$a$在$\mathbb{Z}_p$中是平方，当且仅当它模$p$是平方。证明$5$模$2$和模$4$都是平方，但在$\mathbb{Z}_2$中不是平方。
:::

::: exercise exr:acmp-cohen {level=4 source=cohen1946}
设$A$是完备诺特局部环，其剩余域$k$的特征为$0$。证明$A \cong k[[x_1, \dots, x_n]]/J$，其中$\mathfrak{m} = (a_1, \dots, a_n)$。

1. 证明$A$包含$\mathbb{Q}$，且由佐恩引理，它有极大子域$K$。
2. 证明$k$在$K$的像上是代数的。提升一个超越元。
3. 证明$K \to k$是满射。提升满足@prop:acmp-hensel的极小多项式的根。
4. 证明$x_i \mapsto a_i$定义了满射环同态$K[[x_1, \dots, x_n]] \to A$。
:::

::: exercise exr:acmp-rees {level=4 source=rees1956}
里斯通过一个更大的环证明了该引理和交集定理。设$A$为诺特环，$I$为理想，$u = t^{-1}$，$S = A[It, u] \subseteq A[t, t^{-1}]$。

1. 证明$S$是诺特环，$u$在$S$中不是零因子，且对$n \ge 0$，$u^nS \cap A = I^n$。
2. 设$u$是诺特环$S$中的非零因子，且$r \in \bigcap u^nS$。记$r = u^ns_n$，并证明理想$(s_1) \subseteq (s_2) \subseteq \cdots$构成链。由此推出：对某个$b \in S$，$r = bur$。
3. 由$r \in \bigcap I^n$，推出$r = ar$，其中$a \in I$。
4. 设$J$是$A$的理想。对$JA[t, t^{-1}] \cap S$应用基定理，并证明当$M = A$、$N = J$时@eq:acmp-artin-rees成立。
:::

::: exercise exr:acmp-compute {level=2 compute=true}
在$f = x^2 + 1$、$p = 5$、$a = 2$上运行@alg:acmp-newton，其中$n = 2, \dots, 6$。然后用@alg:acmp-digits（其中$b = 1$）计算根的前六位数字，并比较。情况$n = 1000$需要多少次$f$的求值？
:::

::: exercise exr:acmp-lean {level=2 lean=true}
用Mathlib证明诺特局部环的克鲁尔交集定理。

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsNoetherianRing R] [IsLocalRing R]
    (I : Ideal R) (h : I ≠ ⊤) : ⨅ n : ℕ, I ^ n = ⊥ := by
  sorry
```
:::
