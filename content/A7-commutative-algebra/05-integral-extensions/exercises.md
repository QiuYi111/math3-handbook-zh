---
title: 练习
---

::: exercise exr:intx-sqrt2-sqrt3 {level=1}
证明$\sqrt 2 + \sqrt 3$是$x^4 - 10x^2 + 1$的根，且该多项式在$\mathbb{Q}$上不可约。因此它是最小多项式，且$\sqrt 2 + \sqrt 3$在$\mathbb{Z}$上整。
:::

::: exercise exr:intx-half {level=1}
直接由@def:intx-integral证明$\tfrac12$在$\mathbb{Z}$上不整。把方程乘以$2^n$，再模$2$考察。
:::

::: exercise exr:intx-sqrt5 {level=1}
证明$(1 + \sqrt 5)/2$是$x^2 - x - 1$的一个根，且不在$\mathbb{Z}[\sqrt 5]$中。由此推得$\mathbb{Z}[\sqrt 5]$不是整闭的。
:::

::: exercise exr:intx-tower {level=2}
填写@prop:intx-tower证明的步骤。

1. 设$A \subseteq A' \subseteq A''$，其中$A'$作为$A$-模由$x_1, \dots, x_r$生成，$A''$作为$A'$-模由$y_1, \dots, y_s$生成。证明$x_i y_j$作为$A$-模生成$A''$。
2. 证明：在$A$上整的元素，在$A$与$B$之间的每个环上也整。
3. 利用第1部分和第2部分证明命题的第2部分和第4部分，并找出$\mathbb{Z}[\sqrt 2, \sqrt 3]$作为$\mathbb{Z}$-模的生成元。
:::

::: exercise exr:intx-ufd-normal {level=2}
分步证明@prop:intx-ufd-normal。

1. 在唯一分解整环中，每一个分数都可以写成 $a/b$，其中没有素元同时整除 $a$ 和 $b$。
2. 证明该命题，并推得$k[x, y]$是整闭的。
3. 证明$\mathbb{Z}[\sqrt{-3}]$不是唯一分解整环，可用@eq:intx-four或该命题。
:::

::: exercise exr:intx-quadratic {level=2}
证明@prop:intx-quadratic对于$d = -3$和$d = -5$成立，无需使用一般性论证。

1. 设$x = r + s\sqrt{-3}$，其中$t = 2r$和$n = r^2 + 3s^2$是整数。证明$2r$和$2s$是奇偶性相同的整数，并推出$x \in \mathbb{Z}[\omega]$。
2. 对$d = -5$进行同样的处理，并证明$2r$和$2s$是偶数。
3. 找出在 $\mathbb{Z}[\omega]$ 中范数为 $1$ 和 $3$ 的所有元素。
:::

::: exercise exr:intx-field {level=2}
分步证明@prop:intx-field。

1. 在整环中，证明次数最小的整依赖方程，其常数项不为零。
2. 证明该命题的第一部分，并通过$k \subseteq k[x]/(x^2)$说明当$B$不是整环时，该结论不成立。
3. 证明第2部分，并证明$\mathbb{Z}[i]$的极大理想$\mathfrak{q} = (1 + i)$满足$(2) = \mathfrak{q} \cap \mathbb{Z}$。
:::

::: exercise exr:intx-cusp {level=2}
设$A = k[x^2, x^3] \subseteq k[x]$，即不含$x$项的多项式。

1. 证明$A$与$k[x]$有相同的分式域$k(x)$。
2. 证明$k[x]$是$A$上的整数元素，并且它是整闭的。
3. 由此推出，$A$在$k(x)$中的整闭包是$k[x]$，且$A$不是整闭的。
:::

::: exercise exr:intx-discriminant {level=2}
1. 求$1, \sqrt{-5}$在$\mathbb{Q}(\sqrt{-5})$的迹形式下的对偶基，并验证$\mathbb{Z}[\sqrt{-5}]$在由对偶基张成的格中的指数为$20$。
2. 证明$\mathbb{Q}(\sqrt 2, \sqrt 3)$的基$1, \sqrt 2, \sqrt 3, \sqrt 6$的判别式为$9216 = 2^{10} \cdot 3^2$。
3. 证明$(\sqrt 2 + \sqrt 6)/2$在$\mathbb{Z}$上是整的。因此$\mathbb{Z}[\sqrt 2, \sqrt 3]$不是整闭的，尽管@exr:intx-sqrt2-sqrt3找到了一个生成该域的整元素。
:::

::: exercise exr:intx-integral-criteria {level=3}
完整地证明@thm:intx-integral-criteria，写出所有细节。

1. 手算证明@lem:intx-determinant-trick在$n = 2$时的情形，并写出伴随矩阵。
2. 利用第3部分，说明$\sqrt[3]{2} + \sqrt 2$在$\mathbb{Z}$上是整的，而不必求出它的方程。指出$\mathbb{R}$的一个子环$C$，它是有限生成的$\mathbb{Z}$-模。
3. 证明第4部分需要模是忠实的。找出一个$A[b]$-模$M \neq 0$，它在$A$上有限，但$b$在$A$上不是整的。
:::

::: exercise exr:intx-lying-over {level=3}
由@prop:intx-field和局部化，分步证明@thm:intx-lying-over。

