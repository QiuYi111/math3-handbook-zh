---
title: 消去量词
---

没有量词的公式很容易理解：它的真值仅取决于其自由变量的原子事实。有些理论具有这样的性质：每个公式都等价于一个没有量词的公式。本节通过一个算法证明了$\mathrm{DLO}$具有这一性质，并得出三个推论。

## 定义

::: definition def:dfn-quantifier-elimination (消去量词)
一个理论$T$在$\mathcal{L}$中具有**消去量词**，当且仅当对每个公式$\varphi(x_1, \dots, x_n)$，都存在一个不含量词的公式$\psi(x_1, \dots, x_n)$，使得
$$
T \models \forall x_1 \, \cdots \, \forall x_n \, (\varphi \leftrightarrow \psi) .
$$
:::

对于句子 $\varphi$，公式 $\psi$ 是一个不含量词的句子。如果 $\mathcal{L}$ 不包含常量符号，其唯一的原子句子是 $\bot$，因此 $\psi$ 等价于 $\bot$ 或 $\neg \bot$。下一个引理将量词消去归结为逐个处理一个量词。一个“文字”是原子公式或其否定。

::: lemma lem:dfn-qe-one (一个量词就足够了)
设$T$是一个理论。设 $\exists y \, \psi$ 是任一公式，其中 $\psi$ 是若干文字的合取。假设总存在一个公式 $\chi$，它不含量词，其自由变量都在 $\exists y \, \psi$ 的自由变量之中，使得对自由变量的所有取值都有 $T \models \exists y \, \psi \leftrightarrow \chi$。那么 $T$ 具有量词消去性质。
:::

::: proof
由公式$\varphi$进行归纳。原子公式不含量词。若$\varphi$与$\varphi'$等价于$\psi$与$\psi'$且不含量词，则$\neg \varphi$与$(\varphi \circ \varphi')$等价于$\neg \psi$与$(\psi \circ \psi')$。公式$\forall y \, \varphi$等价于$\neg \exists y \, \neg \varphi$，因此只需处理$\exists y \, \varphi$。由归纳法可知，$\varphi$等价于一个不含量词的公式$\psi$。将$\psi$中的原子公式视为命题变量。由@thm:bool-normal-form知，$\psi$等价于一个合取式的析取式$\delta_1 \vee \dots \vee \delta_r$。量词$\exists y$分布于$\vee$上，因此$\exists y \, \varphi$等价于$\exists y \, \delta_1 \vee \dots \vee \exists y \, \delta_r$，且对每个$\exists y \, \delta_i$均可应用假设。
:::

## 稠密线性序

::: theorem thm:dfn-dlo-qe (DLO具有量词消去)
理论 $\mathrm{DLO}$ 具有量词消去。
:::

::: proof
我们验证@lem:dfn-qe-one的假设。设$\psi$是变量$y, x_1, \dots, x_n$中的文字的合取。在线性序中，$\neg (u < v)$等价于$(v < u \vee u = v)$，$\neg (u = v)$等价于$(u < v \vee v < u)$。经过这些替换并使用分配律，$\psi$成为原子公式$u < v$和$u = v$的合取之析取。再次，$\exists y$对$\vee$有分配律，因此可设$\psi$是原子公式的合取。不含$y$的合取项可移到$\exists y$的作用域之外。于是：

- 若$y < y$是合取项，则$\exists y \, \psi$等价于$\bot$。合取项$y = y$可以删去。
- 若$y = x_i$或$x_i = y$是合取式，则$\exists y \, \psi$等价于$\psi[x_i / y]$，后者不含量词。
- 否则，$\psi$形如$\bigwedge_{i \in I} x_i < y \wedge \bigwedge_{j \in J} y < x_j$，其中$I, J$是两个指标集。

在最后一种情形中，我们断言 $\exists y \, \psi$ 在 $\mathrm{DLO}$ 中与 $\bigwedge_{i \in I, \, j \in J} x_i < x_j$ 等价，而如果 $I$ 或 $J$ 为空，则它就是 $\neg \bot$。如果 $y$ 存在，那么由传递性，$x_i < y < x_j$ 给出 $x_i < x_j$。反之，设对所有 $i \in I$ 和 $j \in J$ 都有 $x_i < x_j$。如果 $I$ 和 $J$ 都非空，令 $x_i$ 为满足 $i \in I$ 的 $x_i$ 中最大的，并令 $x_j$ 为满足 $j \in J$ 中最小的。于是 $x_i < x_j$，而稠密性给出介于二者之间的 $y$。如果 $J$ 为空，则由于不存在最大元素，在最大的 $x_i$ 之上存在 $y$。如果 $I$ 为空，则由于不存在最小元素，在最小的 $x_j$ 之下存在 $y$。如果两者都为空，则任意元素都可以。
:::

@fig:dfn-qe-step展示了最后一种情形。这个证明是一个算法，因为每一步都是对公式的有限改写。

