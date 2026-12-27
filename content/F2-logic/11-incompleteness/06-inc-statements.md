---
title: 不完全性定理
---

本节中，$T$是$\mathcal{L}_A$中的一个理论，具有两个性质。第一，$T$包含$\mathsf{Q}$：$\mathsf{Q}$的每个公理都是$T$的定理。第二，$T$的公理集是可判定的。$\mathsf{Q}$和$\mathsf{PA}$都具有这两个性质。由@prop:inc-derivation-check和@prop:inc-representability的第2部分可知，有个公式在$\mathsf{Q}$中表示从$T$出发的推导。

::: definition def:inc-provability-predicate (可证性谓词，$\omega$-一致性)
1. 设$\mathrm{Prf}_T(x, y)$是一个公式，它在$\mathsf{Q}$中表示满足以下条件的数对集合$(n, m)$：$n$编码了句子的一个推导，该句子的哥德尔数为$m$，且所有未封闭假设都在$T$中。$T$的**可证性谓词**是公式$\mathrm{Prov}_T(y) = \exists x \, \mathrm{Prf}_T(x, y)$。
2. 理论$T$是*$\omega$-一致*的，当且仅不存在公式$\varphi(x)$，使得$T \vdash \exists x \, \varphi(x)$且$T \vdash \neg \varphi(\bar{n})$对每个$n \in \mathbb{N}$成立。
:::

对于每个句子$\sigma$，$T \vdash \sigma$当且仅当存在从$T$导出$\sigma$的推导，当且仅当$\mathfrak{N} \models \mathrm{Prov}_T[\ulcorner \sigma \urcorner]$。理论$T$本身也体现了这一点：

- 若$T \vdash \sigma$，则$\mathsf{Q} \vdash \mathrm{Prov}_T(\overline{\ulcorner \sigma \urcorner})$：设$n$为$\sigma$的一个导出的编码，使得$\mathsf{Q} \vdash \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner \sigma \urcorner})$，并应用${\exists}\mathrm{I}$；
- 若$T \nvdash \sigma$，则对每个$n \in \mathbb{N}$有$\mathsf{Q} \vdash \neg \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner \sigma \urcorner})$，因为没有任何$n$能编码$\sigma$的推导。

第二项并没有给出$\mathsf{Q} \vdash \neg \mathrm{Prov}_T(\overline{\ulcorner \sigma \urcorner})$。它只是对每个$n$各给出一个证明。而$\omega$-一致性正是防止$T$证明相反存在句的条件。一个$\omega$-一致的理论必是相容的：一个不相容的理论能推出$\exists x \, (x = x)$，也能推出每个$\neg (\bar{n} = \bar{n})$。每个公理在$\mathfrak{N}$中为真的理论，由正确性可知都是$\omega$-一致的：若$T \vdash \exists x \, \varphi(x)$，则对某个$n$有$\mathfrak{N} \models \varphi[n]$，于是有$T \nvdash \neg \varphi(\bar{n})$。

## 第一个定理

把对角引理用于公式$\neg \mathrm{Prov}_T(y)$，得到一个句子$G_T$，满足
$$ \mathsf{Q} \vdash G_T \leftrightarrow \neg \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner}) . $$
句子$G_T$说的是“我在$T$中不可证”。它就是@sec:inc-tarski中的说谎句，只不过把“真”换成了“可证”。真无法被定义，所以说谎者论证导致了矛盾。可证性可以被定义，因此同样的论证给出一个$T$无法判定的句子。

::: theorem thm:inc-first (哥德尔第一不完备定理)
设$T$是包含$\mathsf{Q}$且具有可判定公理集的$\mathcal{L}_A$中的一个理论。

1. 如果$T$一致，则$T \nvdash G_T$，且$\mathfrak{N} \models G_T$。
2. 如果$T$是$\omega$-一致的，则$T \nvdash \neg G_T$。

这样的$\omega$-一致理论是不完整的。
:::

::: proof
因为$T$包含$\mathsf{Q}$，所以$T \vdash G_T \leftrightarrow \neg \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$。

