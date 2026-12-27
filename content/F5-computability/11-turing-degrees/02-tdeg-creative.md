---
title: 创造性集与生产集
---

$\overline{K}$不是可枚举的，而证明还说明了更多。对每个位于$\overline{K}$中的可枚举集$W_e$，数$e$属于$\overline{K}$，却被$W_e$遗漏。Post把补集具有这一性质的可枚举集称为“创造性”的（@post1944）。

::: definition def:tdeg-creative (生产集与创造性集)
集合$Y \subseteq \mathbb{N}$是**生产集**，如果存在一个全可计算函数$p$，使得对每个$e$：
$$ W_e \subseteq Y \implies p(e) \in Y \setminus W_e . $$
这样的$p$是$Y$的*生产函数*。可枚举集$C$是**创造性集**，如果$\overline{C}$是生产集。
:::

::: lean def:tdeg-creative
:::

生产集$Y$不是可枚举集：若$Y = W_e$，则$p(e) \in Y \setminus W_e = \emptyset$。所以创造性集不可判定（@thm:cenum-complement）。@fig:tdeg-productive画出了这个定义。

::: figure fig:tdeg-productive {fig=f5-tdeg-productive width=0.8}
位于$\mathbb{N}$内的生产集$Y$。对每个可枚举集$W_e \subseteq Y$，生产函数给出一个数$p(e)$，它属于$Y$，但在$W_e$之外。对$Y = \overline{K}$，可以取$p(e) = e$。
:::

::: proposition prop:tdeg-k-creative ($K$具有创造性)
1. $K$是创造性集，其生产函数为$p(e) = e$，作用于$\overline{K}$。
2. 若$Y$是生产集且$Y \le_m Z$，则$Z$是生产集。所以若$C$是创造性集，$D$是可枚举集且$C \le_m D$，则$D$是创造性集。
:::

::: proof
1. 由@prop:cenum-k-ce知$K$是可枚举的。设$W_e \subseteq \overline{K}$。若$e \in W_e$，则$\varphi_e(e)$有定义，所以$e \in K$，这与$W_e \subseteq \overline{K}$矛盾。因此$e \notin W_e$，而由同一个等价式$e \in W_e \iff e \in K$得$e \notin K$。
2. 设$f$把$Y$归约到$Z$，并设$p$是$Y$的生产函数。由s-m-n定理（@thm:halt-smn），存在一个全可计算函数$g$，使得$P_{g(e)}$在$x$上运行$P_e$在$f(x)$上。则$W_{g(e)} = f^{-1}(W_e)$。设$W_e \subseteq Z$。则$W_{g(e)} \subseteq f^{-1}(Z) = Y$，所以$z = p(g(e))$属于$Y \setminus W_{g(e)}$。因此$f(z) \in Z$，且$f(z) \notin W_e$，因为$z \notin f^{-1}(W_e)$。所以$f \circ p \circ g$是$Z$的生产函数。对于第二个结论，由@prop:rice-transitive得$\overline{C} \le_m \overline{D}$。
:::

::: lean prop:tdeg-k-creative
:::

因此，每个满足$K \le_m D$的可枚举集$D$都是创造性集，例如$K_0$。下一个结果在逻辑中找到创造性集。

::: proposition prop:tdeg-theory-creative (定理构成一个创造性集合) {lean="none: Mathlib has no proof system for first order logic"}
设$T \supseteq \mathsf{Q}$是$\mathcal{L}_A$中的一致理论，其公理集可枚举。则$T$的定理编码集合$\mathrm{Thm}_T$是创造性集。
:::

::: proof
由@thm:cenum-theories知$\mathrm{Thm}_T$是可枚举的。设$A = \{ d : \varphi_d(d) = 0 \}$和$B = \{ d : \varphi_d(d) = 1 \}$。它们都是可枚举的且互不相交，因此@prop:ginc-rosser给出公式$\alpha(x)$，使得$\mathsf{Q} \vdash \alpha(\bar{d})$对$d \in A$成立，$\mathsf{Q} \vdash \neg \alpha(\bar{d})$对$d \in B$成立。令程序$P_{f(z, e)}$对任意输入轮流枚举$W_e$和$\mathrm{Thm}_T$，并等待$\alpha(\bar{z})$的编码出现。若该编码先出现在$W_e$中，就输出$0$；若它先出现在$\mathrm{Thm}_T$中，就输出$1$。由s-m-n定理，$f$是全函数且可计算。@prop:cenum-parameters给出一个全可计算函数$n$，满足$\varphi_{n(e)} = \varphi_{f(n(e), e)}$。设$d = n(e)$，并令$p(e)$是$\alpha(\bar{d})$的编码。

