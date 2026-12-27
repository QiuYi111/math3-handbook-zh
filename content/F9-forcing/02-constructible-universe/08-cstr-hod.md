---
title: 可从序数定义的
---

是否存在第二种方法，能够在一个ZF模型的内部得到一个满足选择公理的模型？选择公理要求对每个集合赋予一个良序。序数从一开始就有良序。所以，让我们收集那些可以用序数命名的集合。如果 $A$ 的每个元素都有一个名称，且这些名称良序排列，那么 $A$ 也有良序。

数 $\omega_1$ 有一个名称：“最小的不可数序数”。集合 $\mathcal{P}(\omega)$、带参数 $\omega + 5$ 的集合 $V_{\omega + 5}$，以及每个序数 $\gamma$，也都各有名称；后者的名称是“$x = \gamma$”，参数是 $\gamma$。名称是带有有限多个序数作为参数的公式，并且它在 $\mathbf{V}$ 中恰好对一个集合成立。

## 一个适用于所有名字的公式

有一个困难。我们无法在集合论的语言中说“存在一个公式 $\varphi$，它只对 $x$ 成立”，因为根据塔斯基定理，$\mathbf{V}$ 中的真值不可定义。但在集合 $V_\beta$ 中的真值是集合之间的关系。所以我们只考虑在某个 $V_\beta$ 中起作用的名称。

