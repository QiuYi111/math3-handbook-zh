---
title: 带布尔值的公理
---

设$\sigma$和$\tau$是@ex:fpax-membership的名称。所有满足$x \ne \sigma$的$x \in \tau$组成的集合是什么？在$a$中它是$\{\emptyset\}$，在$b$中它是$\{1\}$。必须有一个名称同时代表这两个集合。我们保留$\tau$的每一项，并把它的值变小。项$(\emptyset, 1)$取得值$1 \wedge \lVert \emptyset \ne \sigma \rVert = a$，而$(\check{1}, b)$取得$b \wedge \lVert \check{1} \ne \sigma \rVert = b \wedge b = b$。这个名称是$\{(\emptyset, a), (\check{1}, b)\}$，它在两个世界中都正确。有了这样的名称，本节将证明ZFC的每个公理的值都是$1$。我们先说明值$1$有什么用。

## 导数保持值

::: theorem thm:fpax-boolean-soundness (布尔值的正确性)
设$\Gamma$是一组公式，设$\Gamma \vdash \varphi$是第12.3节的规则。在每个自由变量的位置放一个$\mathbb{B}$-名。如果$z \in \mathbb{B}$对每个$\psi \in \Gamma$都满足$z \le \lVert \psi \rVert$，那么$z \le \lVert \varphi \rVert$。特别地，如果每个$\psi \in \Gamma$的值都是$1$，那么$\varphi$的值是$1$。
:::

::: proof
我们对推导进行归纳，对所有$z$以及所有名称的选择同时考虑，每条规则对应一个情况。

*ax.* 公式$\varphi$在$\Gamma$中。

*impI.* 元素$z \wedge \lVert \varphi \rVert$位于$\Gamma, \varphi$中所有公式的值以下，所以它位于$\lVert \psi \rVert$以下。现在使用@eq:fpax-implies。

由$z \le (\lVert \varphi \rVert \Rightarrow \lVert \psi \rVert)$和$z \le \lVert \varphi \rVert$得$z = z \wedge \lVert \varphi \rVert \le \lVert \psi \rVert$。

*raa.* 元素$z \wedge \neg \lVert \varphi \rVert$位于$\Gamma, \neg \varphi$中所有公式的值以下。所以它位于$\lVert \bot \rVert = 0$以下。因此$z \le \lVert \varphi \rVert$。

*allI.* 设$\tau$为任意名称，把它放在新变量$x$的位置。公式$\Gamma$中不含$x$，所以它们的值不变。假设给出$z \le \lVert \varphi(\tau) \rVert$。所以$z$位于对所有$\tau$的交以下。

*allE.* 交$\lVert \forall x\, \varphi(x) \rVert$位于$\lVert \varphi(\tau) \rVert$以下，其中$\tau$是变量$y$处的名称。

*eqI.* 这是@prop:fpax-bvm-equality的第一部分。

*eqE.* 设$\sigma$和$\tau$分别为$x$和$y$的名称。则$z \le \lVert \sigma = \tau \rVert \wedge \lVert \varphi(\sigma) \rVert \le \lVert \varphi(\tau) \rVert$由命题第6部分得出。
:::

证明仅使用等式法则，而不依赖名称的任何性质。解答中@chk:fpax-syntax处的Lean代码将该定理以这种一般形式呈现，包含相同的八种情况。

在ZFC中，名称构成一个类，不存在单一函数$\varphi \mapsto \lVert \varphi \rVert$。因此该定理是一个纲领：对于每一个你写出的推导过程，ZFC都能证明该命题。在类型论中，名称构成下一个宇宙中的一个类型，且对所有公式都有一个定理。

::: corollary cor:fpax-independence (布尔值上的独立性)
设$\varphi$是集合论的一个命题。假设ZFC能证明：存在一个完备布尔代数$\mathbb{B}$，使得$\lVert \varphi \rVert \ne 1$在$\mathbf{V}^{\mathbb{B}}$中。若ZFC一致，则ZFC不能证明$\varphi$。
:::

