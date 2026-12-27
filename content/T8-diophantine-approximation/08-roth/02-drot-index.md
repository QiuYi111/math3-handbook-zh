---
title: 许多变量中的指数
---

第七章用索引衡量二元多项式的零点（@def:dsie-index）。罗特的证明需要$m$个变量，每个变量配一个权重。

## 除导数

设$K$为特征为$0$的域；我们需要$K = \mathbb{R}$和$K = \mathbb{Q}$。我们记作$x = (x_1, \dots, x_m)$，对于$I = (i_1, \dots, i_m) \in \mathbb{Z}_{\geq0}^m$，我们记作$x^I = x_1^{i_1}\cdots x_m^{i_m}$和$\lvert I\rvert = i_1 + \dots + i_m$。对于$J = (j_1, \dots, j_m)$，其*除法导数*是
$$ \partial_JP = \frac1{j_1!\cdots j_m!}\,\frac{\partial^{\lvert J\rvert}P}{\partial x_1^{j_1}\cdots\partial x_m^{j_m}} . $$ {#eq:drot-divided}
它将一个单项式映射到（@eq:dsie-divided的情况是$m = 2$）
$$ \partial_Jx^I = \binom{i_1}{j_1}\cdots\binom{i_m}{j_m}\,x^{I-J} , $$ {#eq:drot-divided-monomial}
这等于 $0$，除非 $j_h \leq i_h$ 对所有 $h$ 成立。在点 $\beta \in K^m$ 处的泰勒公式为
$$ P(x) = \sum_J\partial_JP(\beta)\,(x_1 - \beta_1)^{j_1}\cdots(x_m - \beta_m)^{j_m} . $$ {#eq:drot-taylor}
设$H(P)$为$P$的系数的绝对值的最大值，如同第7章；并设对每个$h$，$P$在$x_h$中的次数至多为$d_h$。

1. 如果$P$有整数系数，则$\partial_JP$也有整数系数，由@eq:drot-divided-monomial可知。
2. $H(\partial_JP) \leq 2^{d_1+\dots+d_m}H(P)$，因为$\binom{i_h}{j_h} \leq 2^{i_h} \leq 2^{d_h}$，且$P$中的任意两个单项式不会产生$\partial_JP$中的相同单项式。

普通导数会给出因子$j_1!\cdots j_m!$，而形式为$c^{d_1+\dots+d_m}$的界无法容纳这些因子。

## 指数

::: definition def:drot-index (多变量中的索引)
设$d = (d_1, \dots, d_m)$，其中$d_h > 0$为实数，并设$\beta \in K^m$。多项式$P \neq 0$在$K[x_1, \dots, x_m]$中关于权重$1/d_1, \dots, 1/d_m$在$\beta$处的*指数*是
$$ i_{(d;\beta)}(P) = \min\Bigl\{\frac{j_1}{d_1} + \dots + \frac{j_m}{d_m} : \partial_JP(\beta) \neq 0\Bigr\} . $$ {#eq:drot-index}
多项式$0$的索引是$\infty$。当$d$和$\beta$固定时，记作$\operatorname{ind}P$。
:::

当$m = 2$时，这就是@def:dsie-index的索引。称$j_1/d_1 + \dots + j_m/d_m$为指数$J$的权重。因此索引是非零泰勒系数的最小权重，并且它等于$0$当且仅当$P(\beta) \neq 0$。索引大说明在$\beta$附近$P$很小：若对所有满足$0 < \delta < 1$的$h$都有$\lvert x_h - \beta_h\rvert \leq \delta^{1/d_h}$，则@eq:drot-taylor中权重为$w$的项至多为$\lvert\partial_JP(\beta)\rvert\,\delta^w$。

::: example ex:drot-index-box (盒子中的平面)
设 $m = 3$，$d = (6, 4, 3)$ 和 $\beta = (0, 0, 0)$。一个次数不超过 $6$、$4$ 和 $3$ 的多项式有 $7 \cdot 5 \cdot 4 = 140$ 个系数，对应于盒子中的每个点 $J$。对于 $\operatorname{ind}P \geq t$，系数中满足 $\frac{j_1}6 + \frac{j_2}4 + \frac{j_3}3 < t$ 的必须为零。对于 $t = 1$，这些是位于过 $(6, 0, 0)$、$(0, 4, 0)$ 和 $(0, 0, 3)$ 的平面之下的 $27$ 个点。对于 $t = \frac32$，即中间部分，它们是 $66$ 个点：$66$ 位于该平面之上，$8$ 位于该平面上。
:::

@fig:drot-index展示了盒子和平面用于$t = 1$的情况。第8.3节说明，对于大的$m$，略低于中间位置的平面仅截取一小部分。

::: figure fig:drot-index {fig=t8-drot-index width=0.8}
这些是长方体$0 \leq j_1 \leq 6$、$0 \leq j_2 \leq 4$、$0 \leq j_3 \leq 3$和平面$\frac{j_1}6 + \frac{j_2}4 + \frac{j_3}3 = 1$的$140$个点。平面下方的$27$个点是空心的。
:::

## 规则

::: proposition prop:drot-index-rules (指数的规则) {lean="none: Mathlib does not have this index"}
固定$d$和$\beta$，设$P, Q \in K[x_1, \dots, x_m]$。我们约定$t + \infty = \infty$。

1. $\operatorname{ind}(P + Q) \geq \min(\operatorname{ind}P, \operatorname{ind}Q)$.
2. $\operatorname{ind}(PQ) = \operatorname{ind}P + \operatorname{ind}Q$.
3. $\operatorname{ind}(\partial_JP) \geq \operatorname{ind}P - \frac{j_1}{d_1} - \dots - \frac{j_m}{d_m}$.
4. 如果对每个$h$，$P \neq 0$在$x_h$中次数最多为$d_h$，则$\operatorname{ind}P \leq m$。
:::

::: proof
规则1到3是@prop:dsie-index-rules对于$m = 2$的，其证明对每个$m$成立，只需作一处修改。在规则2中，我们从最小权重的指数中选取字典序最小的一个。这个顺序是全序的，且$e' \geq e_1$与$e'' \geq e_2$结合$e' + e'' = e_1 + e_2$得到$e' = e_1$与$e'' = e_2$。因此，$PQ$在$e_1 + e_2$处的系数仍是一个非零系数的单个乘积，如前所述。

对规则4，我们可以取$\beta = 0$，因为$P(x + \beta)$有相同的次数。设$J$是$P$的单项式在字典序下最大的指数。若对$P$的单项式$x^I$有$\partial_Jx^I \neq 0$，则每个坐标上都有$I \geq J$，因此在字典序下$I \geq J$，且$I = J$。所以$\partial_JP$是$x^J$的非零常数项系数。它的权重至多为$\frac{d_1}{d_1} + \dots + \frac{d_m}{d_m} = m$。
:::

::: pitfall pit:drot-index-point (索引依赖于点以及权重)
多项式$(x - 1)^2(y - 1)$在$(1, 1)$处对$d = (2, 1)$的指数为$2$，在$d = (1, 1)$处的指数为$3$，在$d = (3, 3)$处的指数为$1$（@exr:drot-index-example）。在$(1, 2)$处，其指数为$\frac2{d_1}$。
:::

::: check chk:drot-index
1. 求$x_1x_2x_3 - 1$在$(1, 1, 1)$中于$d = (1, 1, 1)$的索引。
2. $P$在$x_h$中次数最多为$d_h$。若$\operatorname{ind}P \geq \frac m2$且$J = (1, 0, \dots, 0)$，则$\partial_JP$的索引至少为多少？
3. 证明$\operatorname{ind}P = m$在$P \neq 0$的次数不超过$d_h$的情况下，在$x_h$中是可能的。
:::
