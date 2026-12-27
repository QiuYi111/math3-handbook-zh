---
title: 练习
---

在这些练习中，$M$是ZFC的一个可数传递模型，$\mathbb{P} \in M$是一个力迫偏序集，$G$是$\mathbb{P}$在$M$上的泛型滤子。偏序集$\{\mathbb{1}, a, b\}$满足$a \perp b$，其泛型滤子为$G_a = \{\mathbb{1}, a\}$和$G_b = \{\mathbb{1}, b\}$。

::: exercise exr:fnam-level-three {level=1}
在$\{\mathbb{1}, a, b\}$上，设$\sigma = \{(\emptyset, b)\}$、$\rho = \{(\sigma, \mathbb{1}), (\emptyset, a)\}$和$\tau = \{(\rho, \mathbb{1}), (\sigma, a), (\check{1}, b)\}$。求这三个名称的层级，以及它们在$G_a$和$G_b$下的值。
:::

::: exercise exr:fnam-check-two {level=1}
把标准名称$\check{2}$写成一个集合，只使用$\emptyset$、$\mathbb{1}$、花括号和有序对。其中$\mathbb{1}$出现了多少次？
:::

::: exercise exr:fnam-other-name {level=1}
设$\mathbb{P}$满足条件$p \ne \mathbb{1}$。给出一个与$\check{1}$不同的名称，对每个通用滤子其值为$\{0\}$。再给出另一个名称，其所有条目均不同于$\mathbb{1}$，针对偏序集$\{\mathbb{1}, a, b\}$。
:::

::: exercise exr:fnam-old-membership {level=1}
设$x, y \in M$。证明：$x \in y$时$\mathbb{1} \Vdash \check{x} \in \check{y}$成立，且$x \notin y$时$\mathbb{1} \Vdash \check{x} \notin \check{y}$成立。只使用值的定义，不使用@lem:fnam-forces-rules的第6部分。
:::

::: exercise exr:fnam-dense-decision {level=2}
设$\varphi$是力迫语言中的一个语句。证明$D = \{p \in \mathbb{P} : p \Vdash \varphi \text{ or } p \Vdash \neg \varphi\}$属于$M$，且是开稠集。证明的哪一部分需要@thm:fnam-definability？
:::

::: exercise exr:fnam-or {level=2}
1. 证明 $p \Vdash \varphi$ 或 $p \Vdash \psi$ 蕴含 $p \Vdash \varphi \vee \psi$。
2. 给出一个偏序集、一个条件和两个语句，使它们的逆命题为假。
3. 假设$p$没有两个不相容的扩张。证明：$p$力迫$\varphi \vee \psi$仅当它力迫其中一方。
:::

::: exercise exr:fnam-union {level=2}
设$\tau \in M^{\mathbb{P}}$。证明@thm:fnam-zfc中并的名称，其值可能过大。

1. 以$\{\mathbb{1}, a, b\}$为例，这种情况就会发生。
2. 证明这个名字
$$ \nu = \{(\rho, p) : \text{there are } (\sigma, r) \in \tau \text{ and } (\rho, s) \in \sigma \text{ with } p \le r \text{ and } p \le s\} $$
对每个泛型滤子$G$，值都是$\nu_G = \bigcup \tau_G$。为什么只要求$p = r = s$还不够？
:::

::: exercise exr:fnam-ordinals {level=2}
1. 设$\tau$是层级为$\alpha$的名称。证明$\operatorname{rank}(\tau_G) \le \alpha$。
2. 证明对每个序数$\alpha \in M$，都存在一个层级为$\alpha$的名称。由此可得，$M[G]$中的序数正是$M^{\mathbb{P}}$中名称的层级。
3. 证明对每个$\alpha \in M$，$\bigl( V_\alpha \bigr)^M \subseteq \bigl( V_\alpha \bigr)^{M[G]}$成立。对哪些$\alpha$，此等式对每个偏序集都成立？
:::

::: exercise exr:fnam-old-filter {level=2}
1. 证明：若$G \in M$，则$M[G] = M$。
2. 证明 $M[G] = M$ 当且仅当 $G \in M$。
3. 由此可得：若$\mathbb{P}$的每个条件都有两个不相容的扩张，则$M[G] \ne M$。
:::

