---
title: 练习
---

::: exercise exr:nfld-golden {level=1}
证明$(1 + \sqrt 5)/2$是一个代数整数，而$(1 + \sqrt 3)/2$不是。给出每个数的最小多项式。
:::

::: exercise exr:nfld-inverse {level=1}
求$1 + \sqrt[3]{2}$在$\mathbb{Q}(\sqrt[3]{2})$的基$1, \sqrt[3]{2}, \sqrt[3]{4}$下的逆。
:::

::: exercise exr:nfld-signature-fourth {level=1}
写出$\mathbb{Q}(\sqrt[4]{2})$的四个嵌入，并求它的符号差。
:::

::: exercise exr:nfld-norm-six {level=1}
列出$\mathbb{Q}(\sqrt{-2})$中范数不超过$6$的所有整数。把它们画在平面上。
:::

::: exercise exr:nfld-minpoly {level=2}
用高斯引理证明@prop:nfld-minimal-polynomial。设$\alpha$是首一多项式$g \in \mathbb{Z}[x]$的一个根，且设$g = m_\alpha h$属于$\mathbb{Q}[x]$。

1. 证明存在正整数 $c$ 和 $e$，使得 $cm_\alpha$ 和 $eh$ 是关于 $\mathbb{Z}[x]$ 的本原多项式。
2. 用 A4，即@thm:pring-gauss-lemma，证明$ce = 1$。
:::

::: exercise exr:nfld-square-root {level=2}
设$a$是数域$K$中的一个整数，设$u$是$x^2 - a$在$K$的扩张中的一个根。

1. 证明$u$是一个代数整数。
2. 求$u$在$a = 1 + \sqrt 2$时的最小多项式，并求$\mathbb{Q}(u)$的符号差。
3. 设$u \in K$，且$u^2 \in \mathcal{O}_K$。证明$u \in \mathcal{O}_K$。若把$u^2$换成$2u$，结论是否仍成立？
:::

::: exercise exr:nfld-roots-sqrt2-i {level=2}
求$\mathbb{Q}(\sqrt 2, i)$中的所有单位根。
:::

::: exercise exr:nfld-infinitely-many-primes {level=2}
设$K$是一个数域。

1. 证明：$\mathcal{O}_K$的每个非零素理想都恰好包含一个素数。
2. 证明$\mathcal{O}_K$有无穷多个非零素理想。使用 A7，即@thm:intx-lying-over。
3. 证明：$\mathcal{O}_K$中的每一个非零素理想都是极大的。使用@cor:nfld-ideal-rank。
:::

::: exercise exr:nfld-subring {level=2}
设$S$是数域$K$的一个子环，且作为阿贝尔群是有限生成的。

1. 证明 $S \subseteq \mathcal{O}_K$。因此 $\mathcal{O}_K$是 $K$中最大的、作为群被有限生成的子环。
2. 证明$\mathbb{Z}[\tfrac12]$作为群不是有限生成的，无需使用第1部分。
:::

::: exercise exr:nfld-denominator {level=2}
设$\alpha$是数域中次数为$d$的元素，设$cx^d + c_1x^{d-1} + \dots + c_d$是$\mathbb{Z}[x]$中的以$\alpha$和$c > 0$为根的本原多项式。

1. 证明$c\alpha$是一个代数整数。
2. 设$m$为最小的正整数，使得$m\alpha$是代数整数。证明$m \mid c$和$c \mid m^d$。
3. 求$\alpha = 1/\sqrt 8$的$c$和$m$。
:::

::: exercise exr:nfld-roots-of-unity {level=3}
不用@thm:nfld-bounded，证明@prop:nfld-roots-of-unity中的有限性。

1. 证明对一切$m \geq 1$都有$\varphi(m) \geq \sqrt{m/2}$。先处理素数幂的情形。
2. 设$K$的次数为$n$。证明：$K$中的每一个单位根的阶至多为$2n^2$，且$w_K \leq 2n^2$。
3. 在次数$4$中，$w_K$可以取哪些值？为每个值举出一个域。
:::

