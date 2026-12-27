---
title: 答案与解法
---

## 自我检测

::: answer chk:cof-cofinality
1. $\operatorname{cf} (\omega \cdot 3 + 2) = 1$，因为它是后继序数。$\operatorname{cf} \omega^2 = \omega$，其共尾集为 $\omega \cdot n$。$\operatorname{cf} (\omega^\omega + \omega^2) = \omega$，其共尾集为 $\omega^\omega + \omega \cdot n$。
2. 包含$\omega$的子集。
3. 两者都是共尾的：每个数都小于某个更大的偶数，也小于某个更大的质数。
:::

::: answer chk:cof-regular
1. $\aleph_{17}$ 和 $\aleph_{\omega + 5}$ 是后继基数，所以是正则的。$\operatorname{cf} \aleph_{\omega^2} = \operatorname{cf} \omega^2 = \omega$，所以 $\aleph_{\omega^2}$ 是奇异的。
2. $\operatorname{cf} \aleph_{\omega_1 + \omega} = \operatorname{cf} (\omega_1 + \omega) = \omega$.
3. 在并集界中，对每个 $\gamma \in X$ 选取一个到 $\kappa$ 的单射。
:::

::: answer chk:cof-konig
1. 在$0$列中，标记值是$0$，所以$d(0) = 1$。在$1$列中，标记值是$0$，所以$d(1) = 1$。因此$d = (1, 1)$。
2. 和是 $6$，积是 $24$。
3. 它选取$d(i) \in L_i \setminus D_i$，利用乘积$P$非空这一事实，再比较$|S|$与$|P|$。
:::

::: answer chk:cof-corollaries
1. 由@cor:cof-cof-power，$\operatorname{cf} 2^{\aleph_1} > \aleph_1$。由@prop:cof-aleph-omega，$\operatorname{cf} \aleph_{\omega_1} = \operatorname{cf} \omega_1 = \aleph_1$。
2. 不：$\operatorname{cf} \aleph_{\omega_1} = \aleph_1 > \aleph_0$。
3. @thm:cof-power-cof，且$\operatorname{cf} \aleph_\omega = \aleph_0$。
:::

::: answer chk:cof-continuum
1. 是的：$\mathsf{CH}$是$\mathsf{GCH}$在$\kappa = \aleph_0$时的情形。
2. 第一个满足两个条件：它永不减少，且$\aleph_{n + 2}$是正则且位于$\aleph_n$之上。第二个是递减的，因此不满足第一个条件。
3. $\aleph_{\omega + 1}$.
:::

::: answer chk:cof-gch
1. 由第2部分得$\aleph_\omega^{\aleph_0} = \aleph_{\omega + 1}$。由第1部分得$\aleph_\omega^{\aleph_\omega} = \aleph_{\omega + 1}$。由第3部分得$\aleph_1^{\aleph_0} = \aleph_1$和$\aleph_{\omega_1}^{\aleph_0} = \aleph_{\omega_1}$，因为$\aleph_0 < \aleph_1$低于这两个共终性。
2. 不：$2^{\aleph_0} \ge \aleph_1$。
3. $\aleph_2^{\aleph_0} = \aleph_2 \cdot \aleph_1^{\aleph_0}$，且$\aleph_1^{\aleph_0} = \aleph_1 \cdot 2^{\aleph_0} = 2^{\aleph_0}$。所以$\aleph_2^{\aleph_0} = \aleph_2 \cdot 2^{\aleph_0}$。
:::

## 练习题的解答

::: solution exr:cof-small-ordinals
$0$、$1$、$1$、$\omega$、$\omega$、$\omega$、$\omega$、$\omega_1$。对于$\omega_1 \cdot 2 = \omega_1 + \omega_1$，子集$X$是共终的，当且仅当满足$\omega_1 + \xi \in X$的$\xi$组成的集合在$\omega_1$中共终。所以$\operatorname{cf} (\omega_1 \cdot 2) = \operatorname{cf} \omega_1 = \omega_1$。
:::

::: solution exr:cof-which-regular
基数$\aleph_0$、$\aleph_5$、$\aleph_{\omega + 1}$和$\aleph_{\omega_1 + 1}$都是正则的。基数$\aleph_\omega$和$\aleph_{\omega \cdot 2}$是奇异的，共终性为$\aleph_0$。基数$\aleph_{\omega_1}$是奇异的，共终性为$\aleph_1$。
:::

::: solution exr:cof-cofinal-subsets
只有$\{\omega + n^2 : n < \omega\}$和$(\omega + \omega) \setminus \omega$是共终的。元素$\omega + 2$位于$\{\omega\}$和$\{\omega + 1\}$之上，而$\omega$位于每个偶数之上。
:::

