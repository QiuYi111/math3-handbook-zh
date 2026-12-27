---
title: 答案与解法
---

## 自我检测

::: answer chk:henk-statement
1. 在$\forall x \, P(x)$的模型中，每个元素都位于$P$中，因此$\exists x \, \neg P(x)$是假的。该理论没有模型，所以由形式（B）可知它不一致。
2. $T$ 无法推出 $\forall x \, \forall y \, (x = y)$：由一致性可知，它在两个元素的模型中为真。$T$ 是否能推出否定，取决于 $T$。理论 $\{\exists x \, \exists y \, \neg (x = y)\}$ 能推出它，而具有一个元素模型的理论则不能。
3. 第4步：一个不使用见证项构建的理论的最大一致扩展包含每个闭合项$t$的$\exists x \, P(x)$和$\neg P(t)$。其项模型使$P$为空，因此$\exists x \, P(x)$在该模型中为假。
:::

::: answer chk:henk-witnesses
1. 句子$\exists x \, (x = c_{\exists x \, P(x)})$在$\mathcal{L}_1$中而不在$\mathcal{L}_0$中，所以它的证词在$\mathcal{L}_2$。句子$\exists x \, \exists y \, \neg (x = y)$在$\mathcal{L}_0$中，所以它的证词在$\mathcal{L}_1$。
2. $S$是一致的，因为$\{0, 1\}$结合$c = 0$和$P = \{1\}$构成一个模型。在公理$\exists x \, P(x) \to P(c)$下，${\to}\mathrm{E}$推出$P(c)$，再结合$\neg P(c)$，就得到$\bot$。
3. 证明将$c$替换为$y$，之后利用${\forall}\mathrm{E}$与项$x$，从$\varphi[y/x]$返回到$\varphi$。如果$y$在$\varphi$中是约束出现的，例如在$\exists y \, \neg (x = y)$中，则$\varphi[y/x]$捕获了$y$：它将是$\exists y \, \neg (y = y)$，而$y$不能替代$x$。
:::

::: answer chk:henk-maximal
1. 是的。$\neg (a = b) \in T^{*}$，且由对称性得$T^{*} \vdash \neg (b = a)$，所以${\exists}\mathrm{I}$给出$\exists x \, \neg (x = a)$，它属于$T^{*}$（由第1部分）。项$t = b$具有$\neg (b = a) \in T^{*}$。
2. 由第3部分可知，$\sigma \in T^{*}$或$\neg \sigma \in T^{*}$。在两种情况下，第5部分给出$\sigma \vee \neg \sigma \in T^{*}$。
3. 从右到左的方向。它使用从左到右的第7部分，需要见证人。
:::

::: answer chk:henk-term-model
1. $10 - 1 = 9$能被$3$整除，所以$f^{10}(c) \in [f(c)]$。
2. 有无穷多个。这些类是$\{f^n(c), f^n(d)\}$，其中$n \geq 0$。它们互不相同，因为取$\mathbb{N}$，并令$c = d = 0$，再取$f$为映射$n \mapsto n + 1$，它就是$T$的模型，其中$f^n(c)$的值为$n$。
3. $f^{\mathfrak{B}}$必须在每一个类上都有定义，包括$S$中没有项给出值的情形。设$S$为$\{c, f\}$中深度为$d$的项，则项$v = f^d(c)$属于$S$，而$f(v)$不属于，所以$f^{\mathfrak{B}}([v])$需要一个值。有了$\star$，我们就不必确定它是哪一个类。
:::

::: answer chk:henk-completeness
1. 第1、3和7部分，以及@prop:fnd-quantifier-negation的第1部分。
2. 来自$\mathcal{L}^{+}$的见证，例如$\exists x \, (x = x)$的见证，它在新旧两种语言中都是句子。
3. 如果$\sigma$不成立，$\neg \sigma$就有模型，因此由@cor:fnd-consistent-if-model可知$\{\neg \sigma\}$是一致的。由@cor:henk-countable-model可知它有一个可数模型，其中$\sigma$为假。
:::

