---
title: 凝结
---

取一个大的舞台 $L_\delta$，选出其中可数多个元素，使得所选部分 $X$满足相同的句子。集合 $X$充满空隙。它包含 $\omega_1$，却遗漏了大多数可数序数。现在填补这些空隙。我们会得到什么？

对于$V_\delta$或$H(\theta)$的子模型，答案是“某个可数的传递集”（@prop:absm-submodels）。我们能知道其中哪些句子为真，但不知道它具体是哪一个。对于$\mathbf{L}$，答案要好得多。结果是$L_\beta$，其中$\beta$为某个序数。每个高度只有一个构造世界。

## 引理

回顾在扩张性成立的集合 $X$ 上的坍缩（@lem:absm-collapse）。它是从 $(X, \in)$ 到一个传递集的同构 $\pi$，并由
$$ \pi(x) = \{\pi(y) : y \in x \cap X\} . $$ {#eq:gchl-collapse}

::: theorem thm:gchl-condensation (凝结引理)
ZF 证明了以下内容。设 $\delta$ 为一个序数，使得 $\sigma$ 在 $L_\delta$ 中成立，且设 $(X, \in) \preccurlyeq (L_\delta, \in)$。设 $\pi : X \to M$ 为 $X$ 的坍缩。则：

1. $M = L_\beta$ 为一个极限序数 $\beta \le \delta$，且 $\beta$ 是 $X \cap \delta$ 的序型；
2. 如果$T \subseteq X$是一个传递集，则$\pi(x) = x$对每个$x \in T$成立；
3. 对于$x, y \in X$，我们有$x <_{\mathbf{L}} y$当且仅当$\pi(x) <_{\mathbf{L}} \pi(y)$。
:::

我们称这个定理为**凝缩引理**。@fig:gchl-condensation展示了它。

::: figure fig:gchl-condensation {fig=f9-gchl-condensation width=0.95}
凝结引理。左侧是一个带有空隙的子模型$X$ of $L_\delta$。低部$T$是传递的且没有空隙。坍缩$\pi$闭合了空隙。结果是一个阶段$L_\beta$，具有$\beta \le \delta$，而$T$保持原位。
:::

::: proof
阶段$L_\delta$是传递的，因此在其中扩展性成立，也在$X$中成立。坍缩存在。其像$M$是一个传递集，且$\pi$是从$(X, \in)$到$(M, \in)$的同构。

*第一部分.* 句子$\sigma$在$L_\delta$中为真。由于$X$是初等子模型，它在$X$中也为真。同构结构满足相同的句子（@thm:fol-isomorphism-invariance），所以$\sigma$在$M$中为真。由@thm:cstr-recognition可知，对极限序数$\beta = M \cap \mathbf{Ord}$有$M = L_\beta$。

公式“$x$是序数”是$\Delta_0$。设$x \in X$。则$x$是序数，当且仅当该公式对$x$在$L_\delta$中成立，也当且仅当它对$x$在$X$中成立。这当且仅当它对$\pi(x)$在$M$中成立，也当且仅当$\pi(x)$是序数。所以$\pi$将$X \cap \delta$满射到$\beta$上，并保持顺序。这说明$\beta$是$X \cap \delta$的序型。逆映射$j : \beta \to \delta$是递增的。假设$\delta < \beta$。则$j$将$\beta$映入$\delta \subseteq \beta$，所以由@lem:wo-increasing得$j(\delta) \ge \delta$。但$j$的所有值都小于$\delta$。所以$\beta \le \delta$。

*第二部分.* 这是@lem:absm-collapse的第二部分。

*第三部分。* 句子$\sigma$在$L_\delta$和$L_\beta$中为真。所以@prop:gchl-order-absolute的公式$\vartheta$在两者中都定义了序$<_{\mathbf{L}}$。若$x, y \in X$，则$\vartheta(x, y)$在$L_\delta$中为真，当且仅当它在$X$中为真；而这当且仅当$\vartheta(\pi(x), \pi(y))$在$L_\beta$中为真。
:::

看证明中使用了$X \preccurlyeq L_\delta$的哪些性质。它需要$X$和$L_\delta$在四个公式上一致：外延性、$\sigma$、“$x$是序数”和$\vartheta$。我们使用全初等子模型，因为洛文海姆-斯科伦定理不用额外代价就能给出它们。

集合$X$本身通常不是传递的，也不是一个阶段。只有它的坍缩才是。集合$\pi$会移动集合$X$中的许多元素。如果$x$位于是$X$子集的传递集合中，则它会保持元素$x$不动。仅仅$x$在$X$中是不够的。

::: remark rem:gchl-condensation-all
结论$M = L_\beta$对每个极限序数$\delta$都成立，无论有没有$\sigma$［@devlin1984］。为此，人们写出一个在所有极限阶段都成立的句子，它的公理比$\sigma$的公理弱得多。我们不需要这一点。每个序数之上都有一个$\delta$，其中$\sigma$在$L_\delta$中，而且我们总能选取这样的$\delta$。
:::

## ω₁ 会怎样

::: example ex:gchl-collapse-omega-two ($L_{\omega_2}$的一个可数子模型)
假设 $\mathbf{V} = \mathbf{L}$。基数 $\omega_2$是正则的，所以在 $L_{\omega_2}$（@prop:cstr-l-kappa）中，$\sigma$成立。设 $X \preccurlyeq L_{\omega_2}$是可数的。

*数。* 根据塔斯基-瓦夫特判别法（@thm:lsk-tarski-vaught），凡是在$L_{\omega_2}$中从$X$的元素可定义的$L_{\omega_2}$的元素，都属于$X$。所以$\omega \subseteq X$和$\omega \in X$成立。

*可数序数。* 设$\gamma \in X$是可数序数，$\gamma > 0$。存在从$\omega$到$\gamma$上的函数$f$。它属于$H(\omega_1)$，且由@exr:cstr-h-omega-one得$H(\omega_1) = L_{\omega_1}$。所以$L_{\omega_2}$满足“存在从$\omega$到$\gamma$上的函数”。于是某个这样的$f$属于$X$，并且所有值$f(n)$都在$X$中。所以$\gamma \subseteq X$。

这说明$X \cap \omega_1$是传递的。所以它是序数$\alpha$。它是可数的，因为$X$是可数的；它也是极限序数，因为$\gamma \in X$给出$\gamma + 1 \in X$。

*序数$\omega_1$。* 不存在从$\omega$到$\omega_1$的满射，而对于更小的序数$\gamma > 0$，存在一个在$L_{\omega_2}$中的函数。因此，$\omega_1$可以在$L_{\omega_2}$中定义，且$\omega_1 \in X$。

*坍缩。* 由@thm:gchl-condensation，坍缩是$\pi : X \to L_\beta$，且$\beta$是可数极限序数。序数$\alpha$是$X$的传递子集，所以对$\gamma < \alpha$有$\pi(\gamma) = \gamma$。现在@eq:gchl-collapse给出
$$ \pi(\omega_1) = \{\pi(\gamma) : \gamma \in X \cap \omega_1\} = \{\gamma : \gamma < \alpha\} = \alpha . $$
在$L_\beta$中，序数$\alpha$是第一个不可数序数。从外部看，它是可数的。

*$\omega_1$的子集。* 设$A \in X$且$A \subseteq \omega_1$。同样地
$$ \pi(A) = \{\pi(\gamma) : \gamma \in A \cap X\} = A \cap \alpha . $$ {#eq:gchl-restrict}
坍塌使$A$在$\alpha$处被截断。对于一个实数$x \in X$，没有任何东西被截断：$\pi(x) = x$，因为$x \subseteq \omega \subseteq X$。
:::

例子中的最后两行会被反复使用。*有界的集合保持不变，而$\omega_1$的子集在$\alpha$处被截断。* 第一句话在下一节给出GCH。第二句话在@sec:gchl-diamond中给出Jensen原理。

::: pitfall
序数$\beta$可能远大于$\alpha$。在例子中，$\alpha$是$\omega_1$的$L_\beta$，且有许多$L_\beta$的序数位于其上方，例如$\alpha + \alpha$。两个字母的作用不同：$\alpha$是$X$开始出现空缺的位置，而$\beta$是小世界的高度。
:::

::: check chk:gchl-condensation
1. 设$X \preccurlyeq L_{\omega_2}$可数，并假设$\mathbf{V} = \mathbf{L}$。那么$\pi(\omega_1 + 5)$是什么？$\pi(\omega_1 \cdot 2)$是什么？
2. $\{\omega_1\} \subseteq X$是$X$的传递子集吗？@thm:gchl-condensation的第二部分关于$\omega_1$说了什么？
3. 若$\mathbf{V} = \mathbf{L}$，那么哪个集合是可数的$X \preccurlyeq L_{\omega_1}$的坍缩？
4. 设$X \preccurlyeq V_{\omega + \omega}$是可数的。能否说它的坍缩是某个$V_\beta$？
:::