::: definition def:cstr-od (序数可定义，HOD)
一个集合 $x$ 是**序数可定义集合**，如果存在一个序数 $\beta$、一个公式的代码 $\varphi$ 以及一些序数 $\gamma_1, \dots, \gamma_k < \beta$，使得 $x$ 是 $V_\beta$ 中唯一满足下述条件的元素：
$$ (V_\beta, \in) \models \varphi[x, \gamma_1, \dots, \gamma_k] . $$ {#eq:cstr-od}
我们用 $\mathrm{OD}$ 表示这类集合的类。一个集合 $x$ 是 **继承序数可定义集合**，当且仅当 $x$ 且 $\operatorname{TC}(x)$ 的所有元素都是序数可定义的。我们用 $\mathbf{HOD}$ 表示这类集合的类。
:::

这两个类都由不含参数的公式给出。下一个引理表明没有丢失任何东西。

::: lemma lem:cstr-od-meaning (V 中的名称)
设 $\varphi(x, z_1, \dots, z_k)$ 为一个公式。ZF 证明：如果 $\gamma_1, \dots, \gamma_k$ 是序数，且 $x$ 是唯一满足 $\varphi(x, \gamma_1, \dots, \gamma_k)$ 的集合，那么 $x \in \mathrm{OD}$。
:::

::: proof
由反射原理（@thm:cum-reflection），存在极限序数 $\beta$，使得 $x, \gamma_1, \dots, \gamma_k \in V_\beta$，并且 $V_\beta$ 反射 $\varphi$。令 $y \in V_\beta$。那么 $(V_\beta, \in) \models \varphi[y, \bar{\gamma}]$ 等价于 $\varphi(y, \bar{\gamma})$，并且这只对 $y = x$ 成立。
:::

另一方面，@eq:cstr-od 本身就是集合论的一个公式。它用序数 $\beta$ 和 $\gamma_1, \dots, \gamma_k$ 以及代码 $\varphi$，在 $\mathbf{V}$ 中命名 $x$。代码是 $V_\omega$ 中的一个集合，所以它等于 $d(n)$ 对某个数 $n$ 的取值，而 $n$ 也是一个序数。

## 所有序数可定义集合的列表

我们给有限序数序列排序。先比较最大的项，再比较长度，最后从左到右比较各项。例如，
$$ (3, 1) < (0, 5) < (5, 0) < (0, 0, 5) < (\omega) . $$
空序列排在最前面。这是一个良序。事实上，在一个非空的序列类中，我们先取最大值最小的那些序列，再取其中长度最小的那些序列。然后我们取第一项最小的，再取第二项最小的，依此类推。对每个序数 $\mu$，最大值不超过 $\mu$ 的序列构成一个集合。因此，在任一给定序列之前的序列构成一个集合，我们就可以用序数来数所有序列。设 $s_\xi$ 为编号是 $\xi$ 的序列。

设 $s_\xi = (\beta, n, \gamma_1, \dots, \gamma_k)$，其中 $n < \omega$，且代码 $d(n) = \varphi$，并假设恰好有一个 $x \in V_\beta$ 满足 @eq:cstr-od。这时令 $E(\xi) = x$。在所有其他情况下令 $E(\xi) = \emptyset$。于是 $E$ 是一个定义在序数上的类函数，由不含参数的公式给出，并且
$$ \mathrm{OD} = \{E(\xi) : \xi \in \mathbf{Ord}\} . $$ {#eq:cstr-list}
这里$\emptyset$是序数可定义的，因此第二种情况没有新增内容。

::: theorem thm:cstr-hod (HOD 是 ZFC 的一个模型)
ZF 证明了$\mathbf{HOD}$是一个内模型，并且在$\mathbf{HOD}$中选择公理成立。
:::

这是一个模式，每个公理对应一个定理。

@fig:cstr-hod展示了该模型的位置。

::: figure fig:cstr-hod {fig=f9-cstr-hod width=0.95}
这三个类满足 $\mathbf{L} \subseteq \mathbf{HOD} \subseteq \mathbf{V}$。ZFC 无法判定两个包含关系中的哪一个取等号。右边的表格列出了可能的情况。
:::

::: proof
*检验。* 一个集合 $x$ 属于 $\mathbf{HOD}$，当且仅当 $x \in \mathrm{OD}$ 且 $x \subseteq \mathbf{HOD}$，因为 $\operatorname{TC}(x) = x \cup \bigcup_{y \in x} \operatorname{TC}(y)$。所以 $\mathbf{HOD}$ 是传递的。序数 $\gamma$ 属于 $\mathrm{OD}$，而它的元素都是序数。所以由归纳法可得 $\mathbf{Ord} \subseteq \mathbf{HOD}$。

*一个有用的元素。* 对每个序数 $\beta$，集合 $H_\beta = V_\beta \cap \mathbf{HOD}$ 属于 $\mathbf{HOD}$。它是 $\mathbf{HOD}$ 的子集，并且可以用公式“$x = V_\beta \cap \mathbf{HOD}$”以参数 $\beta$ 来命名它。

我们使用 @prop:absm-axiom-tests 的检验。外延公理和基础公理成立，并且 $\omega \in \mathbf{HOD}$。

*配对、并集、幂集和替换。* 在每种情况下，我们需要 $\mathbf{HOD}$ 中的一个元素，它包含 $\mathbf{HOD}$ 中某些给定的元素。对于配对，这些元素是 $a$ 和 $b$。对于并集，它们是 $\bigcup A$ 的元素；对于幂集，它们是 $\mathcal{P}(A) \cap \mathbf{HOD}$ 的元素。对于替换，它们是公式对 $A$ 的元素 $x$ 所取的值 $y \in \mathbf{HOD}$。在每种情况下，这些元素构成 $\mathbf{V}$ 中的一个集合，所以它们的秩有界，并且它们都属于某个 $H_\beta$，其中 $\beta$ 适当选取。

*分离。* 设 $A, p_1, \dots, p_m \in \mathbf{HOD}$，且设 $S = \{x \in A : \varphi^{\mathbf{HOD}}(x, p_1, \dots, p_m)\}$。则 $S \subseteq A \subseteq \mathbf{HOD}$。集合 $A$ 和 $p_1, \dots, p_m$ 在 $\mathrm{OD}$ 中，所以 $A = E(\xi_0)$ 和 $p_i = E(\xi_i)$ 对某些序数成立。则 $S$ 是唯一的集合 $y$ 与
$$ \forall x\ \bigl(x \in y \leftrightarrow x \in E(\xi_0) \wedge \varphi^{\mathbf{HOD}}(x, E(\xi_1), \dots, E(\xi_m))\bigr) . $$
这是一个带有参数 $\xi_0, \dots, \xi_m$ 的公式，因为 $\mathbf{HOD}$ 和 $E$ 都由不含参数的公式给出。所以由 @lem:cstr-od-meaning 得 $S \in \mathrm{OD}$，再由检验得 $S \in \mathbf{HOD}$。

*选择公理。* 设 $A \in \mathbf{HOD}$。对 $x \in A$，令 $\nu(x)$ 为满足 $E(\xi) = x$ 的最小序数 $\xi$。它存在，因为 $x \in \mathrm{OD}$。函数 $\nu = \{(x, \nu(x)) : x \in A\}$ 是一一的。它的元素是 $\mathbf{HOD}$ 中元素的有序对，所以它们属于 $\mathbf{HOD}$。利用 $A = E(\xi_0)$，我们可以用序数 $\xi_0$ 命名 $\nu$。所以 $\nu \in \mathrm{OD}$，并且 $\nu \in \mathbf{HOD}$。在 $\mathbf{HOD}$ 中，它是从 $A$ 到序数的单射，从而给出 $A$ 的一个良序。所以 $\mathbf{HOD}$ 中的每个集合在 $\mathbf{HOD}$ 中都有良序，由 @thm:cho-equivalence 可知，选择公理在其中成立。
:::

这给出了选择公理相对于 ZF 相容的第二个证明：我们对类 $\mathbf{HOD}$ 使用 @thm:absm-relative-consistency。这个证明不需要绝对性，也不需要新层次的阶段或反射。它很短，而且只靠一个想法。代价是，我们对 $\mathbf{HOD}$ 的了解少于对 $\mathbf{L}$ 的了解。它没有告诉我们 $\mathcal{P}(\omega)$ 在 $\mathbf{HOD}$ 中有多大。

::: example ex:cstr-hod-reals (实数组成的集合)
集合 $\mathbb{R} = \mathcal{P}(\omega)$ 不带任何参数就是序数可定义的。它属于 $\mathbf{HOD}$ 吗？由前面的检验，这当且仅当每个实数都是序数可定义的。集合 $\mathbf{HOD}$ 中的实数有一个良序，并且它是可定义的：比较 $\nu(x)$ 和 $\nu(y)$ 即可。所以 $\mathbb{R} \in \mathbf{HOD}$ 蕴含 $\mathbb{R}$ 有一个可定义的良序。

如果我们舍去序数，而要求找出那些无需参数即可命名的集合，那么这一点就无法用一个公式来表达。假设在每个 ZF 模型中都有某个公式能做到这一点。名字只有可数多个。因此，在具有不可数多个序数的模型中，必定有某个序数没有名字。于是最小的那个序数也会有名字。
:::

## 关于包含关系已知什么

$\mathbf{HOD}$是内模型，因此由@thm:cstr-minimal可得$\mathbf{L} \subseteq \mathbf{HOD}$。若$\mathbf{V} = \mathbf{L}$成立，则这三个类彼此相等。其余情形需要力迫法，这里只陈述结果。

- $\mathbf{L} = \mathbf{HOD} \ne \mathbf{V}$是可能的。存在由齐次力迫扩张得到的$\mathbf{L}[G]$，其中$\mathbf{HOD}$仍是$\mathbf{L}$[@fuchshamkinsreitz2015]。在这样的扩张中，没有任何涉及序数的公式能够选取一个新的序数集合。
- $\mathbf{L} \ne \mathbf{HOD} = \mathbf{V}$是可能的。我们可以把每个集合写进函数$\kappa \mapsto 2^\kappa$的取值中，从而使它获得一个基于序数的名字。证明见[@fuchshamkinsreitz2015]，这一想法可追溯至[@mcaloon1971]。

所以“$\mathbf{V} = \mathbf{HOD}$”不由 ZFC 决定。ZF 加上这句话可以证明选择公理，而且函数$E$甚至给出了$\mathbf{V}$的一个可定义良序。语句$\mathbf{V} = \mathbf{L}$在$\mathbf{L}$中为真。$\mathbf{V} = \mathbf{HOD}$在$\mathbf{HOD}$中为真吗？@exr:cstr-hod-hod追问$\mathbf{L}$的证明在哪一步失效。

本卷第6.8节在一个新场合用到了$\mathbf{HOD}$这一想法。在那里，集合用序数和部分新实数来命名，而它们构成的模型中选择公理不成立。

::: check chk:cstr-hod
1. 为什么每个有有限描述的实数，例如素数集合，都属于$\mathbf{HOD}$？
2. 设$x, y \in \mathrm{OD}$。证明$\{x, y\}$和$x \cup y$属于$\mathrm{OD}$。$x$的每个元素都在$\mathrm{OD}$中吗？
3. 把序列$(2)$、$(0, 2)$、$(1, 1)$、$(2, 0)$和$(0, 0, 1)$排成顺序。
4. 为什么@lem:cstr-od-meaning的证明对每个公式都给出一个定理，而不是一个定理？
:::
