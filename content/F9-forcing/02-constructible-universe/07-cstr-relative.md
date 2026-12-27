---
title: 添加一个集合
---

设$x$为一个不属于$\mathbf{L}$的自然数集合。我们希望构造一个包含$x$的内模型，并且使其尽可能小。因此我们再次进行$\mathbf{L}$的构造，让$x$参与其中。有两种方式来实现这一点。其一，$x$是每个公式可以提出的问题：“数字$n$是否属于$x$？”其二，$x$是从一开始存在的对象。对于自然数集合，两种方式得到的类是相同的；对于其他集合，它们可能不同。

对于集合$A$和$X$，设$\operatorname{Def}_A(X)$为在结构$(X, \in, A \cap X)$上可由参数定义的$X$的子集的集合。公式多一个关系符号，且对$b \in X$成立当且仅当$b \in A$成立。对于$A = \emptyset$，我们再次得到$\operatorname{Def}(X)$。

::: definition def:cstr-relative (相对可构造性)
设$A$是一个集合。**相对可构造性**的两个类$\mathbf{L}[A]$和$\mathbf{L}(A)$是这些阶段的并，在极限序数$\lambda$处取并：
$$ \begin{aligned} L_0[A] &= \emptyset, & L_{\alpha + 1}[A] &= \operatorname{Def}_A(L_\alpha[A]), & L_\lambda[A] &= \bigcup_{\alpha < \lambda} L_\alpha[A] ; \\ L_0(A) &= \{A\} \cup \operatorname{TC}(A), & L_{\alpha + 1}(A) &= \operatorname{Def}(L_\alpha(A)), & L_\lambda(A) &= \bigcup_{\alpha < \lambda} L_\alpha(A) . \end{aligned} $$
:::

方括号表示$A$是一个问题，圆括号表示$A$是一个元素。起点$L_0(A)$是包含$A$的最小传递集。若$A \in \mathbf{L}$，则没有新内容产生，且两个类都是$\mathbf{L}$。

::: theorem thm:cstr-l-of-a (这两个类中最小的是哪一个)
设$A$为一个集合。ZF证明了以下内容，作为一种公理模式。

1. $\mathbf{L}[A]$是一个内模型，$A \cap \mathbf{L}[A] \in \mathbf{L}[A]$，选择公理在$\mathbf{L}[A]$中成立。如果$N$是具有$A \cap N \in N$的内模型，那么$\mathbf{L}[A] \subseteq N$。
2. $\mathbf{L}(A)$是一个内模型且$A \in \mathbf{L}(A)$。如果$N$是一个具有$A \in N$的内模型，那么$\mathbf{L}(A) \subseteq N$。
:::

::: proof
*这两个类都是内模型。* 各阶段是传递的，并且不断增长，如同@prop:cstr-levels所示。对于$L_\alpha[A]$，我们也能通过相同的证明得到$L_\alpha[A] \cap \mathbf{Ord} = \alpha$，并且对无限的$\alpha$得到$|L_\alpha[A]| = |\alpha|$。在$L_\alpha(A)$中，序数构成一个序数$o_\alpha$，因为该阶段是传递的。它在$L_\alpha(A)$上可定义，因此$o_\alpha \in L_{\alpha + 1}(A)$，并且$o_{\alpha + 1} > o_\alpha$。所以$\mathbf{L}(A)$包含所有序数。@lem:cstr-reflection（其中$\theta = \mathbf{Ord}$）的证明以及@thm:cstr-zf的证明只用了四个事实：一个阶段是传递集；阶段不断增长；极限处取并；新阶段包含前一阶段的可定义子集。因此，这些证明在两个类中都给出了 ZF 的公理。

集合$B = A \cap \mathbf{L}[A]$属于集合$\mathbf{L}[A]$。$B$是集合$A$的子集。由替换可知存在$\alpha$满足$B \subseteq L_\alpha[A]$。然后得到$B = \{x \in L_\alpha[A] : x \in A\}$，该集合属于$\operatorname{Def}_A(L_\alpha[A])$。

*$\mathbf{L}[A] \subseteq N$若 $C = A \cap N \in N$.* 对参数 $C \in N$，函数 $\alpha \mapsto L_\alpha[C]$ 关于 $N$ 是绝对的。证明是 @prop:cstr-l-absolute 的证明，只是在真值关系中多了一个原子公式。因此 $L_\alpha[C] \in N$ 对每个 $\alpha$ 成立。现在 $L_\alpha[A] = L_\alpha[C]$ 对 $\alpha$ 进行归纳：若 $X = L_\alpha[A] = L_\alpha[C]$，则 $X \subseteq N$，所以 $A \cap X = C \cap X$，后续阶段相等。因此 $\mathbf{L}[A] \subseteq N$。

