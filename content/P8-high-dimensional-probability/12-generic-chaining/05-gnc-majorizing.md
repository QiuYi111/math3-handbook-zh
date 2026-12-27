---
title: 塔拉格兰定理
---

::: theorem thm:gnc-majorizing (主导化测度定理) {lean="none: far from Mathlib; it needs Slepian's inequality"}
存在一个通用常数$c > 0$，使得对每个以$d$为典范度量的中心化高斯过程$(X_t)_{t \in T}$，
$$ c \, \gamma_2(T, d) \le \mathbb{E} \sup_{t \in T} X_t \le 5 \, \gamma_2(T, d) . $$ {#eq:gnc-majorizing}
尤其，这两个数要么都是有限的，要么都是无限的。
:::

上确界的均值满足规则@eq:gcp-sup-finite。**主导化测度定理** 这个名称源自第12.8节中带有测度的早期形式。

::: proof
*上界。* 中心化高斯过程对其典范度量满足@eq:chn-exponential。由@thm:gnc-upper可知，均值至多为$3.5 \sqrt2 \, \gamma_2(T, d) \le 5 \gamma_2(T, d)$。

*下界。* 设$F$为泛函@eq:gnc-functional。我们可以假设$F(T) < \infty$。对于$s, t \in T$，有$\mathbb{E} \max(X_s, X_t) = \mathbb{E} \max(X_s - X_t, 0) = d(s, t)/\sqrt{2\pi}$，因此$\Delta(T) \le \sqrt{2\pi} \, F(T) < \infty$。由@prop:gnc-growth可知，$F$满足增长条件，其通用常数为$c_0$和$r$。所以@thm:gnc-partition给出了一个可容许的划分序列。再利用@prop:gnc-partitions的左不等式，
$$ \gamma_2(T, d) \le \sup_{t \in T} \sum_{n=0}^\infty 2^{n/2} \Delta(A_n(t)) \le \Big( \frac{120 \, r}{c_0} + 6 \sqrt{2\pi} \Big) F(T) . $$
:::

根据第12.3节的数值$c_2 = 0.479$，括号内的数值约为$8{,}000$。在@ex:gnc-equal中，$\gamma_2(T, d)$与上确界均值的比值仅为$3.2$。

## 定理说明了什么

对于集合$T \subseteq \mathbb{R}^n$和$X_t = \langle g, t \rangle$，度量为$\lvert s - t \rvert$，均值是第8.8节的高斯宽度。因此，在每个维度上，$w(T)$和$\gamma_2(T, \lvert \cdot \rvert)$只相差一个通用因子，是同一个数。

要从上方界定$\mathbb{E} \sup X_t$，只需给出一个可容许序列。由定理可知，合适大小的序列总是存在，因此其他方法至多只能好一个常数因子。

::: example ex:gnc-convex (凸包)
设$T \subseteq \mathbb{R}^n$有界，其凸包为$\operatorname{conv} T$。线性函数在两个集合上的上确界相同，因此$w(\operatorname{conv} T) = w(T)$。由@eq:gnc-majorizing得$\gamma_2(\operatorname{conv} T, \lvert \cdot \rvert) \le C \, \gamma_2(T, \lvert \cdot \rvert)$。取$T = \{\pm e_1, \ldots, \pm e_n\}$。对于$T$，容易写出一个可容许序列，其和的数量级为$\sqrt{\log n}$。该凸包是$\ell^1$的单位球。由定理可知它也有这样的序列，但难以写出。
:::

在$\mathbb{R}^n$中，Dudley 界和 Sudakov 界合起来仍留下一个数量级为$\log n$的因子未能确定（@prop:chn-two-sided）。泛函$\gamma_2$填补了这一空缺。

::: check chk:gnc-majorizing
1. 设 $\mathbb{E} \sup_t X_t < \infty$。@thm:gnc-majorizing对覆盖数 $N(T, d, \varepsilon)$说了什么？
2. 设$(X_t)$和$(Y_t)$是定义在$T$上的中心化高斯过程，度量分别为$d_X \le 2 d_Y$。用@thm:gnc-majorizing和@thm:gcp-sudakov-fernique比较它们的上确界。
:::
