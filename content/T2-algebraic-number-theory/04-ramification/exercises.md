---
title: 练习
---

::: exercise exr:ramk-sqrt-5 {level=1}
求$\mathbb{Z}[\sqrt{-5}]$在$2$、$3$和$5$上方的素理想，其中@thm:ramk-kummer-dedekind。对每种情况给出$e$和$f$。
:::

::: exercise exr:ramk-sqrt-10 {level=1}
在$\mathbb{Q}(\sqrt{10})$的整数环中分解$(7)$和$(13)$。$(13)$的因子是主理想吗？
:::

::: exercise exr:ramk-zeta-7 {level=1}
证明$2$在$\mathbb{Q}(\zeta_7)$中的剩余次数为$3$，用@thm:ramk-cyclotomic，也通过将$\Phi_7(x)$模$2$分解来证明。
:::

::: exercise exr:ramk-sqrt-23 {level=1}
哪些素数在$\mathbb{Q}(\sqrt{-23})$中分歧？$2$、$3$和$5$在那里如何分解？
:::

::: exercise exr:ramk-cbrt7 {level=2}
证明$\mathbb{Z}[\sqrt[3]{7}]$是$\mathbb{Q}(\sqrt[3]{7})$的整数环。在其中分解$2$、$3$、$5$和$7$。
:::

::: exercise exr:ramk-cbrt10 {level=2}
设$\theta = \sqrt[3]{10}$、$K = \mathbb{Q}(\theta)$和$b = (1 + \theta + \theta^2)/3$。则$\mathcal{O}_K = \mathbb{Z}[b]$（@ex:nfld-power-basis）。求$b$的最小多项式，并分解$(3)$。$3$是否完全分歧，正如$x^3 - 10$模$3$的分解所提示的那样？
:::

::: exercise exr:ramk-tower {level=2}
证明 @cor:ramk-tower。
:::

::: exercise exr:ramk-composite {level=2}
设$K$和$L$为数域，且$p$在$K$及$L$中完全分解。证明$p$在$KL$中完全分解。
:::

::: exercise exr:ramk-i-sqrt5 {level=2}
哪些素数在$\mathbb{Q}(i, \sqrt5)$中完全分裂？对其他素数，$e$、$f$和$g$分别是什么，为什么没有惰性素数？
:::

::: exercise exr:ramk-eisenstein {level=2}
设$K$的次数为$n$，设$p$为质数。

1. 设$K = \mathbb{Q}(a)$，其中$a$的最小多项式在$p$处是艾森豪斯坦的。证明$p$在$K$中完全分歧。
2. 设$p\mathcal{O}_K = \mathfrak{p}^n$，并设$a \in \mathfrak{p}$满足$a \notin \mathfrak{p}^2$。证明$K = \mathbb{Q}(a)$，且$a$的最小多项式在$p$处是艾森豪斯坦的。
:::

::: exercise exr:ramk-decomposition {level=3}
证明@prop:ramk-decomposition。对第一部分，令$\bar a$生成$\ell^\times$。选取属于类$\bar a$的$a \in \mathcal{O}_L$，使它对每个$\sigma \notin D$都属于$\sigma\mathfrak{P}$，并研究多项式$\prod_{\sigma \in G}(x - \sigma(a))$模$\mathfrak{P}$。
:::

::: exercise exr:ramk-unramified {level=3}
设 $K = \mathbb{Q}(\sqrt{-5})$ 和 $L = K(i)$。

1. 不用@cor:ramk-tower证明$K$中没有素理想在$L$中分歧。
2. 对$K$中在$2, 3, 5, 7, 11$和$29$上方的素理想，验证一个素数在$L$中完全分裂当且仅当它是主理想。
:::

::: exercise exr:ramk-frobenius-23 {level=3}
设$L$是$x^3 - x - 1$的分裂域，该多项式的判别式为$-23$。

1. 求素数$p \leq 31$（$23$除外）的弗罗贝尼乌斯元素的循环长度。对每个素数，给出$L$中的$f$和$g$。
2. 证明$f$为偶数当且仅当$p$不是模$23$的平方。
3. 求$p = 23$在$L$中的$e$、$f$和$g$。
:::

::: exercise exr:ramk-three-quadratics {level=3}
证明$(x^2 - 13)(x^2 - 17)(x^2 - 221)$模每个素数都有根，但没有有理根。用$\mathbb{Q}(\sqrt{13}, \sqrt{17})$的分解群来解释。
:::

::: exercise exr:ramk-infinitely-many {level=3}
设$K$为数域。不用切博塔廖夫定理证明，有无穷多个素数在$K$中完全分裂。（考虑伽罗瓦闭包的生成元取值的素因子$f(m)$。）
:::

::: exercise exr:ramk-root-everywhere {level=4 source=berendbilu1996}
设$f(x) \in \mathbb{Z}[x]$是一个多项式，它模每个素数都有根，但在$\mathbb{Q}$中没有根。

1. 证明$(x^2 + x + 1)(x^3 - 2)$就是一个例子。
2. 证明$f$的伽罗瓦群的每个元素都固定$f$的一个根。可以使用切博塔廖夫定理。
3. 证明$f$的次数至少是$5$。（由伯恩赛德引理，次数为$n \geq 2$的不可约多项式被排除。）
:::

::: exercise exr:ramk-compute-23 {level=2 compute=true}
统计素数$p < 10000$、$p \neq 23$在$x^3 - x - 1$的一个根的域中的分裂形状。将比例与切博塔廖夫定理比较，并列出前五个完全分裂的素数。
:::

::: exercise exr:ramk-lean {level=2 lean=true}
在 Lean 中证明，$\mathbb{Z}[i]$中的理想$(5)$是两个理想$(2 + i)$和$(2 - i)$的乘积，且二者不同。

```lean
import Mathlib

example :
    Ideal.span {(5 : GaussianInt)} =
        Ideal.span {(⟨2, 1⟩ : GaussianInt)} *
          Ideal.span {(⟨2, -1⟩ : GaussianInt)} ∧
      Ideal.span {(⟨2, 1⟩ : GaussianInt)} ≠
        Ideal.span {(⟨2, -1⟩ : GaussianInt)} := by
  sorry
```
:::
