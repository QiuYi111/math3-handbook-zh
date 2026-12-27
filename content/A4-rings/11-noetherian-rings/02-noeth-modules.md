---
title: 诺特模
---

## 子模、商模与扩张

链条件传递到子模和商模，并且也能从它们恢复回来。

::: proposition prop:noeth-module-extension (子模、商模与扩张)
设$N$是$R$-模$M$的一个子模。则$M$是诺特模当且仅当$N$和$M/N$都是诺特模。
:::

::: proof
假设$M$是诺特环。$N$的子模链是$M$的子模链，因此它会终止。根据对应定理（@thm:modh-isomorphism-theorems），$M/N$的子模是$L \supseteq N$为$M$的子模时的商模$L/N$，且对应保持包含关系。因此，$M/N$的子模链来自$M$的子模链，且也会终止。

假设$N$和$M/N$是诺特环，设$L_1 \subseteq L_2 \subseteq \cdots$是$M$的子模链。链$L_k \cap N$在$N$中以及链$(L_k + N)/N$在$M/N$中终止，因此存在一个$n$，使得对$m \geq n$
$$ L_m \cap N = L_n \cap N \quad \text{and} \quad L_m + N = L_n + N . $$
我们证明了$L_m = L_n$。设$x \in L_m$。由于$x \in L_m + N = L_n + N$，我们可以写出$x = y + z$，其中包含$y \in L_n$和$z \in N$。那么$z = x - y$位于$L_m$中，因为$L_n \subseteq L_m$。所以$z \in L_m \cap N = L_n \cap N$，且$x = y + z \in L_n$。因此$L_m = L_n$对$m \geq n$成立。
:::

::: lean prop:noeth-module-extension
:::

最后一步证明了一个我们稍后会再次使用的事实：若$L \subseteq L'$是子模，且与$N$的交集相同，与$N$的和相同，则$L = L'$。

::: corollary cor:noeth-direct-sum (有限直和)
诺特模的直和$M_1 \oplus \dots \oplus M_n$是诺特模。如果$R$是诺特环，则$R^n$是诺特模。
:::

::: proof
对于$n = 2$，模块$M_1$是模块$M_1 \oplus M_2$的子模块，商模块为$M_2$，且@prop:noeth-module-extension成立。对$n$进行归纳即可完成证明。
:::

::: lean cor:noeth-direct-sum
:::

::: proposition prop:noeth-fg-module (诺特环上的有限生成模)
设$R$是一个诺特环。每一个有限生成的$R$-模都是诺特模。因此，每一个有限生成$R$-模的子模都是有限生成的。
:::

::: proof
如果$M$由$n$个元素生成，那么$M$是$R^n$（@prop:modh-quotient-of-free）的一个商模。模块$R^n$由@cor:noeth-direct-sum可知是诺特模，其商模$M$由@prop:noeth-module-extension可知也是诺特模。
:::

::: lean prop:noeth-fg-module
:::

在诺特环上，每一个有限生成模因此都可以由一个列数有限的矩阵来表示，意义如@def:modh-presentation。关系模是$R^n$的一个子模，且是有限生成的。在$\mathbb{Z}$上，这一点是第九章所使用的事实。第八章的@exr:modh-not-finitely-generated展示了一个该性质不成立的环。

::: example ex:noeth-q-not-noetherian (不是诺特模的模)
$\mathbb{Z}$-模 $\mathbb{Q}$不是诺特模。链
$$ \mathbb{Z} \subsetneq \tfrac12 \mathbb{Z} \subsetneq \tfrac14 \mathbb{Z} \subsetneq \tfrac18 \mathbb{Z} \subsetneq \cdots $$
永不终止。因此，诺特环上的模未必是诺特的；@prop:noeth-fg-module需要有限生成。由于$\mathbb{Z}$是诺特子模，而商模$\mathbb{Q}/\mathbb{Z}$包含这些像的链，故$\mathbb{Q}/\mathbb{Z}$也不是诺特的。
:::

## 商环

::: proposition prop:noeth-quotient (诺特环的商环)
设$R$为诺特环，$I$为一个理想，则$R/I$是诺特环。若$\varphi: R \to S$是满射环同态，则$S$是诺特环。
:::

::: proof
根据环的对应定理（@thm:rquo-correspondence），$R/I$的理想是$J/I$中$J \supseteq I$理想对应的$R$，且这种对应保持包含关系。$R/I$的理想链来源于$R$的理想链，且该链最终终止。对于第二部分，由第一同态定理（@thm:rquo-first-isomorphism）得出$S \cong R/\ker\varphi$。
:::

::: lean prop:noeth-quotient
:::

$R/I$的理想是$R/I$的$R$-子模。所以当$M = R$，$N = I$为@prop:noeth-module-extension时，命题也成立。

若一个环是某个诺特子环上的有限生成模，则这个环是诺特的。事实上，设$R \subseteq S$为环，其中$R$是诺特的，$S$是有限生成的$R$-模。则$S$的每个理想都是$S$的$R$-子模。由@prop:noeth-fg-module可知，它是有限生成的$R$-模，因此它作为$S$的理想是有限生成的。

::: example ex:noeth-quadratic (二次整数环)
环$\mathbb{Z}[\sqrt{-5}] = \{ a + b\sqrt{-5} : a, b \in \mathbb{Z} \}$作为$\mathbb{Z}$-模由$1$和$\sqrt{-5}$生成。因此它是诺特环，每个理想最多由两个元素生成：理想是$\mathbb{Z}^2$的子群，这样的子群秩至多为$2$（A3，@thm:fab-subgroup-free）。同样的论证适用于第三章中的每一个二次整数环。例如，理想$(2, 1 + \sqrt{-5})$不是主理想的，但它有两个生成元。
:::

::: check chk:noeth-modules
1. 证明 $\mathbb{Z}/4 \oplus \mathbb{Z}$ 是一个 Noetherian $\mathbb{Z}$-模。
2. $\mathbb{Z}$-模 $\mathbb{Z}[\tfrac12] = \{ a/2^k : a \in \mathbb{Z},\ k \geq 0 \}$ 是诺特环吗？环 $\mathbb{Z}[\tfrac12]$ 是诺特环吗？提示：环 $\mathbb{Z}[\tfrac12]$ 的理想 $J$ 由 $J \cap \mathbb{Z}$ 生成。
3. 设$R$是诺特环。为何$R[x]/(x^3)$也是诺特环，而无需借助希尔伯特定理？
:::
