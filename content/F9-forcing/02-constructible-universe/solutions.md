---
title: 答案与解法
---

## 自我检测

::: answer chk:cstr-opening
1. “$x$是传递集”：$\neg \exists y\, \exists z\ (z \in y \wedge y \in x \wedge z \notin x)$。它只对$\{1\}$不成立。
2. 这个公式表示$x$包含空集。它选出的是$\{1, 2\}$。
3. 不可能。凡是带$y, z \in A$的公式$y \in z$都为假。若交换$0$和$\{1\}$，每个公式的真值不变。所以一个公式要么对两个元素都真，要么对两个元素都假。
:::

::: answer chk:cstr-definable
1. $\operatorname{Def}(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\} = 2$，而$\operatorname{Def}(2) = \{0, 1, \{1\}, 2\} = V_3$。
2. $\forall u\ \bigl(u \in v \leftrightarrow \forall w\ (w \in u \leftrightarrow \forall z\ z \notin w)\bigr)$。它有三个量词。
3. 是。由 @prop:cstr-def-basic 的第 3 部分，$A$ 的有限子集在 $\operatorname{Def}(A)$ 中，而由第 2 部分，它的补集也在其中。
4. 在最后一步。分离公理逐个取出集合$D(A, \varphi, a)$。替换公理把这些集合（每对$(\varphi, a)$对应一个）收进一个集合。
:::

::: answer chk:cstr-levels
1. $\omega + 1$在$L_{\omega + 2}$中且不在$L_{\omega + 1}$中。所以$\{\omega + 1\}$是$L_{\omega + 2}$的子集而不是$L_{\omega + 1}$的子集。它出现在$L_{\omega + 3}$中。同样地，$\omega \in L_{\omega + 1}$产生$\{\omega\} \in L_{\omega + 2}$，而$\{\{\omega\}\}$出现在$L_{\omega + 3}$中。
2. $|L_{\omega + 1}| = |\omega + 1| = \aleph_0$由@prop:cstr-levels的第4条得出。所有素数的集合是算术的，因此根据@prop:cstr-arithmetical，它属于$L_{\omega + 1}$。
3. 不。每个$V_\omega$的子集，都是它的各个元素$x$对应的集合$\{x\}$的并集，而这些集合都在$\operatorname{Def}(V_\omega)$中。
4. 它固定一个从$\kappa$到$\alpha$的双射、一个从$\kappa \times \kappa$到$\kappa$的双射，以及一个从$\omega$到各编码的满射。对有限多个非空集合，按逻辑规则可以从每个集合中选出一个元素。此后，每个$f_\beta$都按规则由前面的映射算出。
:::

::: answer chk:cstr-zf
1. $\{a\}$和$\{a, b\}$是$L_\alpha$的有限子集，所以它们属于$L_{\alpha + 1}$。数对$(a, b) = \{\{a\}, \{a, b\}\}$是$L_{\alpha + 1}$的有限子集，所以它属于$L_{\alpha + 2}$。
2. 它是$\{x \in \mathcal{P}(A) : x \in \mathbf{L}\}$，所以由分离公理在$\mathbf{V}$中存在。它等于$\mathcal{P}(A)$，当且仅当$A$的每个子集都可构造。当$A$有限时，这成立；当$A$无限时，可能不成立。
3. 到$\beta_1$这一步，$L_{\beta_0}$中每个元素的见证都已出现。但$L_{\beta_1}$中有新元素，它们的见证可能落在$L_{\beta_1}$之外。经过无穷多步，并集中的每个元素都在某一步$n$出现，它的见证在步骤$n + 1$出现。
4. 配对、并集和无穷公理成立。对于 $a, b \in L_{\omega + n}$，该对在 $L_{\omega + n + 1}$ 中，$\bigcup a$ 也在其中。替换公理不成立：“$y = \omega + n$”可以在 $L_{\omega + \omega}$ 中用一个从 $\omega$ 数到 $y$ 的有限函数表达。$n \in \omega$ 的值不在一个 $L_{\omega + \omega}$ 的集合中，因为 $L_{\omega + \omega}$ 的每个元素都是某个 $L_{\omega + n}$ 的子集。幂集公理也不成立。@prop:cstr-levels 第 4 部分的方法对每个 $n \ge 1$ 给出一个从 $\omega$ 到 $L_{\omega + n}$ 的映射 $f_n$。在 $L_{\omega + n}$ 上的真值在几个阶段之后被找到，就像 @prop:cstr-arithmetical 中的 $\mathrm{Tr}$ 一样。所以 $f_n \in L_{\omega + \omega}$。此时集合 $d_n = \{k \in \omega : k \notin f_n(k)\}$ 在 $L_{\omega + \omega}$ 中，而不在 $L_{\omega + n}$ 中。所以 $L_{\omega + \omega}$ 中没有元素包含 $L_{\omega + \omega}$ 中 $\omega$ 的所有子集。
:::