::: answer chk:henk-consequences
1. 有无穷多条字符串以$\forall$开头，因此程序永远不会到达以其他符号开头的字符串，例如大多数推导过程。按长度顺序排列时，每个字符串前面仅有有限多个字符串。
2. 它成立：论域非空，因此$\exists x \, (x = x)$在每个结构中为真，该蕴含式也为真。由@prop:henk-listable可知，程序会打印它。
3. 运行程序以查看$T$的后果，等待其打印出$\sigma$或$\neg \sigma$。其中一项会出现，因为$T$决定了$\sigma$。对$\sigma$回答“是”，对$\neg \sigma$回答“否”。答案正确，因为一致的$T$不会同时推出两者。
:::

## 练习题

::: solution exr:henk-closed-terms
1. 深度至多 $1$：$c$ 和 $f(c)$。深度至多 $2$：三项。
2. 深度至多 $1$：$a$，$b$，$g(a, a)$，$g(a, b)$，$g(b, a)$ 和 $g(b, b)$。深度至多 $2$：$2 + 6^2 = 38$项。
3. 该语言没有常量符号，因此没有闭项。句子$\exists x \, P(x)$在$\mathcal{L}_0$中，并在$\mathcal{L}_1$中获得一个见证项$c$。$\mathcal{L}_1$的闭项是$f^n(d)$，其中$n \geq 0$取任意值；此外，对于$\mathcal{L}_1$的每个见证项$d$，都有一个闭项，这对应$\mathcal{L}$的每个形如$\exists$的句子。
:::

::: solution exr:henk-two-constants
由同余可知，对每个$n$，$T \vdash f^{n + 1}(a) = f^n(b)$都成立。这些等价类有$\{a\}$和$\{f^n(b), f^{n + 1}(a)\}$（对于$n \geq 0$），而$f^{\mathfrak{A}_T}$把$[a]$送到$[b]$，把$[f^n(b)]$送到$[f^{n + 1}(b)]$。这些类互不相同：$\mathbb{N}$与$a = 0$不同，$b = 1$与$f$不同。在此情况下，映射$n \mapsto n + 1$是$T$的一个模型，其中$a$取值为$0$，$f^n(b)$取值为$n + 1$。同一个模型还表明$T \nvdash a = b$。$\mathfrak{A}_T$是$T$的模型，依据@prop:henk-well-defined的第3部分。
:::

::: solution exr:henk-two-derivations
首先：假设$[\neg \alpha]^1$和$[\alpha]^2$。${\to}\mathrm{E}$推出$\bot$，${\bot}\mathrm{E}$推出$\beta$，${\to}\mathrm{I}^2$推出$\alpha \to \beta$。有$\neg (\alpha \to \beta)$时，${\to}\mathrm{E}$推出$\bot$；再用反证法$^1$，推出$\alpha$。其次：由$\beta$，用${\to}\mathrm{I}$而不消去叶子，推出$\alpha \to \beta$；再用${\to}\mathrm{E}$与$\neg (\alpha \to \beta)$，推出$\bot$。只有第一部分用了反证法。
:::

::: solution exr:henk-not-model
唯一的闭项是$c$，所以项模型只有一个元素$[c]$。$T \nvdash P(c)$，因为$T$包含$\neg P(c)$并且是一致的（模型为：论域$\{0, 1\}$，其中$c = 0$且$P = \{1\}$）。所以$P^{\mathfrak{A}_T}$是空的，$\exists x \, P(x)$为假。步骤1和步骤2被跳过了。步骤1会添加一个见证项$d$，满足$P(d)$。
:::

