---
title: 最高权重向量
---

在$\mathfrak{sl}_2$中，元素$e$提升权重，而$f$降低权重。基$\Delta$也以同样的方式分解每个半单代数。

## 代数的三个部分

关于正根有两个事实。由@def:rsys-base可知，每个根都是简单根的整数线性组合，且这些系数全部是$\geq 0$或全部是$\leq 0$。因此，每一个正根都可以表示为简单根的和，允许重复。如果$\alpha, \beta \in \Phi^+$和$\alpha + \beta$是一个根，则其系数是$\geq 0$，且该根是正的。

::: definition def:hwm-borel (博雷尔子代数)
设$\Phi^+$是$\Delta$的正根集合。令
$$ \mathfrak{n}^+ = \bigoplus_{\alpha \in \Phi^+} L_\alpha, \qquad \mathfrak{n}^- = \bigoplus_{\alpha \in \Phi^+} L_{-\alpha}, \qquad \mathfrak{b} = H \oplus \mathfrak{n}^+ . $$
空间$\mathfrak{b}$是$\mathfrak{g}$的博雷尔子代数，对应于$H$和$\Delta$。
:::

::: lean def:hwm-borel
:::

每一个根都是正的或负的，因此根空间分解@eq:rtsp-decomposition变为
$$ \mathfrak{g} = \mathfrak{n}^- \oplus H \oplus \mathfrak{n}^+ = \mathfrak{n}^- \oplus \mathfrak{b} . $$ {#eq:hwm-triangular}

::: lemma lem:hwm-triangular (这些部分是子代数) {lean="none: needs the triangular decomposition of a semisimple Lie algebra, which Mathlib does not have"}
空间$\mathfrak{n}^+$、$\mathfrak{n}^-$和$\mathfrak{b}$都是$\mathfrak{g}$的子代数，并且$[\mathfrak{b}, \mathfrak{b}] \subseteq \mathfrak{n}^+$。
:::

::: proof
设$\alpha, \beta \in \Phi^+$。则$\alpha + \beta \neq 0$，因为它的系数是$\geq 0$且不全为$0$。由@prop:rtsp-decomposition可知，$[L_\alpha, L_\beta]$是$0$，或者属于$L_{\alpha + \beta}$，其中$\alpha + \beta$也是一个根。这个根为正，所以$[\mathfrak{n}^+, \mathfrak{n}^+] \subseteq \mathfrak{n}^+$。把符号反过来，同样的论证对$\mathfrak{n}^-$成立。另外，$[H, H] = 0$，并且$[H, L_\alpha] \subseteq L_\alpha$。因此，$[\mathfrak{b}, \mathfrak{b}] \subseteq \mathfrak{n}^+ \subseteq \mathfrak{b}$。
:::

在$\mathfrak{sl}_n$中，代数$\mathfrak{n}^+$由严格上三角矩阵构成，$\mathfrak{n}^-$由严格下三角矩阵构成，$\mathfrak{b}$由迹为$0$的上三角矩阵构成。

## 任意维数模块中的权重

在无限维的模中，$H$不一定有特征向量。

::: lemma lem:hwm-weights (权空间与子模) {lean="none: needs weight spaces of modules of infinite dimension in the book form; Mathlib does not state it"}
设$V$是任意维数的$\mathfrak{g}$-模。

1. $L_\alpha V_\mu \subseteq V_{\mu + \alpha}$对于$\alpha \in \Phi$和$\mu \in H^*$。
2. $V$的权重空间之和是直和。
3. 若$V$是其权空间的直和，则每个子模$W$都是各空间$W \cap V_\mu$的直和。
:::

::: proof
1. 对于$x \in L_\alpha$、$v \in V_\mu$和$h \in H$，我们有$hxv = [h, x]v + xhv = (\alpha(h) + \mu(h))xv$。

2 和 3。设 $W$ 是一个子模，且 $w = v_1 + \dots + v_r \in W$，其中 $v_i \in V_{\mu_i}$ 和 $\mu_1, \dots, \mu_r$ 不同。我们证明每个 $v_i$ 都在 $W$ 中。这给出了命题 3。对于 $W = 0$，它说明 $v_1 + \dots + v_r = 0$ 对所有 $i$ 蕴含 $v_i = 0$，即命题 2。

每个差值 $\mu_i - \mu_j$ 与 $i \neq j$ 在 $H$ 小于的 $H$ 的子空间上等于 $0$。一个复向量空间不是这样一些子空间的有限并。因此存在 $h \in H$，其数值 $c_i = \mu_i(h)$ 不同。取多项式
$$ P_i(t) = \prod_{j \neq i} \frac{t - c_j}{c_i - c_j} . $$
它在$1$处为$c_i$，在另一$c_j$处为$0$。算子$P_i(h)$将$v_j$乘以$P_i(c_j)$。因此$P_i(h)w = v_i$。这个向量在$W$中，因为$W$是子模。
:::

## 杀灭正根空间的向量

::: definition def:hwm-maximal-vector (最高权重向量)
设 $V$为一个 $\mathfrak{g}$-模，且 $\lambda \in H^*$。在 $V$中，权重为 $\lambda$的**最高权向量**是某个非零向量 $v \in V_\lambda$，满足对所有 $x \in \mathfrak{n}^+$都有 $xv = 0$。它也称为极大向量。
:::

::: lean def:hwm-maximal-vector
:::

对于$\mathfrak{sl}_2$，在$\Delta = \{\alpha\}$和$\mathfrak{n}^+ = \mathbb{C}e$的情形下，这些就是@def:sltw-primitive的本原向量。

::: definition def:hwm-highest-weight-module (最高权重模)
一个$\mathfrak{g}$-模$V$是一个**最高权模**，其最高权为$\lambda$，条件使它包含权为$\lambda$的最高权向量$v$且$V = U(\mathfrak{g})v$。
:::

::: lean def:hwm-highest-weight-module
:::

由@exr:pbw-modules可知，$U(\mathfrak{g})v$是包含$v$的最小子模。因此，$v$生成$V$。

::: pitfall pit:hwm-generates (其中一个向量未必能生成)
一个最高权向量生成一个子模，该子模可能小于整个模。在$\mathbb{C}^3 \otimes \mathbb{C}^3$中，向量$e_1 \otimes e_1$和$e_1 \otimes e_2 - e_2 \otimes e_1$都是最高权向量，其权分别为$2\varepsilon_1$和$\varepsilon_1 + \varepsilon_2$。前者生成对称张量的子模，后者生成反对称张量的子模。
:::

## 最高权重模的结构

设$Q^+$是由所有和$\gamma = k_1\alpha_1 + \dots + k_\ell\alpha_\ell$组成的集合，其中$k_i \geq 0$为整数。对$\lambda, \mu \in H^*$，记
$$ \mu \leq \lambda \quad \text{if} \quad \lambda - \mu \in Q^+ . $$ {#eq:hwm-order}
基本根线性无关。所以如果$\gamma$和$-\gamma$都属于$Q^+$，则有$\gamma = 0$，且@eq:hwm-order是$H^*$上的偏序关系。在$\mathbb{C}$上线性无关，是因为$\Delta$有$\ell = \dim H$个元素，并且张成$H^*$（@thm:rtsp-euclidean，@thm:rsys-from-lie）。

正根编号 $\beta_1, \dots, \beta_N$。选取非零向量 $x_j \in L_{\beta_j}$ 和 $y_j \in L_{-\beta_j}$。根空间是直线（@thm:rtsp-dim-one），因此 $y_j$ 是 $\mathfrak{n}^-$ 的一组基，$x_j$ 是 $\mathfrak{n}^+$ 的一组基。

::: theorem thm:hwm-structure (最高权重模) {lean="none: needs the enveloping algebra and the PBW theorem, which Mathlib does not have"}
设$V$是最高权重为$\lambda$的最高权重模，由最高权重向量$v$生成。

1. 向量$y_1^{a_1} \cdots y_N^{a_N}v$与整数$a_j \geq 0$张成$V$。所以$V = U(\mathfrak{n}^-)v$。
2. $V$是其权重空间的直和。这些权重空间维数有限，且$V$的每一个权重$\mu$满足$\mu \leq \lambda$。
3. $V_\lambda = \mathbb{C}v$.
4. $V$恰好有一个极大子模 $V'$，且 $V'$包含 $V$中的每一个子模，除了 $V$。因此 $V/V'$是 $V$的唯一不可约商模。
:::

::: proof
计划是先排 PBW 基，把$\mathfrak{n}^-$放在前面，再统计每个权重的单项式。子模随后按权重空间分解。

1. 设$h_1, \dots, h_\ell$为$H$的一个基。由@eq:hwm-triangular和@thm:pbw-theorem可知，这些乘积
$$ y_1^{a_1} \cdots y_N^{a_N}\, h_1^{b_1} \cdots h_\ell^{b_\ell}\, x_1^{c_1} \cdots x_N^{c_N} $$ {#eq:hwm-pbw-order}
是$U(\mathfrak{g})$的一组基。取其中一个作用于$v$。若存在某些$c_j > 0$，则结果为$0$。若所有$c_j$都是$0$，则因子$h_i$会把$v$乘以数值。因此$U(\mathfrak{g})v$由向量$y_1^{a_1} \cdots y_N^{a_N}v$张成。

2. 由@lem:hwm-weights可知，向量$y_1^{a_1} \cdots y_N^{a_N}v$属于$V_{\lambda - \gamma}$，其中
$$ \gamma = a_1\beta_1 + \dots + a_N\beta_N \in Q^+ . $$ {#eq:hwm-gamma}
所以$V$是满足$\gamma \in Q^+$的空间$V_{\lambda - \gamma}$的直和。所有权重空间的直和是直和，因此$V$没有其他权重，且$V_{\lambda - \gamma}$由满足@eq:hwm-gamma的单项式张成。$\gamma$的系数之和至少为$a_1 + \dots + a_N$。因此这样的单项式只有有限个，且$\dim V_{\lambda - \gamma}$是有限的。

3. 对于$\gamma = 0$，所有$a_j$都是$0$，且这个单项式就是$v$本身。

4. 设$W \neq V$为一个子模。由@lem:hwm-weights知，它等于空间$W \cap V_\mu$的直和。若$W \cap V_\lambda \neq 0$，则由第3条可知$v \in W$，且$W = V$。所以
$$ W \subseteq \bigoplus_{\mu \neq \lambda} V_\mu . $$
设$V'$为所有满足$W \neq V$的子模的和。它属于同一个直和，因此$v \notin V'$且$V' \neq V$。所以$V'$是唯一的极大子模，且$V/V'$是唯一的不可约商模。
:::

由陈述2和3可知，$V$的最高权重是按顺序@eq:hwm-order的最大权重。因此$V$决定$\lambda$，也决定$v$，只差一个因子。

在有限维情况下，韦伊定理给出更多内容。

::: corollary cor:hwm-irreducible (有限维) {lean="none: needs the structure theorem for highest weight modules, which Mathlib does not have"}
有限维最高权模是不可约的。
:::

::: proof
设$V'$是$V$的极大子模。由@thm:ssla-weyl知，存在子模$W$，使得$V = V' \oplus W$成立。由于$V' \neq V$，故有$W \neq 0$，因此$W$不包含于$V'$。由@thm:hwm-structure得$W = V$。所以$V' = 0$。
:::

::: example ex:hwm-sym2 (对称平方)
在$S^2\mathbb{C}^3$中，向量$e_1^2$是权重为$2\varepsilon_1$的最高权向量。它生成该模：
$$ E_{21}e_1^2 = 2e_1e_2, \quad E_{31}e_1^2 = 2e_1e_3, \quad E_{21}^2e_1^2 = 2e_2^2, \quad E_{21}E_{31}e_1^2 = 2e_2e_3, \quad E_{31}^2e_1^2 = 2e_3^2 . $$
由@cor:hwm-irreducible可知，$S^2\mathbb{C}^3$不可约。当$\lambda = 2\varepsilon_1$时，六个权重为$(a, b) = (0, 0), (1, 0), (1, 1), (2, 0), (2, 1), (2, 2)$时的$\lambda - a\alpha_1 - b\alpha_2$。
:::

::: check chk:hwm-highest
1. 设$V$是$\mathfrak{sl}_n$的伴随模，其中$n \geq 2$。求一个最高权向量，并用基本根表示它的权。
2. 设$V$和$V'$为具有不同最高权重的最高权模。$V \oplus V'$可以是最高权模吗？
:::