::: answer chk:cstr-minimal
1. 由@thm:cstr-minimal知，$\mathbf{L}$是$N_1$的子集，也是$N_2$的子集。
2. $\mathbf{L}^M = L_\delta$。它是 ZF 的模型：@thm:cstr-zf的证明由 ZF 公理推出$\varphi^{\mathbf{L}}$，而这些公理在$M$中成立。所以$\varphi^{\mathbf{L}}$在$M$中成立；这就是说，$\varphi$在$L_\delta$中成立。
3. 要使$L_\alpha \in N$，需要$\alpha \in N$。如果$N$中只有小于$\delta$的序数，我们只能得到$L_\delta \subseteq N$。
4. 在$\mathbf{L}$中，这句话谈论的是在$\mathbf{L}$内部作构造时得到的各个阶段。我们必须证明这些阶段相同。对$\mathbf{HOD}$，这类句子可能为假（@exr:cstr-hod-hod）。
:::

::: answer chk:cstr-recognition
1. 两次都不行。如果$\sigma$在传递集$M$中成立，那么$M \cap \mathbf{Ord}$是极限序数。这里它是$\omega + 1$，也是$\omega_1 + 1$。
2. $\delta$是极限序数，且$L_\delta \subseteq M$。有某个$x \in M$不在任何满足$\alpha \in M$的$L_\alpha$中，所以$L_\delta \ne M$。
3. 在@lem:cstr-reflection中，我们需要可数多个序数$\beta_n < \kappa$的上确界小于$\kappa$。对$\kappa = \omega$这不成立。无穷公理还需要$\kappa > \omega$。
4. 除幂集公理可能例外，ZF 的所有公理在$L_\kappa$中都成立。对$\kappa = \omega_1$和$\mathbf{V} = \mathbf{L}$，幂集公理在其中不成立（@ex:cstr-omega-one）。
:::

::: answer chk:cstr-relative
1. 两者都是$\mathbf{L}$。集合$\omega$和$\{\omega, 5\}$在$\mathbf{L}$中，而$\mathbf{L}$是一个内模型。因此它包含$\mathbf{L}[\omega]$和$\mathbf{L}(\{\omega, 5\})$，并且包含于每一个内模型之中。
2. $\mathbf{L}[x]$是内模型，并且$y \cap \mathbf{L}[x] = y \in \mathbf{L}[x]$。现在对$A = y$使用@thm:cstr-l-of-a的第1部分。
3. $z = \{2n : n \in x\} \cup \{2n + 1 : n \in y\}$。这两个集合都可以在$\mathbf{L}[z]$中由$z$算出。
4. 设$N$是一个包含$\omega$所有子集的内模型。则$\omega$在$N$中的幂集为$\mathbb{R}$，因此$\mathbb{R} \in N$，且$\mathbf{L}(\mathbb{R}) \subseteq N$。另一方面，每个包含$\mathbb{R}$的内模型都包含其元素。其中最小的一个是$\mathbf{L}(\mathbb{R})$。
:::

