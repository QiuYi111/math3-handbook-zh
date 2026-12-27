---
title: 良序定理
---

第六章定义了具有良序的集合的基数。哪些集合有基数？借助选择公理，所有集合都有。泽姆洛于1904年证明了这一点[@zermelo1904]。他的思路是列出这个集合：选取一个第一个元素，然后从剩余元素中选取下一个元素，依此类推，通过序数直到没有元素剩下。

::: theorem thm:cho-well-ordering (良序定理)
假设选择公理成立，则每个集合都有良序。
:::

我们称每个集合都有良序这一命题为**良序定理**。

::: proof
设$A$是集合，$f$是$\mathcal{P}(A) \setminus \{\emptyset\}$的选择函数。集合$A$不是自身的元素，所以可以用它作为列表结束的标记。由超限递归（@thm:tfr-recursion），对每个序数$\alpha$定义：

$$
a_\alpha = \begin{cases} f(A \setminus \{a_\beta : \beta < \alpha\}) & \text{if this set is nonempty,} \\ A & \text{otherwise.} \end{cases}
$$

假设每个 $\alpha < h(A)$ 对应的 $a_\alpha \ne A$ 是 @thm:crd-hartogs 的 Hartogs 数。那么每个具有 $\alpha < h(A)$ 的 $a_\alpha$ 都是 $A$ 中的一个元素，且与所有具有 $\beta < \alpha$ 的 $a_\beta$ 不同。因此，$\alpha \mapsto a_\alpha$ 是从 $h(A)$ 到 $A$ 的一个单射。这与 @thm:crd-hartogs 相矛盾。所以存在一个最小的 $\theta$ 使得 $a_\theta = A$ 成立。然后有 $A = \{a_\beta : \beta < \theta\}$，且映射 $\beta \mapsto a_\beta$ 是从 $\theta$ 到 $A$ 的双射。序 $a_\beta < a_\gamma$ 当且仅当 $\beta < \gamma$ 在 $A$ 上构成一个良序，因为它与 $\theta$ 的序相同。
:::

::: lean thm:cho-well-ordering
:::

@fig:cho-zermelo展示了对七个点组成的集合的递归。选择函数在递归开始前就一次性做出了所有选择。这是证明的关键：递归需要每一步的规则，而$f$就是这条规则。

::: figure fig:cho-zermelo {fig=f3-cho-zermelo width=0.7}
@thm:cho-well-ordering在七点集合$A$上的递归。在第$\alpha$步，选择函数$f$从尚未列出的点中选出$a_\alpha$。列表$a_0, a_1, \dots, a_6$是$A$的一个良序，序型为$7$。
:::

该证明不仅给出一个良序。序数$\theta$与$A$等势，因此每个集合具有@def:crd-cardinal意义上的基数$|A|$。在选择公理下，第六章适用于所有集合，而不仅限于具有给定良序的集合。

::: corollary cor:cho-cardinal (每个集合都有基数)
假设选择公理成立，则每个集合$A$都与唯一一个基数$|A|$等势，且对任意集合$A$和$B$，$|A| \le |B|$当且仅当$A$到$B$有单射。
:::

::: proof
由@thm:cho-well-ordering可知，$A$具有良序，而@prop:crd-compare给出了其余部分。
:::

::: lean cor:cho-cardinal
:::

没有人能写出$\mathbb{R}$的一个良序。该定理说这样的良序存在，但其证明并未说明如何找到它。

::: check chk:cho-well-ordering
1. 用选择函数$f(X) = \max X$对$A = \{1, 2, 3\}$运行证明中的递归。得到的良序是什么？$\theta$是什么？
2. 为什么递归使用 $A$ 作为终点标记，而不是 $\emptyset$？
3. 设$f(X) = \min X$为$\omega$的非空子集上的选择函数，当$A = \omega$时，$\theta$是多少？
:::
