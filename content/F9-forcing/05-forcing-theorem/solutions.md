---
title: 答案与解法
---

## 自我检测

::: answer chk:fnam-opening
1. 内名$\{(\emptyset, a)\}$在$G_a$时的值为$1$，在$0$时的值为$G_b$。因此两个值分别是$\{1\}$和$\{0\} = 1$。
2. $\{(\{(\emptyset, \mathbb{1})\}, a)\}$.
3. 一个条件有$2$个名称，即$\emptyset$和$\{(\emptyset, \mathbb{1})\}$，$n$个条件有$2^n$个名称。
:::

::: answer chk:fnam-names
1. $\check{3} = \{(\check{0}, \mathbb{1}), (\check{1}, \mathbb{1}), (\check{2}, \mathbb{1})\}$。它的层级是$3$。
2. $\dot{G} = \{(\check{\mathbb{1}}, \mathbb{1}), (\check{a}, a), (\check{b}, b)\}$。对于$G_a$，前两个条目有效，其值为$\{\mathbb{1}, a\} = G_a$。
3. $\{(\check{n}, \{(n, 0)\}) : n \in \omega\}$. 因为$g$在每一个$n$处有定义，所以要么$\{(n, 0)\}$，要么$\{(n, 1)\}$属于$G$。
4. 在第二部分，因为$\sigma \in \operatorname{dom}(\tau)$必须在$M$中；在第三部分，因为$\alpha \le \operatorname{rank}(\tau) \in M$必须得出$\alpha \in M$。
:::

::: answer chk:fnam-forcing
1. 它强迫$\check{1} \in \dot{c}$，并强迫“$\dot{c}$至少有两个元素”。它不决定$\check{2} \in \dot{c}$。它决定$\dot{c} = \check{\omega}$，因为它强迫其否定：$c$不在$M$中，而$\omega$在。
2. 只有$b$强迫$\tau = \check{0}$，只有$a$强迫$\tau = \check{1}$。条件$\mathbb{1}$两者都不强迫。
3. 共同扩张$r$会强迫$\varphi$和$\neg \varphi$，根据@lem:fnam-forces-rules的第1部分。这与第2部分矛盾。
:::

::: answer chk:fnam-star
1. 设$\sigma = \{(\emptyset, a)\}$和$\tau = \{(\emptyset, b)\}$。只有$q = a$满足$q \Vdash^* \emptyset \in \sigma$，只有$q = b$满足$q \Vdash^* \emptyset \in \tau$。每个$p$下方都有$a$或$b$，二者在这里意见不同。因此没有$p$满足该等式，而所有$p$都满足其否定。
2. 在第1条中，两个隶属语句对$\sigma = \sigma$而言是相同的。设$(\sigma, r) \in \tau$和$p \le r$。每一个$q \le p$都满足$q \le r$和$q \Vdash^* \sigma = \sigma$。因此，第2条中的集合包含所有$q \le p$。
3. $p \Vdash^* \neg \neg \varphi$表示没有$q \le p$满足$q \Vdash^* \neg \varphi$。由@lem:fnam-star-rules的第3部分，这给出$p \Vdash^* \varphi$。反过来，若$p \Vdash^* \varphi$，则每个$q \le p$都满足$\varphi$，由第4部分不满足$\neg \varphi$。
:::

::: answer chk:fnam-theorem
1. 这个集合是$D = \{p : p \Vdash^* \varphi \text{ or } p \Vdash^* \neg \varphi\}$。当$\varphi$在$M[G]$中为假时，我们需要它。此时$G$中没有元素满足$\varphi$，又因为$G$与$D$相交，所以某个元素满足$\neg \varphi$。
2. 滤波器$\{\mathbb{1}\}$的$\{(\emptyset, a)\}$值为$\emptyset$。因此，“$\{(\emptyset, a)\} = \check{0}$”对这些值成立，而$\mathbb{1}$并不强制它成立，因为$a$强制其否定。
3. 后半部分：我们需要一个通用滤子，其中包含条件$q$与$q \Vdash^* \neg \varphi(\bar{\tau})$。
4. 是的，$r$是$p$和$q$的共同扩张，迫使$\varphi$和$\varphi \to \psi$，因此也迫使$\psi$。
:::