::: answer chk:cstr-hod
1. 素数集是唯一满足“$x$是所有素数的集合”的集合$x$。所以由@lem:cstr-od-meaning（不带参数）知它在$\mathrm{OD}$中。它的元素是自然数，所以它们在$\mathbf{HOD}$中。
2. 设$x = E(\xi)$，且$y = E(\eta)$。那么$\{x, y\}$是唯一满足$z = \{E(\xi), E(\eta)\}$的集合$z$，对并集也一样。$x$的元素不一定在$\mathrm{OD}$中。集合$\mathbb{R}$属于$\mathrm{OD}$，而一个实数可能没有名字。
3. 最大值为 2、2、1、2 和 1。所以顺序是 $(1, 1) < (0, 0, 1) < (2) < (0, 2) < (2, 0)$。
4. 它用到反射原理，这是一个模式。一条适用于所有公式的定理，得对变量$\varphi$说“$\varphi$在$\mathbf{V}$中为真”，而这种说法表达不出来。
:::

::: answer chk:cstr-computing
1. 原子公式把元素分成两组：$\{00, 11\}$和$\{01, 10\}$，其中0和1代表这两个元素。从每一对出发，改动一个位就到达两个元素各占一个的一组。所以没有哪一组被切开，最后共有两组。$00$和$11$在同一组里，因此只有一个块；不带参数能定义的只有$\emptyset$和$A$。
2. 两种：元素相等的数对，以及元素不同的数对。
3. 当$k = 1$时，原子公式$x = x$和$x \in x$都不把两个元素分开，而“存在$x$”到达唯一的那个单元。所以算法只找到$\emptyset$和$A$。一个变量不够。
4. $\{1\}$公式的否定是：$\neg (\exists y\ y \in x \wedge \exists y\ x \in y)$。
:::

## 练习题

::: solution exr:cstr-one-element
两个集合都恰好有一个元素。所以$\exists y\, \forall z\ (z \in x \leftrightarrow z = y)$是一个这样的公式。集合$0$没有元素，集合$2$有两个元素。
:::

::: solution exr:cstr-l-five
我们有$L_3 = V_3$，包含4个元素。$L_3$是有限的，因此由@prop:cstr-def-finite可知，$L_4 = \mathcal{P}(L_3)$有$2^4 = 16$个元素，$L_5 = \mathcal{P}(L_4)$有$2^{16} = 65536$个。由于$L_4 \subseteq L_5$，共有$65536 - 16 = 65520$个新集合。
:::

::: solution exr:cstr-omega-singleton
$\beta = \omega + 2$。由@prop:cstr-levels的第2部分，$\omega \in L_{\omega + 1}$和$\omega \notin L_\omega$。所以$\{\omega\}$是$L_{\omega + 1}$的有限子集，并且它属于$L_{\omega + 2}$。$L_{\omega + 1}$的一个元素是$L_\omega$的子集，而$\{\omega\}$不是。
:::

::: solution exr:cstr-finite-subsets
第一个断言是@prop:cstr-def-basic的第3部分，取$A = L_\alpha$：公式$x_0 = x_1 \vee \dots \vee x_0 = x_n$以这些元素为参数，定义了该集合。设$\lambda$是极限序数，且$F \subseteq L_\lambda$是有限的。每个元素都属于某个$L_\alpha$，其中$\alpha < \lambda$。设$\alpha$是这些有限多个序数中最大的。于是$F \subseteq L_\alpha$，所以$F \in L_{\alpha + 1} \subseteq L_\lambda$。
:::

::: solution exr:cstr-stage-element
1. 公式$x_0 = x_0$在$L_\alpha$上定义了$L_\alpha$，所以$L_\alpha \in L_{\alpha + 1}$。没有集合是自身的元素。由@prop:cstr-levels的第3部分，$L_\alpha \subseteq V_\alpha$，所以它的秩至多为$\alpha$。由于$\alpha \subseteq L_\alpha$，它的秩至少为$\alpha$。
2. 以参数$b$，公式$x_0 \ne x_1$定义了该集合，因此它属于$L_{\alpha + 1}$。我们证明其序数秩仍为$\alpha$。若$\alpha$是极限，则$L_\alpha \setminus \{b\}$中的序数在$\alpha$中无界。若$\alpha = \gamma + 1$，则$\gamma$与$L_\gamma$属于$L_\alpha$，且二者秩均为$\gamma$。它们不同，因为$\gamma$是无限的，而$\{1\} \in L_\gamma$不是序数。其中之一不是$b$。因此秩为$\alpha$。$L_\alpha \subseteq V_\alpha$的所有元素的秩均低于$\alpha$，所以该集合是新的。不同的$b$产生不同的集合。因此至少有$|L_\alpha| = |\alpha|$个新集合，至多有$|L_{\alpha + 1}| = |\alpha|$个。该数量为$|\alpha|$。
:::

