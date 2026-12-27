---
title: 答案与解法
---

## 自我检测

::: answer chk:absm-opening
1. 三．数对$\{a, b\}$属于$V_3$当且仅当$a, b \in V_2 = \{0, 1\}$。这些数对是$\{0\}$、$\{1\}$和$\{0, 1\}$。
2. 在$V_3$中是错误的：它的元素$0$、$1$、$\{1\}$和$2$分别有0、1、1和2个元素。在$V_4$中是正确的，例如对于$\{0, 1, 2\}$。
3. 集合$1 = \{0\}$和$\{0, 2\}$。第二个集合的元素$2$不在$\{0, 1, \{0, 2\}\}$中，因此两个集合仅在$0$处有相同的元素。
:::

::: answer chk:absm-relativization
1. 首先 $\varphi$ 是 $\exists y\, \forall z\, (z \in y \leftrightarrow \forall u\, (u \in z \to u \in x))$。所以 $\varphi^M$ 是
$$ \exists y\, \Bigl( y \in M \wedge \forall z\, \bigl( z \in M \to ( z \in y \leftrightarrow \forall u\, (u \in M \to (u \in z \to u \in x)) ) \bigr) \Bigr) . $$
2. 是的，这个句子是$\exists x \in M\ \forall y \in M\ (y \notin x)$。集合$1 = \{0\}$就是一个这样的$x$，因为$0 \notin M$。它从内部看起来是空的。
3. $T$ 推出 $\exists x\, (x \in N)$ 的假设不成立。对于 $N = \emptyset$，每个以 $\forall$ 开头的句子都是真的。因此，所有以 $\forall$ 开头的公理都是真的。无穷公理以 $\exists$ 开头，且为假。句子 $\exists x\, (x = x)$，尽管逻辑证明了它，但在这种 $N$ 下也是假的。
:::

::: answer chk:absm-axioms
1. 配对成立：对于$a, b \in \omega$取$c = \max(a, b) + 1$。并集成立，因为$\bigcup n \subseteq n$。分离不成立：集合$\{1\}$是$2$的子集，由“$x$非空”定义，而$\{1\}$不是自然数。
2. $\mathbb{R}$是不可数的，因此不属于$H(\omega_1)$。割是一个有理数集合。每个有理数都是可数的，而割是由这些有理数构成的可数集合。因此，根据@lem:absm-h-kappa的第3部分，每个实数都属于$H(\omega_1)$。
3. 替换。取$A = \omega$，让$\psi(n, y)$说$y = \omega + n$。在$V_{\omega + \omega}$中每个值都存在，但包含所有这些元素的集合的秩至少为$\omega + \omega$。在$H(\omega_1)$中，集合$\{\omega + n : n \in \omega\}$是可数个可数序数的可数集，因此它也存在。
:::

::: answer chk:absm-delta-zero
1. “$z = x \cap y$”是$\forall u \in z\ (u \in x \wedge u \in y) \wedge \forall u \in x\ (u \in y \to u \in z)$。“$x$是单元素集”是$\exists y \in x\ \forall u \in x\ (u = y)$。
2. “存在一个从$x$到$y$的双射$f$”是$\Sigma_1$，因为“$f$是从$x$到$y$的双射”是$\Delta_0$。因此它是向上绝对的。假设存在一个可数的传递模型$M$ of ZFC。那么该命题对于$M$不绝对，因此由@cor:absm-sigma-one可知，它在ZFC中不等价于一个$\Pi_1$公式。因为$M$包含在$\mathbf{V}$中等基数而在$M$中不等基数的无限集，正如$\omega$和$\omega_1^M$所示。
3. 是的，“$\alpha$是基数”是$\Pi_1$。如果函数$f \in M$将$\alpha$的一个元素映射到$\alpha$，那么$f \in N$，并且在那里也成立。所以该命题从$N$下降到$M$。
:::