::: answer chk:fnam-zfc
1. 没有条件强迫$\emptyset \ne \emptyset$，所以没有值为$\emptyset$的条目。条件$a$强迫$\check{1} \in \tau \wedge \check{1} \ne \emptyset$。条件$b$和$\mathbb{1}$不强迫，因为$\tau_{G_b} = \{\emptyset\}$。所以$\nu = \{(\check{1}, a)\}$。
2. 一般说来，这些名称在$M$中不构成集合。取$\{\mathbb{1}, a, b\}$和$\tau = \check{1}$。对每个名称$\mu$，名称$\{(\emptyset, \mathbb{1}), (\{(\mu, b)\}, a)\}$对两个滤子的值都是$\{\emptyset\}$。
3. 最后，名称$\pi'$是为条件$p$选入$S$的，而不是为$y$。由于$y$是唯一具有该性质的集合，所以$\pi'_G = y$。
4. 除了最后一步的选择外，所有步骤都成立。所以$M[G]$是ZF的一个可数传递模型。
:::

::: answer chk:fnam-working
1. $\{(\check{0}, q_0), (\check{0}, q_1), (\check{1}, q_1)\}$，其中$q_0 = \{(0, 1)\}$和$q_1 = \{(0, 0)\}$。第一个项来自$\check{1}$，其余项来自$\check{2}$。
2. 该值是$\emptyset$，因为$\pi$中每个条目的每个条件都在$A$的某个成员之下。
3. 反链是$\emptyset$、$\{\mathbb{1}\}$、$\{a\}$、$\{b\}$和$\{a, b\}$。因此共有五个好名字。
4. 不，因为这两个条件是相容的。名字$\{(\check{0}, \{(0, 1)\}), (\check{0}, \{(0, 0), (1, 1)\})\}$很好。对每个通用滤子，它的值都相同：如果$g(0) = 1$或$g(1) = 1$，则为$\{0\}$；否则为$\emptyset$。
:::

::: answer chk:fnam-metatheory
1. 这个假设是不必要的。由@thm:fnam-consistency可知，只要ZFC一致即可，而没有这一条件时，ZFC会证明一切。该证明使用了有限条公理列表的模型，且ZFC能证明这些模型存在。
2. “$x$是有限的”对$x \in M$来说是一样的：与数$n$的一个双射是一个有限的数对集合，所以如果它在$M[G]$中，那么它在$M$中。“$x$是$\omega$的所有子集构成的集合”这句话在$M$中可以为真，在$M[G]$中可以为假，如果存在一个新的子集的话。
3. $\lVert \check{0} \in \dot{c} \rVert = \{p : p(0) = 1\}$，即包含数对$(0, 1)$的条件的集合。其补集是$\{p : p(0) = 0\}$。定义域中不含$0$的条件两个集合都不属于。
4. 它不是$\emptyset$，因为否则$\mathbb{1} \Vdash \neg \varphi$。它不是$\mathbb{P}$，因为它不包含$\mathbb{1}$。所以它是$\mathbb{B}$中位于$0$和$1$之间的一个元素。
:::

::: answer chk:fnam-computing
1. 该值为$\{1, 2\}$。$1$和$2$的编码分别是$1$和$3$，所以编码是$2^1 + 2^3 = 10$。
2. 只有$a_1$。对于$a_1$的滤子，值为$\{0\} = 1$；对于$a_2$，值为$\emptyset$；对于$b$，值为$\{1\}$。
3. 每个子句只问：某个给定的条件集合是否在$p$之下稠密。程序对每个这样的集合直接检验这一点。
:::

## 练习题

::: solution exr:fnam-level-three
等级为$1$、$2$和$3$。

*对于$G_a$。$\sigma_{G_a} = \emptyset = 0$。在$\rho$中两个条目都有效，且都给出元素$0$，所以$\rho_{G_a} = \{0\} = 1$。在$\tau$中带有$\mathbb{1}$和$a$的条目有效，所以$\tau_{G_a} = \{1, 0\} = 2$。*

*对于$G_b$。$\sigma_{G_b} = \{\emptyset\} = 1$。在$\rho$中只有带$\mathbb{1}$的条目有效，所以$\rho_{G_b} = \{1\}$。在$\tau$中带$\mathbb{1}$和$b$的条目有效，所以$\tau_{G_b} = \{\{1\}, 1\}$。*
:::