::: exercise exr:fnam-function {level=2}
设$A, B \in M$，设$C$是极大反链，且$C \in M$，对每个$q \in C$，设$f_q: A \to B$是函数，且$(f_q)_{q \in C} \in M$。写出一个名称$\dot{f}$，其元素为$(\operatorname{op}(\check{x}, \check{y}), q)$，它在唯一的$q \in C \cap G$处的值是$f_q$。再分别对每个$x \in A$给出极大反链$C_x$和值$y_{x, q}$，且$q \in C_x$，写出这样的名称。第二种情形下的值总是在$M$中吗？
:::

::: exercise exr:fnam-count-nice {level=2}
我们在$M$中工作。设$\mathbb{P}$是一个具有$|\mathbb{P}| = \lambda$的无穷偏序集，且假设$\mathbb{P}$的每一个反链都是可数的。

1. 证明：关于$\omega$的子集，优美名称至多有$\lambda^{\aleph_0}$个。
2. 设$\kappa$是无穷基数，且$M$。证明：关于$\kappa$的子集，优美名称至多有$\lambda^\kappa$个。
3. 若只知道$|\mathbb{P}| = \lambda$，第1部分的界限是什么？
:::

::: exercise exr:fnam-trivial-poset {level=2}
设 $\mathbb{P} = \{\mathbb{1}\}$。

1. 找出通用滤子和$M[G]$。$\mathbb{1} \Vdash \varphi(\tau)$是什么意思？
2. 证明每个名称$\tau$都恰好对一个$x$满足$\mathbb{1} \Vdash \tau = \check{x}$。
3. 现在设$\mathbb{P}$为任意一个满足每两个条件都相容的偏序集。证明$M[G] = M$，且每个命题均由$\mathbb{1}$决定。
:::

::: exercise exr:fnam-minimal {level=3}
设$N$是满足ZF公理的传递模型，且具有$M \subseteq N \subseteq M[G]$和$G \in N$。

1. 证明 $N = M[G]$。在 $N$中你需要哪些公理？
2. 设$\mathbb{P} = \operatorname{Fn}(\omega, 2)$，设$c$为@ex:fnam-cohen-name的新集合，设$N$为满足$M \subseteq N$和$c \in N$的ZF的传递模型。证明$M[G] \subseteq N$。因此可以有意义地写作$M[c]$表示$M[G]$。
3. 设 $g = \bigcup G$，且设 $c_0 = \{n \in \omega : g(2n) = 1\}$。证明 $c_0 \notin M$。
:::

::: exercise exr:fnam-well-order {level=3}
设$\tau \in M^{\mathbb{P}}$，设$\operatorname{dom}(\tau) = \{\sigma_\xi : \xi < \alpha\}$是$M$中的一个列表，其中$\alpha$是序数。

1. 对$x \in \tau_G$，设$\xi(x)$是使$(\sigma_\xi)_G = x$成立的最小$\xi < \alpha$。证明$x \prec y \iff \xi(x) < \xi(y)$在$\tau_G$上定义了一个良序。
2. 写出一个名称$\dot{R} \in M^{\mathbb{P}}$，其值是这个良序（作为有序对的集合）。其元素中的条件可以用力迫关系来定义。
3. 假设$M$只满足ZF，且$\operatorname{dom}(\tau)$在$M$中有良序。第1部分和第2部分对$M[G]$说明了什么？
:::

::: exercise exr:fnam-maximum-choice {level=3}
我们在ZF中工作。设$(X_i)_{i \in I}$是一族非空、两两不交的集合，且$I \ne \emptyset$。设$\mathbb{P}$是偏序集，其元素是$I$的元素再加一个元素$\mathbb{1}$，其中对所有$i \in I$有$i \le \mathbb{1}$，除了$p \le p$外没有其他关系。关系$\Vdash^*$是对所有集合构成的类而言的@def:fnam-star关系。

