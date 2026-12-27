---
title: 练习
---

::: exercise exr:henk-closed-terms {level=1}
统计每种语言中深度不超过$2$的闭合项，并列出深度不超过$1$的项。

1. $\{c, f\}$ 有一个常量符号 $c$ 和一个一元函数符号 $f$。
2. $\{a, b, g\}$ 有两个常量符号和一个二元函数符号 $g$。
3. $\{f, P\}$ 中包含一个一元函数符号和一个一元关系符号。$\exists x \, P(x)$ 在阶段 $\mathcal{L}_1$ 中的见证是什么？$\mathcal{L}_1$ 有哪些闭合项？
:::

::: exercise exr:henk-two-constants {level=1}
设$\mathcal{L}' = \{a, b, f\}$，带有常量符号$a$和$b$，以及一个一元函数符号$f$，且设$T = \{f(a) = b\}$。描述$\sim_T$的类以及函数$f^{\mathfrak{A}_T}$。$\mathfrak{A}_T$是否是$T$的一个模型？使用$T$的一个模型和正确性，证明$T \nvdash a = b$。
:::

::: exercise exr:henk-two-derivations {level=1}
推导第3章规则中的$\neg (\alpha \to \beta) \vdash \alpha$和$\neg (\alpha \to \beta), \beta \vdash \bot$。哪一个使用了归谬法（RAA）？
:::

::: exercise exr:henk-not-model {level=1}
在语言 $\{c, P\}$ 中，求 $T = \{\exists x \, P(x), \neg P(c)\}$ 的项模型。证明它不是 $T$ 的模型。@sec:henk-statement 计划中的哪一步被跳过了？
:::

::: exercise exr:henk-witness-tree {level=2}
推导$\chi \vdash \bot$在@lem:henk-one-witness的证明中用于$\varphi = P(x)$和$\chi = \forall y \, \neg (\exists x \, P(x) \to P(y))$的过程，以树状结构表示。标注步骤${\exists}\mathrm{E}$并检验其条件。
:::

::: exercise exr:henk-numerals {level=2}
设$\mathcal{L}' = \{0, S\}$包含一个常量符号$0$和一个一元函数符号$S$。证明空理论的项模型与$(\mathbb{N}, 0, n \mapsto n + 1)$同构。然后找出一个$\mathcal{L}'$中的句子，在$\mathbb{N}$中为真而在$\{S(S(0)) = 0\}$理论的项模型中为假。
:::

::: exercise exr:henk-witness-semantic {level=2}
设 $\mathfrak{B}$ 是理论 $T$ 在 $\mathcal{L}$ 中的一个模型。证明 $\mathfrak{B}$ 可以扩展为一个对 $\mathcal{L}^{+}$ 的结构 $\mathfrak{B}^{+}$，该结构是 $T \cup W$ 的模型。逐阶段定义见证项的解释。证明中在哪里做出选择？为什么这个论证不能证明 @thm:henk-witness-conservative 对于一个我们尚未知道模型的理论成立？
:::

::: exercise exr:henk-no-witness {level=2}
在语言$\{c, P\}$中，设$\mathfrak{B}$的论域为$\{0, 1\}$，具有$c^{\mathfrak{B}} = 0$和$P^{\mathfrak{B}} = \{1\}$，且设$T^{*}$是真于$\mathfrak{B}$的句子集合。证明$T^{*}$是一个极大一致理论，$\exists x \, P(x) \in T^{*}$成立，且对每个闭项$t$，都有$P(t) \notin T^{*}$。因此$T^{*}$不是一个亨金理论。
:::

::: exercise exr:henk-equational {level=2}
设$E$是某语言中的一组闭等式，该语言至少有一个常量符号，且没有关系符号。证明项模型$\mathfrak{A}_E$是$E$的模型。由此，不用完备性定理即可得出：对闭项$t$和$u$，$E \models t = u$蕴含$E \vdash t = u$。为什么用句子$\forall x \, (f(x) = x)$代替闭等式时，这个论证就不成立？
:::

::: exercise exr:henk-compute {level=2 compute=true}
用 examples/F2/termmodel 中的`Closure`，计算$E = \{f^3(c) = c, f^5(c) = c\}$在深度$5$上的类，以及$E = \{g(a, b) = a, g(a, a) = b\}$（二元$g$）在深度$1$和$3$上的类。为什么第一次调用在深度$3$上会失败？然后写一个函数：它接收$E$以及两个闭项$t$和$u$，取$d$为这两个项的最大深度，并依据@prop:henk-closure-correct判定$E \vdash t = u$是否成立。若答案为否，就让它返回`Structure`的结构，并用 examples/F2/fol 中的`Value`检验该结构是$E$的模型，且其中$t = u$为假。
:::

::: exercise exr:henk-truth-lemma-fails {level=3}
设$T^{*}$为@exr:henk-no-witness的理论。描述项模型$\mathfrak{A}_{T^{*}}$，并找出@thm:henk-truth-lemma的证明中对该模型不成立的情形。找出满足$\sigma \in T^{*}$和$\mathfrak{A}_{T^{*}} \not\models \sigma$的句子$\sigma$，以及满足$\tau \notin T^{*}$和$\mathfrak{A}_{T^{*}} \models \tau$的句子$\tau$。
:::