::: solution exr:cstr-rank
1. 设$\alpha$为$x$的构造顺序。则$x \subseteq L_\alpha \subseteq V_\alpha$，因此$x$的秩至多为$\alpha$。
2. @prop:cstr-arithmetical 的集合 $\mathrm{Tr}$ 是 $\omega$ 的无限子集，所以它的秩是 $\omega$。它在 $L_{\omega + 2}$ 中而不在 $L_{\omega + 1}$ 中，所以它的阶是 $\omega + 1$。
3. 集合$L_{\gamma + 1}$是可数的。$\omega$有不可数个无限子集，每个子集的秩都是$\omega$，并且由$\mathbf{V} = \mathbf{L}$，它们都是可构造的。所以其中有一个不在$L_{\gamma + 1}$中，它的构造序大于$\gamma$。
:::

::: solution exr:cstr-h-omega-one
如同$\mathbf{V} = \mathbf{L}$，选择公理成立（@cor:cstr-v-equals-l），且$\omega_1$是正则的。

*$L_{\omega_1} \subseteq H(\omega_1)$.* 设$x \in L_\alpha$，其中$\alpha$是可数无穷序数。集合$L_\alpha$是传递的、可数的，并且$\operatorname{TC}(x) \subseteq L_\alpha$。因此$\operatorname{TC}(x)$是可数的。

*$H(\omega_1) \subseteq L_{\omega_1}$.* 设 $x \in H(\omega_1)$，且设 $T = \{x\} \cup \operatorname{TC}(x)$。这是一个可数的传递集。由 $\mathbf{V} = \mathbf{L}$ 和 @prop:cstr-l-kappa 的第1部分可知，存在一个极限序数 $\delta$，满足 $x \in L_\delta$，使得 $\sigma$ 在 $L_\delta$ 中成立。于是有 $T \subseteq L_\delta$。由 @thm:lsk-downward 知，存在一个可数的 $X$，满足 $T \subseteq X$ 和 $(X, \in) \preccurlyeq (L_\delta, \in)$。设 $\pi$ 为 $X$ 的坍缩，$M$ 是其像。句子 $\sigma$ 在 $X$ 中成立，因此也在 $M$ 中成立，且 $M$ 是传递的。由 @thm:cstr-recognition 知，对某个极限序数 $\gamma$，有 $M = L_\gamma$。由于 $M$ 是可数的，故 $\gamma$ 也是可数的。集合 $T$ 是 $X$ 的一个传递子集，因此 $\pi$ 不会移动它的元素（@lem:absm-collapse）。所以有 $x = \pi(x) \in L_\gamma \subseteq L_{\omega_1}$。
:::

::: solution exr:cstr-l-of-a-cap
两个层级结构都从$\emptyset$开始，并在极限情况下取并集。设$X = L_\alpha[A] = L_\alpha[B]$。由于$X \subseteq \mathbf{L}[A]$，我们有$A \cap X = A \cap \mathbf{L}[A] \cap X = B \cap X$。因此结构$(X, \in, A \cap X)$和$(X, \in, B \cap X)$相同，且$L_{\alpha + 1}[A] = \operatorname{Def}_A(X) = \operatorname{Def}_B(X) = L_{\alpha + 1}[B]$。

设$A = \{x\}$，其中$x \notin \mathbf{L}$。我们用归纳法证明$L_\alpha[A] = L_\alpha$。如果它对$\alpha$成立，那么$A \cap L_\alpha = \emptyset$，因为$x$不在$\mathbf{L}$中。所以新的关系符号处处为假，不产生任何可定义集合。这就得到$L_{\alpha + 1}[A] = L_{\alpha + 1}$。因此$\mathbf{L}[\{x\}] = \mathbf{L}$。集合$x$不是任何阶段的元素，所以公式永远注意不到它。
:::

