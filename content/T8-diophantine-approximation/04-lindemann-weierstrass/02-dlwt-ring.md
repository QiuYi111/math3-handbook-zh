---
title: 指数和构成的环
---

我们希望将一个关系式乘以其共轭。完成之后，新的关系式是否仍然有意义？两个非零数的乘积不为零，但其中一个因子是我们假设为零的数。展开后的乘积中所有项都可能相互抵消，最终只剩下$0 = 0$。为了排除这种情况，我们需要在这些项取得具体值之前，考察它们的和。

## 形式和及其值

::: definition def:dlwt-ring (指数的形式和)
对复数$\alpha$，取一个符号$[\alpha]$。*形式和*是一个有限和
$$ A = \beta_1[\alpha_1] + \dots + \beta_n[\alpha_n] $$
具有不同幂次的$\alpha_i \in \mathbb{C}$和系数$\beta_i \in \mathbb{C}$。系数为$0$的项可以相加或省略。若每个幂次在两个形式和中对应的系数相同，则这两个形式和相等。形式和的集合$\mathcal{E}$在系数的加法和乘积$[\alpha][\alpha'] = [\alpha + \alpha']$下构成一个环，乘积通过分配律扩展到和的形式。$A$的*值*是复数。
$$ \operatorname{ev}(A) = \beta_1e^{\alpha_1} + \dots + \beta_ne^{\alpha_n} . $$
:::

$\mathcal{E}$的单位元是$[0]$，我们把$\beta[0]$记作$\beta$。环公理来自$\mathbb{C}$中加法的规则。在代数中，$\mathcal{E}$称为加法群$\mathbb{C}$的群环。乘积$AA'$中$\gamma$的系数是所有满足$\alpha_i + \alpha'_j = \gamma$的$\beta_i\beta'_j$之和。

