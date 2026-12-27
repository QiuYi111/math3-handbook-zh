---
title: 计数嵌入
---

$L$ 关于 $K$ 的自同构是定义在 $L$ 到自身的映射。更简单的方法是计算从 $L$ 到一个包含所有共轭元素的大域上的映射数量，然后判断其中哪些映射的像落在 $L$ 中。本节完成这一计数，并从中直接读出可分性和正规性。

设$L/K$为一个扩张，$M$为一个包含$K$的域。$L$到$M$的一个K-嵌入是域同态$\sigma \colon L \to M$，满足对每个$c \in K$都有$\sigma(c) = c$。它是单射，因为每个域同态都是单射（见@prop:fext-hom-injective）。本节中$L/K$是有限扩张，$M$是$K$的一个扩张，在此扩张上，每个$\alpha \in L$在$K$上的极小多项式$m_\alpha$都分裂。$L/K$的正规闭包可以做到这一点；当$K = \mathbb{Q}$时，$\mathbb{C}$也可以。

@ex:splf-cbrt2-embeddings 在 $\mathbb{C}$ 中找到了三个 $\mathbb{Q}(\sqrt[3]{2})$ 的嵌入，每个对应 $x^3 - 2$ 的一个根。@fig:sepn-embeddings 绘制了它们。

::: figure fig:sepn-embeddings {fig=a5-sepn-embeddings width=0.85}
$\mathbb{Q}(\sqrt[3]{2})$到$\mathbb{C}$的三个嵌入$\sigma_1, \sigma_2, \sigma_3$。每个嵌入由$\theta = \sqrt[3]{2}$的像决定，而这个像必须是$x^3 - 2$的根：$\theta$、$\omega\theta$或$\omega^2\theta$。只有$\sigma_1$把域映入自身。
:::

## 计数

::: theorem thm:sepn-embeddings (计数嵌入)
设$L/K$有限，$M$如上。

1. $L$到$M$的K-嵌入个数至多为$[L : K]$，且与$M$的选择无关。
2. 它等于$[L : K]$当且仅当$L/K$是可分离的。
:::

::: proof
写出$L = K(\alpha_1, \dots, \alpha_n)$和$E_i = K(\alpha_1, \dots, \alpha_i)$，使$E_0 = K$和$E_n = L$成立。设$d_i = [E_i : E_{i-1}]$，并设$p_i$是$\alpha_i$在$E_{i-1}$上的最小多项式，次数为$d_i$。设$r_i$为$p_i$在分裂域中的互异根的个数。

固定一个 K-嵌入 $\sigma \colon E_{i-1} \to M$。多项式 $p_i$整除 $m_{\alpha_i}$在 $E_{i-1}[x]$中，所以 $p_i^\sigma$整除 $m_{\alpha_i}^\sigma = m_{\alpha_i}$，它在 $M$上分裂。因此 $p_i^\sigma$在 $M$上分裂。由于 $\sigma$是其像上的同构，$p_i^\sigma$有与 $p_i$相同数量的互异根，即 $r_i$个。由 @thm:splf-extension知，$\sigma$恰好以 $r_i$种方式扩展到 $E_i \to M$。

对$i$归纳可知，$E_i$嵌入$M$的K-嵌入个数为$r_1r_2\cdots r_i$。当$i = n$时，由塔律，个数为$r_1\cdots r_n \leq d_1\cdots d_n = [L : K]$。这些数$r_i$不依赖于$M$，这就证明了第1部分。

若$L/K$可分离，则每个$\alpha_i$在$K$上可分离，由@prop:sepn-tower知它在$E_{i-1}$上也可分离。于是对每个$i$都有$r_i = d_i$，个数为$[L : K]$。反之，设个数为$[L : K]$，并取$\alpha \in L$。个数与生成元的选取无关，所以可以取$\alpha_1 = \alpha$。由于对每个$i$都有$r_i \leq d_i$，且乘积相等，所以$r_1 = d_1$。因此$m_\alpha$有互异根，$\alpha$可分离。
:::

::: lean thm:sepn-embeddings
:::

::: definition def:sepn-separable-degree (分离次数)
设$L/K$有限。**可分次数**$[L : K]_s$是$L$到上述域$M$的K-嵌入的个数。
:::

::: lean def:sepn-separable-degree
:::

所以$[L : K]_s \leq [L : K]$，当且仅当$L/K$可分离时取等号。对于$\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$，两者都等于3。对于@ex:sepn-xp-t的扩张$K(\beta)/K$，其中$K = \mathbb{F}_p(t)$且$\beta^p = t$，$x^p - t$的唯一根是$\beta$。因此$[K(\beta) : K]_s = 1$，而$[K(\beta) : K] = p$。Mathlib 把嵌入数计为`Field.finSepDegree`。