::: solution exr:cstr-l-singleton
$\mathbf{L}(\{x\})$是包含$\{x\}$的内模型，并且是传递的。所以它包含$x$，也包含$x \cap \mathbf{L}(\{x\}) = x$。由@thm:cstr-l-of-a的第1部分，$\mathbf{L}[x] \subseteq \mathbf{L}(\{x\})$。另一方面，$\mathbf{L}[x]$是包含$x$的内模型，所以它包含$\{x\}$。由定理的第2部分，$\mathbf{L}(\{x\}) \subseteq \mathbf{L}[x]$。两个类相等，并且选择公理在$\mathbf{L}[x]$中成立，所以也在$\mathbf{L}(\{x\})$中成立。
:::

::: solution exr:cstr-v-l-hod
*第一种证明*。由@thm:cstr-hod，$\mathbf{HOD}$是一个内模型。所以$\mathbf{V} = \mathbf{L} \subseteq \mathbf{HOD}$。

*第二种证明。* 我们对$\alpha$归纳，证明$L_\alpha \subseteq \mathrm{OD}$。对$0$以及极限情形，这是显然的。设$x \in L_{\alpha + 1}$，则$x = D(L_\alpha, \varphi, a)$，其中$\varphi = d(n)$是一个编码，$a$是一个赋值，其值为$a_1, \dots, a_k \in L_\alpha$。由归纳假设，对某个序数$\xi_i$，有$a_i = E(\xi_i)$。所以$x$是满足$z = D(L_\alpha, d(n), (E(\xi_1), \dots, E(\xi_k)))$的唯一的集合$z$。这就用序数$\alpha, n, \xi_1, \dots, \xi_k$命名了$x$，所以由@lem:cstr-od-meaning，$x \in \mathrm{OD}$。因此$\mathbf{L} \subseteq \mathrm{OD}$。如果$\mathbf{V} = \mathbf{L}$，那么每个集合以及它的传递闭包中的每个元素都在$\mathrm{OD}$中，并且$\mathbf{HOD} = \mathbf{V}$。
:::

::: solution exr:cstr-v-omega
1. $V_\omega = L_\omega$是@prop:cstr-levels的第3部分。$V_{\omega + 1}$包含$\omega$的所有子集，因此它是不可数的，而$L_{\omega + 1}$是可数的。集合$\mathrm{Tr}$在$V_{\omega + 1}$中但不在$L_{\omega + 1}$中。
2. 如$\alpha > \omega$，我们有$\mathcal{P}(\omega) \subseteq V_{\omega + 1} \subseteq V_\alpha = L_\alpha$。所以$2^{\aleph_0} \le |L_\alpha| = |\alpha|$。
3. 设 $\alpha_0 = \gamma + 1$。由 $\mathbf{V} = \mathbf{L}$，集合 $V_{\alpha_n}$ 的每个元素都处于某个阶段，且由替换公理，存在一个序数 $\alpha_{n + 1} > \alpha_n$，使得 $V_{\alpha_n} \subseteq L_{\alpha_{n + 1}}$。取最小的一个。设 $\alpha = \sup_n \alpha_n$。则 $V_\alpha = \bigcup_n V_{\alpha_n} \subseteq \bigcup_n L_{\alpha_{n + 1}} = L_\alpha \subseteq V_\alpha$。
:::

::: solution exr:cstr-new-reals
1. 偶数集合属于$L_{\omega + 1}$而不属于$L_\omega$，所以$\omega \in Z$。集合$\mathrm{Tr}$属于$L_{\omega + 2}$而不属于$L_{\omega + 1}$，所以$\omega + 1 \in Z$。
2. 在$\mathbf{L}$中，句子$\mathbf{V} = \mathbf{L}$成立。所以@exr:cstr-h-omega-one在$\mathbf{L}$中读作：对每个$\beta = \omega_1^{\mathbf{L}} = \omega_1$，若$\mathbf{L}$中的集合是$\omega$的子集，则它在$L_\beta$中。假设$Z$是可数的。因为$\omega_1$是正则的，所以存在$\gamma < \omega_1$，满足$\gamma > \omega$和$Z \subseteq \gamma$。那么从$\gamma + 1$到$\omega_1$的任何阶段都不会得到$\omega$的新子集，所以$\mathcal{P}(\omega) \cap \mathbf{L} \subseteq L_\gamma$。现在$\gamma < \omega_1^{\mathbf{L}}$，所以$\gamma$在$\mathbf{L}$中是可数的。由$\mathbf{L}$中@prop:cstr-levels的第4部分，$L_\gamma$在$\mathbf{L}$中也是可数的。所以在$\mathbf{L}$中，$\omega$的幂集是可数的。这与$\mathbf{L}$中的康托尔定理矛盾。
:::

