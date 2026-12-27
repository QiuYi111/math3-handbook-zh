---
title: 一个传递类中的公理
---

对于一个传递类，每个公理都变成一个关于哪些集合属于该类的问题。本节列出这些问题，并针对集合$H(\kappa)$给出解答。

## 传递性给出

一个类 $M$ 是传递的，当 $x \in M$ 和 $y \in x$ 蕴含 $y \in M$（对集合而言是 @def:zrel-transitive）。因此，“对每个 $z \in x$”在 $M$ 和 $\mathbf{V}$ 中当 $x \in M$ 时意义相同。由此注记可知，以下陈述在传递类 $M$ 中与在 $\mathbf{V}$ 中对 $M$ 的元素 $x, y, z$ 来说意义相同。

- $x \subseteq y$，即 $\forall z \in x\, (z \in y)$；
- $x = \emptyset$，即 $\forall z \in x\, (z \ne z)$；
- $z = \{x, y\}$，和$y = \bigcup x$，和$y = x \cup \{x\}$。

第1.4节证明了所有量词形式为$\exists z \in x$或$\forall z \in x$的公式。该证明不依赖本节内容。

::: proposition prop:absm-axiom-tests (检验公理)
设$M$是一个非空的传递类。

1. 扩张性与基础公理在$M$中成立。
2. 分离在$M$中成立当且仅当，对于每一个公式$\varphi(x, \bar{p})$和所有$A, \bar{p} \in M$，集合$\{x \in A : \varphi^M(x, \bar{p})\}$属于$M$。只要每个$M$的元素的子集都属于$M$，就足够了。
3. 配对在$M$中成立当且仅当对于所有$a, b \in M$，存在$c \in M$使得$a \in c$且$b \in c$。
4. 并集在$M$中成立当且仅当对于每一个$A \in M$，存在$u \in M$使得$\bigcup A \subseteq u$成立。
5. 幂集在$M$中成立当且仅当对每个$A \in M$，存在$p \in M$使得$\mathcal{P}(A) \cap M \subseteq p$成立。
6. 替换在$M$中成立当且仅当对每个公式$\psi(x, y, \bar{p})$以及所有$A, \bar{p} \in M$，以下条件成立：若对每个$x \in A$，恰好存在一个$y \in M$满足$\psi^M(x, y, \bar{p})$，则某个$B \in M$包含所有这些$y$。
7. 若$\omega \in M$，则无穷公理在$M$中成立。若无穷公理和分离公理在$M$中成立，则$\omega \in M$。
8. 选择原理在 $M$ 中成立当且仅当每个非空集合族 $A \in M$ 都有一个选择函数 $f \in M$。

如果分离性在$M$中也成立，那么第3至第5部分中的集合可以取精确值：条件为$\{a, b\} \in M$、$\bigcup A \in M$和$\mathcal{P}(A) \cap M \in M$。
:::

::: proof
*第 1 部分。* 设$x, y \in M$在$M$中有相同的元素。$x$和$y$的所有元素都在$M$中，所以$x$和$y$有相同的元素，且$x = y$。对于基础公理，设$x \in M$非空。由$\mathbf{V}$中的基础公理，得$y \in x$且$y \cap x = \emptyset$。于是$y \in M$，并且没有$z \in M$同时属于$y$和$x$。

*第2至第6部分。* 我们对每个公理进行相对化并加以简化。对于第2部分，相对化的公理要求存在$b \in M$，使得对所有$x \in M$：$x \in b$当且仅当$x \in A$且$\varphi^M(x, \bar{p})$。由于$b \subseteq M$和$A \subseteq M$，集合$b$是$\{x \in A : \varphi^M(x, \bar{p})\}$。第3部分除了那些取值于$M$的量词外，没有其他量词。对于第4部分，相对化的公理要求存在$u \in M$，满足：对所有$y, x \in M$，若$x \in y \in A$则$x \in u$。由于$M$是传递的，“$x, y \in M$”可由$x \in y \in A$推出。对于第5部分，公理要求存在$p \in M$，它包含每个满足$x \subseteq A$的$x \in M$。第6部分是相对化的公理。