::: solution exr:fnam-check-two
$\check{0} = \emptyset$和$\check{1} = \{(\emptyset, \mathbb{1})\}$，所以
$$ \check{2} = \{(\emptyset, \mathbb{1}), (\{(\emptyset, \mathbb{1})\}, \mathbb{1})\} . $$
条件$\mathbb{1}$出现三次。
:::

::: solution exr:fnam-other-name
名字$\{(\emptyset, \mathbb{1}), (\emptyset, p)\}$的值是$\{0\}$，因为第一个条目总是有效。它不是$\check{1}$，因为它有两个条目。对于$\{\mathbb{1}, a, b\}$，名字$\{(\emptyset, a), (\emptyset, b)\}$在两个通用滤子下的值都是$\{0\}$。对于滤子$\{\mathbb{1}\}$，它不是通用的，其值是$\emptyset$。
:::

::: solution exr:fnam-old-membership
设$G$是任意通用滤子。由@lem:fnam-check可知$\check{x}_G = x$和$\check{y}_G = y$。若$x \in y$，则对每个$G$中的滤子，$\check{x} \in \check{y}$在$M[G]$中为真。所有通用滤子都包含$\mathbb{1}$，所以$\mathbb{1} \Vdash \check{x} \in \check{y}$。若$x \notin y$，则$\check{x} \notin \check{y}$在每个$M[G]$中为真，所以$\mathbb{1}$迫使它成立。
:::

::: solution exr:fnam-dense-decision
$D$是$\{p : p \Vdash \varphi\}$和$\{p : p \Vdash \neg \varphi\}$的并集。由@thm:fnam-definability可知两个集合都在$M$中，$D$也在其中。这是我们唯一需要用到该定理的地方。

由@lem:fnam-forces-rules的第1部分可知，$D$是开集。为证稠密，设$p \in \mathbb{P}$，并取包含$p \in G$的通用滤子$G$。在$M[G]$中，$\varphi$和$\neg \varphi$中有一个成立。由@thm:fnam-truth可知，某个$q \in G$迫使该命题成立。$p$和$q$的一个公共扩张属于$D$。
:::

::: solution exr:fnam-or
1. 若$p \in G$和$p \Vdash \varphi$，则$\varphi$在$M[G]$中成立，$\varphi \vee \psi$也成立。同样的结论适用于$\psi$。
2. 取$\{\mathbb{1}, a, b\}$，条件$\mathbb{1}$和名字$\tau = \{(\emptyset, a)\}$。令$\varphi$为$\tau = \check{0}$，令$\psi$为$\tau = \check{1}$。对每个通用滤子，二者之一成立，所以$\mathbb{1} \Vdash \varphi \vee \psi$。但$\mathbb{1}$不迫使$\varphi$，因为有$G_a$；它也不迫使$\psi$，因为有$G_b$。
3. 设$p \Vdash \varphi \vee \psi$。由@cor:fnam-rules的规则3可知，某个$q \le p$迫使二者之一成立，比如$\varphi$。设$r \le p$。则$r$和$q$相容，它们的公共扩张迫使$\varphi$。所以$\{s \le p : s \Vdash \varphi\}$在$p$之下稠密，由规则1得$p \Vdash \varphi$。
:::

::: solution exr:fnam-union
1. 设$\tau = \{(\{(\emptyset, a)\}, \mathbb{1})\}$。证明中的名字是$\{(\emptyset, \mathbb{1})\}$，其值为$\{\emptyset\}$。但$\tau_{G_b} = \{\emptyset\}$，且$\bigcup \tau_{G_b} = \emptyset$。
2. 设$(\rho, p) \in \nu$，其中$p \in G$，并按定义取$(\sigma, r)$和$(\rho, s)$。则$r, s \in G$，因为$G$向上闭合。所以$\rho_G \in \sigma_G \in \tau_G$，且$\nu_G \subseteq \bigcup \tau_G$。反之，设$y \in x \in \tau_G$。则$x = \sigma_G$，其中$(\sigma, r) \in \tau$和$r \in G$；且$y = \rho_G$，其中$(\rho, s) \in \sigma$和$s \in G$。设$p \in G$是$r$和$s$的公共扩张。则$(\rho, p) \in \nu$，且$y \in \nu_G$。

   在第1部分的例子中，我们有$r = \mathbb{1}$和$s = a$。若$p = r = s$，名字$\nu$会是空的，但$\bigcup \tau_{G_a} = \{\emptyset\}$。两个条件可以不同，而一个条件必须同时代表两者。
