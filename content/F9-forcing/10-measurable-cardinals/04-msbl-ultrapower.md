---
title: 宇宙的超幂
---

在 F2 中，结构$\mathfrak{B}$的超幂由从指标集到$B$的函数类组成。现在我们把$\mathbf{V}$（连同关系$\in$）取作$\mathfrak{B}$。这不是集合，所以有三处需要小心。函数类太大，$\mathbf{V}$中的真不是单个公式，而且结果是一个类而不是一个集合。

设$S$为一个集合，$U$是作用于$S$的一个超滤子。在本节中，*函数*$f, g, \dots$始终是指定义域为$S$、值域为任意集合的函数。

## 等价类

对于函数$f$和$g$，令
$$ f =_U g \iff \{s \in S : f(s) = g(s)\} \in U, \qquad f \in_U g \iff \{s \in S : f(s) \in g(s)\} \in U . $$ {#eq:msbl-ult-relations}
与 F2 中一样，关系$=_U$是等价关系，并且$\in_U$尊重它。但如果$U$含有一个不是$S$的集合，则满足$g =_U f$的函数$g$构成真类：在这个集合之外，$g$可取任意值。类不能是任何东西的元素。我们借用 Dana Scott 的技巧，只保留秩尽可能小的函数（@def:cum-rank）。

::: definition def:msbl-ultrapower (宇宙的超幂)
对于函数$f$，令$[f]$为所有满足$g =_U f$的函数$g$构成的集合，其中不存在满足$g' =_U f$且秩小于$g$的$g'$。由$U$得到的**宇宙超幂**是这样的类：
$$ \operatorname{Ult}(\mathbf{V}, U) = \{[f] : f \text{ is a function with domain } S\} $$
配有由下式给出的关系$E$：$[f] \mathrel{E} [g]$当且仅当$f \in_U g$。
:::

集合$[f]$非空且是集合，因为它包含于某个$V_\alpha$。有：$[f] = [g]$当且仅当$f =_U g$。所以$\operatorname{Ult}(\mathbf{V}, U)$是由含参数$U$的公式定义的类，$E$也是如此。@fig:msbl-ultrapower展示了两个给出同一类的函数。

::: figure fig:msbl-ultrapower {fig=f9-msbl-ultrapower width=0.8}
定义在$S$上的两个函数$f$和$g$在一个大集上一致。它们在其余$S$上的差异部分测度为$0$。因此它们表示超幂中的同一个元素$[f] = [g]$。
:::

## Łoś 的定理，逐条公式说明

在 F2 中，Łoś 定理（@thm:lsk-los）是对所有公式的一条陈述。这里不行：根据塔斯基定理（@thm:inc-tarski），“$\varphi$在$\mathbf{V}$中为真”不是含变量$\varphi$的公式。所以我们得到模式：每个公式对应一条定理。对公式$\varphi$，令$\varphi^{\operatorname{Ult}}$为将$\in$换成$E$、且所有量词都限制在$\operatorname{Ult}(\mathbf{V}, U)$上所得的公式。

::: theorem thm:msbl-los (Łoś 的定理对于全集)
设$\varphi(x_1, \dots, x_n)$是集合论公式。ZFC 证明：对每个集合$S$上的超滤子$U$，以及所有定义域为$S$的函数$f_1, \dots, f_n$，
$$ \varphi^{\operatorname{Ult}}([f_1], \dots, [f_n]) \iff \{s \in S : \varphi(f_1(s), \dots, f_n(s))\} \in U . $$ {#eq:msbl-los}
:::

::: proof
我们对$\varphi$归纳。归纳在 ZFC 之外进行：由$\varphi$各部分的证明构造$\varphi$的证明。把@eq:msbl-los右边的集合记为$\| \varphi \|$。

对$x_1 = x_2$和$x_1 \in x_2$，结论就是定义。对$\neg \varphi$和$\varphi \wedge \psi$，结论来自超滤子的两个事实：$S \setminus A \in U$当且仅当$A \notin U$；以及$A \cap B \in U$当且仅当$A \in U$且$B \in U$。

设$\varphi$为$\exists y\, \psi(y, x_1, \dots, x_n)$。若$\varphi^{\operatorname{Ult}}$对$[f_1], \dots, [f_n]$成立，则存在函数$g$，使$\psi^{\operatorname{Ult}}$对$[g], [f_1], \dots, [f_n]$成立。由$\psi$的结论，集合$\| \psi(g, f_1, \dots, f_n) \|$属于$U$。它是$\| \varphi(f_1, \dots, f_n) \|$的子集，所以该集合也属于$U$。

反过来，设$A = \| \varphi(f_1, \dots, f_n) \| \in U$。对每个$s \in A$，存在$y$使$\psi(y, f_1(s), \dots, f_n(s))$。可能的$y$可以构成真类。所以我们取其中秩最小的那些，并由选择公理对每个$s \in A$选出一个元素$g(s)$。对$s \notin A$，令$g(s) = \emptyset$。于是$A \subseteq \| \psi(g, f_1, \dots, f_n) \|$。所以这个集合属于$U$，由$\psi$的结论，公式$\varphi^{\operatorname{Ult}}$对$[f_1], \dots, [f_n]$成立。
:::

对集合$x$，令$c_x$为$S$上取值$x$的常值函数。若把常值函数加入@eq:msbl-los，则右边的集合是$S$或$\emptyset$。于是对每个$\varphi$，我们得到
$$ \varphi^{\operatorname{Ult}}([c_{x_1}], \dots, [c_{x_n}]) \iff \varphi(x_1, \dots, x_n) . $$ {#eq:msbl-constants}
特别地，ZFC 的每条公理在$\operatorname{Ult}(\mathbf{V}, U)$中都为真。对每个超滤子都如此，包括$\omega$上的超滤子。

## 超幂何时是良基础的

我们想比较$\operatorname{Ult}(\mathbf{V}, U)$和$\mathbf{V}$，为此需要一个传递类。带有关系的类如果有良基础的、类大小的且外延的关系，就有传递坍缩。

::: theorem thm:msbl-ultrapower-wf (良基础超幂)
设$U$是集合$S$上的超滤子。关系$E$为$\operatorname{Ult}(\mathbf{V}, U)$是良基础的，当且仅当$U$是可数完备的。在此情况下，存在唯一的传递类$M$，且存在唯一的同构$\pi$从$(\operatorname{Ult}(\mathbf{V}, U), E)$到$(M, \in)$。
:::

::: proof
证明分三部分。若$U$是可数完备的，则$E$的一个无限下降链会给出某一点$s$处集合的下降链。若$U$不是可数完备的，则写出一个下降链。在成立的情形，对$E$递归得到坍缩。

*可数完备超滤子。* 设 $U$ 是可数完备的，并假设超幂的某个非空元素集对 $E$ 没有极小元。那么我们可以为每个 $n$ 选取满足 $[f_{n + 1}] \mathrel{E} [f_n]$ 的函数 $f_0, f_1, \dots$。集合 $B_n = \{s : f_{n + 1}(s) \in f_n(s)\}$ 属于 $U$，$\bigcap_n B_n$ 也是如此。在这个交集中取一个 $s$。于是 $f_0(s) \ni f_1(s) \ni f_2(s) \ni \dots$，这与基础公理相矛盾。

*其他超滤子。* 设对$n \in \omega$有$A_n \in U$，且$\bigcap_n A_n \notin U$。我们可以把$A_n$换成$A_0 \cap \dots \cap A_n$，然后从每个集合中去掉$\bigcap_n A_n$，因为该交集的补集属于$U$。于是可假设$A_0 \supseteq A_1 \supseteq \dots$且$\bigcap_n A_n = \emptyset$。对$s \in S$，令$r(s)$为满足$s \in A_n$的$n$的个数，它是有限的，并令$f_n(s) = \max(r(s) - n, 0)$。对$s \in A_n$有$r(s) \ge n + 1$，所以$f_{n + 1}(s) \in f_n(s)$。因此对每个$n$都有$[f_{n + 1}] \mathrel{E} [f_n]$，且$E$不是良基础的。

*坍缩。* 设$U$是可数完备的。关系$E$是*外延的*，因为由@thm:msbl-los，超幂满足外延公理。它是*类大小的*：若$[g] \mathrel{E} [f]$，则可在测度为$0$的集合上修改$g$，使对所有$s$都有$g(s) \in f(s) \cup \{\emptyset\}$。这类函数构成一个集合，所以满足$[g] \mathrel{E} [f]$的$[g]$构成集合。

由@thm:absm-recursion，在$\operatorname{Ult}(\mathbf{V}, U)$上恰有一个类函数$\pi$，使得
$$ \pi(x) = \{\pi(y) : y \mathrel{E} x\} . $$ {#eq:msbl-collapse}
设$M$为它的值类。则$M$是传递的，且$y \mathrel{E} x$蕴含$\pi(y) \in \pi(x)$。其余部分与莫斯托维定理对集合的情形（@thm:tfr-mostowski）相同。首先，$\pi$是单射的。若不然，取一个$x$，它在$E$中是最小的，且满足$\pi(x) = \pi(x')$对于某个$x' \ne x$。这样的存在性成立，因为$E$是良基础且集状的。对于$y \mathrel{E} x$，存在一个$y' \mathrel{E} x'$使得$\pi(y) = \pi(y')$成立，且由$x$的选择可得$y = y'$。对于$y' \mathrel{E} x'$，存在一个$y \mathrel{E} x$使得$\pi(y) = \pi(y')$成立，同样有$y = y'$。因此，$x$与$x'$在$E$下具有相同的元素，且$x = x'$成立。其次，若$\pi(y) \in \pi(x)$，则存在某个$z \mathrel{E} x$使得$\pi(y) = \pi(z)$成立。于是有$y = z$和$y \mathrel{E} x$。映射到一个传递类的同构必须满足@eq:msbl-collapse，所以$\pi$和$M$是唯一的。
:::

本证明中的“类”始终指有定义的类。这里$M$和$\pi$的定义只用到参数$U$。关于“所有传递类”的定理仍是模式。

我们看到，@eq:msbl-descending中的函数并非偶然。第10.1节的表格证明了$S = \omega$和$A_n = \{k : k > n\}$的第二部分。

## 嵌入

从现在开始，设 $U$ 具有可数完备性。我们忘记 $\operatorname{Ult}(\mathbf{V}, U)$ 这个类，转而研究它的坍缩 $M$。我们将 $[f]$ 定义为 $M$ 中的元素 $\pi([f])$。因此，$M$ 的每个元素都是某个函数 $f$ 在 $S$ 上的 $[f]$，且
$$ [f] \in [g] \iff \{s : f(s) \in g(s)\} \in U, \qquad [f] = [g] \iff \{s : f(s) = g(s)\} \in U . $$ {#eq:msbl-brackets}
对于一个集合$x$，令$j(x) = [c_x]$。这定义了一个类函数$j : \mathbf{V} \to M$。

由于$\pi$是同构，@thm:msbl-los对$M$成立：对每个公式$\varphi$，其相对化$\varphi^M([f_1], \dots, [f_n])$为真当且仅当$\{s : \varphi(f_1(s), \dots, f_n(s))\} \in U$。对于常量函数我们得到
$$ \varphi(x_1, \dots, x_n) \iff \varphi^M(j(x_1), \dots, j(x_n)) . $$ {#eq:msbl-elementary}

$M$是什么？它是一个传递类，且其中每个ZFC公理都成立。它包含所有序数。如果$\alpha$是序数，则$j(\alpha)$是$M$的序数，且$j$在序数上是递增的。因此$j(\alpha) \ge \alpha$，因为序数上的递增映射永远不会低于其自变量。故$\alpha \in M$，因为$M$是传递的。所以$M$是一个内模型，在其中选择公理成立。

若$U$是主的，则无新内容出现：$M = \mathbf{V}$和$j$是恒等式（@exr:msbl-principal-ult）。在下一节中，我们考察一个可测基数上的非主$U$。此时$M$不是$\mathbf{V}$，且$j$会移动一个序数。

::: check chk:msbl-ultrapower
1. 设$U$是$S$上的超滤子。在超幂中，哪一个元素满足空集的定义？描述其在$=_U$中的所有函数类。
2. 设两个函数$a$和$b$满足$f(s) = \{a(s), b(s)\}$。证明$[f] = \{[a], [b]\}$在$M$中成立。
3. 证明@thm:msbl-los时，何处用到了$U$是超滤子而不仅仅是滤子这一性质？
4. 设$U$是定义在$\omega$上的一个非主超滤子。在$\operatorname{Ult}(\mathbf{V}, U)$中，“不存在序数的无限递减序列”这一命题成立。为何这不与@eq:msbl-descending矛盾？
:::
