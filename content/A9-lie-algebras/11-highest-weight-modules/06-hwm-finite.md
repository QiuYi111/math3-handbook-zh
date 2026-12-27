---
title: 有限维模
---

每个 @thm:hwm-classification 对应每个 $\lambda \in H^*$ 给出一个最高权为 $\lambda$ 的不可约模 $L(\lambda)$。其维数何时是有限的？对于 $1 \leq i \leq \ell$，令 $e_i, h_i, f_i$ 为来自 @eq:rtsp-triple 的简单根 $\alpha_i$ 的三倍，令 $S_i$ 为其张成空间。

::: lemma lem:hwm-generators (由单根生成生成元) {lean="none: needs the triangular decomposition, which Mathlib does not have"}
李代数$\mathfrak{n}^+$由$e_1, \dots, e_\ell$生成，且$\mathfrak{n}^-$由$f_1, \dots, f_\ell$生成。
:::

::: proof
设$\beta$为正根。由@prop:rsys-add-simple可知，可写出$\beta = \alpha_{i_1} + \dots + \alpha_{i_k}$，使得每一个部分和都是根。若$\gamma$和$\gamma + \alpha_i$是根，则$[L_{\alpha_i}, L_\gamma] = L_{\gamma + \alpha_i}$（@prop:rtsp-string）。因此$L_\beta$由$[e_{i_k}, [\dots, [e_{i_2}, e_{i_1}] \dots]]$张成。对$-\beta$作同样的论证，可得关于$\mathfrak{n}^-$的结论。
:::

所以，当且仅当对所有$i$有$e_iv = 0$时，权重向量$v \neq 0$才是最高权重向量。

## 最高权重是主导的

::: proposition prop:hwm-finite-dominant (必要条件) {lean="none: needs the modules of sl2 of finite dimension, which Mathlib does not classify"}
设$V$是有限维不可约$\mathfrak{g}$-模。则恰有一个$\lambda \in H^*$使$V \cong L(\lambda)$成立，且$\lambda$是支配权。
:::

::: proof
由 @prop:rtsp-weight-decomposition，$V$ 是其权重空间的和，且具有有限个权重。设 $\lambda$ 为在顺序 @eq:hwm-order 中的最大者，且设 $0 \neq v \in V_\lambda$。对于 $\beta \in \Phi^+$，空间 $L_\beta v$ 位于 $V_{\lambda + \beta} = 0$ 中。因此 $v$ 是一个最高权重向量，且生成 $V$，因为 $V$ 是不可约的。由 @thm:hwm-classification、$V \cong L(\lambda)$ 和 $\lambda$ 可知其唯一性。

对每个$i$，向量$v$是$S_i \cong \mathfrak{sl}_2$的权为$\lambda(h_i)$的本原向量。由于$\dim V$有限，@thm:sltw-classification说明$\lambda(h_i)$是整数且$\geq 0$。因此由@prop:hwm-lattice-basis得$\lambda \in \Lambda^+$。
:::

## 每一个主导权都会出现

::: theorem thm:hwm-dominant-finite (有限维) {lean="none: needs Verma modules and the Weyl group action on weights, which Mathlib does not have"}
设 $\lambda \in H^*$。模 $L(\lambda)$ 是有限维的，当且仅当 $\lambda$ 是支配权。此时，$W$ 置换 $L(\lambda)$ 的权，并保持重数不变。
:::

::: proof
一个方向是@prop:hwm-finite-dominant，此时最后一句话是@prop:hwm-weights-integral的一部分。对于另一个方向，我们证明$e_i$和$f_i$的幂会消灭每个向量。然后$W$置换权，而可能的权只有有限多个。

设$\lambda$为支配权，$m_i = \lambda(h_i)$，$V = L(\lambda)$，最高权向量为$v$。