::: exercise exr:henk-compactness {level=3}
设$\mathcal{L}$是可数的。

1. 证明：如果一个理论的每个有限子集都一致，那么这个理论一致。
2. 使用@cor:henk-strong-completeness证明紧致性定理：如果理论$T$的每一个有限子集都有模型，那么$T$有模型。
3. 理论$T$对每个$n$，都有一个至少含$n$个元素的模型。证明$T$有无穷模型。使用@prop:fol-at-least-n中的句子$\lambda_n$。
:::

::: exercise exr:henk-no-equality {level=3}
公式中不包含等号符号，且规则采用第六章的规定，但不包含${=}\mathrm{I}$和${=}\mathrm{E}$。证明该演算系统的模型存在定理，使用一个项模型，其宇宙是闭项的集合本身，不进行商集运算。在本章中哪些步骤变得简短？说明这种项模型的宇宙始终是无限的，即使对于$\{\forall x \, \forall y \, (P(x) \leftrightarrow P(y))\}$中的理论$\{P\}$，它有一个仅含一个元素的模型。为何没有等号的句子无法断言某个结构至多只有一个元素？
:::

::: exercise exr:henk-free-variables {level=3}
对于一组公式$\Gamma$，$\Gamma \models \varphi$表示：每一个满足$\Gamma$中每个公式的结构和赋值也满足$\varphi$。证明在可数语言下，$\Gamma \models \varphi$蕴含$\Gamma \vdash \varphi$。将出现在$\Gamma$或$\varphi$中的自由变量$x$替换为新的常量$c_x$，应用@thm:henk-completeness，然后返回@cor:henk-new-constant。
:::

::: exercise exr:henk-henkin {level=4 source=henkin1949}
阅读 [@henkin1949] 的证明，并将其构造见证项的方式与@def:henk-witness比较。然后证明下面的变体。向$\mathcal{L}$加入一个新常量列$d_0, d_1, d_2, \dots$，并列出扩充后的语言中的句子$\sigma_0, \sigma_1, \dots$。像@thm:henk-lindenbaum那样，由$T_n$构造$T_{n + 1}$。此外，当加入$\sigma_n = \exists x \, \varphi$时，也为第一个既不在$T_n$中也不在$\varphi$中出现的$d_k$加入$\varphi[d_k/x]$。证明：当$T_0$属于$\mathcal{L}$时，这样的$d_k$存在，每个$T_n$都一致，且其并集是极大一致的亨金理论。
:::

::: exercise exr:henk-godel {level=4 source=godel1930}
@godel1930的证明适用于前束范式中的公式。以如下形式证明该情形：设$\sigma = \forall x \, \exists y \, \varphi(x, y)$，其中$\varphi$不含量词、函数符号和等号，语言中仅包含关系符号和一个常量$c$，记为$t_0 = c$。假设对每个$n$，量词自由句子$\varphi(t_0, t_1) \wedge \varphi(t_1, t_2) \wedge \cdots \wedge \varphi(t_{n - 1}, t_n)$都是可满足的，其中$t_1, t_2, \dots$是新的常量。证明$\sigma$有一个模型，利用第4章的紧致性定理（@thm:psc-compactness），将原子句子视为命题变量，且论域为$\{t_0, t_1, t_2, \dots\}$。参见论文了解一般情形。
:::

::: exercise exr:henk-hintikka {level=4 source=smullyan1968}
设$\mathcal{L}'$是至少有一个常量符号且不含等号的语言。如果$\mathcal{L}'$中的句子集$H$具有以下性质，就称它为 *Hintikka 集*：$\bot \notin H$，且$H$中不同时含有原子句及其否定。若$\neg \neg \sigma \in H$，则$\sigma \in H$。若$\sigma \wedge \tau \in H$，则$\sigma \in H$和$\tau \in H$；若$\neg (\sigma \wedge \tau) \in H$，则$\neg \sigma \in H$或$\neg \tau \in H$。若$\sigma \vee \tau \in H$，则$\sigma \in H$或$\tau \in H$；若$\neg (\sigma \vee \tau) \in H$，则$\neg \sigma \in H$和$\neg \tau \in H$。若$\sigma \to \tau \in H$，则$\neg \sigma \in H$或$\tau \in H$；若$\neg (\sigma \to \tau) \in H$，则$\sigma \in H$和$\neg \tau \in H$。若$\exists x \, \varphi \in H$，则存在闭项$t$使$\varphi[t/x] \in H$成立；若$\neg \forall x \, \varphi \in H$，则存在闭项$t$使$\neg \varphi[t/x] \in H$成立。若$\forall x \, \varphi \in H$，则对每个闭项$t$，$\varphi[t/x] \in H$成立；若$\neg \exists x \, \varphi \in H$，则对每个闭项$t$，$\neg \varphi[t/x] \in H$成立。像 [@smullyan1968] 那样证明 Hintikka 引理：每个 Hintikka 集都有模型，其论域是闭项集。与@thm:henk-truth-lemma比较：证明真值引理时用到了极大一致亨金理论的哪些性质？其中哪些性质是 Hintikka 集所缺少的？
:::