:::

::: solution exr:fnam-ordinals
1. 我们用归纳法。每个$\tau_G$中的元素都是$\sigma_G$，其中$\sigma \in \operatorname{dom}(\tau)$。由归纳假设$\operatorname{rank}(\sigma_G) \le \operatorname{level}(\sigma) < \alpha$。$\tau_G$的秩是大于其所有元素的秩的最小序数，所以它至多是$\alpha$。
2. 名字$\check{\alpha}$的层级是$\alpha$：它的定义域是$\{\check{\beta} : \beta < \alpha\}$，由归纳法，这些名字的层级是$\beta < \alpha$。设$\beta$是$M[G]$中的一个序数，满足$\beta = \tau_G$。层级由绝对概念递归定义，所以$\operatorname{level}(\tau) \in M$。由第1部分，$\beta = \operatorname{rank}(\beta) \le \operatorname{level}(\tau)$，且$\beta \in M$。所以$M[G]$中的序数正是$M$中的序数。由第一句话，它们每一个都是某个层级；而$M^{\mathbb{P}}$中任何名字的层级都是$M$中的序数。
3. 秩是绝对的，所以$V_\alpha^M = V_\alpha \cap M \subseteq V_\alpha \cap M[G] = V_\alpha^{M[G]}$。对于$\alpha \le \omega$，两个集合都是$V_\alpha$，因为每个传递模型都包含所有遗传有限集。对于$\alpha > \omega$，偏序集$\operatorname{Fn}(\omega, 2)$在$V_{\omega + 1} \subseteq V_\alpha$中给出一个新集合$c \subseteq \omega$。所以对每个偏序集都相等，当且仅当$\alpha \le \omega$。
:::

::: solution exr:fnam-old-filter
1. 对$N = M$使用@thm:fnam-extension的第4部分。它是ZF的一个传递模型，满足$M \subseteq N$和$G \in N$，所以$M[G] \subseteq M$。该定理的第1部分给出$M \subseteq M[G]$。
2. 若$M[G] = M$，则$G \in M[G] = M$。其逆命题是第1部分。
3. 对于这样的偏序集，由@prop:fpos-not-in-model得$G \notin M$。所以由第2部分得$M[G] \ne M$。
:::

::: solution exr:fnam-function
设
$$ \dot{f} = \{(\operatorname{op}(\check{x}, \check{y}), q) : q \in C,\ x \in A,\ y = f_q(x)\} . $$
这个族属于$M$，所以$\dot{f} \in M$。滤子$G$与最大反链$C$恰好在一个条件$q$处相交（@prop:fpos-equivalent）。有效的条目是带这个$q$的条目。所以值是$\{(x, f_q(x)) : x \in A\} = f_q$。

在第二种情况下设
$$ \dot{f} = \{(\operatorname{op}(\check{x}, \check{y}), q) : x \in A,\ q \in C_x,\ y = y_{x, q}\} . $$
对每个$x$，恰好有一个$q \in C_x \cap G$。所以$\dot{f}_G$是$A$上的函数，对这个$q$把$x$映到$y_{x, q}$。值不一定属于$M$。对于$\operatorname{Fn}(\omega, 2)$，取$A = \omega$和$C_n = \{\{(n, 0)\}, \{(n, 1)\}\}$，其值为$0$和$1$，名字是$\dot{g}$，它的值$g$不属于$M$。在第一种情况下，值总属于$M$，因为一个条件就决定了整个函数。
:::

::: solution exr:fnam-count-nice
1. $\omega$的子集的好名字由一个反链序列$(C_n)_{n \in \omega}$给出。每个反链是$\mathbb{P}$的可数子集。至多有$\lambda^{\aleph_0}$个可数子集，因为每个非空的都是$\omega$到$\mathbb{P}$的一个函数的值域。所以至多有$(\lambda^{\aleph_0})^{\aleph_0} = \lambda^{\aleph_0 \cdot \aleph_0} = \lambda^{\aleph_0}$个好名字。
2. 现在我们需要长度为$\kappa$的序列。这样的序列至多有$(\lambda^{\aleph_0})^\kappa = \lambda^{\aleph_0 \cdot \kappa} = \lambda^\kappa$个。
3. 至多有$2^\lambda$个反链，因为它们是$\mathbb{P}$的子集。所以至多有$(2^\lambda)^{\aleph_0} = 2^{\lambda \cdot \aleph_0} = 2^\lambda$个好名字。
:::

