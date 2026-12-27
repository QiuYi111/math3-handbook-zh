---
title: 有界公式
---

上一节的检验需要“$x \subseteq y$”或“$f$是$A$的选择函数”在$M$和$\mathbf{V}$中意义相同。现在我们对某一类形式的所有公式统一证明这一点。

::: definition def:absm-absolute (绝对公式)
设$M \subseteq N$为类。公式$\varphi(x_1, \dots, x_n)$是$M, N$的**绝对公式**，如果对所有$a_1, \dots, a_n \in M$，
$$ \varphi^M(a_1, \dots, a_n) \iff \varphi^N(a_1, \dots, a_n) . $$
如果仅成立从$M$到$N$的蕴含，则$\varphi$是*向上绝对*的。如果仅成立从$N$到$M$的蕴含，则它是*向下绝对*的。对于$N = \mathbf{V}$，我们说它是“对$M$绝对的”。

设 $F$ 是由公式 $\psi(\bar{x}, y)$ 给出的类函数。$F$ 对于 $M$ 是*绝对的*，如果对 $F$ 的定义域中所有 $\bar{a} \in M$ 都有 $F(\bar{a}) \in M$，并且 $\psi$ 对于 $M$ 是绝对的。
:::

“对$M$绝对”在F3中等同于“$M$在$\varphi$上反射”（@def:cum-reflects）。

## 有界量词

::: definition def:absm-delta-zero ($\Delta_0$ 公式)
集合论的**$\Delta_0$公式**，或称*有界公式*，按以下规则构建。

1. 原子公式$x \in y$和$x = y$是$\Delta_0$。
2. 如果 $\varphi$ 和 $\psi$ 是 $\Delta_0$ 公式，那么 $\neg \varphi$、$\varphi \wedge \psi$、$\varphi \vee \psi$、$\varphi \to \psi$ 和 $\varphi \leftrightarrow \psi$ 也是。
3. 如果$\varphi$是$\Delta_0$，$x$和$y$是不同的变量，那么$\exists x\, (x \in y \wedge \varphi)$和$\forall x\, (x \in y \to \varphi)$都是$\Delta_0$。我们将其写作$\exists x \in y\ \varphi$和$\forall x \in y\ \varphi$。
:::

F2 在算术方面有相同的概念，其界限为 $x < y$（@def:pa-delta-zero）。

::: theorem thm:absm-delta-zero ($\Delta_0$公式是绝对的)
设$M$是一个传递类，$\varphi$是一个$\Delta_0$公式，则$\varphi$对$M$是绝对的。
:::

这是一个模式，每项$\varphi$对应一个定理。它的证明不使用任何关于集合的公理。

::: proof
我们对$\varphi$进行归纳。原子公式等于其相对化形式。如果$\varphi$和$\psi$对于$M$是绝对成立的，那么$\neg \varphi$、$\varphi \wedge \psi$及其他组合也都是绝对成立的，因为相对化保持了连接词。

设$\varphi(y, \bar{z})$为$\exists x \in y\ \psi(x, y, \bar{z})$，且设$b, \bar{c} \in M$。则$\varphi^M(b, \bar{c})$说的是：存在$a \in M$，满足$a \in b$和$\psi^M(a, b, \bar{c})$。由于$M$是传递的且$b \in M$，每个$a \in b$都在$M$中。因此可以省略“$a \in M$”。由对$\psi$的归纳假设，可以$\psi^M(a, b, \bar{c})$替换为$\psi(a, b, \bar{c})$。我们得到：存在$a \in b$满足$\psi(a, b, \bar{c})$，这就是$\varphi(b, \bar{c})$。公式$\forall x \in y\ \psi$是$\neg \exists x \in y\ \neg \psi$。
:::

@fig:absm-bounded说明了原因。

::: figure fig:absm-bounded {fig=f9-absm-bounded width=0.8}
一个参数为$b = \{\{1\}, 2\}$的$\Delta_0$公式所能看到的内容。它的第一个有界量词遍历$b$的元素，下一个量词遍历这些元素的元素，依此类推。所有这些集合都属于$\operatorname{TC}(b)$，即虚线框内。包含$b$的传递类也包含它们全部。空心点表示其他集合，这些集合从未被该公式所提及。
:::

$\varphi(b)$的正确性仅取决于$b$以及$\operatorname{TC}(b)$中的集合。

## 绝对概念列表

::: proposition prop:absm-basic-notions (基本的绝对概念)
这些概念可以用 ZF 中的$\Delta_0$公式来定义。因此，它们对每个传递类$M$都是绝对的。