::: solution exr:henk-witness-tree
左部分：由 $\chi$、${\forall}\mathrm{E}$ 与项 $y$ 得出 $\neg (\exists x \, P(x) \to P(y))$，@exr:henk-two-derivations 的一次导出得到 $\exists x \, P(x)$。右部分：由 $\chi$、${\forall}\mathrm{E}$ 与项 $x$ 得出 $\neg (\exists x \, P(x) \to P(x))$。由 $[P(x)]^1$、${\to}\mathrm{I}$ 且无消去叶得到 $\exists x \, P(x) \to P(x)$，${\to}\mathrm{E}$ 得出 $\bot$。根是 ${\exists}\mathrm{E}^1$，其以左部分为大前提、右部分为小前提，推出 $\bot$。变量 $x$ 在 $\bot$ 中不是自由的，且小前提的其他开放假设是句子 $\chi$。
:::

::: solution exr:henk-numerals
闭项是$S^n(0)$，其中$n \geq 0$。若$m \neq n$，则$\nvdash S^m(0) = S^n(0)$，因为该等式在$\mathbb{N}$中为假。因此每个类恰好含一个项，且$[S^n(0)] \mapsto n$是双射。它把$0^{\mathfrak{A}}$送到$0$，把$S^{\mathfrak{A}}([S^n(0)]) = [S^{n + 1}(0)]$送到$n + 1$，所以它是同构。句子$\forall x \, \neg (S(x) = 0)$在$\mathbb{N}$中为真。在$\{S(S(0)) = 0\}$的项模型中，元素$[S(0)]$满足$S^{\mathfrak{A}}([S(0)]) = [S(S(0))] = [0]$，所以该句子为假。
:::

::: solution exr:henk-witness-semantic
设$\mathfrak{B}_0 = \mathfrak{B}$。给定$\mathfrak{B}_n$到$\mathcal{L}_n$的一个扩张，解释$\mathcal{L}_n$的每个新见证项$c_\sigma$，用于句子$\sigma = \exists x \, \varphi$。如果$\mathfrak{B}_n \models \sigma$，就选一个元素$a$，使$\varphi$成立，并让$c_\sigma$命名它。否则让$c_\sigma$命名任意一个元素。由替换引理，$\varphi[c_\sigma/x]$在$\mathfrak{B}_{n + 1}$中成立，当且仅当$\varphi$在$c_\sigma$的值处成立。因此$\sigma$的见证公理在$\mathfrak{B}_{n + 1}$中成立。这些扩张的并是$\mathfrak{B}^{+}$，每个$\mathcal{L}_n$的句子在其中保持真值不变。该证明为每个见证项选一个元素；当论域不可数时，这需要选择公理。它从$T$的一个模型出发，而模型的存在正是完备性定理需要证明的。
:::

::: solution exr:henk-no-witness
$T^{*}$是一致的，因为$\mathfrak{B}$是它的模型（@cor:fnd-consistent-if-model）。如果$\sigma \notin T^{*}$，那么$\neg \sigma$在$\mathfrak{B}$中为真，所以$\neg \sigma \in T^{*}$而$T^{*} \cup \{\sigma\}$是不一致的。$\exists x \, P(x)$在$\mathfrak{B}$中为真，因为$1 \in P^{\mathfrak{B}}$。唯一能作见证项的闭项是$c$，而$P(c)$在$\mathfrak{B}$中为假。唯一可能的见证项是$c$，而$\exists x \, P(x) \to P(c)$在$\mathfrak{B}$中为假，所以$T^{*}$推不出它。
:::

::: solution exr:henk-equational
对$E$的每个等式$t = u$，$E \vdash t = u$，所以由@prop:henk-well-defined的第3部分得$\mathfrak{A}_E \models t = u$。因此$\mathfrak{A}_E \models E$。若$E \models t = u$，则$\mathfrak{A}_E \models t = u$，由第3部分得$E \vdash t = u$。对非原子的句子$\sigma$，在$\mathfrak{A}_E$中为真不一定推出$E \vdash \sigma$。对语言$\{c\}$中的$E = \varnothing$，项模型只有一个元素，所以$\forall x \, \forall y \, (x = y)$在其中为真。但$\nvdash \forall x \, \forall y \, (x = y)$；这由可靠性和一个有两个元素的模型可得。
:::

