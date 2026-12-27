---
title: 一个集合如何知道它是一个阶段
---

假设给定一个可数的传递集$M$，我们想知道它是否是某个阶段$L_\delta$。从外部我们可以将它与每一个阶段进行比较。是否存在一种测试，$M$能够自行完成，仅通过观察其自身的元素？在正确集合中为真、在所有其他传递集中为假的句子，就是这样的测试。

第三章需要它。我们在一个大的阶段中取一个小的子模型，并将其压缩。结果是一个传递集，我们只知道其中哪些句子为真。由此我们必须推断，它又是一个阶段$L_\delta$，带有一个小的$\delta$。

## 句子 σ

由@prop:cstr-l-absolute可知，ZF 中不含幂集公理的有限多个公理$\Lambda_L$足以使函数$\alpha \mapsto L_\alpha$在传递类中正确。我们固定下面这个句子：
$$ \sigma = \text{(the conjunction of a finite list } \Lambda_\sigma) \wedge (\mathbf{V} = \mathbf{L}) . $$ {#eq:cstr-sigma}
列表$\Lambda_\sigma$包含$\Lambda_L$、无穷公理、给出集合$\omega$的分离公理，以及证明不存在最大序数的有限多个公理。为此，它们必须对每个$\alpha$给出序数$\alpha \cup \{\alpha\}$。我们还把第3.2节中$\mathbf{L}$的递归次序所需要的有限多个公理放入$\Lambda_\sigma$。这些都是 ZF 公理，且都不是幂集公理。若列表中加入更多这样的公理，本节的证明仍然成立。

本卷其余部分均使用相同的$\sigma$。我们无需将其写出。我们只需要它所说明的三点：阶段的计算是正确的，不存在最大的序数，且每个集合都处于某个阶段。

::: theorem thm:cstr-recognition (阶段的识别)
1. 句子$\sigma$在$\mathbf{L}$中为真。它是ZF中不含幂集公理的有限多个公理与$\mathbf{V} = \mathbf{L}$的合取。
2. 若$M$是传递集，且$\sigma$在$M$中成立，则对序数$\delta = M \cap \mathbf{Ord}$有$M = L_\delta$，且$\delta$是极限序数，具有$\delta > \omega$。
:::

::: proof
*第1部分。* $\Lambda_\sigma$中的公理在$\mathbf{L}$中为真（由@thm:cstr-zf），且$\mathbf{V} = \mathbf{L}$在$\mathbf{L}$中为真（由@thm:cstr-minimal）。

*第二部分。* 由于$M$是传递的，$M$中的序数构成序数的一个初始段，因此$\delta = M \cap \mathbf{Ord}$是一个序数。在$M$中，无穷公理和我们的分离公理成立，所以$\omega \in M$如@prop:absm-axiom-tests第7部分所述。因此$\delta > \omega$成立。如果$\alpha \in M$，则$M$包含$M$所称的$\alpha \cup \{\alpha\}$。这一概念是绝对的，因此$\alpha + 1 \in M$成立。所以$\delta$是一个极限序数。

*$L_\delta \subseteq M$.* 设 $\alpha < \delta$。则 $\alpha \in M$，且 $L_\alpha \in M$由 @prop:cstr-l-absolute得出。由于 $M$是传递的，故 $L_\alpha \subseteq M$。对所有 $\alpha < \delta$取并集得 $L_\delta$。

*$M \subseteq L_\delta$.* 设 $x \in M$。句子 $\mathbf{V} = \mathbf{L}$在 $M$中为真。因此存在一个序数 $\alpha \in M$，使得“$x \in L_\alpha$”在 $M$中为真。由于 $L_\alpha^M = L_\alpha$，这得出 $x \in L_\alpha$，以及 $\alpha < \delta$。
:::

@fig:cstr-recognition展示了证明中的两个包含关系。

::: figure fig:cstr-recognition {fig=f9-cstr-recognition width=0.95}
一个满足 $\sigma$ 的传递集 $M$，以及具有相同序数的阶段 $L_\delta$。对于 $\alpha < \delta$，集合 $L_\alpha$ 在 $M$ 中，因此 $L_\delta \subseteq M$。每个 $x \in M$ 都在某个满足 $\alpha \in M$ 的 $L_\alpha$ 中，因此 $M \subseteq L_\delta$。
:::

这个定理是关于传递集的。阶段 $L_\delta$ 中有许多同构副本，在这些副本中 $\sigma$ 也成立，而其他副本都不是传递的。这并无损失，因为坍缩会使得一个良基础的副本变为传递的。

第2部分并未说明 $\sigma$ 在每个具有极限 $\delta$ 的 $L_\delta$ 中成立。它在 $L_\omega$ 中为假，其中无穷大为假。在哪个 $\delta$ 中它成立？

::: proposition prop:cstr-l-kappa (σ 成立的阶段)
1. 对每个序数$\alpha$，都存在一个极限序数$\delta > \alpha$，使得$\sigma$在$L_\delta$中成立。
2. 设$\kappa$是一个正则不可数基数。那么在$L_\kappa$中，ZF公理系中去掉幂集公理的所有公理均成立，且$\mathbf{V} = \mathbf{L}$也成立。因此$\sigma$在$L_\kappa$中成立。
:::

::: proof
*第一部分。* 我们用 @lem:cstr-reflection 表示 $\theta = \mathbf{Ord}$，并使用公式 $\sigma$。它给出一个极限 $\delta > \alpha$，使得 $\sigma^{L_\delta}$ 等价于 $\sigma^{\mathbf{L}}$，且 $\sigma^{\mathbf{L}}$ 成立。

*第二部分。* $L_\kappa$是传递的，且$\kappa$是一个大于$\omega$的极限序数。扩张性、基础性、配对、并集和无穷性如@thm:cstr-zf中所示，在小于$\kappa$的序数范围内得到证明。分离公理的证明需要一个$\beta < \kappa$，使得$L_\beta$能反射给定的$L_\kappa$中的公式。这在@lem:cstr-reflection中对$\theta = \kappa$成立。

替换令 $A, \bar{p} \in L_\kappa$，并假设对每个 $x \in A$，存在唯一的 $y \in L_\kappa$ 满足 $\psi^{L_\kappa}(x, y, \bar{p})$。令 $s(x) < \kappa$ 为最小的 $\gamma$ 满足 $y \in L_\gamma$。我们有 $A \subseteq L_\alpha$ 对某个 $\alpha < \kappa$ 成立，因此 $|A| \le |L_\alpha| < \kappa$。由于 $\kappa$ 是正则的，序数 $s(x)$ 有一个上界 $\gamma < \kappa$。所以集合 $L_\gamma \in L_\kappa$ 包含所有值 $y$。

现在我们知道，ZF公理体系去掉幂集公理后，在$L_\kappa$中成立。因此@prop:cstr-l-absolute可以用于$M = L_\kappa$。每个$x \in L_\kappa$都存在于某个$L_\alpha$中并包含$\alpha < \kappa$，且“$x \in L_\alpha$”在$L_\kappa$中成立。这是$\mathbf{V} = \mathbf{L}$在$L_\kappa$中的情形。
:::

第2部分的证明在ZF公理系统中成立。在没有选择公理的情况下，我们可能不知道是否存在正则不可数基数，但第1部分始终能给出每个给定序数之上的阶段。

::: example ex:cstr-omega-one (舞台 $L_{\omega_1}$)
在ZFC中，基数$\omega_1$是正则的。因此$\sigma$在$L_{\omega_1}$中成立，且在那里幂集公理可能为假。若$\mathbf{V} = \mathbf{L}$，则它为假：每个可构造的$\omega$的子集都在$\omega_1$之前出现，如@exr:cstr-h-omega-one所示，而这样的子集有不可数多个。$L_{\omega_1}$中的集合是某个可数$L_\alpha$的子集，因此$L_{\omega_1}$中的元素不包含所有这些子集。

根据洛文海姆-斯科伦向下定理，$L_{\omega_1}$有一个可数子模型$X \preccurlyeq L_{\omega_1}$。它的坍缩是一个可数的传递集，在其中$\sigma$成立。因此由@thm:cstr-recognition可知，该坍缩在可数的极限序数$\delta$处是$L_\delta$。由此我们找到了一个可数阶段，在此阶段中$\sigma$成立，且我们在此阶段中未进行任何计算。第3.3节将这一论证转化为$\mathbf{L}$的主要工具。
:::

::: check chk:cstr-recognition
1. $\sigma$在$L_{\omega + 1}$中是否成立？在$L_{\omega_1 + 1}$中是否成立？
2. 设$M$是一个传递集，其中$\Lambda_\sigma$成立，$\mathbf{V} = \mathbf{L}$不成立。那么@thm:cstr-recognition的证明仍说明了关于$M$和$L_\delta$的什么情况？
3. 兰兰在证明@prop:cstr-l-kappa的第2部分时，为何要用到$\kappa$是不可数的这一事实？
4. 设$\kappa$是正则且不可数的。$L_\kappa$是ZF的一个模型吗？
:::
