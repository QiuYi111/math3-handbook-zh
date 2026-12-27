---
title: 韦伊特征公式
---

Verma 模的特征在第11章中已知。我们把$\operatorname{ch} L(\lambda)$写成这类特征的组合。于是 Casimir 元以及$W$下的对称性决定了系数。

## 含无穷多项的特征

Verma 模有无穷多个权重，所以它的特征不在$\mathbb{Z}[\Lambda]$中。我们需要一个更大的环。

设$\mathcal{E}$为满足以下条件的形式和$f = \sum_{\mu \in H^*} f_\mu e^\mu$，其中$f_\mu \in \mathbb{Z}$。存在有限多个$\nu_1, \dots, \nu_r \in H^*$，使得每一个$\mu$，当$f_\mu \neq 0$时，都满足$\mu \leq \nu_i$对某个$i$。我们对这样的和进行逐项相加，并将其乘以
$$ fg = \sum_{\sigma} \Bigl(\sum_{\mu + \nu = \sigma} f_\mu g_\nu\Bigr)e^\sigma . $$

乘积是有定义的，因为内层和是有限的。假设$\mu \leq \nu_i$和$\nu \leq \nu'_j$，其中$\mu + \nu = \sigma$。那么$\nu_i - \mu$和$\nu'_j - \nu$是$Q^+$中的元素，其和为$\nu_i + \nu'_j - \sigma$。$Q^+$中的一个元素能以有限种方式写成$Q^+$中两个元素的和。又$\sigma \leq \nu_i + \nu'_j$，所以$fg \in \mathcal{E}$。因此$\mathcal{E}$是交换环，且$\mathbb{Z}[\Lambda]$是它的子环。群$W$作用在$\mathbb{Z}[\Lambda]$上，但不作用在$\mathcal{E}$上，因为$w$能把有上界的和变成无上界的和。

设$V$是最高权重为$\lambda \in H^*$的最高权重模。它的权重空间有限维，且其权重为$\leq \lambda$（@thm:hwm-structure）。所以$\operatorname{ch} V = \sum_\mu (\dim V_\mu)e^\mu$属于$\mathcal{E}$，并且对$V$的子模和商模也按同样方式定义$\operatorname{ch}$。子模$U$满足规则$\operatorname{ch} V = \operatorname{ch} U + \operatorname{ch}(V/U)$，证明与@prop:wchf-character-ring相同。

::: lemma lem:wchf-verma-character (Verma 模的特征) {lean="none: Mathlib has no Verma modules and no formal characters of modules of infinite dimension"}
在$\mathcal{E}$中，Weyl 分母可逆，且对每个$\lambda \in H^*$
$$ \operatorname{ch} M(\lambda) = e^\lambda\prod_{\alpha \in \Phi^+} (1 - e^{-\alpha})^{-1}, \qquad D \cdot \operatorname{ch} M(\lambda) = e^{\lambda + \rho} . $$
:::

