---
title: 初等嵌入
---

上一节由一个超滤子构造出一个类 $M$ 和一个映射 $j : \mathbf{V} \to M$。在这里我们单独研究这样的映射。我们将看到 $j$ 和超滤子关于 $\kappa$ 含有相同的信息，且 $j$ 通常更易于使用。

## 嵌入与第一个被移动的序数

::: definition def:msbl-embedding (宇宙的初等嵌入)
设 $M$ 是一个传递类，$j : \mathbf{V} \to M$ 是一个类函数，二者均由含参数的公式给出。我们称 $j$ 为 $M$ 的**宇宙的初等嵌入**，如果对每个公式 $\varphi$ 和所有集合 $x_1, \dots, x_n$
$$ \varphi(x_1, \dots, x_n) \iff \varphi^M(j(x_1), \dots, j(x_n)) . $$ {#eq:msbl-elementary-general}
如果它不是恒等映射，就是*非平凡的*。**初等嵌入的临界点** $j$ 是满足 $j(\alpha) \ne \alpha$ 的最小序数 $\alpha$。我们把它记作 $\operatorname{crit}(j)$。
:::

“对每个公式”使这成为一个模式。当我们说这样的$j$存在时，总是指一个确定的实例，或者只使用有限个公式$\varphi$并加以说明。公式$x = y$和$x \in y$表明$j$是单射，且$x \in y$当且仅当$j(x) \in j(y)$。但像$j(x)$这样的像，通常比所有$y \in x$的集合$j(y)$的元素要多。

::: lemma lem:msbl-critical (第一个被移动的序数存在)
设$j : \mathbf{V} \to M$是整个宇宙的一个初等嵌入。

1. $j(\alpha)$是序数，并且对每个序数$\alpha$都有$j(\alpha) \ge \alpha$。因此$M$包含所有序数。
2. 若$j$非平凡，则对某个序数$\alpha$有$j(\alpha) > \alpha$。
3. 如果 $\operatorname{crit}(j) = \kappa$，则 $j(x) = x$ 对每个 $x \in V_\kappa$ 成立。
:::

::: proof
“$\alpha$是序数”是一个$\Delta_0$公式，所以由@thm:absm-delta-zero可知$j(\alpha)$是序数。假设对某个序数有$j(\alpha) < \alpha$，并设$\alpha$是满足这一条件的最小序数。对$j(\alpha) < \alpha$应用$j$，得到$j(j(\alpha)) < j(\alpha)$。于是$j(\alpha)$是同类的更小序数，矛盾。现在由$\alpha \le j(\alpha) \in M$得到$\alpha \in M$。

对于第2和第3部分，设 $\theta$ 为一个序数，使得对每个 $\alpha < \theta$ 都有 $j(\alpha) = \alpha$。我们证明对所有秩小于 $\theta$ 的集合 $x$ 都有 $j(x) = x$。若此命题不成立，设 $x$ 为一个最小秩 $\rho$ 的反例。由初等性可知，$j(x)$ 在 $M$ 中的秩为 $j(\rho) = \rho$，且秩在内模型 $M$（@thm:absm-recursion）中是绝对的。因此，$x$ 和 $j(x)$ 的所有元素的秩均低于 $\rho$，且 $j$ 不会移动它们。对于 $y \in x$，我们得到 $y = j(y) \in j(x)$；对于 $z \in j(x)$，我们得到 $j(z) = z \in j(x)$，因此有 $z \in x$。于是得到 $j(x) = x$，矛盾。若 $j$ 不移动任何序数，则这对所有 $\theta$ 都成立，且 $j$ 为恒等映射。
:::

## 从超滤子到嵌入，再回到超滤子

设$\kappa$是可测基数，$U$是$\kappa$上的非主$\kappa$-完全超滤子。设$M$和$j$是第10.4节中对应于$S = \kappa$的类和映射。因此，$M$中的每个元素都是定义在$\kappa$上的函数$f$的$[f]$。我们用$\mathrm{id}$表示$\kappa$上的恒等函数。

::: proposition prop:msbl-identity (第一个被移动的序数是κ)
1. 对每个$\alpha < \kappa$都有$j(\alpha) = \alpha$，并且$\kappa \le [\mathrm{id}] < j(\kappa)$。所以$\operatorname{crit}(j) = \kappa$。
2. $U$是正规的，当且仅当$[\mathrm{id}] = \kappa$。
3. 对每个$X \subseteq \kappa$，$X \in U$当且仅当$[\mathrm{id}] \in j(X)$。
:::

::: proof
*第1部分。* 我们对$\alpha < \kappa$作归纳，证明$j(\alpha) = \alpha$。由初等性，$j(\beta) \in j(\alpha)$对$\beta < \alpha$成立。反过来，设$[f] \in j(\alpha)$。那么$f(\xi) < \alpha$对所有$\xi$在一个大集合上成立。这个大集合是$|\alpha| < \kappa$个集合的并，在每个这样的集合上，$f$取常值$\beta < \alpha$。于是其中一个是大的，所以$[f] = j(\beta)$。因此$j(\alpha) = \{j(\beta) : \beta < \alpha\} = \{\beta : \beta < \alpha\} = \alpha$。

对每个$\alpha < \kappa$，集合$\{\xi < \kappa : \alpha < \xi\}$是大的，因此$\alpha = j(\alpha) < [\mathrm{id}]$。所以$\kappa \le [\mathrm{id}]$。而对所有$\xi$都有$\xi < \kappa$，由此得到$[\mathrm{id}] < j(\kappa)$。

*第2部分。* 小于$[\mathrm{id}]$的序数，就是在大集合上满足$f(\xi) < \xi$的函数$f : \kappa \to \kappa$所对应的$[f]$。这样的$f$在大集合上是常值，当且仅当对某个$\gamma < \kappa$有$[f] = j(\gamma) = \gamma$，也就是$[f] < \kappa$。所以$U$是正规的，当且仅当每个小于$[\mathrm{id}]$的序数都小于$\kappa$。由于$\kappa \le [\mathrm{id}]$，这意味着$[\mathrm{id}] = \kappa$。

*第三部分.* 由@eq:msbl-brackets可知，$[\mathrm{id}] \in [c_X]$当且仅当$\{\xi : \xi \in X\} \in U$。
:::

对于正常超滤，恒等函数表示$\kappa$。一般情况下$\kappa = [h]$等于某个$h : \kappa \to \kappa$，而这个$h$是所有常数函数之上最小的函数，它来自@thm:msbl-normal的证明。

::: theorem thm:msbl-embedding (可测基数与嵌入)
1. 设 $U$ 是一个在不可数基数 $\kappa$ 上的非主 $\kappa$-完全超滤子。那么在第10.4节中由 $U$ 定义的 $j : \mathbf{V} \to M$ 是宇宙到一个内模型的初等嵌入，且 $\operatorname{crit}(j) = \kappa$。
2. 反过来，设$j : \mathbf{V} \to M$是映射到一个传递类的类函数，使得@eq:msbl-elementary-general对所有$\Delta_0$公式成立。假设$j(\alpha) = \alpha$对每个$\alpha < \kappa$和$j(\kappa) > \kappa$成立，其中$\kappa$是序数且$\kappa > \omega$。则$\kappa$是一个可测基数，且
$$ U_j = \{X \subseteq \kappa : \kappa \in j(X)\} $$ {#eq:msbl-ultrafilter-from-j}
是一个在$\kappa$上的正常超滤子。
:::

::: proof
第一部分是@eq:msbl-elementary、@thm:msbl-ultrapower-wf以及@prop:msbl-identity的第一部分。

*第2部分。* 思路是这样的：序数$\kappa$是$j(\kappa)$的元素，且它不具有$j(\alpha)$的形式，其中$\alpha < \kappa$。所以它是一个新点；对于集合$X$，我们看$j(X)$是否包含这个点，以此“度量”它。

我们仅使用$\Delta_0$公式，且在$M$和$\mathbf{V}$中，@thm:absm-delta-zero表示相同含义。因此，$j$尊重每一个具有$\Delta_0$定义的概念：$j(X \cap Y) = j(X) \cap j(Y)$、$j(X \setminus Y) = j(X) \setminus j(Y)$和$X \subseteq Y$意味着$j(X) \subseteq j(Y)$。若$f$是一个定义域为$A$的函数，则$j(f)$是一个定义域为$j(A)$的函数，且对$a \in A$有$j(f)(j(a)) = j(f(a))$。

*$U_j$是超滤子。* 我们有$\kappa \in j(\kappa)$，所以$\kappa \in U_j$。集合$j(\emptyset) = \emptyset$不含$\kappa$。上面的规则表明，$U_j$对上集和交封闭。对$X \subseteq \kappa$，序数$\kappa$恰好属于$j(X)$和$j(\kappa \setminus X) = j(\kappa) \setminus j(X)$中的一个。所以$U_j$是超滤子。对$\alpha < \kappa$，我们有$j(\{\alpha\}) = \{j(\alpha)\} = \{\alpha\}$，所以$\{\alpha\} \notin U_j$。

$U_j$对少于$\kappa$个交集的运算封闭。设$\gamma < \kappa$，设$s$是定义域为$\gamma$、取值在$X_\alpha = s(\alpha) \in U_j$中的函数。设$X = \bigcap_{\alpha < \gamma} X_\alpha$。则$j(s)$是定义域为$j(\gamma) = \gamma$的函数。对$\alpha < \gamma$有$j(s)(\alpha) = j(s)(j(\alpha)) = j(X_\alpha)$。命题“$X$是$s$的交集”是$\Delta_0$。所以$j(X) = \bigcap_{\alpha < \gamma} j(X_\alpha)$。这些集合都含有$\kappa$，所以$X \in U_j$。

$\kappa$是一个不可数基数。如果不是这样，那么$|\kappa| = \gamma < \kappa$，且$\kappa$是$\gamma$个单元素集合的并集。它们的补集位于$U_j$，且交集为空，与上一步矛盾。因此$\kappa$是一个基数，且它是不可数的，因为$\kappa > \omega$。

$U_j$是正规的。设$f : \kappa \to \kappa$且$A = \{\alpha < \kappa : f(\alpha) < \alpha\} \in U_j$。则$j(A) = \{\alpha < j(\kappa) : j(f)(\alpha) < \alpha\}$含$\kappa$。所以$\gamma = j(f)(\kappa) < \kappa$。设$B = \{\alpha < \kappa : f(\alpha) = \gamma\}$。则$j(B) = \{\alpha < j(\kappa) : j(f)(\alpha) = j(\gamma)\}$，且$j(\gamma) = \gamma$。所以$\kappa \in j(B)$且$B \in U_j$。
:::

第2部分的证明需要一份明确而有限的$\Delta_0$公式清单。因此，对给定的一对定义公式，这类$j$类的存在性是一个集合论命题。该定理指出：无论这种映射从何而来，它移动的第一个序数都是可测的。@fig:msbl-embedding是应当记住的图景。

::: figure fig:msbl-embedding {fig=f9-msbl-embedding width=0.75}
宇宙$\mathbf{V}$、内模型$M$和嵌入$j$。在$\kappa$以下，一切都不动。第一个被移动的序数是$\kappa$，而$j(\kappa)$在它上方。两个类在秩不超过$\kappa$的集合上完全相同，而$\mathbf{V}$在更高处有更多集合。
:::

## M 与 V 有多接近？

我们回到$M$和$j$，其中$U$是$\kappa$上的非主$\kappa$-完备超滤子。

::: proposition prop:msbl-closure (长度为 κ 的序列)
1. 如果$(a_\alpha)_{\alpha < \kappa}$是$M$中元素的序列，那么这个序列属于$M$。特别地，$\kappa$的每个子集都属于$M$。
2. $2^\kappa \le (2^\kappa)^M < j(\kappa) < (2^\kappa)^+$.
3. $U \notin M$。所以$M \ne \mathbf{V}$。
:::

::: proof
这是本节最难的证明。你可以第一次阅读时跳过它。

*第1部分.* 设$a_\alpha = [f_\alpha]$且$\kappa = [h]$，其中$h : \kappa \to \kappa$。对$\xi < \kappa$，令$F(\xi)$为定义域是$h(\xi)$、且在$\alpha < h(\xi)$处取值为$F(\xi)(\alpha) = f_\alpha(\xi)$的函数。由@thm:msbl-los，$[F]$是$M$中的函数，定义域为$[h] = \kappa$。设$\alpha < \kappa$。对大集合$\{\xi : h(\xi) > \alpha\}$中所有$\xi$，有$F(\xi)(\alpha) = f_\alpha(\xi)$。所以$[F]$在$j(\alpha) = \alpha$处的值是$[f_\alpha] = a_\alpha$。因此$[F]$就是该序列。对$X \subseteq \kappa$，取描述$X$的0-1序列。

*第2部分.* 由第1部分，$M$和$\mathbf{V}$在$\kappa$的子集上相同。在$M$中，$\mathcal{P}(\kappa)$与序数$(2^\kappa)^M$之间存在双射。所以$2^\kappa \le (2^\kappa)^M$在$\mathbf{V}$中。因为$\kappa$在$\mathbf{V}$中是不可达的，所以序数$j(\kappa)$在$M$中是不可达的。特别地，它在那里是强极限，且$\kappa < j(\kappa)$。所以$(2^\kappa)^M < j(\kappa)$。每个低于$j(\kappa)$的序数都是某个函数$f : \kappa \to \kappa$对应的$[f]$，而这样的函数有$\kappa^\kappa = 2^\kappa$个。所以$|j(\kappa)| \le 2^\kappa$，即$j(\kappa) < (2^\kappa)^+$。

*第3部分.* 假设$U \in M$。由第1部分，从$\kappa$到$\kappa$的所有函数都在$M$中，所以它们构成集合$W \in M$。$W$上的关系$f <_U g$由$U$定义，所以它在$M$中。$W$上的映射$f \mapsto [f]$都归到序数$j(\kappa)$。由@thm:absm-recursion，这个映射在$M$中。所以在$M$中存在从$W$到$j(\kappa)$的映射，而$W$在那里有$(2^\kappa)^M$个元素。由第2部分，这个序数小于$j(\kappa)$，而$j(\kappa)$是$M$中的基数。这是一个矛盾。
:::

第2部分告诉我们$j(\kappa)$的确切位置，精确到其基数。在$M$中，它是一个大基数：不可达的，并由初等性可知是可测的。在$\mathbf{V}$中，它甚至不是基数，因为它在$2^\kappa$与下一个基数之间。所以$\mathbf{V}$知道从$2^\kappa$到$j(\kappa)$的映射，而$M$不知道。

## 反射

该嵌入将$M$中关于$\kappa$的事实向下送到低于$\kappa$的序数上。下一个证明是标准例子。

::: proposition prop:msbl-many-inaccessibles (低于 κ 的不可达基数)
设$\kappa$可测。则在$\kappa$之下有$\kappa$个不可达基数。若$U$是$\kappa$上的正规超滤子，则$\{\alpha < \kappa : \alpha \text{ is inaccessible}\} \in U$。
:::

::: proof
设$U$是正规的，且$M$和$j$如前。基数$\kappa$在$\mathbf{V}$中不可达。它在$M$中也不可达：如果$M$中有一个短的共尾映射，它在$\mathbf{V}$中也会是；如果存在某个$\mu < \kappa$，从$\mathcal{P}(\mu)^M$到$\kappa$的满射也会如此。由@prop:msbl-identity，$\kappa = [\mathrm{id}]$。所以“$[\mathrm{id}]$是不可达的”在$M$中为真。由@thm:msbl-los，这意味着$\{\alpha < \kappa : \alpha \text{ is inaccessible}\} \in U$。这个大集合有$\kappa$个元素。
:::

所以最小的不可达基数不是可测的，第二个也不是，第$\aleph_1$个同样不是。同样的方法还能得到更多：每个在$M$中仍成立的、关于$\kappa$的性质，都对一个很大的$\alpha < \kappa$集合成立（@exr:msbl-limits）。

我们也可以不用超滤子来读这个证明。对$\alpha < \kappa$，句子“在$\alpha$与$j(\kappa)$之间有一个不可达基数”在$M$中为真，因为$\kappa$就是这样一个基数。由于$j(\alpha) = \alpha$，初等性表明“在$\alpha$与$\kappa$之间有一个不可达基数”在$\mathbf{V}$中为真。

::: pitfall
为什么同样的论证不能证明在$\kappa$之下存在可测基数？在$\mathbf{V}$中，基数$\kappa$是可测的。但$U \notin M$，而且也许$\kappa$上没有其他超滤子属于$M$。于是$\kappa$在$M$中不可测，也就没有什么可以反射。对最小的可测基数，情况正是如此。
:::

::: check chk:msbl-embedding
1. 设$\operatorname{crit}(j) = \kappa$且$X \subseteq \kappa$。证明$j(X) \cap \kappa = X$。对有界的$X$，$j(X)$是什么？
2. 哪个函数代表在正常超滤子下的超幂中的序数$\kappa + 1$？哪一个函数代表$2^\kappa$的$M$？
3. $j$ 在 $\kappa$ 处是否连续，即 $j(\kappa)$ 是否是 $j(\alpha)$ 在 $\alpha < \kappa$ 上的上确界？
4. 设$j : \mathbf{V} \to M$为宇宙的一个初等嵌入，临界点为$\kappa$。$\kappa$能是$\omega$或$\omega_1$吗？
:::