::: proof
假设能从ZFC导出$\varphi$。这个推导只用到有限多个公理。在ZFC中进行论证。由假设，存在一个$\mathbb{B}$，满足$\lVert \varphi \rVert \ne 1$。由下文的@thm:fpax-bvm-zfc，这有限多个公理每个的值都是$1$。由@thm:fpax-boolean-soundness得$\lVert \varphi \rVert = 1$。所以ZFC证明了一个矛盾。
:::

在@thm:fnam-consistency中，有限个公理得到一个可数传递模型$M$，我们需要反射、坍缩和泛型滤子。这里不出现任何模型，连ZFC有限部分的模型也不出现。代价是，一个陈述不再“为真”，它只有一个值。

## 核对名字

对于一个集合$x$，令$\check{x} = \{(\check{y}, 1) : y \in x\}$。这些名字把$\mathbf{V}$中的集合带入$\mathbf{V}^{\mathbb{B}}$。

::: lemma lem:fpax-check (名字的核对值)
设$\varphi(x_1, \dots, x_n)$为一个$\Delta_0$公式，设$x_1, \dots, x_n$为集合。若$\varphi(x_1, \dots, x_n)$成立，则$\lVert \varphi(\check{x}_1, \dots, \check{x}_n) \rVert = 1$。若不成立，则值为$0$。
:::

::: proof
对于$x = y$，我们对较大的秩进行归纳。设$z \in x$。$\check{z} \in \check{y}$的值是$\lVert \check{z} = \check{w} \rVert$与$w \in y$的并。由归纳假设，它们分别是$0$或$1$，且$1$恰好当$w = z$时成立。因此，当$x \subseteq y$成立时$\check{x} \subseteq \check{y}$的值为$1$，否则为$0$。这就证明了对$x = y$的结论，进而证明了对$x \in y$的结论。元素$0$和$1$在$\Rightarrow$下封闭，而量词$\forall u \in \check{x}$是满足$u \in x$的名字$\check{u}$的并中取交，由@lem:fpax-bounded可得。
:::

## 每个公理的值都是 1

::: theorem thm:fpax-bvm-zfc (在布尔值模型中的ZFC)
对于 ZFC 的每个公理$\varphi$，ZFC 证明：对每个满足$0 \ne 1$的完备布尔代数$\mathbb{B}$，$\lVert \varphi \rVert = 1$在$\mathbf{V}^{\mathbb{B}}$中成立。
:::

这是一个模式：每条公理对应一个定理。要证明“存在$x$满足$\psi(x)$”的值为$1$，只需找到一个名字$\rho$，使得$\lVert \psi(\rho) \rVert = 1$。对于“若$\varphi$，则$\psi$”，我们证明$\lVert \varphi \rVert \le \lVert \psi \rVert$。由@thm:fpax-boolean-soundness，我们可以使用已证结论的逻辑推论。初次阅读时可先看分离、幂集和替换。

::: proof
*扩张性。* 设$\sigma, \tau$为名称，且设$c = \lVert \forall x\, (x \in \sigma \leftrightarrow x \in \tau) \rVert$。对于$(\pi, a) \in \sigma$，我们有$c \wedge a \le c \wedge \lVert \pi \in \sigma \rVert \le \lVert \pi \in \tau \rVert$。所以$c \le \lVert \sigma \subseteq \tau \rVert$，同样地$c \le \lVert \tau \subseteq \sigma \rVert$。因此$c \le \lVert \sigma = \tau \rVert$。

配对。设 $\rho = \{(\sigma, 1), (\tau, 1)\}$。则 $\lVert \xi \in \rho \rVert = \lVert \xi = \sigma \rVert \vee \lVert \xi = \tau \rVert$ 对每个名字 $\xi$ 成立。

