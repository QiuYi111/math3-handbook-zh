---
title: 无选择的模型
---

列出表格各行$a_0, a_1, a_2, \dots$，每行对应一个自然数。假设第$0$行从$1$开始，第$1$行从$0$开始，除此之外我们一无所知。现在交换这两行中的数字$0$和$1$。对$M$来说，新表与旧表一样好。行的*集合*根本没有改变，但*列表*$0 \mapsto a_0,\ 1 \mapsto a_1, \dots$改变了。所以，只承认这种交换看不出差别的人会知道这些行的集合，却不知道它的列表。本节把这一想法变成ZF的模型$N$。在$N$中，选择公理不成立。

本节比前面的章节更难。初次阅读时，先不证明@thm:cnch-symmetric-zf，而阅读@thm:cnch-no-choice的证明。

## 自同构会移动名称

回顾第4.8节的内容，偏序集的自同构是保持顺序且$\mathbb{1}$的双射。设$\pi \in M$是$\mathbb{P} \in M$的一个自同构。如果我们对所有条件、所有层次应用它，则会移动一个名称：
$$ \pi \tau = \{(\pi \sigma, \pi(p)) : (\sigma, p) \in \tau\} . $$ {#eq:cnch-action}
这是一个递归定义，它给出了从 $M^{\mathbb{P}}$ 到自身的映射，并具有逆映射 $\tau \mapsto \pi^{-1} \tau$。由于 $\pi(\mathbb{1}) = \mathbb{1}$，我们有 $\pi \check{x} = \check{x}$ 对每个 $x \in M$。

::: lemma lem:cnch-symmetry (对称性引理)
设$\pi \in M$是$\mathbb{P}$的一个自同构，设$G$在$\mathbb{P}$上关于$M$是泛型的。

1. $\pi[G]$在$M$上是泛型的，并且对每个名称$\tau \in M^{\mathbb{P}}$都有$(\pi \tau)_{\pi[G]} = \tau_G$。所以$M[\pi[G]] = M[G]$。
2. 设$\varphi(\bar{x})$为一个公式，设$\bar{\tau}$为$M^{\mathbb{P}}$中的名称。则$p \Vdash \varphi(\bar{\tau})$当且仅当$\pi(p) \Vdash \varphi(\pi \bar{\tau})$。
:::

::: proof
*第一部分.* 在$M$中的自同构把$M$中的稠密集映为$M$中的稠密集，因此$\pi[G]$是泛型的（第4.8节）。对$\tau$的层次作归纳，
$$ (\pi \tau)_{\pi[G]} = \{(\pi \sigma)_{\pi[G]} : (\sigma, p) \in \tau,\ \pi(p) \in \pi[G]\} = \{\sigma_G : (\sigma, p) \in \tau,\ p \in G\} = \tau_G . $$

*第二部分.* 设 $p \Vdash \varphi(\bar{\tau})$，并设 $H$ 是泛型的且满足 $\pi(p) \in H$。则 $G = \pi^{-1}[H]$ 是泛型的，且 $p \in G$ 成立。所以 $\varphi(\bar{\tau}_G)$ 在 $M[G]$ 中成立。由第一部分有 $M[H] = M[G]$ 和 $(\pi \bar{\tau})_H = \bar{\tau}_G$。所以 $\varphi((\pi \bar{\tau})_H)$ 在 $M[H]$ 中成立。反过来用 $\pi^{-1}$。
:::

第4.8节中的硬币交换现在是一个关于真理的陈述：如果$p$对名字$\bar{\tau}$说了一些话，那么$\pi(p)$对移动后的名字也说同样的事。

## 无编号的行

从这里开始 $\mathbb{P} = \operatorname{Fn}(\omega \times \omega, 2)$，而 $g = \bigcup G$是表格。第 $n$行现在是集合 $a_n = \{k : g(n, k) = 1\}$。设 $A = \{a_n : n \in \omega\}$。名字是
$$ \dot{a}_n = \{(\check{k}, \{((n, k), 1)\}) : k \in \omega\} , \qquad \dot{A} = \{(\dot{a}_n, \mathbb{1}) : n \in \omega\} . $$
设$\mathcal{G}$为$\omega$的所有只移动有限多个数的排列组成的集合。它属于$M$。每个$\pi \in \mathcal{G}$都移动一个条件的各行：$\pi(p)$在位置$(\pi(n), k)$处的取值为$p(n, k)$。这是$\mathbb{P}$的一个自同构。$p$的第$n$行是$\pi(p)$的第$\pi(n)$行。所以
$$ \pi \dot{a}_n = \dot{a}_{\pi(n)} , \qquad \pi \dot{A} = \dot{A} . $$

::: example ex:cnch-list-name (集合不变，列表变动)
让 $\pi$ 交换 $0$ 和 $1$。名称 $\dot{A}$ 在交换前后保持不变。现在看名称 $\dot{\ell} = \{(\operatorname{op}(\check{n}, \dot{a}_n), \mathbb{1}) : n \in \omega\}$，它的值是列表 $n \mapsto a_n$。名称 $\pi \dot{\ell}$ 的条目是 $(\operatorname{op}(\check{0}, \dot{a}_1), \mathbb{1})$，其值是一个以 $a_1, a_0, a_2, a_3$ 开头的列表。如果 $\pi$ 交换另外两个数 $n$ 和 $n'$，那么该名称也会被移动。因此，没有任何有限个我们保持不变的行能够将该列表固定在原位。
:::

对于有限集合$E \subseteq \omega$，设$\operatorname{fix}(E)$为$\pi \in \mathcal{G}$的群，对每个$n \in E$满足$\pi(n) = n$。

::: definition def:cnch-symmetric (遗传对称名称)
如果对每个$\pi \in \operatorname{fix}(E)$都有$\pi \tau = \tau$，则有限集合$E \subseteq \omega$是名称$\tau \in M^{\mathbb{P}}$的一个*支撑*。如果有支撑，并且每个$\sigma \in \operatorname{dom}(\tau)$都是遗传对称名称，则名称$\tau$是**遗传对称名称**。设$\mathrm{HS}$为$M$中这类名称的类。$M[G]$的**对称子模型**是
$$ N = \{\tau_G : \tau \in \mathrm{HS}\} . $$
:::

@fig:cnch-symmetry展示了一个有两行的支撑。以它为支撑的名称可以逐一谈论第$0$行和第$1$行。对于其他行，它只能说出对所有这些行以同样方式成立的内容。

::: figure fig:cnch-symmetry {fig=f9-cnch-symmetry width=0.9}
新实数的行。支撑集$E = \{0, 1\}$用阴影标出。排列$\pi \in \operatorname{fix}(E)$交换第$3$行和第$5$行。以$E$为支撑的名称在交换后保持不变。
:::

::: lemma lem:cnch-hs (HS 中的名字)
1. 如果$E$是$\tau$和$\pi \in \mathcal{G}$的支撑，那么$\pi[E]$是$\pi \tau$的支撑。如果$\tau \in \mathrm{HS}$，那么$\pi \tau \in \mathrm{HS}$。
2. 对于$x \in M$和$n \in \omega$，名字$\check{x}$、$\dot{a}_n$和$\dot{A}$都在$\mathrm{HS}$中，它们的支撑分别是$\emptyset$、$\{n\}$和$\emptyset$。
3. 如果$\sigma, \tau \in \mathrm{HS}$分别以$E$和$F$为支撑，那么$E \cup F$是$\operatorname{up}(\sigma, \tau)$和$\operatorname{op}(\sigma, \tau)$的支撑，而且这些名字都在$\mathrm{HS}$中。

所以$M \subseteq N \subseteq M[G]$，并且$A \in N$。集合$N$是传递的。
:::

::: proof
*第1部分.* 设$\rho \in \operatorname{fix}(\pi[E])$。则$\pi^{-1} \rho \pi \in \operatorname{fix}(E)$，所以$\pi^{-1} \rho \pi \tau = \tau$和$\rho (\pi \tau) = \pi \tau$。第二个结论由对层级的归纳得到，因为$\operatorname{dom}(\pi \tau) = \{\pi \sigma : \sigma \in \operatorname{dom}(\tau)\}$。

*第2部分.* 这由$\pi \check{x}$、$\pi \dot{a}_n$和$\pi \dot{A}$的公式得出，同样是对层级作归纳。

*第3部分.* 我们有$\pi \operatorname{up}(\sigma, \tau) = \operatorname{up}(\pi \sigma, \pi \tau)$，$\operatorname{op}$也一样。如果$\pi$固定$E \cup F$，那么它固定$E$和$F$。

一个满足$\tau \in \mathrm{HS}$的$\tau_G$是满足$\sigma \in \operatorname{dom}(\tau) \subseteq \mathrm{HS}$的$\sigma_G$。所以$N$是传递的。
:::

## 在对称模型中，ZF 成立。

我们需要$N$中真值的强迫定理。对于$\mathrm{HS}$中的名字$\bar{\tau}$，$p \Vdash_N \varphi(\bar{\tau})$表示：对每个满足$p \in G$的一般$G$，命题$\varphi(\bar{\tau}_G)$在这个$G$的模型$N$中为真。

::: lemma lem:cnch-truth-n (对称模型的强迫)
设$\varphi(\bar{x})$为一个公式，设$\bar{\tau}$为$\mathrm{HS}$中的名字。

1. $\varphi(\bar{\tau}_G)$在$N$中为真，当且仅当存在$p \in G$满足$p \Vdash_N \varphi(\bar{\tau})$。
2. 对$\varphi$而言，关系$\Vdash_N$可在$M$中定义。
3. 如果$\pi \in \mathcal{G}$，那么$p \Vdash_N \varphi(\bar{\tau})$当且仅当$\pi(p) \Vdash_N \varphi(\pi \bar{\tau})$。
:::

::: proof
*第1部分和第2部分.* 类$\mathrm{HS}$可在$M$中通过按名字的层级递归来定义。只需修改@def:fnam-star的第5条：对于$\forall x\, \varphi(x)$，对每个$\tau \in \mathrm{HS}$询问$p \Vdash^* \varphi(\tau)$。关于$=$和$\in$的各条只用到给定名字的域中的名字，而这些名字在$\mathrm{HS}$中。因此这些条款保持不变。@lem:fnam-star-truth的证明可以逐字照搬。量词这一步用到：模型的元素就是第5条中那些名字的取值。这对$N$和$\mathrm{HS}$都成立。然后，@thm:fnam-truth和@thm:fnam-definability的证明给出第1部分和第2部分。

*第3部分.* 重复@lem:cnch-symmetry第2部分的证明。由@lem:cnch-hs的第1部分，$\pi$把$\mathrm{HS}$映满$\mathrm{HS}$。所以$\{\tau_G : \tau \in \mathrm{HS}\} = \{(\pi \tau)_{\pi[G]} : \tau \in \mathrm{HS}\}$，滤子$G$和$\pi[G]$给出同一个模型$N$。
:::

::: theorem thm:cnch-symmetric-zf (对称模型满足 ZF)
$N$是 ZF 的可数传递模型。
:::

::: proof
我们沿用@thm:fnam-zfc的证明，检查其中每个名字都能取在$\mathrm{HS}$中。外延公理和基础公理成立，因为$N$是传递的；无穷公理成立，因为$\omega \in M \subseteq N$。配对公理由$\operatorname{up}(\sigma, \tau)$得到。对其余公理，设$\tau, \bar{\rho} \in \mathrm{HS}$，并取$E$为它们共用的一个支撑，即它们各自支撑的并。注意$\pi \in \operatorname{fix}(E)$给出$\pi \tau = \tau$，因此$\sigma \in \operatorname{dom}(\tau)$推出$\pi \sigma \in \operatorname{dom}(\tau)$。

*并集.* 设$\nu = \{(\rho, \mathbb{1}) : \rho \in \operatorname{dom}(\sigma) \text{ for some } \sigma \in \operatorname{dom}(\tau)\}$。如果$\pi \in \operatorname{fix}(E)$，那么$\pi \rho \in \operatorname{dom}(\pi \sigma)$且$\pi \sigma \in \operatorname{dom}(\tau)$。所以$E$是$\nu$的支撑，并且$\nu \in \mathrm{HS}$。和前面一样，$\bigcup \tau_G \subseteq \nu_G$。

*分离.* 设
$$ \nu = \{(\sigma, p) \in \operatorname{dom}(\tau) \times \mathbb{P} : p \Vdash_N \sigma \in \tau \wedge \varphi(\sigma, \bar{\rho})\} . $$
设$\pi \in \operatorname{fix}(E)$且$(\sigma, p) \in \nu$。由@lem:cnch-truth-n的第3部分，$\pi(p) \Vdash_N \pi \sigma \in \tau \wedge \varphi(\pi \sigma, \bar{\rho})$，因为$\pi$固定$\tau$和$\bar{\rho}$。所以$(\pi \sigma, \pi(p)) \in \nu$。对$\pi^{-1}$也一样，于是$\pi \nu = \nu$。因此$\nu \in \mathrm{HS}$。引理的第1部分给出$\nu_G = \{x \in \tau_G : \varphi(x, \bar{\rho}_G) \text{ is true in } N\}$，如同$M[G]$的证明中那样。

*幂集.* 设$S \in M$是所有满足$\mu \subseteq \operatorname{dom}(\tau) \times \mathbb{P}$的$\mu \in \mathrm{HS}$组成的集合，并设$\nu = S \times \{\mathbb{1}\}$。对于$\pi \in \operatorname{fix}(E)$和$\mu \in S$，有$\pi \mu \in S$。所以$E$是$\nu$的支撑，并且$\nu \in \mathrm{HS}$。设$x \in N$满足$x \subseteq \tau_G$，并设$x = \rho_G$满足$\rho \in \mathrm{HS}$。这个名字
$$ \mu = \{(\sigma, p) \in \operatorname{dom}(\tau) \times \mathbb{P} : p \Vdash_N \sigma \in \rho\} $$
以$E$与$\rho$的一个支撑的并为支撑，这由分离的论证得到。所以$\mu \in S$，并且和前面一样$\mu_G = x$。因此$x \in \nu_G$。

*替换.* 假设对于每个$x \in \tau_G$，恰有一个$y \in N$使$\varphi(x, y, \bar{\rho}_G)$在$N$中为真。在$M$中有一个具备这一性质的集合$S_0 \subseteq \mathrm{HS}$：如果对某个$\mu \in \mathrm{HS}$有$\sigma \in \operatorname{dom}(\tau)$、$p \in \mathbb{P}$和$p \Vdash_N \varphi(\sigma, \mu, \bar{\rho})$，那么对某个$\mu \in S_0$也有这个性质。这像前面一样由$M$中的替换得到。设$S = \{\pi \mu : \pi \in \mathcal{G},\ \mu \in S_0\}$且$\nu = S \times \{\mathbb{1}\}$。那么$\emptyset$是$\nu$的支撑，并且$\nu \in \mathrm{HS}$。如同$M[G]$的证明中那样，集合$y$中的每一个都在$\nu_G$中。
:::

选择在哪里止步？在$M[G]$的证明中，我们把$\operatorname{dom}(\tau)$列在$M$中，并为这个值的列表写了一个名字。在这个名字里，每个$\sigma \in \operatorname{dom}(\tau)$都有自己的编号。置换会移动$\sigma$，但不动它的编号。所以这个名字通常没有支撑。

## 没有新实数的列表

这个论证表明有一个名字是坏的。它还没有表明$N$列不出名单。为此我们需要对称引理。

::: theorem thm:cnch-no-choice (科恩：对称模型中选择公理不成立)
在$N$中，集合$A$是无穷的，并且不存在从$\omega$到$A$的单射。所以选择公理在$N$中不成立。$N$的全部实数组成的集合不能在$N$中被良序。
:::

::: proof
由@lem:cnch-rows，集合$a_n$两两不同。所以$A$是无穷的。

假设$f \in N$是从$\omega$到$A$的单射。设$f = \dot{f}_G$满足$\dot{f} \in \mathrm{HS}$，并设$E$是$\dot{f}$的一个支撑。因为$E$是有限的，而$f$有无穷多个值，所以存在$m \in \omega$和$n \notin E$满足$f(m) = a_n$。由@lem:cnch-truth-n的第1部分，存在条件$q \in G$满足
$$ q \Vdash_N \text{"} \dot{f} \text{ is a function and } \dot{f}(\check{m}) = \dot{a}_n \text{"} . $$
条件$q$是有限的。所以存在一个$n' \notin E$满足$n' \ne n$，使得$q$中的第$n'$行是空的。设$\pi \in \mathcal{G}$交换$n$和$n'$。那么$\pi \in \operatorname{fix}(E)$，所以$\pi \dot{f} = \dot{f}$。引理的第3部分给出
$$ \pi(q) \Vdash_N \text{"} \dot{f} \text{ is a function and } \dot{f}(\check{m}) = \dot{a}_{n'} \text{"} . $$

*条件$q$和$\pi(q)$是相容的。* 除$n$和$n'$外，它们在所有行上都相等。第$n$行在$\pi(q)$中是空的，因为第$n'$行在$q$中是空的。第$n'$行在$q$中是空的。所以$r = q \cup \pi(q)$是一个函数，并且同时延拓二者。

设$H$是一个满足$r \in H$的一般滤子。在$H$的对称模型中，$\dot{f}$在$m$处的值既等于$H$的表的第$n$行，又等于第$n'$行。但这两行不同。这个矛盾表明$f$不存在。

如果选择公理在$N$中成立，那么$A$在$N$中会有一个良序，而一个无穷良序集有一个从$\omega$到它的单射。如果$N$的全部实数有一个良序，那么$A$也会有一个良序，因为$A \subseteq \mathcal{P}(\omega)$。
:::

若不存在从$\omega$到$X$的单射，则称集合$X$为**戴德金有限集**。每个有限集都是戴德金有限集。在 ZFC 中反过来也成立。在 ZF 中可以失败，$A$就是一个例子。假设在$N$中每个*可数*的非空集合族都有选择函数。那么我们可以对每个$n$选取一个从$n$到$A$的单射，并把这些有限列表首尾相接写下去。去掉重复后，这会得到一个从$\omega$到$A$的单射。所以即使在$N$中，可数选择也不成立。

::: corollary cor:cnch-ac (选择公理独立于 ZF)
若ZF一致，则ZF既不能证明选择公理，也不能证明其否定。
:::

::: proof
由@thm:gchl-consistency，ZFC 相容。所以 ZF 不能证明选择公理的否定。假设 ZF 证明了选择公理。该证明用到了 ZF 公理的有限列表$\Delta$。对$\Delta$中公理证明@thm:cnch-symmetric-zf的过程，以及证明@thm:cnch-no-choice的过程，用到了$M$中 ZFC 的有限多条公理。由@thm:absm-ctm，存在这些公理的可数传递模型$M$。在其对称模型$N$中，$\Delta$的所有公理都成立，而选择公理不成立。这是荒谬的。所以 ZFC 证明了一个矛盾，与第一句话相悖。
:::

::: pitfall
在$M[G]$中，集合$A$是可数的：列表$n \mapsto a_n$就列出了它。在$N$中，它是不可数的，因为不存在这样的列表。但它在$N$中并不“大”。没有无限可数集合能包含在它之中。在没有选择公理的模型中，集合的大小并非全都可比较。
:::

::: check chk:cnch-symmetric
1. 让$\pi$交换$0$和$1$，并设$q = \{((0, 0), 1), ((1, 0), 0), ((2, 5), 1)\}$。求$\pi(q)$。$q$和$\pi(q)$相容吗？为什么这对@thm:cnch-no-choice的证明没有问题？
2. 给出名称 $\operatorname{up}(\dot{a}_2, \dot{a}_7)$ 和 $\{(\dot{a}_n, \mathbb{1}) : n \ge 3\}$ 的最小支撑集。
3. $\{a_n : n \text{ is even}\}$是否等于$\tau = \{(\dot{a}_n, \mathbb{1}) : n \text{ is even}\}$的$\tau_G$？这个名称有支撑吗？
4. 假设在@def:cnch-symmetric中我们只允许支持集$E = \emptyset$。名称$\dot{A}$仍然具有继承对称性吗？
:::