::: solution exr:henk-compute
对第一组，深度$3$太小：$f^5(c)$的深度是$5$，而`Closure`返回错误。在深度$5$处有一个类：$f^5(c) = f^2(f^3(c))$和$f^3(c) = c$给出$f^2(c) = c$，加上$f^3(c) = c$，就得到$f(c) = c$。对第二组，在深度$1$处有四个类：$\{a, g(a, b)\}$、$\{b, g(a, a)\}$、$\{g(b, a)\}$和$\{g(b, b)\}$。在深度$3$处，这$1446$个项归成$256$个类。决策函数取$d$，作为$t$、$u$和$E$各项中的最大深度，并调用`Closure`和`Same`。若答案为否，它返回`Structure`；`Value`使$E$的每个等式两边取值相同，而使$t$和$u$取值不同。
:::

::: solution exr:henk-truth-lemma-fails
唯一的闭项是$c$，所以$\mathfrak{A}_{T^{*}}$有一个元素$[c]$，而$P^{\mathfrak{A}}$是空的，因为$P(c) \notin T^{*}$。$\exists$的情形不成立，因为@prop:henk-maximal-properties的第7部分从右推左不成立。$\sigma = \exists x \, P(x)$在$T^{*}$中，但在项模型中为假。$\tau = \forall x \, \forall y \, (x = y)$在项模型中为真，在$T^{*}$中不为真，因为$\mathfrak{B}$有两个元素。
:::

::: solution exr:henk-compactness
1. 从$T$推导出$\bot$的过程仅有有限个开放前提，这些前提构成$T$的一个有限子集，并能推导出$\bot$。
2. 每个有限子集都有一个模型，因此由@cor:fnd-consistent-if-model可知它是一致的。由第1部分可知，$T$是一致的，并且由@thm:henk-model-existence可知它有一个模型。
3. 设$T' = T \cup \{\lambda_n : n \geq 1\}$。取决于$T'$的任一有限子集都包含在某个$T \cup \{\lambda_1, \dots, \lambda_N\}$中，其中$N$为某个自然数；而$T$的一个至少有$N$个元素的模型就是它的模型，依据是@prop:fol-at-least-n。由第2部分，$T'$有模型；由@prop:fol-at-least-n的第3部分，这个模型是无限的。
:::

::: solution exr:henk-no-equality
设$T^{*}$是极大一致的亨金理论。论域是$\mathcal{L}^{+}$的闭项集合，其中$c^{\mathfrak{A}} = c$，$f^{\mathfrak{A}}(t_1, \dots, t_n) = f(t_1, \dots, t_n)$，而$R^{\mathfrak{A}}$是满足$R(t_1, \dots, t_n) \in T^{*}$的元组集合。这里不需要验证定义是良定义的，所以不需要@prop:henk-congruence，$t^{\mathfrak{A}} = t$立即成立，真值引理中也不再有等式的情形。语言$\mathcal{L}^{+}$有无穷多个见证项，分别对应句子$\exists x \, P(x)$、$\exists x \, (P(x) \wedge P(x))$等，并且每个见证项都是不同的元素。所以论域是无限的。给定结构$\mathfrak{B}$，令$\mathfrak{B}'$把每个元素复制两份，每个关系在副本上成立当且仅当它在原元素上成立。由结构归纳，在把副本对应到原元素的赋值下，$\mathfrak{B}$和$\mathfrak{B}'$满足相同的无等式公式。结构$\mathfrak{B}'$永远不会恰好有一个元素，所以没有无等式的句子能说“至多有一个元素”。
:::

