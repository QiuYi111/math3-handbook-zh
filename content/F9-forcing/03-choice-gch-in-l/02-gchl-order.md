---
title: 给一切事物排良序
---

图书馆在新书到馆时,把书放到书架上。如果两本书在同一天到馆，就先按书名长度排序，再按字母排序。一段时间后，图书馆就有了一份所有书籍的清单，谁也不必做任何选择。$\mathbf{L}$的各个阶段也可以用同样的方式列成一份清单。日期就是阶段。书名就是一个带参数的公式。

本节在ZF中进行。我们不使用选择公理，并在最后从$\mathbf{V} = \mathbf{L}$推出它。

## 新集合的名字

由@def:cstr-def可知，$L_{\alpha + 1}$中的每个元素都具有形式
$$ D(L_\alpha, \varphi, a) = \{b \in L_\alpha : (L_\alpha, \in) \models \varphi[a[0 \mapsto b]]\} , $$
其中$\varphi$是公式的代码，$a$是其其余自由变量的赋值。我们可以只用标准形式的赋值。令$\alpha \ge 1$，因此$L_\alpha$非空。如果$\varphi$中的变量属于$x_0, \dots, x_n$，就给每个尚未赋值的变量$x_1, \dots, x_n$赋值$\emptyset$。这不会改变集合$D$。因此$a$成为$L_\alpha$中元素的有限序列$(a_1, \dots, a_n)$，其中$a_i$是$x_i$的值。对$\alpha = 0$，空序列就够了。

一个集合有许多这样的名字。我们需要给这些名字排序，以便取出最小的那个。

*代码。* 所有代码都在$V_\omega$中。阿克曼双射给每个$x \in V_\omega$一个自然数$\#x = \sum_{y \in x} 2^{\#y}$（@thm:zfc-ackermann）。我们按这些数给代码排序。

*参数。* 设$<$是集合$A$的一个良序。我们给$A$的有限序列排序。较短的序列排在较长的序列前面。对于长度相同但不同的两个序列，看它们首次不同的位置，元素较小的那个序列排在前面。这是一个良序。一个非空序列集合有最小长度。在这个长度的序列中，先取第一个元素最小的；在这些序列中，再取第二个元素最小的；依此类推。有限步后只剩一个序列。

::: definition def:gchl-order (L的典范良序)
我们通过递归定义集合$L_\alpha$上的序$<_\alpha$。设$<_0$为空。

*后继步骤。* 设$<_\alpha$已给定。对每个$x \in L_{\alpha + 1} \setminus L_\alpha$，令$\varphi_x$为最小的代码$\varphi$，使得对某个有限序列$a$有$x = D(L_\alpha, \varphi, a)$。令$a_x$为$\varphi = \varphi_x$对应的最小的这样的序列，按$<_\alpha$给出的序列顺序排列。对$x, y \in L_{\alpha + 1}$，若下列情况之一成立，则令$x <_{\alpha + 1} y$：

1. $x, y \in L_\alpha$ 和 $x <_\alpha y$；
2. $x \in L_\alpha$ 和 $y \notin L_\alpha$；
3. $x, y \notin L_\alpha$，以及$\varphi_x$在$\varphi_y$之前；
4. $x, y \notin L_\alpha$ 和 $\varphi_x = \varphi_y$，以及 $a_x$在$a_y$之前。

*极限步骤。* 对极限$\lambda$，令$<_\lambda$为所有$\alpha < \lambda$的序$<_\alpha$的并。

**L的典范良序**是$\mathbf{L}$上的关系$x <_{\mathbf{L}} y$，它表示：存在$\alpha$，使得$x <_\alpha y$。
:::

简而言之：先阶段，再公式，然后是参数。@fig:gchl-order展示了这三个比较。

::: figure fig:gchl-order {fig=f9-gchl-order width=0.95}
两个不同的集合$x$和$y$如何比较。如果它们在不同的阶段首次出现，较早阶段的那一个在前。如果它们在同一阶段首次出现，就比较定义$x$的第一个公式和定义$y$的第一个公式。如果公式相同，就由第一个参数决定。这些参数是下一阶段的元素，那里的序是已知的。
:::

序取决于如何把公式写成集合。换一种编码，就换一种序。以下内容对每一种固定的编码都成立，我们采用@sec:absm-recursion中的编码。

::: proposition prop:gchl-order-basic (这是良序)
ZF 证明：

1. 对于每一个$\alpha$，关系$<_\alpha$是$L_\alpha$的一个良序；
2. 对$\beta \le \alpha$，序$<_\alpha$与$<_\beta$在$L_\beta$上一致，且$L_\beta$是$L_\alpha$的初始段；
3. $<_{\mathbf{L}}$是类$\mathbf{L}$的良序，每个阶段都是初始段，且对每个$x \in \mathbf{L}$，类$\{z : z <_{\mathbf{L}} x\}$是集合。
:::