::: proof
对$\alpha \in \Phi^+$，几何级数$\sum_{a \geq 0} e^{-a\alpha}$属于$\mathcal{E}$，它与$1 - e^{-\alpha}$的乘积为$1$。所以$1 - e^{-\alpha}$可逆。这些逆对所有$\alpha \in \Phi^+$的乘积，是对所有非负整数族$(a_\alpha)$（即$\geq 0$）求$e^{-\sum a_\alpha\alpha}$的和。由@def:hwm-partition-function，这等于
$$ \prod_{\alpha \in \Phi^+} (1 - e^{-\alpha})^{-1} = \sum_{\gamma \in Q^+} p(\gamma)\, e^{-\gamma} . $$ {#eq:wchf-partition}
由@cor:hwm-verma-dims，得$\operatorname{ch} M(\lambda) = \sum_\gamma p(\gamma)e^{\lambda - \gamma}$。这是第一个方程。将其乘以$D = e^\rho\prod (1 - e^{-\alpha})$，得到第二个方程。
:::

## Verma 特征的组合

设$\lambda \in \Lambda^+$。哪些特征$\operatorname{ch} M(\mu)$可以出现在$\operatorname{ch} L(\lambda)$中？令
$$ S = \{\mu \in H^* : \mu \leq \lambda \text{ and } \lvert\mu + \rho\rvert = \lvert\lambda + \rho\rvert\} . $$
这些$\mu$在$\lambda - Q^+ \subseteq \Lambda \subseteq E$中，而$\mu + \rho$位于$E$的球面上。格点在球面上只有有限多个，所以$S$有限。由@prop:wchf-casimir-value，当最高权重属于$S$时，Casimir 元$c$在最高权重模上作用为同一个数。

::: lemma lem:wchf-verma-expansion (Verma 特征（Verma characters）的展开) {lean="none: needs Verma modules and composition series, which Mathlib does not have for Lie modules"}
设$\lambda \in \Lambda^+$，其中$S$为有限集合。存在整数$a_\mu$，对$\mu \in S$，满足$a_\lambda = 1$。
$$ \operatorname{ch} L(\lambda) = \sum_{\mu \in S} a_\mu \operatorname{ch} M(\mu) . $$
:::

::: proof
计划是将每个$\operatorname{ch} M(\mu)$写成特征$\operatorname{ch} L(\nu)$的和，其中$\nu \in S$，然后对一个三角矩阵求逆。

*从$M$到$L$。* 设$V$是最高权为$\mu \in S$的最高权模。我们证明$\operatorname{ch} V$是特征$\operatorname{ch} L(\nu)$的和，其中$\nu \in S$且$\nu \leq \mu$。对$d(V) = \sum_{\nu \in S} \dim V_\nu$使用归纳法，它是有限的且$\geq 1$。如果$V$不可约，则$V \cong L(\mu)$。否则，令$V'$为$V$的极大子模。它的所有权重都$\leq \mu$，且$\mu - Q^+$中高于给定元素的元素只有有限多个。因此$V'$有极大权重$\nu$。非零的$u \in V'_\nu$被$\mathfrak{n}^+$消去，所以它是最高权向量。

元素$c$作用在$V$上为$\lvert\mu + \rho\rvert^2 - \lvert\rho\rvert^2$，作用在$u$上为$\lvert\nu + \rho\rvert^2 - \lvert\rho\rvert^2$。这两个数相等，且$\nu \leq \mu \leq \lambda$。所以$\nu \in S$。令$U = U(\mathfrak{g})u$。则$U$和$V/U$是$S$中的最高权模，最高权分别为$\nu$和$\mu$。所以$d(U) \geq 1$和$d(V/U) \geq 1$，且$d(U) + d(V/U) = d(V)$。由归纳法，这两个特征都是所声称形式的和，$\operatorname{ch} V$也是如此。

从$L$到$M$。将此方法应用于$V = M(\mu)$。权重$\mu$在$M(\mu)$中具有重数$1$，所以$\operatorname{ch} L(\mu)$恰好出现一次。因此对于$\mu \in S$
$$ \operatorname{ch} M(\mu) = \operatorname{ch} L(\mu) + \sum_{\nu \in S,\; \nu < \mu} b_{\mu\nu} \operatorname{ch} L(\nu) $$
其中整数$b_{\mu\nu} \geq 0$。将$S$的元素按权重从小到大编号。则这些方程对应一个整数元素的三角矩阵，对角线上为$1$。其逆矩阵具有同样的性质。逆矩阵中$\lambda$这一行给出结论。
:::

## 公式

::: theorem thm:wchf-character-formula (韦伊（Weyl）特征公式) {lean="none: Mathlib has no Weyl character formula in v4.36.0"}
设 $\lambda \in \Lambda^+$。则
$$ \operatorname{ch} L(\lambda) = \frac{\displaystyle\sum_{w \in W} \varepsilon(w)\, e^{w(\lambda + \rho)}}{\displaystyle\sum_{w \in W} \varepsilon(w)\, e^{w\rho}} . $$ {#eq:wchf-character-formula}
:::

这就是**韦伊特征公式**。它意味着$A_\rho \cdot \operatorname{ch} L(\lambda) = A_{\lambda + \rho}$在$\mathbb{Z}[\Lambda]$中。这个环是整域，且$A_\rho \neq 0$，因此该方程决定了$\operatorname{ch} L(\lambda)$。

::: proof
计划是计算$D \cdot \operatorname{ch} L(\lambda)$在$\mathcal{E}$中。卡西米尔元素限制了可能出现的权重，而关于$W$的对称性把问题归约到支配权重（dominant weights）。其中只剩下一个。

*权重很少。* 由@lem:wchf-verma-expansion和@lem:wchf-verma-character可知，
$$ D \cdot \operatorname{ch} L(\lambda) = \sum_{\mu \in S} a_\mu\, D \cdot \operatorname{ch} M(\mu) = \sum_{\mu \in S} a_\mu e^{\mu + \rho}, \qquad a_\lambda = 1 . $$ {#eq:wchf-surviving}
这里的每一个$\mu$都满足$\mu \leq \lambda$和$\lvert\mu + \rho\rvert = \lvert\lambda + \rho\rvert$。

*对称性。* 左边是两个$\mathbb{Z}[\Lambda]$中元素的乘积，且$W$在那里起作用。由@prop:wchf-denominator的证明可知$w(D) = \varepsilon(w)D$，又有$w(\operatorname{ch} L(\lambda)) = \operatorname{ch} L(\lambda)$。所以这个乘积是交错的。由@lem:wchf-alternating可知，它是那些使$\mu + \rho$严格支配的$\mu \in S$对应的$a_\mu A_{\mu + \rho}$之和。

*一个支配权重。* 设$\mu \in S$，且$\mu + \rho$严格支配。则$\mu \in \Lambda^+$，且$\lambda - \mu = \sum k_i\alpha_i$，其中$k_i \geq 0$。所以
$$ 0 = \lvert\lambda + \rho\rvert^2 - \lvert\mu + \rho\rvert^2 = (\lambda + \mu + 2\rho, \lambda - \mu) = \sum_{i=1}^{\ell} k_i\,(\lambda + \mu + 2\rho, \alpha_i) . $$
每个$(\lambda + \mu + 2\rho, \alpha_i)$都是正的，因为$\lambda$和$\mu$都是支配的，且$(\rho, \alpha_i) > 0$。所以所有$k_i$都$0$，从而$\mu = \lambda$。因此$D \cdot \operatorname{ch} L(\lambda) = a_\lambda A_{\lambda + \rho} = A_{\lambda + \rho}$。由@prop:wchf-denominator可知$D = A_\rho$。
:::

关于中心$Z(\mathfrak{g})$的证明仅使用了卡西米尔元素，而未使用@thm:wchf-harish-chandra。@exr:wchf-laplacian给出了一个不依赖于弗玛模的第二种证明。

由@eq:wchf-surviving，我们也知道所有$a_\mu$。$S$中满足$a_\mu \neq 0$的元素是$w(\lambda + \rho) - \rho$，且$a_\mu = \varepsilon(w)$，所以
$$ \operatorname{ch} L(\lambda) = \sum_{w \in W} \varepsilon(w) \operatorname{ch} M(w(\lambda + \rho) - \rho) . $$ {#eq:wchf-verma-sum}
对于$\mathfrak{sl}_2$这是$\operatorname{ch} V(m) = \operatorname{ch} M(m) - \operatorname{ch} M(-m - 2)$。

## 例

::: example ex:wchf-lambda-rho (模$L(\rho)$)
设 $\lambda = \rho$。分子是 $A_{2\rho}$。环同态 $\mathbb{Z}[\tfrac12\Lambda] \to \mathbb{Z}[\Lambda]$ 满足 $e^\mu \mapsto e^{2\mu}$，将 $A_\rho$ 映射为 $A_{2\rho}$。因此由分母恒等式 $A_{2\rho} = \prod (e^\alpha - e^{-\alpha})$。每个因子都是 $(e^{\alpha/2} - e^{-\alpha/2})(e^{\alpha/2} + e^{-\alpha/2})$，且
$$ \operatorname{ch} L(\rho) = \prod_{\alpha \in \Phi^+} (e^{\alpha/2} + e^{-\alpha/2}) = e^\rho\prod_{\alpha \in \Phi^+} (1 + e^{-\alpha}) . $$ {#eq:wchf-rho-module}
所以$\dim L(\rho) = 2^N$，其中$N = \lvert\Phi^+\rvert$。对于$\mathfrak{sl}_3$，$L(\rho) = L(1, 1)$是维数为$2^3 = 8$的伴随模。它在$0$处的重数等于把$\rho = \alpha_1 + \alpha_2$写成不同正根之和的方法数，即$2$。@fig:wchf-alternating-sum显示了分子。对于$B_2$和$G_2$，维数分别是$16$和$64$。
:::

::: figure fig:wchf-alternating-sum {fig=a9-wchf-alternating-sum width=0.72}
模$L(1, 1)$在$\mathfrak{sl}_3$中分子的六个项。它们位于点$w(\lambda + \rho)$，这些点是二倍根，符号为$\varepsilon(w)$。符号沿六边形交替变化。小点是$L(1, 1)$的权重。
:::

在秩为二时，程序包`examples/A9/characters`通过除法计算@eq:wchf-character-formula中的商。它取分子中按$(\mu, \rho)$最大的项，除以分母中最大的项$e^\rho$。然后做减法并重复。对于$A_2$、$B_2$和$G_2$，以及所有满足$a, b \leq 3$的$\lambda = (a, b)$，结果与弗罗伊登塔尔（Freudenthal）公式一致。

::: check chk:wchf-character-formula
1. 为什么$D^{-1}$不是$\mathbb{Z}[\Lambda]$的元素？
2. 该定理对$\lambda = 0$说了什么？
3. 对于$\mathfrak{sl}_3$和$\lambda = 0$列出集合$S$。
:::