::: solution exr:cof-finite-sums
1. $6 < 24$，且$0 < 1$。
2. 两者都是$4$。
3. 和是$\aleph_0$，积是$1$，所以和更大。在第2部分和第3部分中，$\kappa_i < \lambda_i$不成立。
:::

::: solution exr:cof-cof-cof
设$\theta = \operatorname{cf} \alpha$和$\eta = \operatorname{cf} \theta$，设$f : \theta \to \alpha$和$g : \eta \to \theta$严格递增且共终。映射$f \circ g : \eta \to \alpha$是严格递增的。它也是共终的：对于$\beta < \alpha$，存在某个$\xi < \theta$使得$f(\xi) \ge \beta$成立，且存在某个$\zeta < \eta$使得$g(\zeta) \ge \xi$成立，因此$f(g(\zeta)) \ge f(\xi) \ge \beta$。所以$\theta \le \eta$。此外$\eta \le \theta$，因为$\operatorname{cf} \theta \le \theta$。所以$\eta = \theta$。
:::

::: solution exr:cof-aleph-indices
由@prop:cof-aleph-omega得$\operatorname{cf} \omega_{\omega + \omega} = \operatorname{cf} (\omega + \omega) = \omega$，及$\operatorname{cf} \omega_{\omega_1} = \operatorname{cf} \omega_1 = \omega_1$。又有$\operatorname{cf} \omega_{\omega_\omega} = \operatorname{cf} \omega_\omega = \omega$。基数$\omega_{\omega_1 + 1}$是后继基数，因此是正则的，其共终性是$\omega_{\omega_1 + 1}$。
:::

::: solution exr:cof-konig-finite
对于$n = 0$，和是$0$，积是$1$。假设$\sum_{i < n} \kappa_i \le P - 1$，其中$P = \prod_{i < n} \lambda_i \ge 1$。则$\kappa_n \le \lambda_n - 1$，所以
$$\sum_{i \le n} \kappa_i \le P + \lambda_n - 2 \le P \lambda_n - 1,$$
因为$P \lambda_n - P - \lambda_n + 1 = (P - 1)(\lambda_n - 1) \ge 0$。
:::

::: solution exr:cof-omega1-omega
$\omega_1 \cdot \omega$是$\omega_1 \cdot n$的上确界，这些元素构成一个类型为$\omega$的共终集。因此它的共终性是$\omega$。接着，$\omega \cdot \omega_1$是满足$\xi < \omega_1$的$\omega \cdot \xi$的上确界。每一个都是可数的，因此都小于$\omega_1$。所以$\omega \cdot \omega_1 = \omega_1$，其共终性是$\omega_1$。
:::

::: solution exr:cof-compute
1. 每一个的共终性都是$\omega$。对于$\omega^2 \cdot 3$：$\omega^2 \cdot 2$，$\omega^2 \cdot 2 + \omega$，$\omega^2 \cdot 2 + \omega \cdot 2$，$\omega^2 \cdot 2 + \omega \cdot 3$。对于$\omega^3 + \omega$：$\omega^3$，$\omega^3 + 1$，$\omega^3 + 2$，$\omega^3 + 3$。对于$\omega^5$：$0$，$\omega^4$，$\omega^4 \cdot 2$，$\omega^4 \cdot 3$。对于$\omega^\omega$：$1$，$\omega$，$\omega^2$，$\omega^3$。
2. 在$\omega^\omega$以下，指数是自然数。如果最后一个指数是$0$，则$\alpha$是后继序数，其共终性是$1$。如果它是正数，则$\alpha$是极限序数，而@alg:cof-ordinal给出一个类型为$\omega$的共终序列。
:::

::: solution exr:cof-strong-limits
1. $\aleph_0 < \aleph_1$，且$2^{\aleph_0} \ge \aleph_1$。
2. 第8.6节表明$\beth_\omega$是一个强极限。$\beth_n$在$\beth_\omega$中是共终的，所以$\operatorname{cf} \beth_\omega = \omega < \beth_\omega$。
3. 每一个$\lambda < \aleph_\omega$至多是某个$\aleph_n$，且$2^{\aleph_n} = \aleph_{n + 1} < \aleph_\omega$。
:::

::: solution exr:cof-successor-countable
假设$X \subseteq \omega_1$是可数且共终的。则$\omega_1 = \bigcup_{\gamma \in X} \gamma$成立，且每个$\gamma \in X$都是可数序数。由@prop:cho-countable-union可知，这个可数个可数集合的并集是可数的。但$\omega_1$不是可数的。@prop:cho-countable-union的证明使用可数选择，对每个$\gamma \in X$选取$\gamma$的一个枚举。
:::