1. 假设$T \vdash G_T$。由上文第一项可知，$\mathsf{Q} \vdash \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$，因此$T$得证。由$T \vdash G_T$和双条件式可知，$T \vdash \neg \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$。所以$T$是不一致的。现在设$T$是一致的。那么$T \nvdash G_T$，因此由第二项可知，对每个$n$都有$\mathsf{Q} \vdash \neg \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner G_T \urcorner})$。这些句子在$\mathfrak{N}$中为真，因为$\mathfrak{N} \models \mathsf{Q}$，且$\mathbb{N}$中的每一个元素都是某个数词的值。所以$\mathfrak{N} \models \neg \mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$，且由双条件式和可靠性可得$\mathfrak{N} \models G_T$。
2. 假设$T \vdash \neg G_T$。理论$T$是一致的，因此由第1部分得$T \nvdash G_T$，且对每个$n$有$T \vdash \neg \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner G_T \urcorner})$。由$T \vdash \neg G_T$和双条件式得$T \vdash \exists x \, \mathrm{Prf}_T(x, \overline{\ulcorner G_T \urcorner})$。结合$\varphi(x) = \mathrm{Prf}_T(x, \overline{\ulcorner G_T \urcorner})$，这表明$T$不是$\omega$-一致的。
:::

这个结果是第一个**不完全性定理**。@fig:inc-goedel-sentence展示了证明的两种情况。理论$\mathsf{PA}$在$\mathfrak{N}$中为真，因此它是$\omega$-一致的，且$G_{\mathsf{PA}}$是算术中的一个真句子，$\mathsf{PA}$无法判定它。对于$\mathsf{PA}$的每一个通过真公理扩展的情况，只要公理集合保持可判定，上述结论同样成立。

::: figure fig:inc-goedel-sentence {fig=f2-inc-goedel-sentence width=0.95}
@thm:inc-first的两种情形。左：一个$G_T$的推导具有代码$n$，所以$T$证明了$\mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$及其否定，因而$T$是不一致的。右：一个$\neg G_T$的推导使得$T$证明$\exists x \, \mathrm{Prf}_T(x, \overline{\ulcorner G_T \urcorner})$，而对每一个$n$，$T$驳斥$\mathrm{Prf}_T(\bar{n}, \overline{\ulcorner G_T \urcorner})$，因而$T$不是$\omega$-一致的。
:::

证明使用了一个已陈述的结果@prop:inc-representability，用于公式$\mathrm{Diag}$和$\mathrm{Prf}_T$。其余内容都在本章中证明。第二部分需要$\omega$-一致性，更换句子可以去掉这一条件。设$\mathrm{Neg}(y, w)$为在$\mathsf{Q}$中表示可计算函数$\ulcorner \varphi \urcorner \mapsto \ulcorner \neg \varphi \urcorner$的公式，并设$z \leq x$表示$\exists v \, (v + z = x)$。对角线引理给出一个句子$R_T$，满足
$$ \mathsf{Q} \vdash R_T \leftrightarrow \forall x \, \Bigl( \mathrm{Prf}_T(x, \overline{\ulcorner R_T \urcorner}) \to \exists z \, \bigl( z \leq x \wedge \exists w \, (\mathrm{Neg}(\overline{\ulcorner R_T \urcorner}, w) \wedge \mathrm{Prf}_T(z, w)) \bigr) \Bigr) . $$
它说：“如果我可证明，那么我的否定的证明，其代码不会更大”。J. Barkley Rosser 发现了这个句子@rosser1936。

::: corollary cor:inc-rosser (罗瑟定理陈述)
设$T$是$\mathcal{L}_A$中的一个一致理论，它包含$\mathsf{Q}$，且公理集可判定。则$T \nvdash R_T$且$T \nvdash \neg R_T$。所以$T$不完全。
:::

证明遵循@thm:inc-first的证明，而代码的比较取代了$\omega$-一致性。@exr:inc-rosser要求这样做。

## 第二个定理

$T$的一致性是关于推导的陈述，因此它有一个算术句子。由@ex:inc-codes可知，公式$\bot$的编号是$\ulcorner \bot \urcorner = 4$。设
$$ \mathrm{Con}_T = \neg \mathrm{Prov}_T(\bar{4}) , $$
这表示“从$T$出发的推导都不以$\bot$结尾”。在$\mathfrak{N}$中，它成立当且仅当$T$是一致的。第二个定理指出，$T$无法证明$\mathrm{Con}_T$。其证明在$T$中把第一个定理的第1部分形式化，这需要关于$\mathrm{Prov}_T$的三个事实。