::: proof
我们对$\alpha$作归纳，同时证明第1部分和第2部分。对$\alpha = 0$，无需证明。

*后继步骤。* 设命题对$\alpha$成立。数对$(\varphi_x, a_x)$决定$x$，因为$x = D(L_\alpha, \varphi_x, a_x)$。所以$x \mapsto (\varphi_x, a_x)$是从$L_{\alpha + 1} \setminus L_\alpha$到“代码与有限序列的数对”的集合的单射。情况3和情况4给出这些数对的字典序，这是良序。因此新元素是良序的。由情况1和情况2，旧元素按序$<_\alpha$排在它们前面。所以$<_{\alpha + 1}$是一个良序接在另一个良序之后。这是良序，且$L_\alpha$是它的初始段。对$\beta < \alpha$，集合$L_\beta$是$L_\alpha$的初始段，从而是$L_{\alpha + 1}$的初始段。

*极限步骤。* 设$\lambda$为一个极限。由下述第2部分可知，$\lambda$中的顺序$<_\alpha$互相扩展。因此，它们的并集构成$L_\lambda$的一个线性序，且每一个$L_\alpha$与$\alpha < \lambda$都是一个初始段。设$S \subseteq L_\lambda$非空，则存在某个$\alpha < \lambda$使得$S \cap L_\alpha$非空。$<_\alpha$在$S$中的最小元就是$S$中位于$L_\alpha$之外的元素在$L_\alpha$之后的最小元。

*第3部分。* 极限步骤的论证适用于所有序数的并。如果$x \in L_\alpha$，那么所有$z <_{\mathbf{L}} x$都在$L_\alpha$中，所以由分离公理，它们构成一个集合。
:::

::: example ex:gchl-two-reals (两个实数，两个公式)
设 $E$ 是偶数的集合。称集合 $s \subseteq n + 1$ 是 $n$ 的*梯子*，如果 $0 \in s$，$n \in s$，并且对每个 $k < n$，$k$ 和 $k + 1$ 中恰好有一个在 $s$ 中。在 $L_\omega$ 上，集合 $E$ 由这个公式定义：“$x_0$ 是自然数，并且存在 $x_0$ 的梯子”。它不需要参数，且 $E \in L_{\omega + 1}$。集合 $E$ 不在 $L_\omega$ 中，因为它是无限的。所以 $E$ 的构造阶是 $\omega$。

第二个真实是$\mathrm{Tr}$。它的公式涉及$L_{\omega + 1}$（@prop:cstr-arithmetical）。它指出$x_0$是算术句子的编码，且某个数对集合$S$包含$(x_0, \emptyset)$。这个集合$S$必须满足$x_0$的子公式的真值条件。$\mathrm{Tr}$的构造顺序是$\omega + 1$。因此$E <_{\mathbf{L}} \mathrm{Tr}$，我们无需考察公式。

现在将$E$与奇数集合$O$相比较。两者都在$L_{\omega + 1}$中是全新的。上面关于$E$的公式是$E$的某个公式，而定义要求的是第一个这样的公式。上述公式只是$\varphi_E$的一个上界。要确定$E$和$O$中哪一个更靠前，我们必须测试所有低于这两个上界的编码。顺序完全固定，在大多数情况下，人们并不知道答案。
:::

在较小的有限阶段，我们可以找出最初的公式。@exr:gchl-order-v3为$V_3$做了这一点，第3.9节用程序对65536个集合进行排序，从而得到一个更短的公式列表。

## 一个阶段内的顺序

在以下证明中，我们在一个集合$L_\delta$内进行运算，并谈论$<_{\mathbf{L}}$在那里。这在$L_\delta$满足足够多公理以完成@def:gchl-order的递归时是允许的。