::: solution exr:fnam-trivial-poset
1. 唯一的滤子是$\{\mathbb{1}\}$。它与唯一的稠密集$\{\mathbb{1}\}$相交，所以它是通用的。它属于$M$，由@exr:fnam-old-filter得$M[G] = M$。于是$\mathbb{1} \Vdash \varphi(\tau)$意味着$\varphi(\tau_G)$在$M$中为真。
2. 设$x = \tau_G$，其中$G = \{\mathbb{1}\}$。则$x \in M$，且对唯一的通用滤子有$\tau_G = \check{x}_G$。所以$\mathbb{1} \Vdash \tau = \check{x}$。对于$y \ne x$，$\check{y}$和$\tau$的值不同。
3. 整个集合$\mathbb{P}$是一个滤子，因为任意两个条件都有公共扩展。设$G$是泛型的。那么$G \subseteq \mathbb{P}$和$G$是泛型的，因此由@prop:fpos-dense-below的第3部分得$G = \mathbb{P}$。所以$G \in M$和$M[G] = M$。这样的泛型滤子只有一个。一个命题在它的扩展中要么为真，要么为假，而$\mathbb{1}$迫使它或其否定成立。
:::

::: solution exr:fnam-minimal
1. 由@thm:fnam-extension的第4部分可知，$M[G] \subseteq N$。在假设$N \subseteq M[G]$下，得到$N = M[G]$。在$N$中，需要那些证明值的递归有解的ZF公理，以及证明该解是绝对的公理（@thm:absm-recursion）。这些公理共有限多个，都不含幂集公理。
2. 在$N$中，设$g$为$c$的特征函数，并设$G' = \{p \in \mathbb{P} : p \subseteq g\}$。由分离公理，这个集合属于$N$，因为$\mathbb{P} \in M \subseteq N$。根据@prop:fpos-generic-function的第1部分，我们有$G' = G$。所以$G \in N$且$M[G] \subseteq N$。因此，$M[G]$是包含$M$和$c$的最小的ZF传递模型。
3. 设$b \in M$，其中$b \subseteq \omega$。集合
$$ D_b = \{p \in \mathbb{P} : \text{there is an } n \text{ with } 2n \in \operatorname{dom}(p) \text{ and } (p(2n) = 1 \iff n \notin b)\} $$
属于$M$。它是稠密的，因为每个条件都留下某个偶数$2n$没有被决定。所以$G$包含某个$p \in D_b$，并且$c_0 \ne b$。这对每个$b \in M$都成立，因此$c_0 \notin M$。
:::

::: solution exr:fnam-well-order
1. 每一个$x \in \tau_G$都是某个$\xi < \alpha$的$(\sigma_\xi)_G$，所以$\xi(x)$存在。如果$\xi(x) = \xi(y)$，则$x = (\sigma_{\xi(x)})_G = y$。因此$x \mapsto \xi(x)$是从$\tau_G$到$\alpha$的一一映射。顺序$\prec$继承自序数的顺序，因此是一个良序。
2. 设$\dot{f} = \{(\operatorname{op}(\check{\xi}, \sigma_\xi), \mathbb{1}) : \xi < \alpha\}$是函数$\xi \mapsto (\sigma_\xi)_G$的名字。设$\psi(\xi, f, t)$是公式“对一切$\zeta < \xi$，$f(\xi) \in t$且$f(\zeta) \ne f(\xi)$”。在$M[G]$中，它说的是这些值满足$\xi = \xi(x)$，其中$x = f(\xi)$。设
$$ \dot{R} = \{(\operatorname{op}(\sigma_\xi, \sigma_\eta), p) : \xi < \eta < \alpha,\ p \in \mathbb{P},\ p \Vdash \psi(\check{\xi}, \dot{f}, \tau) \wedge \psi(\check{\eta}, \dot{f}, \tau)\} . $$
由@thm:fnam-definability可知，这个名称属于$M$。若某个条目带有$p \in G$，则对$x = (\sigma_\xi)_G$和$y = (\sigma_\eta)_G$有$\xi = \xi(x)$和$\eta = \xi(y)$，并且有$x \prec y$。反之，设$x \prec y$、$\xi = \xi(x)$和$\eta = \xi(y)$。这两个命题在$M[G]$中成立。由@thm:fnam-truth可知，存在$p \in G$，迫使两者同时成立，因此数对$(x, y)$属于$\dot{R}_G$。

   注意，$\psi$是一个命题，其中的量词遍历$\zeta < \xi$。如果我们要求分别为每个$\zeta$找到迫使$\sigma_\zeta \ne \sigma_\xi$的条件，就会在$G$中得到无穷多个条件，而它们未必有公共扩展。
