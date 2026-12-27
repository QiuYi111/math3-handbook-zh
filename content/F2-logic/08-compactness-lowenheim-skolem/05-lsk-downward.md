---
title: 向下洛文海姆-斯科伦定理
---

结构可能很大，而可数语言对它只能说可数多条陈述。本节把这一计数事实变成一个定理：每个可数语言的结构都有一个可数的初等子结构，并且可以要求它包含给定的可数集合。证明通过添加见证元来构造这个小结构，正如第7章的亨金构造通过添加常元来构造一样。

## 斯科伦函数

::: definition def:lsk-skolem-function (斯科伦函数)
设$\mathfrak{B}$为$\mathcal{L}$-结构，$\varphi(x_1, \dots, x_n, y)$为公式。$\varphi$在$\mathfrak{B}$中的**斯科伦函数**是函数$f_{\varphi} \colon B^n \to B$，使得对所有$b_1, \dots, b_n \in B$，若$\mathfrak{B} \models \exists y \, \varphi[b_1, \dots, b_n]$，则$\mathfrak{B} \models \varphi[b_1, \dots, b_n, f_{\varphi}(b_1, \dots, b_n)]$。
:::

::: lean def:lsk-skolem-function
:::

当$n = 0$时，斯科伦函数是$B$中一个见证句子$\exists y \, \varphi$的元素（如果它有见证的话）。斯科伦函数存在：对每个满足$\mathfrak{B} \models \exists y \, \varphi[\vec{b}]$的元组$\vec{b}$，见证元的集合非空，我们从中选一个元素；对其余元组，任取$B$中的一个元素。一般来说，并没有选取见证元的规则，所以这一步用到选择公理（@rem:card-axiom-of-choice）。有些结构中存在这样的规则。在$\mathfrak{N}$中，我们可以取最小的见证元；在@ex:lsk-q-in-r中，证明用一条规则给出了一个有理数见证元。

## 定理

::: theorem thm:lsk-downward (向下洛文海姆-斯科伦定理)
设$\mathcal{L}$为可数语言，$\mathfrak{B}$为$\mathcal{L}$-结构，$X \subseteq B$为可数集合。则$\mathfrak{B}$有一个可数初等子结构$\mathfrak{A}$，满足$X \subseteq A$。
:::

这是**洛文海姆-斯科伦定理**的向下形式，或称向下洛文海姆-斯科伦定理。

::: proof
$\mathcal{L}$的公式是可数符号集上的有限字符串，因此只有可数多个，见@lem:henk-formulas-countable。对每个公式$\varphi(x_1, \dots, x_n, y)$，在$\mathfrak{B}$中选一个斯科伦函数$f_{\varphi}$。选出元素$b_0 \in B$，使第一阶段非空。定义集合$A_0 \subseteq A_1 \subseteq A_2 \subseteq \dots$如下：
$$ A_0 = X \cup \{ b_0 \}, \qquad A_{k + 1} = A_k \cup \{ f_{\varphi}(a_1, \dots, a_n) : \varphi \text{ a formula}, \ a_1, \dots, a_n \in A_k \} , $$
并设$A = \bigcup_{k} A_k$。@fig:lsk-skolem-hull展示了各个阶段。

由对$k$的归纳可知，每个$A_k$都是可数的。集合$A_0$可数。若$A_k$可数，则每个集合$A_k^n$都可数（@prop:card-product-countable），且$A_k^n$中由一个公式和一个元组构成的数对也构成可数集合。因此$A_{k + 1}$是可数多个可数集合的像的并，由@prop:card-countable-union和@cor:card-image-countable可知它可数。再由@prop:card-countable-union可知$A$可数。这些步骤需要选取可数集合的列表，这用到可数选择，@rem:card-countable-choice对此作了说明。

接下来，$A$是$\mathfrak{B}$的一个子结构的论域。设$f$是$n$元函数符号，且$a_1, \dots, a_n \in A$。由于各阶段递增，所有$a_i$都落在同一个阶段$A_k$中。公式$f(x_1, \dots, x_n) = y$恰有一个见证元，即$f^{\mathfrak{B}}(a_1, \dots, a_n)$，所以斯科伦函数给出它，且它属于$A_{k + 1}$。同样，公式$c = y$把$c^{\mathfrak{B}}$放入$A_1$。因此，$A$包含常元，并对$\mathfrak{B}$中的函数封闭，且$A$非空。设$\mathfrak{A}$为$\mathfrak{B}$的子结构，其论域为$A$。