::: answer chk:absm-recursion
1. 最小定义域是$\{x\} \cup \operatorname{TC}(x) = \{0, 1, \{1\}, \{\{1\}\}, x\}$。近似为
$$ \{(0, 0), \ (1, 1), \ (\{1\}, 2), \ (\{\{1\}\}, 3), \ (x, 4)\} . $$
2. 序数之和是绝对函数，由@prop:absm-recursive-notions可知；又由@def:absm-absolute知，它在$M$的元素上的取值属于$M$。正如$\omega \in M$，同样有$\omega + \omega \in M$。
3. 证明需要一个函数$\rho \in M$，使得只要$y \mathrel{R} x$，就有$\rho(y) < \rho(x)$。无论$M$中还是外部，都不存在这样的函数，因为$\rho(0) > \rho(2) > \rho(4) > \cdots$将是一个递减的序数序列。失败的步骤是$M$内的递归。其证明构造近似值，并取出没有被任何近似值达到的点构成的集合$X$。在$\mathbf{V}$中，这个$X$是偶数集。$M$既没有这个集合，也没有这些近似值，所以该证明不能在$M$中进行。
:::

::: answer chk:absm-well-founded-sets
1. $\emptyset$在$\mathrm{WF}$中。又，因为$b \ne a$，所以$a \cap b$是空集，故它在$\mathrm{WF}$中。集合$a$不是：$\{a, b\}$没有$\in$-最小元，因为$b \in a$且$a \in b$。集合$\{a, 1\}$含有元素$a \notin \mathrm{WF}$，且$\mathrm{WF}$是传递的。所以$\{a, 1\}$不在$\mathrm{WF}$中。
2. 在@lem:absm-wf的第2部分中，$x$的元素的秩必须构成一个集合。分离、配对、并集、幂集、替换和选择的步骤都用这一部分。替换也用于按所有序数递归定义阶段$V_\alpha$。
3. 我们需要一个理论$T$，能在$V_\alpha$中证明ZF的每条公理。若ZF去掉基础公理后是一致的，那么对任一$\alpha$，它不能证明所有公理都有这样的阶段，即它不能证明存在一个阶段满足所有公理。这样的证明将给出ZF的一致性，与哥德尔第二定理矛盾。
:::

::: answer chk:absm-ctm
1. 坍缩。莫斯托夫斯基定理需要一个外延关系，这正是$N$中的外延公理。
2. 我们有$\pi(0) = 0$、$\pi(\{0\}) = \{0\} = 1$和$\pi(\omega) = \{\pi(0), \pi(1)\} = 2$，因为$\omega \cap N = \{0, 1\}$。$N$不是初等子模型。在每个满足$\omega \in V_\beta$的$V_\beta$中，集合$2$都可定义，所以它会在$N$中。
3. 由元素个数归纳，用$M$中的配对与并集，$M$包含每个自然数的有限集。它也包含每个程序列出的集合。“程序$p$列出$n$”是说存在一个有限计算。这样的计算可以用一个自然数编码，所以这句话在$M$中含义相同，分离得到这个集合。
4. ZFC 证明，对每个有限列表，该列表都有一个模型。这是每个列表一个定理，有无穷多个证明。ZFC 内的紧致性需要一句“ZFC 的每个有限公理列表都有一个模型”。从无穷多个分别的定理，ZFC 得不到这句陈述的一个有限证明。由@prop:absm-no-model，若 ZFC 一致，它就不能证明它。
:::

::: answer chk:absm-elementary-submodels
1. 不，$\delta_X \notin X$：因为$\delta_X = X \cap \omega_1$是可数序数，$\delta_X \in X$会得到$\delta_X \in \delta_X$。集合$\mathcal{P}(\omega)$属于$H(\omega_2)$当且仅当$2^{\aleph_0} \le \aleph_1$。所以若连续统假设成立，$\mathcal{P}(\omega)$可在$H(\omega_2)$中定义，且它属于$X$。若连续统假设不成立，它甚至不在$H(\omega_2)$中。
2. 设 $\alpha < \delta_X$。则 $\alpha \in X$。集合 $f(\alpha)$可由 $f$ 和 $\alpha$ 定义，因此 $f(\alpha) \in X$。又 $f(\alpha) < \omega_1$，所以 $f(\alpha) \in X \cap \omega_1 = \delta_X$。
3. 就是$X$本身。$X$的每个元素都是可数的，所以由@prop:absm-submodels的第1部分，$X$是传递的。传递集的坍缩是恒等映射。
:::

::: answer chk:absm-computing
1. $9 = 8 + 1 = 2^3 + 2^0$，所以该集合是$\{0, 2\}$。它不是传递的：有$1 \in 2$，但$1$不是它的元素。
2. 在$V_3$中是错误的：$\{1\}$非空，其唯一元素$1$也非空。在$\{0, 1\}$中是正确的，因为唯一的非空集合是$1 = \{0\}$。
3. $M$有非空元素。取其中秩最小的一个$x$。$x$的每个元素都在$M$中，秩更小，所以是空集。因此$x = \{0\} = 1$。
:::