3. 强迫定理对ZF的模型成立，因为它的证明在$M$中不用选择公理。所以第1、2部分表明，$\tau_G$在$M[G]$中有一个良序。如果$M[G]$中选择公理失效，那么某些名字的定义域在$M$中没有良序。
:::

::: solution exr:fnam-maximum-choice
当$I = \emptyset$时，空函数是选择函数，所以第3部分只需考虑$I \ne \emptyset$的情况。每个$i \in I$在$\mathbb{P}$中都是极小的，所以只需考虑$q \le i$，此时$q = i$。记$G_i = \{\mathbb{1}, i\}$。我们先对所有名字证明下面的命题：
$$ i \Vdash^* \sigma = \rho \iff \sigma_{G_i} = \rho_{G_i} , \qquad i \Vdash^* \pi \in \rho \iff \pi_{G_i} \in \rho_{G_i} . $$
在$i$之下只有$i$。因此第2条说明$i \Vdash^* \pi \in \rho$当且仅当存在一个条目$(\sigma, r) \in \rho$，满足$r \in G_i$和$i \Vdash^* \pi = \sigma$。结合对$(\pi, \sigma)$的第一个断言，这表示$\pi_{G_i} \in \rho_{G_i}$。第1条说明$\pi_{G_i} \in \sigma_{G_i}$当且仅当$\pi_{G_i} \in \rho_{G_i}$，对两个域中的所有$\pi$成立。这就是$\sigma_{G_i} = \rho_{G_i}$。因此，两个断言通过像@eq:fnam-levels中所示的层次归纳法得到证明。

1. 根据 @lem:fnam-star-derived 的第 3 部分，我们需要一个稠密的条件集 $q$，满足 $q \Vdash^* \nu \in \tau$，其中 $\nu$ 为某个名称。集合 $I$ 是稠密的。对于 $i \in I$，存在一个 $x \in X_i$，而 $(\check{x}, i) \in \tau$ 给出 $i \Vdash^* \check{x} \in \tau$。我们不需要为所有 $i$ 同时选择 $x$：“存在一个名称”就足够了。
2. 我们有 $i \Vdash^* \pi \in \tau$，所以 $\pi_{G_i} \in \tau_{G_i} = X_i$。设 $x = \pi_{G_i}$。则 $i \Vdash^* \pi = \check{x}$，因为 $\check{x}_{G_i} = x$。对于 $y \ne x$，该命题说明 $i \Vdash^* \pi = \check{y}$为假。
3. 这个$\mathbb{P}$的最大值原理与公式$x \in y$一起，给出了第2部分中的名称$\pi$。函数$i \mapsto \pi_{G_i}$由一个集合$\pi$定义，且无需进一步选择，即$\pi_{G_i} \in X_i$。因此，每一个不相交的非空集合族都有一个选择函数。对于任意一个非空集合族$(Y_i)_{i \in I}$，使用不相交的集合$\{i\} \times Y_i$。这就是选择公理，其基础理论是ZF。我们仅使用了单一公式的原理。
:::

::: solution exr:fnam-delta-zero
如果公式的量词都是有界的，就称它是$\Delta_0$。量词可以遍历一个集合中的数对、数对的元素，或者遍历作为一个集合给出的函数的定义域。这时它可以写成有界量词的形式，如@prop:absm-basic-notions。我们使用这一点时不再说明。