$\mathbf{L}[A]$的选择。我们用最后一步来推导$N = \mathbf{L}[A]$和$C = B$。它表明$\mathbf{L}[A] = \mathbf{L}[B]$，且句子“每个集合都属于某个$L_\alpha[B]$”在$\mathbf{L}[A]$中成立。在$\mathbf{L}[A]$中，我们现在可以像@cor:cstr-v-equals-l的第二部分那样进行论证。每个集合都是某个具有无限$\alpha$的$L_\alpha[B]$的子集，并且这个集合与一个序数之间存在双射。因此，每个集合都有一个良序。

*$\mathbf{L}(A) \subseteq N$若 $A \in N$.* 集合 $L_0(A)$ 属于 $N$，根据 @prop:absm-recursive-notions 的第一部分。从这一起点出发的递归对 $N$ 是绝对的。因此所有阶段都属于 $N$，且 $N$ 是传递的。
:::

类$\mathbf{L}[A]$不必包含$A$。它只包含$A \cap \mathbf{L}[A]$这部分，而它的公式所能询问的也只有这部分。对于集合$x \subseteq \omega$，这没有区别：$\omega \subseteq \mathbf{L}[x]$，因此$x \cap \mathbf{L}[x] = x$。

::: example ex:cstr-real (加一个实数)
设 $x \subseteq \omega$，且 $x \notin \mathbf{L}$。$\mathbf{L}[x]$ 的最初几个阶段对 $n \le \omega$ 是 $L_n[x] = V_n$。由公式“$b \in x$”可知，集合 $x$ 属于 $L_{\omega + 1}[x]$。因此，$\mathbf{L}[x]$ 的第 $\omega + 1$ 阶段含有一个不在 $\mathbf{L}$ 中的集合。它是 ZFC 的一个模型，并且根据定理，它是包含 $x$ 的最小内模型。

如果我们加入一个由偶数组成的无限集合 $x$ 以及集合 $y = \{n : 2n \in x\}$，那么 $\mathbf{L}[x] = \mathbf{L}[y]$。这两个集合各自都在对方的模型中，因为每个集合都可以由另一个计算出来。
:::

## 选择公理可能在何处失效

为什么选择公理的证明对$\mathbf{L}(A)$不成立？在$\mathbf{L}[A]$中，每个阶段都有一个序型为序数的列表，我们从该列表得到下一个列表。在$\mathbf{L}(A)$中，我们从集合$\{A\} \cup \operatorname{TC}(A)$开始，没有人给我们这个集合的列表。如果它在$\mathbf{L}(A)$中有一个良序，那么我们就能为所有阶段获得列表，从而在$\mathbf{L}(A)$中选择公理成立。如果它没有良序，则选择公理不成立。

最重要的情形是 $A = \mathbb{R}$。在这种情况下，我们取 $\mathbb{R} = \mathcal{P}(\omega)$。所以 $\mathbf{L}(\mathbb{R})$ 是包含所有实数的最小内模型。选择公理在 $\mathbf{L}(\mathbb{R})$ 中成立，当且仅当 $\mathbb{R}$ 在 $\mathbf{L}(\mathbb{R})$ 中有良序。如果 $\mathbf{V} = \mathbf{L}$，情况正是如此，于是 $\mathbf{L}(\mathbb{R}) = \mathbf{L}$。一般情形下选择公理可能不成立，@jech2003 讨论了这类模型。一个较弱的原理是安全的：如果依赖选择公理在 $\mathbf{V}$ 中成立，那么它在 $\mathbf{L}(\mathbb{R})$ 中也成立（@exr:cstr-dc）。因此，$\mathbf{L}(\mathbb{R})$ 是研究实数集的一个良好场所，那里的集合论性质良好。第11章在那里寻找一个世界，在其中自然数上的每个无限博弈总有一个玩家拥有获胜策略。

::: check chk:cstr-relative
1. $\mathbf{L}[\omega]$是什么？$\mathbf{L}(\{\omega, 5\})$是什么？
2. 设 $x, y \subseteq \omega$ 和 $y \in \mathbf{L}[x]$。证明 $\mathbf{L}[y] \subseteq \mathbf{L}[x]$。
3. 找出一个集合 $z \subseteq \omega$，使得 $\mathbf{L}[z]$ 包含两个给定的集合 $x, y \subseteq \omega$。
4. 哪些内模型包含 $\omega$ 的所有子集？说出其中最小的一个。
:::