1. $x \subseteq y$; $x = \emptyset$; $z = \{x, y\}$; $z = x \cup y$; $z = x \cap y$; $z = x \setminus y$; $z = \bigcup x$; $z = x \cup \{x\}$.
2. $z = (x, y)$；“$z$是一个有序对”；$z = x \times y$。
3. $r$ 是一个关系；$f$ 是一个函数；$x \in \operatorname{dom} f$；$y \in \operatorname{ran} f$；$f(x) = y$；$f$ 是从 $x$ 到 $y$ 的双射；$g = f \restriction x$。
4. “$x$ 是传递的”；“$x$ 是序数”；“$x$ 是极限序数”；“$x$ 是自然数”；$x = \omega$。
:::

::: proof
每种类型我们做一个公式。其余的按同样的模式进行。

*等式。*$z = \bigcup x$说的是两个包含关系：$\forall y \in x\ \forall u \in y\ (u \in z)$和$\forall u \in z\ \exists y \in x\ (u \in y)$。另外，$z = \{x, y\}$是$x \in z \wedge y \in z \wedge \forall u \in z\ (u = x \vee u = y)$。

*有序对。*由定义，$(x, y) = \{\{x\}, \{x, y\}\}$。所以$z = (x, y)$就是
$$ \exists u \in z\ \exists v \in z\ \bigl( u = \{x\} \wedge v = \{x, y\} \wedge \forall w \in z\ (w = u \vee w = v) \bigr) , $$
其中$u = \{x\}$和$v = \{x, y\}$代表上述的$\Delta_0$公式。对于“$z$是一个有序对”，我们不能写出$\exists x\, \exists y$，因为这些量词没有限定范围。但它的坐标是$z$的元素的元素。因此我们写作$\exists u \in z\ \exists x \in u\ \exists v \in z\ \exists y \in v\ (z = (x, y))$。

*关系与函数。*“$r$是一个关系”就是$\forall p \in r\ (p \text{ is an ordered pair})$。“存在$y$满足$(x, y) \in f$”就是$\exists p \in f\ \exists v \in p\ \exists y \in v\ (p = (x, y))$，也就是$x \in \operatorname{dom} f$。这样，关于$f$中有序对的坐标的每个量词都有三个约束。“$f$是一个函数”说的是：$f$是一个关系，并且$f$中第一个坐标相同的两个对相等。

*序数。*“$x$是传递的”就是$\forall y \in x\ \forall z \in y\ (z \in x)$。由基础公理可知，$x$是序数，当且仅当$x$是传递的并且$\forall y \in x\ \forall z \in x\ (y \in z \vee y = z \vee z \in y)$成立。事实上，$\in$在$x$上是良基的，所以按$\in$排序是一个线性序，也就是良序。一个序数$x$如果非空并且$\forall y \in x\ \exists z \in x\ (y \in z)$，就称为极限序数。自然数是指这样的序数$x$：$x$和$x$的元素都不是极限序数。最后，$\omega$是唯一不以极限序数为元素的极限序数。
:::

::: example ex:absm-ordered-pair (在“一个小集合”中是否为有序对)
设$M = \{0, 1, 2, \{1\}, z\}$，其中$z = (0, 1) = \{\{0\}, \{0, 1\}\} = \{1, 2\}$。集合$M$是传递的。公式“$z$是一个有序对”以$\exists u \in z$开头。我们取$u = 1$和$x = 0 \in u$。然后取$v = 2$和$y = 1 \in v$，这时$z = (0, 1)$为真：$u = \{0\}$，$v = \{0, 1\}$，并且$z$没有其他元素。在每个包含$z$的传递集中，答案都相同。集合$M' = \{0, z\}$不是传递的。在$M'$中不存在$u \in z$，所以$M'$表示$z$是空集。
:::

该命题并没有说$M$包含我们想要的集合：$\{1, 2\} \notin \omega$。如果配对、并集和分离在$M$中成立，那么$M$对$\{x, y\}$、$(x, y)$、$x \cup y$、$\bigcup x$、$x \setminus y$、$\operatorname{dom} f$和$\operatorname{ran} f$封闭。如果$M$中还有替换，那么它也对$x \times y$封闭：先对一个$a \in x$作出$\{a\} \times y$，再取所有这些集合组成的集合，最后取它的并集。

## 一个无约束量词

::: definition def:absm-sigma-one ($\Sigma_1$ 和 $\Pi_1$)
设$\varphi$是$\Delta_0$公式。公式$\exists y_1 \dots \exists y_k\, \varphi$称为$\Sigma_1$，公式$\forall y_1 \dots \forall y_k\, \varphi$称为$\Pi_1$。设$T$是一个理论。如果$T$证明了它与一个$\Sigma_1$公式等价，并且也证明了它与一个$\Pi_1$公式等价，那么公式$\Delta_1$在$T$*中*成立。
:::

::: corollary cor:absm-sigma-one ($\Sigma_1$上升，$\Pi_1$下降)
设$M$是一个传递类。