*$f_i$的幂消灭$v$。* 设$w = f_i^{m_i + 1}v$。由@lem:hwm-simple-step，$w$是$0$或权为$\lambda - (m_i + 1)\alpha_i$的最高权向量。在第二种情况下，由@thm:hwm-structure，子模$U(\mathfrak{g})w$的所有权都满足$\leq \lambda - (m_i + 1)\alpha_i$。于是$\lambda$不在其中，该子模既不是$0$也不是$V$。这与$V$的不可约性矛盾。故$w = 0$。

*$e_i$和$f_i$的幂消灭每个向量。* 设$V'$为满足：对某个$n$有$f_i^nu = 0$的$u \in V$组成的集合。这是包含$v$的子空间。对$x \in \mathfrak{g}$和$u \in V$，对$n$作归纳可得
$$ f_i^n x u = \sum_{j=0}^{n} \binom{n}{j} (\operatorname{ad} f_i)^j(x) \, f_i^{n-j} u . $$ {#eq:hwm-leibniz}
映射$\operatorname{ad} f_i$在$\mathfrak{g}$上幂零，因为它把权降低$\alpha_i$。所以若$u \in V'$，则当$n$足够大时，所有项都是$0$，且$xu \in V'$。因此$V'$是子模，且$V' = V$。对$e_i$，令$u \in V_\mu$。向量$e_i^nu$的权为$\mu + n\alpha_i$，当$n$足够大时它不是$\leq \lambda$。于是$e_i^nu = 0$。

*$W$置换权。* 设$\mu$是$V$的一个权，且$u \in V_\mu$。由于$\mu \in \lambda - Q^+ \subseteq \Lambda$，$\mu(h_i)$是整数。由$S_i$的 PBW 定理，模$U(S_i)u$由向量$f_i^ae_i^cu$张成。其中只有有限多个不是$0$，所以它的维数有限。由@thm:hwm-structure，空间$V_\mu$和$V_{s_i\mu}$的维数有限。设$U$为模$U(S_i)u$的和，其中$u$取遍$V_\mu$的一组基和$V_{s_i\mu}$的一组基。这个$S_i$-模维数有限，且作为$H$的模，它的权属于$\mu + \mathbb{Z}\alpha_i$。如同@prop:hwm-weights-integral的证明中那样，对$S_i$的权$\mu(h_i)$和$-\mu(h_i)$，$V_\mu$和$V_{s_i\mu}$是它的权空间。由@prop:sltw-symmetric，它们的维数相同。$s_i$生成$W$，所以对一切$w \in W$都有$\dim V_{w\mu} = \dim V_\mu$。

*权只有有限多个。* $V$的所有权都属于$\lambda - Q^+ \subseteq \Lambda \subseteq E$。每个权都$W$-共轭于$V$的一个支配权$\mu$。现在$\lambda + \mu$属于$\overline{C}$，而$\lambda - \mu$是单根之和，所以
$$ (\lambda, \lambda) - (\mu, \mu) = (\lambda + \mu, \lambda - \mu) \geq 0 . $$ {#eq:hwm-norm}
所以 $\mu$位于一个半径为 $E$的球内。由于 $\Lambda$由 $E$的一个基生成，该球中仅包含其有限多个点。群 $W$是有限的（@prop:wgrp-finite），因此 $V$仅有有限多个权重。每个权重空间维数有限，故 $V$的维数也有限。
:::

::: corollary cor:hwm-finite-classification (最高权重定理) {lean="none: Mathlib has no theorem of the highest weight"}
映射$\lambda \mapsto L(\lambda)$是从支配权集合$\Lambda^+$到有限维不可约$\mathfrak{g}$-模的同构类集合的双射。每个有限维$\mathfrak{g}$-模都是模$L(\lambda)$的直和，其中$\lambda \in \Lambda^+$。
:::

::: proof
将@prop:hwm-finite-dominant与@thm:hwm-dominant-finite结合。第二句话由Weyl定理（@thm:ssla-weyl）得出。
:::

## 权重集合

哪些权$\leq \lambda$属于$L(\lambda)$？只需找出其中的支配权。

::: proposition prop:hwm-weight-set (有限维模的权重) {lean="none: needs the theorem of the highest weight, which Mathlib does not have"}
设 $\lambda \in \Lambda^+$。$L(\lambda)$的主权重是 $\mu \in \Lambda^+$中满足 $\mu \leq \lambda$的那些。所有权重的集合是它们轨道的并集。
:::

::: proof
$L(\lambda)$的权是$\leq \lambda$，并且$W$置换这些权。所以我们要证明，每个满足$\mu \leq \lambda$的$\mu \in \Lambda^+$都是权。在$L(\lambda)$的满足$\nu \geq \mu$的权$\nu$中（例如$\nu = \lambda$），选取一个使$\nu - \mu = \sum k_i\alpha_i$的$\sum k_i$最小的。假设$\gamma = \nu - \mu \neq 0$。那么$(\gamma, \gamma) = \sum k_i(\gamma, \alpha_i) > 0$，所以存在$j$，满足$k_j > 0$且$(\gamma, \alpha_j) > 0$。由于$\mu$是支配的，$\langle\nu, \alpha_j\rangle = \langle\mu, \alpha_j\rangle + \langle\gamma, \alpha_j\rangle > 0$。由@prop:hwm-weights-integral，$\nu - \alpha_j$是$L(\lambda)$的一个权。它是满足$\geq \mu$且和更小的权，矛盾。所以$\nu = \mu$。
:::

证明本身也是一种算法。

::: algorithm alg:hwm-dominant (低于一个主导权重的主导权重)
输入：整数 $\langle\alpha_i, \alpha_j\rangle$ 和一个主导权重 $\lambda$。输出：所有主导权重 $\mu \leq \lambda$。

1. 开始列表，$\lambda$。
2. 对列表中的每个$\nu$，依次对每个满足$\langle\nu, \alpha_j\rangle > 0$的$j$，若$\nu - \alpha_j$是新向量，就把它添加上去。
3. 返回列表中的主导元素。
:::

列表中的所有成员都是 $L(\lambda)$ 的权重，因此该列表是有限的。@prop:hwm-weight-set 的证明说明了最小和对应的每一个主导的 $\mu \leq \lambda$ 都会被找到。`examples/A9/weights` 中的函数 `Dominant` 就是这个算法。

::: example ex:hwm-dominant ($A_2$的主导权重)
从$(a, b)$中减去$\alpha_1$得到$(a - 2, b + 1)$，减去$\alpha_2$得到$(a + 1, b - 2)$。从$(2, 2)$开始，算法找到支配权$(2, 2)$、$(0, 3)$、$(3, 0)$、$(1, 1)$和$(0, 0)$。@fig:hwm-dominant-region展示了它们的基本室中的位置。各轨道分别有$6$、$3$、$3$、$6$和$1$个点，所以$L(2\omega_1 + 2\omega_2)$有$19$个权。
:::

::: figure fig:hwm-dominant-region {fig=a9-hwm-dominant-region width=0.66}
$A_2$的主导权重是$\Lambda$在闭合基本室内的点。配对$(a, b)$表示$a\omega_1 + b\omega_2$。填充的点是主导权重$\leq 2\omega_1 + 2\omega_2$。它们位于暗区，其中$\lambda - \mu$是$\alpha_1$与$\alpha_2$的线性组合，系数为$\geq 0$。
:::

::: check chk:hwm-finite
1. 对于哪些$\lambda$，$L(\lambda)$的维数是$1$？
2. 设 $\mathfrak{g} = \mathfrak{sl}_3$ 和 $\lambda = \tfrac12\omega_1$。哪些 $f_i$ 的幂会杀死 $L(\lambda)$ 的最高权向量？
3. 用@prop:hwm-weight-set列出$L(2\omega_1)$在所有$\mathfrak{sl}_3$下的权重。
:::
