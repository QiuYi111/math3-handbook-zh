---
title: 亨金见证
---

在F1的证明中，用到“存在一个$x$，满足$P(x)$”这一陈述时，我们通过给这样的元素命名来使用它：“设$c$使得$P(c)$”。第6章的规则${\exists}\mathrm{E}$是这一做法在单个推导内的形式。在本节中，我们为整个理论一次性完成这一做法。每个句子$\exists x \, \varphi$都得到一个新的常量，并有一条公理说明：如果存在这样的元素，那么这个常量就是其中的一个。

## 见证语言

当我们为$\mathcal{L}$中的句子添加常量时，新语言会产生涉及这些新常量的新句子$\exists x \, \varphi$，这些句子也需要见证。所以常量是分阶段添加的，@fig:henk-witness-chain展示了语言的链条。

::: definition def:henk-witness (见证语言与见证公理)
设$\mathcal{L}$是一个语言。用递归定义语言$\mathcal{L}_0 \subseteq \mathcal{L}_1 \subseteq \mathcal{L}_2 \subseteq \cdots$。令$\mathcal{L}_0 = \mathcal{L}$。对$\mathcal{L}_n$中每个形如$\exists x \, \varphi$、但不是$\mathcal{L}_{n - 1}$的句子（$n \geq 1$）$\sigma$，取一个新的常量符号$c_\sigma$，并令$\mathcal{L}_{n + 1}$为$\mathcal{L}_n$加上所有这些常量。*见证语言*是并集$\mathcal{L}^{+} = \mathcal{L}_0 \cup \mathcal{L}_1 \cup \mathcal{L}_2 \cup \cdots$。对$\mathcal{L}^{+}$中的句子$\sigma = \exists x \, \varphi$，常量$c_\sigma$是$\sigma$的**亨金见证**，而句子
$$ \exists x \, \varphi \to \varphi[c_\sigma/x] $$
是$\sigma$的*见证公理*。所有见证公理的集合是$W$。
:::

$\mathcal{L}^{+}$中的每个句子$\exists x \, \varphi$都是由有限多个符号组成的串，所以它是某个$\mathcal{L}_n$的句子，而第一个这样的$n$在$\mathcal{L}_{n + 1}$中为它提供了见证。由于$\exists x \, \varphi$是句子，$\varphi$中除$x$外没有自由变量，所以$\varphi[c_\sigma/x]$是句子。常量对任何变量都可代入，因此无需附加条件。

::: figure fig:henk-witness-chain {fig=f2-henk-witness-chain width=0.95}
$\mathcal{L} = \{P\}$的语言链，含一个一元关系符号。$\mathcal{L}_0$中的句子$\exists x \, P(x)$、$\exists x \, \neg P(x)$和$\exists x \, (x = x)$在$\mathcal{L}_1$中得到见证$c_1$、$c_2$和$c_3$。$\mathcal{L}_1$中的句子$\exists x \, (x = c_1)$和$\exists x \, (P(x) \wedge x \neq c_2)$涉及新的常量，它们在$\mathcal{L}_2$中得到见证。$\mathcal{L}^{+}$中的每个句子，在其常量所在阶段的后一阶段得到见证。
:::

见证公理并没有说$\varphi[c_\sigma/x]$为真。它说的是，如果某个元素满足$\varphi$，那么$c_\sigma$也成立。在一个$\exists x \, \varphi$为真的结构中，我们可以用这样一个元素来解释$c_\sigma$，此时公理成立。在一个$\exists x \, \varphi$为假的结构中，无论$c_\sigma$取何值，公理都成立。这给出了下一个定理的语义理由：每个$T$的模型，在我们恰当解释见证时，都会成为$T \cup W$的模型（@exr:henk-witness-semantic）。但我们不能用模型来证明完备性定理，因为模型的存在正是我们想要证明的内容。证明必须是语法上的。

## 新常量起变量的作用

一个常量如果没有在前提中出现，它就不携带任何信息，所以它的行为像一个变量。下一个引理精确地表明这一点。

::: lemma lem:henk-new-constant (新常量起变量的作用)
设$D$是带常量符号$c$的语言中的一个一阶推导，设$y$是不出现在$D$中的变量。把$D$中每一处$c$都替换为$y$。所得结果$D'$是一个推导，它的结论和未关闭的前提，是把$D$中的$c$替换为$y$后所得到的结果的结论和未关闭的前提。
:::