设$W_e \subseteq \overline{\mathrm{Thm}_T}$。若$p(e) \in W_e$，则该编码不出现在$\mathrm{Thm}_T$中，所以$\varphi_d(d) = 0$。于是$d \in A$，且$T \vdash \alpha(\bar{d})$，所以$p(e) \in \mathrm{Thm}_T$，矛盾。若$p(e) \in \mathrm{Thm}_T$，则该编码不出现在$W_e$中，所以$\varphi_d(d) = 1$。于是$d \in B$，而$T$同时证明了$\alpha(\bar{d})$和$\neg \alpha(\bar{d})$，这与一致性矛盾。所以$p(e) \in \overline{\mathrm{Thm}_T} \setminus W_e$。
:::

这强化了@thm:ginc-undecidable：根据下一个定理，$\mathrm{Thm}_T$的难度相当于$K$。

::: theorem thm:tdeg-myhill-creative (迈尔希尔) {lean="none: the proof is long and is left to a later pass"}
一个创造性集合$C$是$1$-完备的：$A \le_1 C$对每一个可枚举集$A$。因此，对于一个可枚举集$C$，下列条件等价：$C$是创造性的，$K \le_m C$，以及$K \le_1 C$。
:::

我们首先使生产函数是单射的。根据 s-m-n 定理，存在一个全计算可得的$g$，满足$W_{g(e)} = W_e \cup \{ p(e) \}$。若$W_e \subseteq Y$，则通过关于$k$的归纳法，对每一个$k$都有$W_{g^k(e)} = W_e \cup \{ p(g^j(e)) : j < k \} \subseteq Y$。每个$p(g^k(e))$属于$Y \setminus W_{g^k(e)}$，因此这些值互不相同且属于$Y \setminus W_e$。

::: lemma lem:tdeg-injective (一个单射的生成函数) {lean="none: the proof is long and is left to a later pass"}
每一个生成集$Y$都有一个单射生成函数。
:::

::: proof
设$p$对$Y$有效，且$g$如上所述。通过$e$上的递归定义$q(e)$：$q(e)$是$p(e), p(g(e)), \dots, p(g^e(e))$中第一个不属于$q(0), \dots, q(e - 1)$的值。若不存在这样的值，则$q(e)$是最小的不属于$q(0), \dots, q(e - 1)$的数。于是$q$是全定义的、可计算的且单射的。若$W_e \subseteq Y$，则$e + 1$的取值互不相同，因此其中有一个不属于$e$之前的$q$的值，而$q(e)$是一个$p(g^k(e)) \in Y \setminus W_e$的值。
:::

::: proof (@thm:tdeg-myhill-creative的证明)
设$p$是$\overline{C}$的一个注入型生成函数，且$A$是可枚举的。根据s-m-n定理，存在一个全计算可实现的$f$，使得$P_{f(z, y)}$在$x$上运行时，会等待$y$出现在$A$中，若出现则在$x = p(z)$成立时停止，否则无限循环。因此，当$y \in A$成立时，$W_{f(z, y)} = \{ p(z) \}$成立；当$y \notin A$成立时，$W_{f(z, y)} = \emptyset$成立。取$n$来自@prop:cenum-parameters，使得$W_{n(y)} = W_{f(n(y), y)}$成立。其证明给出$n(y) = d(v(y))$，其中$d$和$y \mapsto v(y) = s^1_1(b, y)$是注入的（@exr:halt-smn-length）。所以$h = p \circ n$是全定义的、可计算的且为注入的。

若$y \notin A$，则$W_{n(y)} = \emptyset \subseteq \overline{C}$，所以$h(y) \in \overline{C}$。若$y \in A$，则$W_{n(y)} = \{ h(y) \}$。若$h(y) \in \overline{C}$，则$W_{n(y)} \subseteq \overline{C}$，所以$h(y) \notin W_{n(y)}$，矛盾。所以$h(y) \in C$。因此$h$是$A$到$C$的一一归约。

创造性集是$1$-完全的，因此$K \le_1 C$；$K \le_1 C$推出$K \le_m C$；而$K \le_m C$与$C$的可枚举集结合，由@prop:tdeg-k-creative可知$C$是创造性集。
:::

::: check chk:tdeg-creative
1. $\mathbb{N}$是否具有生成性？$\emptyset$是否具有生成性？
2. @prop:tdeg-theory-creative 的证明中使用了 $T$ 的一致性吗？
3. 在@lem:tdeg-injective中，为何当$W_e \subseteq Y$时，值$p(g^k(e))$互不相同？
:::
