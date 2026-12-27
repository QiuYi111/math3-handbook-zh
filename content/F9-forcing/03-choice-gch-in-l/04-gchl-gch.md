---
title: 广义连续统假设
---

现在我们可以回答@sec:gchl-opening的问题。据我们所知，一个实数$x$可能出现在不可数阶段。我们在可数子模型中捕捉到它，坍缩将其带至可数阶段。

## 基数的子集出现在早期。

::: lemma lem:gchl-subsets ($\kappa$的子集出现在$\kappa^+$之前)
假设$\mathbf{V} = \mathbf{L}$。设$\kappa$是无限基数，且$A \subseteq \kappa$。则$A \in L_{\kappa^+}$。
:::

::: proof
由$\mathbf{V} = \mathbf{L}$可知，集合$A$在某个阶段存在。根据@prop:cstr-l-kappa的第一部分，存在一个极限序数$\delta > \kappa$，使得$A \in L_\delta$成立，且$\sigma$在$L_\delta$中为真。

*大小为$\kappa$的子模型。* 集合$\kappa \cup \{A\}$是$L_\delta$的子集，大小为$\kappa$。选择公理成立（@thm:gchl-choice）。所以我们可以使用洛文海姆-斯科伦下行定理的一般形式（@rem:lsk-downward-general）。它给出一个集合$X$，满足
$$ \kappa \cup \{A\} \subseteq X, \qquad (X, \in) \preccurlyeq (L_\delta, \in), \qquad |X| = \kappa . $$

*坍缩。* 由@thm:gchl-condensation，坍缩是某个极限序数$\beta$上的同构$\pi : X \to L_\beta$。集合$\kappa$是$X$的传递子集。所以对每个$\gamma < \kappa$都有$\pi(\gamma) = \gamma$。由于$A \subseteq \kappa \subseteq X$，我们得到
$$ \pi(A) = \{\pi(\gamma) : \gamma \in A \cap X\} = \{\gamma : \gamma \in A\} = A . $$
所以$A \in L_\beta$。

*高度。* 映射$\pi$是双射，所以$|L_\beta| = |X| = \kappa$。序数$\beta$是无限序数，所以由@prop:cstr-levels得$|\beta| = |L_\beta| = \kappa$。因此$\beta < \kappa^+$，并且$A \in L_\beta \subseteq L_{\kappa^+}$。
:::

@fig:gchl-real展示了情况$\kappa = \omega$，其中用实数代替了$A$。

::: figure fig:gchl-real {fig=f9-gchl-real width=0.95}
我们在一个大的阶段$L_\delta$中找到实数$x$。一个可数子模型$X$包含所有自然数和$x$。坍缩将$X$映到可数阶段$L_\beta$上，且不移动$x$。所以$x$在$L_\beta$中，它其实一直就在那里，早于$\omega_1$就已在。
:::

证明并没有说$A$在大阶段上的定义是错的或没有用。它说的是，在小阶段上还有另一个定义。第一个定义的参数$p$映到别的集合$\pi(p)$，小阶段关于$\pi(p)$所说的，正是大阶段关于$p$所说的。

::: theorem thm:gchl-gch (哥德尔：GCH在L中成立)
假设 $\mathbf{V} = \mathbf{L}$。则对每个无限基数 $\kappa$，都有 $2^\kappa = \kappa^+$。
:::

::: proof
由@lem:gchl-subsets得$\mathcal{P}(\kappa) \subseteq L_{\kappa^+}$。$L_{\kappa^+}$的大小是$\kappa^+$（@prop:cstr-levels）。所以$2^\kappa = |\mathcal{P}(\kappa)| \le \kappa^+$。由康托尔定理，$2^\kappa > \kappa$，所以$2^\kappa \ge \kappa^+$。
:::

这两句话都是ZF加上公理$\mathbf{V} = \mathbf{L}$的定理。选择公理不是额外假设，因为@thm:gchl-choice证明了它。

## 这个问题的答案