::: proof
将$\psi'$中的$\psi$替换为$c$，并用$y$替换$t'$，对项$t$执行相同操作。每个公式$\psi$中的$D$均不含$y$。每个变量$x$在$D$中均非$y$，因此$(\psi[t/x])' = \psi'[t'/x]$，由$\psi$上的归纳法得出。我们对推导过程进行归纳（@lem:pnd-induction-derivations），并验证$D$的每一步变为同一规则的步骤。第三章的规则对项无条件限制，其消去也不改变。对于${\forall}\mathrm{E}$和${\exists}\mathrm{I}$，当项$t$可代入$x$在$\varphi$中时，该步骤变为同一规则中将项$t'$代入$\varphi'$。新变量$y$在$t'$中是可代入的，因为$D$中无量词绑定$y$。同样的结论也适用于${=}\mathrm{E}$。对于${\forall}\mathrm{I}$和${\exists}\mathrm{E}$作用于$x$的情况，$\gamma'$的自由变量是$\gamma$的自由变量，若$c$出现在$\gamma$中，则额外增加$y$。由于$x \neq y$，$x$在$\gamma'$中自由当且仅当它在$\gamma$中自由，因此特征变量条件依然成立。
:::

::: corollary cor:henk-new-constant (前提中未出现的常量)
设$\Gamma$是一组公式，$\varphi$是一个公式。

1. 若$\Gamma \vdash \varphi$，常量$c$不出现在$\Gamma$中，且变量$y$不出现在$\varphi$中，则$\Gamma \vdash \varphi[y/c]$，其中$\varphi[y/c]$是把$\varphi$中的每个$c$替换为$y$所得的公式。
2. 设$\mathcal{L}'$为$\mathcal{L}$加上新的常量符号所得。若$\Gamma$和$\varphi$属于$\mathcal{L}$，且在$\mathcal{L}'$中有一个推导得到$\Gamma \vdash \varphi$，那么在$\mathcal{L}$中有一个推导得到$\Gamma \vdash \varphi$。
:::

::: proof
1. 设$D$从$\Gamma$推出$\varphi$，设$z$是既不在$D$中也不在$\varphi$中出现的变量。由@lem:henk-new-constant，把$D$中的$c$替换为$z$后，从同样的前提推出$\varphi[z/c]$，因为$c$不在这些前提中。变量$z$在这些前提中不是自由的，所以${\forall}\mathrm{I}$得到$\forall z \, \varphi[z/c]$。然后，用项$y$对${\forall}\mathrm{E}$使用得到$\varphi[z/c][y/z] = \varphi[y/c]$。项$y$是可代入的，因为$y$不在$\varphi$中出现。
2. $\mathcal{L}'$中的推导$D$只用了有限多个新常量。把它们逐个替换为当前推导中未出现的变量。由@lem:henk-new-constant，每一步的结果都是推导。未关闭的前提和结论不变，因为它们都在$\mathcal{L}$中。最后的结果是$\mathcal{L}$中的一个推导。
:::

根据第2部分，把$\mathcal{L}$中的理论$T$看作带新常量的更大语言中的理论时，在$\mathcal{L}$中推出的句子不变。特别地，$T$在$\mathcal{L}$中相容，当且仅当它在$\mathcal{L}^{+}$中相容，而且我们不必说明$\bot$的推导是在哪个语言中进行的。

## 见证保持相容性

下一个引理添加一条见证公理。它的证明是如下论证的形式化：“如果$\exists x \, \varphi$成立，就令$c$使得$\varphi(c)$成立；关于$c$除了这一点外一无所知，所以不会产生矛盾”。

::: lemma lem:henk-one-witness (一条见证公理)
设$S$是一个相容的句子集合，设$\exists x \, \varphi$是一个句子，设$c$是一个常量符号，它既不在$S$中也不在$\varphi$中出现。则$S \cup \{\exists x \, \varphi \to \varphi[c/x]\}$是相容的。
:::

::: proof
假设 $S \cup \{\exists x \, \varphi \to \varphi[c/x]\} \vdash \bot$。由 ${\to}\mathrm{I}$得 $S \vdash \neg (\exists x \, \varphi \to \varphi[c/x])$。设 $y$为一个不在 $\varphi$中出现的变量。由 @cor:henk-new-constant的第一部分可知 $S \vdash \neg (\exists x \, \varphi \to \varphi[y/x])$，因为 $c$不在 $\varphi$中。变量 $y$在 $S$中的句子中不是自由的，因此 ${\forall}\mathrm{I}$给出 $S \vdash \chi$适用于该句子。
$$ \chi = \forall y \, \neg (\exists x \, \varphi \to \varphi[y/x]) . $$
我们证明$\chi \vdash \bot$，于是$S \vdash \bot$，这是假的。第三章中的两个简短推导给出：对所有公式$\alpha$和$\beta$（@exr:henk-two-derivations），有$\neg (\alpha \to \beta) \vdash \alpha$和$\neg (\alpha \to \beta), \beta \vdash \bot$。由$\chi$，用项$y$作${\forall}\mathrm{E}$得$\neg (\exists x \, \varphi \to \varphi[y/x])$；第一个推导给出$\exists x \, \varphi$。现在对$\exists x \, \varphi$用${\exists}\mathrm{E}$，假设为$[\varphi]^1$。由$\chi$，用项$x$作${\forall}\mathrm{E}$得$\neg (\exists x \, \varphi \to \varphi)$。项$x$对$y$是可代换的，因为$y$只出现在$\varphi$中$x$自由出现的位置。配合$[\varphi]^1$，第二个推导给出$\bot$。${\exists}\mathrm{E}^1$这一步推出$\bot$。其条件成立，因为$x$在$\bot$中不自由出现，在语句$\chi$中也不自由出现。
:::

::: theorem thm:henk-witness-conservative (见证保持相容性)
设$T$是$\mathcal{L}$中的相容理论。则$T \cup W$是$\mathcal{L}^{+}$中的相容理论。此外，对$\mathcal{L}$中的每个句子$\sigma$，$T \cup W \vdash \sigma$当且仅当$T \vdash \sigma$。
:::

::: proof
若 $T \cup W \vdash \bot$，那么只需选取有限多个满足 $w_i \in W$ 的公理，就可以从 $T \cup \{w_1, \dots, w_k\}$ 推出 $\bot$。把 $w_i$ 按相应常元引入的阶段从早到晚排列。若 $w_i$ 对应的语句属于 $\mathcal{L}_n$ 而不属于 $\mathcal{L}_{n - 1}$，那么它的常元 $c_i$ 在 $\mathcal{L}_{n + 1}$ 中才引入。于是 $c_j$ 不会出现在 $T$ 中，因为后者用的是语言 $\mathcal{L}$。对于 $i < j$，它也不会出现在 $w_i$ 中，因为 $w_i$ 属于某个 $\mathcal{L}_{m + 1}$，其中 $m \leq n$，而且 $c_i \neq c_j$。它也不会出现在 $w_j$ 的公式 $\varphi_j$ 中，因为该公式属于 $\mathcal{L}_n$。根据 @lem:henk-one-witness，对 $j$ 作归纳，就知道每个 $T \cup \{w_1, \dots, w_j\}$ 都是一致的。取 $j = k$ 就与我们选取 $w_i$ 的方式矛盾。归纳的起点由 @cor:henk-new-constant 的第 2 点保证：$T$ 在 $\mathcal{L}^{+}$ 中是一致的。

对于第二个命题，由$T \vdash \sigma$经弱化可得$T \cup W \vdash \sigma$。反之，假设$T \cup W \vdash \sigma$且$T \nvdash \sigma$。那么$T \cup \{\neg \sigma\}$是$\mathcal{L}$中的一致理论，因此由第一个命题，$T \cup \{\neg \sigma\} \cup W$一致。但它推出$\sigma$和$\neg \sigma$，这是矛盾的。
:::

第二个命题说明，见证公理对$T$是*保守的*：它们让$T$能证明关于新常量的新结论，却对旧符号得不出任何新结论。

::: check chk:henk-witnesses
1. 在$\{P\}$的语言中，哪个阶段首次包含$\exists x \, (x = c_{\exists x \, P(x)})$的见证？哪个阶段首次包含$\exists x \, \exists y \, (x \neq y)$的见证？
2. 如果$c$出现在$S$中，为什么@lem:henk-one-witness不成立？取$S = \{\neg P(c), \exists x \, P(x)\}$。
3. 在@lem:henk-one-witness的证明中，为什么$y$不能出现在$\varphi$中？试用$y$代替一个新变量来取$\varphi = \exists y \, (x \neq y)$。
:::