## 练习题

::: solution exr:absm-union
1. $V_3 = \{0, 1, \{1\}, 2\}$。其元素的并是$0 \cup \{0\} \cup \{1\} \cup \{0, 1\} = \{0, 1\} = 2$。一般地，设$A \in V_4$。则$A \subseteq V_3$，且$A$的每个元素的每个元素都在$V_2$中。所以$\bigcup A$是$V_2$的子集，且它在$V_3 \subseteq V_4$中。由@prop:absm-axiom-tests的第4部分，该公理成立。
2. 设$A = \{1, \{1\}\}$。则$\bigcup A = \{0\} \cup \{1\} = \{0, 1\}$。集合中的一个元素$u$必须包含$0$和$1$。但$0$没有元素，$1$只有$0$，$\{1\}$只有$1$，而$\{1, \{1\}\}$不包含$0$。所以不存在这样的$u$。
:::

::: solution exr:absm-code
$\{1\}$的代码是2，所以$\{0, \{1\}\}$的代码是$2^0 + 2^2 = 5$。反之，$20 = 2^4 + 2^2$。代码2属于$\{1\}$，代码$4 = 2^2$属于$\{\{1\}\}$。所以20是$\{\{1\}, \{\{1\}\}\}$的代码。这两个集合都不是传递的：它们都有元素$\{1\}$，而$1$不是它们的元素。
:::

::: solution exr:absm-natural
自然数是一个传递集$x$，被$\in$线性序排列，满足$x$，且$x$的每个元素是空集或后继。设$Z(y)$为公式
$$ \forall u \in y\ (u \ne u) \ \vee\ \exists u \in y\ \forall v \in y\ (v \in u \vee v = u) . $$
对序数$y$，它表示$y$是空集或有最大元。所以该公式是
$$ \forall y \in x\ \forall z \in y\ (z \in x) \ \wedge\ \forall y \in x\ \forall z \in x\ (y \in z \vee y = z \vee z \in y) \ \wedge\ Z(x) \ \wedge\ \forall y \in x\ Z(y) . $$
所有量词都是有界的。对$x = \{1\}$，第一部分不成立：$y = 1$和$z = 0$有$z \in y \in x$和$z \notin x$。其他部分成立。
:::

::: solution exr:absm-pairing-infinity
$V_\omega$就是这样的集合。若$a, b \in V_n$，则$\{a, b\} \in V_{n+1}$，所以配对公理成立。归纳集是无限的，而$V_\omega$的每个元素都有限，所以无穷公理不成立。

这样的集合不能是既有限又非空。设$a$是有限传递集$M \neq \emptyset$中秩最大的元素。若集合$c \in M$满足$a \in c$，它的秩会更大。所以配对公理对$a, a$不成立。在空集中，配对公理成立，但空集不算模型。
:::

::: solution exr:absm-onto
“$f$是函数”是$\Delta_0$，由@prop:absm-basic-notions可得。一般地，$f$中一对坐标需要三个界。公式其余部分说：$f$中的每一对从$a$到$b$，每个$x \in a$都有值，且每个$y \in b$都是值：
$$ \forall p \in f\ \exists x \in a\ \exists y \in b\ (p = (x, y)) \ \wedge\ \forall x \in a\ \exists p \in f\ \exists y \in b\ (p = (x, y)) \ \wedge\ \forall y \in b\ \exists p \in f\ \exists x \in a\ (p = (x, y)) . $$
这里的界限是$a$和$b$，因为三个集合均已给出。

例如，设$a = b = 1$和$f = \{(0, 0)\}$，它把$1$映射到$1$。设$M' = \{0, 1, f\}$。$f$的唯一元素是对$(0, 0) = \{1\}$，它不在$M'$中。所以在$M'$内部看，集合$f$是空的。对$y = 0 \in b$，$M'$中没有$p \in f$，最后一部分不成立。
:::