设 $\kappa = \omega$。在 $\mathbf{V} = \mathbf{L}$下，每个实数都出现在 $L_{\omega_1}$中，因此每个实数都在可数阶段出现。没有新的实数在 $\omega_1$或之后出现，且 $\mathfrak{c} = \aleph_1$。这是 @sec:gchl-opening中的情况1。

每个可数阶段都漏掉某个实数，而这个实数会在更晚的可数阶段出现。所以，使$L_{\alpha + 1}$包含新实数的可数$\alpha$在$\omega_1$中无界。新实数并不是每一步都出现。取$\alpha$和$L_\beta$如@ex:gchl-collapse-omega-two中那样。在$L_{\omega_2}$中，每个实数都在$L_{\omega_1}$中。所以在$L_\beta$中，每个实数都在$L_\alpha$中；在阶段$\alpha$和$\beta$之间没有新实数出现。实数分批出现，而$\omega_1$之下没有最后一批。

::: example ex:gchl-powers (所有幂都已知)
假设 $\mathbf{V} = \mathbf{L}$。实数的个数为 $\aleph_1$，$\omega_1$的子集个数为 $\aleph_2$，$\omega_\omega$的子集个数为 $\aleph_{\omega + 1}$。广义连续统假设还计算其他底数的幂（@prop:cof-gch-powers）：从 $\omega$到 $\omega_1$的函数有 $\aleph_1^{\aleph_0} = \aleph_1$个，从 $\omega$到 $\omega_\omega$的函数有 $\aleph_\omega^{\aleph_0} = \aleph_{\omega + 1}$个。基数算术中没有任何问题悬而未决。

实数集合是$2^{\aleph_1} = \aleph_2$。它们在哪个阶段出现？设$S \subseteq \mathcal{P}(\omega)$。由@lem:gchl-subsets，得$\mathcal{P}(\omega) \subseteq L_{\omega_1}$。所以$S$是$L_{\omega_1}$的子集，且这是一个大小为$\aleph_1$的传递集。该引理的证明中，用$L_{\omega_1}$代替$\kappa$。由此得到$S \in L_{\omega_2}$。
:::

例中的论证具有普遍性。若$T$是大小为$\kappa$且满足$A \subseteq T$的传递集，则在$\mathbf{V} = \mathbf{L}$条件下，$T$和$A$均属于$L_{\kappa^+}$。因此，$L_{\kappa^+}$恰好包含那些传递闭包至多有$\kappa$个元素且$H(\kappa^+) = L_{\kappa^+}$的集合。

*如果 $\mathbf{V} \ne \mathbf{L}$呢？* 这个定理则涉及内模型。在 $\mathbf{L}$中，句子 AC 和 GCH 成立，且 $\mathbf{L}$拥有自己的基数。$\mathbf{L}$中的所有实数都包含在 $L_\gamma$中，对于 $\gamma = \omega_1^{\mathbf{L}}$而言，这个序数可能是可数的（@ex:cstr-cardinals）。在 $\mathbf{V}$中可能存在更多的实数，而该定理对其数量一无所言。

::: pitfall
该证明对 $B$ 作为 $\omega_1$ 的一个子集以及可数子模型不成立。这里 $\pi(B) = B \cap \alpha$ 由 @eq:gchl-restrict 给出，若 $B$ 在 $\omega_1$ 中无界，则这是一个新的集合。为了将 $\kappa$ 的一个子集保留在其位置上，我们需要 $\kappa \subseteq X$，因此 $X$ 至少有 $\kappa$ 个元素。这就是为什么界限是 $\kappa^+$ 而不是更小的原因。
:::

::: check chk:gchl-gch
1. 证明@lem:gchl-subsets时，为什么需要$\kappa$是基数，而不能是像$\omega + \omega$这样的序数？
2. 在证明中我们取$A \in X$。如果$\kappa \subseteq X$但$A \notin X$，哪里会出问题？
3. 假设 $\mathbf{V} = \mathbf{L}$。我们在哪个阶段找到从 $\omega$ 到 $\omega$ 的所有函数？
4. 为什么证明中的$\delta$一般不是基数？
:::
