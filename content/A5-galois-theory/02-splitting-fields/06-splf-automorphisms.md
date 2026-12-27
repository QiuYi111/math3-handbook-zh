---
title: 扩张的自同构
---

共轭映射$a + bi \mapsto a - bi$是一个双射$\mathbb{C} \to \mathbb{C}$，它保持加法和乘法，并且固定每一个实数。它交换多项式$x^2 + 1$的两个根$\pm i$。本节研究任意扩张的这类映射。

::: definition def:splf-automorphism (扩张的自同构)
设$L/K$为一个扩张。一个**扩张的自同构**$L/K$，即$L$的一个**K-自同构**，是指对每个$c \in K$都满足$\sigma(c) = c$的域同构$\sigma \colon L \to L$。$L$的K-自同构在复合运算下构成一个群，记作$\operatorname{Aut}(L/K)$。
:::

::: lean def:splf-automorphism
:::

该恒等映射是一个K-自同构，其中两个的复合固定$K$，一个的逆也如此。因此$\operatorname{Aut}(L/K)$是$L$的全部自同构所成群的一个子群。一个K-自同构也是$L$作为$K$上向量空间的线性映射，因为$\sigma(c\beta) = \sigma(c)\sigma(\beta) = c\,\sigma(\beta)$。

::: proposition prop:splf-roots-permuted (自同构置换根。)
设 $\sigma \in \operatorname{Aut}(L/K)$ 和 $f \in K[x]$。

1. 如果 $\alpha \in L$ 是 $f$ 的根，那么 $\sigma(\alpha)$ 也是它的根。因此，$\sigma$ 在 $L$ 中对 $f$ 的根集 $R$ 进行置换。
2. 若$L = K(\alpha_1, \dots, \alpha_n)$，则$\sigma$由$\sigma(\alpha_1), \dots, \sigma(\alpha_n)$的值唯一确定。
3. 若$L$在$K$上由集合$R$生成，那么把$\sigma$映到它在$R$上的限制，是从$\operatorname{Aut}(L/K)$到$R$的排列群的单射群同态。
:::

::: proof
1. 设 $f = \sum a_i x^i$。由于 $\sigma$固定每一个 $a_i$，故有 $f(\sigma(\alpha)) = \sum a_i\sigma(\alpha)^i = \sigma\bigl(\sum a_i\alpha^i\bigr) = \sigma(0) = 0$。因此 $\sigma$将 $R$映射到 $R$。它是一一对应的，且 $R$是有限的，所以它对 $R$进行置换。
2. $L$的每个元素都是$\alpha_i$中多项式的商，系数属于$K$（@prop:fext-adjoin-quotients）。映射$\sigma$固定系数，并保持和、积、商运算，所以值$\sigma(\alpha_i)$决定了它的像。
3. 限制保持复合，因此是群同态。由第2部分可知它是单射。
:::

::: lean prop:splf-roots-permuted
:::

所以，对于次数为$n$的多项式的分裂域，$\operatorname{Aut}(L/K)$同构于$S_n$的一个子群（A3，@def:grp-symmetric-group）。由拉格朗日定理（A3，@thm:cos-lagrange），它的阶整除$n!$。下一个定理给出更紧的界。

::: theorem thm:splf-aut-bound (自同构群的阶数)
设$L$是$f \in K[x]$在$K$上的分裂域。则$\lvert\operatorname{Aut}(L/K)\rvert \le [L : K]$；当$f$在$L$中的根互不相同时取等号。
:::

::: proof
将@thm:splf-uniqueness与$K' = K$、$L' = L$和$\sigma$代入恒等式。扩展$K$恒等式的同构$L \to L$是$\operatorname{Aut}(L/K)$中的元素。
:::

::: lean thm:splf-aut-bound
:::

## 三个群

::: example ex:splf-v4 (Q(√2, √3) 的四个自同构)
设$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$为$(x^2 - 2)(x^2 - 3)$的分裂域。四个根$\pm\sqrt 2, \pm\sqrt 3$互不相同且$[L : \mathbb{Q}] = 4$，因此$\lvert\operatorname{Aut}(L/\mathbb{Q})\rvert = 4$。一个$\mathbb{Q}$-自同构将$\sqrt 2$映射到$x^2 - 2$的一个根，将$\sqrt 3$映射到$x^2 - 3$的一个根。因此，这四个自同构就是四种符号变化。
$$ \sigma_{\epsilon, \eta} \colon \sqrt 2 \mapsto \epsilon\sqrt 2, \quad \sqrt 3 \mapsto \eta\sqrt 3, \qquad \epsilon, \eta \in \{1, -1\} , $$
如@fig:splf-v4所示。在基$1, \sqrt 2, \sqrt 3, \sqrt 6$下，映射$\sigma_{\epsilon, \eta}$把坐标乘以$1, \epsilon, \eta, \epsilon\eta$。每个映射与自身复合都是恒等映射。所以$\operatorname{Aut}(L/\mathbb{Q})$是克莱因四元群$V_4$（A3，@def:grp-klein-four）。
:::