1. 设 $\tau = \{(\check{x}, i) : i \in I, x \in X_i\}$。证明 $\mathbb{1} \Vdash^* \exists x\, (x \in \tau)$。
2. 假设存在名称$\pi$，且$\mathbb{1} \Vdash^* \pi \in \tau$。证明：对每个$i \in I$，恰有一个$x \in X_i$满足$i \Vdash^* \pi = \check{x}$。
3. 结论：如果最大原理对所有偏序集都成立，那么选择公理成立。
:::

::: exercise exr:fnam-delta-zero {level=4 source=kunen2011}
下面是针对所有$\Delta_0$公式统一给出的一个力迫定义。设$\ulcorner \varphi \urcorner$是由$=$、$\in$、$\neg$、$\wedge$和$\forall x \in y$构成的$\Delta_0$公式的编码，设$s$是从变量到$\mathbb{P}$名称的有限函数。我们寻找一个公式$F(\mathbb{P}, p, \ulcorner \varphi \urcorner, s)$来表达$p \Vdash^* \varphi(s)$，其中有界量词的条款见@prop:fnam-bounded。

1. 对一个由名称构成的传递集合$T$，若函数$h$的定义域是$T \times T$，则称它为$T$的*力迫表*。
$$ h(\sigma, \tau) = \{p \in \mathbb{P} : p \Vdash^* \sigma = \tau\} . $$
这里“传递”是指：$\sigma \in \operatorname{dom}(\tau)$和$\tau \in T$蕴含$\sigma \in T$。写出“$h$是$T$的力迫表”的一个条件，只用$h$、$T$和$\mathbb{P}$的元素来表述。证明它是只涉及$h$、$T$和$\mathbb{P}$的$\Delta_0$公式，并且恰有一个$h$满足它。
2. 对公式做同样的事。对子公式封闭的编码集合$C$，对所有$\ulcorner \varphi \urcorner \in C$和取值在$T$中的所有赋值$s$，定义一个表。
3. 由此可得：$F$可以写成$\Sigma_1$公式，也可以写成$\Pi_1$公式，且ZFC证明两者等价。所以$F$在ZFC中是$\Delta_1$的，并且对ZFC的传递模型是绝对的。
4. 证明：对于一个$\Delta_0$公式$\varphi$，关系“$p \Vdash \varphi(\bar{\tau})$”在所有满足$\mathbb{P}, \bar{\tau} \in M$的可数传递模型$M$中都相同。
5. 为什么这个论证不能对所有公式$\varphi$给出同一个公式？
:::

::: exercise exr:fnam-behaviours {level=2 compute=true}
两个$\{\mathbb{1}, a, b\}$上的名称，若在$G_a$下的值相同，在$G_b$下的值也相同，则称它们行为相同。

1. 层级至多为$2$的名称有多少个？
2. 编写一个程序，找出这些名字中$(\tau_{G_a}, \tau_{G_b})$出现的值对数量。不要一个一个地遍历所有名字。
3. 值对为$(\emptyset, \emptyset)$的名称有多少个？值对为$(2, 2)$的名称有多少个？解释第一个数。
:::

::: exercise exr:fnam-lean {level=2 lean=true}
在 Lean 中定义一个归纳类型 `Name P`，其表示在条件类型 `P` 上的名称。定义一个名称在条件集合 `G` 上的值为 `ZFSet` 中的一个元素。证明：若一个名称的条目为 $(\emptyset, p)$ 对应 $p \in s$，则当 $s$ 满足 $G$ 时其值为 $\{\emptyset\}$，否则其值为 $\emptyset$。然后验证第 5.1 节表格中的前三行。
:::

## 讨论一下

- 向朋友解释，一个人怎么能为一个集合写出一个列表，却不知道这个集合是什么。用一枚硬币做游戏，代替滤子。
- “$M$中的人能说出$M[G]$中什么是真的。”这种说法在哪种意义下是对的？在哪种意义下是错的？
- *教一教。* 用偏序集$\{\mathbb{1}, a, b\}$说明为什么“$p$不力迫$\varphi$”和“$p$力迫$\neg \varphi$”是不同的。
- 项目：在第5.9节的程序基础上，加入语句“$x$是一个函数”。选择一个具有六个条件的偏序集，并找出两个关于集合$2$上的函数名称，它们在某些通用滤子下取值相同，而在其他情况下取值不同。