1. 每一个$\Sigma_1$公式对$M$是向上绝对的，每一个$\Pi_1$公式对$M$是向下绝对的。
2. 如果$\varphi$在$T$中是$\Delta_1$，并且$T$的公理在$M$和$\mathbf{V}$中都成立，那么$\varphi$对$M$是绝对的。
:::

::: proof
*第一部分。*设$\varphi(\bar{y}, \bar{x})$是$\Delta_0$。如果$\bar{a} \in M$，并且某个$\bar{b} \in M$满足$\varphi^M(\bar{b}, \bar{a})$，那么由@thm:absm-delta-zero可得$\varphi(\bar{b}, \bar{a})$。所以$\exists \bar{y}\, \varphi(\bar{y}, \bar{a})$在$\mathbf{V}$中成立。$\Pi_1$公式的否定等价于$\Sigma_1$公式，由此得到另一个结论。

*第二部分。*设$T$证明$\varphi \leftrightarrow \sigma$和$\varphi \leftrightarrow \pi$，其中$\sigma$是$\Sigma_1$公式，$\pi$是$\Pi_1$公式。这些等价关系在$M$和$\mathbf{V}$中都成立。如果$\varphi^M(\bar{a})$，那么$\sigma^M(\bar{a})$，于是由第一部分得$\sigma(\bar{a})$，进而$\varphi(\bar{a})$。如果$\varphi(\bar{a})$，那么$\pi(\bar{a})$，于是$\pi^M(\bar{a})$，进而$\varphi^M(\bar{a})$。
:::

第二部分只需要$T$中出现在这两个证明里的有限多个公理。见@fig:absm-hierarchy。

::: figure fig:absm-hierarchy {fig=f9-absm-hierarchy width=0.85}
四类公式，以及真值在传递类$M$和$\mathbf{V}$之间的传递方向。$\Delta_0$公式是绝对的。$\Sigma_1$公式向上传递，因为$M$中的见证也是$\mathbf{V}$中的见证。$\Pi_1$公式向下传递。$\Delta_1$公式两个方向都传递，适用于理论$T$的模型。
:::

例如，“$x$是可数的”是$\Sigma_1$公式$\exists f\ (f \text{ is a one-to-one function from } x \text{ into } \omega)$。这里$\omega$需要第二个量词$\exists w$，并满足$w = \omega$。如果模型$M$说$x$是可数的，那么$x$就是可数的。反过来不成立，如第1.7节所示。“$R$在$A$上是良基的”是$\Pi_1$公式：每个作为$A$的非空子集的$X$都有一个$R$-极小元。第1.5节表明它在 ZF 中也是$\Sigma_1$的。

## 会变化的概念

::: example ex:absm-not-absolute (三个并非绝对的概念)
设$M$为序数$\omega + 2 = \{0, 1, 2, \dots, \omega, \omega + 1\}$。它是一个传递集，其元素都是序数。

1. *“$x$是一个基数”。*这说的是： $x$是一个序数，并且没有函数能把$x$的元素满射到$x$上。$M$中没有元素是有序对，因为$M$的每个非空元素都包含$0$，而一个对的两个元素$\{a\}$和$\{a, b\}$都是非空的。所以$M$除了$\emptyset$以外没有别的函数。它说的是$\omega + 1$是一个基数，而这对$\mathbf{V}$来说并不正确。
2. $x$是不可数的。同样地，$M$说明$\omega + 1$是不可数的。在$\mathbf{V}$中它是可数的。
3. *$y$ 是 $x$ 的幂集*。$2$ 的子集是 $0$、$1$、$\{1\}$ 和 $2$。在 $M$ 中只有 $0$、$1$ 和 $2$。因此 $M$ 表示 $3 = \{0, 1, 2\}$ 是 $2$ 的幂集。一般地，$M$ 表示 $n + 1$ 是 $n$ 的幂集。
:::

这三者都是$\Pi_1$概念：它们都以“对每个函数”或“对每个子集”开头。小模型缺少函数和子集，所以可能因为找不到反例而相信这样的命题。模型$\omega + 2$只满足很少几条公理。但一个满足许多公理的可数传递模型也会犯同样的错误，如第1.7节所示。

::: pitfall
“$x$是有限的”看起来像“$x$是可数的”，但对于不含幂集公理的 ZF 的传递模型，它是绝对的。如果$x \in M$是有限的，那么从某个$n \in \omega$到$x$的双射是$M$的一个有限子集，而$M$通过配对和并集包含它的有限子集。所以“有限”既向下传递，也向上传递。
:::

::: check chk:absm-delta-zero
1. 把“$z = x \cap y$”和“$x$是单元素集”写成$\Delta_0$公式。
2. 「$x$和$y$是等数的」是$\Sigma_1$、$\Pi_1$还是两者皆是？它在哪个方向上是绝对性的？
3. 设$M \subseteq N$为传递类，设$\alpha \in M$是$N$中的一个基数。$\alpha$是$M$中的基数吗？
:::
