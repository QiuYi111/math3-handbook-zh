---
title: L 是一个模型
---

幂集公理在$\mathbf{L}$中成立吗？在$\omega$中出现了一个新的子集，在$L_{\omega + 1}$中又出现了一个，在$L_{\omega + 2}$中又出现了一个，我们不知道这个过程何时结束。但我们并不需要知道这一点。$\omega$的子集若在$\mathbf{L}$中，则这些子集在$\mathbf{V}$中构成一个集合。每个子集都有一个初始阶段，通过替换操作，这些初始阶段的上确界是$\gamma$。因此$L_\gamma$包含了所有这些子集，而$L_\gamma$是$\mathbf{L}$的一个元素。本节中大多数证明的模式是：我们找到一个阶段，它包含了我们所需的一切。

分离公理还需要另一个想法。设 $A \in \mathbf{L}$，并设 $\varphi(x)$ 是一个公式。$\{x \in A : \varphi^{\mathbf{L}}(x)\}$ 在 $\mathbf{L}$ 中吗？$\varphi^{\mathbf{L}}$ 的量词覆盖整个 $\mathbf{L}$，而新阶段只得到在上一阶段上可定义的子集。所以我们想要一个阶段 $L_\beta$，使得 $\varphi$ 在其中与在 $\mathbf{L}$ 中有相同的真值。

## L 各阶段的反射

F3 证明了这对阶段$V_\alpha$成立（@thm:cum-reflection）。证明只用了两点：阶段不断增长；极限阶段是先前各阶段的并。我们对$L_\alpha$重复这个证明，也用正则基数替换$\mathbf{Ord}$再做一次，因为第2.6节需要这种情况。对于类$\mathbf{Ord}$本身，我们写出$L_{\mathbf{Ord}} = \mathbf{L}$。