::: solution exr:cstr-quantifiers
| 量词 | $V_3$的子集 | 个数 |
|---|---|---|
| 0 | $\emptyset$, $V_3$ | 2 |
| 1 | $\{0\}$, $\{1\}$, $\{0, 1\}$, $\{\{1\}, 2\}$, $\{1, \{1\}, 2\}$, $\{0, \{1\}, 2\}$ | 6 |
| 2 | $\{\{1\}\}$, $\{2\}$, $\{0, \{1\}\}$, $\{0, 2\}$, $\{1, \{1\}\}$, $\{1, 2\}$, $\{0, 1, \{1\}\}$, $\{0, 1, 2\}$ | 8 |

一个集合和它的补集位于同一行。手工由成对的单元格得到前两行：$\exists y\ x \in y$给出$\{0, 1\}$，$\exists y\ y \in x$给出$\{1, \{1\}, 2\}$。第三个集合是$\{x : x \text{ is not related to some } y \ne x\} = \{0, \{1\}, 2\}$。这三个集合与$V_3$的并集，连同它们的补集，就是前两行的八个集合。其余集合对应第2.1节中至多有两个量词的公式。包`examples/F9/constructible`中的函数`TestCensus`和`TestShortFormulas`用来检验该表。
:::

::: solution exr:cstr-lean
```lean
import Mathlib.ModelTheory.Definability

open FirstOrder

example {L : Language} {M : Type*} [L.Structure M] [Finite M] (s : Set M) :
    (Set.univ : Set M).Definable₁ L s := by
  have single (a : M) : (Set.univ : Set M).Definable₁ L {a} :=
    ⟨(Language.Term.var 0).equal (Language.Constants.term (L.con ⟨a, trivial⟩)), by
      ext v; simp⟩
  induction s, Set.toFinite s using Set.Finite.induction_on with
  | empty => exact Set.definable_empty
  | insert _ _ ih => exact (single _).union ih
```

第一步表明，含有一个元素的集合$a$可通过带参数$a$的公式$x_0 = a$来定义。然后我们对有限集合$s$进行归纳。空集是可定义的，两个可定义集合的并集也是可定义的。这是@prop:cstr-def-basic第3部分的证明。
:::

::: solution exr:cstr-inner-model-test
1. 我们用@prop:absm-axiom-tests。外延性与基础公理在传递类$N$中成立，分离公理按假设成立。$N$包含$\omega$，所以无穷公理成立。对其他每个公理，我们需要$N$中的一个元素$y$，它包含$N$中的某些元素。只要这些元素在$\mathbf{V}$中构成一个集合$x$就够了。于是$x \subseteq N$，且对某个$y \in N$，$x \subseteq y$。
   - *配对：* $x = \{a, b\}$，其中$a, b \in N$。
   - 并集：$x = \bigcup A$与$A \in N$。由于$N$具有传递性，因此$x \subseteq N$。
   - *幂集：* $x = \mathcal{P}(A) \cap N$。
   - *替换：* $x$是$z \in N$的值的集合，这些值是公式对$A$中各元素给出的。由$\mathbf{V}$中的替换公理，它存在。

   所以$N$是一个传递类，它包含所有序数，并满足 ZF。
2. 设$N$为内模型，$x \subseteq N$为集合。设$\beta$为高于$x$所有元素的秩的序数。由@prop:absm-recursive-notions，秩对$N$是绝对的。因此$N$包含$N$所称的$V_\beta$，而这就是$V_\beta \cap N$。它是$N$的元素，且$x$是它的子集。
:::

