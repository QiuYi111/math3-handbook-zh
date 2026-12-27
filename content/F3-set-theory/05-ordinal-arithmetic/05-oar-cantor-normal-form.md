---
title: 康托尔标准型
---

每个自然数在十进制中都有唯一的记法，在任何其他进制中也一样（$b \ge 2$）。序数也有类似性质，可以使用任意进制$b \ge 2$。在$\omega$进制中，数字是自然数，这种记法就是康托尔标准型。

## 标准型

::: definition def:oar-normal-form (标准型)
设$b \ge 2$为序数。序数$\alpha$的*$b$进制标准型*是一个表达式

$$
\alpha = b^{\beta_1} \cdot \gamma_1 + b^{\beta_2} \cdot \gamma_2 + \dots + b^{\beta_k} \cdot \gamma_k
$$ {#eq:oar-normal-form}

其中$k \ge 0$，指数满足$\beta_1 > \beta_2 > \dots > \beta_k$，数字满足$0 < \gamma_i < b$。当$k = 0$时，和为空，故$\alpha = 0$。当$b = \omega$时，数字是自然数$c_i > 0$，该表达式称为$\alpha$的**康托尔标准型**：

$$
\alpha = \omega^{\beta_1} \cdot c_1 + \dots + \omega^{\beta_k} \cdot c_k .
$$
:::

::: lean def:oar-normal-form
:::

对于自然数$b$和自然数$\alpha$，指数也是自然数，$b$进制标准型就是通常的$b$进制记法，只是省略了数字$0$。例如，$35 = 2^5 + 2^1 + 2^0$就是2进制记法。

第一个引理用首项给标准型定上界。

::: lemma lem:oar-normal-bound (标准型小于下一个幂)
若$\beta_1 > \dots > \beta_k$和$0 < \gamma_i < b$，且$k \ge 1$，则

$$
b^{\beta_1} \le b^{\beta_1} \cdot \gamma_1 + \dots + b^{\beta_k} \cdot \gamma_k < b^{\beta_1} \cdot (\gamma_1 + 1) \le b^{\beta_1 + 1} .
$$
:::

::: proof
第一个不等式因 $\gamma_1 \ge 1$ 而成立。最后一个不等式因 $\gamma_1 + 1 \le b$ 而成立。对于中间的不等式，我们对 $k$ 进行归纳。对于 $k = 1$，项 $b^{\beta_1} \cdot \gamma_1$ 小于 $b^{\beta_1} \cdot \gamma_1 + b^{\beta_1} = b^{\beta_1} \cdot (\gamma_1 + 1)$。对于 $k > 1$，由归纳假设，尾部 $b^{\beta_2} \cdot \gamma_2 + \dots$ 小于 $b^{\beta_2 + 1} \le b^{\beta_1}$。在左边加上 $b^{\beta_1} \cdot \gamma_1$，并使用 @prop:oar-add-laws 的第3部分。
:::

::: lean lem:oar-normal-bound
:::

## 存在性与唯一性

::: theorem thm:oar-cantor-normal-form (康托尔正规形)
设 $b \ge 2$。每个序数 $\alpha$ 都有且仅有一个以 $b$ 为底的正规形。特别地，每个序数 $\alpha > 0$ 都只有一种方式写成

$$
\alpha = \omega^{\beta_1} \cdot c_1 + \dots + \omega^{\beta_k} \cdot c_k
$$

其中 $\beta_1 > \dots > \beta_k$，且 $c_i > 0$ 是自然数。
:::

::: proof
*存在性。* 我们对 $\alpha$ 进行归纳。对于 $\alpha = 0$，取 $k = 0$。设 $\alpha > 0$，并设 $S = \{\beta : b^\beta \le \alpha\}$。它含有 $0$，且由 @prop:oar-exp-laws 的第6部分，每个元素都至多为 $\alpha$。设 $\beta_1 = \sup S$。由 @prop:oar-exp-laws 的第7部分，$b^{\beta_1} = \sup \{b^\beta : \beta \in S\} \le \alpha$，所以 $\beta_1$ 是 $S$ 的最大元素。除以 @thm:oar-division：

$$
\alpha = b^{\beta_1} \cdot \gamma_1 + \rho , \qquad \rho < b^{\beta_1} .
$$

这里 $\gamma_1 > 0$，因为否则 $\alpha = \rho < b^{\beta_1}$。又 $\gamma_1 < b$，因为否则 $\alpha \ge b^{\beta_1} \cdot b = b^{\beta_1 + 1}$，从而 $\beta_1 + 1 \in S$。现在 $\rho < b^{\beta_1} \le \alpha$，所以由归纳假设，$\rho$ 有正规形。若 $\rho > 0$，其首指数 $\beta_2$ 满足 $b^{\beta_2} \le \rho < b^{\beta_1}$，于是由 @prop:oar-exp-laws 的第4部分，$\beta_2 < \beta_1$。把项 $b^{\beta_1} \cdot \gamma_1$ 放在 $\rho$ 的正规形前面。

*唯一性。* 再次对 $\alpha$ 归纳。取 $\alpha > 0$ 的一个正规形 @eq:oar-normal-form。由 @lem:oar-normal-bound，$b^{\beta_1} \le \alpha < b^{\beta_1 + 1}$，所以 $\beta_1$ 是满足 $b^\beta \le \alpha$ 的最大 $\beta$。尾部 $\rho = b^{\beta_2} \cdot \gamma_2 + \dots$ 小于 $b^{\beta_2 + 1} \le b^{\beta_1}$，所以 $\alpha = b^{\beta_1} \cdot \gamma_1 + \rho$ 是 $\alpha$ 除以 $b^{\beta_1}$ 的带余除法，$\gamma_1$ 和 $\rho$ 分别是 @thm:oar-division 的商和余数。因此 $\beta_1$、$\gamma_1$ 和 $\rho$ 只依赖 $\alpha$。由于 $\rho < \alpha$，归纳假设表明 $\rho$ 只有一个正规形。
:::

::: lean thm:oar-cantor-normal-form
:::

这个证明是一个算法：只要能对涉及的序数进行计算，就取不超过 $\alpha$ 的最大幂 $b^{\beta_1}$，做除法，然后对余数重复。对于以10为底的自然数，这就是求各位数字的常用方法。

::: example ex:oar-normal-forms (正规形)
1. 由 @sec:oar-multiplication，$(\omega + 1) \cdot 2 = \omega \cdot 2 + 1 = \omega^1 \cdot 2 + \omega^0 \cdot 1$。
2. $\omega \cdot 3 + \omega^2 = \omega^2$：$\alpha = \omega \cdot 3 + \omega^2$ 的首项幂是 $\omega^2$，除以 $\omega^2$ 的商是 $1$，余数是 $0$。左边的低次项被吸收。
3. $2^{\omega + 1} = 2^\omega \cdot 2 = \omega \cdot 2$。在2进制下，这个序数是单项 $2^{\omega + 1}$，在 $\omega$ 进制下是 $\omega \cdot 2$。
4. 序数 $\omega^{\omega + 1} \cdot 2 + \omega^3 + 5$ 处于康托尔正规形。它的指数 $\omega + 1$、$3$ 和 $0$ 也有正规形：$\omega + 1 = \omega^1 + \omega^0$、$3 = \omega^0 \cdot 3$，而 $\omega^1$ 的指数 $1$ 是 $\omega^0$。
:::

## 把正规形看作树

例题的第4部分也把指数写成正规形，然后再把它们的指数写成正规形，依此类推。结果是一棵树，画在 @fig:oar-cnf-tree 中。每个节点是一个项 $\omega^\beta \cdot c$；节点含有系数 $c$，其子节点是 $\beta$ 的正规形中的各项。叶节点是项 $\omega^0 \cdot c = c$。

::: figure fig:oar-cnf-tree {fig=f3-oar-cnf-tree width=0.85}
$\omega^{\omega + 1} \cdot 2 + \omega^3 + 5$ 的康托尔正规形画成树。根对每个项有一个子节点。项 $\omega^\beta \cdot c$ 的下面挂着指数 $\beta$ 的正规形中的各项。指数为 $0$ 的项是叶节点。
:::

指数不必小于 $\alpha$。@prop:oar-exp-laws 的第6部分给出 $\beta_1 \le \omega^{\beta_1} \le \alpha$，但等号可以成立：若 $\omega^\varepsilon = \varepsilon$，则 $\varepsilon$ 的正规形是 $\omega^\varepsilon$，其树不是有限的。下一节将说明，在序数 $\varepsilon_0$ 以下这种情况不会发生。

::: check chk:oar-cantor-normal-form
1. 把 $\omega \cdot 2 + 3 + \omega$ 和 $(\omega^2 + 1) \cdot \omega$ 写成康托尔正规形。
2. 把自然数 $100$ 写成 $3$ 进制的正规形。
3. 把 $\omega^\omega$ 写成 $2$ 进制的正规形。（使用 $2^\omega = \omega$。）
:::