## 塔

证明中逐步计数扩张，同样的计数方法适用于任何中间域。

::: corollary cor:sepn-separable-tower (分离次数相乘)
设$K \subseteq E \subseteq L$，其中$L/K$有限。

1. $[L : K]_s = [L : E]_s\,[E : K]_s$.
2. $L/K$可分离当且仅当$L/E$和$E/K$均可分离。
3. 若$L = K(\alpha_1, \dots, \alpha_n)$，且每个$\alpha_i$在$K$上可分离，则$L/K$可分离。
:::

::: proof
1. 先取$E$在$K$上的生成元，再取$L$在$E$上的生成元。在@thm:sepn-embeddings的证明中，前$r_i$个因子的乘积是$[E : K]_s$，其余因子的乘积是$[L : E]_s$。域$M$也适用于$L/E$，因为$m_{\alpha, E}$整除$m_{\alpha, K}$。

2. 一个方向是 @prop:sepn-tower。如果 $L/E$ 和 $E/K$ 可分离，那么由第1部分及 @thm:sepn-embeddings，得 $[L : K]_s = [L : E][E : K] = [L : K]$。所以 $L/K$ 是可分离的。

3. 在用这些生成元证明@thm:sepn-embeddings时，每个$\alpha_i$关于$E_{i-1}$是可分离的，由@prop:sepn-tower可知，$r_i = d_i$成立。计数为$[L : K]$，且$L/K$是可分离的。
:::

::: lean cor:sepn-separable-tower
:::

第3部分说明只需检查生成元。$\mathbb{Q}(\sqrt[3]{2}, \omega)$在$\mathbb{Q}$上可分离，因为$\sqrt[3]{2}$和$\omega$可分离；在特征为0时这本来就显然。可分离多项式的分裂域是可分离扩张，因为它由该多项式的根生成。

## 自同构

$L$关于$K$的自同构是$L$到$M$的K-嵌入，其像为$L$。因此嵌入的个数限制了群的大小。

::: proposition prop:sepn-aut-equality (当自同构达到上界时)
设$L/K$有限。则
$$ \lvert\operatorname{Aut}(L/K)\rvert \leq [L : K]_s \leq [L : K] , $$
且当且仅当$L/K$正规且可分离时，$\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$。
:::

::: proof
取如上$M$，$L \subseteq M$，例如取$L/K$的正规闭包。将$\operatorname{Aut}(L/K)$的每个元素接上包含映射$L \subseteq M$，都得到到$M$的K-嵌入。这就给出了这些不等式。

设$L/K$正规且可分离，并设$\sigma \colon L \to M$是K-嵌入。对$\alpha \in L$，$\sigma(\alpha)$是$m_\alpha$的根，而$L/K$正规，所以所有这些根都在$L$中。因此$\sigma(L) \subseteq L$。它们在$K$上的次数都是$[L : K]$，所以$\sigma(L) = L$，且$\sigma$是自同构。因此$\lvert\operatorname{Aut}(L/K)\rvert = [L : K]_s = [L : K]$。

设$\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$。则$[L : K]_s = [L : K]$，所以$L/K$可分离。另外，每个到$M$的K-嵌入都来自自同构，所以把$L$映到$L$上。设$\alpha \in L$，并设$\beta \in M$是$m_\alpha$的根。由@thm:splf-extension存在K-嵌入$K(\alpha) \to M$，满足$\alpha \mapsto \beta$。它可以延拓到$L$上，因为在@thm:sepn-embeddings的证明中每一步都有$r_i \geq 1$种延拓。它的像是$L$，所以$\beta \in L$。于是$m_\alpha$在$L$上分裂，$L/K$正规。
:::

::: lean prop:sepn-aut-equality
:::

对于分裂域，该命题加强了@thm:splf-aut-bound：任何可分离多项式的分裂域都取等号，而非正规扩张都不取等号。后面两种情形正是引言中那两种反常情形。$\mathbb{Q}(\sqrt[3]{2})$有三个嵌入、一个自同构，因为它可分离但不正规。$\mathbb{F}_p(t)$上的$K(\beta)$正规，因为它是$x^p - t$的分裂域。它有一个嵌入、一个自同构，因为它不可分离。第6章把正规且可分离的扩张称为伽罗瓦扩张。

::: check chk:sepn-embeddings
1. $\mathbb{Q}(\sqrt[4]{2})$到$\mathbb{C}$有多少个嵌入？$\mathbb{Q}(\sqrt[4]{2})$有多少个自同构？
2. 当$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$和$K = \mathbb{Q}$时，$[L : K]_s$是什么？
3. 设$K = \mathbb{F}_p(t)$，$L = K(\beta)$，满足$\beta^p = t$。$\operatorname{Aut}(L/K)$是平凡群吗？
:::