1. “$T$是一个名字的传递集”的意思是：每个$\tau \in T$的元素都是数对$(\sigma, p)$，其中$\sigma \in T$，$p \in \mathbb{P}$。这在$\Delta_0$中是可表达的，并且可以在$T$和$\mathbb{P}$中检查。沿$\in$归纳可知，这样的$T$的所有元素都是名字。对$\pi, \tau \in T$和定义在$T \times T$上的函数$h$，设$m_h(p, \pi, \tau)$是公式
$$ \forall s \le p\ \exists q \le s\ \exists (\rho, r) \in \tau\ \bigl( q \le r \wedge q \in h(\pi, \rho) \bigr) . $$
这是@def:fnam-star的第2条，其中用$h$代替了问题$\pi = \rho$。对表格的要求是：对一切$\sigma, \tau \in T$和$p \in \mathbb{P}$，$p \in h(\sigma, \tau)$当且仅当
$$ \forall \pi \in \operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)\ \forall q \le p\ \bigl( m_h(q, \pi, \sigma) \leftrightarrow m_h(q, \pi, \tau) \bigr) , $$
并且 $h(\sigma, \tau) \subseteq \mathbb{P}$。所有量词遍历 $\mathbb{P}$ 和 $T$ 的元素，以及 $T$ 中名称的条目。因此这是一个 $\Delta_0$ 公式。函数 $h(\sigma, \tau) = \{p : p \Vdash^* \sigma = \tau\}$ 满足它。如果 $h$ 和 $h'$ 满足它，则由最大层次的归纳法可知它们相等。右边仅要求函数 $h$ 在最大值较小的对（@eq:fnam-levels）上的取值。

2. 把一个公式的编码定义为一个元组：当$x = y$时编码为$(0, x, y)$，当$x \in y$时编码为$(1, x, y)$，否定用$(2, c)$，合取用$(3, c, d)$。当$\forall x \in y$时编码为$(4, x, y, c)$，其中公式的编码为$c$，且$x \ne y$。变量是自然数。设$C$是编码的集合，其中每个编码所含的子编码也在其中。设$v$是出现的变量集合。设$A$是非空集合，其元素是从$v$到$T$的函数。对$s \in A$、$x \in v$和$\sigma \in T$，设$s[x \mapsto \sigma]$是这样一个函数：它在$x$处的值为$\sigma$，其他值与$s$相同。我们要求$A$包含所有这些函数。这些都是$\Delta_0$条件。公式的表格是定义在$C \times A$上的函数$k$，其值是$\mathbb{P}$的子集，并且对所有$s \in A$和$p \in \mathbb{P}$：

   - $k((0, x, y), s) = h(s(x), s(y))$;
   - $p \in k((1, x, y), s)$当且仅当$m_h(p, s(x), s(y))$；
   - $p \in k((2, c), s)$当且仅当$k(c, s)$中不含$q \le p$；
   - $k((3, c, d), s) = k(c, s) \cap k(d, s)$;
   - $p \in k((4, x, y, c), s)$当且仅当：对每个条目$(\sigma, r) \in s(y)$，以及每个满足$q \le p$和$q \le r$的$q$，都有$q \in k(c, s[x \mapsto \sigma])$。

   在最后一条中，因为$T$是传递的，所以$\sigma \in T$。因此$s[x \mapsto \sigma] \in A$。这又是关于$k$、$h$、$C$、$v$、$A$、$T$、$\mathbb{P}$的一个$\Delta_0$条件。对编码归纳可得，这样的$k$恰好有一个。由同样的归纳可知，更大的$T$或$A$在共同的参数上取相同的值。

3. 设$\Theta$是这些$\Delta_0$个条件的合取：$T$是名字的传递集，$h$是$T$的表格，$C, v, A, k$如第2部分所述，其中$c \in C$。再要求$\Theta$还说明$t \in A$，说明对一切$x \in v \cap \operatorname{dom}(s)$有$t(x) = s(x)$，并对其他所有$x \in v$有$t(x) = \emptyset$。ZFC证明，对一切$c$和$s$，这样的集合都存在。取$T$，使它包含名字$\emptyset$、$s$中的名字、这些定义域中的名字，依此类推。取$A$为从$v$到$T$的一切函数的集合。$p \in k(c, t)$是否成立与选择无关。所以$F$分别等价于：
$$ \exists T, h, C, v, A, k, t\ \bigl( \Theta \wedge p \in k(c, t) \bigr) \qquad \text{and} \qquad \forall T, h, C, v, A, k, t\ \bigl( \Theta \to p \in k(c, t) \bigr) . $$
第一个是$\Sigma_1$，第二个是$\Pi_1$。由@cor:absm-sigma-one可知，该关系对ZFC的传递模型而言是绝对的。