::: proposition prop:inc-derivability-conditions (可导性条件陈述)
设$T$是$\mathcal{L}_A$中的一个理论，它包含$\mathsf{PA}$，且公理集可判定。存在一个如@def:inc-provability-predicate所示的公式$\mathrm{Prf}_T$，使得对任意句子$\varphi$和$\psi$：

- D1：如果$T \vdash \varphi$，那么$T \vdash \mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner})$；
- D2: $T \vdash \mathrm{Prov}_T(\overline{\ulcorner \varphi \to \psi \urcorner}) \to \bigl( \mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner}) \to \mathrm{Prov}_T(\overline{\ulcorner \psi \urcorner}) \bigr)$;
- D3: $T \vdash \mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner}) \to \mathrm{Prov}_T(\overline{\ulcorner \mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner}) \urcorner})$.
:::

D1 是上文第一项，对每个$\mathrm{Prf}_T$都成立。D2 表示$T$知道规则${\to}\mathrm{E}$：它把两个推导合并为一个。D3 表示$T$知道 D1，这是难点。句子$\mathrm{Prov}_T(\overline{\ulcorner \varphi \urcorner})$等价于一个$\Sigma_1$句子，而 D3 的证明在$\mathsf{PA}$内部实施@sec:pa-proves中$\mathsf{Q}$证明每个真$\Sigma_1$句子的论证。D2 和 D3 对公式$\mathrm{Prf}_T$成立，该公式是@prop:inc-representability的证明根据@prop:inc-derivation-check的程序构造出来的；对于表示同一集合的其他公式，它们可能失效。[@smith2013] 讨论了这三个条件及其证明。

::: theorem thm:inc-second (哥德尔第二不完备定理)
设$T$是$\mathcal{L}_A$中的一个相容理论，包含$\mathsf{PA}$，且其公理集合可判定，其中$\mathrm{Prf}_T$如@prop:inc-derivability-conditions所述。则$T \nvdash \mathrm{Con}_T$。
:::

::: proof
设$P$表示句子$\mathrm{Prov}_T(\overline{\ulcorner G_T \urcorner})$，于是$T \vdash G_T \leftrightarrow \neg P$。我们来证明$T \vdash P \to \mathrm{Prov}_T(\bar{4})$。由$T \vdash G_T \to \neg P$，利用第三章的规则得到$T \vdash G_T \to (P \to \bot)$。D1给出$T \vdash \mathrm{Prov}_T(\overline{\ulcorner G_T \to (P \to \bot) \urcorner})$，而将D2使用两次则得到
$$ T \vdash P \to \bigl( \mathrm{Prov}_T(\overline{\ulcorner P \urcorner}) \to \mathrm{Prov}_T(\bar{4}) \bigr) . $$
D3结合$\varphi = G_T$得到$T \vdash P \to \mathrm{Prov}_T(\overline{\ulcorner P \urcorner})$。两者合起来得到$T \vdash P \to \mathrm{Prov}_T(\bar{4})$。取逆否命题：$T \vdash \mathrm{Con}_T \to \neg P$，因此$T \vdash \mathrm{Con}_T \to G_T$。如果$T \vdash \mathrm{Con}_T$，则$T \vdash G_T$，这与@thm:inc-first的第一部分矛盾。
:::

这个证明就是第一个定理的第一部分“如果$T$一致，则$T \nvdash G_T$”，它在$T$内部进行。由于$G_T$说明它是不可证的，这就得到$T \vdash \mathrm{Con}_T \to G_T$，所以$\mathrm{Con}_T$不是定理。特别地，$\mathsf{PA}$不能证明$\mathrm{Con}_{\mathsf{PA}}$，理论$\mathsf{PA} \cup \{\neg \mathrm{Con}_{\mathsf{PA}}\}$是一致的。

::: check chk:inc-statements
1. 证明$\mathsf{PA} \nvdash \neg G_{\mathsf{PA}}$可由@thm:inc-first的第2部分推出。
2. 理论$T = \mathsf{Q} \cup \{G_{\mathsf{Q}}\}$包含$\mathsf{Q}$，具有可判定的公理集，并且$T \vdash G_{\mathsf{Q}}$。把@thm:inc-first应用于$T$。$T$不能判定哪一个句子？
3. 设$T$不一致。证明$T \vdash G_T$和$T \vdash \mathrm{Con}_T$。这两个定理中的哪一个假设排除了这种情况？
:::
