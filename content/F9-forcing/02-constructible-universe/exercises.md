---
title: 练习
---

::: exercise exr:cstr-one-element {level=1}
找出一个不含参数的公式，以选出集合$\{1, \{1\}\}$中的子集$V_3$。它是集合@fig:cstr-opening中没有公式的那一行。这两个集合有什么共同点？
:::

::: exercise exr:cstr-l-five {level=1}
证明$L_5$有 65536 个元素。其中有多少个不在$L_4$中？
:::

::: exercise exr:cstr-omega-singleton {level=1}
求满足$\{\omega\} \in L_\beta$的最小$\beta$。
:::

::: exercise exr:cstr-finite-subsets {level=1}
证明$L_\alpha$的每个有限子集都是$L_{\alpha + 1}$的元素。设$\lambda$是极限序数。证明$L_\lambda$的每个有限子集都是$L_\lambda$的元素。
:::

::: exercise exr:cstr-stage-element {level=2}
1. 证明$L_\alpha \in L_{\alpha + 1}$和$L_\alpha \notin L_\alpha$，且$L_\alpha$的秩为$\alpha$。
2. 设$\alpha$是无限的，且$b \in L_\alpha$。证明$L_\alpha \setminus \{b\}$在$L_{\alpha + 1}$中，但不在$L_\alpha$中。第$\alpha + 1$阶段新增了多少个集合？
:::

::: exercise exr:cstr-rank {level=2}
1. 证明集合$x \in \mathbf{L}$的秩不超过它的构造阶段。
2. 找出一个集合，使这两个数不同。
3. 假设 $\mathbf{V} = \mathbf{L}$。证明对于每一个可数的 $\gamma$，都存在一个序数为 $\omega$的集合，其构造顺序大于 $\gamma$。
:::

::: exercise exr:cstr-h-omega-one {level=2}
证明：若$\mathbf{V} = \mathbf{L}$，则$L_{\omega_1} = H(\omega_1)$。对集合$x \in H(\omega_1)$，取一个包含$x$、且在其中$\sigma$成立的阶段$L_\delta$，再取一个包含$x$和$\operatorname{TC}(x)$的所有元素的可数集合$X \preccurlyeq L_\delta$。然后对$X$作坍缩。
:::

::: exercise exr:cstr-l-of-a-cap {level=2}
设$A$是一个集合，$B = A \cap \mathbf{L}[A]$。用归纳法证明对每个$\alpha$都有$L_\alpha[A] = L_\alpha[B]$，且不使用@thm:cstr-l-of-a。然后求$\mathbf{L}[A]$在$A = \{x\}$处的值，其中$x \notin \mathbf{L}$。
:::

::: exercise exr:cstr-l-singleton {level=2}
设 $x \subseteq \omega$。证明 $\mathbf{L}(\{x\}) = \mathbf{L}[x]$。在 $\mathbf{L}(\{x\})$中，选择公理成立吗？
:::

::: exercise exr:cstr-v-l-hod {level=2}
证明$\mathbf{V} = \mathbf{L}$蕴含$\mathbf{HOD} = \mathbf{V}$。给出一个使用@thm:cstr-minimal的证明。再给出另一个通过关于$\alpha$的归纳法证明：$L_\alpha$中的每一元素都是序数可定义的。
:::

::: exercise exr:cstr-v-omega {level=2}
1. 证明 $V_\omega = L_\omega$ 和 $V_{\omega + 1} \ne L_{\omega + 1}$。你能说出差集中的一个元素吗？
2. 假设 $V_\alpha = L_\alpha$ 对于某个 $\alpha > \omega$ 成立。证明 $|\alpha| \ge 2^{\aleph_0}$。
3. 假设$\mathbf{V} = \mathbf{L}$。证明对每个$\gamma$，都存在$\alpha > \gamma$，使得$V_\alpha = L_\alpha$。
:::

::: exercise exr:cstr-new-reals {level=2}
我们在ZFC体系中工作。设$Z$为可数序数的集合$\alpha$，其中$L_{\alpha + 1} \setminus L_\alpha$包含$\omega$的一个子集。

1. 找出$Z$中的两个元素。
2. 假设 $\omega_1^{\mathbf{L}} = \omega_1$。证明 $Z$是不可数的。在 $\mathbf{L}$中使用 @exr:cstr-h-omega-one，并在 $\mathbf{L}$中使用康托尔定理。
:::

::: exercise exr:cstr-quantifiers {level=2 compute=true}
对$V_3$的16个子集分别找出：用不含参数的公式定义它所需的最少量词数。有多少个子集不需要量词？有多少个需要一个量词？有多少个需要两个量词？
:::