4. 对$\varphi$归纳，利用@cor:fnam-rules和@prop:fnam-bounded，可知关系$p \Vdash_{M, \mathbb{P}} \varphi(\bar{\tau})$满足$M$中表格的各条。所以它在$M$中就是$F$。由第3部分，这等同于在$\mathbf{V}$中读$F$，而后者不提到$M$。

5. 对于无界量词，最后一条变成“对所有名字$\sigma$”。那么$T$就必须包含一切名字。这是一个真类，而任何表格都是集合。对每个固定的无界量词个数，我们可以写一个把这些量词写在最前面的公式。但正如第5.5节中关于偏序集$\{\mathbb{1}\}$的论证所示，不存在一个对所有情况都适用的公式。
:::

::: solution exr:fnam-behaviours
1. 此类名称的定义域是最多为$1$级的8个名称组成的集合，共有3个条件。因此共有$8 \cdot 3 = 24$种可能的条目和$2^{24} = 16\,777\,216$个名称。
2. 每个值都属于四个集合$\emptyset$、$\{0\}$、$\{1\}$、$\{0, 1\}$之一。因此最多可以有$4 \cdot 4 = 16$对。程序依次加入这24个条目。它维护一张表，记录每一对值有多少个名字。一个条目$e$把值对$(u, v)$送到$(u \cup \{e\}_{G_a}, v \cup \{e\}_{G_b})$，其中$\{e\}$是只有这一个条目的名字。所以，从$k + 1$个条目的表出发，只需16步就能得到$k$个条目的表。16对值都出现。测试`TestBehavioursLevelTwo`在`examples/F9/names`中做了这件事。
3. 有一个名字的值是$(\emptyset, \emptyset)$，即空名字。每个条目的条件都是$\mathbb{1}$、$a$、$b$之一，所以它至少满足一个筛选条件。有$14\,804\,377$个名字的值是$(2, 2)$。这约占全部名字的88%。
:::

::: solution exr:fnam-lean
```lean
import Mathlib.SetTheory.ZFC.Basic

inductive Name (P : Type) : Type 1
  | mk (ι : Type) (name : ι → Name P) (cond : ι → P) : Name P

noncomputable def Name.value {P : Type} (G : Set P) : Name P → ZFSet.{0}
  | mk ι name cond => ZFSet.range fun i : {i : ι // cond i ∈ G} => (name i.1).value G

inductive Cond
  | one | a | b

def none' : Name Cond := ⟨Empty, Empty.elim, Empty.elim⟩

def nm (s : Set Cond) : Name Cond := ⟨s, fun _ => none', fun i => i⟩

theorem value_none (G : Set Cond) : none'.value G = ∅ := by
  ext x
  simp [none', Name.value]

theorem value_nm (s G : Set Cond) (h : (s ∩ G).Nonempty) : (nm s).value G = {∅} := by
  obtain ⟨p, hs, hG⟩ := h
  ext x
  simp only [nm, Name.value, ZFSet.mem_range, ZFSet.mem_singleton, value_none]
  exact ⟨fun ⟨_, hi⟩ => hi.symm, fun hx => ⟨⟨⟨p, hs⟩, hG⟩, hx.symm⟩⟩

theorem value_nm_empty (s G : Set Cond) (h : s ∩ G = ∅) : (nm s).value G = ∅ := by
  ext x
  simp only [nm, Name.value, ZFSet.mem_range, ZFSet.notMem_empty, iff_false]
  rintro ⟨⟨⟨p, hs⟩, hG⟩, -⟩
  exact (h ▸ ⟨hs, hG⟩ : p ∈ (∅ : Set Cond))

example : (nm {.a}).value {.one, .a} = {∅} := value_nm _ _ ⟨.a, by simp⟩

example : (nm {.a}).value {.one, .b} = ∅ := value_nm_empty _ _ (by ext x; cases x <;> simp)

example : (nm {.a, .b}).value {.one, .b} = {∅} := value_nm _ _ ⟨.b, by simp⟩
```

一个“名字”是一个由若干名字组成的族，每个成员对应每个索引都有一个条件。名字的值是那些条件属于$G$的成员的值组成的集合。Lean接受这个递归，因为每个成员都是更小的名字。`none'`是空名字，`nm s`是条目为$(\emptyset, p)$（对每个$p \in s$）的名字。两个引理给出了它的值，三个例子是第5.1节表格中的行。族的两个成员可以是同一个名字、同一个条件，所以这个类型的成员比由对组成的集合还多。对值来说这没有区别。
:::