*第七部分.* 每个$n \in \omega$属于$M$当且仅当$\omega \in M$。命题“$I$是归纳的”表示存在一个$e \in I$为空集，并且对每个$x \in I$，都存在一个$y \in I$等于$x \cup \{x\}$。因此，在$M$和$\mathbf{V}$中意义相同，$\omega$在$M$中是归纳的。反之，设$I \in M$在$M$中是归纳的。则$I$是归纳的，且$\omega \subseteq I$成立。自然数是那些关于$\in$线性有序且每个非空元素（以及若其本身非空，则集合自身）都是后继的传递集。该陈述中的所有量词均范围在该集合或这些集合的元素上。因此，分离在$M$中，对于集合$I$，得到$\omega \in M$。

*第 8 部分。*“$f$是$A$的选择函数”是一个关于$f$中的对、它们的坐标以及$A$的元素的命题。当$f$和$A$时，它们都在$M$中，所以这一命题在$M$中含义相同。

该命题的最后一句话由第2部分推出：$\{a, b\}$被剪出自$c$，$\bigcup A$被剪出自$u$，$\mathcal{P}(A) \cap M$被剪出自$p$。
:::

证明两次用到$\mathbf{V}$中的基础公理：第 1 部分用于公理本身，第 7 部分则用它使由$\in$给出的线性序成为良序。对于幂集，$M$只需$A$的子集，即$M$中有的那些子集。

::: example ex:absm-v4-tests ($V_4$中的公理)
集合$V_4$有16个元素，集合$V_3$的子集，且是传递的。

- 分离成立：$V_3$的一个子集的一个子集是$V_3$的一个子集。
- 配对是错误的。如果$a \in c \in V_4$，那么$a \in V_3$。因此对于$a = V_3$，没有$c \in V_4$包含$a$。
- 并集为真：对于$A \in V_4$我们有$\bigcup A \subseteq V_2$，且$u = V_2$在$V_4$中。
- 幂集是错误的：$A = V_3$的所有16个子集都在$V_4$中，且$V_4$中的任何元素都不包含16个元素。
- 替换是错误的。设$A = 1 = \{0\}$和设$\psi(x, y)$为$y = p$，参数为$p = V_3$。集合$B$必须包含$V_3$，且$V_4$中的任意元素都不包含。
- 无穷是错误的。
- 选择公理不成立。集合$A = \{\{1\}\}$在$V_4$中，它的选择函数是$\{(\{1\}, 1)\}$。有序对$(\{1\}, 1)$的秩为 4，因此它甚至不在$V_4$中。

选择公理的另一种形式要求：存在一个集合，它与一族互不相交的非空集合中的每个集合都恰好相交于一个元素。这种形式在$V_4$中成立，因为这样的集合可以在$\bigcup A$中找到。证明这两种形式等价需要有序对，而$V_4$中的有序对太少。
:::

@fig:absm-axiom-table汇集了五组题目的答案。$V_\omega$、$V_{\omega + \omega}$和$V_\kappa$的列见F3：@thm:zfc-hf-model、@prop:cum-zermelo-model和@thm:cum-inaccessible-model。$H(\omega_1)$的列是下一个主题。

::: figure fig:absm-axiom-table {fig=f9-absm-axiom-table width=0.95}
五个传递集中的ZFC公理。实心圆表示该公理在该集合中成立，空方框表示该公理在该集合中不成立。最后一列中的$\kappa$是不可达基数。
:::

## 由少于$\kappa$个集合构成的集合

阶段$V_\alpha$限制了一个集合的秩。我们也可以限制需要构建多少个集合才能得到它：传递闭包$\operatorname{TC}(x)$是集合$x$的元素、这些元素的元素，依此类推（@def:cum-transitive-closure）。

