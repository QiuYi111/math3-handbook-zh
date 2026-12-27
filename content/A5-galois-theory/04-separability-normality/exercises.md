---
title: 练习
---

::: exercise exr:sepn-multiple-roots {level=1}
求$f = x^4 - 2x^3 + 2x - 1$在$\mathbb{Q}$上的重根，方法是计算$\gcd(f, f')$。然后分解$f$，并给出每个根的重数。
:::

::: exercise exr:sepn-f3-cubic {level=1}
$x^3 + x + 1$在$\mathbb{F}_3$上是否可分？它是否不可约？在$\mathbb{F}_3$上分解它。
:::

::: exercise exr:sepn-sqrt23-normal {level=1}
证明$\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$是正规且可分的。列出它到$\mathbb{C}$的 K-嵌入，并验证@prop:sepn-aut-equality。
:::

::: exercise exr:sepn-derivatives {level=1}
计算 $x^{10} + x^5 + 1$ 对 $\mathbb{F}_5$ 的形式导数，$x^6 + x^3 + x$ 对 $\mathbb{F}_3$ 的形式导数，以及 $x^4 + x^2$ 对 $\mathbb{F}_2$ 的形式导数。这三个多项式中哪些是可分离的？
:::

::: exercise exr:sepn-artin-schreier {level=2}
设$p$为素数。证明$f = x^p - x - 1$在$\mathbb{F}_p$上是可分离的。若$\alpha$是根，则$\alpha + 1$也是根，且所有根均可用$\alpha$表示。
:::

::: exercise exr:sepn-primitive-i-fourth-root {level=2}
设 $\alpha = \sqrt[4]{2}$ 和 $L = \mathbb{Q}(\alpha, i)$。证明 $[L : \mathbb{Q}] = 8$，并证明 $\alpha + i$ 是 $L/\mathbb{Q}$ 的一个原根。（列出八个值 $i^a\alpha \pm i$，并说明它们互不相同。）
:::

::: exercise exr:sepn-degree-two {level=2}
证明每一个次数为 2 的扩张都是正常的。在特征不为 2 的情况下，它也是可分离的，且形式为 $K(\sqrt d)$。在特征为 2 的情况下，给出一个次数为 2 但不可分离的扩张。
:::

::: exercise exr:sepn-normal-closure-fourth-root {level=2}
求 $M$（$\mathbb{Q}(\sqrt[4]{2})/\mathbb{Q}$ 的正规闭包）在 $\mathbb{C}$ 中的位置，以及它相对于 $\mathbb{Q}$ 的次数。$\mathbb{Q}(\sqrt[4]{2})$ 到 $M$ 有多少个 K-嵌入？有多少个自同构？
:::

::: exercise exr:sepn-squarefree-compute {level=2 compute=true}
使用包`examples/A5/separable`中的`SquareFree`和`SquareFreeFp`，求$x^6 - 3x^5 + 6x^3 - 3x^2 - 3x + 2$在$\mathbb{Q}$上的无平方因子分解，以及$x^9 + x^6 + 2x^3 + 2$在$\mathbb{F}_3$上的无平方因子分解。把每个结果乘开，以验证答案。
:::

::: exercise exr:sepn-lean-separable {level=2 lean=true}
在Lean中证明$x^3 - 2$关于$\mathbb{Q}$是可分离的。引理`Polynomial.separable_X_pow_sub_C`说明当$n \neq 0$和$a \neq 0$在域中时，$x^n - a$是可分离的，而`norm_num`证明了这两个事实。

```lean
open Polynomial in
example : (X ^ 3 - C (2 : ℚ)).Separable := by
  sorry
```
:::

::: lean exr:sepn-lean-separable
:::

::: exercise exr:sepn-higher-multiplicity {level=3}
设$K$的特征为$p$，且$\alpha$是$f$的根，重数为$m$。证明$\alpha$是$f'$的根，重数至少为$m - 1$；当$p \nmid m$时取等号，当$p \mid m$时重数至少为$m$。举一个例子，其中$\alpha$是$f'$的根，重数大于$m$。
:::

::: exercise exr:sepn-normal-embeddings {level=3}
设 $L/K$ 为有限的，且 $M$ 是包含 $L$ 的 $K$ 的正规扩张。证明 $L/K$ 是正规的当且仅当每个 K-嵌入 $\sigma \colon L \to M$ 都包含 $\sigma(L) = L$。
:::

::: exercise exr:sepn-bad-c {level=3}
设 $\theta = \sqrt[3]{2}$。求所有 $c \in \mathbb{C}$，使得六个数 $\omega^a\theta + c\omega^b$，其中包含 $a \in \{0, 1, 2\}$ 和 $b \in \{1, 2\}$，有两两相等。证明除 $c = 0$ 外，其余均非有理数，因此对任意非零的 $c \in \mathbb{Q}$，$\theta + c\omega$ 是 $\mathbb{Q}(\theta, \omega)$ 的一个原始元。
:::

::: exercise exr:sepn-infinitely-many {level=3}
在@prop:sepn-no-primitive中，证明对于$c \in K$的$K(s + ct)$两两不同。（若$K(s + ct) = K(s + c't)$，其中$c \neq c'$，则$s$和$t$都在其中，再比较次数。）由此推出$L/K$有无穷多个中间域。
:::

::: exercise exr:sepn-perfect-extension {level=3}
设$K$是完备域，$L/K$是代数扩张。证明$L/K$可分。若$L/K$有限，证明$L$也是完备域。
:::

::: exercise exr:sepn-steinitz {level=4 source=steinitz1910}
证明斯坦因茨定理：有限扩张$L/K$有本原元，当且仅当它只有有限多个中间域。一个方向用@exr:sepn-artin。另一个方向先处理有限$K$的情形；对无限$K$，证明域$K(\alpha + c\beta)$（$c \in K$）不可能彼此都不同。
:::

::: exercise exr:sepn-artin {level=4 source=artin1944}
设$L = K(\gamma)$有限，设$E$是中间域。设$g = m_{\gamma, E}$，并设$E_0$是由$g$的系数在$K$上生成的域。通过比较$[L : E_0]$和$[L : E]$证明$E_0 = E$。由此推出：$L/K$的中间域个数至多等于$m_{\gamma, K}$在$L[x]$中的首一因式个数。这是阿廷证明本原元定理的途径。
:::