::: figure fig:splf-v4 {fig=a5-splf-v4 width=0.9}
$\mathbb{Q}(\sqrt 2, \sqrt 3)$在$\mathbb{Q}$上的四个自同构排成2×2网格，由$\sqrt 2$（列）和$\sqrt 3$（行）的符号决定。每个单元格列出$\sqrt 2$、$\sqrt 3$和$\sqrt 6$的像。当$\sqrt 2$和$\sqrt 3$中恰有一个变号时，$\sqrt 6$也变号。
:::

::: example ex:splf-cbrt2-trivial (一个没有非恒等自同构的域)
设$L = \mathbb{Q}(\theta)$，其中$\theta = \sqrt[3]{2}$。一个$\mathbb{Q}$-自同构把$\theta$映到$L$中2的一个立方根。域$L$包含于$\mathbb{R}$，而$\theta$是2的唯一实立方根。所以$\sigma(\theta) = \theta$，$\operatorname{Aut}(L/\mathbb{Q})$是平凡群，尽管$[L : \mathbb{Q}] = 3$。@thm:splf-aut-bound中的等号在这里不成立，因为$L$不是分裂域。
:::

::: proposition prop:splf-cbrt2-s3 (Q(∛2, ω) 的自同构) {lean="none: the statement is a computation in the splitting field of x^3 - 2 over Q, which Mathlib does not carry out"}
设$L = \mathbb{Q}(\theta, \omega)$为$x^3 - 2$的分裂域。限制到三个根$\theta, \omega\theta, \omega^2\theta$上，是从$\operatorname{Aut}(L/\mathbb{Q})$到根的全体排列构成的群$S_3$的同构。该群由下列元素生成：
$$ \rho \colon \theta \mapsto \omega\theta, \ \omega \mapsto \omega \qquad\text{and}\qquad \kappa \colon \theta \mapsto \theta, \ \omega \mapsto \omega^2 , $$
其中$\rho$的阶为3，$\kappa$是复共轭。
:::

::: proof
这些根互不相同且满足$[L : \mathbb{Q}] = 6$，所以由@thm:splf-aut-bound知$\operatorname{Aut}(L/\mathbb{Q})$的阶为 6。由@prop:splf-roots-permuted，它嵌入到阶同为 6 的$S_3$中，因此该嵌入是满射。自同构把$\theta$送到$x^3 - 2$的 3 个根之一，把$\omega$送到$x^2 + x + 1$的 2 个根之一，而这两个值决定了该自同构。因此至多有$3 \cdot 2 = 6$种选择，而自同构共有 6 个，所以每种选择都会出现。特别地，$\rho$存在，且它把$\theta \mapsto \omega\theta \mapsto \omega^2\theta \mapsto \theta$映成，即一个 3-循环。复共轭把$L$映到自身，因为它置换$x^3 - 2$的根，而这些根生成$L$。它固定$\theta$并交换$\omega\theta$与$\omega^2\theta$，即一个对换。一个 3-循环和一个对换生成$S_3$。
:::

$x^3 - 2$的根是一个等边三角形的顶点，六个自同构在这些顶点上的作用正是三角形的六个对称（@fig:splf-s3-triangle）。自同构$\rho$是旋转三分之一圈，$\kappa$是关于实轴的反射。这与A3中$D_3 \cong S_3$的同构（@ex:grp-d3-s3）一致。

::: figure fig:splf-s3-triangle {fig=a5-splf-s3-triangle width=0.95}
$\mathbb{Q}(\sqrt[3]{2}, \omega)$的六个自同构，对应$x^3 - 2$的根构成的三角形的对称。上行：恒等映射、$\rho$和$\rho^2$，分别是旋转0°、120°和240°。下行：$\kappa$、$\rho\kappa$和$\rho^2\kappa$，是三个反射。每个小图中，箭头从每个根指向它的像。
:::

@ex:splf-x4-plus-1中$\mathbb{Q}(\zeta_8) = \mathbb{Q}(i, \sqrt 2)$的自同构群的阶也是4。它的元素把$\zeta_8$映到$\zeta_8^k$，其中$k = 1, 3, 5, 7$。由于当$k$为奇数时$k^2 \equiv 1 \pmod 8$，每个元素的阶至多为2，所以该群又是$V_4$。它置换四个根，但远不是$S_4$的全部：由@prop:splf-roots-permuted的第2部分，$\zeta_8$的像决定了这个自同构。

::: pitfall pit:splf-aut-not-all-perms (并非根的每个排列都是自同构)
在$\mathbb{Q}(\sqrt 2, \sqrt 3)$中，交换$\sqrt 2 \leftrightarrow \sqrt 3$固定了$-\sqrt 2$和$-\sqrt 3$，这是一个四个根的排列，但没有任何自同构能实现这种交换。自同构将$x^2 - 2$的一个根映射到$x^2 - 2$的一个根。群$V_4$有4个元素，四个根共有$4! = 24$种排列。
:::

::: check chk:splf-automorphisms
1. 列举$\operatorname{Aut}(\mathbb{Q}(i)/\mathbb{Q})$的元素。
2. 在$\mathbb{Q}(\sqrt[3]{2}, \omega)$中，计算$\rho^2(\sqrt[3]{4})$和$\kappa\rho(\omega\sqrt[3]{2})$。
3. 这个映射$a + b\sqrt 2 \mapsto a + 2b\sqrt 2$是$\mathbb{Q}(\sqrt 2)$的自同构吗？
:::