::: solution exr:absm-countable
1. “$x$是可数的”是说存在从$x$到$\omega$的单射函数$f$。设$f \in M$是在$M$意义下的这样的函数。“从$x$到$\omega$的单射函数”对$M$、对$N$都是绝对的，且$f \in N$。所以$f$表明$x$在$N$中可数。
2. 设$M$是ZFC的一个可数传递模型，设$x = \omega_1^M$是$M$中不可数的最小序数。它是可数集$M$的子集，所以在$\mathbf{V}$中是可数的。由定义可知，它在$M$中不可数。
3. 向上绝对公式的否定是向下绝对的。所以“$x$不可数”从$N$下降到$M$。
:::

::: solution exr:absm-h-omega
由@lem:absm-h-kappa的第1部分取$\kappa = \omega$，得$H(\omega) \subseteq V_\omega$。反过来，设$x \in V_\omega$。则对某个$n$，有$x \in V_n$。集合$V_n$是传递的，所以$\operatorname{TC}(x) \subseteq V_n$。由归纳，$V_n$有限，因为有限集的幂集有限。所以$\operatorname{TC}(x)$有限，且$x \in H(\omega)$。

无穷公理不成立，因为$V_\omega$的每个元素都有限。ZFC 的其他公理在那里都成立（@thm:zfc-hf-model）。这不与@thm:absm-h-kappa矛盾，因为它需要一个不可数的$\kappa$。
:::

::: solution exr:absm-h-omega-one
*下界。* 每个$\omega$的子集都在$H(\omega_1)$中，所以$|H(\omega_1)| \ge 2^{\aleph_0}$。