::: solution exr:cstr-dc
1. 写$N = \mathbf{L}(\mathbb{R})$。集合$\mathbb{R}$是$\omega$在$N$中的幂集，所以它在$N$中有无参数的定义。设$s_\xi$为第$\xi$个序数的有限序列，如第2.8节所述。对$r \in \mathbb{R}$，设$F(\xi, r) = x$当且仅当$s_\xi = (\beta, n, \gamma_1, \dots, \gamma_k)$；并且$x$是$V_\beta \cap N$中唯一的元素。
$$ (V_\beta \cap N, \in) \models d(n)[x, r, \gamma_1, \dots, \gamma_k] . $$
   在所有其他情况下，令$F(\xi, r) = \emptyset$。如同@lem:cstr-od-meaning，$N$中的反射表明：如果$x$是$N$中唯一的元素，且该元素在$N$中满足一个以序数和一个实数为参数的公式，那么$x$是$F$的一个值。

   我们对$\alpha$作归纳，证明每个$x \in L_\alpha(\mathbb{R})$都是$F$的一个值。当$\alpha = 0$时，集合$x$是$\mathbb{R}$，也就是一个实数或一个自然数。极限的情形是清楚的。设$x = D(L_\alpha(\mathbb{R}), d(n), a)$，其值为$a_1, \dots, a_k$。由归纳法，$a_i = F(\xi_i, r_i)$。设$p$是从$\omega \times \omega$到$\omega$的可定义双射，设$r = \{p(i, m) : 1 \le i \le k,\ m \in r_i\}$。这一个实数给出了所有$r_i$。因此，$x$可以在$N$中用序数$\alpha, n, \xi_1, \dots, \xi_k$和实数$r$命名，因为阶段$L_\alpha(\mathbb{R})$对$N$是绝对的。
2. 设$x \in X$，$r \in \mathbb{R}$。如果存在$\xi$，使得$F(\xi, r) \in X$且$x \mathrel{R} F(\xi, r)$，取其中最小的一个，并令$g(x, r) = F(\xi, r)$。否则，$g(x, r)$无定义。函数$g$属于$N$。对每个$x \in X$，存在$y \in X$使得$x \mathrel{R} y$，并且对某些$\xi$与$r$，有$y = F(\xi, r)$。因此，对每个$x$，存在$r$，使得$g(x, r)$有定义。

   设$P$为所有满足$g(x, r)$有定义的数对$(x, r)$的集合。对每个$(x, r) \in P$，存在数对$(x', r') \in P$满足$x' = g(x, r)$。在$\mathbf{V}$中，由依赖选择，对每个$n$，存在数对$(x_n, r_n) \in P$满足$x_{n + 1} = g(x_n, r_n)$。集合$r = \{p(n, m) : m \in r_n\}$是一个实数，所以$r \in N$。在$N$中，我们从$x_0$、$r$和$g$进行递归：从$r$读出$r_n$，并令$x_{n + 1} = g(x_n, r_n)$。于是序列$(x_n)$在$N$中，且对每个$n$，有$x_n \mathrel{R} x_{n + 1}$。这些选择在$\mathbf{V}$中作出，而一个实数把它们全部带到$N$中。
:::