::: exercise exr:nfld-two-cos {level=3}
设$\alpha$为一个代数整数，其共轭均为实数且位于$[-2, 2]$中。证明$\alpha$的每一个共轭都是$2\cos(r\pi)$与有理数$r$的乘积。提示：考虑$x^2 - \alpha x + 1$的一个根$\beta$。也证明其逆命题。
:::

::: exercise exr:nfld-plastic {level=3}
设 $f(x) = x^3 - x - 1$。

1. 证明$f$在$\mathbb{Q}$上不可约，并且有且仅有一个实根$\rho$，且$\rho > 1$。
2. 证明另外两个根位于单位圆内部。
3. 证明从 $\rho^k$ 到最近有理整数的距离在 $k \to \infty$ 时趋近于 $0$。
:::

::: exercise exr:nfld-resultant-sum {level=3}
设$\alpha$和$\beta$为代数整数，其最小多项式分别为$f$和$g$。使用A5与@prop:splf-resultant-sum的结式。

1. 证明$\alpha + \beta$是$\mathbb{Z}[y]$中一个次数为$\deg f \cdot \deg g$的首一多项式的根。这再次说明两个整数之和是整数。
2. 求出$\sqrt 2 + \sqrt[3]{2}$的多项式。
3. 给出一个关于$\alpha\beta$的多项式，以根的乘积形式表示，并证明其系数属于$\mathbb{Z}$。
:::

::: exercise exr:nfld-smallest-house {level=4 source=schinzelzassenhaus1965}
设$M_n$是大于$1$的、次数为$n$的代数整数的最小house值。

1. 证明$M_n$存在，并且$M_n \leq 2^{1/n}$成立。
2. 证明 $M_1 = 2$ 和 $M_2 = \sqrt 2$。
3. 兰兰与扎森豪斯猜想 $M_n \geq 1 + c/n$ 有一个常数 $c > 0$。迪米特罗夫证明了 $M_n \geq 2^{1/(4n)}$ 对于 $n > 1$ [@dimitrov2019]。推得 $n(M_n - 1)$ 在 $n > 1$ 上介于两个正常数之间。
4. 计算 $M_3$，并与 $2^{1/3}$ 比较。
:::

::: exercise exr:nfld-four-squares {level=4 source=siegel1921}
若数域$K$中的元素$\alpha$对每个实嵌入$\sigma$都满足$\sigma(\alpha) > 0$，则称它为全正的。西格尔证明了，$K$中的每个全正元素都能表示成$K$中四个元素的平方和。

1. 证明$K$中非零的平方和是完全正的。
2. 证明$2 + \sqrt 2$是全正的；它不能表示成$\mathbb{Z}[\sqrt 2]$中元素的平方和，但能表示成$\mathbb{Q}(\sqrt 2)$中两个元素的平方和。
3. 证明$K = \mathbb{Q}$中的西格尔定理，使用T1，@thm:sqs-four-squares。
4. 阅读$K = \mathbb{Q}(i)$中的定理。用该定理证明其中每个元素都是两个平方之和。
:::

::: exercise exr:nfld-compute {level=2 compute=true}
编写一个程序，实现@alg:nfld-bounded。找出次数至多为$3$、house值至多为$3/2$的所有代数整数。各次数下分别有多少个？大于$1$的最小house值是多少？
:::

::: exercise exr:nfld-lean {level=2 lean=true}
`K`的整数环是`NumberField.RingOfIntegers K`，记作`𝓞 K`。证明$\mathbb{Q}$中的整数属于$\mathbb{Z}$。库中知道$\mathbb{Z}$是整闭的，依据是`IsIntegrallyClosed.isIntegral_iff`。

```lean
import Mathlib.NumberTheory.NumberField.Basic

open NumberField in
example (x : 𝓞 ℚ) : ∃ n : ℤ, (x : ℚ) = n := by
  sorry
```
:::