::: definition def:absm-h-kappa (继承基数)
集合$x$的**遗传基数**是基数$|{\operatorname{TC}(x)}|$。对无限基数$\kappa$，令
$$ H(\kappa) = \{x : |{\operatorname{TC}(x)}| < \kappa\} . $$ {#eq:absm-h-kappa}
$H(\omega_1)$的元素是*遗传可数的*集合。
:::

例如，$\operatorname{TC}(\{\omega_1\}) = \{\omega_1\} \cup \omega_1$。所以集合$\{\omega_1\}$有一个元素，其遗传基数是$\aleph_1$。它不在$H(\omega_1)$中。$\omega$的每个子集都在$H(\omega_1)$中，每个可数序数也是如此。对于$\kappa = \omega$，我们没有得到新内容：$H(\omega) = V_\omega$（@exr:absm-h-omega）。

::: lemma lem:absm-h-kappa ($H(\kappa)$的性质)
设$\kappa$为一个无限基数。

1. $H(\kappa) \subseteq V_\kappa$。特别地，$H(\kappa)$是集合。
2. $H(\kappa)$是传递的，它包含其每个元素的每个子集，且$H(\kappa) \cap \mathbf{Ord} = \kappa$。
3. 如果$\kappa$是正则的，则$x \in H(\kappa)$当且仅当$x \subseteq H(\kappa)$且$|x| < \kappa$。
:::

::: proof
*第一部分.* 我们首先证明：对每个集合$x$和每个$\beta < \operatorname{rank}(x)$，存在某个$y \in \operatorname{TC}(x)$，其秩为$\beta$。我们使用$\in$归纳法（@thm:cum-epsilon-induction）。设$\beta < \operatorname{rank}(x) = \sup\{\operatorname{rank}(y) + 1 : y \in x\}$。存在某个$y \in x$，使得$\beta \le \operatorname{rank}(y)$。若$\beta = \operatorname{rank}(y)$，则$y$就是我们想要的集合。若$\beta < \operatorname{rank}(y)$，则由假设可知它在$\operatorname{TC}(y) \subseteq \operatorname{TC}(x)$中。因此，秩把$\operatorname{TC}(x)$的一个子集满射到序数$\operatorname{rank}(x)$上，且$|\operatorname{rank}(x)| \le |{\operatorname{TC}(x)}|$。若$x \in H(\kappa)$，则$|\operatorname{rank}(x)| < \kappa$，所以$\operatorname{rank}(x) < \kappa$且$x \in V_\kappa$。

*第二部分.* 若$y \in x$或$y \subseteq x$，则$\operatorname{TC}(y) \subseteq \operatorname{TC}(x)$。由此得到前两个结论。对序数，有$\operatorname{TC}(\alpha) = \alpha$，并且$|\alpha| < \kappa$当且仅当$\alpha < \kappa$。

*第三部分.* 若$x \in H(\kappa)$，则由第二部分得$x \subseteq H(\kappa)$，且$|x| \le |{\operatorname{TC}(x)}| < \kappa$。反之，设$x \subseteq H(\kappa)$且$|x| < \kappa$。我们有$\operatorname{TC}(x) = x \cup \bigcup_{y \in x} \operatorname{TC}(y)$。基数$|{\operatorname{TC}(y)}|$（其中$y \in x$）的个数少于$\kappa$之下的$\kappa$个序数。由于$\kappa$是正则的，它们被某个基数$\mu < \kappa$所界定（@lem:cof-bounded）；当$\kappa = \omega$时，取自然数。则$|{\operatorname{TC}(x)}| \le |x| + |x| \cdot \mu < \kappa$，由@thm:crd-union-bound。
:::

::: theorem thm:absm-h-kappa (模型 $H(\kappa)$)
设$\kappa$是一个正则不可数基数。则在$H(\kappa)$中，ZFC的每个公理都成立，幂集公理除外。
:::

::: proof
记$H$为$H(\kappa)$。它是非空传递集，因此可以使用@prop:absm-axiom-tests，其中@lem:absm-h-kappa。

*外延公理和基础公理*是命题的第一部分。*分离公理*成立，因为$H$包含其每个元素的每个子集。*配对公理*：对$a, b \in H$，集合$\{a, b\}$是$H$的子集，最多有两个元素，因此属于$H$。*并集公理*：若$A \in H$，则$\operatorname{TC}(\bigcup A) \subseteq \operatorname{TC}(A)$，因此$\bigcup A \in H$。*无穷公理*：$\operatorname{TC}(\omega) = \omega$是可数的，而$\kappa$是不可数的，因此$\omega \in H$。

*替换公理。* 设$A \in H$，并设$\psi^H$定义函数，把每个$x \in A$对应到集合$F(x) \in H$。由$\mathbf{V}$中的替换公理，集合$B = \{F(x) : x \in A\}$存在。它是$H$的子集，且$|B| \le |A| < \kappa$。由引理第3部分，$B \in H$。

*选择公理。* 设$A \in H$是由非空集合组成的集合。由$\mathbf{V}$中的选择公理，存在$A$的选择函数$f$。它是由有序对$(X, f(X))$组成的集合，其中$X \in A$且$f(X) \in X$。两个坐标都在$H$中，因此每个有序对都在$H$中，这是通过配对步骤应用两次得到的。又有$|f| = |A| < \kappa$。所以$f \in H$。
:::

证明用到了引理的第3部分，所以$\kappa$是正则的。配对、替换和选择都要用到这一性质。其实只有替换需要它，如下例所示。由于$H(\kappa)$是集合，ZFC证明单个语句“$(H(\kappa), \in)$是不含幂集公理的ZFC的模型”。

::: example ex:absm-h-singular (一个奇异基数)
设$\kappa = \aleph_\omega$，它的共尾度是$\omega$。引理的第1和第2部分仍然成立。集合$\{\omega_n : n \in \omega\}$是$H(\aleph_\omega)$的可数子集。它的传递闭包把每个$\omega_n$作为子集包含在内，因此其大小为$\aleph_\omega$，且该集合不属于$H(\aleph_\omega)$。但函数$n \mapsto \omega_n$可以在$H(\aleph_\omega)$中定义，因为该集合包含$\aleph_\omega$以下序数之间的每个双射，因而具有正确的基数。所以替换公理在$H(\aleph_\omega)$中不成立。其他公理，可能除幂集公理外，都成立。对于配对公理和选择公理，只需计算$\operatorname{TC}(\{a, b\})$和$\operatorname{TC}(f)$的元素个数。
:::

## 当幂集公理成立时

在$H(\omega_1)$中，幂集公理不成立。$\omega$的每个子集都是遗传可数的，所以$\mathcal{P}(\omega) \subseteq H(\omega_1)$。满足$\mathcal{P}(\omega) \subseteq p$的集合$p \in H(\omega_1)$将是可数的，而$\mathcal{P}(\omega)$不是。

::: proposition prop:absm-h-kappa-power ($H(\kappa)$的幂集)
设$\kappa$是正则不可数基数。幂集公理在$H(\kappa)$中成立，当且仅当$\kappa$是不可达基数。此时$H(\kappa) = V_\kappa$。所以，$H(\kappa)$是ZFC的模型，当且仅当$\kappa$是不可达基数。
:::

::: proof
设公理在$H(\kappa)$中成立，且$\mu < \kappa$为一个基数。则$\mu \in H(\kappa)$，且$\mu$的所有子集均属于$H(\kappa)$。因此存在$p \in H(\kappa)$，使得$\mathcal{P}(\mu) \subseteq p$，且$2^\mu \le |p| < \kappa$。所以$\kappa$是一个强极限基数，且是不可达的（@def:cum-inaccessible）。

反之，设$\kappa$是不可达基数，并设$A \in H(\kappa)$。$A$的每个子集都在$H(\kappa)$中，且这样的子集有$2^{|A|} < \kappa$个。所以由@lem:absm-h-kappa的第3部分得$\mathcal{P}(A) \in H(\kappa)$。

还需证明：对不可达的$\kappa$，有$V_\kappa \subseteq H(\kappa)$。若$x \in V_\kappa$，则对某个$\alpha < \kappa$有$x \in V_\alpha$，且$\operatorname{TC}(x) \subseteq V_\alpha$，因为$V_\alpha$是传递的。F3中@thm:cum-inaccessible-model之前的文字表明$|V_\alpha| < \kappa$。所以$x \in H(\kappa)$。
:::

对于奇异的$\kappa$，最后一句话可能为假。如果某个阶段$V_\alpha$是ZFC的一个模型，那么最小的这样的$\alpha$是一个紧致基数$\kappa$，其紧致性为$\omega$（@exr:absm-least-model），且$H(\kappa) = V_\kappa$，因为对每个$\beta < \kappa$都有$|V_\beta| < \kappa$。

::: check chk:absm-axioms
1. 设$M = \{0, 1, 2, \dots\} = \omega$。配对公理、并集公理和分离公理中，哪些在$M$中成立？
2. $\mathbb{R}$是否在$H(\omega_1)$中？每一个实数，作为有理数的分割，是否在$H(\omega_1)$中？
3. 在$H(\omega_1)$中成立、在$V_{\omega + \omega}$中不成立的公理是什么？给出一个集合来说明它。
:::