1. 证明：对每个乘法集$S \subseteq A$，$S^{-1}B$在$S^{-1}A$上都是整的。
2. 证明：非零环有极大理想，且$B_{\mathfrak{p}} \ne 0$。
3. 完成证明。设$k[x] \subseteq k[x, y]/(y^2 - x)$，其中$k$的特征不为$2$。求出$(x - 4)$上方和$(x)$上方的所有素理想。
:::

::: exercise exr:intx-normal-local {level=3}
分步证明@prop:intx-normal-local。

1. 证明：当$c \in B$在$A$上是整的时，$c/s$在$S^{-1}A$上是整的。
2. 证明证明第一部分的逆命题，注意元素$u$。
3. 设$A = k[x^2, x^3]$。证明$A_{x^2} = k[x, 1/x]$，且$A$的每个不是$(x^2, x^3)$的极大理想都不含$x^2$中的元素。由此推出：对每个这样的$\mathfrak{m}$，$A_{\mathfrak{m}}$都是整闭的。
:::

::: exercise exr:intx-going-down {level=3}
填写@thm:intx-going-down证明的步骤。

1. 证明$U$是$B$的乘法集，并且$0 \notin U$。
2. 设$y = as$，其中$a \in K$非零。证明$a^{-r} m_y(ax)$是$s = y/a$在$K$上的极小多项式。
3. 证明：$B$的一个素理想若不含$U$中的元素且包含$\mathfrak{p}'B$，则它包含在$\mathfrak{q}$中，并且位于$\mathfrak{p}'$上方。在$\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$中为$\mathfrak{q} = (x, 2 + i)$和$\mathfrak{p}' = (5)$找出这样的素理想。
:::

::: exercise exr:intx-cusp-curve {level=3}
设$R = k[x, y]/(y^2 - x^3)$，即尖点环。

1. 证明映射$\varphi : k[x, y] \to k[t]$满足$x \mapsto t^2$和$y \mapsto t^3$时，核为$(y^2 - x^3)$。将$f = f_0(x) + y f_1(x)$模$y^2 - x^3$写出，并把$\varphi(f)$按偶次和奇次分解。
2. 由此推出$R \cong k[t^2, t^3]$是整环，其分式域为$k(t)$，且$t = y/x$。
3. 证明$R$在$k(t)$中的整闭包是$k[t]$。
:::

::: exercise exr:intx-going-down-fails {level=4 source=eisenbud1995}
设$B = k[x, y]$，设$A$是满足$f(0, y) = f(1, y)$的$f \in B$构成的环，如@fig:intx-counterexample所示。

1. 证明$B = A[x]$在$A$上是整的。设$\mathfrak{q} = (x, y)$，$\mathfrak{p} = \mathfrak{q} \cap A$。再设$\mathfrak{p}' = (x + y - 1)B \cap A$。利用$x^2 - x$证明$\mathfrak{p}' \subsetneq \mathfrak{p}$。
2. 设$\mathfrak{q}' \subseteq \mathfrak{q}$是$B$中位于$\mathfrak{p}'$上方的素理想。证明$(x + y - 1)(y - x) \in A$，并推出$y - x \in \mathfrak{q}'$。
3. 证明$f = x(x - 1)(y - x) \in A$属于$\mathfrak{q}'$但不属于$(x + y - 1)B$。由此推出$A \subseteq B$的下降性质不成立。

交换代数书籍，例如[@eisenbud1995]，给出了这类例子，它们通过粘合点或直线构造而成。
:::

::: exercise exr:intx-cohen-seidenberg {level=4 source=cohenseidenberg1946}
科恩和赛登伯格在1946年证明了“上方存在”“上升”和“下降”。本题证明链的形式，以及支撑“上方存在”的扩张理想相关结论。

1. 证明：单步的上升性质可以提升每个有限链$\mathfrak{p}_0 \subseteq \dots \subseteq \mathfrak{p}_n$，即从$\mathfrak{p}_0$上方的任意$\mathfrak{q}_0$开始。对下降性质陈述并证明同样的结论。
2. 设$A \subseteq B$为整扩张，$\mathfrak{p}$是$A$的素理想。利用@lem:intx-ideal-integral证明$\mathfrak{p}B \cap A = \mathfrak{p}$。
3. 设$\mathfrak{q}$是$B$中包含$\mathfrak{p}B$且不含$A \setminus \mathfrak{p}$中元素的理想中极大的一个。证明$\mathfrak{q}$存在、是素理想，并且位于$\mathfrak{p}$上方。这给出了不用局部化的“上方存在”证明。
:::

::: exercise exr:intx-compute {level=2 compute=true}
对不超过$30$的素数运行@alg:intx-fibre。将它们分为分歧、分裂和惰性三类，并验证分裂素数正是满足$\equiv 1 \pmod 4$的那些。对每个分裂素数$p$，找出$a + bi$，使得$(p, i - r) = (a + bi)$对较小的根$r$成立。
:::

::: exercise exr:intx-lean {level=2 lean=true}
在 Mathlib 中，整闭整环是`IsIntegrallyClosed`。证明唯一分解整环是整闭的。

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsDomain R] [UniqueFactorizationMonoid R] :
    IsIntegrallyClosed R := by
  sorry
```
:::