分离。设$\sigma$为一个名称，$\varphi(x)$为一个公式，其中可能包含名称。设
$$ \rho = \{(\pi, a \wedge \lVert \varphi(\pi) \rVert) : (\pi, a) \in \sigma\} . $$ {#eq:fpax-separation}
这是一个由$\mathbf{V}$中的替换得到的集合。对于每个名称$\xi$，@prop:fpax-bvm-equality的第6部分给出$\lVert \xi = \pi \rVert \wedge \lVert \varphi(\pi) \rVert = \lVert \xi = \pi \rVert \wedge \lVert \varphi(\xi) \rVert$。因此，$\lVert \xi \in \rho \rVert$是这些$a \wedge \lVert \xi = \pi \rVert \wedge \lVert \varphi(\xi) \rVert$的上确界，且等于$\lVert \xi \in \sigma \rVert \wedge \lVert \varphi(\xi) \rVert$，正如公理所述。

*并集。* 名称是 $\{(\rho, a \wedge b) : (\pi, a) \in \sigma,\ (\rho, b) \in \pi\}$。 计算是 @exr:fpax-union。

*幂集。* 设$\sigma$为一个名称，且设$D = \operatorname{dom}(\sigma)$。思想是：对于$\sigma$的一个子集，只需知道它包含每个$\pi \in D$的值即可。每个函数$\chi: D \to \mathbb{B}$本身也是一个名称，它是所有对$(\pi, \chi(\pi))$的集合。设$\Pi$为所有这些$\chi$对应的对$(\chi, 1)$的集合。对于一个名称$\tau$，令$\chi_\tau(\pi) = \lVert \pi \in \tau \rVert$。我们断言$c = \lVert \tau \subseteq \sigma \rVert$在$\lVert \tau = \chi_\tau \rVert$之下。由其元素的选择可知，$\lVert \chi_\tau \subseteq \tau \rVert = 1$。对于另一个方向，设$(\xi, b) \in \tau$。那么$c \wedge b$在$\xi \in \sigma$和$\xi \in \tau$的值之下。因此它在之下。
$$ \bigvee_{\pi \in D} \lVert \xi = \pi \rVert \wedge \lVert \xi \in \tau \rVert \le \bigvee_{\pi \in D} \lVert \xi = \pi \rVert \wedge \lVert \pi \in \tau \rVert = \lVert \xi \in \chi_\tau \rVert . $$
所以$c \le \lVert \tau \subseteq \chi_\tau \rVert$，命题成立。因为$(\chi_\tau, 1) \in \Pi$，我们得到$\lVert \tau \subseteq \sigma \rVert \le \lVert \tau \in \Pi \rVert$。因此$\Pi$以值$1$包含$\sigma$的所有子集，再由分离公理得到恰好这些子集组成的集合。

*无穷。*“集合$x$是归纳的”（@def:zfc-inductive）可以只用有界量词来表达。由@lem:fpax-check，$\check{\omega}$是归纳的，其值为$1$。

*替换。*我们证明更强的结论：对于名字$\sigma$和公式$\varphi(x, y)$，存在名字$\kappa$，使得
$$ \lVert \forall x \in \sigma\, \bigl( \exists y\, \varphi(x, y) \to \exists y \in \kappa\ \varphi(x, y) \bigr) \rVert = 1 . $$
设$\pi \in \operatorname{dom}(\sigma)$。对所有名字$\tau$，值$\lVert \varphi(\pi, \tau) \rVert$构成$\mathbb{B}$的子集$S_\pi$。对每个$v \in S_\pi$，存在最小的序数$\alpha(\pi, v)$，使得某个层为$\alpha(\pi, v)$的名字给出这个值。在$\mathbf{V}$中使用替换公理，序数$\alpha(\pi, v)$构成一个集合。令$\alpha^*$是高于所有这些序数的序数。层不超过$\alpha^*$的名字构成一个集合，这可以按层递归证明。令$\kappa$是所有满足条件的对$(\tau, 1)$的集合，其中$\tau$如此。那么$S_\pi$中的所有值都来自$\operatorname{dom}(\kappa)$中的名字。所以由@lem:fpax-bounded，$\exists y\, \varphi(\pi, y)$与$\exists y \in \kappa\ \varphi(\pi, y)$的值相同，都是$\bigvee S_\pi$，结论成立。如果$\varphi$是定义在$\sigma$上的函数，那么它的值域是$\kappa$的子集，分离公理给出这个集合。

*基础。*假设$c$是命题“$\sigma$有一个元素，且$\sigma$的每个元素都与$\sigma$相交”的非零值。在满足$c \wedge \lVert \pi \in \sigma \rVert \ne 0$的名字$\pi$中，取层最小的一个。若$\pi$的一个元素在$\sigma$中，就能得到一个层更小、具有同样性质的名字。细节见@exr:fpax-foundation。

*选择。*设$\sigma$是一个名字。由$\mathbf{V}$中的选择公理，存在序数$\lambda$和从$\lambda$到$\operatorname{dom}(\sigma)$上的满射$h$；若$\sigma$为空，就无需做什么。对名字$\pi, \rho$，令$\operatorname{op}(\pi, \rho)$为由三次配对构造的有序对的名字。令$f = \{(\operatorname{op}(\check{\alpha}, h(\alpha)), 1) : \alpha < \lambda\}$。则$f$是$\check{\lambda}$上的函数，其值为$1$。事实上，由@lem:fpax-check，对$\alpha \ne \beta$有$\lVert \check{\alpha} = \check{\beta} \rVert = 0$。每个$\pi \in \operatorname{dom}(\sigma)$都是某个$h(\alpha)$，所以它属于$f$的值域，其值为$1$。由同一引理，$\check{\lambda}$是序数，其值为$1$。因此，命题“每个集合都包含在某个序数在函数下的像中”的值为$1$。由前面的公理可知它蕴含选择公理：设$x$是非空集合的集合，令$f$把序数映到包含$\bigcup x$的集合。然后在每个$y \in x$中选取满足$f(\alpha) \in y$的$\alpha$最小的元素$f(\alpha)$。
:::

::: example ex:fpax-separation (概括的名字)
本节开头，我们为所有满足$x \ne \sigma$的$x \in \tau$组成的集合找到了$\rho = \{(\emptyset, a), (\check{1}, b)\}$。这就是@eq:fpax-separation。作为检验，计算$\lVert \sigma \in \rho \rVert = (a \wedge \lVert \sigma = \emptyset \rVert) \vee (b \wedge \lVert \sigma = \check{1} \rVert) = (a \wedge b) \vee (b \wedge a) = 0$。但$\sigma \in \tau$的值为$b$。公式$x \ne \sigma$去掉了$\sigma$。
:::

## 有没有总是存在一个见证者？

并可以大于它的每个成员。因此，$\lVert \exists x\, \varphi(x) \rVert = 1$并不能立刻说明某个名字$\tau$满足$\lVert \varphi(\tau) \rVert = 1$。但把所有名字放在一起看，这句话成立。

::: lemma lem:fpax-maximum (最大原理)
对于每个公式$\varphi(x)$（其中可能含名字），存在一个$\mathbb{B}$-名字$\tau$，使得$\lVert \varphi(\tau) \rVert = \lVert \exists x\, \varphi(x) \rVert$。
:::

思路是把并拆成互不相交的部分，为每一部分选一个好的名字，再把这些名字拼起来。证明见@exr:fpax-maximum，其中在$\mathbf{V}$里用了选择公理。我们证明 ZFC 或 CH 时不需要这个引理。第 5.7 节对关系$\Vdash$有同样的原理。

::: check chk:fpax-bvm-zfc
1. 哪条逻辑规则使用了$\lVert \neg \neg \varphi \rVert = \lVert \varphi \rVert$？如果没有这条定律，这个代数会失去什么？
2. 设$\sigma = \{(\emptyset, a)\}$。列出代数和$\{0, a, b, 1\}$上的四个名字$\chi: \operatorname{dom}(\sigma) \to \mathbb{B}$。其中哪一个满足$\lVert \chi \subseteq \sigma \rVert = 1$？
3. 在替换的证明中，为何要取最小序数而不是一个名称？
4. 一个学生说：“@cor:fpax-independence证明了 ZFC 是一致的，因为$\lVert \bot \rVert = 0 \ne 1$。”错在哪里？
:::