::: solution exr:henk-free-variables
对在$\Gamma$或$\varphi$中自由的每个变量$x$，取一个新常量$c_x$，并用$\psi'$表示把$\psi$中每个自由的$x$替换为$c_x$所得的式子。那么$\Gamma' \models \varphi'$。较大语言的结构若满足$\Gamma'$，则由替换引理，它在指派$s(x) = c_x^{\mathfrak{A}}$下满足$\Gamma$，因而在$s$下满足$\varphi$，从而$\varphi'$。较大语言是可数的，所以由@thm:henk-completeness可从$\Gamma'$中有限多个$\gamma'_1, \dots, \gamma'_k$推出$\varphi'$。由${\to}\mathrm{I}$，$\vdash \gamma'_1 \to (\cdots \to (\gamma'_k \to \varphi') \cdots)$。由@lem:henk-new-constant，把每个$c_x$替换为推导中不出现的变量$z_x$。然后在每个$z_x$上使用${\forall}\mathrm{I}$，并用项$x$使用${\forall}\mathrm{E}$，就回到$\vdash \gamma_1 \to (\cdots \to \varphi)$。项$x$是可代入的，因为$z_x$只出现在$x$曾自由出现的位置。最后，用$\gamma_1, \dots, \gamma_k$使用${\to}\mathrm{E}$得$\Gamma \vdash \varphi$。
:::

::: solution exr:henk-henkin
每一步最多增加两个句子，因此$T_n$只用了有限个$d_k$。公式$\varphi$也是有限的，所以存在一个未用到的$d_k$。如果$T_n \cup \{\exists x \, \varphi\}$是一致的，那么根据@lem:henk-one-witness，$T_n \cup \{\exists x \, \varphi, \exists x \, \varphi \to \varphi[d_k/x]\}$也是一致的，且该集合能推出$\varphi[d_k/x]$。因此$T_{n + 1}$是一致的。这个并集也是一致的，并且按@thm:psc-lindenbaum所述是极大的。它是一个亨金理论：句子$\exists x \, \varphi$就是某个$\sigma_n$。如果它被加入了，那么对某个$d_k$也加入了$\varphi[d_k/x]$。如果没有加入，那么$\neg \exists x \, \varphi \in T^{*}$，于是$T^{*} \vdash \exists x \, \varphi \to \varphi[d_0/x]$。在这个变体中，见证词并不事先与句子绑定，而且语言在构造开始前就已固定。
:::

::: solution exr:henk-godel
设$A$为句子$\varphi(t_i, t_{i + 1})$（其中$i \geq 0$）的集合，把它们看作命题公式，并以原子句子为命题变元。$A$的任意有限子集都包含在某个$n$的合取式中；该合取式是可满足的，所以根据@thm:psc-compactness，存在赋值$v$使$A$中的句子全部为真。设$\mathfrak{A}$的论域为$\mathbb{N}$，其中$t_i$指代$i$，$c = t_0$指代$0$，并且$R^{\mathfrak{A}}$由使$v$在$R(t_{i_1}, \dots, t_{i_m})$中为真的那些元组$(i_1, \dots, i_m)$组成。于是$t_i$中的每个原子句子取$v$赋予它的真值；由归纳法，每个不含量词的句子也是如此。对每个$i$，$\varphi(t_i, t_{i + 1})$为真，因此$i$以元素$i + 1$作为$\exists y$的见证，并且$\mathfrak{A} \models \sigma$。
:::

::: solution exr:henk-hintikka
设论域为闭项的集合，每个项都指代它自身；令$R^{\mathfrak{A}}$为由满足$R(t_1, \dots, t_n) \in H$的元组组成的集合。对连接词和量词的数量作归纳证明：若$\sigma \in H$，则$\mathfrak{A} \models \sigma$；若$\neg \sigma \in H$，则$\mathfrak{A} \not\models \sigma$。每一步都用到定义中的某一个条件。真值引理用到@prop:henk-maximal-properties的第1部分、对$\vdash$的封闭性，以及第3部分，即$T^{*}$判定每个句子。Hintikka 集不具备这些性质。正因如此，关于它的引理对$\sigma$和$\neg \sigma$各自只给出一个方向，而没有“当且仅当”。
:::
