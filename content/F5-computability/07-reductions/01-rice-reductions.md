---
title: 多一归约
---

第六章表明，$K_0$是不可判定的，办法是把每个问题“$e \in K$？”转化为问题“$\pi(e, e) \in K_0$？”并保持答案相同（@prop:halt-pairs）。本节为这种映射命名。

::: definition def:rice-many-one (多一归约与一一归约)
设 $A, B \subseteq \mathbb{N}$。

1. 从$A$到$B$的**多一归约**是一个全可计算函数$f \colon \mathbb{N} \to \mathbb{N}$，满足对每个$x$都有$x \in A \iff f(x) \in B$。如果存在这样的函数，则称$A$可*m-归约*到$B$，记作$A \le_m B$。
2. **一一归约**是一个单射的多一归约。如果存在这样的归约，我们记作$A \le_1 B$。
:::

::: lean def:rice-many-one
:::

“多对一”的说法表示$f$可能把多个问题送到一个目标上。一一归约蕴含多一归约，因此$A \le_1 B$蕴含$A \le_m B$。@fig:rice-reduction把归约画成两个方框：先走映射$f$，再走$B$的判定器。词集或数对集也通过它们的编码进行同样的归约。

::: figure fig:rice-reduction {fig=f5-rice-reduction width=0.9}
从$A$到$B$的一个多一归约$f$。左： $f$把$A$送进$B$，把$\mathbb{N}$的其余部分送进其余部分。右：由$f$和$B$的判定器构造$A$的判定器：$f(x)$的答案就是$x$的答案。
:::

::: proposition prop:rice-transitive (归约可以复合)
对于所有集合 $A$、$B$ 和 $C$：

1. $A \le_m A$，且若$A \le_m B$和$B \le_m C$，则$A \le_m C$；
2. $A \le_m B$成立当且仅当$\mathbb{N} \setminus A \le_m \mathbb{N} \setminus B$成立。

对$\le_1$也同样成立。
:::

::: proof
1. 恒等映射把$A$归约到$A$。若$f$把$A$归约到$B$，且$g$把$B$归约到$C$，则$g \circ f$是全函数且可计算，并且$x \in A \iff f(x) \in B \iff g(f(x)) \in C$。当$f$和$g$都是单射时，恒等映射和$g \circ f$也是单射。
2. $x \in A \iff f(x) \in B$与$x \notin A \iff f(x) \notin B$意思相同，因此同一个$f$就够用。
:::

::: lean prop:rice-transitive
:::

::: proposition prop:rice-down (可判定性向下传递)
设 $A \le_m B$。若 $B$可判定，则 $A$也可判定。因此，若 $A$不可判定，则 $B$也不可判定。
:::

::: proof
设$f$把$A$归约到$B$。则$\chi_A = \chi_B \circ f$，它是全可计算函数的复合（@def:rgm-decidable）。
:::

::: lean prop:rice-down
:::

@prop:rice-down的第二句话说明了本章其余部分如何使用归约。要证明$B$是不可判定的，可将一个已知的不可判定集合，最常是$K$，归约为$B$。方向很重要。从$B$归约到$K$仅说明$B$不会比$K$更难，且每一个可判定集合都有一个（@exr:rice-decidable-reduces）。

## $K$与$K_0$

映射$e \mapsto \pi(e, e)$是单射，因此@prop:halt-pairs的证明给出$K \le_1 K_0$。根据 s-m-n 定理，这两个集合在另一个方向上也能归约。

::: proposition prop:rice-k-k0 ($K$和$K_0$是等价的)
$K \le_1 K_0$和$K_0 \le_1 K$。
:::

::: proof
第一个已在上文证明。对于第二个，设$P_c$为两输入程序：在输入$(z, y)$时，它忽略$y$，用$z = \pi(e, x)$计算$e$和$x$，并运行$\Phi(e, x)$。由@thm:halt-universal和@thm:rgm-pairing-computable可知它是程序。设$f(z) = s^1_1(c, z)$。对每个输入$y$，$P_{f(z)}$在$y$上的行为与$P_c$在$(z, y)$上的行为相同。所以
$$ f(z) \in K \iff \varphi_{f(z)}(f(z)) \downarrow \iff \Phi(e, x) \downarrow \iff z \in K_0. $$
函数$f$由@thm:halt-smn可知是原始递归的，由@exr:halt-smn-length可知是单射的。
:::

::: lean prop:rice-k-k0
:::

证明显示了本章反复出现的模式。要从集合$B$构造出关于$K$的问题，就利用$e$构造一个程序，其行为取决于$P_e$在$e$上是否停机，并让 s-m-n 定理计算它的编号。程序$P_{f(z)}$不需要自己的输入，它是否停机本身就携带了答案。

Mathlib 对任意带编码类型的集合定义了这两种关系，分别是`ManyOneReducible`和`OneOneReducible`，记号是`≤₀`和`≤₁`。引理`ManyOneReducible.trans`、`manyOneReducible_refl`和`OneOneReducible.to_many_one`是@prop:rice-transitive的一部分，`ComputablePred.computable_of_manyOneReducible`是@prop:rice-down。

::: check chk:rice-reductions
1. 偶数集能 m-归约到集合$\{ 0 \}$吗？集合$\{ 0 \}$能 m-归约到$\emptyset$吗？
2. 设 $A \le_m B$，且设 $B$ 为有限。$A$ 必须是有限吗？
3. 为什么映射$e \mapsto \pi(e, e)$是一一归约，而不只是多一归约？
:::