*上界。* 设$x \in H(\omega_1)$。集合$\{x\} \cup \operatorname{TC}(x)$可数且非空，所以存在从$\omega$到它的满射$f$。我们可以取$f$，使$f(0) = x$。设
$$ E = \{(m, n) \in \omega \times \omega : f(m) \in f(n)\} . $$
我们证明$E$决定$x$。集合$\{x\} \cup \operatorname{TC}(x)$包含其元素的元素，且$f$是满射。所以对每个$n$，$f(n) = \{f(m) : m \mathrel{E} n\}$。设$f'$和$x'$导出同一关系$E$。若$f \ne f'$，取$n$和$f(n) \ne f'(n)$，使$\operatorname{rank}(f(n))$最小。对$m \mathrel{E} n$，$f(m)$的秩更小，所以$f(m) = f'(m)$。于是
$$ f(n) = \{f(m) : m \mathrel{E} n\} = \{f'(m) : m \mathrel{E} n\} = f'(n) , $$
这是一个矛盾。所以$f = f'$且$x = f(0) = f'(0) = x'$。

利用选择公理，我们为每一个$x$选择一个$f$。这给出一个从$H(\omega_1)$到$\mathcal{P}(\omega \times \omega)$的一一对应函数，其有$2^{\aleph_0}$个元素。
:::

::: solution exr:absm-v-omega-one
设 $A$ 是所有良序 $\omega$ 的关系 $W \subseteq \omega \times \omega$ 的集合。它的序数小于 $\omega + \omega$，所以 $A \in V_{\omega_1}$。设 $\psi(W, \alpha)$ 为公式“$\alpha$ 是一个序数，且存在从 $(\omega, W)$ 到 $(\alpha, \in)$ 的一个同构 $f$”。

对于$W \in A$，序型$\alpha$是一个可数序数，因此$\alpha \in V_{\omega_1}$。同构$f$是$\omega \times \alpha$的一个子集，所以它的秩是可数的且$f \in V_{\omega_1}$。$\psi$中“存在”之后的部分可以写成一个$\Delta_0$公式。因此$\psi$在$V_{\omega_1}$和$\mathbf{V}$中意义相同，对这些$W$和所有$\alpha < \omega_1$而言成立。对每一个$W \in A$，都恰好存在一个这样的$\alpha$。

假设替换在$V_{\omega_1}$中成立。那么某个$B \in V_{\omega_1}$包含所有这些序型。对每个无限数$\alpha < \omega_1$，从$\omega$到$\alpha$的双射给出一个类型为$\alpha$的关系$W \in A$。所以$B$包含所有无限可数序数，且$\operatorname{rank}(B) \ge \omega_1$。这对$V_{\omega_1}$的一个元素不成立。
:::

::: solution exr:absm-intersection
1. 集合$M \cap N$是传递的，因为$M$和$N$都传递。设$a, b \in M \cap N$。那么$\{a, b\}$既属于$M$，又属于$N$，所以它属于$M \cap N$。由@prop:absm-axiom-tests的第3部分，配对公理成立。
2. 在$\omega$中取$c = \max(a, b) + 1$。对于$N$，先证明每个$N_n$都传递：对$N_0$成立，而新元素$N_n$的元素都属于$N_n$。所以$N$传递。若$a, b \in N$，则两者都在某个$N_n$中，且$N_n \in N$。所以配对公理在$N$中成立。

   一个元素$N_n$属于$N$包含$\{1\}$，而它不是序数。所以$N_n$不是序数，并且$N_n \notin \omega$。又$\{1\} \notin \omega$。所以$\omega \cap N = \{0, 1\} = 2$。没有$2$的元素包含$1$，所以配对公理对$1, 1$不成立。在$\omega$中，这一对的见证是$2$，在$N$中是$N_0$，而这两个模型没有共同的见证。
:::

::: solution exr:absm-cofinality
1. 设$\mu = \operatorname{cf}^M(\lambda)$。存在从$\mu$到$\lambda$的函数$f \in M$，其值域在$\lambda$中无界。这是关于$f$、$\mu$、$\lambda$的一个$\Delta_0$命题：对每个$\beta \in \lambda$，$f$的某个取值不小于$\beta$。所以它在$N$中成立，且$f \in N$。$N$中的共尾度是在$N$中有这种函数的最小序数，所以$\operatorname{cf}^N(\lambda) \le \mu$。

   若$\lambda$是$N$中的正则基数，则$\lambda = \operatorname{cf}^N(\lambda) \le \operatorname{cf}^M(\lambda) \le \lambda$。因此$\operatorname{cf}^M(\lambda) = \lambda$，且$\lambda$是$M$中的正则基数。
2. 设$M$是ZFC的一个可数传递模型，$N = \mathbf{V}$和$\lambda = \omega_1^M$。在$M$中，这是一个后继基数，因此$\operatorname{cf}^M(\lambda) = \lambda$。在$\mathbf{V}$中，它是一个可数极限序数，因此其紧致性为$\omega$。
:::

::: solution exr:absm-height
1. 若$\beta \in M$是序数且$\gamma < \beta$，则$\gamma \in M$，因为$M$是传递的。所以$M$中的序数恰好是小于$\alpha$的序数，以及$M \cap \mathbf{Ord} = \alpha$。序数$\beta$的秩是$\beta$，因此$\beta \in V_{\omega + \omega}$当且仅当$\beta < \omega + \omega$，此处为$\alpha = \omega + \omega$。对于$H(\omega_1)$，由@lem:absm-h-kappa的第2部分得$\alpha = \omega_1$。
2. 由@prop:absm-recursive-notions可知，这三个函数在$M$上是绝对的。因此，它们在$M$的序数上的取值属于$M$，且这些值是小于$\alpha$的序数。由于$\omega \in M$，故也有$\omega^\omega \in M$，所以$\alpha > \omega^\omega$。序数$\alpha$也大于每一个$\omega^{\omega^\omega}, \omega^{\omega^{\omega^\omega}}, \dots$。
:::

::: solution exr:absm-compute
共有111个这样的集合。按元素个数分类如下：

| 元素 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 集合 | 1 | 1 | 2 | 9 | 24 | 74 |

扩张公理和基础公理在所有111个集合中都成立。分离公理在15个集合中成立，并集公理在107个中成立，选择公理在6个中成立，替换公理只在$\{0\}$中成立。这里的选择公理是带选择函数的形式。以互不相交族表述的选择公理在107个集合中成立。配对公理、幂集公理和无穷公理在任何集合中都不成立。这与@prop:absm-finite-models一致。

集合$\{0\}$满足的公理最多，九条中满足六条。集合$\{0, 1\}$其次，满足五条：它不满足替换公理。包`examples/F9/models`中的函数`TestSmall`检验这些数值。
:::

::: solution exr:absm-lean
```lean
import Mathlib.SetTheory.ZFC.Rank

open Order

example (x y : ZFSet) :
    (ZFSet.pair x y).rank = succ (succ (max x.rank y.rank)) := by
  rw [ZFSet.pair, ZFSet.rank_pair, ZFSet.rank_singleton, ZFSet.rank_pair,
    ← succ_max, ← succ_max, max_eq_right (succ_le_succ (le_max_left _ _))]
```

第一步 `rw` 展开这一对。接下来的三个步骤求出 $\operatorname{rank}(x) + 2$ 和 $\max(\operatorname{rank}(x) + 1, \operatorname{rank}(y) + 1) + 1$ 的最大值。引理 `succ_max` 将最大值中的后继项提取出来，最后一步去掉较小的项。
:::

::: solution exr:absm-wrong-numbers
1. 设$E$是良基础的。由于扩张性属于$\Lambda$，莫斯科维定理给出一个同构$\pi$，将$(M, E)$同构到$(N, \in)$上，且$N$是传递的。在$(N, \in)$中，元素$\pi(\omega^M)$满足公式“$x$是极限序数，且$x$中的任意元素都不是极限序数”。该公式是$\Delta_0$，因此在$\mathbf{V}$中成立，且$\pi(\omega^M) = \omega$成立。所以$\pi$是从$n$中具有$n \mathrel{E} \omega^M$的集合到$\omega$的同构。
2. 我们在语言中添加一个新常量$c$。设$T$为$\Lambda$加上句子$c \in \omega$，以及对$n = 0, 1, 2, \dots$的句子$c \ne n$；其中写出数$n$的定义。由@thm:absm-ctm，$\Lambda$有传递模型$M_0$。$T$的每个有限部分只含有限多个句子$c \ne n$。若给$c$赋一个很大的自然数，就可由$M_0$得到该部分的模型。由紧致性定理（@thm:lsk-compactness），$T$有模型$(M, E)$。

   设$n^M$是$(M, E)$为$n$所取的元素。假设$M$不含错误的自然数，且设$h$是从$M$的数到$\omega$的同构。$\Lambda$证明了$n$的元素是$0, \dots, n-1$。对$n$进行归纳，可得$h(n^M) = n$。因此，元素$n^M$在$\omega$中取遍所有值。但$c^M \mathrel{E} \omega^M$，且$c^M$与每一个$n^M$不同，所以$h(c^M)$无处可容。这是一矛盾。因此，$M$含有错误的自然数，且由第1部分可知关系$E$不是良基础的。
:::

::: solution exr:absm-inaccessible-ctm
设$\kappa$是不可达的。由@thm:cum-inaccessible-model知，$(V_\kappa, \in)$是ZFC的一个模型。由@thm:lsk-downward可知，存在一个可数的$N$，且满足$(N, \in) \preccurlyeq (V_\kappa, \in)$。ZFC的所有公理在$N$中成立。关系$\in$在$N$上是良基础的，并且在那里是扩展性的。$N$的坍缩是一个可数的传递集$M$，它与$(N, \in)$同构。因此，ZFC的所有公理在$M$中也成立。

第二步是用同一个集合$N$同时处理所有公式。所以“ZFC的所有公理在$V_\kappa$中成立”必须是一句话，说的是在集合$V_\kappa$中的满足关系。每个公理各有一个定理的模式在这里不够：它只给出每个有限公式表的模型，不能给出覆盖所有公理的$N$。同样的证明从任何满足$V_\alpha$是ZFC模型的$\alpha$出发都成立。
:::

::: solution exr:absm-least-model
序数$\alpha$是极限序数。在$V_{\gamma + 1}$中，配对不成立，因为$V_{\gamma + 1}$中的任何元素都不包含$V_\gamma$。假设$\operatorname{cf}(\alpha) > \omega$。

*一步。* 设 $\beta < \alpha$，设 $\varphi(y, x_1, \dots, x_n)$ 为公式。我们证明存在$\gamma < \alpha$，具有如下性质：对一切$\bar{a} \in V_\beta$，若$V_\alpha \models \exists y\, \varphi[\bar{a}]$，则对某个$b \in V_\gamma$有$V_\alpha \models \varphi[b, \bar{a}]$。由$V_\beta$中所有$n$元组组成的集合$A$属于$V_\alpha$。把$\bar{a} \in A$映到某个见证$b$的最小秩、无见证时映到$0$的函数可在$V_\alpha$中定义。由$V_\alpha$中的替换公理，其值域是$V_\alpha$的某个元素的子集。所以值域被某个小于$\alpha$的序数界定，由此得到$\gamma$。取最小的这样的$\gamma$为$g_\varphi(\beta)$。

*无穷多步。* 设$\beta_0 = \omega$，并令$\beta_{n+1}$为$\beta_n + 1$与所有$g_\varphi(\beta_n)$的上确界。公式只有可数多个，且$\operatorname{cf}(\alpha) > \omega$。所以$\beta_{n+1} < \alpha$，并且$\beta = \sup_n \beta_n < \alpha$。

*矛盾。* 我们用 Tarski–Vaught 判别法。设$\bar{a} \in V_\beta$和$V_\alpha \models \exists y\, \varphi[\bar{a}]$。有限多个参数都在某个$V_{\beta_n}$中，所以$V_{\beta_{n+1}} \subseteq V_\beta$中有见证。所以$V_\beta \preccurlyeq V_\alpha$，且$V_\beta$是ZFC的模型。但$\beta < \alpha$，这与$\alpha$的选取矛盾。所以$\operatorname{cf}(\alpha) \le \omega$，又因$\alpha$是极限序数，所以$\operatorname{cf}(\alpha) = \omega$。
:::

::: solution exr:absm-quine-atom
我们对每个$x$有$F(0) = 1$、$F(1) = 0$和$F(F(x)) = x$。若$x \mathrel{E} y$成立，则称$x$为$y$的一个$E$-元素。因此$F(y)$是$y$的$E$-元素的集合。

1. $x \mathrel{E} 0$意味着$x \in F(0) = 1 = \{0\}$，因此$x = 0$。集合$1$没有$E$-元素，因为$F(1) = 0$。所以$1$是新世界中的空集，而$0$是该世界中的一个集合，它唯一的元素就是它自身。
2. 对于一个集合$s$，取$y = F(s)$。那么$x \mathrel{E} y$表示$x \in F(F(s)) = s$。如果$y'$和$y$有相同的$E$-元素，那么$F(y') = F(y)$，因此$y' = F(F(y')) = F(F(y)) = y$。这是$E$的外延性。因此，每个集合$s$在新世界中都有一个名字$F(s)$。
3. 每种情况下，我们在ZF中构造一个集合$s$，并取其名称$F(s)$。
   - *配对：* $s = \{a, b\}$
   - *并集：* $s = \bigcup \{F(y) : y \in F(A)\}$。那么，$z \in s$当且仅当对某个$y \mathrel{E} A$有$z \mathrel{E} y$。
   - *幂集：* $x$的每个$E$-元素是$A$的$E$-元素，当且仅当$F(x) \subseteq F(A)$。所以$s = \{F(t) : t \subseteq F(A)\}$，它由幂集公理和替换公理可知是一个集合。
   - *分离：* $s = \{x \in F(A) : \varphi^E(x, \bar{p})\}$
   - *替换：* 设$\psi^E$对每个$x \in F(A)$恰好给出一个$y$。对公式$\psi^E$应用替换公理，由这些$y$组成的集合$s$存在。