::: solution exr:cstr-goedel-operations
1. $\{(0, 1), (0, 2), (1, 2)\}$.
2. 设$E_2 = E(A \times A)$。它的逆是$\{(v, u) \in A \times A : u \in v\}$。我们首先取$i < j$。如果$i > 1$，那么$A^{i-1} \times E_2$由满足$x_i \in x_j$的数对$(p, (x_i, x_j))$组成，而$R$把它变成数对$((p, x_i), x_j)$的集合。如果$i = 1$，我们保留$E_2$。现在我们有一个数对$(q, x_j)$的集合$X$，其中$q = (x_1, \dots, x_i)$。集合$Q(X \times A)$由满足$(q, x_j) \in X$与$y \in A$的数对$((q, y), x_j)$组成。所以它把一个新项放在最后一项的前面。我们把这一过程做$j - i - 1$次。然后从右边乘以$A$，共$n - j$次。对$i > j$，我们从$E_2$的逆开始，并交换$i$与$j$的角色。
3. 我们可以把$\varphi$写成$\neg$、$\wedge$和$\exists$的形式。由于$A$是传递的，$x_i = x_j$可以换成$\neg \exists z\, \neg (z \in x_i \leftrightarrow z \in x_j)$。通过更换约束变量，我们可以假设关于$(x_1, \dots, x_n)$的公式中的每个量词都约束变量$x_{n + 1}$。设$[\varphi]_n \subseteq A^n$为使$\varphi$成立的元组的集合。那么$[x_i \in x_i]_n = \emptyset = A \setminus A$，而其他原子公式属于第2部分。又有$[\neg \varphi]_n = A^n \setminus [\varphi]_n$，且$[\varphi \wedge \psi]_n = [\varphi]_n \cap [\psi]_n$，其中$X \cap Y = X \setminus (X \setminus Y)$。最后，$[\exists x_{n + 1}\, \psi]_n = \operatorname{dom}([\psi]_{n + 1})$，因为$A^{n + 1}$中的元组是$A^n$中的一个元组与$A$中一个元素的数对。
4. 设$\varphi$用参数$p_1, \dots, p_k$定义一个集合$D \subseteq A$。我们把它写成：参数是$x_1, \dots, x_k$的值，元素是$x_{k + 1}$的值。如果$k = 0$，那么$D = [\varphi]_1$。如果$k \ge 1$，那么元组$\bar{p} = (p_1, \dots, p_k)$由其各分量按数对$\{X, Y\}$构成，$P = \{\bar{p}\} = \{\bar{p}, \bar{p}\}$也一样。集合$S = [\varphi]_{k + 1} \cap (P \times A)$由满足$b \in D$的数对$(\bar{p}, b)$组成。所以$D = \operatorname{dom}(S^{-1})$。

八个运算足以处理所有公式，因为公式是由有限种步骤构建的。每个运算由一个$\Delta_0$公式给出。因此，这条途径通向$\mathbf{L}$，而不需要真值关系。
:::

::: solution exr:cstr-hod-hod
1. 对$\mathbf{L}$，我们取满足$x \in L_\alpha$的$x \in \mathbf{L}$，并使用$L_\alpha^{\mathbf{L}} = L_\alpha$。所以$x \in \mathbf{L}$的理由是一个事实，$\mathbf{L}$也看到了这个事实。对$x \in \mathbf{HOD}$，理由是一个名称：$x$是$V_\beta$中唯一满足$(V_\beta, \in) \models \varphi[x, \bar{\gamma}]$的元素。集合$V_\beta$不一定在$\mathbf{HOD}$中。$\mathbf{HOD}$所称的$V_\beta$是较小的集合$V_\beta \cap \mathbf{HOD}$。在那里，$\varphi$可能对另一个元素成立，可能对几个元素成立，也可能对任何元素都不成立。所以“阶段是绝对的”这一步不成立，因为阶段$V_\beta$依赖于幂集。集合$x$在$\mathbf{HOD}$中，但它的名称可能只在$\mathbf{V}$中有效。
2. 由@thm:cstr-hod，$\mathbf{HOD}$满足 ZF。ZF 证明了$\mathbf{L} \subseteq \mathbf{HOD}$。我们在$\mathbf{HOD}$中读取这个定理，得到$\mathbf{L}^{\mathbf{HOD}} \subseteq \mathbf{HOD}^{\mathbf{HOD}}$。由@thm:cstr-minimal，$\mathbf{L}^{\mathbf{HOD}} = \mathbf{L}$。第二个包含关系是显然的，因为$\mathbf{HOD}^{\mathbf{HOD}}$由$\mathbf{HOD}$的元素组成。
3. 是的。在$\mathbf{L}$中，句子$\mathbf{V} = \mathbf{L}$为真，并且由@exr:cstr-v-l-hod，它蕴含$\mathbf{V} = \mathbf{HOD}$。

由@mcaloon1974，序列$\mathbf{HOD}$、$\mathbf{HOD}^{\mathbf{HOD}}, \dots$不必在第一项处停止。该证明使用力迫法，此处不给出。
:::
