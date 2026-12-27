---
title: 韦伊群
---

任何根系的反射生成一个群。我们证明该群是有限的，并对经典类型求出该群。

## 定义

::: definition def:wgrp-weyl-group (韦伊群)
设$\Phi$是$E$中的根系。它的**韦伊群**$W = W(\Phi)$是由反射$s_\alpha$（$\alpha \in \Phi$）生成的、作用于$E$的线性映射所组成的群。
:::

::: lean def:wgrp-weyl-group
:::

由于$s_\alpha^{-1} = s_\alpha$，$W$的元素是$s_{\beta_1}s_{\beta_2}\cdots s_{\beta_k}$与$\beta_1, \dots, \beta_k \in \Phi$的乘积。空乘积是$e$。对于半单李代数的根系，$W$称为该代数的韦伊群。

::: proposition prop:wgrp-finite (对根的作用) {lean="none: this library has only the first part, that W keeps the invariant forms and permutes the roots, not that W is finite and not the conjugation of reflections"}
设$w \in W$。

1. $w$保持内积，$w\Phi = \Phi$，并且对$v \in E$和$\alpha \in \Phi$有$\langle wv, w\alpha\rangle = \langle v, \alpha\rangle$。
2. 如果对所有$\alpha \in \Phi$都有$w\alpha = \alpha$，则$w = e$。所以$W$同构于$\Phi$上的一个置换群，因而有限。
3. 对每个$\alpha \in \Phi$，都有$ws_\alpha w^{-1} = s_{w\alpha}$。
:::

::: proof
1. 反射保持内积，并将$\Phi$映射到$\Phi$（由（R3）可知）。这两个性质传递到乘积中。数$\langle v, \alpha\rangle$由内积定义，因此$w$保持它。

2. 由（R1），根张成$E$。固定一个生成集的线性映射是恒等映射。所以从$W$到$\Phi$的置换群的同态是单射。集合$\Phi$有限，因此这个群也有限。

3. 对于$v \in E$我们有
$$ ws_\alpha w^{-1}(v) = w\bigl(w^{-1}v - \langle w^{-1}v, \alpha\rangle\alpha\bigr) = v - \langle v, w\alpha\rangle w\alpha = s_{w\alpha}(v) , $$ {#eq:wgrp-conjugate}
其中第一部分给出$\langle w^{-1}v, \alpha\rangle = \langle v, w\alpha\rangle$。
:::

第3部分说明，$w$把$\alpha$的镜面映到$w\alpha$的镜面。下面几乎每个证明都要用到这个公式。

## 正交分解

设$\Phi$是$\Phi_1$与$\Phi_2$的正交并，且具有$E = E_1 \oplus E_2$。对$\Phi_1$的一个根的反射保持$E_2$中每一个向量不变，并将$E_1$映射到自身；若交换两部分，则同样成立。因此，两部分的反射相互交换，且每个$w \in W$都是$w_1w_2$与$w_i$在由$\Phi_i$的反射生成的群中的乘积。因子$w_i$是$w$在$E_i$上的限制，并以恒等映射扩展。因此，$w$决定了$w_1$和$w_2$。
$$ W(\Phi) \cong W(\Phi_1) \times W(\Phi_2) . $$ {#eq:wgrp-product}
由@prop:rsys-decomposition可知，每个韦伊群都是不可约根系的韦伊群的直积。例如，$W(A_1) = \{e, -1\}$的阶为$2$，而$W(A_1 \times A_1)$的阶为$4$。

## 经典类型

我们采用@prop:rsys-classical的根系。说$\mathbb{R}^n$的一个带符号排列，是指满足$w\varepsilon_i = c_i\varepsilon_{\sigma(i)}$的线性映射，其中$\sigma$是一个排列，每个$c_i$是$1$或$-1$。若$c_i = -1$，则称$w$在$i$处有符号变化。

::: proposition prop:wgrp-classical (经典类型的韦伊群) {lean="none: Mathlib does not compute the Weyl groups of the classical types"}

1. $W(A_n)$同构于$S_{n+1}$。它由满足$w \in S_{n+1}$的映射$\varepsilon_i \mapsto \varepsilon_{w(i)}$构成，并限制在坐标和为$0$的向量上。其阶为$(n + 1)!$。
2. $W(B_n) = W(C_n)$是$\mathbb{R}^n$的所有带符号排列构成的群。其阶为$2^nn!$。
3. 当$n \geq 2$时，$W(D_n)$是符号变化次数为偶数的带符号排列构成的群。其阶为$2^{n-1}n!$。
:::

::: proof
1. 由@eq:wgrp-swap可知，$\varepsilon_i - \varepsilon_j$中的反射会交换坐标$i$与$j$。因此，$W(A_n)$由这些对换生成，而由@prop:alt-transpositions-generate可知，这些对换生成了$n + 1$个坐标的全部排列。若一个排列$w$固定$\varepsilon_i - \varepsilon_j$，则$w(i) = i$成立。因此，两个不同的排列给出不同的$E$的映射。

2. 向量$\varepsilon_i$和$2\varepsilon_i$具有相同的镜像，向量$B_n$和$C_n$的其他根也相同。因此，两个群具有相同的生成元。在$\varepsilon_i$上的反射会改变$v_i$的符号。在$\varepsilon_i - \varepsilon_j$上的反射会交换$v_i$和$v_j$。在$\varepsilon_i + \varepsilon_j$上的反射将$v$映射到$v - (v_i + v_j)(\varepsilon_i + \varepsilon_j)$，因此它把$-v_j$置于位置$i$，并将$-v_i$置于位置$j$。所有这些映射都是带符号的排列。反之，一个带符号的排列是坐标上的排列后接符号变化，而这两者都是根的反射的乘积。带符号排列的总数为$2^nn!$（@prop:sdp-hyperoctahedral-order）。

3. 这是@exr:wgrp-dn。反射在$\varepsilon_i - \varepsilon_j$和$\varepsilon_i + \varepsilon_j$的乘积会改变$v_i$和$v_j$的符号，除此之外没有任何变化。
:::

A3 在第二部分中将该群称为超正交群，并用$B_n$表示它。在本卷中，$B_n$表示根系。

::: example ex:wgrp-small-orders (小订单)
$W(A_3)$有$4! = 24$个元素，$W(B_3)$有$2^3 \cdot 3! = 48$个，$W(D_4)$有$2^3 \cdot 4! = 192$个。群$W(D_3)$有$2^2 \cdot 3! = 24$个元素，这是必然的：$A_3$与$D_3$同构（@exr:rsys-a3-d3），而根系的同构把反射对应到反射。
:::

::: check chk:wgrp-definition
1. 设$w \in W(A_3)$是满足$w(1) = 2$、$w(2) = 3$、$w(3) = 4$、$w(4) = 1$的$4$-循环，并设$\alpha = \varepsilon_1 - \varepsilon_2$。求$w\alpha$，并用对换验证@prop:wgrp-finite的第3部分。
2. 当$A_2$与$B_2$作正交并时，$W(\Phi)$有多大？
3. $-1$是否在$W(D_3)$中？是否在$W(D_4)$中？
:::