::: exercise exr:cstr-lean {level=2 lean=true}
在 Mathlib 中，`A.Definable₁ L s`指出集合 `s`在语言 `L`的结构中，以来自集合 `A`的参数可定义。用 Lean 证明：有限结构的每个子集均可借助参数定义，如 @prop:cstr-def-finite所示。
:::

::: exercise exr:cstr-inner-model-test {level=3}
称一个类$N$为*几乎全称*，如果每个集合$x \subseteq N$都是某个$y \in N$的子集。我们在ZF中工作。设$N$是包含所有序数的传递类。

1. 假设$N$是几乎全称的，且每条分离公理都在$N$中成立。证明$N$是内模型。
2. 证明每个内模型都是几乎全称的。
:::

::: exercise exr:cstr-dc {level=3}
假设依赖选择公理（@def:cho-dependent-choice）在$\mathbf{V}$中成立。我们证明它在$\mathbf{L}(\mathbb{R})$中也成立，其中$\mathbb{R} = \mathcal{P}(\omega)$。

1. 找出一个从$\mathbf{Ord} \times \mathbb{R}$到$\mathbf{L}(\mathbb{R})$上的类函数$F$，使它在$\mathbf{L}(\mathbb{R})$中可定义。像第2.8节那样给$\mathbf{L}(\mathbb{R})$的元素命名，但允许用一个实数作为参数。
2. 设$X \ne \emptyset$，且$R \subseteq X \times X$属于$\mathbf{L}(\mathbb{R})$，并且对每个$x \in X$都存在$y \in X$，使得$x \mathrel{R} y$。在$\mathbf{V}$中使用依赖选择，找出一列实数$r_0, r_1, \dots$，由此得到序列$x_0 \mathrel{R} x_1 \mathrel{R} x_2 \cdots$。再把这些实数编码为一个实数。
:::

::: exercise exr:cstr-goedel-operations {level=3}
哥德尔也定义了$\mathbf{L}$，但不使用公式的编码。设元组为$(x_1, \dots, x_n) = ((x_1, \dots, x_{n-1}), x_n)$，其中$(x_1) = x_1$。我们使用运算$\{X, Y\}$、$X \setminus Y$、$X \times Y$、$\operatorname{dom}(X) = \{u : \exists v\ (u, v) \in X\}$以及
$$ \begin{aligned} E(X) &= \{(u, v) \in X : u \in v\}, & X^{-1} &= \{(v, u) : (u, v) \in X\}, \\ Q(X) &= \{((u, v), w) : ((u, w), v) \in X\}, & R(X) &= \{((u, v), w) : (u, (v, w)) \in X\} . \end{aligned} $$

1. 求$E(A \times A)$，其中$A = \{0, 1, 2\}$。
2. 设$i \ne j$且$i, j \le n$。证明$\{(x_1, \dots, x_n) \in A^n : x_i \in x_j\}$可由$A$经有限次这些运算得到。
3. 设$A$是传递的。证明：对每个公式$\varphi$，$\{(x_1, \dots, x_n) \in A^n : (A, \in) \models \varphi[x_1, \dots, x_n]\}$都可由$A$经这些运算得到。
4. 由此可得：$\operatorname{Def}(A)$中的每个元素都可由$A$以及$A$中有限多个元素经这八种运算得到。
:::

::: exercise exr:cstr-hod-hod {level=4 source=mcaloon1974}
句子$\mathbf{V} = \mathbf{HOD}$在模型$\mathbf{HOD}$中不必成立。McAloon研究了反复构造$\mathbf{HOD}$所得到的一系列模型。

1. 沿@thm:cstr-minimal的第1部分证明进行，将$\mathbf{HOD}$代入$\mathbf{L}$的位置。在哪个步骤上出现错误？
2. 在ZF中证明$\mathbf{L} \subseteq \mathbf{HOD}^{\mathbf{HOD}} \subseteq \mathbf{HOD}$，其中$\mathbf{HOD}^{\mathbf{HOD}}$是$\mathbf{HOD}$称为“遗传序数可定义集合”的类。
3. 假设 $\mathbf{HOD} = \mathbf{L}$。$\mathbf{V} = \mathbf{HOD}$在$\mathbf{HOD}$中成立吗？
:::

## 谈谈它

- 向朋友解释：为什么一个公式能命名$V_4$的每个子集，却不能命名$V_\omega$的每个子集。
- 哥德尔的$\mathbf{L}$仅包含必须存在的集合。$\mathbf{V} = \mathbf{L}$是否是全部数学的一个良好公理？请给出一个支持的理由和一个反对的理由。
- *教一教。* 设想一个人生活在内模型$N$中，并在其中构造$\mathbf{L}$。解释为什么他得到的仍是与我们相同的类$\mathbf{L}$。
- 项目：为$V_3$的16个子集制作一张海报，每个子集配一个公式。请读者给出更短的公式，并用手算或第2.9节的程序来验证。