::: proposition prop:gchl-order-absolute (顺序是绝对的)
存在一个无参数的集合论公式$\vartheta(x, y)$，以及一组有限的ZF公理（不含幂集公理），使得以下条件成立：若$M$是一个传递类，且这些公理在其中成立，则对每个序数$\alpha \in M$，集合$<_\alpha$属于$M$，且对所有$x, y \in M$
$$ \vartheta^M(x, y) \quad \text{if and only if} \quad x <_\alpha y \ \text{ for some } \alpha \in M . $$ {#eq:gchl-theta}
:::

::: proof
设公式$\vartheta(x, y)$为“存在一个序数$\alpha$，满足$x <_\alpha y$”，其中$<_\alpha$由其递归方式写出。

我们验证递归步骤是绝对的。由$\alpha$和$<_\alpha$可得$<_{\alpha + 1}$。它使用集合$L_\alpha$（@prop:cstr-l-absolute），代码集合，集合中的满足关系，以及数字$\#x$用于$x \in V_\omega$（这些均由@prop:absm-recursive-notions保证是绝对的）。它还使用元素来自$L_\alpha$的有限序列集合，这是集合$L_\alpha^n$的并集。这些由$n$上的递归给出，因此该集合也是绝对的。“首码”和“首序列”由这些集合上的量词定义。在极限情况下，步骤取并集。以上过程都不需要幂集公理：$<_{\alpha + 1}$是$L_{\alpha + 1} \times L_{\alpha + 1}$的子集，并由分离公理给出。

所以由@thm:absm-recursion可知，函数$\alpha \mapsto {<_\alpha}$在ZF不包含幂集公理成立的每个传递类中是绝对的，且其在$\alpha \in M$上的取值属于$M$。如同@rem:absm-finite-list所示，该证明仅使用了有限多个公理。
:::

*顺序与句子$\sigma$。* 句子$\sigma$是@eq:cstr-sigma的合取，即一个有限公理列表$\Lambda_\sigma$与$\mathbf{V} = \mathbf{L}$的合取。在第2.6节中，我们将@prop:gchl-order-absolute所需的所有公理加入该列表。这成为可能，因为顺序的递归过程不使用幂集公理。因此，该命题对每一个满足$\sigma$为真的传递集$M$都成立。

设$\sigma$在$L_\delta$中成立。则$\delta$是一个极限序数，且由@eq:gchl-theta可知，公式$\vartheta$在$(L_\delta, \in)$中定义了序$<_\delta$，且不带参数。这就是我们所说的“序在$L_\delta$上是可定义的”含义。该公式对所有这些$\delta$都相同。我们不需要知道它包含多少量词。由@prop:cstr-l-kappa可知，每个序数上方都存在这样的$\delta$，且每个正则不可数基数都是其中之一。

## 在L中的选择公理

::: theorem thm:gchl-choice (兰兰：选择公理在L中成立)
ZF 证明了：

1. 公式$\vartheta(x, y)$定义了类$\mathbf{L}$的一个良序$<_{\mathbf{L}}$，且它的每一个真初始段都是集合；
2. 若$\mathbf{V} = \mathbf{L}$，则存在一个不含参数的关系，能对全集进行良序，且选择公理成立。
:::

::: proof
第一部分是@prop:gchl-order-basic。设$\mathbf{V} = \mathbf{L}$。则$<_{\mathbf{L}}$是所有集合的一个良序。设$F$为一个非空集合的集合。对每个$u \in F$，令$f(u)$为$u$在$<_{\mathbf{L}}$下的最小元素。函数$f$由替换公理构成，且对每个$u \in F$有$f(u) \in u$。这是一个选择函数，因此选择公理成立。
:::

@cor:cstr-v-equals-l已给出选择，每个集合对应一个良序，彼此之间无关联。该定理说明得更多：同一个公式能同时从所有集合中进行选择。如果在$\mathbf{V} = \mathbf{L}$中的证明中说“选取具有这一性质的集合”，我们总可以回答：“第一个”。我们在@sec:gchl-diamond中使用这一点，其中小阶段上的首次选择必须与整个大体系中的首次选择保持一致。

::: example ex:gchl-choices (没有人必须做出的选择)
假设 $\mathbf{V} = \mathbf{L}$。每个非空实数集 $u$ 的第一个元素 $f(u)$ 可定义一个作用于其所有非空子集 $\mathcal{P}(\omega)$ 上的函数。在 ZFC 中我们知道这样的函数存在，但无法写出其具体形式。

实数具有一个良序，其定义为$<_{\mathbf{L}}$的限制。我们可以将$\mathbb{R}$视为一个关于$\mathbb{Q}$的向量空间的基础，将其取为$\omega$上的第一个非主超滤子，并且对于每一个可数序数$\alpha \geq \omega$，取$\omega$到$\alpha$的首个双射。这些对象现在都成为确定的集合。
:::

若$\mathbf{V} \ne \mathbf{L}$，则$<_{\mathbf{L}}$仅对宇宙的一部分进行序化。一般而言，没有参数的公式无法对所有集合进行良序。宇宙存在一个由仅有序数参数的公式给出的良序，当且仅当每个集合都是序数可定义的（@sec:cstr-hod）。

::: pitfall
“实数存在一个可定义的良序”不是ZFC体系中的定理，如果ZFC是一致的。它在$\mathbf{V} = \mathbf{L}$中成立。ZFC可以证明存在一个良序。从第4章开始的forcing方法给出了若干ZFC模型，在这些模型中，没有任何不含参数的公式能定义出一个良序。
:::

::: check chk:gchl-order
1. $\mathbf{L}$顺序中的$<_{\mathbf{L}}$中，第一个元素是哪个集合？第二和第三个元素分别是哪些？
2. @def:gchl-order中何时使用了已知的$<_\alpha$？
3. 让$x$在$L_{\alpha + 1}$中是新的。集合$\{z : z <_{\mathbf{L}} x\}$是否总是$L_{\alpha + 1}$的元素？是否是其子集？
4. 较短的公式是否总是代码顺序中的第一个？我们为证明需要什么？
:::