::: solution exr:cof-aleph-omega-power
1. 总和最多为 $\aleph_0 \cdot \aleph_\omega = \aleph_\omega$。它至少为 $|\bigcup_n \omega_n| = \aleph_\omega$。
2. 柯尼希定理给出$\aleph_\omega = \sum_n \aleph_n < \prod_n \aleph_{n + 1} \le \prod_n \aleph_\omega = \aleph_\omega^{\aleph_0}$。
3. 这是@thm:cof-power-cof在$\kappa = \aleph_\omega$时的证明，其中的组成部分为@fig:cof-konig-pieces的$\omega_n$。
:::

::: solution exr:cof-continuum-values
$\operatorname{cf} \aleph_{\omega + \omega} = \operatorname{cf} (\omega + \omega) = \omega$，且$\operatorname{cf} 2^{\aleph_0} > \omega$。一般来说，这些结果证明了$2^{\aleph_0} \ne \aleph_\alpha$对$\alpha = 0$成立，也对每个满足$\operatorname{cf} \alpha = \omega$的极限$\alpha$成立。对于一个后继$\alpha$，或者一个共终性为不可数的极限$\alpha$，@rem:cof-easton给出了一个模型，其中$2^{\aleph_0} = \aleph_\alpha$。
:::

::: solution exr:cof-hausdorff-powers
1. 对$n$进行归纳。对于$n = 0$，$\aleph_0^{\aleph_0} = 2^{\aleph_0} = \aleph_0 \cdot 2^{\aleph_0}$。然后$\aleph_{n + 1}^{\aleph_0} = \aleph_{n + 1} \cdot \aleph_n^{\aleph_0} = \aleph_{n + 1} \cdot \aleph_n \cdot 2^{\aleph_0} = \aleph_{n + 1} \cdot 2^{\aleph_0}$。
2. 两个无穷基数的乘积是较大的那个（@prop:crd-max）。
3. 在$\mathsf{GCH}$下，$\aleph_n \cdot 2^{\aleph_0} = \aleph_n \cdot \aleph_1$成立。这是$\aleph_1$对$n = 0$，以及$\aleph_n$对$n \ge 1$，正如@prop:cof-gch-powers的第一部分或第三部分所述。
:::

::: solution exr:cof-two-to-aleph-omega
@cor:cof-cof-power与$\kappa = \aleph_\omega$相加得$\operatorname{cf} 2^{\aleph_\omega} > \aleph_\omega$。但$\operatorname{cf} \aleph_{\omega \cdot 2} = \aleph_0$和$\operatorname{cf} \aleph_{\omega_1} = \aleph_1$，且两者均不超过$\aleph_\omega$。
:::

::: solution exr:cof-konig-paper
设$\lambda_n = \kappa_{n + 1}$。则$\kappa_n < \lambda_n$，由@thm:cof-konig得$\sum_n \kappa_n < \prod_n \kappa_{n + 1}$。由于$\kappa_0 \ge 1$，把$0$填在位$0$处的映射是$\prod_n \kappa_{n + 1}$到$\prod_n \kappa_n$的单射。若$\kappa_0 = 0$，则乘积$\prod_n \kappa_n$为$0$。对于$\kappa_n = \aleph_n$，弱形式给出$\aleph_\omega = \sum_n \aleph_n < \prod_n \aleph_n \le \aleph_\omega^{\aleph_0}$。阅读部分没有固定答案。
:::

::: solution exr:cof-hausdorff-paper
1. 通过选择建立良序$L$。由递归定义，设$x_\xi$为良序中每个$x_\eta$之上的最小元素，其中$\eta < \xi$在$L$的顺序中成立，当不存在这样的元素时停止。$x_\xi$在$L$中递增，当递归终止时，$L$中没有任何元素位于所有这些元素之上。
2. @lem:cof-any-map与@prop:cof-cof-cof的证明也适用于用$L$代替$\alpha$。
3. $\operatorname{cf} \mathbb{Q} = \operatorname{cf} \mathbb{R} = \omega$，共终集为$\omega$；有限集是有界的。接在$\mathbb{Q}$后面的$\omega_1$的共终性是$\omega_1$，因为共终子集在部分$\omega_1$中也必须是共终的。
:::

::: solution exr:cof-easton-paper
1. 若$\kappa \le \lambda$，则大小为$\lambda$的集合包含大小为$\kappa$的子集，所以$2^\kappa \le 2^\lambda$。第二个条件是@cor:cof-cof-power。
2. $(\aleph_2, \aleph_2)$同时满足两个条件。$(\aleph_3, \aleph_2)$递减。在$(\aleph_{\omega_1}, \aleph_{\omega_1})$中，$\aleph_1$处的值其共终性为$\aleph_1$，并不大于$\aleph_1$。$(\aleph_{\omega_1}, \aleph_{\omega_1 + 1})$同时满足两个条件：$\operatorname{cf} \aleph_{\omega_1} = \aleph_1 > \aleph_0$，且$\aleph_{\omega_1 + 1}$是正则的。
:::