::: lemma lem:cstr-reflection (L 各阶段的反射)
设$\theta$为$\mathbf{Ord}$或一个正则不可数基数，设$\varphi_1, \dots, \varphi_k$为公式。对每个$\alpha < \theta$，存在一个极限序数$\beta$，满足$\alpha < \beta < \theta$，使得对每个$i$及所有$\bar{a} \in L_\beta$，
$$ \varphi_i^{L_\beta}(\bar{a}) \iff \varphi_i^{L_\theta}(\bar{a}) . $$ {#eq:cstr-reflection}
:::

在$\theta = \mathbf{Ord}$时，这是 ZF 的一个定理模式：每一组公式对应一个定理。

::: proof
我们只用$\neg$、$\wedge$和$\exists$写公式，并把它们的所有子公式也加入列表。对于列表中的每个公式$\exists y\, \psi(y, \bar{x})$和每个$\bar{a} \in L_\theta$，令$w_\psi(\bar{a})$为使某个$b \in L_\gamma$满足$\psi^{L_\theta}(b, \bar{a})$的最小$\gamma < \theta$。若不存在这样的$b$，则令$w_\psi(\bar{a}) = 0$。

设$\beta < \theta$。$L_\beta$中所有有限序列构成一个集合，所以由替换公理，对列表中每个$\psi$，满足$\bar{a} \in L_\beta$的值$w_\psi(\bar{a})$有一个上确界$h(\beta)$。我们需要$h(\beta) < \theta$。当$\theta = \mathbf{Ord}$时这一点显然成立。当$\theta$是基数时，由@prop:cstr-levels的第4部分可得$|L_\beta| < \theta$，且$L_\beta$中有限序列的集合大小也小于$\theta$。由于$\theta$是正则的，上确界小于$\theta$。

设 $\beta_0 = \alpha + 1$，且设 $\beta_{n+1}$为 $\beta_n + 1$与 $h(\beta_n)$中的较大者。设 $\beta = \sup_n \beta_n$。这是一个极限序数，且 $\beta < \theta$，因为 $\theta$是正则的不可数序数或为 $\mathbf{Ord}$。由构造可知，若 $\bar{a} \in L_\beta$且某个 $b \in L_\theta$具有 $\psi^{L_\theta}(b, \bar{a})$，则存在某个 $b \in L_\beta$也具有它。事实上，有限多个 $\bar{a}$位于一个 $L_{\beta_n}$中，然后可在 $L_{\beta_{n+1}}$中找到 $b$。

现在我们对公式作归纳，证明@eq:cstr-reflection。原子公式情形显然成立；$\neg$和$\wedge$的情形也顺利通过。对于$\exists y\, \psi$且$\bar{a} \in L_\beta$的情形：若它在$L_\beta$中为真，则见证$b \in L_\beta$满足$\psi^{L_\beta}(b, \bar{a})$，由归纳假设得$\psi^{L_\theta}(b, \bar{a})$。若它在$L_\theta$中为真，则$L_\beta$中有一个见证，我们在反方向使用归纳假设。
:::

@fig:cstr-reflection展示了证明的步骤。

::: figure fig:cstr-reflection {fig=f9-cstr-reflection width=0.85}
反射公式$\exists y\, \psi(y, a)$的阶段$L_\beta$。对每个在$\mathbf{L}$中有见证的$a \in L_{\beta_n}$，在$L_{\beta_{n+1}}$中也有一个。这些阶段的并$L_\beta$中，每个元素只要在某处有见证，并集里就有它的一个见证。
:::

这里没有做任何选择：我们取的是有见证的最小序数，从未取过某个见证。

## 公理

::: theorem thm:cstr-zf (L 是 ZF 的一个模型)
设$\varphi$是ZF的一个公理。则ZF能证明$\varphi^{\mathbf{L}}$。
:::

这是一个模式，每个公理对应一个定理。由于$\mathbf{L}$是传递的且包含所有序数，它说明$\mathbf{L}$是一个内模型。

::: proof
$\mathbf{L}$是传递的且非空，因此@prop:absm-axiom-tests告诉我们需要证明什么。

*外延性和基础公理*在每个传递类中都成立。

*配对。* 设$a, b \in \mathbf{L}$。随着阶段增长，两者会出现在同一个$L_\alpha$中。于是由@prop:cstr-def-basic的第3部分得$\{a, b\} \in \operatorname{Def}(L_\alpha) = L_{\alpha + 1}$。

*并集。* 设 $A \in L_\alpha$。$A$的元素的元素在 $L_\alpha$中，因为 $L_\alpha$是传递的。所以
$$ \bigcup A = \{x \in L_\alpha : (L_\alpha, \in) \models \exists y\ (y \in A \wedge x \in y)\} \in L_{\alpha + 1} . $$

无穷。 $\omega \in L_{\omega + 1}$

*分离.* 设$A, \bar{p} \in \mathbf{L}$，且设$\varphi(x, \bar{z})$为一个公式。取$\alpha$与$A, \bar{p} \in L_\alpha$。由@lem:cstr-reflection可知，存在$\beta > \alpha$，使得对每个$x \in L_\beta$，$\varphi^{L_\beta}(x, \bar{p})$与$\varphi^{\mathbf{L}}(x, \bar{p})$等价。我们有$A \subseteq L_\beta$。所以由@lem:absm-two-readings
$$ \{x \in A : \varphi^{\mathbf{L}}(x, \bar{p})\} = \{x \in L_\beta : (L_\beta, \in) \models x \in A \wedge \varphi(x, \bar{p})\} \in L_{\beta + 1} . $$

*幂集。* 设 $A \in \mathbf{L}$。在 $\mathbf{V}$ 中，集合 $\mathcal{P}(A) \cap \mathbf{L}$ 存在。对其中每一个 $x$，令 $s(x)$ 为满足 $x \in L_\gamma$ 的最小 $\gamma$。在 $\mathbf{V}$ 中通过替换，存在一个序数 $\gamma$，使得对所有这些 $x$ 都有 $s(x) \le \gamma$。因此 $\mathcal{P}(A) \cap \mathbf{L} \subseteq L_\gamma$，且 $L_\gamma \in \mathbf{L}$。

*替换。* 设$A, \bar{p} \in \mathbf{L}$，并假设对每个$x \in A$，恰有一个$y \in \mathbf{L}$满足$\psi^{\mathbf{L}}(x, y, \bar{p})$。由$\mathbf{V}$中的替换公理，存在$\gamma$，使所有这些$y$都在$L_\gamma$中，且$L_\gamma \in \mathbf{L}$。
:::

::: remark rem:cstr-power-set (幂集公理用在哪里)
$\mathbf{V}$中的幂集公理仅用于$\mathbf{L}$中的幂集公理。选择公理从未被使用。因此，ZF中去掉幂集公理可以证明$\mathbf{L}$满足去掉幂集公理的ZF公理。
:::

::: example ex:cstr-separation (为何一个阶段不够)
设$\varphi(x)$表示“$x$是一个自然数集合，且某个序数$\alpha$满足$x \in L_\alpha$和$x \notin L_{\omega + 1}$”。当$x = \mathrm{Tr}$时，这在$\mathbf{L}$中为真。要看出这一点，我们需要一个高于$\omega + 1$的序数，以及从开头到该序数的各阶段组成的序列。因此，像$L_{\omega + 2}$这样包含$\mathrm{Tr}$的阶段看不到$\varphi(\mathrm{Tr})$为真：它里面没有高于$\omega + 1$的序数。引理中的阶段$L_\beta$远在公式所提到的集合之上，因此能回答这个问题。
:::

这个证明中，“反射”一词被用于两件不同的事，其中一件是不可用的。引理对每个公式各给出一个反射该公式的阶段，并不给出一个同时反射所有公式的阶段。那样的阶段会是 ZF 的一个模型，而 ZF 若是一致的，就证明不了这样的阶段存在（@thm:inc-second）。

::: check chk:cstr-zf
1. 设 $a, b \in L_\alpha$。找出包含有序对 $(a, b)$ 的阶段。
2. 在幂集的情况下，为什么$\mathcal{P}(A) \cap \mathbf{L}$是一个集合？它等于$\mathcal{P}(A)$吗？
3. 在证明@lem:cstr-reflection时，为何要取无穷多步$\beta_0 < \beta_1 < \dots$，而不是一步？
4. 在$L_{\omega + \omega}$中，哪些 ZF 公理成立？试着考察配对、并集、无穷和幂集。
:::