由$e^{\alpha+\alpha'} = e^\alpha e^{\alpha'}$（@thm:cps-exp-add）得
$$ \operatorname{ev}(A + A') = \operatorname{ev}(A) + \operatorname{ev}(A'), \qquad \operatorname{ev}(AA') = \operatorname{ev}(A)\operatorname{ev}(A') . $$ {#eq:dlwt-value}
所以$\operatorname{ev} \colon \mathcal{E} \to \mathbb{C}$是环同态映射。

**系数为代数数的指数和**是形式和的值，其中系数和指数都是代数数。具有这种性质的形式和也构成环，因为$\overline{\mathbb{Q}}$是域。在这个较小的环上，@thm:dlwt-linear说明$\operatorname{ev}(A) = 0$仅在$A = 0$时成立。这是关于数的陈述，需要用到分析方法。我们现在要证明的引理是关于形式和的陈述，它很简单。

::: example ex:dlwt-product (出现抵消的乘积)
将$[0] + [\sqrt2] + [-\sqrt2]$乘以$[\sqrt2] - [0]$。六个乘积列在@fig:dlwt-product中。两对格子相互抵消，结果是$[2\sqrt2] - [-\sqrt2]$。两边的值是$5.3563\ldots$、$3.1132\ldots$，其乘积为$16.6757\ldots = e^{2\sqrt2} - e^{-\sqrt2}$。
:::

::: figure fig:dlwt-product {fig=t8-dlwt-product width=0.8}
两个形式和的乘积可以用表格表示。每个格子写一行与一列两指数之和，以及两系数之积。标记相同的格子相互抵消。剩下两个阴影格子。
:::

::: pitfall pit:dlwt-value-zero (非零形式和的值可以是零)
形式和$[i\pi] + [0]$不等于零，因为它有两个指数，系数都是$1$。它的值是$e^{i\pi} + 1 = 0$。所以$\operatorname{ev}$在$\mathcal{E}$上不是单射。定理指出，如果指数和系数都是代数数，它就是单射。由“值为零”不能推出“形式和为零”；要这样推，就要用到这个定理。
:::

## 与加法相容的序

两个非零多项式的乘积不为零，因为最高次项的乘积没有别的项可以抵消。要在这里用同样的论证，我们需要说明哪个指数最大。

::: lemma lem:dlwt-order (复数上的序) {lean="none: Mathlib has the order as the lexicographic order of a product"}
对复数，$z \prec w$表示$\operatorname{Re}z < \operatorname{Re}w$，或者$\operatorname{Re}z = \operatorname{Re}w$且$\operatorname{Im}z < \operatorname{Im}w$。

1. 对任意$z, w$，$z \prec w$、$z = w$、$w \prec z$中恰好有一个成立；且$z \prec w \prec u$推出$z \prec u$。
2. 如果 $z \prec w$，则 $z + u \prec w + u$ 对每一个 $u$ 成立。
3. 若$z \preceq w$且$z' \preceq w'$，则$z + z' \preceq w + w'$；等号只可能在$z = w$且$z' = w'$时成立。
:::

这里$z \preceq w$表示$z \prec w$或$z = w$。

::: proof
(1) 先比较实部；实部相等时，再比较虚部。两种比较都是实数比较，实数上的这些规则成立。(2) 加上$u$，实部加同一个实数，虚部也加同一个实数。所以两种比较的结果都和原来一样。(3) 由第 2 部分，$z + z' \preceq w + z' \preceq w + w'$。如果$z \prec w$或$z' \prec w'$，两步比较中至少有一处是严格的，由第 1 部分知两个和不相等。
:::

这个顺序是为加法设计的。它与乘法不一致：$0 \prec i$，但$i \cdot i = -1 \prec 0$。域$\mathbb{C}$不存在一个同时符合两种运算的顺序，而我们也不需要这样的顺序。

对$A \neq 0$，把$A$按序$\prec$排列后系数不为零的最大指数叫做它的*最大指数*。它一定存在，因为$A$只有有限项。

::: lemma lem:dlwt-no-zero-divisors (没有零因子) {lean="none: exercise exr:dlwt-lean proves it"}
设$A, A' \in \mathcal{E}$非零，它们的最大指数分别是$\lambda$和$\lambda'$。那么$AA' \neq 0$，且它的最大指数是$\lambda + \lambda'$。所以有限个非零形式和的乘积不为零。
:::

::: proof
设$\alpha$是$A$的指数，$\alpha'$是$A'$的指数，且两者的系数均非零。那么$\alpha \preceq \lambda$且$\alpha' \preceq \lambda'$。由@lem:dlwt-order得$\alpha + \alpha' \preceq \lambda + \lambda'$，且等号只在$\alpha = \lambda$和$\alpha' = \lambda'$时成立。所以恰有一个项对的乘积得到指数$\lambda + \lambda'$。它的系数是两个非零复数的乘积。其他指数都比它小。$AA'$的其他指数都更小。最后一句可由归纳法得出。
:::

@fig:dlwt-order给出了两个形式和情形的引理。两对指数可以有相同的和，这时系数可能抵消。最大指数不会出现这种抵消。

::: figure fig:dlwt-order {fig=t8-dlwt-order width=0.9}
左图：$A$（点）和$A'$（方块）的指数，画在@ex:dlwt-leading中，最大指数用彩色标出。右图：两两相加得到的全部指数。空心点被得到两次。彩色点只被得到一次，它是$AA'$的最大指数。实部最大的点中，上面那个最大。
:::

::: example ex:dlwt-leading (图中的和)
设$A = [1+i] - [1-i] + [0]$和$A' = [i] + [-i]$。最大指数分别为$1 + i$和$i$。指数$1$可以由$(1+i) + (-i)$得到，系数为$1$；也可以由$(1-i) + i$得到，系数为$-1$。所以它被抵消。我们得到$AA' = [1+2i] - [1-2i] + [i] + [-i]$。最大指数是$1 + 2i = (1+i) + i$，其系数为$1 \cdot 1$。
:::

::: check chk:dlwt-ring
1. 计算 $([\sqrt2] - [0])([\sqrt2] + [0])$，并比较两边的值。
2. 把$2$、$1 + 5i$、$2 - i$、$1 - 5i$从小到大排列。
3. 设$AA' = [0]$。证明$A$只有一项。（也看看最小指数。）
:::