4. *无穷公理。* 设$x_0 = 1$，这是新世界中的空集，且$x_{n+1} = F(F(x_n) \cup \{x_n\})$。$x_{n+1}$的$E$-元素是$x_n$的$E$-元素和$x_n$自身，所以$x_{n+1}$在新世界中的$x_n$的后继。$s = \{x_n : n \in \omega\}$的名字在那里是一个归纳集。

   *选择公理。* 设$A$的$E$-元素$y$在新世界中都非空且两两不相交。那么满足$y \in F(A)$的集合$F(y)$也都非空且两两不相交。由选择公理，存在一个集合$s$，它与其中每个集合恰好交于一个元素，且$F(s)$在新世界中做到了这一点。
5. 设$S$为去掉基础公理的ZF体系，并加入句子$\exists x\, (x = \{x\})$。第一部分证明该句子对$E$成立，结合$x = 0$；第二至第四部分分别证明其余公理对$E$成立。假设$S$不一致。在从$S$的公理$\sigma_1, \dots, \sigma_k$推导矛盾的过程中，将每个原子公式$x \in y$替换为公式$x \in F(y)$。逻辑规则不会深入原子公式内部，因此这相当于从$\sigma_1^E, \dots, \sigma_k^E$出发的推导，必要时需改变绑定变量。ZF可证得每个$\sigma_i^E$，因此ZF不一致。

这是@thm:absm-relative-consistency的论证，只是用$\in$的新含义代替了较小的类。基础公理对$E$不成立：集合$0$只有唯一的$E$-元素$0$，而两者共有一个$E$-元素$0$。
:::