最后，我们应用塔斯基-沃特测试（@thm:lsk-tarski-vaught）。设$a_1, \dots, a_n \in A$且$\mathfrak{B} \models \exists y \, \varphi[a_1, \dots, a_n]$。所有$a_i$都在同一个阶段$A_k$中，所以$b = f_{\varphi}(a_1, \dots, a_n)$属于$A_{k + 1} \subseteq A$，且$\mathfrak{B} \models \varphi[a_1, \dots, a_n, b]$。因此$\mathfrak{A} \preccurlyeq \mathfrak{B}$，且$X \subseteq A_0 \subseteq A$。
:::

::: lean thm:lsk-downward
:::

::: figure fig:lsk-skolem-hull {fig=f2-lsk-skolem-hull width=0.9}
@thm:lsk-downward的证明中所构造的阶段，位于大论域$B$之中。阶段$A_0$包含给定的可数集合。每条箭头都是斯科伦函数在某一阶段元素处的取值，并落入下一阶段。各阶段的并$A$是可数的，并通过塔斯基-沃特测试。
:::

同样的证明适用于任意大小的语言。此时$A_0$的大小不超过$X$，且每个阶段对每个公式与有限元组构成的数对最多只添加一个元素。无穷基数算术给出了这个界，该部分在F3集合论中证明。

::: remark rem:lsk-downward-general (一般界限)
设$\mathfrak{B}$为$\mathcal{L}$-结构，且$X \subseteq B$。则$\mathfrak{B}$有一个初等子结构$\mathfrak{A}$，满足$X \subseteq A$，且$A$不超过由$X$、$\mathbb{N}$和$\mathcal{L}$的公式集所构成的集合中的最大者。对无穷的$X$，若语言的大小不超过$X$，则得到$|A| = |X|$。
:::

## 实数域的一个可数部分

::: example ex:lsk-countable-reals (实数的一个可数初等子结构)
设$\mathfrak{R} = (\mathbb{R}, 0, 1, +, -, \cdot, <)$。对$X = \emptyset$应用@thm:lsk-downward，得到一个可数的$\mathfrak{A} \preccurlyeq \mathfrak{R}$。因此，$\mathfrak{A}$是有序域，其中每个正元素都有平方根，每个奇次多项式都有根。域$\mathfrak{A}$包含$\mathbb{Q}$，因为它包含$1$，并且依据句子$\forall x \, (\neg x = 0 \to \exists y \, x \cdot y = 1)$，$+$、$-$以及取逆运算下均封闭。

$\mathfrak{A}$不满足最小上界性质。由于$A$可数而$\mathbb{R}$不可数（@ex:card-reals-uncountable），存在实数$r \notin A$∉A。令$S = \{ a \in A : a < r \}$。它包含小于$r$的有理数，且每个大于$r$的有理数都是$S$在$A$中的上界。假设$s \in A$是$S$在$A$中的最小上界。则$s \neq r$。若$s < r$，取有理数$q$满足$s < q < r$，它属于$S$且大于$s$。若$s > r$，取有理数$q$满足$r < q < s$，它是更小的上界。两者都不可能，所以$S$在$A$中没有最小上界。
:::

这个例子说明，最小上界性质不能用该语言中的一组一阶句子来表达。它讨论的是论域的全部子集，而一阶公式只对元素量化。@sec:lsk-limits会回到这一点。

## 斯科伦悖论

设$T$是 F3 集合论中以语言$\{ \in \}$写出的集合论公理，并假设$T$相容。由@thm:henk-model-existence知$T$有模型，由@thm:lsk-downward知它有可数模型$\mathfrak{M}$。在集合论中可以证明，$\mathbb{N}$的所有子集组成的集合是不可数的。于是$\mathfrak{M}$有一个元素$m$，它满足公式“$x$是不可数的”，而满足$e \in^{\mathfrak{M}} m$的$e$（属于$M$）在$m$中只有可数多个。这就是*斯科伦悖论*。

这并不矛盾。公式“$x$是不可数的”是说：$M$中没有元素是$\mathfrak{M}$的自然数集到$x$的成员的双射。这样的双射存在于$\mathfrak{M}$之外，但它不是$M$的元素。所以$\mathfrak{M}$中的“可数”和“不可数”指的是$\mathfrak{M}$所含的那些函数，而这些函数可以比全部函数少。

::: check chk:lsk-downward
1. 在@thm:lsk-downward的证明中，为何所有$a_1, \dots, a_n \in A$都位于一个阶段$A_k$之中？
2. 设 $\mathfrak{B} = (\mathbb{R}, <)$ 和 $X = \{ \sqrt{2} \}$。描述 $\mathfrak{B}$ 的一个包含 $X$ 的可数初等子结构。使用 @ex:lsk-q-in-r。
3. 找出$(\mathbb{N}, <)$的所有初等子结构。对公式$\forall z \, \neg (z < y)$和$x < y \wedge \forall z \, \neg (x < z \wedge z < y)$使用塔斯基-沃夫测试。
:::