::: figure fig:dfn-qe-step {fig=f2-dfn-qe-step width=0.95}
在稠密序中消去一个量词：$\exists y \, (x_1 < y \wedge x_2 < y \wedge y < x_3 \wedge y < x_4)$。下界$x_1, x_2$必须全都在上界$x_3, x_4$之下，然后稠密性在最大下界与最小上界之间的空隙中放入一点$y$。因此该公式等价于四个条件$x_i < x_j$，其中$i \in \{1, 2\}$和$j \in \{3, 4\}$。
:::

::: algorithm alg:dfn-dlo-qe (稠密序上的量词消去)
输入：$\{<\}$中的公式$\varphi$。输出：一个不含量词、自由变量属于$\varphi$的公式，它在$\mathrm{DLO}$的每个模型中都与$\varphi$等价。

1. 若$\varphi$是原子式或$\bot$，返回$\varphi$；若$\varphi$是$\neg \varphi_1$或$(\varphi_1 \circ \varphi_2)$，对各部分应用该算法。
2. 如果$\varphi$是$\forall y \, \varphi_1$，则对$\exists y \, \neg \varphi_1$应用步骤3，并返回结果的否定。
3. 如果$\varphi$是$\exists y \, \varphi_1$，则对$\varphi_1$应用算法，并将结果写成原子公式的合取的析取形式$u < v$和$u = v$。
4. 在每个合取式中：如果$y < y$出现，则去掉该合取式；去掉每一个$y = y$；如果$y = x$或$x = y$与$x \neq y$同时出现，则在各处将$x$代入$y$。否则，将包含$y$的合取项分别用$u < w$替代，对每个合取项$u < y$和每个合取项$y < w$均如此处理。
5. 取合取式的析取，或若无剩余则为$\bot$
:::

兰兰在例子/F2/efgame中实现的函数`Eliminate`执行该算法。其对一个合取式的第4步为：

```go file=examples/F2/efgame/qe.go region=exists
var rest conj
var below, above []string // the y with y < x, and the z with x < z
for _, a := range c {
    switch {
    case a.U == x && a.V == x:
        if a.Less { // x < x is false
            return nil, false
        }
    case !a.Less && (a.U == x || a.V == x): // x = y: put y for x everywhere
        y := a.U
        if y == x {
            y = a.V
        }
        return substitute(c, x, y)
    case a.Less && a.V == x:
        below = append(below, a.U)
    case a.Less && a.U == x:
        above = append(above, a.V)
    default:
        rest = append(rest, a)
    }
}
// some x lies above each y and below each z exactly when each y lies below each z
for _, y := range below {
    for _, z := range above {
        rest = append(rest, atom{true, y, z})
    }
}
return clean(rest)
```

::: example ex:dfn-qe-run (两次消元)
对于$\exists z \, (x < z \wedge z < y)$，合取式下方有$x$，上方有$z$和$y$，因此第4步得到$x < y$。在稠密序中，介于$x$与$y$之间的点存在当且仅当$x < y$。

对于$\forall z \, (z < x \to z < y)$，第2步变为$\exists z \, \neg (z < x \to z < y)$，即$\exists z \, (z < x \wedge \neg (z < y))$。否定的原子变为$y < z \vee y = z$，因此有两个合取式。第一个是$z < x \wedge y < z$，得到$y < x$。第二个是$z < x \wedge y = z$，将$y$代入$z$，得到$y < x$。输出是$\neg (y < x)$。用语言表述：对于$x$下方的每个点，它恰好在$y$下方当且仅当$x \leq y$。
:::

测试检查句子以及至多含三个自由变量的公式的输出。对于句子，输出不含变量，其真值是句子在$(\mathbb{Q}, <)$中的真值。对于公式，输出与输入在每个赋值下，于$(\mathbb{Q}, <)$中一致，这些赋值给自由变量取值$0, 1, 2, 3$。这些赋值给出自由变量的每一种次序，并且由@thm:dfn-automorphism可知，公式在$(\mathbb{Q}, <)$中的真值只依赖于这种次序。

## 三个推论

首先，量词消去给出了@prop:dfn-dlo-complete的第二个证明，并且带有算法。$\{<\}$中的句子$\sigma$在$\mathrm{DLO}$中等价于一个不含量词的句子，该句子由$\bot$经逻辑连接词构成。因此它等价于$\bot$或$\neg \bot$，并且$\mathrm{DLO} \models \sigma$或$\mathrm{DLO} \models \neg \sigma$。@alg:dfn-dlo-qe算出是哪一种。

其次，我们找出$\mathbb{Q}$的可定义子集。$\mathbb{Q}$的一个*区间*是集合$\{ x : c < x < d \}$，其中$c, d \in \mathbb{Q} \cup \{-\infty, \infty\}$。

::: proposition prop:dfn-dlo-definable (有理数上的可定义子集)
$\mathbb{Q}$的一个子集在$(\mathbb{Q}, <)$中带参数可定义，当且仅当它是有限个点和区间之并。
:::

::: proof
点$c$由$x = c$定义，区间由$c < x \wedge x < d$定义 fmt，无限端点处省略相应的合取项。因此，有限个点和区间的并是可定义的。反之，设$\varphi(x, y_1, \dots, y_m)$和参数$b_1, \dots, b_m$定义$X$。由@thm:dfn-dlo-qe和@prop:dfn-dlo-complete可知，$\varphi$在$(\mathbb{Q}, <)$中等价于一个不含量词的公式$\psi$。该公式的原子公式把$x$与某个$b_j$、两个参数或$x$自身作比较。现将参数排成$c_1 < \dots < c_k$，如@fig:dfn-intervals所示，它们把$\mathbb{Q}$分成点$c_i$和它们之间的$k + 1$个区间。在每一块上，$\psi$的每个原子公式都有恒定真值，所以$\psi$也有恒定真值。因此$X$是其中若干块的并。
:::

::: figure fig:dfn-intervals {fig=f2-dfn-intervals width=0.95}
参数$c_1 < c_2 < c_3$把$\mathbb{Q}$分成三个点和四个区间。在$x$中不含量词、使用这些参数的公式，在每一块上有恒定的真值。粗线所画的集合由$((x < c_1 \vee x = c_2) \vee c_3 < x)$定义：第一个区间、点$c_2$和最后一个区间的并。
:::

第三，该方法适用于其他理论。设$\mathcal{L}_P = \{0, S, +, <\} \cup \{ \equiv_m : m \geq 2 \}$，其中$x \equiv_m y$表示$m$整除$x$与$y$的差。设$\mathfrak{P}$为$\mathbb{N}$配上这些运算和关系，并令*Presburger 算术*为$\operatorname{Th}(\mathfrak{P})$。M. Presburger 证明了它具有量词消去[@presburger1929]。我们陈述这一结果，但不作证明。同余关系是必需的：没有它们，$\exists y \, (x = y + y)$就没有不含量词的等价公式。

集合$X \subseteq \mathbb{N}$从某一点起是*周期的*，是指存在$N$和$p \geq 1$，使得对每个$x \geq N$，$x \in X$当且仅当$x + p \in X$。

::: proposition prop:dfn-presburger-periodic (Presburger 算术的可定义集合)
一个集合$X \subseteq \mathbb{N}$在$(\mathbb{N}, +)$中带参数可定义，当且仅当它从某一点开始是周期性的。
:::

::: proof
结构$(\mathbb{N}, +)$由$x + x = x$定义$0$，由$\exists z \, (\neg (z = 0) \wedge x + z = y)$定义序，把$1$定义为$0$上方的最小元素，并由$\exists z \, (x = y + m z \vee y = x + m z)$定义$x \equiv_m y$，其中$m z$是$m$个$z$的和。因此它定义的集合与$\mathfrak{P}$相同。由$\mathfrak{P}$的量词消去，由$\varphi(x)$带参数定义的集合$X$可由一个不含量词的公式定义。该公式的原子公式用$k, k', c, c' \in \mathbb{N}$按$=$、$<$或$\equiv_m$比较两个项$k x + c$和$k' x + c'$。按$=$或$<$比较的式子，对大于$c + c'$的$x$有恒定的真值，因为$x$的系数较大的那一方占优。按$\equiv_m$比较的式子是周期的，周期为$m$。如果两个集合分别从$N$和$N'$起是周期的，周期分别为$p$和$p'$，那么它们的交、并以及补集从$\max(N, N')$起是周期的，周期为$p p'$。因此$X$从某一点起是周期的。

反之，设$X$从$N$起是周期的，周期为$p$。那么$X$是有限集$X \cap \{0, \dots, N + p - 1\}$与诸集合$\{ x \geq N : x \equiv_p r \}$的并，其中$r \in X$取遍满足$N \leq r < N + p$的数。每一部分都是可定义的，因为每个数都是可定义的。
:::

::: lean prop:dfn-presburger-periodic
:::

因此，平方数集合在$(\mathbb{N}, +)$中不可定义。在任意$N$之后，相邻平方数之间的差会从$n^2$和$(n + 1)^2$增大到$2n + 1$，该差无界增长，所以不存在可行的周期$p$。乘法不能由加法定义。第10章和第11章表明，加入乘法后，可定义的集合会变得丰富得多。

::: check chk:dfn-qe
1. 从$\mathrm{DLO}$中移除$\exists y \, (y < x \wedge y < z)$中的量词。
2. $\operatorname{Th}(\mathbb{Z}, <)$在$\{<\}$中是否有量词消去？提示：查看$\exists z \, (x < z \wedge z < y)$中$(0, 1)$和$(0, 2)$这对元素。
3. 偶数集合在$(\mathbb{N}, +)$中可定义吗？$2$的幂组成的集合呢？
:::
